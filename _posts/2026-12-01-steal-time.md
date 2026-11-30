---
title: VM에 배포한 컨테이너가 아무것도 안했는데 갑자기 CPU 사용률이 증가했어요. 이게 착시라고요?
date: 2026-12-01 01:06:00 +0900
categories: [Kernel, Container]
tags: [kernel, container]
media_subpath: /assets/img/posts/steal-time/
---

# VM에 배포한 컨테이너가 아무것도 안했는데 갑자기 CPU 사용률이 증가했어요. 이게 착시라고요?

## 개론

클라우드환경에서 1코어 컴퓨팅 자원을 대여하게되면 이는 실제로는 물리 장비위에서 동작하는 VM(Virtual Machine)이며 `vCPU`로 동작합니다. 그리고 단일 VM만 존재하는 것이 아닌 다른사람들이 대여하는 여러대의 VM들이 동시에 동작합니다. 대여받은 VM위에서 컨테이너 프로세스 A를 배포해서 서비스하고 있으며 평균 CPU 사용량이 30%라고 가정합니다. 만약 VM이 아닌 호스트 장비에서 실행중인 프로세스가 과도하게 CPU 점유하게 되어 VM이 사용하는 `vCPU`를 뺏어간다면 컨테이너 프로세스의 CPU 사용량은 어떻게 변화할까요?
![alt text](image-1.png)

이번주제는 호스트에서 과도한 CPU 사용으로 VM내에서 동작중인 컨테이너들에 대해 CPU 사용량이 어떻게 변화하는지 알아보는 시간을 가집니다.

## 본론

결론부터 말하자면 호스트가 만약 VM의 vCPU 자원을 빼앗아 사용한다면 steal값을 기록하여 VM에게 공유합니다. 공유받은 VM은 자신의 vCPU가 호스트로부터 사용되었음을 인지합니다. 즉, 호스트가 VM에게 `steal` 정보와 게스트의 커널 컨피그 `CONFIG_PARAVIRT_TIME_ACCOUNTING`값이 켜져있다면 컨테이너 CPU 사용량은 빼앗긴 시간(`steal time`)만큼 CPU 사용량에서 제외시킵니다. 그렇지 않다면 빼앗긴 시간(`steal time`)을 온전히 자신의 CPU 사용량에 포함시킵니다. (이말은 CPU 사용량이 높아짐을 의미합니다.)

앞서 테스트를 진행하기 위해 `x86_64` VM을 아마존에서 발급받아서 테스트를 진행합니다. 후술할 커널코드는 `x86_64`를 기반으로 진행하기 때문에 만약 아키텍처가 다르다면 결과는 비슷하겠지만 동작하는 코드는 달라집니다. 또한 커널 소스는 `6.8.12` 버전을 기준으로 설명합니다.

### 의존성 확인
```bash
$ kvm-ok

INFO: /dev/kvm exists
KVM acceleration can be used
```

`kvm-ok` 명령어를 통해 리눅스에서 현재 시스템이 하드웨어 가속 기반의 KVM(Kernel-based Virtual Machine) 가상머신을 지원하고 활성화되어있는지 확인합니다. 

```bash
$ cat /sys/devices/system/clocksource/clocksource0/current_clocksource

tsc
```

또한, 원활한 실험을 위해 steal정보를 주고받기 위해서는 2가지의 조건이 필요합니다. 

1. 하이퍼바이저가 steal time을 게스트에게 전달할 것
2. 게스트 커널에 `CONFIG_PARAVIRT_TIME_ACCOUNTING`이 켜져 있을 것


위 명령어를 통해 현재 리눅스 커널이 시스템 시간(벽시계)을 계산하는데 사용하고 있는 클럭 소스(Clock Source)의 이름을 출력합니다. `tsc`는 (Time Stamp Counter)로 x86 계열 프로세서의 내부 사이클 카운터를 직접 읽는 방식을 의미합니다. (=invariant tsc). 

> QEMU로 배포할 VM안에서는 `kvm-clock`이라는 값이 나옵니다. 이는 하드웨어 TSC를 읽되 하이퍼바이저가 써 주는 환산표(pvclock 페이지)로 시간을 계산하는 방법입니다.

> 이때 clocksource가 tsc이든 kvm-clock이든 KVM으로 배포된 경우 스케줄러가 CPU 사용 시간을 재는 `sched_clock`은 `kvm_sched_clock_read`로 통일됩니다.

### 목표

리눅스 물리장비위에 QEMU로 2개의 VM을 배포합니다. 각 VM은 호스트로부터 steal 정보를 주고 받는 A와 그러지 않는 B가 배포되어 있습니다. 호스트에 `stress-ng` 프로세스로 부하를 줘 VM이 사용중인 vCPU 자원을 빼앗아갈 때 각 VM 위에서 동작중인 컨테이너의 CPU 사용량을 확인하고 왜 그런지 파악합니다.

> 실제로는 물리장비가 아닌 중첩 가상화를 켠 AWS EC2 c7i.xlarge(4 vCPU)를 사용했습니다.

