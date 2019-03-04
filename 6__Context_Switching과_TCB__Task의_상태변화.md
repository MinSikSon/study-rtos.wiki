> RTOS 학습 정리 글 입니다. (출처 : http://recipes.egloos.com/5079866)

### Kernel Level의 Context Switching
* 현재의 Context를 잘 보전해주면, 다른 곳에 갔다 와서도 지금 하던 일을 계속 진행할 수 있다.
* ARM에서의 Context는 현재의 Register set 이다.
* Task의 Stack에 Context 저장하면 된다.

### Kernel은 어떻게 Task를 관리하는지?
* System 상에 살아있는 모든 Task는 자기 자신만의 Stack과 TCB를 갖는다.
* 대부분의 TCB는 Scheduling과 Context Switching을 하기 위한 정보들이 들어간다.
* TCB 멤버변수 ex. Task name, Task Stack Pointer, wait signal, priority 등

<img src="http://pds17.egloos.com/pds/200908/13/90/c0098890_4a83fabce6366.jpg" width="80%" />

### TCB의 stack
* stack 에는, call stack 정보? 가 담기는 듯 하고
* SP(Stack Pointer) 는 현재 실행중인 function 을 가리키고 있는 듯 하다
* ARM 같은 경우는 Context는 현재의 Register Set 이니, Task가 Wait/Ready 상태가 될 때 Stack에 현재 Register Set을 고대로 넣어줄 듯 하다.
* Task가 다시 Running State가 되면, Stack에 넣어 두었던 Register Set을 CPU의 Register에 복사해 넣는 일(Context Switching)을 한다. 동시에 CPU 사용 중이던 Task는 CPU에 올려놓은 Register Set을 자신의 Stack에 push 하겠네.
* Running State인 Task의 Stack에서 Register Set이 CPU에 copy 되었으니, stack pop 한 만큼 SP가 변화된다.

### TCB의 status
* Scheduler에게 현재 Task의 상태를 알려주는 flag
> ex. 현재 Task 가 Ready State 인지 아닌지
* wait state : Task가 wait_signal()을 이용해서, 자발적으로 wait state에 들어간 것.
* ready state : 다른 Task가 signal을 날려서 일을 시킨 상태
* TCB status 구현 시에는, wait_signal과 receive_signal 이라는 두 가지 flag를 두어서 구분 가능할 것이다.
> ex. Task_A, Task_B 를 두고 각각 wait_signal과 receive_signal 이 있다고 치면 <br>
> Task_A의 wait_signal에 Task_A가 기다리는 signal을 넣어두고, Task_A에게 일을 시키고 싶을 때, send_signal(Task_A, 일?)을 날려 receive_signal 을 setting 한다. <br>
> 그러면, Task_A는 wait_signal과 receive_signal을 비교해서, 두 개의 값이 같으면 wait_signal을 clear?(해당 bit clear) 시키고...다시다시..
* 쉽게 생각해서.. <br>

|state        |wait_signal|receive_signal|
| :---------- | :-------: | :----------: |
|wait state   |setting    |clear         |
|ready state  |clear      |setting       |
|running state|clear      |clear         |
> clear: 0?

* 같은 상태일 것이다.
* 중요한 점은, wait_signal이 clear 인 것들이 다음 scheduling 대상이 된다는 점 (ex. ready, running)
* wait, ready 상태인 Task의 SP는 각각의 TCB의 SP에 저장되어 있다. 그러나, running 상태인 Task의 SP는 CPU Register에 저장? 되어 있다. (CPU Register R13(SP))

