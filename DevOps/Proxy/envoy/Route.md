Envoy의 route는 HTTP 요청을 어느 upstream cluster로 보낼지 정하는 규칙이다. 요청을 넘기지 않고 redirect나 직접 만든 응답으로 끝내게 할 수도 있다. route는 `RouteConfiguration > VirtualHost > Route` 순서로 들어 있고, 이 표(route table)는 HTTP connection manager가 들고 있다. 설정 파일에 직접 적거나 RDS(Route Discovery Service)로 받아 오는데, 전체 설정에서 어디에 들어가는지는 [Envoy](./Envoy.md)의 예시에서 볼 수 있다.

아래에서 직접 실행했다고 적은 결과는 모두 v1.40.2 기준이다.

## 매칭 순서

Envoy는 먼저 Host 헤더(HTTP/2에서는 `:authority`)로 virtual host 하나를 고르고, 그 안에서만 route를 찾는다. 두 단계는 고르는 기준이 서로 다르다.

- **virtual host** 적은 순서와 상관없이 더 구체적인 도메인이 이긴다. 정확한 이름(`www.foo.com`), 앞이 와일드카드인 이름(`*.foo.com`), 뒤가 와일드카드인 이름(`foo.*`), `*` 순서로 찾고, 같은 종류의 와일드카드끼리는 긴 쪽이 먼저이다. 도메인이 virtual host 사이에서 겹치면 설정을 아예 읽지 못한다.
- **route** 적은 순서대로 검사하다가 처음 맞은 것을 쓴다. 더 구체적인 route가 아래에 있어도 거기까지 내려가지 않으니, 좁은 조건을 위에 두고 `prefix: "/"` 같은 넓은 조건은 맨 아래에 두어야 한다.

