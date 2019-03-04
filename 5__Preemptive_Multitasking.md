> RTOS 학습 글 입니다. (출처 : http://recipes.egloos.com/5078728)

### 비선점형(non-preemptive) multi tasking
* Task가 Scheduler로 부터 CPU 사용권 할당 받았을 때, Task 가 자발적으로 CPU 사용권 반납 할 때까지 강제적으로 CPU의 제어권 빼앗을 수 없는 multi tasking 방식

### 선점형(preemptive) multi tasking?
* 비선점형과 반대로, Scheduler의 필요에 따라 Task로부터 CPU 제어권 강제적으로 빼앗아 다른 Task 실행되게 할 수 있다.
> ex. Task 마다 priority가 있어서, priority 높은 Task는 낮은 Task 보다 우선적으로 실행 될 수 있다.

<img src="http://pds17.egloos.com/pds/200908/12/90/c0098890_4a82a91b0a41c.jpg" width="80%"/>

* non-preemptive 방식은, Task A가 일을 다 마치고 wait_signal() 을 call 해야 다음 Task B가 동작 가능하다.

<img src="http://thumbnail.egloos.net/600x0/http://pds17.egloos.com/pds/200908/12/90/c0098890_4a82a92620592.jpg" width="80%" />

* 중간중간에 각 Task 가 어떻게 Ready 상태가 되는가?

<img src="http://thumbnail.egloos.net/600x0/http://pds15.egloos.com/pds/200908/12/90/c0098890_4a82a9441a834.jpg" width="80%" />

* Priority가 높은 Interrupt가 중간중간 발생
* ISR 처리한 후에, Scheduler가 Context Switching을 하려면서 Ready인 Task 확인 한다.
* 그런 뒤, Priority가 가장 높은 Task를 선택하여 Running state 로 만든다.

### ex. customer_isr > waiter_task > cook_task 순의 priority
<img src="http://thumbnail.egloos.net/600x0/http://pds17.egloos.com/pds/200908/12/90/c0098890_4a82a94d782eb.jpg" width="80%" />

> IRET : Interrupt Return <br>
> IRETD : Interrupt Return Double 