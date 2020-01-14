# FCFS Scheduler
## 1. FCFS Scheduler의 개요
### 1-1) FCFS Scheduler의 정의
FCFS Scheduling(First-Come, First-Served Scheduling)은 가장 단순한 스케줄링의 하나로, 프로세스에게 CPU 요청 순서대로 할당을 해준다. 프로세스가 한번 CPU를 받으면 직접 반납할 때 까지 다른 프로세들은 기다려야 하는 비선점 스케줄링이다. CPU를 오래 그리고 많이 사용하는 시스템에 적합하다.
### 1-2) FCFS의 구현 명세
FCFS Scheduler는 다음과 같은 기능들을 요구한다.
- 먼저 생성(fork())된 프로세스가 먼저 스케줄링 되어야 합니다.
- 기본적으로 스케줄링된 프로세스는 종료되기 전까지는 switch-out 되지 않습니다.
- 그러나 만일 프로세스가 스케줄링 된 이후 100ticks가 지날 때까지 종료되거나 SLEEPING 상태로 전환되지 않으면 강제 종료시켜야 합니다.
- 만약 실행 중인 프로세스가 SLEEPING 상태로 전환되면(I/O, sleep 등) 다음으로 생성된 프로세스가 스케줄링됩니다.
   - SLEEPING 상태이면서 먼저 생성된 프로세스가 깨어나면 다시 그 프로세스가 스케줄링 됩니다.

