> RTOS 1 [출처: 임베디드 레시피]

# OS
### Software를 Hardware에 자동으로 Loading 해주고 실행해주는 Monitoring 환경을 만든 것이 OS의 시초
* 모든 Software에는 공통점이 있더라 → I/O 부분 (ex. 키보드, 모니터 등)
* 이 I/O 부분을 Monitoring 환경에 아예 집어넣고 사용하기 시작한 것이 OS의 시작이다.
> 태초의 OS는 DOS 형태로서, 실행만 해주면 **자동으로 Memory에 올려서 실행 가능**하게 만들어주고, **특별히 뭘 안해줘도 I/O를 사용**할 수 있도록 해주는 형태였다.

# RTOS
### Embedded System에서 사용되는 OS
* Multi tasking과 Interrupt 처리 기능을 가지고 있는 작은 OS
* RTOS 중에 중요한 부분들만 따로 떼어서 Kernel 이라 부르기 시작했는데..

# Kernel
* Context Switching, Scheduling, Memory Management, ISR Management 등을 담당하는 부분
### Kernel이 활성화 되려면...
* Application 이나 Task 및 Process 등이 Kernel에게 Service를 받기 위해서...
1. Kernel API를 부르거나
2. Interrupt가 걸려서 Interrupt 처리 Routine의 끝에 Kernel API가 불리던가 해야한다.

<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/8/8f/Kernel_Layout.svg/200px-Kernel_Layout.svg.png" width="25%"/>[kernel]

### [참고] Kernel에 대한 용어 관련한 싸움
* Monolithic Kernel(단일형 커널) : ex. Linux 자체 = Kernel = OS
* Micro Kernel : ex. L4 → core(scheduling, context switching, memory management, resource management, ISR management)만 Kernel, 나머지 Service들은 Server라는 Process 형태로 존재





