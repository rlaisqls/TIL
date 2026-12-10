Falco는 커널에서 시스템 콜 이벤트를 모아 사용자 공간의 규칙 엔진과 대조하고, 규칙에 걸린 동작을 알림으로 내보내는 런타임 위협 탐지 도구이다. 2016년 Sysdig가 공개했고 2024-02-29에 CNCF graduated 프로젝트가 됐다([CNCF 발표](https://www.cncf.io/announcements/2024/02/29/cloud-native-computing-foundation-announces-falco-graduation/)). 아래 내용은 Falco 0.45.2와 함께 쓰는 falcosecurity/libs 0.26.1 기준이다.

## 구조

1. 커널 쪽 드라이버가 시스템 콜 이벤트를 링 버퍼에 쓴다.
2. libscap이 링 버퍼에서 이벤트를 읽는다.
3. libsinsp가 이벤트로 프로세스 테이블, fd 테이블, 컨테이너·Kubernetes 메타데이터 같은 상태를 유지하고, 이벤트에 그 상태를 붙인다.
4. 규칙 엔진이 이벤트마다 규칙 조건을 평가하고, 맞으면 알림을 출력 채널로 보낸다.

판정은 모두 4단계, 즉 사용자 공간에서 한다. 커널에서 거르는 것은 어떤 시스템 콜을 수집할지뿐이다. 드라이버는 `interesting_syscalls_table` 배열 맵을 보고 관심 없는 시스템 콜이면 바로 반환한다([maps.h](https://github.com/falcosecurity/libs/blob/cea7e1d4fa6f64d3855a8e37d784088ae4846891/driver/modern_bpf/maps/maps.h#L144-L151)). 이 목록은 활성화된 규칙이 참조하는 시스템 콜과 libsinsp가 상태를 만드는 데 필요한 시스템 콜(`clone`, `execve`, `close` 등)을 합친 것이다([falco.yaml의 `base_syscalls` 설명](https://github.com/falcosecurity/falco/blob/7625e203c17c88c91fa1b1b8e2937907f22a1523/falco.yaml#L1294-L1322)). 인자 값으로 거르지 않는 이유는 규칙 조건이 `proc.pname`, `container.image.repository`처럼 여러 이벤트를 모아 사용자 공간에서 만든 상태를 참조하기 때문으로 보인다(추론).

## 드라이버

0.45.2에서 쓸 수 있는 엔진은 `kmod`, `modern_ebpf`, `replay`(캡처 파일 재생), `nodriver`(플러그인만 사용)이다([configuration.cpp](https://github.com/falcosecurity/falco/blob/7625e203c17c88c91fa1b1b8e2937907f22a1523/userspace/falco/configuration.cpp#L240-L247)).

| 드라이버 | 상태 | 요구 사항 |
|---|---|---|
| modern eBPF | 0.38.0부터 기본값이다. 배포되는 `falco.yaml`도 `engine.kind: modern_ebpf`이다. | BPF ring buffer와 BTF. 보통 커널 5.8 이상이다. |
| 커널 모듈 | 계속 지원한다. | x86_64·aarch64 커널 3.10 이상. 커널 버전마다 미리 빌드한 `.ko`를 받거나 헤더로 빌드한다. |
| legacy eBPF probe | 0.43.0에서 deprecated, 0.44.0에서 삭제됐다. | 커널 헤더로 커널마다 빌드했다. |

근거는 [Kernel Events](https://falco.org/docs/concepts/event-sources/kernel/) 문서와 [CHANGELOG](https://github.com/falcosecurity/falco/blob/7625e203c17c88c91fa1b1b8e2937907f22a1523/CHANGELOG.md)이다. 같은 0.44.0에서 gVisor 엔진과 gRPC 출력도 삭제됐다.

modern eBPF probe는 [BTF](../../../OS/linux/BPF/BTF.md) 기반 CO-RE로 한 번 컴파일해 Falco 바이너리에 넣어 두므로, 노드마다 드라이버를 받거나 빌드할 필요가 없다. 커널 모듈은 커널 버전마다 산출물이 따로 있어야 하지만 오래된 커널에서도 돈다. 기본값이 바뀐 것도 이 배포 부담 때문으로 보인다(추론). 이벤트는 [BPF ring buffer](../../../OS/linux/BPF/BPF%20ring%20buffer.md)로 보내는데, CPU마다 하나씩 두지 않고 기본으로 CPU 2개가 버퍼 하나를 나눠 쓴다(`cpus_for_each_buffer: 2`). 링 버퍼를 `BPF_MAP_TYPE_ARRAY_OF_MAPS`에 담아 두어 이 비율을 설정으로 바꿀 수 있다([maps.h](https://github.com/falcosecurity/libs/blob/cea7e1d4fa6f64d3855a8e37d784088ae4846891/driver/modern_bpf/maps/maps.h#L226-L246)).

### 진입 이벤트와 TOCTOU

libs 0.26.1의 modern eBPF 드라이버에는 `tp_btf/sys_exit` 디스패처만 있다. 디스패처가 시스템 콜 번호로 걸러 낸 뒤 시스템 콜별 프로그램으로 tail call한다([syscall_exit.bpf.c](https://github.com/falcosecurity/libs/blob/cea7e1d4fa6f64d3855a8e37d784088ae4846891/driver/modern_bpf/programs/attached/dispatchers/syscall_exit.bpf.c#L181-L260)). 예전에는 `sys_enter`와 `sys_exit` 이벤트를 모두 보냈다. 진입 이벤트를 없앤 것은 2024-09 제안서에 따른 것이다. 제안서는 진입 이벤트가 종료 이벤트보다 더 주는 정보가 없고, 이벤트 수를 절반으로 줄이면 사용자 공간이 이벤트를 덜 놓친다는 이유를 들었다([proposal](https://github.com/falcosecurity/libs/blob/cea7e1d4fa6f64d3855a8e37d784088ae4846891/proposals/20240901-disable-support-for-syscall-enter-events.md)).

진입 시점의 인자가 필요한 경우는 [TOCTOU](../../../OS/linux/System%20call/TOCTOU.md) 대응이다. 2021년 DEF CON 29의 Phantom attack은 Falco의 tracing 프로그램이 사용자 메모리의 경로 인자를 직접 읽는다는 점을 노렸다. Falco가 값을 읽는 시점과 커널이 그 메모리를 쓰는 시점 사이에 다른 스레드가 내용을 바꾸면, Falco가 본 경로와 커널이 연 파일이 달라진다(CVE-2021-33505, 0.29.1 미만 영향, [발표 자료](https://media.defcon.org/DEF%20CON%2029/DEF%20CON%2029%20presentations/Rex%20Guo%20Junyuan%20Zeng%20-%20Phantom%20Attack%20-%20%20Evading%20System%20Call%20Monitoring.pdf)). 지금 드라이버는 `connect`, `open`, `openat`, `openat2`, `creat`만 따로 `sys_enter_<syscall>` tracepoint에 붙여 진입 시점 값을 함께 보낸다([toctou_mitigation](https://github.com/falcosecurity/libs/blob/cea7e1d4fa6f64d3855a8e37d784088ae4846891/driver/modern_bpf/programs/attached/events/toctou_mitigation/README.md)). 제안서는 장기적으로 시스템 콜 훅 대신 커널 내부 훅에 붙여야 한다고 적었지만, 드라이버는 아직 tracepoint만 쓴다.

## 규칙

규칙 파일은 YAML이고 rule, macro, list로 이루어진다. 컨테이너 안에서 셸이 실행되면 경고하는 문서 예시이다([Basic Elements of Falco Rules](https://falco.org/docs/concepts/rules/basic-elements/)).

```yaml
- rule: shell_in_container
  desc: notice shell activity within a container
  condition: >
    (evt.type in (execve, execveat)) and
    container.id != host and
    proc.name = bash
  output: >
    shell in a container |
    user=%user.name container_id=%container.id container_name=%container.name
    shell=%proc.name parent=%proc.pname cmdline=%proc.cmdline
  priority: WARNING
```

- **condition** 이벤트 필드에 대한 불리언 식이다. `evt.type`으로 지정한 시스템 콜이 수집 목록에 들어가고, `evt.type`이 없는 규칙에는 Falco가 경고를 낸다.
- **priority** 규칙의 평가 순서가 아니라 알림의 심각도이다. 평가 순서는 규칙을 정의한 순서로 정해진다.
- **macro, list** 조건 조각과 값 목록에 이름을 붙여 재사용한다. 기본 규칙의 macro를 덮어써 환경에 맞게 오탐을 줄인다.
- **exceptions** 규칙을 고치지 않고 특정 조합을 예외로 둔다.

알림은 stdout, 파일, syslog, 프로그램 실행, HTTP(S)로 내보낸다. 그 밖의 시스템(Slack, SIEM 등)으로는 Falcosidekick이 전달한다([Falco Outputs](https://falco.org/docs/concepts/outputs/)).

## 대응

Falco 자체는 이벤트를 막지 않는다. 알림을 받아 대응하려면 Falco Talon 같은 별도 도구를 쓴다. Talon은 Falco 알림의 규칙 이름·priority·태그에 따라 pod 종료, NetworkPolicy 생성 같은 action을 실행한다([Falco Talon Concepts](https://falco-talon.github.io/docs/concepts)). 이 대응은 시스템 콜이 끝나고, 이벤트가 사용자 공간까지 올라와 규칙에 걸리고, 알림이 Talon을 거쳐 Kubernetes API에 닿은 뒤에야 일어난다. 그래서 침입을 알아채고 피해를 줄이는 데는 쓸 수 있지만, 그 시스템 콜 자체를 막지는 못한다.

## Tetragon과 비교

| 기준 | Falco | [Tetragon](./Tetragon.md) |
|---|---|---|
| 주 목적 | 탐지와 알림 | 관찰과 커널 안 강제 |
| 판정 위치 | 사용자 공간 규칙 엔진 | BPF 프로그램 안의 selector |
| 커널에서 거르는 것 | 수집할 시스템 콜 종류 | 인자, 바이너리, namespace, pod 등 selector 조건 전체 |
| 훅 | 시스템 콜 종료 tracepoint와 일부 진입 tracepoint, 스케줄러·페이지 폴트 tracepoint | 정책이 고르는 임의의 kprobe, LSM 훅, tracepoint, uprobe |
| 대응 | 알림. 차단은 Talon 등 외부 도구가 사후에 한다. | `Sigkill`, `Override`로 시스템 콜 안에서 막는다. |
| 규칙 작성 | 시스템 콜과 상태 필드로 쓰는 조건식. 커뮤니티 기본 규칙이 많다. | 훅할 커널 함수와 인자 타입을 직접 고른다. 커널을 알아야 한다. |

Falco는 "무엇이 수상한가"를 넓은 규칙 세트와 풍부한 상태로 판단하는 데 강하고, Tetragon은 범위가 좁더라도 확실히 막아야 하는 동작을 커널 안에서 끊는 데 강하다. 판정을 사용자 공간에 두면 복잡한 조건을 쓸 수 있지만 대응이 늦고, 커널에 두면 즉시 막을 수 있지만 BPF 프로그램 크기 한도 때문에 조건이 단순해야 한다.

---
참고

- <https://falco.org/docs/concepts/event-sources/kernel/>
- <https://falco.org/docs/concepts/rules/basic-elements/>
- <https://falco.org/docs/concepts/outputs/>
- <https://github.com/falcosecurity/falco/releases/tag/0.45.2>
- <https://github.com/falcosecurity/libs/blob/cea7e1d4fa6f64d3855a8e37d784088ae4846891/proposals/20240901-disable-support-for-syscall-enter-events.md>
- <https://media.defcon.org/DEF%20CON%2029/DEF%20CON%2029%20presentations/Rex%20Guo%20Junyuan%20Zeng%20-%20Phantom%20Attack%20-%20%20Evading%20System%20Call%20Monitoring.pdf>
- <https://falco-talon.github.io/docs/concepts>
