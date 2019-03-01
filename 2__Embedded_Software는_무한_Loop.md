> RTOS 2 [출처 : 임베디드 레시피]

# Embedded System
### 특정한 목적을 가진 System
* 특정 목정 달성을 위한 한 개의 Software가 동작하는게 정석
* 대부분 무한 Loop을 이용해서 구현
* 무한 Loop 내부에서 Embedded System의 기능이 구현된다.
* Hardware Control도 그 안에서 모두 구현된다.
> Hardware Control?

<pre><code>
while (1)
{
    뭐라뭐라뭐라 
}
</code></pre>

* **뭐라뭐라뭐라** 하는 것을 죽을 때까지 실행하는 형태
> 실제 Embedded System은 Hello World를 화면에 뿌리기 보다는, System을 켜면 무한히 전등을 깜박거린다든가, LED를 깜박거린다던가 하는 일을 한다

<pre><code>
void main ()
{
    Lamp_init();
 
    while (1)
    {
        Lamp_on();
        wait (100); /* wait 100uS */
 
        Lamp_off();
        wait (100); /* wait 100uS */
    }
}
</code></pre>

* 100us 동안 Lamp On, 100us 동안 Lamp off 를 반복
> Lamp만 잘 반짝거려 주면 되기 때문에, 이런 Software는 ARM core를 사용한 System 이라고 했을 때 SVC mode를 쓰건, IRQ mode를 쓰건, System mode를 쓰건 상관이 없다.

> Embedded System Software를 이해 하려면 이 concept을 잘 이해한다.

### 간단한 Embedded System을 Software까지 넣으면서 만들지는 않는다.
* 보통 ASIC (Application Specific Integrated Circuit, 주문형반도체)로 만든다.
> Program이 가능한 Embedded System 이라면 위의 무한 Loop를 Lamp가 깜빡 거리는 걸로 만든다던가, Motor가 돌아가는 걸로 만든다던가 하는 여러 가지 기능으로 바꿔 치기 할 수 있다.
