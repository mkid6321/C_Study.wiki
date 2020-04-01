
	* JTAG(Joint Test Access Group)의 원리


	1. PI는 Parallel Input의 약자로 외부 신호 입력또는 디지탈 로직에서 나오느 출력을 

        Cell입장에서는 입력으로 볼수 있는것이다.
	1. PO 란 Parallel Output의 약자로 외부 신호출력 또는 디지탈 로직에 인가되는 입력을 Cell입장에서 출력으로 볼수 있는 것이다.
	2. SI라는 것은 Scan Input 으로 직렬 입력단자 
	3. SO라는 것은 Scan Output로 직렬출력 단자 입니다.


	* Cell의 기능!!


	1. PI의 신호를 캡쳐하는 기능이 있다 PI에 들어오는 신호를 메모리에 기억시키는 기능있다.
	2. 메모리에 있는 내용을 PO에 인가하는 기능이 있다.
	3. PI의 신호를 PO에 바로 넘기는 기능이 있다. 이때는 PI의 신호가 바로 PO에 전달된다. 보통 디지탈 로직이 사용될때 이용.
	4. SI의 입력을 메모리에 기억시키고 메모리의 내용을 SO에 옮겨오는 기능이 있다. 

            이기능을 이용하여 각 CELL의 내용을 외부에서 읽어 볼수 있고 특정 상태를 내부에 인가를 할수 있는 것이다.이런 기능은  CELL외부에 있는 레지스터에 의해 제어를 받게되고 
	* 문제1) PI의 신호를 캡처하는 기능이 있다. PI에 들어오는 신호를 메모리에 기억시키는 기능이 있다.

            -> 이것은 ShiftDR을 0으로 하고 ClockDR에 한 클럭을 주면 된다.. 물론 이 값은 SO에 인가된 상태가 된다..
	* 문제2) 메모리에 있는 내용을 PO에 인가하는 기능이 있다.

            -> Mode가 1이고 UpdateDR에 한 클럭을 주면 된다...
	* 문제3) PI의 신호를 PO에 바로 넘기는 기능에 있다. 이때는 PI의 신호가 바로 PO에 전달된다. 보통 디지탈 로직이 사용될때 이용된다.

            -> Mode가 0이면 된다. 이것이 정상 동작이다.
	* 문제4) SI의 입력을 메모리에 기억시키고 메모리의 내용을 SO에 옮겨오는 기능이 있다. 이기능을 이용하여

            각 CELL의 내용을 외부에서 읽어 볼수 있고 특정 상태를내부에 인가를 할수 있는 것이다.            -> 문제 1번 동작을 하고 CELL의 갯수 만큼  ClockDR을 인가하고 이때 원하는 입력 상태를 CELL 갯수만큼 ClockDR인가시에                     공급하고 문제 2번을 수행하면 된다..
	* JTAG의 핵심은 Boundary-Scan Cell이며 Boundary-Scan Cell은 쉬프트 레지스터 형식을 가진다.
	* 각 셀의 상태를 읽어 오거나 써 넣는 것은 시리얼 입출력 방식을 이용한다.
	* Boundary-Scan Cell은 디바이스의 입출력단에만 있다.


	* JTAG는 CPU의 코어가 들어있는 CPLD의 외부 단자중 딱 5개의 단자만을 사용한다. 이 단자에는 
	* TDI
	* TDO
	* TMS
	* TCK
	* TRST

이 단자들을 묶어서 TAP라고 한다.  TAP를 풀어쓰면 Test Access Port라고 한다. JTAG의 TAP단자명들은 이전 에 소개한Boudary-Scan Cell에서 사용되는 핀의 이름과는 사뭇 다른 이름을 사용하고 있다. 이것은 JTAG에는 Boundary-Scan cell이외에 무엇인가가 있다는 것이다.
	* TDI : Test Data In
	* TDO : Test Data Out
	* TMS : TEst Mode Select
	* TCK : Test Clock
	* TRST : Test Reset

