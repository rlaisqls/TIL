Beyla는 Grafana Labs가 만든 eBPF 기반 zero-code 자동 계측 도구이다. 애플리케이션 코드, 설정, 실행 명령을 바꾸지 않고 HTTP·gRPC·데이터베이스 요청을 관찰해 OpenTelemetry trace와 RED(Rate, Errors, Duration) 메트릭을 만든다. 2025년 OpenTelemetry에 기증되어 OpenTelemetry eBPF Instrumentation(OBI)이 됐고, 지금의 Beyla는 OBI 코드를 가져다 Grafana 전용 기능을 얹은 배포판이다. 아래 내용은 Beyla v3.46.0과 OBI v1.0.0 기준이다.

OpenTelemetry SDK로 계측하려면 의존성을 추가하고 코드를 고치고 다시 배포해야 한다. Java는 에이전트로 바이트코드를 바꿔 자동 계측할 수 있지만, Go·Rust 같은 컴파일 언어에는 그런 런타임 훅이 없다. Grafana는 재컴파일 없이 컴파일 언어의 애플리케이션 메트릭을 얻으려고 Beyla를 만들었고, 1.0을 2023-11에 냈다([기증 발표](https://grafana.com/blog/2025/05/07/opentelemetry-ebpf-instrumentation-beyla-donation/)).

프로세스 밖에서 계측하면 SDK가 볼 수 없는 구간도 잰다. SDK는 보통 핸들러 함수의 시작과 끝을 재지만, Beyla는 커널의 connect·receive·write·close 함수와 Go 런타임에 훅을 걸어 요청이 큐에서 기다린 시간까지 포함한 서버 쪽 전체 시간을 잰다. 그래서 서버 span 아래에 대기 시간 span과 핸들러 처리 span을 나눠 붙인다([Measuring total request times](https://grafana.com/docs/beyla/latest/traces/requesttime/)).

## 계측 방식

Beyla는 두 층에서 이벤트를 모은다.

- **프로토콜 수준** 언어와 상관없이 `tcp_sendmsg`, `tcp_recvmsg`, `sock_recvmsg` 같은 커널 함수에 [kprobe와 kretprobe](../../OS/linux/kprobe와%20kretprobe.md)를 걸고, 오가는 바이트를 파싱해 HTTP/1.x, HTTP/2, gRPC, MySQL, PostgreSQL, Redis, Kafka 등을 알아본다. TLS 트래픽은 커널에서 암호문만 보이므로 `libssl`의 `SSL_read`, `SSL_write` 같은 함수에 uprobe를 걸어 암호화 전 평문을 읽는다([generictracer.go](https://github.com/open-telemetry/opentelemetry-ebpf-instrumentation/blob/d23be0d6b709c7e7047067c7e32c2500deee51dd/pkg/internal/ebpf/generictracer/generictracer.go#L431)).
- **라이브러리 수준** Go 1.17 이상으로 빌드한 바이너리는 `net/http`, `google.golang.org/grpc`, `database/sql`, `go-redis` 같은 라이브러리 함수에 uprobe를 건다([SUPPORT_MATRIX.md](https://github.com/open-telemetry/opentelemetry-ebpf-instrumentation/blob/d23be0d6b709c7e7047067c7e32c2500deee51dd/SUPPORT_MATRIX.md)). goroutine 단위로 요청을 따라가므로 서버 요청 처리 중에 나간 HTTP·DB 호출을 그 요청의 자식 span으로 잇는다.

Go 함수의 반환은 uretprobe로 잡지 않는다. OBI는 함수 안의 `RET` 명령 위치를 모두 찾아 각각에 uprobe를 걸고, 코드 주석에는 Go의 linkage가 비표준이라 uretprobe를 쓸 수 없다고만 적혀 있다([instructions.go](https://github.com/open-telemetry/opentelemetry-ebpf-instrumentation/blob/d23be0d6b709c7e7047067c7e32c2500deee51dd/pkg/internal/goexec/instructions.go#L108-L111)). uretprobe는 스택에 있는 반환 주소를 트램펄린 주소로 바꿔 두는데, Go는 goroutine 스택이 자랄 때 스택을 통째로 다른 곳에 복사하므로 바꿔 둔 반환 주소가 어긋난다는 것이 흔히 드는 설명이다(추론). 구조체 필드 오프셋은 바이너리의 DWARF에서 읽고, 디버그 정보가 없으면 라이브러리 버전별로 미리 모아 둔 `offsets.json`에서 찾는다([structmembers.go](https://github.com/open-telemetry/opentelemetry-ebpf-instrumentation/blob/d23be0d6b709c7e7047067c7e32c2500deee51dd/pkg/internal/goexec/structmembers.go#L800-L826)).

## trace와 메트릭

BPF 프로그램이 요청의 시작·끝 시각과 프로토콜 정보를 사용자 공간으로 보내면, Beyla가 요청 단위로 span을 만들고 같은 정보로 메트릭을 집계한다. 메트릭 이름은 OpenTelemetry semantic convention을 따른다. 예를 들어 서버 응답 시간은 `http.server.request.duration` 히스토그램이고 Prometheus로 내보내면 `http_server_request_duration_seconds`가 된다([Beyla exported metrics](https://grafana.com/docs/beyla/latest/metrics/)). 내보내는 방식은 OTLP와 Prometheus 스크레이프 엔드포인트 두 가지이다.

서비스 사이를 잇는 분산 trace는 trace context를 다음 요청에 실어야 만들어진다. 이 기능(`context_propagation`)은 기본으로 꺼져 있고 세 가지 방법이 있다([Distributed traces with Beyla](https://grafana.com/docs/beyla/latest/traces/), [Context Propagation Architecture](https://github.com/open-telemetry/opentelemetry-ebpf-instrumentation/blob/d23be0d6b709c7e7047067c7e32c2500deee51dd/devdocs/context-propagation.md)).

| 방법 | 동작 | 제약 |
|---|---|---|
| `headers` | 소켓을 sockmap에 넣고 `sk_msg` 프로그램이 평문 HTTP 요청에 W3C `traceparent` 헤더를 끼워 넣는다. | SDK로 계측한 서비스와도 통한다. 들어오는 헤더를 `bpf_loop`로 파싱하므로 커널 5.17 이상이 필요하다. 암호화된 트래픽에는 넣을 수 없다. |
| `tcp` | trace ID와 span ID를 TCP 옵션(kind 25)에 싣는다. | 양쪽을 모두 Beyla/OBI가 계측해야 한다. 연결을 끊고 다시 맺는 L7 프록시나 로드 밸런서를 지나면 사라지고, 일부 미들박스는 모르는 옵션이 붙은 세그먼트를 리셋한다. |
| Go 라이브러리 | Go의 헤더 쓰기 함수에 uprobe를 걸고 `bpf_probe_write_user`로 프로세스 메모리에 헤더를 쓴다. | HTTPS·HTTP/2·gRPC도 된다. 커널이 lockdown `integrity` 모드면(Secure Boot에서 흔하다) 이 헬퍼를 쓸 수 없다. |

TCP 옵션은 연결 단위라서 스트림 여러 개가 한 연결을 나눠 쓰는 HTTP/2와 gRPC에는 쓰지 않는다.

## 한계

- **span 단위** 요청과 응답 사이만 보므로 애플리케이션 내부 함수의 span은 만들지 않는다. 중요한 내부 구간은 SDK로 직접 span을 추가해야 한다([Requirements](https://grafana.com/docs/beyla/latest/requirements-and-security/requirements/)).
- **스레드를 옮겨 다니는 런타임** 문서는 reactive Java처럼 한 요청이 여러 스레드를 오가는 프레임워크에는 Beyla trace를 쓰지 말라고 한다. span이 올바른 trace에 붙지 않고 따로 떨어져 나온다([Compare Beyla and OpenTelemetry SDKs](https://grafana.com/docs/beyla/latest/introduction/beyla-and-opentelemetry-sdks/)). 비Go 언어는 요청을 처리 중인 스레드로 span을 잇기 때문으로 보인다(추론). Python `asyncio`와 .NET에도 제약이 있다.
- **시작 전 상태** Beyla가 뜨기 전에 만든 prepared statement는 쿼리 문자열을 놓칠 수 있고, 미리 맺어진 gRPC 연결은 메서드 이름이 `*`로 나올 수 있다([SUPPORT_MATRIX.md](https://github.com/open-telemetry/opentelemetry-ebpf-instrumentation/blob/d23be0d6b709c7e7047067c7e32c2500deee51dd/SUPPORT_MATRIX.md)).
- **TLS** Go가 아닌 프로세스의 TLS 트래픽에는 헤더를 넣을 수 없어 TCP 옵션만 남는다([SUPPORT_MATRIX.md](https://github.com/open-telemetry/opentelemetry-ebpf-instrumentation/blob/d23be0d6b709c7e7047067c7e32c2500deee51dd/SUPPORT_MATRIX.md)).
- **실행 환경** 커널 5.8 이상과 BTF가 필요하다(eBPF를 백포트한 RHEL 8 계열 4.18은 예외). root가 아니면 `CAP_BPF`, `CAP_PERFMON`, `CAP_SYS_PTRACE` 등이 필요하고, context propagation에는 `CAP_NET_ADMIN`이 더 필요하다.

## OBI

1. 2025-05-07 GrafanaCON에서 Grafana가 Beyla 코드를 OpenTelemetry 저장소에 처음 올렸다고 발표했다. 새 이름은 OpenTelemetry eBPF Instrumentation이다([기증 발표](https://grafana.com/blog/2025/05/07/opentelemetry-ebpf-instrumentation-beyla-donation/)).
2. 2025-08 Beyla 2.5가 처음으로 OBI 저장소의 코드 대부분을 vendoring했다([Beyla 2.5](https://grafana.com/blog/2025/08/04/building-on-the-foundation-of-opentelemetry-ebpf-instrumentation-what-s-new-in-grafana-beyla-2-5/)).
3. OBI는 2025-10-30에 v0.1.0, 2026-10-30에 첫 안정 버전 v1.0.0을 냈다([OBI releases](https://github.com/open-telemetry/opentelemetry-ebpf-instrumentation/releases)).

지금 계측 코드는 OBI 저장소에 있고, Beyla는 그것을 라이브러리로 가져다 쓴다. Beyla v3.46.0은 OBI 저장소를 git 서브모듈(`.obi-src`)로 넣고 `go.mod`의 `replace`로 `go.opentelemetry.io/obi`를 그 경로에 연결한다([go.mod](https://github.com/grafana/beyla/blob/6b084addedeecbc7d68af3d8941fa4ce101ff722/go.mod#L5-L9)). 이 서브모듈이 가리키는 커밋(`965f451`, 2026-11-30)은 OBI main의 커밋이고, GitHub compare로 보면 v1.0.0 태그에 없는 커밋 355개를 더 담고 있다. Beyla가 OBI 릴리스를 기다리지 않고 main을 따라가므로 새 기능이 Beyla에 먼저 들어간다.

Grafana 문서가 정리한 차이는 다음과 같다([Compare Beyla and OBI](https://grafana.com/docs/beyla/latest/beyla-and-obi/compare/)).

- **기능** OBI에 있는 기능은 모두 Beyla에도 있다. Beyla는 Grafana Cloud 연결 설정, 계측 대상 프로세스의 CPU·메모리·네트워크 메트릭, 계측 없이 서비스와 언어만 찾는 survey 모드, Grafana Alloy 컴포넌트, Tempo의 클러스터 간 service graph를 더한다.
- **설정** 둘 다 Config v1 YAML을 쓴다. 환경 변수 접두어는 Beyla가 `BEYLA_`, OBI가 `OTEL_EBPF_`이고, Beyla는 OBI에서 온 설정에 한해 두 접두어를 모두 받는다. OBI는 OpenTelemetry declarative configuration 구조를 따르는 Config v2를 권장한다.
- **메트릭 이름** semantic convention이 아직 없는 메트릭은 Beyla가 `beyla_`, OBI가 `obi_` 접두어를 붙인다(`beyla_network_flow_bytes_total`과 `obi_network_flow_bytes_total`).

OBI는 OpenTelemetry Collector 안에서 receiver(`obi`)로도 돌릴 수 있다. 이 receiver는 v1.0.0과 별개로 v0 버전대로 릴리스된다([v1.0.0 릴리스 노트](https://github.com/open-telemetry/opentelemetry-ebpf-instrumentation/releases/tag/v1.0.0), [factory.go](https://github.com/open-telemetry/opentelemetry-ebpf-instrumentation/blob/d23be0d6b709c7e7047067c7e32c2500deee51dd/collector/factory.go#L14-L25)). Grafana 생태계를 쓰지 않으면 OBI를 바로 쓰고, 프로세스 메트릭 같은 빈 부분은 Collector의 다른 컴포넌트로 채우면 된다.

같은 eBPF 기반 관측 도구인 [DeepFlow](./deepflow/DeepFlow.md)는 네트워크 흐름과 프로파일링까지 한 플랫폼에서 다루고 자체 저장소를 둔다. Beyla는 계측과 내보내기만 맡고 저장과 조회는 OpenTelemetry 호환 백엔드에 맡긴다.

---
참고

- <https://grafana.com/docs/beyla/latest/beyla-and-obi/compare/>
- <https://grafana.com/docs/beyla/latest/traces/>
- <https://grafana.com/docs/beyla/latest/requirements-and-security/requirements/>
- <https://grafana.com/blog/2025/05/07/opentelemetry-ebpf-instrumentation-beyla-donation/>
- <https://grafana.com/blog/2025/08/04/building-on-the-foundation-of-opentelemetry-ebpf-instrumentation-what-s-new-in-grafana-beyla-2-5/>
- <https://github.com/open-telemetry/opentelemetry-ebpf-instrumentation/releases/tag/v1.0.0>
- <https://github.com/open-telemetry/opentelemetry-ebpf-instrumentation/blob/d23be0d6b709c7e7047067c7e32c2500deee51dd/SUPPORT_MATRIX.md>
