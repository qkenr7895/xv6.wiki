# MLFQ Scheduler

## 1. MLFQ의 개요

### 1-1) MLFQ의 정의

MLFQ(MultiLevel Feedback Queue) Scheduling이란 MLQ(MultiLevel Queue) Scheduling의 단점을 보완한 스케줄링 방식이다. 기존의 MLQ Schedhling은 프로세스가 하나의 큐에 영구적으로 할당되지만 MLFQ Scheduling에서는 프로세스들이 큐를 옮겨다닐 수 있다.

MLFQ는 기본적으로 짧은 작업을 하거나 입출력 관련 작업을 하는 프로세스에 우선권을 준다. 그러나 CPU사용량이 긴 프로세스가 Starvation(프로세스가 끝나지 않음)하는 상황을 막기 위해 큐를 옮기거나 Priority(우선순위)를 증가시키는 방법등으로 이와같은 문제를 해결한다.

### 1-2) MLFQ의 구현 명세

#### - 2 Level Feedback Queue

MLFQ는 L0과 L1 두개의 큐로 이루어져 있고, L0의 우선순위가 더 높다. 처음 실행된 프로세스는 모두 가장 높은 레벨의 큐(L0)에 들어간다.

#### - 각 큐의 Scheduling Policy

L0와 L1은 서로 다른 방식으로 Scheduling한다.

L0는 기본 RR 정책을 따른다. 모든 프로세스들은 L0큐에서 4ticks의 time quantum을 가지고 모든 time quantum을 다 쓰게 되면 L1큐로 이동한다.

L1큐는 L0의 모든 프로세스가 SLEEPING 상태가 되면 L1큐의 프로세스를 실행한다. L1큐에서는 priority scheduling을 하는데 높은 우선순위의 프로세스를 먼저 실행한다.  L1큐에서 모든 프로세스들은 8ticks의 time quantum을 가지고 모든 time quantum을 다 쓰게 되면 우선순위를 한 단계 상승시킨다. 그렇게 우선순위가 높은 프로세스들을 실행을 하다가 L1큐에서 100ticks가 지나게 되면 priority boosting을 통해 모든 L1큐의 프로세스들을 L0큐로 이동시킨다.

#### - 시스템콜 함수

MLFQ Scheduling을 보다 효과적으로 할 수 있게 도와주는 시스템콜 함수들이 존재한다.

void monopolize(int password) : 프로세스가 이 시스템콜을 호출하게 되면 MLFQ Scheduling을 무시하고 독점적으로 CPU를 사용할 수 있다. 다시 한번 monopolize 시스템콜을 호출하게 되면 프로세스는 L0의 큐를 할당받고 priority는 0으로 초기화 됨으로써 MLFQ Scheduling으로 돌아간다. monopolize 시스템콜은 인자로 학번을 요구하는데 만약 잘못된 학번을 받으면 프로세스를 강제로 종료한다. 

## 2. MLFQ 디자인

### 2-1) MLFQ 흐름도

![MLFQ](/uploads/6eb397393e107f33fb3f7249fde961e1/MLFQ.jpg)
MLFQ 스케줄링의 기본적인 흐름은 위 그림과 같다. Scheduler가 호출되면 우선 먼저 process table에 MONOPOLY 상태의 큐가 있는지 확인한다. 만약 MONOPOLY상태의 프로세스가 있으면 무한 루프를 통해 프로세스가 종료되거나 스스로 MONOPOLY상태를 포기할 때 까지 CPU를 독점적으로 할당한다.

MONOPOLY상태의 프로세스가 없으면 우선 L0스케줄링을 할지 L1스케줄링을 할지 결정한다. 만약 L0에 RUNNABLE상태의 프로세스가 있으면 L1스케줄링을 하고 없으면 L2 스케줄링을 한다. 

L0스케줄링의 경우 RR 스케줄링을 기반으로 하고 있으므로 process table을 돌면서 모든 프로세스들에게 CPU를 할당한다. 그러다가 모든 process table을 탐색하고 loop를 탈출하게 되면 다시 Scheduler를 호출하는 상태로 돌아간다.

