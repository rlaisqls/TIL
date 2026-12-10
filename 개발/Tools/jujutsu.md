Jujutsu(명령어는 `jj`)는 Git 저장소를 그대로 백엔드로 쓰는 버전 관리 도구이다. Google의 Martin von Zweigbergk가 개인 프로젝트로 시작했고 Rust로 작성됐다. 커밋은 Git 객체로 저장되기 때문에 GitHub 같은 원격 저장소와 그대로 주고받을 수 있고, 같은 디렉터리에서 `git`과 `jj`를 섞어 쓸 수도 있다. 저장 형식은 Git과 같지만 사용 모델은 꽤 다르다. 스테이징 영역이 없고, 작업 중인 파일이 항상 하나의 커밋으로 취급되며, 히스토리를 고치는 작업이 기본 동작으로 설계되어 있다.

아래 출력은 모두 `jj 0.48.0`에서 직접 실행한 결과이다.

## 핵심 개념

### 작업 사본이 곧 커밋

- **스테이징이 없다** Git에서는 파일을 고친 뒤 `git add`로 스테이징하고 `git commit`으로 커밋을 만든다. jj에는 이 두 단계가 없다. 작업 디렉터리 자체가 `@`라는 이름의 커밋이고, `jj` 명령을 실행할 때마다 현재 파일 상태가 `@`에 자동으로 스냅샷된다.

```
$ jj git init
$ echo a > a.txt
$ jj st
Working copy changes:
A a.txt
Working copy  (@) : ussynksy cf2ca586 (no description set)
Parent commit (@-): zzzzzzzz 00000000 (empty) (no description set)
```

- **describe와 new** `a.txt`를 만들기만 했는데 이미 `ussynksy`라는 커밋에 들어가 있다. 이 상태에서 할 일은 커밋 메시지를 붙이고(`jj describe`) 다음 작업을 위한 빈 커밋을 새로 여는 것(`jj new`)이다.

```
$ jj describe -m "add a"
$ jj new -m "add b"
$ echo b > b.txt
$ jj log
@  kkyvoqxs demo@x 2026-12-07 15:55:39 35b23b9d
│  add b
○  ussynksy demo@x 2026-12-07 15:55:39 43c3de49
│  add a
◆  zzzzzzzz root() 00000000
```

- **`jj commit -m "..."`** `describe`와 `new`를 한 번에 하는 단축 명령이다.
  - 메시지 없이 비어 있는 `@`에서 다른 커밋으로 옮겨 가면 그 빈 커밋은 자동으로 버려지기 때문에, 빈 커밋이 쌓이지 않는다.
- **일부만 커밋하기** 스테이징이 없으니 "이 변경 중 일부만 커밋하고 싶다"는 요구는 커밋을 만든 뒤에 나누는 방식으로 처리한다.
  - `jj split`으로 한 커밋을 둘로 쪼개고, `jj squash`로 `@`의 변경을 부모 커밋에 합친다.
  - `jj squash -i`나 `jj split`은 diff 편집기를 띄워 파일이나 hunk 단위로 고를 수 있게 해 준다.

### change ID와 commit ID

`jj log`의 각 줄에는 ID가 두 개 있다. 앞의 `kkyvoqxs`가 change ID, 뒤의 `35b23b9d`가 commit ID이다.

- **commit ID** Git의 커밋 해시와 같아서 내용이나 메시지가 바뀌면 함께 바뀐다.
- **change ID** "이 작업 단위"에 붙은 이름이라 커밋을 수정하거나 리베이스해도 유지된다.
  - jj에서는 커밋을 계속 고쳐 쓰는 것이 일상이라, 명령에 대상을 지정할 때는 주로 change ID를 사용한다.
  - 겹치지 않는 앞부분만 적어도 되고, 터미널에서는 그 최소 접두사가 색으로 강조된다.
  - `k`~`z` 범위의 글자만 사용한다. 0~9, a~f로 이루어진 commit ID와 글자가 겹치지 않아서 어떤 ID인지 헷갈리지 않는다.

### 자손 커밋은 자동으로 따라온다

- **자동 리베이스** 과거 커밋을 고치면 그 위에 쌓인 커밋들은 jj가 자동으로 리베이스한다.
  - 예를 들어 위 상태에서 `jj edit ussynksy`로 "add a" 커밋으로 이동해 파일을 고치면, "add b"는 수정된 "add a" 위로 자동으로 옮겨진다.
  - Git에서 `git rebase -i`로 `edit`을 지정하고 `--continue`를 반복하던 작업이 그냥 "그 커밋으로 가서 고친다"가 된다.