### VM-A, VM-B 배포하기
```bash
# 로그인 설정 (seed 디스크 생성하기)
wget https://cloud-images.ubuntu.com/noble/current/noble-server-cloudimg-amd64.img

sudo apt install -y cloud-image-utils

cat > user-data <<'EOF'
#cloud-config
password: ubuntu
chpasswd: { expire: false }
ssh_pwauth: true
EOF

# cidata 디스크 이미지 seed.img 만들기
cloud-localds seed.img user-data

# VM별 2개의 디스크 생성하기
qemu-img create -f qcow2 -b noble-server-cloudimg-amd64.img -F qcow2 vm-a.qcow2 20G
qemu-img create -f qcow2 -b noble-server-cloudimg-amd64.img -F qcow2 vm-b.qcow2 20G
```

```bash
# VM-A 배포하기
$ sudo taskset -c 0-1 qemu-system-x86_64 -name vm-a,debug-threads=on \
  -enable-kvm -cpu host -smp 1 -m 2G \
  -drive file=vm-a.qcow2,if=virtio \
  -drive file=seed.img,if=virtio,format=raw,readonly=on \
  -nic user,hostfwd=tcp::2222-:22 \
  -pidfile /tmp/vm-a.pid -display none -daemonize

# VM-B 배포하기
$ sudo taskset -c 0-1 qemu-system-x86_64 -name vm-b,debug-threads=on \
  -enable-kvm -cpu host,kvm-steal-time=off -smp 1 -m 2G \
  -drive file=vm-b.qcow2,if=virtio \
  -drive file=seed.img,if=virtio,format=raw,readonly=on \
  -nic user,hostfwd=tcp::2223-:22 \
  -pidfile /tmp/vm-b.pid -display none -daemonize
```

QEMU로 `VM-A`, `VM-B`를 배포합니다. 여기서 중요한점은 아래와 같습니다.

- `taskset -c 0-1`
`taskset` 명령어는 실행할 프로세스를 특정한 CPU 코어넘버에 고정시키는 명령어입니다. 현재 우리가 대여받은 물리 장비는 4코어이고 원활한 실험을 위해 `VM-A`와 `VM-B`의 게스트 코드를 돌리는 스레드를 서로 다른 특정한 CPU 넘버에 고정시키는 것이 중요합니다. (VM-A는 2번, VM-B는 3번) 프로세스를 생성하기 전까지는 어떤 프로세스 넘버(PID)가 어느 CPU 코어에 배치되어있는지 모르기때문에 `taskset` 명령어로 일단 CPU 0번과 1번에 QEMU 관련된 스레드를 몰아주는 명령어입니다.

- `debug-threads=on`
실행중인 VM을 구성하는 스레드의 이름을 표시하는 옵션입니다. 

- `kvm-steal-time=off`
호스트로부터 steal time을 제공받을것인지 아닐것인지를 선택하는 옵션입니다.

- `-smp 1`
게스트 VM을 몇 코어의 CPU로 동작시킬것인지 결정하는 옵션입니다.

```bash
$ ps -L -o tid,psr,comm -p $(sudo cat /tmp/vm-a.pid)

   TID PSR COMMAND
   1194   0 qemu-system-x86
   1195   1 call_rcu
   1197   1 CPU 0/KVM
   1200   0 kvm-nx-lpage-re

$ ps -L -o tid,psr,comm -p $(sudo cat /tmp/vm-b.pid)

   TID PSR COMMAND
   1210   1 qemu-system-x86
   1211   1 call_rcu
   1213   0 CPU 0/KVM
   1216   1 kvm-nx-lpage-re
   2832   0 worker
```

`ps` 명령어를 통해 QEMU로 배포한 VM내에서 `CPU 0/KVM` 즉, 게스트 코드를 실행시키는 스레드 번호를 확인합니다. 이전에 `taskset` 명령어로 0-1사이로 맞춘것을 확인할 수 있습니다. 이제 VM-A는 2번 코어로, VM-B는 3번 CPU 코어로 고정(피닝)시킵니다.

```bash
# VM-A의 CPU 0/KVM을 2번 CPU 코어에 고정시킵니다.
$ sudo taskset -pc 2 1197

# VM-B의 CPU 0/KVM을 3번 CPU 코어에 고정시킵니다.
$ sudo taskset -pc 3 1213
```

```bash
$ ps -L -o tid,psr,comm -p $(sudo cat /tmp/vm-a.pid) | grep 0/KVM

   1197   2 CPU 0/KVM

ps -L -o tid,psr,comm -p $(sudo cat /tmp/vm-b.pid) | grep 0/KVM

   1213   3 CPU 0/KVM
```

![alt text](image-2.png)
성공적으로 `VM-A`와 `VM-B`를 배포했으며 각각 원하는 CPU에 고정시켰습니다. 이제 해당 VM 게스트에 접근 후 아래 명령어로 steal 옵션이 정상적으로 켜져있는지, VM-B에는 꺼져있는지 확인합니다.