L1스케줄링의 경우 priority scheduling을 기반으로 한다. L1스케줄링이 실행되더라도 L1에 실행가능한 프로세스가 있는지 살펴봐야 하는데 만약 살펴보지 않으면 L0큐에 새로운 프로세스가 들어오더라도 스케줄러는 L1큐에서 무의미한 loop를 반복하기 때문이다.

L1큐에서 실행가능한 프로세스가 있으면 우선순위를 비교해 가장 높은 우선순위를 가진 프로세스에게 CPU를 할당하고 만일 우선순위가 같으면 FCFS정책에 의해 먼저 생성된(pid가 낮은)프로세스에게 CPU를 할당한다. 그러다가 L1스케줄링에서 100tick이상의 시간을 소모하게 되면 priority_boosting함수가 호출되어 모든 L1큐에 있는 프로세스들을 L0큐로 옮기고 Scheduler를 호출하는 상태로 돌아간다.
### 2-2) MLFQ 구현 아이디어
MLFQ의 구현을 위해 다음과 같은 아이디어 들을 사용한다.
- L0, L1, MONOPOLY상태들을 표현하기 위해 기존 proc 구조체에 있는 state 변수를 사용하지 않고 queue라는 별도의 변수를 만들어 쓴다. 왜냐하면 L0큐에서 실행되던 프로세스가 SLEEPING될 경우와 L1큐에서 실행되던 프로세스가 SLEEPING될 경우를 구분해야 하기 때문이다. 구분하지 않으면 SLEEPING상태에서 L0큐로 갈지 L1큐로 갈지 정하기가 쉽지 않기 때문이다.
- L0와 L1의 time quantum은 다르다. 따라서 timer_interrupt가 발생해 trap()함수가 실행되면 trap()함수는 L0큐를 스케줄링 할 때 interrupt가 발생한것인지 아니면 L1큐를 스케줄링할 때 interrupt가 발생한 것인지 알아야 한다. 따라서 queue_mode라는 전역변수를 하나 선언하여 모든 소스코드에서 현재 스케줄링중인 큐를 알 수 있게 한다.
- 각 프로세스들은 time quantum을 가진다. 따라서 프로세스가 CPU를 얼마나 오랫동안 점유했는지 알아야한다. 이를 구현하기 위해 FCFS Scheduler에서 했던 방법과 동일하게 프로세스의 CPU점유 시간을 재는 변수를 하나 추가해준다.
- L1큐를 스케줄링 하다가 100ticks가 넘어가게 되면 priority_boosting을 해주어 다시 L0큐를 스케줄링 해주어야 한다. 따라서 각 프로세스의 time quantum을 재는 변수 이외에 L1큐를 스케줄링 했던 시간을 재는 변수를 하나 추가해주어 이를 확인한다.
- L1큐 스케줄링은 priority scheduling을 기반으로 한다. 따라서 각 프로세스마다 본인의 priority값을 저장하는 priority 변수를 proc 구조체에 추가해주어 priority scheduling이 가능하게 한다. 
- CPU를 독점하는 MONOPOLY를 구현하기 위해 앞에서 설명했던것과 같이 L0, L1 이외에도 MONOPOLY큐를 만들어준다. MONOPOLY 큐에는 하나의 프로세스만 들어올 수 있고 만약 두개 이상의 프로세스가 MONOPOLY상태가 되면 강제로 종료시킨다. CPU독점을 위해 MONOPOLY상태의 프로세스는 자신만의 무한루프를 돌게하여 다른 프로세스가 CPU를 할당받지 못하도록 한다.

## 3. MLFQ 구현

