
WebDriver BiDi는 브라우저를 바깥에서 제어하기 위한 W3C 표준 프로토콜이다. BiDi는 bidirectional(양방향)의 줄임인데, 이름 그대로 테스트 코드가 브라우저에 명령을 보내는 것뿐 아니라 브라우저가 먼저 말을 걸어오는 것까지 연결 하나로 처리하려고 만들어졌다.

## 기존 프로토콜의 갈림길

BiDi가 나오기 전에는 브라우저를 제어하는 길이 둘로 갈려 있었는데, 둘 다 한쪽이 아쉬웠다.

- **WebDriver Classic** 은 W3C 표준이고 Selenium이 쓰는 그것이다. HTTP 요청-응답이라 한 번 보내면 한 번 받는 구조여서, 브라우저가 "방금 콘솔에 에러가 찍혔다"고 먼저 알려줄 방법이 없다. 콘솔 로그나 네트워크 요청을 보려면 주기적으로 묻거나 페이지에 가로채는 스크립트를 주입하는 우회를 써야 했다.
- **CDP(Chrome DevTools Protocol)** 는 DevTools가 브라우저와 말할 때 쓰는 프로토콜을 그대로 열어둔 것이다. WebSocket 양방향이라 이벤트를 구독할 수 있고 네트워크 가로채기나 커버리지 수집까지 해주지만, Chrome 전용인데다 표준이 아니라서 브라우저 버전이 올라가면 조용히 바뀐다.

[Puppeteer](../../서버/node.js/puppeteer.md)가 오랫동안 Chrome에만 붙어 있던 것도 CDP에 기대고 있었기 때문이다. 표준을 고르면 이벤트를 못 받고, 이벤트를 고르면 브라우저 하나에 묶이는 상황이었던 셈이다.

## 설계

WebSocket 연결 하나에 명령과 이벤트를 같이 흘린다. 명령에는 `id`를 붙여 보내고 응답이 같은 `id`를 달고 돌아오니까, 응답이 보낸 순서와 다르게 와도 짝을 찾을 수 있다.

새 탭을 여는 명령과 그 응답이다.

```json
{"id": 1, "method": "browsingContext.create", "params": {"type": "tab"}}
{"id": 1, "type": "success", "result": {"context": "a1b2c3"}}
```

반면 이벤트는 `id` 없이 밀려온다.

```json
{"type": "event", "method": "log.entryAdded", "params": {"level": "error", "text": "..."}}
```

구독하지 않은 이벤트는 오지 않는다. `session.subscribe`로 받을 종류를 먼저 골라야 하는데, 네트워크 이벤트처럼 양이 많은 것을 안 쓰는데도 계속 받으면 그만큼 손해니까 말이다.

기능은 모듈로 나뉘어 있다.

| 모듈 | 다루는 것 |
| --- | --- |
| `session` | 세션 수립, 이벤트 구독 |
| `browsingContext` | 탭·iframe 단위의 탐색과 생성 |
| `script` | 페이지 안에서 JS 실행, 함수 노출 |
| `network` | 요청 가로채기, 응답 변조, 인증 처리 |
| `log` | 콘솔 로그, 처리되지 않은 예외 |
| `input` | 마우스·키보드·터치 입력 |
| `storage` | 쿠키 읽기와 쓰기 |

## Classic과의 관계

BiDi는 Classic을 갈아치우는 게 아니라 그 위에 얹힌다. Classic 세션을 만들 때 `webSocketUrl: true` capability를 넘기면 응답에 WebSocket 주소가 함께 돌아와서, 같은 세션을 BiDi 쪽으로도 조작할 수 있다. 기존 Selenium 코드를 통째로 버리지 않고 이벤트가 필요한 부분만 옮겨 쓰라는 설계이다.

## 구현 현황

2026년 12월 기준이고, 명세 자체는 아직 W3C Working Draft이다. 구현이 표준 확정보다 먼저 나가 있는 흔한 모양인데, 그래서 모듈마다 지원 정도가 다르다.

- 데스크톱과 안드로이드 모두 Chrome과 Firefox가 지원하고, Safari는 iOS 26.5까지 미지원이다.
- Puppeteer는 BiDi로 Firefox를 공식 지원하면서 Chrome 전용에서 벗어났다.
- Selenium은 Classic 기반이라 BiDi는 아직 부분적이다.
- Playwright는 실험 단계이다. [Playwright](./Playwright.md) 쪽에 정리해 두었다.
- Mozilla는 2026-03-29에 Milestone 19를 끝냈고, MCP 서버로 Firefox를 제어하는 것까지 목표에 넣어두고 있다.

## 같은 약자, 다른 뜻

BiDi가 bidirectional text(양방향 텍스트)를 가리킬 때도 있다. 아랍어나 히브리어처럼 오른쪽에서 왼쪽으로 쓰는 글자가 섞인 텍스트를 어떻게 배치할지 정한 Unicode Bidirectional Algorithm과 HTML `dir` 속성, CSS `unicode-bidi` 속성이 그쪽이다. 브라우저 자동화 맥락에서 BiDi라고 하면 대개 WebDriver BiDi이지만, 텍스트 렌더링 이야기 중에 나왔다면 다른 것을 뜻한다.

---
참고

- <https://w3c.github.io/webdriver-bidi/>
- <https://www.w3.org/groups/wg/browser-tools-testing/activity/2026/>
- <https://caniuse.com/wf-webdriver-bidi>
- <https://wiki.mozilla.org/WebDriver/RemoteProtocol/WebDriver_BiDi>
- <https://developer.chrome.com/blog/webdriver-bidi-2023>
