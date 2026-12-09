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

## 미완성 기능을 trunk에 넣는 방법

브랜치에서 완성될 때까지 기다리지 않으므로, 아직 사용자에게 보이면 안 되는 코드도 trunk에 들어간다. 이 코드를 숨기는 기법이 두 가지 있다.

### Feature flag

미완성 기능을 플래그로 꺼 둔 채 배포한다([Feature flags](https://trunkbaseddevelopment.com/feature-flags/)). 기능이 완성되면 플래그를 켜고, 일부 사용자에게만 켜서 점진적으로 공개할 수도 있다. trunkbaseddevelopment.com은 코드 곳곳에 `if/else`를 두기보다 추상화를 하나 만들고, 애플리케이션이 시작될 때 플래그를 보고 어느 구현을 쓸지 한 번만 고르라고 권한다.

플래그는 짧게 쓰고 지워야 한다. 지우지 않은 플래그가 쌓이면 테스트해야 할 조합이 늘어나고, 같은 페이지는 feature 브랜치도 처음에는 짧게 쓰려다 길어졌다는 점을 들어 플래그도 같은 길을 갈 수 있다고 경고한다.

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

## main line

main line은 문서에 따라 정반대의 뜻으로 쓰인다.

- DORA와 Fowler는 mainline을 trunk, `main`과 같은 뜻으로 사용한다. 이때 "mainline 개발"은 TBD와 같은 말이다.
- trunkbaseddevelopment.com은 ClearCase 시절에 퍼진 "Mainline" 브랜치 모델을 TBD의 반대로 소개한다. 이 모델에서는 영원히 사는 mainline에서 프로젝트 브랜치를 따서 오래 개발하고, 그 브랜치에서 릴리스한 뒤 mainline으로 크게 머지한다. cherry-pick은 거의 쓰지 않고 "아직 안 합친 것 전부"를 합친다.

그래서 mainline이라는 단어가 나오면 trunk를 가리키는지, 이 옛 모델을 가리키는지 문맥으로 확인해야 한다.

## 배포 파이프라인과의 관계

TBD에서는 trunk 커밋 하나가 곧 배포 후보이다. 그 커밋으로 아티팩트를 한 번만 빌드하고, 같은 아티팩트를 dev → staging → prod로 옮기면 dev에서 검증한 것과 prod에 나가는 것이 같다. 환경마다 브랜치를 두고 따로 빌드하면 이 보장이 깨진다. [Kargo](../../../../DevOps/Kubernetes/tools/Argo/Kargo.md)는 이렇게 한 번 빌드한 아티팩트를 환경 사이로 옮기는 과정을 관리하는 도구라서 TBD와 잘 맞는다.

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