그러면 route도 virtual host처럼 구체적인 것을 먼저 고르게 할 수는 없었을까? 규칙을 정하면 할 수는 있다. Kubernetes Gateway API의 HTTPRoute는 [우선순위를 명세로 정해 두었는데](https://github.com/kubernetes-sigs/gateway-api/blob/149be2f31cd2b156519ef6283d018e6cfc1885da/apis/v1/httproute_types.go), 완전 일치 path, 긴 prefix, method 조건, header 조건 개수, query 조건 개수 순서로 비교한다. 이를 구현한 Envoy Gateway는 이 기준에 따라 [route를 미리 정렬해서](https://github.com/envoyproxy/gateway/blob/a61286671d86143cc7a11e0d216d7ac75134cf2d/internal/gatewayapi/sort.go) Envoy에 넘겨준다. 즉 Envoy는 받은 순서만 따르고, 무엇이 더 구체적인지는 설정을 만드는 쪽이 정한다.

- 자동으로 정렬하면 넓은 prefix를 위에 적어 아래 route를 가리는 실수를 막아주지만, 순서를 직접 정할 수는 없게 된다. 정규식 path는 Gateway API도 우선순위를 구현체에 맡겨서, Envoy Gateway에는 [순서를 직접 정하게 해 달라는 이슈](https://github.com/envoyproxy/gateway/issues/4943)가 올라왔다.
- 순서대로 검사하면 비용이 route 수에 비례해 늘어난다. [공식 문서](https://www.envoyproxy.io/docs/envoy/v1.40.2/intro/arch_overview/advanced/matching/matching_api#sublinear-route-matching)는 route가 1,000개를 넘으면 지연이 문제가 될 수 있다고 보고, `routes` 대신 `matcher`에 trie나 해시맵으로 된 매칭 트리를 적는 방법을 제공한다.
- 기존 `routes`를 Envoy가 알아서 trie로 바꿔주지는 않는다. [이 문제를 다룬 이슈](https://github.com/envoyproxy/envoy/issues/6602)에서 메인테이너는 순서대로 검사하는 의미를 지키면서 최적화하기는 어렵다고 보았고, 매칭 방식을 제한한 설정을 따로 두자는 의견이 나왔다.

다만 Envoy가 처음에 왜 이 방식을 골랐는지 설명한 자료는 찾지 못했다. 2017년에 nginx의 최장 일치와 달라 헷갈린다는 [이슈](https://github.com/envoyproxy/envoy/issues/938)가 있었지만, 답변은 문서 링크뿐이었다.

고른 virtual host 안에 맞는 route가 없을 때는 어떻게 되는 걸까? 다른 virtual host로 넘어가지 않고 404로 끝난다. 다음은 `/health`를 와일드카드 쪽에만 둔 예시이다.

```yaml
virtual_hosts:
- name: wild
  domains: ["*.foo.com"]
  routes:
  - match: {path: "/health"}
    direct_response: {status: 200}
- name: api
  domains: ["api.foo.com"]
  routes:
  - match: {prefix: "/pre"}
    route: {cluster: api}
```

직접 실행해 보니 `b.foo.com/health`는 200이었지만 `api.foo.com/health`는 404였다. 그래서 여러 도메인에 공통으로 둘 route는 virtual host마다 넣어주어야 한다.

## 매칭 조건

- path는 `prefix`, `path`(완전 일치), `safe_regex`(query string을 뺀 path 전체와 일치), `path_separated_prefix` 등으로 맞춘다.
- `prefix`는 문자열 앞부분만 비교하고 `/` 경계는 따지지 않는다. `prefix: "/pre"`는 `/prefoo`에도 맞는다. 경계를 지키려면 `path_separated_prefix`를 쓰는데, `/sep`로 적으면 `/sep`과 `/sep/a`에는 맞고 `/sepfoo`에는 맞지 않는다.
- header, query parameter, cookie 조건을 함께 적으면 모두 맞아야 그 route를 쓴다.

## 트래픽 분할

트래픽을 비율로 나누는 방법은 두 가지이다.

- **`weighted_clusters`** route 하나 안에서 가중치에 따라 cluster를 고른다. 조건은 같고 목적지만 여러 개일 때 맞는다.
- **`runtime_fraction`** 매칭 조건에 확률을 더한다. 뽑히지 않은 요청은 그 route에 맞지 않은 것이 되어 다음 route로 내려가니, 같은 조건의 route를 바로 아래에 하나 더 두어야 한다.

다음은 `/canary` 요청의 10%만 새 cluster로 보내는 예시이다.

```yaml
routes:
- match:
    prefix: "/canary"
    runtime_fraction:
      default_value: {numerator: 10, denominator: HUNDRED}
  route: {cluster: new}
- match: {prefix: "/canary"}
  route: {cluster: old}
```

같은 매칭 조건에서 cluster 대신 응답 문자열만 다르게 해서 요청을 1,000번 보냈더니 위쪽에 120번, 아래쪽에 880번 맞았다. `runtime_fraction`은 `runtime_key`도 지정할 수 있어서, 설정을 다시 배포하지 않고 runtime 값만 바꿔 비율을 옮길 수 있다.

## route별 정책

timeout, 재시도, 헤더 추가와 삭제, path와 host 재작성은 route마다 다르게 정할 수 있다. HTTP 필터 설정도 `typed_per_filter_config`로 route마다 덮어쓸 수 있는데, 이를 지원하는지는 필터마다 다르다.

- `timeout`의 기본값은 15초이고, 요청을 끝까지 받은 때부터 응답이 완전히 끝날 때까지를 잰다. 그래서 길게 이어지는 스트리밍 응답도 15초에 끊긴다. 이런 route는 `timeout: 0s`로 끄고 `idle_timeout`으로 멈춘 스트림만 정리해 주는 편이 낫다.
- `timeout`에는 재시도 시간도 들어간다. `timeout: 1s`, `per_try_timeout: 0.4s`, `num_retries: 3`으로 두고 응답하지 않는 upstream에 요청을 보내면, 시도 4번(1.6초)을 다 채우지 못하고 1.003초에 504가 돌아온다.
- `retry_policy`는 virtual host에도 둘 수 있지만, route에 따로 적으면 필드별로 합쳐지지 않고 통째로 바뀐다.

## route 캐시와 인가

route는 router 필터에 도착해서야 정해지는 것이 아니라, 그 앞의 HTTP 필터들이 요청 헤더를 처리할 때 이미 정해져 캐시된다. rate limit이나 RBAC(Role-Based Access Control) 같은 필터가 route별 설정을 읽어야 하기 때문이다. 그런데 중간의 필터가 이 캐시를 비우면 그 시점의 헤더로 route를 다시 찾게 되고, 앞쪽 필터가 본 route와 실제로 쓰이는 route가 달라진다.

필터를 RBAC, Lua, router 순서로 두고, `x-target: admin` 헤더가 있어야 맞는 route에만 RBAC 거부 규칙을 걸어 확인했다.

| 요청 | 결과 |
| --- | --- |
| `x-target` 없이 보낸다 | 일반 route의 응답 |
| `x-target: admin`을 직접 보낸다 | 403 |
| Lua가 `x-target: admin`을 넣는다 (기본 설정) | **admin route의 응답** |
| Lua가 헤더를 넣고 `clear_route_cache: false`이다 | 일반 route의 응답 |

세 번째 요청은 RBAC이 일반 route로 보고 통과시킨 뒤에 admin route로 바뀌었으니 인가를 우회한 셈이다. `clearRouteCache()`를 직접 불러야만 이렇게 될 것 같지만, Lua 필터는 `clear_route_cache`의 기본값이 `true`라서 스크립트가 요청 헤더를 고치기만 해도 캐시를 비운다. 그래서 route에 따라 인가하는 필터는 헤더를 고치는 필터보다 뒤에 두는 것이 안전하다.

---
참고

- <https://www.envoyproxy.io/docs/envoy/v1.40.2/configuration/http/http_conn_man/route_matching>
- <https://www.envoyproxy.io/docs/envoy/v1.40.2/intro/arch_overview/http/http_routing>
- <https://www.envoyproxy.io/docs/envoy/v1.40.2/intro/arch_overview/http/http_filters>
- <https://www.envoyproxy.io/docs/envoy/v1.40.2/faq/configuration/timeouts>
- <https://github.com/envoyproxy/envoy/blob/b2d89e0ae53916f28770771fbdd49c5c99c5c5a2/api/envoy/config/route/v3/route_components.proto>
- <https://github.com/envoyproxy/envoy/blob/b2d89e0ae53916f28770771fbdd49c5c99c5c5a2/api/envoy/extensions/filters/http/lua/v3/lua.proto>