### 3-1) 스케줄러의 구현

    for(;;){
    // Enable interrupts on this processor.
		sti();
		
		// Loop over process table looking for process to run.
		acquire(&ptable.lock);
		
		// scheduling monopoly
		for(p = ptable.proc; p < &ptable.proc[NPROC]; p++) {
			if(p->queue == MONOPOLY && p->pid > 0) {
				for(;;) {
					if(p->pid < 1 || p->queue != MONOPOLY) {
						goto end;
					}
					c->proc = p;
					switchuvm(p);
					p->state = RUNNING;
					
					swtch(&(c->scheduler), p->context);
					switchkvm();
					c->proc = 0;
				}
			} 		
		}
		// select queue
		ps = 0;
			
		for(p = ptable.proc; p < &ptable.proc[NPROC]; p++) {
			if((p->state == RUNNABLE || p->state == RUNNING) && p->queue == L0 && p->pid > 0) {
				ps++;
			}
		}
		if(ps == 0) {
			queue_mode = L1;
		}
		// scheduling by queue
		if(queue_mode == L0) {
			// scheduling L0 queue by RR
			for(p = ptable.proc; p < &ptable.proc[NPROC]; p++) {
				if(p->state != RUNNABLE) {
					continue;
				}
				if(p->queue != L0) {
					continue;
				}
				c->proc = p;
				switchuvm(p);
				p->state = RUNNING;
				swtch(&(c->scheduler), p->context);
				switchkvm();
				c->proc = 0;
				if(p->queue == MONOPOLY && p->pid > 0) {
					goto end;
				}
			}
		} else if(queue_mode == L1) {
			// cprintf("L1 Scheduler\n");
			// cprintf("L1 Scheduling\n");
			// scheduling L1 queue by priority
			priority = -1;
			pid = 999417;
			p = 0;
			L1_ps = 0;
			for(tmp = ptable.proc; tmp < &ptable.proc[NPROC]; tmp++) {
				// cprintf("priority : %d\n", priority);
				// cprintf("ps priority : %d\n", tmp->priority);
				if(tmp->state == RUNNABLE && tmp->priority > priority && tmp->queue == L1) {
					priority = tmp->priority;
					pid = tmp->pid;
					p = tmp;
				} else if(tmp->state == RUNNABLE && tmp->priority == priority && tmp->queue == L1) {
					if(tmp->pid < pid) {
						pid = tmp->pid;
						p = tmp;
					}
				} 
				if(tmp->queue == L1 && tmp->pid > 0 && (tmp->state == RUNNING || tmp->state == RUNNABLE || tmp->state == SLEEPING)) {
					L1_ps++;
				}
			}
			if(L1_ps == 0) {
				queue_mode = 0;
			}
			if(p != 0) {
				c->proc = p;
				switchuvm(p);
				p->state = RUNNING;
				swtch(&(c->scheduler), p->context);
				switchkvm();
				c->proc = 0;
			}
		}		
       end :
       release(&ptable.lock);
      }

MLFQ Scheduler를 크게 3부분으로 나눌 수 있다. 
- MONOPOLY 스케줄링

Scheduling이 시작되면 가장 먼저 프로세스들의 monopolized 여부를 검사한다. 시스템콜에 의해 프로세스의 queue가 MONOPOLY로 바뀐 프로세스가 있다면 스케줄러는 무한루프로 진입해 MONOPOLY상태인 프로세스에게만 swtch를 할 수 있게 해준다.

프로세스가 실행되다가 다시 monopolize함수를 호출해 L0큐로 돌아가는 경우나 프로세스가 종료되는 경우, 이를 확인하기 위해 무한루프의 맨 첫번째에 조건문을 넣어 탈출하도록 한다. 프로세스가 종료되었는지 아니면 MONOPOLY가 아닌지만 확인하기 때문에 프로세스의 state가 RUNNING, RUNNABLE, SLEEPING 이어도 계속해서 CPU를 점유할 수 있게 한다.

- L0 스케줄링

monopolized된 프로세스가 없으면 queue_mode에 따른 스케줄링을 한다. queue_mode = 0 즉 L0인 경우 L0 스케줄링을 한다. L0 스케줄링은 기본적으로 RR정책을 쓰기 때문에 기존의 xv6 스케줄링과 동일하게 스케줄링 한다. 

process table의 0번째 index부터 마지막 index까지 검사를 하면서 해당 index의 프로세스가 RUNNABLE상태이고 L0큐에 있다면 해당 프로세스에게 CPU를 할당해준다.  그리고 인터럽트가 발생해 다시 스케줄러가 호출이 되면 그 다음 인덱스에 해당하는 프로세스의 실행가능 여부를 묻고 CPU를 할당해준다. 이 과정을 마지막 index까지 반복한다.

L0 스케줄링 코드 마지막 부분에 프로세스의 monopolized 여부를 검사한다. 그 이유는 L0큐에 있는 프로세스가 실행되던 도중 monopolize를 호출하고 인터럽트가 발생하여 스케줄러가 실행이되면, monopolize를 호출한 프로세스가 CPU를 할당받는것이 아니라, 그 다음 인덱스의 프로세스가 CPU를 할당받기 때문이다. 따라서 switch out된 프로세스가 monopolized 되었는지 확인하는 과정을 그 다음 인덱스로 넘어가기 전에 검사하여 스케줄링이 적절히 되도록 한다.

