Trunk-Based Development(TBD)는 모든 개발자가 trunk라는 브랜치 하나에 작업을 자주 합치고, 오래 유지되는 개발 브랜치를 만들지 않는 브랜치 전략이다. trunk는 보통 `main`이다. 브랜치를 따더라도 한 사람(또는 페어)이 길어야 이틀 안에 trunk로 합치고 지운다. 통합을 미룰수록 머지가 커지고 충돌을 늦게 발견하므로, 통합을 하루 단위 이하로 쪼개서 큰 머지와 통합 기간 자체를 없애는 것이 목적이다.

## 규칙

DORA는 TBD를 제대로 하고 있는지를 확인할 수 있는 세가지 기준을 제안한다([DORA: Trunk-based development](https://dora.dev/capabilities/trunk-based-development/)).

- 레포의 활성 브랜치가 세 개 이하이다.
- 브랜치를 하루에 한 번 이상 trunk에 머지한다.
- 코드 프리즈와 별도의 통합 기간이 없다.

팀이 아주 작으면 trunk에 바로 커밋한다. 사람이 많으면 짧게 사는 feature 브랜치를 만들고 PR로 리뷰와 CI를 거친 뒤 합친다. trunkbaseddevelopment.com은 이 feature 브랜치에 다음 제약을 둔다([Short-Lived Feature Branches](https://trunkbaseddevelopment.com/short-lived-feature-branches/)).

- 브랜치 수명은 이틀을 넘지 않는다. 리뷰를 기다리는 시간도 수명에 들어간다.
- 브랜치 하나는 개발자 한 명(또는 페어)이 쓰고, 한 사람이 동시에 여러 브랜치를 진행하지 않는다.
- trunk의 최신 커밋을 브랜치로 가져오는 머지는 언제든 해도 된다. 반대로 브랜치에서 밖으로 나가는 머지는 작업을 끝내고 trunk에 합칠 때 한 번만 한다. 미완성 상태로 trunk, 다른 사람의 브랜치, 릴리스 브랜치에 머지하면 TBD가 아니다.

## 왜 필요한가

브랜치가 오래 살수록 그동안 trunk에 쌓인 변경과의 차이가 커진다. 충돌은 머지할 때에야 드러나므로, 2주짜리 브랜치는 2주치 충돌을 한꺼번에 푼다. 다른 사람이 같은 코드를 리팩터링했다면 충돌은 더 커지고, 그래서 브랜치가 긴 팀에서는 리팩터링을 피하게 된다.

Martin Fowler는 TBD(그가 부르는 이름으로는 Continuous Integration)의 장점을 "기능 개발 기간과 통합 빈도를 분리한다"고 정리한다([Patterns for Managing Source Code Branches](https://martinfowler.com/articles/branching-patterns.html)). 기능 하나에 2주가 걸려도 그 기능의 코드는 매일 trunk에 들어가므로, 머지가 작고 충돌을 일찍 발견한다. 같은 글은 2016 State of DevOps Report를 근거로 든다.

> We found that having branches or forks with very short lifetimes (less than a day) before being merged into trunk, and less than three active branches in total, are important aspects of continuous delivery, and all contribute to higher performance.
> — State of DevOps Report 2016 (Fowler의 글에서 재인용)

대가는 trunk를 항상 배포 가능한 상태로 지켜야 한다는 점이다. 누구나 하루에도 여러 번 trunk에 합치므로 한 명이 빌드를 깨면 모두가 멈춘다. 그래서 DORA는 TBD를 CI의 전제 조건으로 보고, CI를 "TBD + trunk 커밋마다 도는 빠른 자동 테스트"로 정의한다. 테스트가 느리거나 부실한 팀은 TBD를 하기 어렵다. PR마다 CI를 통과해도 동시에 머지된 PR끼리 부딪혀 trunk가 깨질 수 있는데, 머지 직전에 앞선 PR들과 합친 상태로 CI를 다시 돌려 이를 막는 방법은 [GitHub Merge Queue](../GitHub%20Merge%20Queue.md)에 정리했다.

## 규모 문제

trunk를 항상 green으로 지키는 비용은 머지하는 사람과 변경 수에 따라 커진다. 각자 CI를 통과한 PR끼리 부딪혀 trunk가 깨지는 일이 잦아지고, 이를 막으려고 머지 직전에 CI를 다시 돌리면 이번에는 머지가 줄을 서서 기다린다.

- **Shopify** 개발자 1,000명 이상이 master에 하루 약 400개 커밋을 머지했다([Successfully Merging the Work of 1000+ Developers](https://shopify.engineering/successfully-merging-work-1000-developers), 2019-11-14). 배포 규칙은 세 가지이다. master는 항상 CI를 통과해야 하고, master는 production에 배포된 코드와 가깝게 유지돼야 하고, 긴급 머지는 빨라야 한다. 두 번째 규칙은 master가 배포된 코드보다 많이 앞서 나갈수록 다음 배포에 한꺼번에 나가는 변경이 커져 위험하기 때문이다. 이 규칙들을 지키려고 만든 merge queue는 PR을 predictive branch에 머지해 CI를 돌린다. predictive branch는 master가 될 수 있는 미래 상태이지만 아직 마음대로 고칠 수 있는 브랜치이다. PR 8개를 한 배치로 묶어 검증한다.
- **Uber** 하루 변경 1,000개에 빌드가 30분 걸리면, 하나씩 순서대로 테스트할 때 마지막 변경이 들어가기까지 20일 넘게 걸린다(1,000 × 30분 ≈ 20.8일). 측정값이 아니라 계산값이다. 어느 한 주에는 iOS mainline이 green이었던 시간이 52%뿐이었다. Uber에서 빌드·머지 인프라를 맡았던 Gautam Korlam이 발표 슬라이드에 넣은 수치이다([Rebuilding CI for AI-Scale Commit Volume](https://ai.engineer/talks/7b9tov5Uc5s-rebuilding-ci-ai-scale-commit-volume), AI Engineer NYC 2026 온라인 발표). 발표자가 지금 다니는 Gitar(Sonar에 인수)의 제품 소개가 섞인 발표이다.
- **Faire** 각자 CI를 통과한 PR끼리 부딪혀 main이 20%의 시간 동안 깨져 있었고, main을 받은 개발자가 깨진 코드를 받을 확률이 23%였다([Faire saved 9.4 hours/day with Trunk Merge Queue](https://trunk.io/customers/faire)). merge queue를 파는 Trunk의 고객 사례이고, 같은 페이지 안에서도 엔지니어 수가 350명 이상과 300명으로 다르게 적혀 있다.
- **Mergify 보고서** merge queue가 실패한 배치를 쪼개 원인 PR을 찾아낸 비율, 즉 큐가 없었다면 main을 깨뜨렸을 머지의 비율이 저장소당 엔지니어 수에 따라 달랐다. 2~5명은 0.77%(130번에 1번), 40명 이상은 12.5%(8번에 1번)였다([State of Merge Queues 2026](https://mergify.com/reports/state-of-merge-queues-2026), 2026-07-27 갱신). Mergify 고객 약 160개 조직의 머지 약 153,000건을 최근 90일 동안 센 것이다. 이 역시 merge queue 회사의 자료이고 표본이 자사 고객뿐이다.

Uber의 계산은 Shopify처럼 PR 여러 개를 한 배치로 묶어 검증해야 하는 이유를 보여 준다. merge queue가 PR을 하나씩 검증하면 하루치 머지를 그날 안에 처리하지 못한다.

### AI 코딩 에이전트 이후

TBD는 PR이 작고 리뷰가 바로 이루어진다는 전제를 깔고 있다. AI 코딩 에이전트가 늘면서 두 전제가 함께 흔들린다는 자료가 2026년에 나왔다.

- DX 플랫폼을 쓰는 조직 500곳 이상의 2026년 3분기(7~9월) 데이터에서 PR 크기 중앙값은 1년 전보다 122% 커졌다. AI가 쓴 코드 비중이 가장 높은 구간의 조직은 가장 낮은 구간보다 첫 리뷰까지 105% 더 오래 기다렸다([State of AI Impact in Engineering: Q3 Report](https://getdx.com/blog/state-of-ai-impact-in-engineering-q3-report)). 개발 생산성 측정 도구를 파는 DX의 보고서이고 방법론은 일부만 공개했다.
- Anthropic은 하루 머지가 2026년 5월 평균 약 2,500건에서 9월 30,000건 이상으로 늘자, 모노레포를 git에서 사내 VCS인 Scion으로 옮겼다([Redesigning source control at Anthropic](https://www.anthropic.com/engineering/redesigning-source-control), 2026-10-13). main 히스토리가 약 100GB이고 CI 체크아웃이 하루 약 2,500만 번이라, git처럼 클라이언트가 히스토리를 받아 가는 방식으로는 하루 600PB가 넘는 트래픽이 된다는 계산이다. Scion은 히스토리와 머지를 서버에서 처리하고 클라이언트는 필요한 파일만 받는다. merge queue에 대해서는 "에이전트 규모에서는 제대로 된 merge queue가 큰 의미가 없다"고 쓰고, 업계 표준인 저장소 전역 락을 걸고 하나씩 머지하는 방식을 재현하지 못해 머지 후·배포 전 자동 테스트에 투자했다고 밝힌다. 동시에 들어간 변경이 충돌하면 Claude가 고친다.
- Mitchell Hashimoto는 merge queue가 사람이 만드는 변경량에서는 동작하지만, 에이전트로 변경량이 보수적으로 잡아 10배, 과대광고를 믿으면 100~1,000배가 되면 main을 빠르게 일관된 상태로 유지하는 것이 "completely untenable"해진다고 말했다([Mitchell Hashimoto's new way of writing code](https://youtu.be/WjckELpzLOU?t=5549), The Pragmatic Engineer 팟캐스트, 2026-02-25). Mergify 블로그 글이 인용한 대목을 제3자 자동 전사본으로 확인했고, 영상과 직접 대조하지는 않았다.

Shopify의 규칙과 비교하면 Anthropic은 "머지하기 전에 trunk를 green으로 지킨다"는 규칙을 "배포하기 전에 잡는다"로 옮긴 셈이다. trunk가 잠깐 깨지는 것을 받아들이는 대신 머지가 줄을 서지 않게 했다.

## 미완성 기능을 trunk에 넣는 방법

브랜치에서 완성될 때까지 기다리지 않으므로, 아직 사용자에게 보이면 안 되는 코드도 trunk에 들어간다. 이 코드를 숨기는 기법이 두 가지 있다.

### Feature flag

미완성 기능을 플래그로 꺼 둔 채 배포한다([Feature flags](https://trunkbaseddevelopment.com/feature-flags/)). 기능이 완성되면 플래그를 켜고, 일부 사용자에게만 켜서 점진적으로 공개할 수도 있다. trunkbaseddevelopment.com은 코드 곳곳에 `if/else`를 두기보다 추상화를 하나 만들고, 애플리케이션이 시작될 때 플래그를 보고 어느 구현을 쓸지 한 번만 고르라고 권한다.

플래그는 짧게 쓰고 지워야 한다. 지우지 않은 플래그가 쌓이면 테스트해야 할 조합이 늘어나고, 같은 페이지는 feature 브랜치도 처음에는 짧게 쓰려다 길어졌다는 점을 들어 플래그도 같은 길을 갈 수 있다고 경고한다. Thoughtworks 팀의 경험도 같다. 기능을 내보낸 뒤 "토글 X 제거" 카드를 만들어 두었지만 이 카드는 거의 우선순위에 오르지 않았고, 토글은 필요한 기간보다 훨씬 오래 코드에 남았다. 그래서 WIP 제한에 더하거나 그것을 대신해 "동시에 존재하는 토글 수" 제한을 두자고 제안한다. 제한에 걸리면 새 토글을 만들기 전에 옛 토글부터 지워야 한다([Managing feature toggles in teams](https://www.thoughtworks.com/insights/blog/continuous-delivery/managing-feature-toggles-teams), 2020-08-26).

플래그가 머지를 얼마나 줄이는지는 오픈소스 프로젝트로 측정한 연구가 있다. 플래그를 도입한 프로젝트 158개를 도입 전후로 비교했더니 100커밋당 머지 횟수는 거의 그대로(평균 10.72 → 10.16)였지만, 100커밋당 머지 노력은 평균 87.6줄에서 18줄로 약 80% 줄었다([How the adoption of feature toggles correlates with branch merges and defects in open-source projects?](https://arxiv.org/abs/2007.05760), Software: Practice and Experience). 머지 노력은 머지 커밋에서 양쪽 부모 어디에도 없던 줄, 즉 충돌을 풀려고 사람이 손으로 고친 줄 수이다. 효과 크기가 작고(Cliff's delta 0.205) 상관관계만 본 연구라서, 저자도 플래그가 머지 노력에 영향을 "주었을 수 있다"고만 쓴다.

플래그를 지우는 일이 미뤄지는 것은 사람이 기억해서 카드를 처리해야 하기 때문이다. 플래그 도구와 대형 조직은 이 일을 세 단계로 나눠 자동화한다.

1. **만료 시점 기록** 플래그를 만들 때 수명을 정해 두고, 지나면 도구가 표시한다. Unleash는 플래그 종류마다 기대 수명을 두고(release·experiment 40일, operational 7일, kill switch·permission은 영구), 수명이 지나면 자동으로 potentially stale로 표시한다([Feature flags](https://docs.getunleash.io/concepts/feature-flags)). 플래그를 stale로 바꾸면 `feature-stale-on` 이벤트가 나가고, 이 이벤트로 Slack 알림을 보내거나 코드에 stale 플래그가 남아 있으면 빌드를 실패시키거나 제거 PR을 여는 자동화를 붙일 수 있다고 문서는 설명한다. LaunchDarkly는 임시 플래그 중 만든 지 30일이 넘었고 7일 이상 inactive나 launched 상태인 것을 stale로 본다([Flag health](https://launchdarkly.com/docs/home/releases/flag-health)).
2. **코드 참조 추적** LaunchDarkly의 오픈소스 `ld-find-code-refs`는 CI에서 코드를 훑어 플래그 키가 어느 파일 몇 번째 줄에 있는지 서버로 보낸다. 참조가 모두 사라지면 그 커밋을 extinction event로 기록하므로, 플래그 설정을 지워도 되는지 코드 기준으로 확인할 수 있다([Code references](https://launchdarkly.com/docs/home/flags/code-references)).
3. **제거 PR 자동 생성** Uber의 Piranha는 플래그 이름, 남길 동작(켜짐/꺼짐), 플래그 작성자를 입력받아 AST에서 플래그 분기와 죽은 코드를 지운 diff를 만들고 작성자에게 리뷰를 맡긴다([Piranha: Reducing Feature Flag Debt at Uber](https://doi.org/10.1145/3377813.3381350), ICSE-SEIP 2020). 플래그 관리 시스템에서 일정 기간(예: 8주) 바뀌지 않은 플래그를 stale로 보고 주기적으로 돌린다([Introducing Piranha](https://www.uber.com/ci/en/blog/piranha), 2020-03-17). 2017-12부터 2019-05까지 플래그 1,381개(전체의 17%)를 지웠고, 만든 diff의 85% 이상이 컴파일과 테스트를 통과했으며 65%는 손대지 않고 그대로 머지됐다.

Piranha의 자동화 비율은 언어에 따라 크게 달랐다. 지운 줄 중 도구가 지운 비율이 Objective-C는 85.9%였지만 Java는 13.8%, Swift는 17.6%였고 나머지는 사람이 손으로 지웠다(같은 논문 Figure 4). 논문은 이 수작업을 줄이려고 코딩 가이드라인도 함께 만들었다고 쓴다. 플래그 확인이 한 곳에 모여 있을수록 기계적으로 지울 수 있는 부분이 커진다는 점에서, 앞서 본 "추상화를 하나 두고 한 번만 고르라"는 권고와 같은 방향이다(추론). 이후 나온 PolyglotPiranha는 tree-sitter 문법으로 언어를 넓혀 Uber에서 Go, Python, Scala, TypeScript까지 다룬다. Java·Kotlin 코드베이스에서 6개월 동안 stale 플래그 제거 PR 2,515개를 만들어 1,413개가 CI를 통과했고 817개가 머지됐다([A Lightweight Polyglot Code Transformation Language](https://doi.org/10.1145/3656429), PLDI 2024).

### Branch by Abstraction

ORM 교체처럼 며칠에서 몇 주가 걸리는 큰 변경을 브랜치 없이 trunk에서 하는 기법이다([Branch by Abstraction](https://trunkbaseddevelopment.com/branch-by-abstraction/)). 모든 커밋이 빌드를 깨지 않고 언제든 배포할 수 있어야 한다는 규칙을 지키면서 다음 순서로 진행한다.

1. 교체할 코드 주위에 추상화 계층을 만들고, 호출하는 쪽이 모두 추상화를 거치게 바꾼다.
2. 같은 추상화의 새 구현을 만든다. 새 구현은 꺼 둔 채로 trunk에 커밋한다.
3. 스위치를 켜서 모두가 새 구현을 쓰게 한다.
4. 옛 구현을 지운다.
5. 추상화 계층을 지운다.

ThoughtWorks는 Go CI 서버의 ORM을 iBatis에서 Hibernate로 바꿀 때 이 순서를 따랐다. 다만 고객이 업그레이드 시점을 직접 고르는 라이브러리처럼 옛 API를 오래 지원해야 하면 4, 5단계를 할 수 없으므로 맞지 않는다.

## 릴리스 방식

TBD에서 릴리스하는 방법은 두 가지이다.

- **trunk에서 바로 릴리스**: 하루에도 여러 번 배포하는 팀은 릴리스 브랜치 없이 trunk 커밋을 그대로 배포한다. 버그가 나면 trunk에서 고쳐 다시 배포한다(fix forward).
- **릴리스 브랜치**: 한 달에 한 번처럼 배포 주기가 길면 릴리스 며칠 전에 trunk에서 릴리스 브랜치를 딴다([Branch for release](https://trunkbaseddevelopment.com/branch-for-release/)). 릴리스 브랜치에서는 개발하지 않고, 릴리스가 끝나고 얼마 뒤 지운다. HEAD에 아직 내보내면 안 되는 커밋이 있으면 HEAD보다 앞선 커밋에서 따도 된다.

릴리스 브랜치에서 버그가 나면 trunk에서 먼저 버그를 재현하는 테스트와 함께 고치고, CI를 통과한 커밋을 릴리스 브랜치로 cherry-pick한다. 방향은 trunk → 릴리스 브랜치 하나뿐이다. 릴리스 브랜치에서 먼저 고치면 trunk로 옮기는 것을 잊었을 때 다음 릴리스에서 같은 버그가 다시 나온다.

trunk에서 고친 커밋을 릴리스 브랜치에 옮기는 예시이다.

```bash
git switch main
# 버그를 재현하는 테스트와 수정을 함께 커밋하고 CI 통과를 확인한다
git switch release/1.4
git cherry-pick -x <수정 커밋>   # -x: 원본 커밋 해시를 메시지에 남긴다
```

Go 프로젝트가 이 방식을 사용한다. 수정은 항상 main에 먼저 들어가고, 백포트는 승인을 받은 뒤 최근 두 릴리스 브랜치에만 cherry-pick한다. 보안 수정, 우회 방법이 없는 심각한 문제, 문서 수정이 아니면 기본적으로 백포트하지 않는다.

## 다른 브랜치 전략과 비교

| | [GitFlow](./GitFlow.md) | [GithubFlow](./GithubFlow.md) | Trunk-Based Development |
|---|---|---|---|
| 오래 사는 브랜치 | `master`, `develop` | `master` | trunk 하나 |
| feature 브랜치 수명 | 기능이 끝날 때까지 | 기능이 끝날 때까지 | 이틀 이하 |
| 배포하는 곳 | `master` | `master`(2011년 원래 글) 또는 머지 전 feature 브랜치(2018년경 GitHub 가이드) | trunk 또는 trunk에서 딴 릴리스 브랜치 |
| 버그 수정 | `hotfix` 브랜치에서 고쳐 여러 브랜치에 머지 | 새 feature 브랜치 | trunk에서 고친 뒤 cherry-pick |

trunkbaseddevelopment.com은 GitHub Flow가 PR 기반 TBD와 거의 같고, 차이는 어디서 배포하느냐뿐이라고 본다([Alternative branching models](https://trunkbaseddevelopment.com/alternative-branching-models/)). 이 비교는 2018년경 GitHub 가이드처럼 feature 브랜치를 배포해 확인한 뒤 머지하는 GitHub Flow를 기준으로 한다. 머지한 뒤 master에서 배포하는 2011년 원래 글의 방식은 배포 위치가 TBD와 같지만 브랜치 수명에 제한이 없다. 원래 글은 2주 동안 커밋 50개를 쌓은 feature 브랜치도 같은 흐름으로 다룰 수 있다고 쓴다. 머지 전에 배포하는 방식에서는 배포만 하고 머지하지 않으면 다음 배포에서 그 변경이 빠진다. 브랜치에 trunk의 이전 릴리스 내용이 없으면 배포 자체가 회귀가 된다. GitFlow는 여러 그룹이 `develop`, `release` 같은 브랜치에서 동시에 오래 작업하는 구조라서 TBD와 함께 쓸 수 없다고 본다.

## 도입 경험

- **CyberAgent** 한 팀은 다른 팀에 TBD를 도입하려다 실패한 적이 있었고, 새 서비스는 개발 초기부터 TBD로 시작해 1년 넘게 유지했다([1日に15回本番デプロイを実現するトランクベース開発のコツ](https://developers.cyberagent.co.jp/blog/archives/31837), 2021-10-05). 실패한 원인은 적지 않았다. 리뷰 요청이 오면 하던 일을 잠시 멈추고 리뷰한다는 규칙을 두었고, 미완성 기능은 사내 feature flag 도구 Bucketeer로 숨겼다. PR은 대부분 1~2개 패키지만 바꾼다. main 머지는 하루 평균 15회, 첫 커밋부터 운영 반영까지는 평균 5시간이었다. 제목의 "하루 15회 배포"는 많은 날 기준이다.
- **맘편한세상(맘시터)** 백엔드 개발자 11명이 1년 동안 TBD로 하루 평균 5건 안팎을 배포했다. PR은 대체로 300줄 이하이고, main에 머지하면 운영과 스테이지에 동시에 배포된다([Git Flow에서 트렁크 기반 개발으로 나아가기](https://tech.mfort.co.kr/blog/2022-08-05-trunk-based-development), 2022-08-05). 써 보니 어려웠던 경우와 대응은 다음과 같다.
  - 몇 주에서 몇 달 걸리는 큰 기능은 한 달짜리 작업을 일주일에 한 번 배포하는 식으로 쪼갠다.
  - 다른 기능의 릴리스에 의존하는 기능은 두 기능이 함께 의존하는 부분을 먼저 배포하거나, 코드는 feature toggle로 꺼 둔 채 먼저 넣고 의존 대상이 끝난 뒤 켠다.
  - 스테이지 검증 없이 바로 운영에 나가므로 불안정한 기능이 위험하다. 배포를 작게 하고, 토글로 잠시 켜서 확인한 뒤 계속 켜 두고, 테스트 코드를 쓴다. 토글 도구로는 Unleash를 직접 운영한다([피쳐 토글 - 빠르고 안정적인 릴리즈를 향한 도약](https://tech.mfort.co.kr/blog/2022-11-24-feature-toggle), 2022-11-24).
- **자비스앤빌런즈(삼쩜삼)** FE 챕터는 인원이 4명에서 10명으로 늘고 서비스 8개가 각각 하루 1회꼴로 배포하자 Git Flow를 바꾸기로 했다. TBD를 검토했지만 SimGit Flow를 골랐다([잦은 배포를 언제나 안정적이고 쉽게- SimGit flow 기반 Git 브랜치 전략 개선기1](https://blog.3o3.co.kr/231101-insight), 2023-11-01). release 브랜치가 맡던 배포 관리를 TBD에서는 살리기 어렵고, 배포 규칙을 새로 세울 시간이 없었기 때문이다. 기능 브랜치를 독립적으로 유지해 개발자 사이의 조율을 줄이는 쪽을 택한 사례이다.
- **셀파스** AI가 PR의 99%를 만들게 되면서 하루에 많게는 파일 수백 개가 바뀌었고, 1~2주에 한 번 있던 정기 배포일에는 변경 파일 수천 개와 기능 수십 개가 쌓였다. 그래서 TBD로 바꿨고, 메인 배포가 하루 평균 0.1번(10일에 한 번)에서 5번으로 늘었다([셀파스 개발팀의 2026년 상반기 결산](https://blog.smply.one/first-half-with-ai/), 2026-07-14). 무엇을 배포 1건으로 셌는지는 밝히지 않았다.

네 사례 모두 TBD를 하려면 리뷰를 바로 해 주고 작업을 작게 쪼개야 한다는 데서 같다. 삼쩜삼은 그 대가인 배포 규칙 재정비를 감당할 여유가 없어 TBD를 고르지 않았고, 셀파스는 AI로 변경량이 늘어 정기 배포로는 감당할 수 없게 되자 TBD로 옮겼다.

## 비판과 반론

- **복잡도는 사라지지 않고 옮겨 간다** Ben Morris는 TBD가 머지 충돌을 줄일 수는 있어도 동시에 여러 기능을 개발하는 복잡도까지 줄이지는 않으며, 그 복잡도의 일부를 코드 설계와 애플리케이션 설정으로 넘길 뿐이라고 본다([Why trunk-based development isn't for everybody](https://www.ben-morris.com/why-trunk-based-development-isnt-for-everybody), 2019-09-09). 그래서 플래그는 이름을 알아보기 쉽게 짓고, 문서화하고, 재사용하지 말고, 짧게 써야 한다고 말한다. 재사용하지 말라는 근거로 Knight Capital 사고를 링크로만 든다.
- **TBD를 막는 장벽** Dave Farley는 장벽을 세 가지로 꼽고 각각에 반론하였다([Perceived Barriers to Trunk Based Development](https://www.davefarley.net/?p=269), 2018-11-26).
  1. 코드 리뷰: 리뷰는 작업이 끝났다고 생각한 뒤에야 하므로 피드백이 늦다. 페어 프로그래밍은 코드를 쓰는 동안 리뷰가 이루어지고, 자기가 본 규제 체계에서는 모두 리뷰 요건을 채웠다고 주장한다.
  2. 일이 끝나야 trunk에 커밋한다는 문화: 브랜치에서 돌리는 CI는 CI가 아니다. 커밋마다 릴리스 가능한 상태이면 되고, 배포와 릴리스는 분리한다.
  3. 자동 테스트에 대한 불신: "끝나기 전에 커밋하면 뭔가 깨질 수 있다"는 말은 테스트를 믿지 못한다는 뜻이다. 테스트를 먼저 써서 해결한다.
- **실증 근거가 적다** TU Delft의 학사 논문은 GitHub 프로젝트 565개를 브랜치 전략별로 나눠 delivery frequency, change lead time, MTTR 같은 지표를 비교했다([The impact of branching and merging strategies on KPIs in open-source software](https://repository.tudelft.nl/file/File_638b4907-2572-4687-8b29-e8422ada4569), 2025-06-22). 기본 브랜치 커밋 중 PR을 거치지 않은 직접 커밋이 80%를 넘으면 trunk-based로 분류했는데, 이 기준에 맞는 프로젝트는 18개뿐이었고 그중 상당수가 미러나 포크로 보였다. 저자는 작은 프로젝트와 개인 프로젝트를 일부러 뺐기 때문이라고 설명하며, TBD가 GitHub의 작은 저장소들에는 흔하지만 측정하기는 어렵다고 쓴다. 그 18개만 보면 lead time과 MTTR이 더 짧았다.

## main line

main line은 문서에 따라 정반대의 뜻으로 쓰인다.

- DORA와 Fowler는 mainline을 trunk, `main`과 같은 뜻으로 사용한다. 이때 "mainline 개발"은 TBD와 같은 말이다.
- trunkbaseddevelopment.com은 ClearCase 시절에 퍼진 "Mainline" 브랜치 모델을 TBD의 반대로 소개한다. 이 모델에서는 영원히 사는 mainline에서 프로젝트 브랜치를 따서 오래 개발하고, 그 브랜치에서 릴리스한 뒤 mainline으로 크게 머지한다. cherry-pick은 거의 쓰지 않고 "아직 안 합친 것 전부"를 합친다.

그래서 mainline이라는 단어가 나오면 trunk를 가리키는지, 이 옛 모델을 가리키는지 문맥으로 확인해야 한다.

## 배포 파이프라인과의 관계

TBD에서는 trunk 커밋 하나가 곧 배포 후보이다. 그 커밋으로 아티팩트를 한 번만 빌드하고, 같은 아티팩트를 dev → staging → prod로 옮기면 dev에서 검증한 것과 prod에 나가는 것이 같다. 환경마다 브랜치를 두고 따로 빌드하면 이 보장이 깨진다. Thierry de Pauw도 TBD에서 mainline에 커밋하는 것이 곧 운영에 배포·릴리스하는 것은 아니며, 커밋은 여전히 배포 파이프라인을 통과해 여러 환경을 거쳐 프로모션된 뒤에야 운영에 닿는다고 강조한다([So, Yes, Trunk-based Development! Now What?](https://thinkinglabs.io/articles/2025/08/10/so-yes-trunk-based-development-now-what.html), 2025-08-10). [Kargo](../../../../DevOps/Kubernetes/tools/Argo/Kargo.md)는 이렇게 한 번 빌드한 아티팩트를 환경 사이로 옮기는 과정을 관리하는 도구라서 TBD와 잘 맞는다.

### 환경별 브랜치와 Stage 브랜치

그런데 Kargo는 렌더링한 매니페스트를 Stage마다 다른 브랜치에 두라고 권한다. 바로 위 문단과 모순처럼 보이지만, 두 방식은 브랜치에 무엇을 넣고 어떻게 옮기는지가 다르다.

Codefresh의 Kostis Kapelonis가 안티패턴이라고 한 방식은 설정 레포에 `qa`, `staging`, `production` 브랜치를 두고 브랜치끼리 merge해서 프로모션하는 것이다([Stop Using Branches for Deploying to Different GitOps Environments](https://codefresh.io/blog/stop-using-branches-deploying-different-gitops-environments), 2021-12-17). 그가 든 문제는 다음과 같다.

- staging에만 해당하는 변경과 production으로 옮길 변경이 한 커밋에 섞이면, cherry-pick으로도 필요한 변경만 골라 옮길 수 없다.
- merge는 qa → staging → production 한 방향으로만 흐른다. production에서 바로 고친 핫픽스는 아래 환경으로 내려오지 않아서 production에만 있는 변경이 남고, 이후 프로모션은 그 변경을 모른 채 진행된다.
- Helm과 Kustomize는 환경을 파일과 디렉터리로 나누는데, 브랜치로 환경을 나누면 이 도구들의 모델과 어긋난다.

그래서 그는 브랜치 하나에 환경별 디렉터리를 두라고 권한다.

Kargo의 Stage 브랜치에는 사람이 커밋하지 않고, 브랜치끼리 merge하지도 않는다. 사람은 `main`의 Helm 차트, Kustomize overlay, values 파일만 고친다. 프로모션이 Freight와 `main`을 입력으로 `helm-template`나 `kustomize-build`를 실행하고, `git-clear`로 Stage 브랜치의 작업 트리를 비운 뒤 렌더링 결과만 커밋한다. 그래서 Stage 브랜치의 내용은 항상 `main`의 한 커밋과 Freight 하나로 다시 만들 수 있고, 브랜치의 커밋 이력은 그 환경에 무엇이 배포됐는지의 기록이 된다. Akuity의 글은 이 브랜치를 컨테이너 이미지처럼 아무도 직접 고치지 않는 릴리스 묶음으로 보라고 하고, GitOps 레포 자체는 짧은 feature 브랜치나 TBD로 운영하면 된다고 쓴다([The Rendered Manifests Pattern](https://akuity.io/blog/the-rendered-manifests-pattern), 2025-05 작성, 2026-07 갱신). Kargo FAQ는 프로모션 결과를 둘 곳만 있으면 되므로 S3 버킷이어도 상관없고, Argo CD 같은 GitOps 에이전트가 읽기 쉬워서 Git을 쓸 뿐이라고 설명한다([Frequently Asked Questions](https://docs.kargo.io/faqs)). Stage 브랜치는 권장일 뿐 필수가 아니어서 `main` 안의 디렉터리에 둬도 된다. FAQ는 Codefresh 글이 원래 GitOps에 GitFlow가 맞지 않는다는 주장이었는데 Stage 브랜치까지 비판하는 글로 잘못 읽혔다고 본다.

TBD의 보장을 깨는 것은 환경마다 내용을 손으로 고치고 그 내용을 브랜치 사이로 merge해 옮기는 방식이다. Stage 브랜치는 환경 수만큼 있어도 내용이 `main`과 Freight에서 기계적으로 만들어지므로, dev에서 검증한 Freight가 그대로 prod 렌더링의 입력이 된다. Kargo가 Stage 브랜치를 권하는 실무적인 이유는 [Kargo](../../../../DevOps/Kubernetes/tools/Argo/Kargo.md#대표-패턴)에 정리했다.

---
참고

- <https://dora.dev/capabilities/trunk-based-development/>
- <https://trunkbaseddevelopment.com/>
- <https://trunkbaseddevelopment.com/short-lived-feature-branches/>
- <https://trunkbaseddevelopment.com/feature-flags/>
- <https://trunkbaseddevelopment.com/branch-by-abstraction/>
- <https://trunkbaseddevelopment.com/branch-for-release/>
- <https://trunkbaseddevelopment.com/alternative-branching-models/>
- <https://martinfowler.com/articles/branching-patterns.html>
- <https://scottchacon.com/2011/08/31/github-flow/>
- <https://web.archive.org/web/20180102202556/https://guides.github.com/introduction/flow/>
- <https://www.thoughtworks.com/insights/blog/continuous-delivery/managing-feature-toggles-teams>
- <https://arxiv.org/abs/2007.05760>
- <https://docs.getunleash.io/concepts/feature-flags>
- <https://launchdarkly.com/docs/home/releases/flag-health>
- <https://launchdarkly.com/docs/home/flags/code-references>
- <https://doi.org/10.1145/3377813.3381350>
- <https://www.uber.com/ci/en/blog/piranha>
- <https://doi.org/10.1145/3656429>
- <https://shopify.engineering/successfully-merging-work-1000-developers>
- <https://ai.engineer/talks/7b9tov5Uc5s-rebuilding-ci-ai-scale-commit-volume>
- <https://trunk.io/customers/faire>
- <https://mergify.com/reports/state-of-merge-queues-2026>
- <https://getdx.com/blog/state-of-ai-impact-in-engineering-q3-report>
- <https://www.anthropic.com/engineering/redesigning-source-control>
- <https://youtu.be/WjckELpzLOU?t=5549>
- <https://developers.cyberagent.co.jp/blog/archives/31837>
- <https://tech.mfort.co.kr/blog/2022-08-05-trunk-based-development>
- <https://tech.mfort.co.kr/blog/2022-11-24-feature-toggle>
- <https://blog.3o3.co.kr/231101-insight>
- <https://blog.smply.one/first-half-with-ai/>
- <https://www.ben-morris.com/why-trunk-based-development-isnt-for-everybody>
- <https://www.davefarley.net/?p=269>
- <https://repository.tudelft.nl/file/File_638b4907-2572-4687-8b29-e8422ada4569>
- <https://thinkinglabs.io/articles/2025/08/10/so-yes-trunk-based-development-now-what.html>
- <https://codefresh.io/blog/stop-using-branches-deploying-different-gitops-environments>
- <https://akuity.io/blog/the-rendered-manifests-pattern>
- <https://docs.kargo.io/faqs>
