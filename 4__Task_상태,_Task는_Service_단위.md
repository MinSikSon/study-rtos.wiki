> RTOS 학습 정리글입니다. (출처 : http://recipes.egloos.com/5077527)

### Service
* 누군가에게 일을 해주는 것을 말함
* Task == 일?
* 일에는 상태가 있다 (누가 일을 시키면 일을 하는 상태, 일을 시켜주세요 기다리고 있을게요 하는 상태, 누가 나한테 일 시켰네? 하는 상태 등)
* 이런 상태를 State Transition Diagram 으로 나타내면..

<img src="http://pds17.egloos.com/pds/200908/11/90/c0098890_4a815aab23724.jpg" width="60%"/>

* 이런 Task의 State는 Task Level에서 관리되는게 아니라, Kernel Level에서 관리된다.
> **TCB** 라는 거에 들어 있다.

* code로 살펴보면..

<pre><code>

void waiter_task()
{
    waiter_task_init();    /* 여기까지 ①번 init state */
                                   
    while (1)
    {
        wait_signal (SRV_SIGNAL);    /* wait을 만나자 마자 ②번 state가 된다. */
                                     /* 누군가가 물 갖다주고, 주문도 받아 달라고 SRV_SIGNAL을 날려 주면 
                                         ③ Ready State가 된다. */
                                     /* Ready State라는 건, Scheduler가 이 Task가 누군가로 부터 일 해달라고 
                                         요청 받았다라는 걸 알아 챌 수 있는 단계이다. */
                                     /* 다음 번에 Scheduling 할 때 순서를 줘야 하는 task라는 걸 인식 하는 단계. */
                                     /* 그러니까, Signal을 받았다고 무작정 실행되는 건 아니다 */

                                     /* ④ wait_signal을 벗어나 여기로 진입하면 Scheduler가 
                                         waiter_task로 Context Switching 시켜서 일할 수 있게 만들어 준 단계다. */
                                     /* 현재 waiter_task가 일을 하고 있으니까, Running state 라고 부른다. */

        clear_signal (SRV_SIGNAL);    /* SRV_SIGNAL을 다음번에도 받을 수 있도록 초기화 하자 */
                                          
        어서옵셔. 인사하고;      
        물도 갖다주고;         
        주문도 받아주고;    
    }
}
</code></pre>

* Task 상태는, 무한 loop를 돌면서 wait -> ready -> running -> wait 순서를 반복한다.
* Task State를 바꿔가려면 signal을 날릴 수 있어야 한다.


### signal 예시) 식당 꾸려가기
* waiter_task(), cook_task() 를 만들어보자
* send_signal(task, signal) 이라는 가상 함수를 활용..

<pre><code>
void waiter_task()
{
    waiter_task_init();   
                                   
    while (1)
    {
        wait_siganl (SRV_SIGNAL);
 
        clear_signal (SRV_SIGNAL);
                                   
        어서옵셔. 인사하고;      
        물도 갖다주고;               
        주문도 받아주고;   
 
        send_signal ( cook_task, COOK_SIGNAL);          
    }
}
</code></pre>

* send_signal (cook_task, COOK_SIGNAL); 을 해주면~
* cook_task()는 **wait state** -> **ready state** 가 된다.
* Scheduling 순서가 되어 cook_task() 의 실행 순서가 됐을 때, ready state라면~
* cook_task()는 **ready state** -> **running state** 가 된다음 '요리'를 한 후에 -> **wait state** 로 돌아간다.

### signal 예시 2) 식당 예시 + task 변형(서로 일 시키기도 하고, task가 여러 가지 일을 할 수 있도록)
* waiter_task() 변형!
* signal은 어떤 word type의 전역변수의 각 bit 별로 할일이 약소괴어 있다고 가정.
> word type : bit(0 or 1), byte(8 bits), word(16 bits)