- L1 스케줄링

L1 스케줄링은 priority scheduling 정책을 기본으로 하되 FCFS를 부가 정책으로 사용한다.  queue_mode = 1 즉 L1인 경우 L1 스케줄링을 하게 되는데 L0과 마찬가지로 process table의 모든 프로세스들을 검사하면서 CPU를 할당할 프로세스를 찾아낸다.

CPU를 할당해줄 프로세스 구조체를 가리키는 변수 p는 처음에 0으로 초기화 해준다. process table을 순회하면서 L1큐에 있는 프로세스들 중 우선순위가 priority 보다 높은 것들을 찾아내고 만일 같다면 pid를 비교함으로써 CPU를 할당해줄 프로세스를 찾는다. 찾으면 구조체 변수 p에 해당 프로세스의 주소값을 할당해주고 이러한 작업을 반복해 가장 마지막에 찾은 프로세스에게 CPU를 할당해준다.

L1스케줄링에서 스케줄링과 상관없는 코드들을 조금 볼 수 있다. L1_ps++와 L1_ps를 0과 비교함으로써 queue_mode를 0으로 바꾸는 작업들인데, 이것들은 priority_boosting과는 전혀 관계가 없다. 이에 대한 정확한 설명은 5번 문제해결과정 항목에서 다루기로 한다.