```bash
# VM-A 접속, password: ubuntu
ssh -p 2222 ubuntu@localhost
cpuid -1 -r -l 0x40000001
CPU:
   0x40000001 0x00: eax=0x01007afb ebx=0x00000000 ecx=0x00000000 edx=0x00000000

# EAX값을 아래 집어넣는다.
echo $(( (0x01007afb >> 5) & 1 ))
1

# VM-B 접속, password: ubuntu
ssh -p 2223 ubuntu@localhost
cpuid -1 -r -l 0x40000001
CPU:
   0x40000001 0x00: eax=0x01007adb ebx=0x00000000 ecx=0x00000000 edx=0x00000000

# EAX값을 아래 집어넣는다.
echo $(( (0x01007adb >> 5) & 1 ))
0
```

`cpuid` 명령어로 KVM 게스트 환경에서 지원하는 반가상화(Paravirtualization) 기능 목록을 CPU 레지스터의 16진수 원본 값 그대로 출력합니다. 그리고 `EAX` 비트 5번째 값을 확인해서 `steal time`이 켜져있는지 확인합니다. `kvm-steal-time` 옵션을 통해 `VM-A`는 `1(켜져 있음)`, `VM-B`는 `0(꺼져 있음)`을 확인할 수 있습니다. 다음으로는 `VM-A`에서 아래 명령어로 커널 컨피그를 확인합니다.

```bash
# VM-A에서
grep CONFIG_PARAVIRT_TIME_ACCOUNTING /boot/config-$(uname -r)

CONFIG_PARAVIRT_TIME_ACCOUNTING=y
```

`CONFIG_PARAVIRT_TIME_ACCOUNTING=y`값이 나오지 않고 `# CONFIG_PARAVIRT_TIME_ACCOUNTING is not set` 값이 나온다면 `steal time`을 온전히 자신의 CPU 사용량에 포함시키기 때문에 꼭 필요합니다. 기본적으로 꺼져있기때문에 해당 옵션을 켠 상태에서 커널 재컴파일이 필요합니다. 이번 챕터에서는 커널빌드에 대해 설명하지않습니다.

> 위 VM-A는 `CONFIG_PARAVIRT_TIME_ACCOUNTING`를 포함하여 재빌드한 커널입니다.

### VM-A, VM-B에서 컨테이너 프로세스 실행시키기

컨테이너를 실행시키기 위해서는 기본적으로 `docker`를 사용해야 합니다. 하지만 vCPU 1코어에 메모리도 2G밖에 안되는 컴퓨팅에서 `docker`를 실행시키기에는 약간의 무리가 존재하기에 저수준 프로그램은 `runc`를 사용해도 되지만 약간의 트릭을 사용하고자 합니다. 우리가 원하는 것은 특정 컨테이너 프로세스의 `CPU Usage`를 측정하는것입니다. 그렇다면 `/sys/fs/cgroup`(cgroupfs 커널 가상파일 시스템) 폴더에서 특정 폴더를 만들면(mkdir) cgroup이 생성됩니다. `cgroupv2` 특성상 리소스를 한번에 집계하기 위해 폴더를 생성하면 내부적으로 `cpu.stat` 관련 파일이 생성됩니다. 즉, 매우매우 작지만 원리에 충실한 cgroup을 만들 수 있습니다.

> 이외 memory같은 파일은 추가적인 작업이 있어야 생성됩니다.

```bash
# VM-A, VM-B 모두
sudo mkdir /sys/fs/cgroup/victim
cat /sys/fs/cgroup/victim/cpu.stat

usage_usec 0
user_usec 0
system_usec 0
```

폴더만 만들었지만 `cgroupfs 커널 가상파일 시스템`에서 `mkdir` 명령어를 실행하게되면 디스크에 저장되는 것이 아닌 커널에 명령을 내리게 됩니다. 그래서 내부적으로 리소스 집계를 위한 파일들이 자동으로 생성됩니다. 우리가 사용할 파일만 잠깐 소개하고자 합니다.

- `cpu.stat`
리눅스 커널의 cgroup에서 프로세스 그룹의 CPU 사용량과 스로틀링 통계를 보여줍니다.


- `cgroup.procs`
리눅스 커널의 cgroups 파일 시스템에서 특정 제어 그룹(cgroup)에 속해 있는 프로세스 PID 목록을 담고 있습니다.

- `cgroup.kill`
특정 cgroup과 그 하위 cgroup에 속한 모든 프로세스에 SIGKILL 시그널을 한 번에 전송하여 즉시 강제 종료하는 기능입니다.

이제 CPU 사용률이 30%정도 측정할 수 있도록 아래 `python3` 코드를 작성합니다.

```python3
# workload.py
import time

PERIOD = 1.0
WORK = 0.3  # 300ms (30%)

# 1. 유휴 상태에서 0.3초 분량의 고정 루프 횟수 보정
cal_iters = 3_000_000
t0 = time.monotonic()
for _ in range(cal_iters):
    pass
target_iters = int(cal_iters * (WORK / (time.monotonic() - t0)))

# 2. 1초 주기로 동일 연산 수행 후 대기
next_wakeup = time.monotonic()
while True:
    for _ in range(target_iters):
        pass
    next_wakeup += PERIOD
    sleep_time = next_wakeup - time.monotonic()
    if sleep_time > 0:
        time.sleep(sleep_time)
```

