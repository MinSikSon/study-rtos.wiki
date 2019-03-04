> RTOS 학습 정리 글 입니다. (출처 : http://recipes.egloos.com/5079866)

### Kernel Level의 Context Switching
* 현재의 Context를 잘 보전해주면, 다른 곳에 갔다 와서도 지금 하던 일을 계속 진행할 수 있다.
* ARM에서의 Context는 현재의 Register set 이다.
* Task의 Stack에 Context 저장하면 된다.

### Kernel은 어떻게 Task를 관리하는지?
* System 상에 살아있는 모든 Task는 자기 자신만의 Stack과 TCB를 갖는다.
* 대부분의 TCB는 Scheduling과 Context Switching을 하기 위한 정보들이 들어간다.
* TCB 멤버변수 ex. Task name, Task Stack Pointer, wait signal, priority 등