위 그림은 JTAG의 완성된 블록도이다.■ 처럼 표현한 것은 Boundary-Scan Cell을 의미한다. PI : Parallel InputPO : Parallel OutputSI : Scan InputSO : Scan OutputShiftDR : PI단자로 입력된 신호를 Sift Register로 인가할 것인지 아니면 PO쪽으로 인가할 것인지를 결정한다.ClockDR : 쉬프트 레지스터로 인가된 PI신호를 랫치하여 기억시켜 놓을지 결정.UpdateDR : 쉬프트 레지스터로 기억된 상태를 PO쪽에 인가시킬 것인지를 결정한다..Mode : 쉬프트 레지스터에서 나온 출력을 POI에 인가할 것인지 아니면 PI쪽에서 온 출력을 PO에 인가할 것인지를 결정한다..TDI : Test Data InTDO : Test Data OutTMS : Test Mode SelectTCK : Test ClockTRST : Test Reset
	* TAPC는 TMS와 TCK의 제어를 받는다. 그리고 TAPC의 단자들과 Boundary-Scan Cell의 단자들

            (ShiftDR, ClockDR, UpdateDR, Mode 단자)과 연결되어 있는 것이다. JTAG의 내부에는 Boundary-Scan Cell 이외             에 여러가지 내장되어있다. 
	* Instruction Register : 이놈은 내부에 4비트로 구성되어 있다 한글로 직역하면 명령 기억장소, 이놈에 의해 TDI와 TDO가 어디에 연결될지를 결정..
	* Identification Register : 총 32비트로 구성 JTAG를 사용하는 장치(디바이스)에 대한 정보가 기억되어있다. 이레지스터를 이용하여 해당 칩셋이 어떤 것인지를

                                                알아낼수 있다. JTAG동작에 가정먼저 접근한것이다.
	* ByPass Register : TDI,를 TDO로 바로 연결시켜 버린다.. TCK를 한클럭 소모하기는 하지만 이것은 여러 CPLD가 연결되어 있을때 접근 속도를 효율적으로 하는

                                    놈이다.
	* TAPC는 TMS와 TCK를 이용하여 제어가 되는데 이것을 이해하기 전에 KELP의 자료실에서 JTAG시뮬레이션 프로그램 다운받고 실행해라


	* TAPC 상태도

      
	* 하드웨어적으로 JTAG를 리셋시키려면, TSRT단자를 LOW로 떨어뜨리고 약간의 시간이 지나면 TAPC와

        그와 관련된 모든 상태가 초기화 된다. 초기화가 되면 TAPC는 Test-Logic Reset 상태가 된다. 여기서        TMS단자와 TCLK단자에 신호를 주면 TAPC의 상태가 변화가 생긴다.
	* 그림에 보드싱 TDI나 TMS를 원하는 상태로 인가한후, TCLK를 LOW상태에서 HIGH로 올리면 해당 상태가 JTAG내부로 인가된다, JTAG내부에 있는 TDO를 외부에 인가하려면 TCLK를 HIGH에서 LOW로 인가하면 된다. 그러므로.          

        TCLK가 한클럭 즉 LOW에서 HIGH로 다시 LOW로되면, TDI와 TMS갑싱 내부로 적용되고 TDO값이 외부로 배출되는         것이다. 이것을 TAP Accept사이클이라고 부른다. 이동작으로 TAP의 모든 동작을 제어하게 된다. 외부에서 연결 시켜        서 동작시키는 방식이다.
	* 위 상태에서도 TAPC가 Test-Logic Reset상태로 되어있다고 한다.. 이 상태를 Capture-IR상태까지로 이동시키려면 

        TAPC의 상태는 TDI값과는 무관하다 단지 TMS와 TCLK를 조작하면 상태를 이동시킬수 있다.
	1. Test-Logic Reset
	2. Run-Test/Idle
	3. Select-DR-Scan
	4. Select-IR-Scan
	5. Capture-IR


	* 1상태에서 2상태로 갈려면, TMS를 0(LOW)를 죽 한클럭 주면 된다 (TAP Accept 싸이클)여기서

            한클럭 준다는 것은 TCLK를 "Low->High->Low"로 한다.
	* 2상태에서 3상태로 갈려면, TMS를 1(HIGH)를 주고 한클럭주면 된다.
	* 3상태에서 4상태로 갈려면, TMS를 1(HIGH)를 주고 한클럭 주면 된다.
	* 4상태에서 5상태로 갈려면, TMS를 0(LOW)를 주고 한클럭 주면된다..


	* Capture-IR에서 Run-Test/Idle로 이동하려면


	1.     Capture-IR
	2. Exit1-IR
	3. Update-IR
	4. Run-Test/Idle

    이렇게 가면 된다.( 가장 최단코스)
	* 1상태에서 2상태로 갈려면, TMS를 1(HIGH)를 주고 한클럭 주면된다.
	* 2상태에서 3상태로 가려면, TMS를 1(HIGH)를 주고 한클럭 주면 된다.
	* 3상태에서 4상태로 가려면, TMS를 1(HIGH)를주고 한클럭 주면 된다.
	* 4상태에서 5상태로 갈려면, TMS를 0(LOW)를 주고 한클럭 주면 된다..