## 2. FCFS Scheduler 디자인
### 2-1) FCFS Scheduling 흐름도
![](https://github.com/qkenr7895/xv6/blob/master/images/FCFS1.jpg)
스케줄링은 위 그림과 같이 이루어진다. 먼저 스케줄러는 RUNNABLE 상태인 프로세스들 중 가장 먼저 생성된 프로세스를 골라 CPU를 할당한다. CPU를 할당받은 프로세스는 계속해서 CPU를 점유하게 되는데, 만약 kill()과 같은 프로세스를 종료시키는 system call이나 CPU 점유시간이 100ticks가 넘어버리면 Scheduler는 해당 프로세스를 종료시키고 다시 RUNNABLE 프로세스들 중에서 가장 먼저 생성된 프로세스를 골라 CPU를 할당한다.

CPU를 할당받은 프로세스가 실행 도중 sleep system call이나 I/O 등이 일어나 SLEEPING상태로 바뀌면 Scheduler는 비어있는 CPU를 쓰기 위해 RUNNABLE 프로세스들 중에서 가장 먼저 생성된 프로세스를 골라 CPU를 할당한다. 그러다가 잠들어있던(SLEEPING)프로세스가 깨어나게 되면 Scheduler는 이를 감지해 CPU를 점유하던 프로세스를 RUNNABLE상태로 내리고  방금 깨어난 프로세스에게 다시 CPU를 할당한다.
### 2-2) FCFS Scheduler 구현 아이디어
FCFS Scheduler를 구현하기 위해 다음과 같은 아이디어들을 사용한다.
- xv6는 프로세스들을 pid라는 int형 변수를 이용해 구분한다. pid는 프로세스를 생성하는 allocproc()함수에서 p->pid = nextpid++ 라는 문장에 의해 초기화 된다. 프로세스가 생성될때마다 pid가 1씩 증가하므로 프로세스의 생성순서를 pid값을 이용해 알 수 있다.
- 기존의 xv6에서는 매 1ticks마다 timer_interrupt를 발생시킨다. timer_interrupt가 발생하면 trap.c에 있는 trap()을 호출하게 되는데 거기서 trap frame이 timer_interrupt일 경우 yield함수를 호출해 context switch를 한다. 여기서 timer_interrupt가 발생해도 yield 함수를 호출하지 않으면 기존의 프로세스가 계속해서 CPU를 점유할 수 있다.
- 100ticks가 지나게 되면 프로세스를 강제로 종료시켜야 한다. 이를 위해서 프로세스의 CPU할당 시간을 재는 변수를 만들어 매 timer_interrupt가 발생될 때마다 1씩 증가시키고 그러다가 100tick이 넘어가게 되면 kill함수를 이용해 프로세스를 종료시킨다.
- SLEEPING 상태이던 프로세스가 RUNNABLE상태로 전환되면 현재 CPU를 점유하고 있는 프로세스와 pid를 비교해 먼저 생성된 프로세스에게 CPU를 할당해주어야 한다. 이 때 wakeup이 일어나면 Scheduler에게 신호를 주어 FCFS이 제대로 이루어지도록 한다. 

## 3. FCFS Scheduler 구현
### 3-1) 먼저 생성된 프로세스의 Scheduling 

    for(;;) {
		sti();	
	
		acquire(&ptable.lock);
		p = 0;
		int pid = 99947;
		for(tmp = ptable.proc; tmp < &ptable.proc[NPROC]; tmp++) {
			if(tmp->state != RUNNABLE) {
		  	continue;
			}
			if(tmp->pid < pid && tmp->pid > 0) {
				pid = tmp->pid;
				p = tmp;
			}
		}
		    
		if(p) {
			c->proc = p;
			switchuvm(p);
			p->state = RUNNING;
			 
			swtch(&(c->scheduler), p->context);
			switchkvm();
			c->proc = 0;
		}
		release(&ptable.lock);
	}

프로세스가 생성된 순서는 pid로 부터 알 수 있다. 따라서 프로세스들을 저장하고 있는 ptable의 0번 index부터 마지막 index까지 돌면서 가장 pid값이 작은 프로세스에게 CPU를 할당해준다. 이 때 pid의 값이 0이 아닌지 검사해봐야 한다. ptable의 빈 프로세스들은 pid값이 0이기 때문에 단순 pid만 비교해서 프로세스를 선택하게 되면 잘못된 프로세스를 선택할 수 있기 때문이다.
### 3-2) CPU 점유 및 Timeout

    if(myproc() && myproc()->state == RUNNING &&
		tf->trapno == T_IRQ0+IRQ_TIMER && (myproc()->ticks > TICKS_LIMIT || wakeup_ps > 0)) {
		if(myproc()->ticks > TICKS_LIMIT) {
			kill(myproc()->pid);
		} else {
            wakeup_ps = 0;
			yield();
		}
	}
기존 xv6 코드에 한가지 조건을 추가해 CPU 점유와 Timeout이 일어나도록 한다. 우선 myproc()->ticks > TICKS_LIMIT(100으로 초기화) 조건을 넣어 현재 프로세스의 tick이 100이 되지 않으면 yield()함수를 호출하지 못하도록 하여 CPU점유를 하게 한다. 그러다 매 timer_interrupt마다 프로세스의 tick을 1씩 증가시키다가 100ticks를 넘으면 kill함수 호출을 통해 프로세스를 종료시킨다.
### 3-3) Scheduler에게 wakeup 알리기 

    switch(tf->trapno){
	case T_IRQ0 + IRQ_TIMER:
		if(cpuid() == 0){
      		acquire(&tickslock);
      		ticks++;
			if(myproc()) {
				myproc()->ticks++;
			}
			wakeup(&ticks);
      		release(&tickslock);
    	}
    	lapiceoi();
    	break;
xv6는 매 timer interrupt마다 wakeup()함수를 호출해 SLEEPING상태인 프로세스를 RUNNABLE상태로 바꾼다. 이를 이용하여 전역 변수인 wakeup_ps를  선언해 wakeup()함수에서 SLEEPING상태이던 프로세스가 RUNNABLE 상태로 바뀌는 횟수를 count한다. 만약 깨어난 프로세스가 존재하여 wakeup_ps가 1이상이면 3-2코드에서 볼 수 있듯이 wakeup_ps를 다시 0으로 초기화시키고 yield함수를 호출하여 가장 먼저 생성된 프로세스가 CPU를 할당받을 수 있도록 한다.

## 4. FCFS Scheduler 실행 결과
### 4-1) TEST1 - without sleep & yield
[FCFS_TEST1.txt](https://github.com/qkenr7895/xv6/blob/master/images/FCFS_TEST1.txt)

sleep이나 yield를 하지 않았기 때문에 생성된 순서인 5번 프로세스부터 9번 프로세스까지 차례로 실행됨을 볼 수 있다.
### 4-2) TEST2 - with yield
[FCFS_TEST2.txt](https://github.com/qkenr7895/xv6/blob/master/images/FCFS_TEST2.txt)

프로세스가 실행을 하다 yield를 하더라도 Scheduler는 pid가 제일 낮은(가장 먼저 생성된) 프로세스를 찾아 스케쥴링을 한다. 따라서 yield에 관계없이 먼저 생성된 순서대로 차례로 실행된다.
### 4-3) TEST3 - with sleep
[FCFS_TEST3.txt](https://github.com/qkenr7895/xv6/blob/master/images/FCFS_TEST3.txt)

기존의 테스트 코드로는 제대로 된 실행결과를 알기 어려웠다. 한 프로세스가 SLEEPING상태일동안 나머지 프로세스가 모두 한번씩 CPU를 점유할 수 있었기 때문이다. 그래서 다음과 같은 출력이 나왔다.
process1
process2
process3
process4
process1
process2
process3
...
흡사 RR 스케줄링과 다를게 없어 테스트 코드를 조금 수정했다. Loop횟수를 늘리고 한 loop마다 여러번의 printf()함수를 호출했다. 그렇게하여 제대로된 결과를 얻을 수 있었다. 결과표를 보면 알 수 있듯이 pid가 가장 낮은 process 15가 잠이들면 process 16, 17이 CPU를 점유했다. 그러다가 process 15가 깨어나면 다시 CPU를 선점했다. 결국 가장많이 CPU를 차지했던 process15가 먼저 끝나고 pid가 가장 높은 process 19가 가장 늦게 끝나는 것을 볼 수 있다.
### 4-4) TEST4 - infinite loop
[FCFS_TEST4.txt](https://github.com/qkenr7895/xv6/blob/master/images/FCFS_TEST4.txt)

kill()함수를 실행할 때 로그를 출력하지 않아 프로세스가 종료되는 것을 확인할 수는 없지만 모든 자식프로세스가 종료되고 출력되는 ok 를 확인할 수 있었다.

## 5. 문제 해결 과정
### 5-1) wakeup
처음에는 wakeup 메커니즘을 몰랐기 때문에 wakeup이 발생하면 wakeup_interrupt를 해준다고 생각했다. 그러다가 코드를 살펴보니 매 1tick 마다 timer_interrupt에서 wakeup을 해준다는 것을 발견했다. 그래서 단순히 wakeup함수에서 wakeup한 프로세스가 있는지만 확인해주면 됐다. wakeup한 프로세스를 찾는 방법에는 여러가지가 있겠지만 wakeup_ps라는 변수를 이용해서 wakeup된 횟수를 count하는 방식을 사용했다.
### 5-2) process_ticks
timeout을 확인하기 위한 process ticks을 만들 때 처음에는 전역변수 형태로 만들어 썼다. 프로세스가 실행되다가 timeout이나 system call로 인해 종료되면 process_tick을 다시 0으로 만들어 그 다음 스케줄링 되는 프로세스의 시간을 재는 방법은 sleep이 호출되지 않을경우 잘 동작했다. 그러다가 wakeup메커니즘을 구현하다가 테스트로 sleep을 호출해 봤을 때 프로세스가 무한히 CPU를 점유하는 것을 발견했다. 그 이유는 sleep될 때 process tick이 0으로 초기화되어 프로세스가 사용한 시간을 저장하지 못했기 때문이다.

따라서 proc.h파일에 있는 proc구조체에 ticks라는 변수를 추가해주었다. ticks라는 변수를 추가해줌으로써 프로세스가 sleep으로 인해 switch out되더라도 프로세스가 사용한 시간을 저장할 수 있어 프로세스의 총 CPU 사용시간이 100tick이 넘지 못하도록 할 수 있었다.
### 5-3) myproc
매 time interrupt마다 프로세스의 tick을 1증가 시키기 위해 myproc()->ticks++을 해주었다. 그러나 이 상태로 컴파일을 하게 되면 부팅이 불가능했다. 처음에는 여러 생각을 했지만 코드를 살펴본 결과 myproc()이 NULL값을 가지게 될 경우 myproc()이 가리키는 프로세스가 없어 에러가 났다. 따라서 if(myproc())을 해줌으로써 이와같은 에러를 처리했다.