- **`jj edit` 대신 `jj new` + `jj squash`** `jj edit`으로 과거 커밋에 직접 들어가면 그 뒤로 고친 내용이 전부 그 커밋에 들어간다. 그래서 보통은 `jj new <커밋>`으로 그 위에 빈 커밋을 만들어 수정한 다음 `jj squash`로 합치는 방식을 더 많이 사용한다.

### 충돌도 커밋에 기록된다

- **멈추지 않는 rebase** Git의 rebase는 충돌이 나면 멈추고, 해결할 때까지 저장소가 "rebase 진행 중" 상태로 남는다. jj는 충돌을 커밋 안에 그대로 기록하고 작업을 끝까지 진행한다.

```
$ jj rebase -s wpvumnwn -o @
Rebased 2 commits to destination.
New conflicts appeared in 2 commits:
  xytlkzuo c2d70221 (conflict) add b
  wpvumnwn 7e11ac92 (conflict) add a
Hint: To resolve the conflicts, start by creating a commit on top of
the first conflicted commit:
  jj new wpvumnwn
Then use `jj resolve`, or edit the conflict markers in the file directly.
Once the conflicts are resolved, you can inspect the result with `jj diff`.
Then run `jj squash` to move the resolution into the conflicted commit.

$ jj log
×  xytlkzuo demo@x 2026-12-07 15:55:47 c2d70221 (conflict)
│  add b
×  wpvumnwn demo@x 2026-12-07 15:55:47 7e11ac92 (conflict)
│  add a
@  mrpwuoyn demo@x 2026-12-07 15:55:47 ac734379
│  other a
◆  zzzzzzzz root() 00000000
```

- **충돌 해결** 리베이스는 완료됐고, 충돌이 있는 커밋은 `×`로 표시된다.
  - 원하는 때에 힌트대로 `jj new wpvumnwn`으로 그 위에 올라가 파일을 고치고 `jj squash`로 합쳐서 해결한다.
  - 가장 아래 충돌 커밋을 해결하면 자동 리베이스 덕분에 그 위 커밋들의 충돌도 함께 풀리는 경우가 많다.
- **충돌 마커** Git과 모양이 다르다. 한쪽은 스냅샷으로, 다른 쪽은 공통 조상에서의 diff로 보여 준다.

```
<<<<<<< conflict 1 of 1
%%%%%%% diff from: zzzzzzzz 00000000 (parents of rebased revision)
\\\\\\\        to: mrpwuoyn ac734379 "other a" (rebase destination)
+x
+++++++ xytlkzuo 5d1838f3 "add b" (rebased revision)
a
>>>>>>> conflict 1 of 1 ends
```

  - "리베이스 대상 쪽에서는 빈 파일에 `x`를 추가했고, 리베이스되는 쪽의 내용은 `a`이다"라고 읽으면 된다.

### 모든 작업은 operation log에 남는다

- **operation log** jj는 커밋 히스토리와 별도로 "저장소에 어떤 작업을 했는지"를 기록한다. 스냅샷, describe, rebase, bookmark 생성 같은 모든 변경이 한 줄씩 쌓인다.

```
$ jj op log --limit 3
@  49ff0ab94678 rlaisqls@rlaisqlsinflab.local default@ now, lasted 6 milliseconds
│  create bookmark feat pointing to commit 43c3de493581d3ab4a60e1201825355bb12d4b97
│  args: jj bookmark create feat -r @-
○  7d73fef963b7 rlaisqls@rlaisqlsinflab.local default@ now, lasted 15 milliseconds
│  snapshot working copy
│  args: jj log
○  e728358fcaea rlaisqls@rlaisqlsinflab.local default@ now, lasted 11 milliseconds
│  new empty commit
│  args: jj new -m 'add b'

$ jj undo
Undid operation: 49ff0ab94678 (2026-12-07 15:55:39) create bookmark feat pointing to commit 43c3de49...
Restored to operation: 7d73fef963b7 (2026-12-07 15:55:39) snapshot working copy
```

