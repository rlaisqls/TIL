Tetragon은 Cilium 프로젝트가 만든 eBPF 기반 런타임 보안 도구이다. 커널 함수, tracepoint, LSM 훅, 사용자 공간 함수에 BPF 프로그램을 붙여 프로세스 실행·파일 접근·네트워크 활동을 관찰하고, 정책에 맞는 동작을 커널 안에서 바로 걸러 내거나 막는다. 아래 내용은 v1.8.0 기준이다.

## 커널 내 판정

사용자 공간 에이전트가 탐지를 맡으면 순서가 이렇다. BPF 프로그램이 이벤트를 [BPF ring buffer](../../../OS/linux/BPF/BPF%20ring%20buffer.md)에 넣고, 에이전트가 읽어 규칙과 대조한 뒤, 걸리면 프로세스를 죽인다. 에이전트가 판정하는 동안에도 대상 프로세스는 계속 실행되므로, 프로세스를 죽일 때쯤이면 그 시스템 콜은 대개 끝났고 다음 시스템 콜까지 실행했을 수 있다. 검사(check)한 상태와 대응(use)하는 시점의 상태가 어긋난다는 점에서 [TOCTOU](../../../OS/linux/System%20call/TOCTOU.md)와 같은 구조이다.

Tetragon은 필터와 대응을 BPF 프로그램 안에서 실행한다. 문서는 이렇게 설명한다([Kubernetes Identity Aware Policies](https://tetragon.io/docs/concepts/tracing-policy/k8s-filtering/)). 커널 안에서 걸러 내면 애플리케이션은 그 시스템 콜을 끝내지 못하지만, 사용자 공간에서 대응하면 일이 끝난 뒤에야 반응한다. 관찰만 할 때도 이득이 있다. `read`·`write`처럼 자주 일어나는 이벤트를 전부 사용자 공간으로 복사하지 않고 조건에 맞는 것만 올리므로 컨텍스트 스위치와 깨우기 비용이 줄어든다([Overview](https://tetragon.io/docs/overview/)).

### 훅 위치와 TOCTOU

커널 안에서 판정해도 TOCTOU가 사라지지는 않는다. 시스템 콜 진입점에 훅을 걸고 경로 문자열처럼 사용자 메모리를 가리키는 인자를 읽으면, 그 뒤 커널이 같은 메모리를 다시 복사하기 전에 다른 스레드가 내용을 바꿀 수 있다. Tetragon 문서는 이 경우 `security_` LSM 훅처럼 데이터가 커널로 복사된 뒤에 불리는 함수를 쓰라고 권한다([Hook points](https://tetragon.io/docs/concepts/tracing-policy/hooks/)). 아래 예시도 `open` 계열 시스템 콜이 아니라 새 fd를 fd 테이블에 설치하는 커널 함수 `fd_install`에 훅을 건다. 이 함수는 이미 열린 `struct file`을 인자로 받는다.

## TracingPolicy

정책은 `TracingPolicy` 커스텀 리소스로 쓴다. 훅 지점 하나에 selector 목록을 붙이는 구조이고, selector는 커널 안에서 평가할 필터와 걸렸을 때 실행할 action으로 이루어진다([Tracing Policy](https://tetragon.io/docs/concepts/tracing-policy/)). Kubernetes가 없어도 `tetra` CLI(gRPC)나 `--tracing-policy` 플래그로 같은 YAML을 적재한다.

`/tmp/tetragon` 파일에 fd를 만드는 프로세스를 `SIGKILL`로 죽이는 문서 예시이다([Example](https://tetragon.io/docs/concepts/tracing-policy/example/)). 문서는 하드 링크로 우회할 수 있으니 실제 접근 제어에 쓰지 말라고 경고한다.

```yaml
apiVersion: cilium.io/v1alpha1
kind: TracingPolicy
metadata:
  name: "fd-install"
spec:
  kprobes:
  - call: "fd_install"
    syscall: false
    args:
    - index: 0
      type: "int"
    - index: 1
      type: "file"      # struct file에서 경로를 꺼내 비교한다
    selectors:
    - matchArgs:
      - index: 1
        operator: "Equal"
        values:
        - "/tmp/tetragon"
      matchActions:
      - action: Sigkill
```

- **훅 종류** `kprobes`, `fentry/fexit`, `tracepoints`, raw tracepoint, `uprobes`, USDT, `lsmhooks`(BPF LSM)를 쓴다. kprobe는 커널 버전마다 함수가 바뀔 수 있어 이식성이 낮다. 동작 방식은 [kprobe와 kretprobe](../../../OS/linux/kprobe와%20kretprobe.md)에 정리했다.
- **필터** 인자(`matchArgs`), 반환값, PID, 바이너리(`matchBinaries`), 부모 바이너리, namespace, capability 등으로 거른다. `TracingPolicyNamespaced`나 pod 레이블 필터도 커널 안에서 평가한다.
- **selector 한도** BPF 프로그램은 유한해야 하므로 selector는 정책당 5개, `matchArgs` 값은 4개까지이다. 값이 많으면 BPF 맵에 넣는 `InMap` 연산자를 쓴다([Selectors](https://tetragon.io/docs/concepts/tracing-policy/selectors/#limitations)).
- **정책 모드** `spec.options`의 `policy-mode`를 `monitor`로 두면 강제 action을 건너뛰고 이벤트만 남긴다. 같은 정책을 먼저 monitor로 돌려 오탐을 확인한 뒤 `tetra tp set-mode`로 enforce로 바꿀 수 있다([Enforcement Mode](https://tetragon.io/docs/concepts/tracing-policy/mode/)).

## 강제 방식

강제 방식은 시그널을 보내는 것과 반환값을 바꾸는 것 두 가지이다([Enforcement](https://tetragon.io/docs/concepts/enforcement/)).

- **Sigkill/Signal** `bpf_send_signal`로 현재 프로세스에 시그널을 보낸다. 프로세스는 동기적으로 종료되지만 진행 중인 작업이 취소되지는 않는다. 문서 예로 `write()` 안에서 `SIGKILL`을 보내도 데이터는 파일에 쓰일 수 있다.
- **Override** 함수를 실행하지 않고 지정한 에러를 돌려준다. 커널의 error injection 기능을 쓰므로 `CONFIG_BPF_KPROBE_OVERRIDE`가 필요하고, `ALLOW_ERROR_INJECTION()`이 붙은 함수(주로 시스템 콜)와 커널 5.7부터는 `security_` 훅에만 쓸 수 있다.

작업 자체를 막아야 하면 Override를 쓰거나 Signal과 함께 쓴다. 구현을 보면 selector를 평가하는 프로그램은 `override_tasks` 맵에 `pid_tgid`를 키로 에러 값을 넣기만 하고([generic_calls.h](https://github.com/cilium/tetragon/blob/a5a667837d4b1ecd9018797994bb4e39b98702e1/bpf/process/generic_calls.h#L870-L889)), 로더가 같은 함수에 따로 붙인 override 프로그램이 그 값을 꺼내 `bpf_override_return`을 호출한다([bpf_generic_kprobe.c](https://github.com/cilium/tetragon/blob/a5a667837d4b1ecd9018797994bb4e39b98702e1/bpf/process/bpf_generic_kprobe.c#L181-L193), [loader_linux.go](https://github.com/cilium/tetragon/blob/a5a667837d4b1ecd9018797994bb4e39b98702e1/pkg/sensors/program/loader_linux.go#L182-L211)). 설정에 따라 kprobe 대신 `fmod_ret` 프로그램으로 반환값을 바꾸기도 한다. 필터 프로그램은 tail call로 이어지는 여러 단계라서 반환값을 바꾸는 일을 진입 kprobe 하나에 몰아 둔 것으로 보인다(추론).

kprobe를 여러 개 빠르게 붙이는 multi kprobe가 없는 커널에서는 `NotifyEnforcer` action을 쓴다. 이 경우 Tetragon은 raw syscall tracepoint에 작은 enforcer 프로그램을 붙이고, 원래 정책은 enforcer에게 죽이거나 반환값을 바꾸라고 알린다.

## 이벤트 전달

이벤트는 커널 5.11 이상이면 BPF ring buffer로, 그보다 낮거나 `--use-perf-ring-buffer`를 주면 perf buffer로 사용자 공간에 보낸다([observer_linux.go](https://github.com/cilium/tetragon/blob/a5a667837d4b1ecd9018797994bb4e39b98702e1/pkg/observer/observer_linux.go#L86-L96), [config_linux.go](https://github.com/cilium/tetragon/blob/a5a667837d4b1ecd9018797994bb4e39b98702e1/pkg/config/config_linux.go#L187-L193)). 에이전트는 실행 이벤트로 만든 프로세스 캐시와 Kubernetes 메타데이터를 붙여 JSON 로그나 gRPC로 내보낸다. `GetUrl`, `DnsLookup` action은 이 단계에서 사용자 공간이 실행하므로 커널 안 대응과 시점이 다르다.

탐지 중심 도구와의 차이는 [Falco](./Falco.md)에 표로 정리했다.

---
참고

- <https://tetragon.io/docs/overview/>
- <https://tetragon.io/docs/concepts/enforcement/>
- <https://tetragon.io/docs/concepts/tracing-policy/hooks/>
- <https://tetragon.io/docs/concepts/tracing-policy/selectors/>
- <https://tetragon.io/docs/concepts/tracing-policy/k8s-filtering/>
- <https://github.com/cilium/tetragon/releases/tag/v1.8.0>