> CPU 사용률을 측정하기 위해서는 게스트의 vCPU가 `일하는 동안` 호스트가 빼앗아야 합니다. 일하지 않는 시간에 빼앗아봤자 의미없습니다.

```bash
# VM-A, VM-B 모두 workload.py 작성
vi workload.py

sudo sh -c 'echo $$ > /sys/fs/cgroup/victim/cgroup.procs; exec python3 workload.py' &
```
위 명령어를 통해 생성한 cgroup 프로세스를 배치시키고 CPU 사용량을 30% 정도 찍는 것을 진행합니다. 그리고 `cpu.stat` 파일을 보면 `usage_usec`값이 증가하는것을 볼 수 있습니다.

- `usage_usec`: 전체 CPU 사용 시간을 의미합니다.

그리고 `CPU 사용률 = (usage_usec 증가량) ÷ (흐른 시간) × 100` 공식을 통해 CPU 사용률을 구할 수 있습니다. 
```bash
# VM-A, VM-B 모두
CG=/sys/fs/cgroup/victim
u0=$(awk '/usage_usec/{print $2}' $CG/cpu.stat); t0=$(date +%s%N)
sleep 10
u1=$(awk '/usage_usec/{print $2}' $CG/cpu.stat); t1=$(date +%s%N)
echo "usage: $(( (u1-u0)/1000 ))ms / wall: $(( (t1-t0)/1000000 ))ms"

# VM-A
usage: 2930ms / wall: 10009ms
# VM-B
usage: 2977ms / wall: 10005ms
```

얼추 `2977 / 10005 * 100`하면 `29.75`%의 CPU 사용률이 측정되는것을 확인할 수 있습니다.

### 호스트에서 CPU를 과도하게 사용하는 프로세스 실행시키기(Noisy Neighbor)

```bash
sudo taskset -c 2 stress-ng --cpu 1 &
sudo taskset -c 3 stress-ng --cpu 1 &
```

`taskset` 명령어로 `stress-ng`을 특정 CPU 코어 넘버(2, 3)에 고정(피닝)시켜서 실행시킵니다. 즉, `VM-A`, `VM-B`가 영향을 받도록 만듭니다. 즉, 호스트에서 동작중인 프로세스로 인하여 VM들의 vCPU를 steal하도록 합니다. (현재는 호스트지만 `VM-C`를 만들어서 `Noisy Neighbor`를 재현할 수 있습니다. 다만, vCPU 오버커밋여부에 따라 영향범주가 달라집니다.)

그리고 다시 `VM-A`, `VM-B`에서 동작중인 컨테이너 프로세스의 CPU 사용량을 측정합니다.

```bash
# VM-A, VM-B 모두
CG=/sys/fs/cgroup/victim
u0=$(awk '/usage_usec/{print $2}' $CG/cpu.stat); t0=$(date +%s%N)
sleep 10
u1=$(awk '/usage_usec/{print $2}' $CG/cpu.stat); t1=$(date +%s%N)
echo "usage: $(( (u1-u0)/1000 ))ms / wall: $(( (t1-t0)/1000000 ))ms"

# VM-A
usage: 2953ms / wall: 10007ms
# VM-B
usage: 5995ms / wall: 10008ms
```

놀랍게도 `VM-A`는 `29.50%`정도의 CPU 사용량이 측정되었고 `VM-B`는 `59.90`%의 CPU 사용량이 측정됩니다. 앞서 말했듯이 `steal` 값의 공유 여부가 컨테이너 프로세스의 CPU 사용량을 계산하는데 결정짓는다고 말합니다. `steal time`을 공유받은 `VM-A`는 `vCPU`에서 실행된 태스크의 실행시간에서 `steal time`이 제외되었기때문에 이전과 같이 `29.50%`를 출력합니다. 하지만 `VM-B`의 경우 `steal time`을 공유받지 못했기 때문에 지연된 시간을 자신의 CPU 사용량에 그대로 반영하여 `59.90%`라는 값이 나오게 됩니다. 

**이유는 설명했지만 그 이유가 커널 코드를 기반으로 어떻게 동작하는지를 살펴보고자 합니다.**

### 컨테이너 프로세스의 CPU 사용량은 어떻게 계산될까?

> 확인하기 위해서는 `x86` 아키텍처와 리눅스 커널 코드 `6.8.12`를 기준으로 확인합니다.  
> 또한 QEMU로 동작하기 때문에 KVM위에서 동작하며, clocksource로 kvm-clock을 사용함을 가정합니다. 

컨테이너와 같은 프로세스가 리눅스상에서 동작하고 기록되기 위해서는 시간이라는 개념이 필요하고 특정 시간마다 프로세스를 스케줄링하거나 사용률을 기록하거나 하는 행위가 필요합니다. 그렇다면 리눅스는 어떻게 시간이라는 개념을 처리할까요. `APIC` 타이머 인터럽트를 통해 등록된 시간에 의해 인터럽트가 발생하게 되면 `CPU`는 `IDT(Interrupt Descriptor Table)`를 찾아갑니다. `IDT`에서 인터럽트가 발생한 넘버를 기준으로 등록된 핸들러함수를 호출하는 구조입니다.

