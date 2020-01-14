## 1. LWP의 개요

### 1-1) LWP의 정의
LWP란 Light Weight Process의 약자로, 다른 LWP와 자원과 주소 공간등을 공유하여 유저 레벨에서의 멀티태스킹을 가능하게 해준다. 메모리 공유를 하기 때문에 Multi Process에 비해 메모리 사용량이 적고 수행속도도 빠르다.

### 1-2) LWP의 구현 명세
#### - POSIX thread
POSIX pthread를 구현해 xv6에서 LWP를 지원하게 한다. 필요한 함수의 명세는 다음과 같다.

- int thread_create(thread_t * thread, void * (* start_routine)(void*), void *arg)
  - 새 스레드를 생성하고 시작합니다.
  - thread : 해당 주소에 스레드의 id를 저장해줍니다.
  - start_routine : 스레드가 시작할 함수를 지정합니다. 즉 새로운 스레드가 만들어지면 그 스레드는 start_routine이 가리키는 함수에서 시작하게 됩니다.
  - arg : 스레드의 start_routine에 전달할 인자입니다.
  - 반환값 : 스레드가 성공적으로 만들어졌으면 0, 에러가 있다면 0이 아닌 값을 반환합니다.

- void thread_exit(void *retval)
  - 스레드를 종료하고 값을 반환합니다. 모든 스레드는 반드시 이 함수를 통해 종료하게 되고, 시작 함수의 끝에 도달하는 경우는 고려하지 않습니다.
  - retval : 스레드를 종료한 후 join함수에서 받아갈 값입니다.

- int thread_join(thread_t thread, void **retval)
  - 지정한 스레드가 종료되기를 기다리고, 스레드가 thread_exit을 통해 반환한 값을 받아옵니다. 스레드가 이미 종료되었다면 즉시 반환합니다.
  - 스레드가 종료된 후, 스레드에 할당된 자원들을 회수하고 정리해야 합니다.
  - thread : join할 스레드의 id입니다.
  - retval : 스레드가 반환한 값을 저장해 줍니다.
  - 반환값 : 정상적으로 join했다면 0을, 그렇지 않다면 0이 아닌 값을 반환합니다.

#### - xv6와의 상호작용

- Fork : 스레드에서 fork가 호출되면 기존의 fork 루틴을 문제 없이 실행해야 합니다. 즉, 해당 스레드의 주소 공간의 내용을 복사하고 새로운 프로세스를 시작할 수 있어야 하고, wait 시스템 콜로 기다릴 수도 있어야 합니다.
- Exec : exec가 실행되면 기존 프로세스의 모든 스레드들이 정리되어야 하며, 그 중 하나의 스레드에서 새로운 프로세스가 시작하고 나머지 스레드는 종료되어야 합니다.
- Sbrk : sbrk는 프로세스에게 메모리를 할당해주는 시스템 콜입니다. 여러 스레드가 동시에 메모리 할당을 요청하더라도 할당해주는 공간이 서로 겹치면 안 되며, 요청받은 크기만큼을 올바르게 할당할 수 있어야 합니다. sbrk에 의해 할당된 메모리는 프로세스 내의 모든 스레드가 공유 가능합니다.
- Kill : 하나 이상의 스레드가 kill 되면 그 스레드가 속한 프로세스 내의 모든 스레드가 모두 정리되고 자원을 회수해야 합니다.
- Sleep : 한 스레드가 sleep을 호출하면 그 스레드만 요청된 시간동안 잠들어 있어야 합니다. 자고 있는 상태에서도 kill에 의해서 종료될 수 있어야 합니다.
- Pipe : 각 스레드에서 각각 화면에 출력하는 데에 문제가 없도록만 하는 것으로 합니다.
- Exit : 프로세스 내의 한 스레드라도 exit을 호출했을 경우, 그 프로세스 내의 모든 스레드들이 종료되고 자원이 회수되어야 합니다. kill의 동작과 유사합니다.

