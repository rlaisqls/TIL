Istio authorization은 메시 안에서 "누가 어느 워크로드의 무엇을 호출할 수 있는가"를 `AuthorizationPolicy` 리소스로 정하는 접근 제어이다. 사이드카로 붙은 Envoy가 요청을 받을 때마다 정책을 확인해 허용하거나 막아주기 때문에, 애플리케이션 코드에는 권한 검사가 들어가지 않는다.

적용 범위는 정책을 어느 namespace에 만들고 `selector`를 붙이느냐로 정해지는데, 루트 namespace(보통 `istio-system`)에 selector 없이 만들면 메시 전체에, 일반 namespace에 selector 없이 만들면 그 namespace 전체에, selector를 붙이면 매칭되는 워크로드에만 걸린다.

> 2020년 이전 자료에 나오는 `ClusterRbacConfig`, `ServiceRole`, `ServiceRoleBinding`은 v1alpha1 RBAC API이고, Istio 1.4에서 `AuthorizationPolicy`로 대체된 뒤 1.6부터는 아예 무시된다([Istio 1.6 Upgrade Notes](https://istio.io/latest/news/releases/1.6.x/announcing-1.6/upgrade-notes/)). 이 노트는 `security.istio.io/v1` 기준이다.

![image](https://github.com/rlaisqls/TIL/assets/81006587/dbb9146a-ffbf-48d5-8208-560772f0a939)

## 기본 동작

아무 정책도 붙지 않은 워크로드는 모든 요청을 받아준다. 그런데 그 워크로드에 `ALLOW` 정책이 하나라도 붙는 순간 기준이 뒤집혀서, 어느 규칙에도 걸리지 않는 요청은 전부 거부된다([Authorization Policy](https://istio.io/latest/docs/reference/config/security/authorization-policy/)). 경로 하나를 열어주려고 정책을 만들었을 뿐인데 그 워크로드의 나머지 경로까지 같이 막히는 일이 여기서 생긴다. 열어 줄 것을 하나 적는 순간 적지 않은 것은 전부 닫히니까 말이다.

반대로 `DENY` 정책만 붙여 두면 기본값은 그대로 허용이고, 규칙에 걸리는 요청만 막힌다.

## 평가 순서

한 워크로드에 여러 정책을 겹쳐 붙일 수 있고, action이 섞여 있으면 `CUSTOM` → `DENY` → `ALLOW` 순서로 본다.

<img width="386" alt="image" src="https://github.com/rlaisqls/TIL/assets/81006587/a5a4c4ee-6159-4639-b378-7e0233b9247d">

- **`CUSTOM`** 판정을 외부 authorization 서버에 넘긴다. 거기서 허용이 나와도 뒤의 `DENY`와 `ALLOW` 결과를 뒤집지는 못하므로, 모든 단계가 허용해야 요청이 통과한다.
- **`DENY`** `ALLOW`보다 먼저 보기 때문에, "이것만은 절대 안 된다"를 `ALLOW` 규칙이 아무리 넓어도 뚫리지 않게 못박을 수 있다.
- **`ALLOW`** 위의 기본 동작이 여기서 적용된다.
- **`AUDIT`** 허용·거부 판정에는 영향을 주지 않고 기록만 남긴다. 그나마도 로깅 플러그인을 따로 켜 두지 않으면 아무것도 기록되지 않는다.

## 정책 구성

정책은 `selector`, `action`, `rules` 세 부분으로 되어 있다.

- **`selector`** 정책을 걸 워크로드를 고른다. 비우면 namespace 전체이다.
- **`action`** `ALLOW`, `DENY`, `CUSTOM`, `AUDIT` 중 하나이다.
- **`rules`** 적용 규칙이다. `from`(요청하는 쪽), `to`(요청받는 쪽의 동작), `when`(그 밖의 조건)으로 나뉘고, 한 규칙 안에서는 셋이 모두 맞아야 하지만 `from` 아래 `source` 여러 개는 그중 하나만 맞으면 된다.

`foo` namespace의 `httpbin` v1 워크로드에 대해, `default` namespace의 `sleep` 서비스 계정이거나 `dev` namespace에서 온 `GET` 요청을, 그것도 JWT의 `iss` 클레임이 Google 계정일 때만 허용하는 예시이다.

```yaml
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
 name: httpbin
 namespace: foo
spec:
 selector:
   matchLabels:
     app: httpbin
     version: v1
 action: ALLOW
 rules:
 - from:
   - source:
       principals: ["cluster.local/ns/default/sa/sleep"]
   - source:
       namespaces: ["dev"]
   to:
   - operation:
       methods: ["GET"]
   when:
   - key: request.auth.claims[iss]
     values: ["https://accounts.google.com"]
```

## mTLS 전제

`principals`와 `namespaces`로 상대를 가리키는 규칙은 mTLS가 켜져 있어야 동작한다([Authorization Policy Conditions](https://istio.io/latest/docs/reference/config/security/conditions/)). 평문으로 들어온 요청에는 증명할 신원이 아예 없어서 매칭될 값이 없기 때문이다. `source.ip`는 평문에서도 쓸 수 있지만 IP는 신원이 아니라서 같은 노드의 다른 파드와 구분해주지 못한다.

그래서 principal 기반 규칙을 쓸 거면 `PeerAuthentication`을 `STRICT`로 두는 편이 안전하다. `PERMISSIVE`로 두면 평문 요청이 섞여 들어오는데, 그 요청들은 principal 규칙을 그냥 비껴가니까 말이다.

gRPC, HTTP, HTTPS, HTTP/2는 Envoy가 프로토콜을 알아보고 메서드나 경로 단위로 걸러주지만, 그 밖의 plain TCP는 포트와 신원으로만 규칙을 쓸 수 있다(문서의 plain TCP 예시도 MongoDB의 27017 포트와 서비스 계정 principal로만 되어 있다). HTTP 전용 필드를 TCP 워크로드에 적었을 때 무시되는지 정책 자체가 거부되는지는 확인하지 못했다.

---
참고

- <https://istio.io/latest/docs/reference/config/security/authorization-policy/>
- <https://istio.io/latest/docs/reference/config/security/conditions/>
- <https://istio.io/latest/docs/concepts/security/#authorization>
- <https://istio.io/latest/blog/2021/migrate-alpha-policy/>
- <https://istio.io/latest/news/releases/1.6.x/announcing-1.6/upgrade-notes/>