그렇기에 리눅스와 같은 운영체제는 하드웨어 타이머 장치를 이용하여 시간이 컨트롤되고 주기적인(또는 예약된 시간) 특성으로 원하는 행위를 실행시킬 수 있습니다.

즉, 스케줄링과 CPU 사용량같은 기록은 주기적이나 예약된 시간을 하드웨어 타이머 장치에 등록하고 인터럽트가 발생하게 되면 스케줄링이나 CPU 사용률등을 기록하는 코드로 구현할 수 있습니다. 위에서 `VM-A`와 `VM-B`의 CPU 사용량을 측정하기 위해 분자로 `cpu.stat`의 `usage_usec`값을 측정했고 분모로 `date` 명령어를 통해 `wall time(벽시계)`를 측정했습니다. 이제부터 `cpu.stat`의 `usage_usec`의 필드 값은 누가 어떤 값으로, `date` 명령어가 긁어오는 시간값은 누가 어떻게 작성해주는지 리눅스 커널 소스코드로부터 알아보겠습니다.

> 리눅스는 부팅시 `PIT/HPET` 하드웨어 타이머 장치를 먼저 사용하고 `APIC` 타이머 장치로 넘어가지만 본 글에서는 언급하지 않습니다.

`LAPIC/APIC` 하드웨어 타이머 인터럽트 장치를 켜고 `IDT`에 관련된 키로 특정번호(0xEC)와 값으로 핸들러 함수 (`asm_sysvec_apic_timer_interrupt`)를 등록합니다. 그럼 하드웨어 타이머 인터럽트가 발생하게 되면 CPU는 `IDT`에서 `0xEC`를 찾게되고 등록된 함수를 호출합니다. 그리고 C 래퍼함수 `sysvec_apic_timer_interrupt` 함수를 호출합니다. 

![alt text](image-3.png)

```C
DEFINE_IDTENTRY_SYSVEC(sysvec_apic_timer_interrupt)
{
   [...]
	apic_eoi(); /* 인터럽트 완료 신호 */
	local_apic_timer_interrupt();
   [...]
}

static void local_apic_timer_interrupt(void)
{
	struct clock_event_device *evt = this_cpu_ptr(&lapic_events);
[...]
	evt->event_handler(evt); // tick_handle_periodic !!
}
```

내부적으로 인터럽트 완료 신호를 호출하고 `local_apic_timer_interrupt`함수를 호출하여 하드웨어 타이머 인터럽트가 발생했을 때 등록한 핸들러 함수를 호출합니다. 추후 고해상도 모드로 변경하면 변경되지만 지금은 부팅 직후 주기적인 모드이므로 `tick_handle_periodic` 함수가 호출됩니다. 이는 `1 TICK` 즉, `1 MS(밀리초)`마다 호출됩니다.

> 1 TICK = 1ms는 CONFIG_HZ가 1000일 때를 전제합니다.

> 실제 VM의 경우 주기성모드를 흉내내는 느낌으로 진행됩니다. oneshot으로 1틱뒤를 예약하는 느낌으로...

```C
static void tick_periodic(int cpu)
{
	if (tick_do_timer_cpu == cpu) {
		do_timer(1);
		update_wall_time();
	}

	update_process_times(user_mode(get_irq_regs()));
}
```

> 실험 및 이후 사진에 나올 개요도는 모두 고해상도 모드에서 진행되었습니다. 다만, 주기성모드, 고해상도 모드 같이 `update_process_times` 함수를 호출하는 방향은 같습니다.

그리고 `tick_periodic` 함수가 호출되고 호출한 CPU가 `tick_do_timer_cpu`에 지정된 CPU라면 `jiffies`값을 `+1`하고 `update_wall_time` 함수를 통해 TICK마다 흐른시간을 `timekeeper` 장부에 기록합니다. 이는 추후 `date` 명령어가 호출시 읽을 운영체제의 시간 값입니다.

> tick_do_timer_cpu로 지정된 CPU만 호출하는 이유는 4코어의 경우 모두 jiffies값을 건드리면 1 TICK에 +4값이되기 때문입니다.

`update_process_times`는 매 TICK마다 각 CPU마다 현재 CPU를 사용하고 있는 태스크(current)의 CPU 사용 시간을 측정하고 타이머, 스케줄링 판단을 처리하는 함수입니다. 

```C
void update_process_times(int user_tick)
{
	/* 지금 이 CPU에서 돌고 있던 태스크 */
	struct task_struct *p = current;

	account_process_tick(p, user_tick);

	run_local_timers();

	scheduler_tick();
}
```
`update_process_times` 함수는 내부적으로 추려서 3개의 함수를 호출하는데 모두 중요한 역할을 하기 때문에 알아보겠습니다.