이렇게 상태를 변화 시키면 된다.. 가각의 상태는 TAPC가 무언가를 하게 된다. 여기서 중요한 것은 TAPC가 어떤 상태로 되어있든 Test-Logic-Reset 상태로 이동하려면, TMS를 1(HIgh)로 ㅈ고 6클럭만 주면 된다. 그러면 어떤 경우이든 Test-Logic-Reset가 된다.
	1. Test-Logic-Reste : TAPC 및 JTAG와 관련된 모든 내용을 초기화 한다. 동시에 상태 시작점이기도 하다.
	2. Run-Test/Idle : JTAG를 동작 상태로 진입시키고 TAP를 통하여 적용한 내용이 각 자입에 영향을 끼치게 된다..
	3. Select DR-Scan : 명령 레지스터에 의해 선택된 Boundary-Scan Cell에 제어를 할것인가 아닌가에 대한 중간 상태값이다 상태변이용 중간 상태이지 특별히 하는 기능은 없다.
	4. Capture DR : 명령 레지스터에 의해 선택된 Boundary-Scan Cell의 PI단자 값을 내부 시프트 레지스터쪽으로 적용되게 한다. 즉 현재 상태를 쉬프트할수 있게 준비하는 기능이다.
	5. Shift DR : 명령 레지스터에 의해 선택된 Boundary-Scan Cell의 내부 값을 SO에 출력시키고 SI값을 내부에 적용할수 있게 한다. 이상태로 있을때 TCLK값을 한클럭 줄때마다 TDI값이 명령 레지스터에 의해 선택된 Boundary-Scan Cell의 SI에 연결되고 SO의 값이 TDO에 연결된다..
	6. Exit1 DR : 상태변이용 중간 상태이자 특별히 하는 기능은 없다.
	7. Pause DR : 상태 변이용 중간 상태이지 특별히 기능은 없다.
	8. Exit2 DR: 상태변이용 중간 상태이지 특별히 하는 기능 없다.
	9. Update DR : 명령 레지스터에 의해 선택된 Boundary-Scan Cell의 PO단자 값에 내부 시프트 레지스터쪽의내용을 적

                                용
	1. Select-IR_Scan : 명령 레지스터에 제어를 할 것인가. 하지 않을것인지에 대한 중간 상태값이다. 상태 변이용 중간 상태이지 특별히 하는 기능은 없다.
	2. Capture IR : 명령 레지스터의 Boundary-Scan Cell의 PI단자 값을 내부 시프트 레지스터쪽으로 적용되게 한다. 즉 현재 상태를 쉬프트 할수 있께 준비하는 기능이다.
	3. Shift IR : 명령 레지스터의 Boundary-Scan Cell의 내부 값을 SO에 출력 시키고 SI값을 내부에 적용할수 있게 한다.

                        이 상태로 있을때 TCLK값을 한클럭 줄때마다 TDI값이 명령레지스터 Boundary-Scan Cell의 SI에 연결되고                        SO의 값이 TDO에 연결된다.
	1. Exit1 IR : 상태 변이용 중간 상태이자 특별히 하는 기능 없다.
	2. Pause IR : 상태 변이용 중간 상태이자 특별히 기능 없다.
	3. Exit2 IR : 상태 변이용 중간 상태이지 특별히 하는 기능은 없다.
	4. Update IR : 명령 레지스터에 의해 선택된 Boundary-Scan Cell의 PO단자 값에 내부 시프트 레지스터의 내용을 적용.


	* JTAG소개 5편



		*  Instruction Regiter가 4비트로 구성되어있다 SA1110같은 경우에는 5비트로 되어있다.
	* IDCODE를 내용을 읽어보는 방법!!!

		* CPLD의 내부 로직을 넣을때 JTAG를 포함시켰다면. 일반적으로 CPLD의 정보를 JTAG의 ID CODE에 담아놓는다한다 
		* 물론 ID CODE를 집어 넣지 않은 DEVICE도 있지만 대부분 집어 넣는다. ID CODE를 담고 있는 Identification Register는 총 32비트로 구성되어있다. 


	* LSB 즉 0번비트는, 해당 DEVICE가 ID CODE를 담고 있는 Identification Register를 가지고 있는 자에대한 유무를 나타낸다. 만약 레지스터가 있으면 항상 1로되고, 그렇지 않으면 0입니다. 만약 이값이 0이면 TAPC초기화 상태이후로 바로ByPass레지스터 상태가 된다. 
	* Test-Logic Reset상태에서는 Instruction Register가 Identification Register를 가르키게 된다. 만약 Identification Register가 없다면 ByPass Register를 가리킨다.
	* JTAG의 ID CODE를 읽어오는 방법 외부 단자 TDI, TMS, TCK, TDO만을 이요하여 어떻게 저 ID CODE를 가져올
	* 지금부터 IR은 Instruction Register의 준말이다...


	* □표시는 라인이 어디로 갈지 분기되는 것을 표기한것이다. (1) 표시는 TAPC의 상태에 영향을 받게된다.

        Shift-DR이면 TDI가 [1-2]로 연결되고 Shift-IR이면 TDI가 [1-1]로 연결된다. (2)표시는 IR의 상태에 영향을 받게 된다.
	* 가장 중요한 값은 IR값이다 IR이 하는 중요한 것은 TDI와 TDO를 디바이스 내부에 있는 바운더라 셀중 어떤것을 처리할것인가를 결정하는 중요한 역할을 한다. 이 IR은 원칙적으로 4비트로 구성되는데 표준안은 아래와같다.

 그외에 디바이스 업체에 따라 다른 상태를 넣어서 기능을 부여할수 있다.  이 기능들은 각 디바이스메뉴얼을 참조
	* JTAG의 IDCODE를 읽는법


	1. IR 레지스터에 IDCODE명령 패턴을 입력한다.
	2. IDCODE의 내용을 읽어온다.

