GitHub merge queue는 PR을 base 브랜치에 바로 머지하지 않고 대기열에 넣어, 앞선 PR들과 합친 결과로 CI를 다시 돌린 뒤 통과한 것만 순서대로 머지하는 기능이다. 머지가 많은 브랜치에서 각 PR은 CI를 통과했는데 합친 뒤 브랜치가 깨지는 일을 막는 것이 목적이다([Managing a merge queue](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-a-merge-queue)).

PR의 CI는 PR을 연 시점의 base 브랜치를 기준으로 돈다. 그 사이 다른 PR이 먼저 머지되면, 이 PR이 통과한 CI는 이미 지난 base를 기준으로 한 결과가 된다. 예를 들어 PR A가 함수 `foo`의 이름을 `bar`로 바꾸고, PR B가 `foo`를 새로 호출한다고 하자. 두 PR은 각자 옛 main 기준으로 CI를 통과하고 Git 충돌도 없지만, 둘 다 머지하면 main은 빌드되지 않는다.

GitHub에는 원래 이를 막는 브랜치 보호 설정 "Require branches to be up to date before merging"이 있다. 이 설정을 켜면 base가 바뀔 때마다 PR 작성자가 브랜치를 최신 base로 갱신하고 CI를 다시 기다려야 한다. 하루에 PR이 수십 개 머지되는 브랜치에서는 갱신하고 CI를 기다리는 사이 또 다른 PR이 먼저 머지되어, 다시 갱신해야 하는 일이 반복된다. merge queue는 같은 보장을 주면서 이 갱신과 재검증을 작성자 대신 자동으로 한다.

[Trunk-Based Development](./Flow/Trunk-Based%20Development.md)처럼 여러 사람이 하루에도 여러 번 trunk에 머지하면서 trunk를 항상 배포 가능하게 지켜야 하는 팀에 특히 맞는다.

## 동작 방식

필수 검사를 통과한 PR은 쓰기 권한이 있는 사용자가 대기열에 넣을 수 있다. merge queue는 대기열에 들어온 PR마다 `gh-readonly-queue/{base 브랜치}/` 접두사가 붙은 임시 브랜치를 만든다. 이 임시 브랜치에는 최신 base, 대기열에서 앞선 PR들의 변경, 이 PR의 변경이 모두 들어간다. 이 묶음을 merge group이라고 부른다. merge queue는 merge group마다 CI를 요청하고, 필수 검사를 통과하면 그 임시 브랜치를 base에 머지한다. 머지 순서는 대기열에 들어온 순서(FIFO)이다.

PR `#1`과 `#2`가 차례로 들어오면 다음과 같이 진행된다.

1. `#1`이 들어오면 base + `#1`로 임시 브랜치를 만들고 CI를 요청한다.
2. `#2`가 들어오면 base + `#1` + `#2`로 임시 브랜치를 만들고 CI를 요청한다. `#1`의 CI가 끝나기를 기다리지 않는다.
3. 두 임시 브랜치가 모두 통과하면 base + `#1` + `#2` 브랜치를 base에 머지한다. 두 PR의 변경이 함께 들어간다.

`#2`의 임시 브랜치가 `#1`을 포함하므로, `#1`이 끝나기를 기다리지 않고 두 CI를 동시에 돌려도 `#2`의 결과는 "`#1`까지 머지된 base에 `#2`를 얹은 상태"의 검증이 된다. 그래서 대기열이 길어도 CI를 하나씩 순서대로 돌릴 때보다 빨리 머지된다

### 실패했을 때

1. base + `#1`, base + `#1` + `#2` 두 임시 브랜치의 CI가 돌고 있다.
2. base + `#1`이 실패하면 `#1`을 대기열에서 뺀다.
3. `#2`의 임시 브랜치를 base + `#2`로 다시 만들고 CI를 다시 돌린다.
4. 통과하면 `#1` 없이 `#2`만 머지한다.

PR이 대기열에서 빠지는 이유는 다음 네 가지이고, 빠진 이유는 PR 타임라인에 남는다.