- **`jj undo` / `jj redo`** 마지막 작업을 되돌리고, 되돌린 것을 다시 적용한다.
- **`jj op restore <operation-id>`** 특정 시점의 저장소 상태 전체로 돌아간다.
- **reflog와 비교** Git에서 [git reflog](./Git/git%20reflog.md)를 뒤져 복구하던 상황을 jj에서는 위 명령들로 처리한다. reflog가 브랜치 포인터의 이동만 기록하는 데 비해, operation log는 모든 bookmark와 작업 사본 상태까지 한꺼번에 되돌린다.

### 브랜치 대신 bookmark

- **bookmark** Git 브랜치에 대응하는 이름표이다. Git과 동기화할 때 bookmark는 Git 브랜치로, Git 브랜치는 bookmark로 변환된다.
- **따라 움직이지 않는다** Git 브랜치와 가장 다른 점은 새 커밋을 만들어도 bookmark가 따라 움직이지 않는다는 것이다.
  - jj에서는 브랜치 이름 없이 커밋을 쌓아 가는 것이 기본이고, bookmark는 푸시할 때처럼 이름이 필요할 때만 붙인다.
  - 작업이 진행되면 `jj bookmark move <이름> --to @`나 `jj bookmark set <이름> -r @`으로 직접 옮긴다.
- **이름 없는 커밋도 남는다** 이름 없는 커밋도 `jj log`에 계속 보이기 때문에 잃어버리지 않는다. Git에서 브랜치 없이 만든 커밋은 detached HEAD에서 벗어나는 순간 찾기 어려워지지만, jj에서는 `jj abandon`으로 직접 버리기 전까지 남아 있다.

### revset

커밋을 지정하는 자리에는 revset이라는 작은 쿼리 언어를 쓸 수 있다.

- **`@`** 작업 사본 커밋
- **`@-`, `@--`** 부모, 조부모
- **`root()`** 모든 커밋의 공통 루트
- **`trunk()`** 원격의 기본 브랜치(main, master 등)
- **`x::y`** x의 자손이면서 y의 조상인 커밋들
- **`::x` / `x::`** x의 모든 조상 / 모든 자손
- **`mine()`** 내가 작성한 커밋
- **`conflicts()`** 충돌이 있는 커밋
- **`description(substring:"fix")`** 메시지에 `fix`가 들어간 커밋
- **`a | b`, `a & b`, `~a`** 합집합, 교집합, 여집합
- **쓰는 곳** `jj log -r 'mine() & ::@'`처럼 `jj log -r`과 함께 쓰거나, `jj rebase -s 'conflicts()' -o trunk()`처럼 다른 명령의 인자로 사용한다.

## Git 명령과 대응 관계

- **`git init`** → `jj git init` (기본으로 `.git`과 `.jj`를 함께 만든다)
- **`git clone <url>`** → `jj git clone <url>`
- **`git status`** → `jj st`
- **`git log --graph`** → `jj log`
- **`git diff` / `git diff --cached`** → `jj diff` (스테이징이 없으니 하나뿐)
- **`git add . && git commit -m`** → `jj commit -m`
- **`git commit --amend`** → 그냥 파일을 고친다 (`@`가 이미 그 커밋) / 메시지는 `jj describe`
- **`git commit --amend` (부모 커밋에 합치기)** → `jj squash`
- **`git checkout <commit>`** → `jj new <commit>` (그 위에 새 커밋) 또는 `jj edit <commit>`
- **`git switch -c feat`** → `jj new trunk()` 후 필요할 때 `jj bookmark create feat -r @`
- **`git rebase main`** → `jj rebase -b @ -o main`
- **`git rebase -i` (순서 바꾸기·편집)** → `jj rebase -r`, `jj edit`, `jj squash`, `jj split`, `jj arrange`
- **`git stash`** → `jj new @-` (현재 작업은 형제 커밋으로 그대로 남는다)
- **`git reset --hard`** → `jj abandon` 또는 `jj restore`
- **`git revert <commit>`** → `jj revert -r <commit>`
- **`git reflog`** → `jj op log`, `jj undo`
- **`git fetch`** → `jj git fetch`
- **`git push`** → `jj git push`
- **`jj rebase`의 플래그** 무엇을 옮길지에 따라 나뉜다. 목적지는 `-o`(`--onto`)로 준다.
  - `-r`은 지정한 커밋만 떼어 옮기고, 자손은 원래 부모에 붙는다.
  - `-s`는 그 커밋과 모든 자손을 옮긴다.
  - `-b`는 그 커밋이 속한 브랜치 전체를 옮긴다.

