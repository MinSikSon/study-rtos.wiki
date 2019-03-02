> RTOS 학습을 위한 정리글 입니다. [출처: http://recipes.egloos.com/5076229]

### Embedded System Software는...
* 기본적으로 무한 loop 구조
* 때문에, 한정된 일만 할 수 있다.

<pre><code>
void main ()
{
    Lamp_init();
 
    while (1)
    {
        Lamp_on();
        time_wait (100); /* wait 100uS */
 
        Lamp_off();
        time_wait (100); /* wait 100uS */
    }
}
</code></pre>

* 위와 같이 깜빡이기만 하는 구조에서, Motor도 움직이고 싶다고 하면. 또 하나의 main() 함수를 만들어내면 된다.
<pre><code>
void main()
{
    Motor_init();
 
    while (1)
    {
        Motor_on();
        time_wait (100); /* wait 100uS */

        Motor_off();
        time_wait (100); /* wait 100uS */
    }
}
</code></pre>

* 위의 2개 동작을 번갈아? 가며 하려면..
<pre><code>
void main()
{
    Motor_init();
 
    while (1)
    {
        Motor_on();
        time_wait (100); /* wait 100uS */

        Motor_off();
        time_wait (100); /* wait 100uS */


        Motor_on();
        time_wait (100); /* wait 100uS */

        Motor_off();
        time_wait (100); /* wait 100uS */
    }
}
</code></pre>

# Embedded System에 생기를 불어 넣어준 것이 바로 RTOS
### RTOS.. Real Time OS
* Hard RTOS : 정해진 시간 안에 응답
* Soft RTOS : 응답 하기만 하면 됨
> 요즘은 Embedded System에 탑재된 cpu 속도 빨라서 Hard/Soft 를 구분하지 않게 됨.. (time critical 한 system이 아니라면..)

### Scheduler
* Embedded OS는 Scheduler라는 기능을 갖는데..
* 위의 Lamp와 Motor 동작을 각각 Lamp_task() 와 Motor_task()로 만들어보면..

<pre><code>
void Lamp_task ()
{
    Lamp_init();
 
    while (1)
    {
        Lamp_on();
        time_wait (100); /* wait 100uS */
 
        Lamp_off();
        time_wait (100); /* wait 100uS */
    }
}
</code></pre>
> Motor_task() 는 생략

* Lamp_task()와 Motor_task()가 서로 주거니 받거니 일을 하면 좋겠는데 -> signal 이라는 것을 만들어서 -> task 끼리 signal을 주고 받을 수 있고, 그걸로 서로 일을 시킬 수 있게 하자
> wait(signal) : signal을 기다림 <br>
> send(task, signal) : task한테 signal을 전달

<pre><code>
/* 여기에서 Make_Ready() 함수는 대상 함수를 Ready, 
   즉 Scheduling이 일어 났을 때 제일 먼저 실행 될 Task로 설정해 주는 함수로 본다 */
 
void main ()
{
    Make_Ready (Lamp_task());       
    wait (DONE);    /* Lamp task는 init을 하고 DONE을 주고 WORK을 기다리겠지? */
    Make_Ready (Motor_task());     
    wait (DONE);    /* Motor task는 init을 하고 DONE을 주고 WORK을 기다리겠지? */
    send (LAMP, WORK);    /* Lamp task야 깜빡여 보렴 */

    return;   /* Good bye forever */
}
 
void Lamp_task ()
{
    Lamp_init();    /* 우선은 초기화는 무조건 하네 */
    send (main, DONE);    /* wait을 만나면 main으로 돌아가~ */

    while (1)
    {
        wait (WORK);    /* 여기서 WORK이라는 signal을 일단 무작정 기다리죠 */
                        /* while(1)이니까 한번 깜빡이면 항상 여기서 signal을 기다리죠 */
                        /* Signal을 받기만 하면, 일을 시작 할테야 */
        clear (WORK);    /* WORK을 받았으니 다음번에도 WORK을 받을 수 있도록 초기화 해주자 */
        Lamp_on();
        time_wait (100);    /* wait 100uS */
 
        Lamp_off();
        time_wait (100);    /* wait 100uS */
 
        send (MOTOR, WORK);    /* Motor task야 Motor를 돌려봐 */
    }
}
 
void Motor_task ()
{
    Motor_init();    /* 우선은 초기화는 무조건 하네 */
    send (main, DONE);    /* wait을 만나면 main으로 돌아가~ */

    while (1)
    {
        wait (WORK);        /* 여기서 WORK이라는 signal을 일단 무작정 기다린다 */
                            /* while(1)이니까 한번 깜빡이면 항상 여기서 signal을 기다린다 */
                            /* Signal을 받기만 하면, 일을 시작 할테야 */■
        clear (WORK);    /* WORK을 받았으니, 다음번에도 WORK을 받을 수 있도록 초기화 해 주자 */
        Motor_on();
        time_wait (100);    /* wait 100uS */
 
        Motor_off();
        time_wait (100);    /* wait 100uS */
 
        send (LAMP, WORK);    /* Lamp task야 Lamp를 깜빡여봐 */
    }
}
</code></pre>

* 위 code 는 아래 그림과 같은 sequence로 동작한다.

<img src="http://pds15.egloos.com/pds/200908/10/90/c0098890_4a800a96bd19e.jpg" width="75%"/>

* 이게 Embedded System에서의 Task 구조 전부다!!
* Task를 이렇게 만들어 놓으면 죽을 때 까지 죽지 않는다.

### Task
* Scheduling의 기본 단위
* Context Switching의 기본 단위
* Task 단위로 일을 나누어 System을 만드는게 기본
* Task는 Process 또는 Thread로 구현된다
> Task(Process 또는 Thread)는 Scheduling(Context Switching)의 기본 단위

### Process
* 자신 만의 Memory Space를 할당 받는다
* Process는 각자의 Memory 공간이 분리되어 있다
* Process 간에는 특별한 방법을 이용하지 않고는 Data 공유가 되지 않는다
> Data 공유 또는 다른 Process에서 사용하고 있는 전역변수에 접근하기 위해서는, System call 같은 특수한 interface 이용해야한다

### Thread
* 모든 주소 공간이 공유된다
* Thread 간에 주소 공간 자유자재로 넘나 들 수 있다
> 전역 변수 공유 문제 발생 할 수 있다