- merge group의 CI가 실패했다.
- 설정한 시간 안에 CI 결과가 오지 않았다.
- 사용자가 API나 화면에서 뺐다.
- 자동으로 풀 수 없는 브랜치 보호 규칙 위반이 생겼다.

### 대기열 맨 앞으로 넣기

PR을 넣을 때 대기열 맨 앞으로 보낼 수 있다. 이러면 이미 돌고 있던 모든 merge group이 새 PR을 포함하도록 다시 만들어지고 CI도 처음부터 다시 돈다. 앞선 PR들의 변경 위에 쌓인 순서가 깨지기 때문이다. 자주 쓰면 전체 머지 속도가 느려지므로 긴급 수정에만 쓰는 것이 맞다.

## CI 설정

merge queue는 merge group의 필수 검사 결과가 보고될 때까지 기다린다. 그래서 CI가 merge group에서도 돌도록 바꿔야 한다. 이를 빠뜨리면 필수 검사가 보고되지 않아 대기열에서 머지가 실패한다.

GitHub Actions에서는 `merge_group` 이벤트를 트리거에 추가한다. `merge_group`은 `pull_request`, `push`와 별개의 이벤트이다. PR에서도, 대기열에서도 같은 필수 검사를 보고하는 워크플로의 예시이다.

```yaml
on:
  pull_request:
  merge_group:
```

다른 CI 서비스를 쓰면 `gh-readonly-queue/{base 브랜치}`로 시작하는 브랜치에 push될 때 빌드하도록 설정한다. 이 임시 브랜치의 커밋 SHA는 PR의 SHA와 다르다.

## 설정 항목

브랜치 보호 규칙이나 ruleset에서 "Require merge queue"를 켜면 다음을 정할 수 있다. 브랜치 이름 패턴에 `*`를 쓴 브랜치 보호 규칙에는 merge queue를 켤 수 없다.

| 설정 | 내용 |
|---|---|
| Merge method | 대기열의 PR을 merge, rebase, squash 중 어떤 방식으로 합칠지 정한다. |
| Build concurrency | 동시에 보낼 `merge_group` 웹훅 수, 즉 동시에 돌릴 CI 빌드 수이다. 1~100. |
| Only merge non-failing pull requests | 켜면 모든 PR이 각자 필수 검사를 통과해야 머지된다. 끄면 그룹의 마지막 PR이 통과했을 때 앞선 PR이 실패했더라도 함께 머지한다. 마지막 PR의 merge group에는 앞선 변경이 모두 들어 있으므로, 그 merge group이 통과했다면 합친 결과는 검증된 셈이기 때문이다. flaky 테스트 때문에 대기열이 멈추는 것을 피하고 싶을 때 끈다. |
| Status check timeout | CI 결과를 얼마나 기다린 뒤 실패로 볼지 정한다. |
| Merge limits | 한 번에 base에 머지할 PR 수의 최솟값과 최댓값(1~100), 최솟값을 채우지 못했을 때 기다릴 시간을 정한다. |

Merge limits는 CI 빌드를 묶는 설정이 아니라, CI를 통과한 merge group을 base에 머지할 때 몇 개씩 묶을지 정하는 설정이다. base에 머지할 때마다 배포가 일어난다면 최댓값을 낮춰 한 번에 배포되는 변경을 줄인다. base에 머지할 때마다 오래 걸리는 빌드나 배포가 돈다면 최솟값을 높여 그 횟수를 줄이고, 대기 시간을 둬서 PR이 적은 시간대에도 머지가 멈추지 않게 한다.

## 사용 조건

(2026-12 기준) GitHub.com에서는 organization이 소유한 public 레포, 그리고 GitHub Enterprise Cloud를 쓰는 organization의 private 레포에서 쓸 수 있다. 개인 계정 레포에서는 쓸 수 없다. GitHub Enterprise Server에서는 organization이 소유한 모든 레포에서 쓸 수 있다.

---
참고

- <https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-a-merge-queue>
- <https://github.com/github/docs/blob/1786ead80137c817211938e68b02e3cf23b848dd/content/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-a-merge-queue.md>
- <https://github.com/github/docs/blob/1786ead80137c817211938e68b02e3cf23b848dd/data/reusables/pull_requests/merge-queue-overview.md>
