## 1. Process Management 개요

### 1-1. 개요
xv6의 프로세스는 일반적인 운영체제에서 필요한 최소한의 기능들만을 가지고 있습니다. 기본 구조에 보다 다양한 기능들, 특히 메모리 관련 요소들을 추가하고 프로세스들을 쉽게 관리할 수 있는 도구를 만드는게 이번 과제의 목표입니다.

### 1-2. 구현 명세
#### 1-2-1) Administrator Mode
프로세스의 실행 모드를 user mode / administrator mode로 구분하게 합니다.

프로세스가 실행되면 user mode로 시작하며, 시스템 콜을 통해 관리자 권한을 획득할 수 있습니다.

관리자 권한을 획득한 프로세스는 일부 시스템콜을 추가적으로 사용할 수 있습니다.

#### 1-2-2) Custom Stack Size
기존의 xv6 프로세스는 exec시에 하나의 스택용 페이지와 하나의 가드용 페이지를 할당받습니다.

스택용 페이지를 처음 실행 시에 원하는 개수만큼 할당받을 수 있도록 합니다.

#### 1-2-3) Process Memory Limit
특정 프로세스에 대해 할당받을 수 있는 메모리의 최대치를 지정할 수 있게 합니다.

프로세스가 처음 생성될 때에는 제한이 없으며, 이후 시스템콜을 통해 이 제한을 설정할 수 있습니다.

유저 프로세스가 메모리를 추가로 할당받으려 할 때 그 프로세스의 memory limit을 넘으려는 경우 변경하지 않도록 해야 합니다.

#### 1-2-4) Shared Memory
여러 프로세스가 동시에 접근할 수 있는 shared memory를 만듭니다.

각 프로세스가 생성될 때 그 프로세스 소유의 shared memory를 위한 페이지가 하나 할당됩니다.

이 페이지는 어떤 프로세스든 read 가능하지만, write는 그 페이지의 소유 프로세스만 가능합니다.

소유자가 아닌 프로세스가 해당 페이지에 write를 시도할 시 page fault execption이 발생합니다.

### 1-3. 구현 시스템콜 목록
- int getadmin(char *password)
    - 올바른 password 입력시 프로세스는 관리자 권한을 획득하고 0을 반환합니다. 그렇지 않으면 -1을 반환합니다.

- int exec2(char *path, char **argv, int stacksize)
    - administrator mode에서만 호출이 가능합니다.
    - 시스템콜이 실패할 시 -1을 반환합니다.

- int setmemorylimit(int pid, int limit)
    - administrator mode에서만 호출이 가능합니다.
    - 이미 그 프로세스가 할당받은 메모리보다 제한을 작게 설정하려는 경우 제한을 변경하지 않고 -1을 반환합니다.
    - 정상적으로 동작했다면 0을 반환합니다.

- char *getshmem(int pid)
    - pid가 소유한 shared memory 페이지의 시작 주소를 반환합니다.
    - 프로세스가 종료될 때 shared memory 또한 올바르게 회수되어야 합니다.
  

## 2. Administrator Mode 구현
### 2-1. 기본 아이디어


