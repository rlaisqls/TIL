
GitFlow의 브랜치 전략의 복잡한 부분을 생략하여 간략화한 브랜치 전략이다. github flow는 master 브랜치 하나만을 가지고 진행하는 방식이다.

<br>
<img src="https://user-images.githubusercontent.com/43775108/125813582-d1500c51-e1af-44e7-9f90-83901dfec03f.png">
<br>

GitHub Flow는 `master`와 `feature`, 두개의 브랜치로 나뉜다.

Github Flow의 개발 과정은 다음과 같다.

1. master 브랜치에서 개발이 시작된다.
2. 기능이나 버그에 대해 issue를 작성한다.
3. 팀원들이 issue 해결을 위해 master 브랜치에서 생성한 `feature/{구현기능}` 브랜치에서 개발을 진행하고 커밋한다.
4. 개발한 코드를 master 브랜치에 병합할 수 있도록 요청을 보낸다.
    즉, **pull request**를 날린다.
5. pull request를 통해 팀원들간에 피드백을 주고받거나 버그를 찾는다. 
6. 모든 리뷰가 이뤄지면 테스트를 진행한 후 master 브랜치에 머지한다.

github flow는 시시각각 master에 머지될 때마다 배포가 이루어지는 것이 좋다. 따라서 CI/CD를 통한 배포 자동화를 적용하는 것이 좋다.

## 배포 시점

언제 배포하는지는 GitHub Flow를 설명한 글마다 다르다.

| 출처 | 순서 |
|---|---|
| Scott Chacon, [GitHub Flow](https://scottchacon.com/2011/08/31/github-flow/) (2011) | 리뷰 → master에 머지 → 곧바로 배포 |
| GitHub, [Understanding the GitHub flow](https://web.archive.org/web/20180102202556/https://guides.github.com/introduction/flow/) (2018년 1월 아카이브) | 리뷰 → feature 브랜치를 production에 배포해 확인 → master에 머지 |
| GitHub Docs, [GitHub flow](https://docs.github.com/en/get-started/using-github/github-flow) (2026-12 기준) | 리뷰 → 머지 → 브랜치 삭제. 배포 단계는 없다. |

GitHub Flow를 처음 소개한 2011년 글은 "master에 있는 것은 언제나 배포할 수 있다"를 유일한 규칙으로 두고, 머지한 뒤 곧바로 배포하라고 했다. 당시 GitHub에서는 하루에 24번쯤 배포했다고 한다. 2018년 무렵의 GitHub 가이드는 머지 전에 feature 브랜치를 production에 배포해 확인하고, 문제가 생기면 기존 master를 다시 배포해 되돌린 뒤 머지하는 순서로 바뀌었다. 지금의 GitHub Docs는 배포를 흐름에서 빼고 PR과 머지까지만 설명한다.

머지 전에 브랜치를 배포하는 방식에는 위험이 있다. 배포만 하고 머지하지 않으면 다음 배포에서 그 변경이 빠진다. 브랜치에 master의 최근 변경이 없으면 그 배포 자체가 이전 배포를 되돌린다([Alternative branching models](https://trunkbaseddevelopment.com/alternative-branching-models/)). [Trunk-Based Development](./Trunk-Based%20Development.md)는 머지한 뒤 trunk에서 배포하고 feature 브랜치를 이틀 안에 합친다는 점을 빼면 GitHub Flow와 거의 같다.

---
참고

- <https://scottchacon.com/2011/08/31/github-flow/>
- <https://web.archive.org/web/20180102202556/https://guides.github.com/introduction/flow/>
- <https://docs.github.com/en/get-started/using-github/github-flow>
- <https://trunkbaseddevelopment.com/alternative-branching-models/>

pull request에서 충분한 리뷰와 피드백이 진행되지 않으면 배포된 코드에서 버그가 발생할 수 있으므로 주의해야한다.