## GitHub와 함께 쓰기

```bash
jj git clone git@github.com:owner/repo.git
cd repo

jj new trunk()                  # main 위에서 새 작업 시작
# ... 파일 수정 ...
jj commit -m "feat: something"

jj git push -c @-               # push-<change id> 이름의 bookmark를 자동으로 만들어 푸시
```

- **`jj git push -c`** bookmark 이름을 고민하지 않고 PR을 올릴 때 편하다. 이름을 직접 정하고 싶으면 `jj bookmark create feat -r @-`로 만든 뒤 `jj git push -b feat`로 푸시한다.
- **리뷰 반영** 해당 커밋을 직접 고친다.
  - 자손 커밋은 자동으로 리베이스되고, bookmark는 그 커밋의 change를 가리키고 있어서 고친 커밋으로 함께 옮겨진다.
  - 이후 `jj git push`를 다시 실행하면 force push가 필요한 경우 jj가 알아서 처리한다. jj는 원격이 마지막 fetch 이후 바뀌지 않았는지 확인한 뒤에만 덮어쓰기 때문에, 다른 사람의 푸시를 실수로 지우지 않는다.
- **원격 브랜치 가져오기** `jj bookmark track <이름>@origin`으로 추적을 시작한다.
- **고칠 수 없는 커밋** jj는 히스토리 수정이 쉬운 대신, 이미 공유된 커밋을 실수로 고치지 않도록 일부 커밋을 immutable로 취급한다.
  - 기본값은 `trunk()`와 그 조상, 태그, 추적하지 않는 원격 bookmark이다.
  - 이 커밋들을 수정하려는 명령은 오류로 거부되고, `jj log`에서는 `◆`로 표시된다.
  - 범위는 설정의 `revset-aliases."immutable_heads()"`로 바꿀 수 있다.

## Git hook은 실행되지 않는다

jj는 `.git/hooks`나 husky에 걸어 둔 hook을 실행하지 않는다. `jj commit`이나 `jj describe`를 해도 `pre-commit`·`prepare-commit-msg`가 돌지 않고, `jj git push`를 해도 `pre-push`가 돌지 않는다. colocated 저장소에서 `git commit`·`git push`를 직접 쓸 때만 원래 hook이 돈다.

### 왜 없나

