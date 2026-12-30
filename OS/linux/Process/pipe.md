
Linux에서 pipe는 한 프로세스에서 다른 프로세스로 정보를 넘겨주는 방법 중 하나이다.

아래와 같이 사용하면 왼쪽 명령어의 결과(output)을 오른쪽에 있는 명령어에 입력(input)으로 전달한다. 즉, 좌측의 stdout을 우측의 stdin으로 넘긴다고 생각하면 된다.

```bash
$ ps -ef | grep bash
```

> Redirect(`>`)는 프로그램의 결과 혹은 출력(output)을 파일이나 다른 스트림으로 넘길 때 사용되는 반면, pipe(`|`)는 프로세스로 넘겨준다는 점이 차이이다.

## 동시 실행

파이프로 이은 명령들은 앞 명령이 끝난 뒤에 뒤 명령이 시작되는 게 아니라 동시에 실행된다. 셸이 명령마다 프로세스를 하나씩 띄우고 앞 프로세스의 stdout을 뒤 프로세스의 stdin에 이어 주기만 할 뿐, 앞 명령의 결과를 모았다가 넘겨주진 않는다. ([Pipelines](https://www.gnu.org/software/bash/manual/html_node/Pipelines.html))

아래 명령이 순서대로 실행된다면 `hello`가 3초 뒤에 나와야 하지만 실제로는 바로 찍힌다. 셸은 파이프라인의 모든 명령이 끝나기를 기다리기 때문에 프롬프트는 3초 뒤에 돌아온다.

```bash
$ sleep 3 | echo hello
```

순서가 있는 것처럼 보이는 이유는 커널이 두 프로세스의 속도를 맞춰 주기 때문이다. ([pipe(7)](https://man7.org/linux/man-pages/man7/pipe.7.html))

- 파이프가 비어 있으면 읽는 쪽의 `read()`가 데이터가 들어올 때까지 멈춘다.
- 파이프가 가득 차면 쓰는 쪽의 `write()`가 빈 공간이 생길 때까지 멈춘다. 기본 용량은 16페이지(페이지가 4KB이면 64KB)이다.

덕분에 `tail -f app.log | grep ERROR`처럼 앞 명령이 끝나지 않아도 뒤 명령이 결과를 내보낼 수 있고, 큰 데이터를 흘려보내도 파이프에는 용량만큼만 쌓인다. (`sort`는 입력을 끝까지 읽어야 순서를 정할 수 있으니 그 전까지는 뒤 명령이 기다리게 된다.)

## SIGPIPE

읽는 쪽이 모두 닫힌 파이프에 `write()`를 호출하면 커널이 쓰는 프로세스에 `SIGPIPE`(13번)를 보낸다. 기본 동작이 종료라서 프로세스가 그대로 죽는데, 이 시그널을 무시하도록 해 둔 프로세스에서는 `write()`가 `EPIPE`로 실패한다. 다른 시그널은 [signal](./signal.md) 노트의 표에 정리해 두었다.

`yes`는 `y`를 끝없이 출력하는 명령이지만, `head`가 한 줄만 읽고 끝나면 `SIGPIPE`를 받아 같이 멈춘다. Bash는 시그널 N으로 죽은 명령의 종료 코드를 128+N으로 나타내니까 141(128+13)이 나온다.

```bash
$ yes | head -1
y
$ echo "${PIPESTATUS[@]}"
141 0
```

### pipefail과 함께 쓸 때

파이프라인의 종료 코드는 기본적으로 마지막 명령의 종료 코드라서 앞 명령이 `SIGPIPE`로 죽어도 티가 나지 않는다. 하지만 `set -o pipefail`을 켜면 실패한 명령 중 가장 오른쪽 명령의 종료 코드를 쓰기 때문에, 의도된 종료까지 실패로 잡히게 된다.

```bash
$ set -o pipefail
$ yes | head -1
y
$ echo $?
141
```

`sort -r file | head -1`처럼 출력이 짧은 명령은 실행할 때마다 결과가 달라질 수 있어서 더 헷갈린다. `sort`가 다 쓴 뒤에 `head`가 끝나면 0이지만, `head`가 먼저 끝나고 `sort`가 나머지를 쓰면 141이다.

그러면 파이프 용량보다 훨씬 작은 두 줄짜리 파일은 안전한 걸까? 출력을 `write()` 한 번으로 다 쓴다면 그렇지만, Alpine의 BusyBox `sort`를 `strace`로 보니 한 줄씩 두 번에 나눠 쓰고 있었다. 첫 줄을 받은 `head`가 둘째 `write()`보다 먼저 끝나면 두 줄로도 141이 난다.

앞 명령이 `SIGPIPE`를 받지 않게 하려면 입력을 끝까지 읽는 명령을 뒤에 두면 된다. `tail -1`은 끝까지 읽어야 어느 줄이 마지막인지 알 수 있으니까 말이다.

```bash
$ sort file | tail -1
```

나의 경우엔 `pipefail`을 켠 배포 스크립트가 `sort -r file | head -1`에서 가끔 141로 실패해서 알게 되었다. 같은 입력으로 다시 돌리면 성공했고, Alpine 컨테이너에서 3,000번 반복했더니 3번 실패했다.

## c언어에서의 pipe

`unistd.h` 헤더의 pipe 함수를 사용하면 프로그램 내에서 pipe를 사용할 수 있다.

```c
#include<unistd.h>
int pipe(int filedes[2]);
```

인자로 받는 파일기술자 배열에서 `[0]`은 읽기용이고 `[1]`은 쓰기용이다. 호출이 성공하면 0을 반환하고, 실패하면 -1을 반환한다.

파일기술자는 파이프 용 특수 파일을 가리키게 되는데, 일반 파일을 다루는 것과 동일하게 사용하면 된다. 

### 예제

pipe를 활용한 프로그래밍 예제를 살펴보자. 

코드는 아래와 같은 동작을 수행한다.

- **부모 프로세스:**
  - for 루프를 통해 msg 배열의 각 문자열을 파이프를 통해 자식 프로세스로 보낸다. 각각의 문자열을 buffer에 복사하고, `write()` 함수를 사용하여 파이프에 쓰기 작업을 수행한다.
  - 첫 버퍼를 출력해보고 버퍼에 msg의 첫 요소를 다시 삽입한다.
  - 마지막으로 "bye!"라는 메시지를 출력한다.
   
- **자식 프로세스:**
  - 파이프를 통해 받은 데이터를 (`read()` 함수를 사용하여) 읽고, 해당 값을 출력한다. 이 과정을 for 루프 안에서 세 번 반복한다.
  - 마지막으로 "bye!"라는 메시지를 출력한다.

```c
#include <unistd.h>
#include <stdio.h>
#include <sys/types.h>
#include <stdlib.h>
#include <string.h>

#define SIZE 512

int main() {
	char *msg[] = {"apple is red", "banana is yellow", "cherry is red"};
	char buffer[SIZE];
	int filedes[2], nread, i;
	pid_t pid;

	if (pipe(filedes) == -1) {
		printf("fail to call pipe()\n");
		exit(1);
	} if ((pid = fork()) == -1) {
		printf("fail to call fork()\n");
		exit(1);
	} else if (pid > 0) {
		for(i = 0 ; i < 3 ; i++){
			strcpy(buffer, msg[i]);
			write(filedes[1], buffer, SIZE);
		}
		nread = read(filedes[0], buffer, SIZE);
		printf("[parent] %s\n", buffer);

		write(filedes[1], buffer, SIZE);
		printf("[parent] bye!\n");
	} else {
		for (i = 0 ; i < 3 ; i++){
		    nread = read(filedes[0], buffer, SIZE);
		    printf("[child] %s\n", buffer);
		}
		printf("[child] bye!\n");
	}
}
```

출력 결과는 아래와 같다.

```c
[parent] apple is red
[parent] bye!
[child] banana is yellow
[child] cherry is red
[child] apple is red
[child] bye!
```

---
참고
- 리눅스 시스템 프로그래밍 수업
- https://tldp.org/LDP/lpg/node11.html
- https://man7.org/linux/man-pages/man2/pipe.2.html
- https://man7.org/linux/man-pages/man7/pipe.7.html
- https://www.gnu.org/software/bash/manual/html_node/Pipelines.html
- https://www.gnu.org/software/bash/manual/html_node/Exit-Status.html
- https://twpower.github.io/133-difference-between-redirect-and-pipe