"IR 레지스터에 IDCODE 명령 패턴을 입력한다."를 순서대로 하면
	1. TAPC상태를 초기화 한ㄷ.
	2. TAPC상태를 Shfit-IR상태로 한다.
	3. IDCODE 명령 패턴을 밀어 넣는다.
	4. TAPC상태를 Run-Test/Idle상태로 만든다.


	* JTAG강의 6탄


	* 이제 IDCODE 명령 패턴을 IR레지스터에 집어 넣는것까지 했으니.. IDCODE값을 얻는다.

2)IDCODE의 내용을 읽어온다.이것도 이전과 내용이 비슷하다. Shift-DR이라고 하는 우린 이상태를 이용한다. 그럼 이 DR이 바로IR레지스터에 선택된 바운더리 스캔셀 레지스터를 의미한다. 바운더리 스캔셀은 원래 핀에 연결된 놈을 말하는데구조상 ByPass레지스터나 ID레지스터 등도 유사하므로 이런 놈들을 통칭할때 DR을 사용.IDCODE의 내용을 읽어온다
	1. TAPC상태를 Run-Test/Idle 상태로 만든다.
	2. TAPC상태를 shift-DR상태로 한다.
	3. ID CODE패턴을 읽어온다.
	4. TAP상태를 Run-Test/Idle상태로 만든다..


	* 하기전에 ID CODE를 읽어올때 주의해야할것은 가장먼저 TDO로 나온놈이 LSB(비트 번호 0)이라는 것이다.

         즉 MSB(비트번호31)가 가장 나중에 나온다는 것을 기억한다..이렇게 하면 ID CODE값을 TDO에서 읽어서 얻을수 있다.  바운더리 셀의 내용을 넣고 가져오는 것도 거의 이와 같은 요령이다. ID CODE를 읽어오는 프로그램을 만들었다면 그 다음에 다른 일을 하는것은 그리 어렵지 않다