## 2. LWP 디자인
### 2-1) xv6 프로세스의 이해
xv6는 리눅스와는 조금 다른 방식으로 프로세스를 구현한다. 따라서 LWP를 설계하기 앞서 xv6의 프로세스를 먼저 이해할 필요가 있다. 전통적인 코드 / 데이터 / 가변공간의 힙 / 가변공간의 스택을 가지는 linux와 달리 xv6에서는 stack의 크기가 고정적이다. 그리고 linux에서 스택의 시작 위치가 메모리의 맨 끝인것에 비해 xv6는 data영역 바로 위에 stack이 할당되고 그 위로 heap 공간이 할당된다. 이를 그림으로 보면 더욱 쉽게 이해할 수 있다.
![](https://github.com/qkenr7895/xv6/blob/master/images/MLFQ1.png)
(왼쪽은 리눅스에서의 프로세스 이미지, 오른쪽은 xv6에서의 프로세스 이미지)

이처럼 xv6는 조금 다른 방식으로 프로세스를 구현하고 있기 때문에 이에 맞는 설계가 필요하다.

### 2-2) LWP의 기본 아이디어
xv6에서 LWP를 구현할 때 아래 번지에서 차근차근 stack과 heap공간을 쌓아나가는 stacking 방식을 사용했다. thread_create가 호출되면 새로운 스레드의 stack은 할당된 공간의 맨 윗 부분에 쌓아준다. 그리고 sbrk가 호출되어 추가적인 heap공간이 필요하면 마찬가지로 할당된 공간의 맨 윗 부분에 다시 쌓아준다. 만약 한 프로세스에서 자신만의 stack과 heap공간을 가지고 있을 때 thread_create를 통해 새로운 스레드를 생성한다면 새로운 스레드는 호출한 프로세스의 code, data, heap공간을 공유하고 자신만의 stack을 가지게 되는데, 이때의 모습은 아래 그림과 같다.
![](https://github.com/qkenr7895/xv6/blob/master/images/MLFQ2.jpg)
(왼쪽은 프로세스가 생성된 직후의 모습, 오른쪽은 실행중인 프로세스에서 새로운 스레드를 호출했을 때의 모습)

그리고 스레드가 exit되어 자원을 정리해야 할 때, 해당 스레드의 stack 공간역시 비워주어 사용할 수 있게 한다.  비워진 공간은 다음에 생성될 스레드의 stack을 위해 사용된다. 조금더 구체적으로 설명하자면 stack공간 할당 요청이 들어오면 스레드 exit으로 생긴 빈 공간이 있나 없나를 확인한 다음 만약 있으면 그 공간에 stack을 할당해주고 그렇지 않다면 할당된 공간의 최상단에 stack을 쌓아준다.
![](https://github.com/qkenr7895/xv6/blob/master/images/MLFQ3.jpg)
(빈공간이 있으면 그곳에 stack을 할당해주고 없으면 최상단에 stack을 쌓는다)

스레드가 exit될 때 stack 공간을 비워주고 다음 스레드에게 이 공간을 할당해주는 것이 어찌보면 크게 중요하지 않고 구현을 어렵게 하는 것처럼 보이지만, 만약 stack을 비워진 공간을 고려하지 않고 최상단에 계속 쌓게 되면 kernel영역을 침범하는 경우가 생기기 때문에 꼭 필요한 구현이다.  

### 2-2) LWP의 세부 디자인
#### - LWP 관리
한 프로세스에서 LWP를 생성하면 동일한 pid를 부여한다. 따라서 thread_create를 호출한 프로세스(manager process라고 하자)와 LWP 그리고 LWP끼리 구별을 위하여 tid라는 변수를 추가해준다. 그리고 manager프로세스를 가리키는 proc *를 추가해 스레드에서 언제든지 manager 프로세스에 쉽게 접근할 수 있도록 한다. 

#### - stack공간 관리
할당 해제된 stack공간들을 관리하기 위해 queue자료구조를 사용한다. 배열을 이용해 queue를 구현하며 오직 manager 프로세스에서만 접근하도록 하여 consistency를 유지한다. 스레드가 exit을 통해 stack공간을 내어줄 때 stack의 가상주소가 필요한데 기존 xv6에서는 stack의 위치를 저장하는 변수가 없다. 따라서 가상주소를 가지는 변수를 추가해 exit할 때 가상주소의 값을 queue에 넘겨준다. 

#### - protection
xv6에서는 stack영역에서 protection이 깨질 위험이 있어 guard page라는 것을 둔다. 따라서 LWP를 구현할 떄에도 stack영역에서의 protection을 위해 매 stack 영역마다 guard page를 두어 침범을 막는다. 

### 2-3) 시스템콜 함수의 디자인
#### - fork
스레드에서 fork를 호출하면 자식 프로세스는 스레드의 모든 값을 복사해오는데, stack 영역만큼은 예외로 둔다. 자식 프로세스는 부모 스레드의 stack영역을 제외한 나머지 stack영역들은 모두 할당해제하여 stack공간을 관리하는 queue에 넣어준다. 

#### - exec
스레드에서 exec을 호출하면 기존의 exec과 마찬가지로 해당 스레드를 초기화하고 code, data, stack 영역을 새롭게 할당해준다. 하지만 기존의 exec과 달리 스레드에서 exec을 호출하면 나머지 thread들을 정리해야 하므로 exit_threads라는 함수 호출을 통해 나머지 thread의 자원을 회수하도록 한다.

#### - exit
스레드에서 exit을 호출하면 해당 스레드를 제외한 나머지 스레드들의 자원을 정리해준다. 정리가 모두 끝나면 해당 프로세스의 상태를 ZOMBIE로 바꾸어주고 부모 프로세스에서 정리해주도록 한다.

#### - sbrk
LWP들은 서로 같은 메모리 공간을 가지고 있기 때문에 메모리 공간에 관한 변수들도 같아야 한다. xv6는 heap공간을 관리할 때 proc 구조체의 sz라는 변수를 이용한다. 따라서 메모리 공간을 공유하는 LWP간에 sz변수의 consistency가 이루어지지 않으면 에러가 발생한다. 이를 해결하기 위해 sbrk가 호출될 때마다 모든 LWP의 sz를 동시에 update해준다.

#### - 그 외 시스템콜 함수들
kill, sleep, pipe시스템콜들은 xv6의 구현과 똑같이 한다.


## 3. LWP 구현
LWP을 구현할 때 기존에 있던 함수들을 최대한 활용했다. thread_create는 fork와 exec, thread_exit은 exit, thread_join의 경우 wait 함수를 참고하여 구현을 했다.

### 3-1) thread_create

thread_create는 크게 두 파트로 나뉜다. 첫번째는 fork파트이고 두번째는 exec파트이다. 
curproc->manager != curproc을 통해 thread_create를 호출한 주체가 manager임이 파악이 되면 첫번째 fork 파트를 수행한다.

    if((np = allocproc()) == 0) {
		return -1;
	}
	pgdir = curproc->pgdir;
	if(pgdir == 0) {
		np->state = UNUSED;
		return -1;
	}
	np->parent = curproc->parent;
	*np->tf = *curproc->tf;
	for(i = 0; i < NOFILE; i++) {
		if(curproc->ofile[i])
			np->ofile[i] = filedup(curproc->ofile[i]);
	}
	np->cwd = idup(curproc->cwd);
	safestrcpy(np->name, curproc->name, sizeof(curproc->name));
	acquire(&ptable.lock);
	np->tf->eax = 0;
	np->pid = curproc->pid;
	np->manager = curproc;

	np->tid = nexttid++;
	release(&ptable.lock);

fork part에서는 먼저 allocproc함수를 통해 새로운 프로세스 공간을 하나 np에 할당한다. 그 다음 manager 프로세스의 page table을 가져오고 각종 변수들을 초기화 해준다. allocproc에서 tid는 0으로 초기화되었기 때문에 다시한번 tid를 1이상의 값으로 초기화 해준다.

    if(curproc->start == curproc->end) {
		sz = curproc->sz;	
	} else {
		sz = curproc->stacklist[curproc->start];
	}
	if((sz = allocuvm(pgdir, sz, sz + 2*PGSIZE)) == 0) {
		goto bad;
	}
	clearpteu(pgdir, (char*)(sz - 2*PGSIZE));
	sp = sz;
	ustack[0] = 0xffffffff;
	sp -= 4;
	ustack[1] = (uint)arg;
	sp -= 4;
	if(copyout(pgdir, sp, ustack, 2*4) < 0)
		goto bad;
	np->sva = sz - 2*PGSIZE;
	if(curproc->start == curproc->end) {
		curproc->sz = sz;
	} else {
		curproc->sz = curproc->sz;
		curproc->start = (curproc->start+1) % (NPROC+1);
	}
	np->sz = curproc->sz;
	np->pgdir = pgdir;
	np->tf->eip = (uint)start_routine;
	np->tf->esp = sp;	

fork part의 수행이 끝나면 exec part를 수행해준다. fork part에서 변수 초기화 등 대부분의 작업을 끝냈기 때문에 exec part에서는 생성되는 스레드의 stack공간 할당만 해준다. exec part에서 가장 먼저하는 일은 stacklist에 저장된 빈공간이 있는지 부터 확인한다. 만약 있으면 빈공간의 시작주소를 sz에 넣고 그렇지 않으면 manager process의 sz값을 넣어준다. 그 다음 allocuvm 함수를 호출 해 sz부터 sz+2*PGSIZE만큼의 공간을 할당받는데 이는 sz ~ sz+PGSIZE 주소의 공간을 guard page로 쓰기 위함이다. 이렇게 할당받은 공간의 젤 윗부분부터 fake return PC와 arg값을 넣어 스레드가 사용할 수 있게끔 한다. stack영역의 초기화가 끝났으면 스레드의 stack 시작 주소를 sva변수에 넣고 sz, pgdir, eip, esp 변수들도 마저 초기화 해준다.

### 3-2) thread_exit

    if(curproc->tid == 0) {
		return;
	}
	curproc->retval = retval;
	for(fd = 0; fd < NOFILE; fd++) {
		if(curproc->ofile[fd]) {
			fileclose(curproc->ofile[fd]);
			curproc->ofile[fd] = 0;
		}
	}
	
	begin_op();
	iput(curproc->cwd);
	end_op();
	curproc->cwd = 0;
	acquire(&ptable.lock);
	wakeup1(curproc->manager);
	curproc->state = ZOMBIE;
	
	sched();
	panic("zombie exit");

thread exit의 경우 manager process에서 thread의 자원을 정리할 수 있게 return value를 지정해주고 thread의 state를 ZOMBIE로만 바꿔준다.

### 3-3) thread_join

    if(curproc->tid != 0) {
		return -1;
	}
	acquire(&ptable.lock);
	for(;;){
		havekids = 0;
		for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
			if(p->manager != curproc || p->tid != thread)
				continue;
			havekids = 1;
			if(p->state == ZOMBIE){
				kfree(p->kstack);
				p->kstack = 0;
				p->pid = 0;
				p->parent = 0;
				p->name[0] = 0;
				p->killed = 0;
				p->state = UNUSED;
				p->manager = 0;
				p->tid = 0;
				sva = p->sva;
				p->sva = 0;
				deallocuvm(p->pgdir, sva + 2*PGSIZE, sva);
				*retval = p->retval;
				release(&ptable.lock);
				curproc->stacklist[curproc->end] = sva;
				curproc->end = (curproc->end+1) % (NPROC+1);				
				return 0;
			}
		}
		if(!havekids || curproc->killed) {
			cprintf("error\n");
			release(&ptable.lock);
			return -1;
		}
		sleep(curproc, &ptable.lock);
	}

ZOMBIE가 된 스레드들의 자원을 정리해준다. 이 때 스레드의 stack영역 역시 정리해주어야 하는데, 정리된 stack영역을 stacklist에 넣어줌으로써 빈 공간을 관리한다.

### 3-4) fork

    acquire(&ptable.lock);
	for(p = ptable.proc; p < &ptable.proc[NPROC]; p++) {
		if(curproc->pid == p->pid && curproc->tid != p->tid) {
			deallocuvm(np->pgdir, p->sva + 2*PGSIZE, p->sva);
			np->stacklist[np->end] = p->sva;
			np->end = (np->end+1) % (NPROC + 1);
		}
	}
	release(&ptable.lock);
    np->sva = curproc->sva;

fork를 통해 생성된 자식 프로세스는 부모 프로세스의 모든 값을 복사해온다. 자식 프로세스는 부모 프로세스의 stack영역을 제외한 다른 스레드들의 stack영역들은 쓸모가 없으므로 모두 할당해제해준 뒤 stacklist에 넣어서 관리해준다. 

### 3-5) exec 

    acquire(&ptable.lock);
	for(p = ptable.proc; p < &ptable.proc[NPROC]; p++) {
		if(pid == 0)
			continue;
		if(p->pid == pid && p->tid != tid) {
			kfree(p->kstack);
			p->kstack = 0;
			p->pid = 0;
			p->parent = 0;
			p->name[0] = 0;
			p->killed = 0;
			p->state = UNUSED;
		}
	}
	release(&ptable.lock);

exec은 해당 스레드를 제외한 나머지 스레드들을 제거해주어야 하므로 exec함수의 마지막 부분에서 exit_threads를 호출해주어 나머지 스레드들을 정리해준다. 

### 3-6) exit
    acquire(&ptable.lock);
	for(p = ptable.proc; p < &ptable.proc[NPROC]; p++) {
		if(p->pid == curproc->pid && p != curproc) {
			kfree(p->kstack);
			p->kstack = 0;
			p->pid = 0;
			p->parent = 0;
			p->name[0] = 0;
			p->killed = 0;
			p->state = UNUSED;
		}
	}
	release(&ptable.lock);

exit역시 exec과 비슷하게 현재 스레드를 제외한 나머지 스레드의 자원을 모두 정리해준다. 그 다음 현재 스레드의 state를 ZOMBIE로 바꾸어주어 부모 프로세스에서 정리해준다.

### 3-7) sbrk

    acquire(&ptable.lock);
	for(p = ptable.proc; p < &ptable.proc[NPROC]; p++) {
		if(p->pid == 0)
			continue;
		if(p->pid == curproc->pid)
			p->sz = sz;
	}
	release(&ptable.lock);

모든 LWP들이 동일한 sz값을 갖게 하기위해 sbrk가 호출될때마다 모든 LWP들의 sz값을 바꿔준다.

## 4. LWP 실행결과
### 4-1) thread_test
![](https://github.com/qkenr7895/xv6/blob/master/images/MLFQR1.png)
### 4-2) thread_exec
![](https://github.com/qkenr7895/xv6/blob/master/images/MLFQR2.png)
### 4-3) thread_exit
![](https://github.com/qkenr7895/xv6/blob/master/images/MLFQR3.png)
### 4-4) thread_kill
![](https://github.com/qkenr7895/xv6/blob/master/images/MLFQR4.png)


## 5. LWP 문제 해결 과정
### 5-1) LWP 디자인 문제
heap과 stack을 차례로 쌓아나가는 stacking 디자인을 선택하기 전에 여러 디자인들을 시도해보았었다.

##### 5-1-1) 자신만의 page table

그 중 가장 첫번째로 시도했던 디자인은 LWP마다 고유의 page table을 가지되 동일한 frame을 가리키고 있는 것이었다. 이 방법은 동일한 frame을 가리키니 LWP간의 메모리 공유가 가능하고 virtual address상에서 존재하는 stack은 오로지 본인의 것이니 할당과 해제가 편했다. 그러나 sbrk를 통해 새로운 공간을 할당받으면 다른 LWP에서도 할당받은 공간을 다시 pointing해주어야 하고 모든 LWP들이 page table을 각각 가지고 있었으므로 메모리 낭비가 심했다. 결론적으로 LWP가 Process와 큰 차이가 없었기 때문에 이 디자인은 선택되지 못했고 모든 LWP들이 page table을 공유하도록 디자인했다.

##### 5-1-2) KERNBASE에서 heap 또는 stack이 할당되는 디자인

xv6에서는 stack이 고정크기를 가지기 때문에 heap과 stack이 양 극단으로 나뉘어 지지 않아도 괜찮았다. stack 하나하나의 크기는 고정적이지만 LWP를 구현함에 따라 여러개의 stack을 넣어야 했으므로 사실상 stack의 크기는 가변적이라고 볼 수 있었다. 이는 linux의 stack 성질과 유사했기 때문에 linux에서 사용했던 프로세스의 구현을 시도해보았다. 먼저 heap이 KERNBASE부터 자라는 방법을 시도해보았는데 xv6에서는 heap이 아래에서 위로 자라는 방식으로 관련 함수들을 구현했기 때문에 수정사항이 많을거 같아 포기했다. 두번째로 stack이 KERNBASE에서 자라는 방법을 시도해보았는데 이 역시 xv6에서 구현하는 방법과 달랐기 때문에 수정사항이 많을거 같아 포기했다. 
 결국 xv6에서 구현하는 방식과 최대한 비슷하게 하려고 stacking 디자인을 택했다.

### 5-2) curproc->sz
proc구조체의 sz 변수로 대표되는 스레드 초기화 문제는 가장 발견하기 어려웠던 부분이었다. 처음 스레드를 구현할 때 page table만 제대로 공유되면 큰 상관이 없다고 생각하여 sz변수를 manager process에서만 값을 할당해주었다. 이로 인해 스레드들의 sz값은 스레드간 그리고 manager process와의 sz값과 달랐고 sbrk 등 heap영역을 추가로 할당해주어야 할 때 문제가 발생했다. cprintf로 로그를 확인해보아도 쉽게 알 수 없었고 초기화해주어야할 변수들도 많아서 쉽게 알기 어려웠다. 그러나 이러한 시행착오 덕에 sbrk함수를 호출할 때 발생할 문제를 미리 인지할 수 있었고 sbrk를 상호작용 시킬 때 쉽게 해결할 수 있었다.

### 5-3) exit
스레드에서 exit를 호출하면 모든 스레드들을 종료시켜주어야 한다. 처음에 exit를 구현할 때 exit를 호출한 스레드까지 포함하여 모든 스레드들을 종료시켜주었는데 이는 에러로 이어졌다. 왜냐하면 exit를 수행중인 스레드의 kernel영역을 반납했기 때문이다. 따라서 exit를 호출한 스레드는 정상적으로 작동되어야 했으므로 호출한 스레드를 제외한 나머지 스레들을 우선적으로 정리한 다음 호출한 스레드의 state를 ZOMBIE로 바꾸어 부모 프로세스에서 ZOMBIE스레드를 정리하여 exit는 정상적으로 수행되게 하였다.