**account_process_tick** 함수는 `/proc/stat`에 상태 정보를 기록합니다. 다만, `CONFIG_PARAVIRT` 커널 컨피그가 켜져있다면 호스트로부터 빼앗긴 `steal` 시간을 측정합니다. 

> 이는 앞서 설명한 커널 컨피그 `CONFIG_PARAVIRT_TIME_ACCOUNTING`와는 다릅니다.

그리고 `cgroup`내 `cpu.stat`의 필드 중 `user_usec`, `system_usec` 값에 steal time을 제외한 누적값을 작성합니다. 

> 다만, `steal_time`이 `TICK_NSEC(1ms)` 값을 넘긴 경우 그대로 return 합니다. 그래도 `/proc/stat`에는 기록됩니다. `user_usec`, `system_usec`만 다음 TICK_NSEC보다 적을 때 기록됩니다. 추후 `user_usec`, `system_usec`는 나중에 `cputime_adjust` 함수를 통해 `usage_usec`에 비율대로 맞춰 다시 스케일링합니다.

**run_local_timers** 함수는 TICK마다 각 CPU에서 만료된 타이머가 있는지 확인하고 부팅시 설정된 주기모드(Periodic)에서 고해상도 모드로 전환하는 로직을 담당합니다. 조금 더 풀자면 고해상도 모드라면 바로 끝내고 고해상도 모드로 전환이 가능하다면 `hrtimer_switch_to_hres` 함수를 호출합니다.

```C
static void hrtimer_switch_to_hres(void)
{
	if (tick_init_highres()) {
		return;
	}
	base->hres_active = 1; 
	hrtimer_resolution = HIGH_RES_NSEC; // 1ns (나노초)

	tick_setup_sched_timer();
}
```

`tick_init_highres` 함수를 통해 `dev->event_handler`를 기존 `tick_handle_periodic`에서 `hrtimer_interrupt` 함수로 변경합니다. 이는 하드웨어 타이머 장치(`LAPIC`) 인터럽트가 발생했을 때 IDT에서 등록된 함수가 실행되고 `event_handler`가 불러질 때를 의미합니다. 그리고 `tick_setup_sched_timer` 함수를 통해 소프트웨어 타이머를 등록합니다. 이는 `sched_timer`가 만료되었을 때 어떤 함수를 호출할것인지를 `tick_nohz_highres_handler` 함수로 등록합니다. 추후, 설정된 고해상도 모드로 타이머 장치 인터럽트가 발생하게 되면 hrtimer내 만료된 소프트웨어 타이머가 존재하는지 확인하고 만료된 타이머를 호출합니다. 이때 `tick_nohz_highres_handler`가 호출됩니다.

기존 주기모드에서 `1 TICK`을 `1ms`로 주기적으로 처리했다면 이제는 `ns(나노초)` 단위로 타임을 oneshot 형태로 예약이 가능해짐을 의미합니다. 또한, 허구한날 타이머 인터럽트를 발생시켜서 CPU를 낭비하지않고 필요할 때 인터럽트를 발생시켜 자원 효율성을 극대화 시킵니다.

**scheduler_tick**

이제 마지막 관문입니다. `scheduler_tick` 함수는 런큐(run queue)가 CPU위에서 동작했던 실행 시간을 측정하고 저장합니다.

```C
void scheduler_tick(void)
{
	int cpu = smp_processor_id();
	struct rq *rq = cpu_rq(cpu);

	/* 런큐 기준의 current */
	struct task_struct *curr = rq->curr;
   [...]
	update_rq_clock(rq);
   [...]
	curr->sched_class->task_tick(rq, curr, 0);
   [...]
}
```
굉장히 매우 중요한 함수 입니다. `update_rq_clock` 함수는 런큐(rq, run queue)의 필드 중 3개 필드에 이전 시간과 현재 시간의 차이를 계산한 delta값을 더합니다. 이때 delta값은 `CONFIG_PARAVIRT_TIME_ACCOUNTING` 커널 컨피그가 켜져있다면 `steal time` 그리고 `CONFIG_IRQ_TIME_ACCOUNTING` 커널 컨피그가 켜져있으면 SoftIRQ로 인한 `irq time`을 delta값에서 제거합니다. 그렇지 않다면 delta값 온전히 추가합니다.

```C
void update_rq_clock(struct rq *rq)
{
	s64 delta;

	delta = sched_clock_cpu(cpu_of(rq)) - rq->clock;

	rq->clock += delta;
	update_rq_clock_task(rq, delta);
}

static void update_rq_clock_task(struct rq *rq, s64 delta)
{
	s64 __maybe_unused steal = 0, irq_delta = 0;
   [...]
#ifdef CONFIG_PARAVIRT_TIME_ACCOUNTING
	if (static_key_false((&paravirt_steal_rq_enabled))) {
		steal = paravirt_steal_clock(cpu_of(rq));
		steal -= rq->prev_steal_time_rq;

		if (unlikely(steal > delta))
			steal = delta;

		rq->prev_steal_time_rq += steal;
		delta -= steal;
	}
#endif

	rq->clock_task += delta;
   [...]
}
```

