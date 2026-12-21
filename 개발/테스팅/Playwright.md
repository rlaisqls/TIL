
Playwright는 Chromium, Firefox, WebKit을 같은 API로 제어하는 브라우저 자동화 라이브러리이다. Microsoft가 만들었고 원래 Puppeteer를 만들던 팀이 옮겨가 시작한 것이라, API 생김새는 [Puppeteer](../../서버/node.js/puppeteer.md)와 꽤 닮아 있지만 크로스 브라우저와 테스트 러너까지 끌어안았다는 점이 다르다.

## 브라우저마다 다른 프로토콜

Playwright가 나올 때는 [WebDriver BiDi](./WebDriver%20BiDi.md) 같은 양방향 표준이 없었기 때문에, 세 엔진을 하나의 API로 덮으려면 각자 다른 길로 붙는 수밖에 없었다.

- **Chromium** 은 CDP로 붙는다. 원래 있는 것이라 따로 손댈 게 없다.
- **Firefox** 는 Juggler라는 Playwright 전용 프로토콜로 붙는다. Firefox에 원래 없는 것이라서 Playwright가 패치한 Firefox 빌드를 따로 배포한다.
- **WebKit** 도 패치한 빌드를 쓴다. Linux에서 Safari 엔진으로 테스트할 수 있는 게 이 덕인데, Safari 자체를 띄우는 게 아니라 같은 엔진을 쓰는 다른 껍데기를 띄우는 것이라 완전히 같지는 않다.

`npx playwright install`이 브라우저를 수백 MB씩 따로 받아오는 게 이 때문이다. 시스템에 깔린 Firefox로는 돌지 않고, Playwright 버전과 브라우저 빌드가 짝으로 묶여 있어서 둘 중 하나만 올리면 어긋난다.

## auto-waiting

Playwright는 동작을 걸기 전에 요소가 받을 준비가 됐는지를 먼저 확인하고 기다려준다. 확인하는 조건은 동작마다 다른데, 클릭이라면 요소가 보이고(visible), 애니메이션이 끝나 위치가 멈췄고(stable), 다른 요소에 가려지지 않아 이벤트를 받을 수 있고(receives events), 비활성이 아닐 것(enabled)을 본다.

그래서 `sleep`을 군데군데 뿌리지 않아도 되는데, 이게 단순히 편한 걸 넘어 테스트가 들쑥날쑥 실패하는 원인 하나를 통째로 없애준다. 고정 시간 대기는 느린 CI에서는 모자라고 빠른 로컬에서는 낭비인데, 조건을 보고 기다리면 둘 다 해결되니까 말이다.

## BrowserContext 격리

브라우저 프로세스 하나 안에 여러 BrowserContext를 두고, 컨텍스트마다 쿠키와 스토리지를 따로 갖게 한다. 테스트마다 브라우저를 새로 띄우면 수 초씩 깨지는데 컨텍스트 생성은 훨씬 가벼워서, 격리는 유지하면서 속도를 챙길 수 있다.

로그인 상태를 한 번 만들어 파일로 저장해 두고 각 테스트에서 그 상태로 컨텍스트를 열면, 테스트마다 로그인 폼을 다시 채우지 않아도 된다.

```ts
const context = await browser.newContext({ storageState: 'auth.json' });
```

## Trace Viewer

실패한 테스트를 나중에 되감아 보는 도구이다. 각 동작 시점의 DOM 스냅샷, 스크린샷, 네트워크 요청, 콘솔 로그를 한 파일에 담아두고 타임라인으로 펼쳐준다. CI에서만 재현되는 실패를 로컬에서 들여다볼 때 쓸모가 있는데, 로그만 보고 추측하는 대신 그 순간 화면이 어땠는지 직접 확인할 수 있다.

## WebDriver BiDi 지원

BiDi로 옮겨가면 패치한 브라우저 빌드를 직접 배포하는 부담을 덜 수 있지만, 2026년 12월 기준으로는 아직 실험 단계이다. 로컬에 받은 1.66.1을 열어보면 내부 번들에 `_bidiChromium`, `_bidiFirefox` 브라우저 타입이 들어 있는데 공개 export에는 `chromium`, `firefox`, `webkit`만 나온다. 앞에 붙은 `_`가 실험 표시이다.

Mozilla 쪽에서는 Playwright 호환을 추적하는 버그(Bug 1917540)가 아직 열려 있고, Milestone 20의 우선순위도 Playwright가 필요로 하는 API를 채우는 것으로 잡혀 있다. 그러니까 Playwright가 BiDi로 갈아타기를 미루고 있다기보다는 BiDi 쪽 기능이 아직 다 차지 않은 상태로 보인다.

---
참고

- <https://playwright.dev/docs/actionability>
- <https://playwright.dev/docs/browsers>
- <https://playwright.dev/docs/trace-viewer-intro>
- <https://bugzilla.mozilla.org/show_bug.cgi?id=1917540>
- 로컬 playwright-core 1.66.1 번들에서 `_bidiChromium`, `_bidiFirefox` 확인 (2026-12-21)