### 3-2) time quantum 구현

     trap.c
     
     const int L0_TICKS = 4;
     const int L1_TICKS = 8;
     const int TICKS_LIMIT = 100;
     uint L1_ticks_by;
     enum procqueue queue_mode;

     ...

     switch(tf->trapno){
     case T_IRQ0 + IRQ_TIMER:
         if(cpuid() == 0){
             acquire(&tickslock);
             ticks++
             if(queue_mode == L1) {
                 L1_ticks_by++;
             }
             if(myproc()) {
                 myproc()->ticks++;
             }
             wakeup(&ticks);
             release(&tickslock);
         }
     lapiceoi();
     break;

     ...

     // L1 priority boosting
	if(tf->trapno == T_IRQ0 + IRQ_TIMER && L1_ticks_by > TICKS_LIMIT && queue_mode == L1) {
		L1_ticks_by = 0;
		priority_boosting();
	}
	// L0 scheduling
	if(myproc() && myproc()->state == RUNNING && tf->trapno == T_IRQ0 + IRQ_TIMER
			&& myproc()->queue == L0 && myproc()->ticks > L0_TICKS && queue_mode == L0) {
		myproc()->ticks = 0;
		yield_L0();
	}
	// L1 Scheduling
	if(myproc() && myproc()->state == RUNNING && tf->trapno == T_IRQ0 + IRQ_TIMER
			&& myproc()->queue == L1 && myproc()->ticks > L1_TICKS && queue_mode == L1) {
		myproc()->ticks = 0;
		if(myproc()->priority < 10) {
			myproc()->priority++;
		}
		yield_L1();
	}

각 프로세스의 CPU사용시간을 재는 tick과 priority를 proc구조체에 추가해주어 MLFQ가 이루어질 수 있도록 한다. 매 timer interrupt가 발생할 때마다 tick들을 1씩 증가시키는데, L1스케줄러의 사용시간을 재는 L1_ticks_by는 queue_mode == L1일 때 1씩 증가시켜 주고, 프로세스의 CPU사용 시간을 재는 myproc()->ticks는 myproc()이 0이 아니면 1씩 증가시켜준다. myproc()을 확인하는 이유는 FCFS scheduler를 구현하는 과정에서 알 수 있다. 관련 tick들을 처리하고 나면, L0, L1큐들의 time quantum을 초과하진 않았는지, L1의 사용시간을 초과하진 않았는지 검사해야한다. 

Priority Boosting의 경우 L1_ticks_by가 100으로 초기화된 TICKS_LIMIT을 초과하진 않았는지 체크하는 과정에서부터 시작한다. 만약 L1의 사용시간이 100tick을 넘게되면 priority_boosting()함수를 호출하여 적절히 처리한다.

L0 Scheduling의 경우 myproc()->ticks이 4로 초기화된 L0_TICKS를 넘진 않았는지 검사한다. 이 때 전역 변수인 queue_mode 가 L0인지 확인함으로써 L0 Scheduling을 할 차례임을 알 수 있다. 만약 L0 Scheduling이 발생하게 되면 myproc()->ticks = 0으로 초기화해주고 L0큐들의 프로세스를 처리하는 yield_L0()를 호출함으로써 스케줄링 한다.

L1 Scheduling의 경우 queue_mode가 L1이고 myproc()->ticks가 8로 초기화된 L1_TICKS를 초과하게 되면 이루어지는데 myproc()->priority를 1 증가시켜주는 aging말고는 L0 Scheduling과 똑같다.

### 3-3) yield

     void
     yield_L0(void)
     {
	     acquire(&ptable.lock);
	     myproc()->state = RUNNABLE;
	     myproc()->queue = L1;
	     sched();
	     release(&ptable.lock);
     }
     void
     yield_L1(void)
     { 
	     yield();
     }

yield_L1의 경우 기존 xv6의 yield()함수만을 호출한다. 따라서 차이가 없다.

yield_L0의 경우 조금 차이가 있는데 L0큐에 있던 프로세스들은 time quantum을 다 쓰고나면 L1큐로 이동해야 한다. 따라서 조금은 특별한 yield_L0를 호출함으로써 프로세스의 queue를 L1으로 바꾸어준다.

### 3-4) priority boosting

    void
    priority_boosting(void) {
	    struct proc *p;	
	    acquire(&ptable.lock);
	    for(p = ptable.proc; p < &ptable.proc[NPROC]; p++) {
		    if(p->queue == L1 && p->pid > 0) {
			    p->queue = L0;
			    p->priority = 0;
			    p->ticks = 0;
		    }
	    }
	    queue_mode = L0;
	    release(&ptable.lock);
    }

L1큐에 있는 모든 프로세스들을 L0큐로 이동시켜주는 priority_boosting은 위와 같이 구현한다. process table의 0번 index부터 마지막 index까지 순회하면서 L1큐에 있는 프로세스가 있으면 L0으로 이동시켜주고 priority와 ticks를 0으로 초기화 시켜준다. priority boosting이 일어나면 당연히 L0 Scheduling이 일어나야 하므로 queue_mode를 L0으로 바꾸어준다.

### 3-5) monopolize

기본적으로 현재 프로세스가 MONOPOLY상태가 아니면 MONOPOLY상태로 바꾸어주고 MONOPOLY상태이면 L0큐로 이동시켜준다. 

### 3-6) setpriority

잘못된 pid값과 잘못된 priority 값이 들어올 수 있기 때문에 적절한 에러처리를 해준다.

### 3-7) getlev

MONOPOLY상태에서 getlev을 호출할경우 L0큐가 반환되어야 한다. 그래서 그에 맞는 처리를 해준다.


## 4. MLFQ 실행결과

![MLFQ_실행결과_loop가_적을때_](/uploads/c4bd22f6b056b127435610f69fe977b0/MLFQ_실행결과_loop가_적을때_.png)
조건1. Loop 횟수가 적을 때의 실행 결과
![MLFQ실행결과](/uploads/3f00d244165d44091c54c347724b7909/MLFQ실행결과.png)
조건2. Loop 횟수가 많을 때의 실행 결과

### 4-1) TEST1 - Focused Priority
#### LOOP1 = 50,000, LOOP2 = 500,000
두 경우 모두 예상한대로 결과가 나왔다. 우선순위가 높은 프로세스 일수록 L1큐에서 스케줄링되는 빈도가 높아졌고 우선 순위가 낮은 프로세스일수록 L0큐에서만 주로 스케줄링 되었다. 

이론적으로는 가장 높은 우선순위를 가진 프로세스의 L0 대 L1의 실행 비율이 1 : 25가 되어야 한다. 왜냐하면 L0큐에서는 4ticks 그리고 L1 큐에서는 priority boosting이 되기 전까지인 100ticks동안 실행할 수 있기 때문이다. 루프 횟수가 적어 오버헤드가 차지하는 비율이 큰 조건 1에서는 확인할 수 없었지만 루프 횟수가 많은 조건 2에서는 실행비율이 1 : 25에 근사했다. 

전반적으로 두 조건 모두 L0보다 L1에서의 실행 비율이 높았고 그 이유를 L1에서의 time quantum이 큰것으로 들 수 있다.

### 4-2) TEST2 - Without Priority Manipulation
#### LOOP1 = 100,000, LOOP2 = 1,000,000
조건1의 경우 프로세스들의 L0, L1 실행비율이 무작위적으로 나왔고 조건2의 경우 프로세스들의 L0, L1 실행비율이 예상한대로 나왔다.

우선 조건1에서 실행비율이 약간 무작위적으로 나온 이유를 LOOP횟수가 적은데서 찾을 수 있다. TEST2의 경우 우선순위에 별다른 조작을 하지 않았기 때문에 우선순위가 10이 되기 전까지는 근소한 차이로 먼저 생성된 프로세스들이 CPU를 할당받는 횟수가 많다. 따라서 조건 1에서 process10과 process15를 비교해보면 그 차이를 조금 알 수 있지만 process11-process12, process12-process-13을 비교해보면 거의 확인하기 힘들다.

하지만 조건2와 같이 굉장히 많은 LOOP를 도는 경우 근소한 차이라도 커지기 때문에 process간의 L0, L1 실행 비율을 확실히 확인할 수 있다. 따라서 테스트 케이스가 많은 경우는 예상한 결과와 비슷하네 나온다.

조건2의 process14를 보면 process13의 L0스케줄링 횟수보다 적은것을 확인할 수 있다. 이는 process13이 종료되고 남은 프로세스가 process14밖에 없기 때문에 L0보다 L1에서 스케줄링되는 횟수가 많아져(TEST1과 같이 L0와 L1의 비율은 1 : 25) L0의 실행 횟수는 상대적으로 더디게 증가하고 L1의 실행 횟수는 급격히 증가하기 때문이다.

### 4-3) TEST3 - With Yield
#### LOOP1 = 20.000, LOOP2 = 200,000
두 경우 모두 L0에서만 스케줄링이 일어났다.

### 4-4) TEST4 - Monopolize
#### LOOP1 = 100,000, LOOP2 = 1,000,000
두 경우 모두 monopolized된 프로세스가 CPU를 독점하는것을 확인할 수 있고 모두 L0(정확히는 MONOPOLY queue이다)큐에서 스케줄링되는 것을 확인할 수 있다.

나머지의 경우 TEST2와 비슷한 경향을 띈다.

## 5. 문제 해결 과정

### 5-1) 쓸모없는 L1 스케줄링 반복 
스케줄러 코드를 보면 알 수 있듯이 L0스케줄링을 하다가 L1스케줄링을 하는 경우는 L0큐에 실행가능한 프로세스들이 없을 때이다. 이러한 경우에 대부분은 L1큐에 스케줄링할 프로세스가 있지만 xv6가 막 부팅한 경우와 같이 실행가능한 프로세스 자체가 L0, L1둘다 없을 경우 문제가 된다.

하나의 예를 들어보자. xv6가 막 부팅됐을 때 xv6는 첫 user process를 실행하기 위해 스케줄링을 한다. 하지만 막 시작했기 때문에 대부분은 스케줄링 할 프로세스가 없어 L0스케줄링을 하다가 L1스케줄링을 시도한다. 하지만 이 때 역시 스케줄링 가능한 프로세스가 없어 스케줄러는 100tick이 지나기 전까지 L1스케줄링을 계속한다. 실행가능한 프로세스가 없을 때 의미없는 스케줄링을 해도 큰 상관은 없지만 막 L1스케줄링이 시작됐을 때 새로운 프로세스가 초기화되어 CPU 할당을 기다린다고 하자. 새로운 프로세스는 L0큐에 있으므로 L1스케줄러는 새로운 프로세스를 스케줄링 하지 못한다. 따라서 새로운 프로세스는 L1스케줄러가 끝날때까지 100tick을 기다려야 한다.

이와 같은 문제를 방지하기 위해 L1스케줄링을 시작하더라도 L1큐에 실행가능한 프로세스가 있는지 검사하고 없으면 다시 L0스케줄링을 하도록 한다.

### 5-2) L0에서 실행되던 프로세스가 monopolize를 호출 했을 때 제대로 monopoly가 되지 않는 현상
     pid = fork();
     if(pid == 0) {
          monopolize();
          printf(1, "CPU 점유\n");
          monopolize();
     } else {
          printf(1, "CPU 비점유\n");
     }

위와 같은 코드의 결과는 100이면 100 모두 "CPU 점유"가 먼저 출력되고 "CPU 비점유"가 그 다음으로 출력이 되어야 한다. 하지만 가끔 그 반대인 경우가 생겼다. 물론 monopolize()함수가 실행되기 전에 "CPU 비점유"가 출력되는 경우도 있을 수 있겠지많은 monopolize()함수가 실행이 되고나서도 그와 같은 현상이 발생했다. 그러한 현상의 이유는 L0스케줄러에서 RR스케줄링을 하기 위해 process table을 순회하기 때문이다.

한 프로세스가 실행되디가 timer interrupt가 발생하면 timer interrupter는 yield함수를 실행하게 되고 yield함수는 scheduler함수를 호출하게 된다. 이 때 호출된 scheduler함수는 일반적으로 호출된 함수와는 조금 다르다. 일반적으로 호출된 함수는 함수의 맨 처음부터 실행을 하게 되지만 scheduler함수는 그 전에 호출했던 swtch함수 이후부터 실행이 된다. 따라서 scheduler는 함수의 처음부분이 아니라 swtch이후부터 실행을 하고 RR정책을 위해 loop를 도는 경우 loop를 마저 순회해야 한다. 이와 같은 이유 때문에 프로세스가 monopolize()함수를 호출했다 하더라도 나머지 loop를 순회해야 하기 때문에 다른 결과를 보이게 된다.

L1스케줄링의 경우 한번 swtch를 할경우 바로 scheduler의 맨 처음으로 가서 monopolize와는 상관없지만 L0스케줄링의 경우 이와같은 문제 때문에 L0스케줄링의 마지막 부분에 방금 실행했던 프로세스의 queue가 MONOPOLY로 바뀌었는지 확인해야 한다.

### 5-3) 시스템콜의 인자가 제대로 전달되지 않는 문제
monopolize, setpriority 시스템콜을 구현할 때 시스템콜함수에서 int형 변수를 인자로 받아 커널 함수에게 넘겨주면, 커널 함수는 잘못된 값을 뱉어내게 된다. 이와 같은 문제를 해결하기 위해서는 xv6내장 함수인 argint라는 함수를 사용해야 한다.

## 6. 해결하지 못한 문제
![실행결과](/uploads/dc0e67c08dd9bf963bf32942c9be1484/실행결과.png)

     if(pid == 0) {
          for(int i = 0; i < 2000; i++) {
               printf(1, "%d. child\n", i);
          }
     } else {
          for(int i = 0; i < 2000; i++) {
               printf(1, "%d. parent\n", i);
          } 
     }

위 그림은 위 코드를 실행했을 때의 결과이다. 조금 더 정확한 결과를 확인하기 위해 scheduler함수에서 swtch()함수의 그 다음줄에 cprintf()함수로 로그를 찍었다.

MLFQ를 구현을 할 때 L0스케줄링을 RR 정책을 기반으로 구현을 하는데, 위와같은 문제가 발생했다. 타이머 인터럽트가 발생해 스케줄링을 하는 도중 swtch()함수가 제대로 작동하지 않아 context switching이 일어나지 않았다. context switching이 제대로 이루어지지 않아 CPU를 할당받을 차례였던 프로세스가 제대로 실행되지 않고 그 다음 프로세스가 CPU를 할당 받았다.

이와 같은 문제 때문에 xv6를 새로 다운받아 테스트를 했을 때도 똑같은 문제를 일으켰다. 위 그림은 scheduler함수에서 swtch()함수 다음 cprintf()로 로그만 확인한 xv6에서 유저 프로그램을 실행시켰을 때 나온 결과이다. 자세히보면 타이머 인터럽트가 발생할 때마다 child와 parent를 번갈아가면서 출력을 하는데 꽤 많은 비율로 context switching이 되지 않아 parent-parent나 child-child와 같은 출력을 했다. context switching이 되지 않고 바로 그 다음 프로세스에게 CPU를 할당할 때, 어떠한 interrupt도 발생하지 않았다.