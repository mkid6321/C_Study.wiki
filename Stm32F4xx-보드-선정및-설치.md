보드선정 개요
STM32F4 계열에서 초급자가 처음에 접하면 쉬운 보드는 Nucleo-466RE 혹은 STM32F407G-DISC1 보드가 있다. Nucleo보드는 Discovery보다 싼 장점이 있다. 두 보드 모두 ST 자사에서 제작한 보드며, ST-Link(On Borad Debugger, 반드시 ST-LINK/V2-A가 New 버전)가 내장되어 있어, 훨씬 편하게 펌웨어 개발을 할 수 있다. 또한 보드 선정에서 중요한 Resource의 지원이다. 다양한 Technical Documentation(Datasheet, Reference Manual, Sample Code)을 포함하고 있어, 개발자는 보드에 관한 부족한 정보에 헤메지는 않을 것이다.

그리고 Peripheral의 다양함도 고려해야만 한다. 대부분 F4, F7 계열들은 대부분은 기능들의 거의 제공하고 있다. 만일 CAN 같은 특수한 기능이 요구된다면 반드시 문서를 확인해야만 한다. 또한 RAM 경우에도 반드시 100K 이상의 용량으로 선정해야만 문제가 없을 것이다. 그리고 Virtual COM port가 지원되어 USB-to-Uart Doggle이 없어도 Uart 송신이 가능하다는 장점이 있다. 전반적인 SPEC은 다음을 참고하도록 한다

IDE 설치
IDE는 Integrated Development Environment의 약자로 소스코드를 컴파일, 링크, 디버깅할 수 있는 기능이 내장된 필수적인 소프트웨어 개발 툴이다. 이번에 Eclipse 기반의 STM32CubelDE를 사용할 것이며, 이는 ST MCU만 지원이 된다

다음 링크에 접속해서 OS에 맞게 설치를 할 수 있다

문서
다음 링크로 접속을 한다. STM32F407G-DISC1 보드는 STM32F407VG MCU 기반이기 때문에 문서는 MCU 기반으로 참고를 해야만 한다. 링크에서 Resource 탭으로 이동한다

PRODUCT SPECIFICATIONS은 개요라고, REFERENCE MANUALS는 레지스터와 관련한 상세한 정보를 보여주게 된다. 다음 문서를 선택하고 다운을 받도록 한다

그리고 보드 링크에 접속해서도 보드에 대한 소개문서, User Manual 그리고 회로도까지 필요하게 된다
