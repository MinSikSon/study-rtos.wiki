> RTOS 학습 정리 글 입니다 (출처 : http://recipes.egloos.com/5083924)

### Context Switching Policy
* preemption vs. non-preemption

### scheduler가 할 일 2 가지
* 다음 순번 Task 선정
* Context Switching : running Task의 Context를 해당 Task의 Stack에 저장 -> 다음 순번 Task의 Stack에서 Context를 CPU Register로 가져옴
> 각 Task는 각자의 Stack과 TCB를 갖는다.

### 다음 순번 Task 선정
* 가장 높은 priority를 가진 Ready Task를 선정하는 방법 (priority base)
* priority 순서대로 TCB를 linked list로 연결해서 묶어 놓은 후, head 부터 하나하나 ready된 task를 찾아가는 걸로 다음 task를 결정할 수도 있다.
<img src="http://pds17.egloos.com/pds/200908/17/90/c0098890_4a894a32c24b8.jpg" width="80%"/>
* 또는 read된 Task만 따로 ready task list로 관리하는 방법도 있다. -> 이 경우, send_signal() 내부에 ready 시킨 task를 ready task list에 넣어주는 수고로움이 필요하다.
> Task가 많아 질수록 search 시간 오래 걸림

* cf. ARM에서 Context Switching은.. context를 해당 task의 stack에 집어넣는 code를 assembly로...

### Context Switching 방법
* CPSR을 제대로? 저장할 수 있어야 한다.
> CPSR : Current Program Status Register
* Context를 제대로? 저장 해야 한다.
* 현재 Task의 TCB에 Context를 push한 뒤 update된 SP를, 마지막 시점에 TCB에 저장 가능해야 한다.
<pre><code>
    stmfd   sp!, {lr}                     ; lr을 stack에 넣자. 영차.
    sub     sp, sp, #4                    ; r13 자리는 TCB에 넣을꺼니까 비워둠.
    stmfd   sp!, {r0-r12}                 ; r0~r12를 stack에 넣음.
    mrs     lr, CPSR                      ; lr은 이미 stack에 넣었으니까, CPSR을 담아두는 temp 저장소로.
    stmfd   sp!, {lr}                     ; CPSR을 back up 해둔 걸 stack에 넣자.
    ldr     r0,= curr_task_tcb            ; 현재 task tcb의 주소를 가져온 후,
    str     sp, [ r0, #TCB_SP_POSITION]   ; 현재 tcb의 sp넣을 위치에 sp를 넣어줌.
</code></pre>
> 기본적인 assembly 학습도 필요..

### 다음 Task의 Context를 다시 CPU Register에 Load 하는 방법
* CPSR을 (SPSR에) 제대로 가져올 수 있어야 한다.
> SPSR : Saved Program Status Register
> (부차적인 설명이 있는데.. 잘 이해가 안감) SPSR로 CPSR을 가져올 수 있어야 하는 이유는, Context Switching 당했을 때의 CPSR로 복구되기 보다는 Context가 복구 된 후 한꺼번에 하기 위해서이다???
* Context를 모두 제대로 가져와야 한다.
* SP를 제대로 복구할 수 있어야 한다.
<pre><code>
    ldr     r0, = highst_task_tcb         ; 다음 new task의 tcb주소를 가져와서,
    ldr     sp, [r0, #TCB_SP_POSITION]    ; tcb에 저장되어 있던 sp를 불러오자.
    ldmfd   sp!, {r0}                     ; 그전에 저장되어 있던 CPSR을 가져오자 
    msr     SPSR_f, r0                    ; SPSR의 f자리와
    msr     SPSR_c, r0                    ; c자리를 update해 주시고,
    ldmfd   sp!, {r0-r13,pc}^             ; stack에 넣었던 것들을 불러내고, SPSR을 CPSR로 넣어주고, sp도 update
</code></pre>

### ex. Context Switching 함수가 불리는 순간의 Context
* 오른쪽 SP는 Stack을 따로 가리킴
* 현재 그곳의 주소는 R13의 0x1141E8C
* 현재 mode는 SVC
* IRQ와 FIQ는 Lock이 걸려 있는 상태

> 아래는, Current Context
<pre>
N _  R0       01E4  R8          0  SP> 00000001
Z _  R1   01154808  R9          0  +04 01141EC0
C C  R2   600000D3  R10  011416C0  +08 010A82E0
V _  R3   01141EC0  R11         0  +0C 0005FC27
I I  R4       6007  R12  007A70A1  +10 00000000
F F  R5          0  R13  01141E8C  +14 00000000
T _  R6   00FE8038  R14      0B49  +18 00000000
J _  R7       03BB  PC   00011218  +1C 00000000
svc  SPSR 600000F3  CPSR 200000D3  +20 00000000
Q _                                +24 00000D29
     USR:           FIQ:           +28 00000000
     R8          0  R8          0  +2C 00000D21
     R9          0  R9          0  +30 00000000
     R10  011416C0  R10         0  +34 01141E4C
     R11         0  R11         0  +38 011416C0
     R12  007A70A1  R12         0  +3C 00000007
     R13  00FEE730  R13  00FEC8A0  +40 00000000
     R14         0  R14         0  +44 00006007
                    SPSR       10  +48 0000002B
                                   +4C 00000000
     SVC:           IRQ:           +50 00000000
     R13  01141E8C  R13  00FED1A0  +54 00000000
     R14      0B49  R14  00011290  +58 018A00D4
     SPSR 600000F3  SPSR 60000013  +5C 0115CF50
                                   +60 00000000
     UND:           ABT:           +64 00000000
     R13  00FEE830  R13  00FEDB30  +68 00FEBF88
     R14         0  R14         0  +6C 00000000
     SPSR       10  SPSR       10  +70 00000000
</pre>

> 아래는, Stack이 있는 곳에 대한 Memory 실제 모양
<pre>
___address__|________0________4________8________C_0123456789ABCDEF
 SD:01141DE0| 0000E913 018A0154 018A00D4 018A0124 ....T.......$...
 SD:01141DF0| 00095F3F 018A00D4 00FE8038 00000027 ?_......8...'...
 SD:01141E00| 00000E15 00000000 018A00D4 018A02AC ................
 SD:01141E10| 00000800 00000027 00000027 00000000 ....'...'.......
 SD:01141E20| 007FE594 600000F3 00000E97 600000F3 .......`.......`
 SD:01141E30| 00000000 007FE594 0115F2B0 00000000 ................
 SD:01141E40| 00FE8038 00000000 00000000 600000F3 8..............`
 SD:01141E50| 011416C0 00000000 00000000 00000000 ................
 SD:01141E60| 00006007 00000000 00FE8038 00000000 .`......8.......
 SD:01141E70| 010A82E0 000003BB 000003BB 00006007 .............`..
 SD:01141E80| 00000000 000003BB 00000B45>00000001 ........E.......
 SD:01141E90| 01141EC0 010A82E0 0005FC27 00000000 ........'.......
 SD:01141EA0| 00000000 00000000 00000000 00000000 ................
</pre>

* 정리하자면, Context Switching 하기 위해서는 **1) Context 저장 2) 현재 Task의 TCB에 Context를 push한 후 update 된 SP를 마지막 시점에 TCB에 저장** 하는 것이 가능해야 한다.