> 코드 길이상 `CONFIG_IRQ_TIME_ACCOUNTING` 구간은 제외했습니다. 

**`update_rq_clock`** 함수는 먼저 `delta = sched_clock_cpu(cpu_of(rq)) - rq->clock;` 코드를 통해 이전에 등록된 런큐의 `clock` 필드 값을 현재 시간에서 뺀 값을 `delta`로 지정합니다. `sched_clock_cpu` 함수는 내부적으로 `kvm_sched_clock_read` 함수를 호출하고 이는 하드웨어 `TSC(rdtsc)` 값에 호스트가 써주는 pvclock 페이지 값을 읽어서 더한 값을 현재 시간으로 판정합니다. 

> 조금 더 엄밀하게 설명하자면 하이퍼바이저가 vCPU를 선점했을 때 게스트 커널 입장에서 컨텍스트 스위칭이 발생하지 않고 `rq->curr`이 여전히 해당 컨테이너 태스크로 남아있는 상태여야 합니다. 또한, 물리 하드웨어 TSC 카운터는 멈추지 않고 지속적으로 증가하여야 합니다.

> 실제 계산식은 system_time + (rdtsc - tsc_timestamp) x mul - offset 입니다.
> pvclock은 환산표로 사용됩니다.

이렇게 나온 `delta`값을 `CONFIG_PARAVIRT_TIME_ACCOUNTING` 커널 컨피그가 켜져있다면 `paravirt_steal_clock`, static call로 런타임에는 `kvm_steal_clock` 함수를 호출하여 호스트가 써준 `steal time` 공유 페이지에서 값을 뽑아옵니다. 그렇지 않다면 `rq->clock_task`에 delta 값을 온전히 더하는 코드를 볼 수 있습니다. 

여기서 우리는 `CONFIG_PARAVIRT_TIME_ACCOUNTING` 커널 컨피그에 의해서 호스트에 의해 빼앗긴 시간 `steal time`을 자신의 실행시간에 포함시킬지, 아닐지를 선택하는 코드를 보았습니다.

> rq->clock: 날것의 시간 (sched_clock) 그대로  
> rq->clock_task: 태스크가 실제로 쓴 시간  
> rq->clock_pelt: 부하 측정용(CPU 용량/주파수 보정)

다음으로는 `curr->sched_class->task_tick` 함수 포인터에 등록된 `task_tick_fair`를 확인합니다. 이름은 fair로 CFS처럼 보일 수 있지만 내용은 EEVDF입니다. 내부적으로 `for_each_sched_entity`루프를 돌면서 **`update_curr`** 함수를 호출합니다. 이는 갱신된 `clock_task`값을 기반으로 현재 실행중인 태스크가 이전 정산 이후 실제로 동작한 시간(`clock_task` - `exec_start`)을 계산하고 이를 `cgroup cpu.stat`에 실제 반영합니다.

```C
static void update_curr(struct cfs_rq *cfs_rq)
{
	struct sched_entity *curr = cfs_rq->curr;
	s64 delta_exec;
   [...]
	delta_exec = update_curr_se(rq_of(cfs_rq), curr);
   [...]
	if (entity_is_task(curr))
		update_curr_task(task_of(curr), delta_exec);
   [...]
}

static s64 update_curr_se(struct rq *rq, struct sched_entity *curr)
{  
   /* rq-clock_task를 반환함 */
	u64 now = rq_clock_task(rq);
	s64 delta_exec;

	delta_exec = now - curr->exec_start;

	curr->exec_start = now;
	curr->sum_exec_runtime += delta_exec;

	return delta_exec;
}
```

`update_curr_se` 함수를 통해 현재 시간 (`rq->clock_task`)에서 이전 정산때의 시간 `curr->exec_start`값을 빼 `delta_exec`값을 구합니다. 이때 `delta_exec`를 현재 태스크(curr)의 `sum_exec_runtime` 누적 실행시간 필드에 그대로 더합니다. 그리고 `exec_start`를 `now`로 세팅합니다. 

```C
static inline void update_curr_task(struct task_struct *p, s64 delta_exec)
{
   [...]
	cgroup_account_cputime(p, delta_exec);
   [...]
}

static inline void cgroup_account_cputime(struct task_struct *task,
					  u64 delta_exec)
{
   [...]
	if (cgroup_parent(cgrp))
		__cgroup_account_cputime(cgrp, delta_exec);
}

void __cgroup_account_cputime(struct cgroup *cgrp, u64 delta_exec)
{
	struct cgroup_rstat_cpu *rstatc;
	unsigned long flags;

	rstatc = cgroup_base_stat_cputime_account_begin(cgrp, &flags);
	rstatc->bstat.cputime.sum_exec_runtime += delta_exec;
	cgroup_base_stat_cputime_account_end(cgrp, rstatc, flags);
}
```

`update_curr_task` 함수는 내부적으로 `cgroup_account_cputime`, `__cgroup_account_cputime` 함수를 호출하여 cgroup내 `cpu.stat` 값을 작성합니다.