관련 논의는 2022년에 열린 [#405](https://github.com/jj-vcs/jj/issues/405)에서 지금까지 이어지고 있다. 아직 결론은 없고, 거절된 기능도 아니다.

- **커밋하는 순간이 뚜렷하지 않다** Git hook은 `git add`로 index를 채운 뒤 `git commit`을 치는 순간에 맞춰 돈다. jj에는 index가 없고, 거의 모든 명령이 시작할 때 작업 사본을 `@`에 자동으로 스냅샷하며, `describe`·`squash`·`rebase`로 커밋을 계속 다시 쓴다. 그래서 어느 명령에 pre-commit을 걸어야 할지 정하기 어렵다. (이 항목은 이슈와 FAQ를 읽고 내린 해석이다.)
- **"각 커밋에 명령을 실행하는 문제"로 본다** martinvonz는 이슈에서 이 문제를 hook 실행보다 "각 커밋에 명령을 실행하는 것"으로 보는 게 맞다고 했다. 스택의 커밋마다 테스트를 돌려 어느 커밋이 통과하는지 보는 일도 같은 문제이다. 이렇게 보면 hook은 지금 커밋 하나에만 도는 반쪽짜리 해법이다. 그래서 jj는 hook 대신 `jj fix`와 `jj run`을 만들었다.
- **hook 도구가 git 저장소를 전제로 한다** pre-commit.com 같은 도구는 git index와 git 저장소가 있다고 가정한다. jj는 git 이외의 백엔드도 고려하는 설계라 git에만 묶이는 연동을 바라지 않았다.
- **jj에 맞는 hook 제안** 2026년 6월 이슈에 `before-push`·`after-bookmark-move` 같은 이벤트에 명령을 거는 방식이 제안됐지만, 아직 정해지지 않았다.

### 대신 쓰는 방법

- **`jj fix`** 설정한 포맷터를 여러 커밋에 한꺼번에 적용하고 결과를 각 커밋에 반영한다. 도구가 파일 내용을 stdin으로 받아 stdout으로 내보내야 하므로, 파일을 직접 고치는 스크립트는 붙일 수 없다.

```toml
[fix.tools.biome]
command = ["$root/node_modules/@biomejs/biome/bin/biome", "format", "--stdin-file-path=$path"]
patterns = ["glob:'**/*.ts'", "glob:'**/*.tsx'"]
```

- **`jj run`** 리비전마다 격리된 작업 사본을 만들어 명령을 실행하고, 바뀐 내용을 그 리비전에 반영한 뒤 자손을 리베이스한다. 파일을 직접 고치는 스크립트도 쓸 수 있다. 커밋을 바꾸지 않고 검사만 하려면 `--ignore-changes`를 준다.

```bash
jj run -r 'trunk()..@' -j 4 -- ./scripts/format.sh
```

- **`jj util exec` alias** 검사 스크립트를 실행한 뒤 jj 명령을 부르는 alias를 만든다. 스크립트에는 `JJ_WORKSPACE_ROOT`가 넘어온다.

```toml
[aliases]
ci   = ["util", "exec", "--", "bash", "-c", '~/.config/jj/hooks.sh ci "$@"', ""]
push = ["util", "exec", "--", "bash", "-c", '~/.config/jj/hooks.sh push "$@"', ""]
```

  - `commit`처럼 내장 명령 이름으로는 alias를 만들 수 없다(`Cannot define an alias that overrides the built-in command 'commit'`). 그래서 그냥 `jj commit`을 치면 검사를 건너뛴다.
  - husky hook을 옮길 때는 `git diff --cached` 대신 `jj diff -r @ --summary`로 바뀐 파일을 찾고, `git config user.email` 대신 `jj config get user.email`을 본다. jj는 다음 명령에서 작업 사본을 자동으로 스냅샷하므로 스크립트가 파일을 고친 뒤 `git add`할 필요가 없다.
  - 브랜치 이름으로 커밋 메시지를 고치던 `prepare-commit-msg`는 jj에 "현재 브랜치"가 없어서 `heads(::@- & bookmarks())`로 가장 가까운 bookmark를 찾아 흉내 낸다. 커밋하기 전에 bookmark를 먼저 만들어 둬야 한다.
- **push 래퍼** [jj-hooks](https://docs.rs/crate/jj-hooks/latest)처럼 `jj git push`를 감싸 pre-commit·prek·lefthook hook을 push 대상 커밋마다 임시 `git worktree`에서 실행하는 도구도 있다.

## 주의할 점

- **모든 파일이 스냅샷된다** 명령을 실행할 때마다 작업 디렉터리 전체가 스냅샷되므로, `.gitignore`에 없는 파일은 모두 커밋에 들어간다. `.env` 같은 파일을 만들었다면 jj 명령을 실행하기 전에 무시 목록에 넣어야 한다. 이미 들어갔다면 `.gitignore`에 추가한 뒤 `jj file untrack <경로>`로 뺀다.
- **colocated 저장소** `.git`과 `.jj`가 함께 있으면 jj가 매 명령마다 Git 쪽 상태를 가져오고 내보낸다. `git` 명령을 써도 되지만, Git 입장에서는 대부분 detached HEAD 상태로 보인다. Git 쪽에서 rebase처럼 진행 중인 상태를 남기는 작업은 끝낸 뒤에 jj를 쓰는 것이 안전하다.
- **divergent change** 같은 change ID가 두 개의 보이는 커밋으로 갈라지면 `jj log`에 `qwpwxvsy/0`, `qwpwxvsy/1`처럼 change ID 뒤에 번호가 붙고 `(divergent)`로 표시된다. 다른 머신에서 같은 커밋을 고쳐 푸시했을 때 주로 생기며, 한쪽을 `jj abandon`하거나 `jj converge`로 정리한다.
- **푸시 전 bookmark 확인** 새 커밋을 만들어도 bookmark는 움직이지 않으므로, 푸시하기 전에 bookmark가 원하는 커밋을 가리키는지 `jj log`로 확인한다.

---
참고

- <https://github.com/jj-vcs/jj>
- <https://jj-vcs.github.io/jj/latest/>
- <https://jj-vcs.github.io/jj/latest/git-comparison/>
- <https://jj-vcs.github.io/jj/latest/revsets/>
- <https://steveklabnik.github.io/jujutsu-tutorial/>
- <https://github.com/jj-vcs/jj/issues/405>
- <https://jj-vcs.github.io/jj/latest/FAQ/>