> 값 작성시, sum_exec_runtime(= usage_usec)만 작성합니다. `user_usec`, `system_usec`은 `account_process_tick`함수 및 추후 스케일링 작업에서 작성됩니다.

이는 추후 아래 명령어로(`cat`) `cpu.stat` 필드를 확인했을 때 `user_usec`, `system_usec`, **`usage_usec`** 필드에 반영됩니다. 

즉, 호스트로부터 `vCPU`를 빼앗겨 지연된 시간(`steal time`)만큼 포함된 상태에서 `usage_usec` 필드에 값이 기록되는것을 확인할 수 있었습니다. 

그래서 만약 내 컨테이너 프로세스가 정해진 일을 3ms를 사용해서 끝내기에 30%정도 CPU 사용률을 기록하는 시스템이 있다고 가정합니다. 이때 호스트가 vCPU를 빼앗아 2ms 정도 사용된다고 했을 때(**뺏긴 2ms가 컨테이너가 일하는 도중이여야합니다!**) steal time을 정확하게 주는 시스템이라면 내 컨테이너 프로세스의 CPU 사용률은 그대로 30%일것입니다. 하지만, `CONFIG_PARAVIRT_TIME_ACCOUNTING` 커널 컨피그가 기본적으로 켜져있지 않기 때문에 분자값 (usage_usec)의 값이 3ms에서 지연된(steal time) 시간만큼 더해져 5ms로 판단할것이고 이는 즉, 50%의 CPU 사용률로 `착시`가 발생하여 보일것입니다.

> 다만, 컨테이너가 돌고 있는 도중에 뺏긴 2ms로 가정합니다. vCPU가 HLT로 잠들어있는 상태를 가정하지 않습니다.

> 분자의 시간만 steal_time을 계산하냐 안하냐에 결정되고 분모(wall time) 즉, 벽시계(시스템 시간)은 호스트로부터 vCPU를 뺏겨도 하드웨어 카운터인 TSC가 지속적으로 갱신되기때문에 누락되지않습니다.

|                         | steal 페이지 | `PARAVIRT_TIME_ACCOUNTING` | 컨테이너 usage |
| ----------------------- | :----------: | :------------------------: | :------------: |
| VM-B                    |     없음     |             no             |     59.9%      |
| VM-A (Ubuntu 기본 커널) |     있음     |             no             |   **59.9%**    |
| VM-A (재빌드 커널)      |     있음     |            yes             |     29.5%      |

#### cat cpu.stat?

이전에 `account_process_tick`함수 내에서 `user_usec`값과 `system_usec` 값을 계산할 때 `steal time`을 제외한 값으로 저장했는데 왜 보일땐 `steal time`을 계산하지 않은것처럼 보일까요. 

이는 `cpu.stat`을 읽는 방식에 달렸습니다. `cpu.stat`는 일반적인 파일이 아닌 cgroup 데이터이기 때문에 파일처럼 데이터가 쓰이지 않습니다. 사용자가 `cat`이라는 명령어로 해당 파일을 볼 때 저장된 데이터를 `flush`하여 마치 파일에 쓰여진 데이터를 읽는것처럼 느껴집니다. `flush`할 때 `user_usec`, `system_usec`은 `sum_exec_runtime` 값을 기반으로 부족한 부분을 각각 차지한 비율만큼 확대(스케일링)합니다. 그렇기에 이전에 `steal time`을 제외하고 저장했다면 스케일링 과정에서 비율만큼 추가됩니다. 

### 그림으로 표현하자면?

![alt text](image-4.png)

## 마무리

라이브 서비스를 운영하다보면 수치가 정상적이지만 특정 노드에서 배포된 컨테이너들의 CPU 사용량만 갑자기 일시적으로 증가하는 현상을 볼 수 있습니다. 유저 수, 요청량등의 증가가 없는 상태에서 CPU 사용량이 증가했다면 이해하지 못한 상황일 수 있습니다. 이때는 호스트의 하이퍼바이저 또는 다른 프로세스에 의해 `vCPU`를 빼앗기지 않았는가를 추가적으로 살펴볼 여지가 있습니다. 

기본적으로 `CONFIG_PARAVIRT_TIME_ACCOUNTING` 커널 컨피그는 꺼져있지만 `CONFIG_PARAVIRT` 값은 켜져있기에 노드의 CPU 사용량에서 `steal time`을 계산하면 됩니다. 그리고 클라우드 제공사마다 다르겠지만 물리장비에서 배포된 VM들의 vCPU를 오버커밋하는 경우가 발생할 수 있는데 이 또한 확인할 필요가 존재합니다. 현재 실험은 호스트가 VM에 영향을 주는 방식으로 테스트를 진행했지만 다른 예제로는 노드내 `CPU Limit`이 설정되지 않은 컨테이너가 다른 컨테이너의 CPU 사용량에 영향을 줄 수 있는가 또한 눈여겨볼 사항입니다.

컨테이너 CPU 사용량 분석하려고 하드웨어 장치 인터럽트까지 간? 이상한 케이스였지만 재밌는 분석이였습니다.

