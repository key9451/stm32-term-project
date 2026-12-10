# CubeMX 기본틀 만들기 전 참고문서 가이드

프로젝트 구성 요약 (2026-12-10 변경): 가변저항 10K(3.3V–GND, 와이퍼 → ADC, 타이머 트리거 1 kHz + DMA) · PWM 20 kHz(스피커 없이 AD2로 측정) · GPIO(샘플링 확인용 토글 핀, B1, LD2) · USART2 115200 로그(ST-LINK 가상 COM)

---

## 0. 권장 순서

- [x] **1단계** 보드 매뉴얼(UM1724)로 "이미 보드가 쓰고 있는 핀"과 "쓸 수 있는 핀" 확인
- [x] **2단계** 데이터시트(DS5319)로 각 기능이 나올 수 있는 핀 후보 고르기
- [x] **3단계** 가변저항 입력 조건 확인 (전압 범위, 출력 임피던스 vs R_AIN)
- [x] **4단계** 레퍼런스 매뉴얼(RM0008)로 클럭·타이머·ADC·DMA 계산
- [ ] **5단계** CubeMX에 입력
- [x] **6단계** 기존 `03_CubeMX_체크리스트.md`와 비교해서 차이 나는 부분 이유 설명해 보기

---

## 1. UM1724 — STM32 Nucleo-64 보드 사용자 매뉴얼

ST 홈페이지에서 "UM1724" 검색. 보드 번호(MB1136)와 리비전이 내 보드와 맞는지 먼저 확인.

| 찾을 것 | 볼 곳(장 이름) | 찾은 값 | 메모 |
|---|---|---|---|
| ST-LINK 가상 COM 포트에 연결된 USART와 그 TX/RX 핀 | Hardware layout and configuration → USART communication | PA2(D1)/PA3(D0) | |
| 그 핀들을 Arduino 헤더로 쓸 수 있는지 (솔더 브리지 기본 상태) | 같은 장 + Solder bridges 표 | 솔더브릿지 기본 상태는, SB62, SB63 --> OFF/ SB13, SB14 --> ON | 기본 솔더브릿지 변경 없이는 USART와 연결된 TX/RX 핀 사용 불가/보드가 공용이라 하드웨어 변경은 불가능 |
| 사용자 LED(LD2)가 연결된 핀 | LEDs | PA5(D13) | |
| 사용자 버튼(B1) 핀 | Push-buttons | PC13 | |
| 외부 클럭(HSE) 공급 방식: ST-LINK MCO / 크리스털 / 없음 중 내 보드 기본값 | OSC clock | ST_LINK MCO는 clock 입력으로 사용 | 보드에 붙어 있는 라벨에 "MB1136 C-02 (or higher)"이기에 가능. input clock에서 frequency 변경 불가능. 8MHZ로 고정, PD0-OSC_IN에 연결되어 있음 → CubeMX에서 HSE = **BYPASS Clock Source** |
| 32 kHz LSE 관련 핀 (쓰면 안 되는 핀인지) | OSC 32 kHz clock | "The board making MB1136 C-03 (or higher) corresponds to a board using a new LSE crystal(ABS25) or C26, C31, and C32 value update.", "MB1136 C-02 (or higher) corresponds to a board configured with an on board 32kHz oscillator." | 결론: PC14/PC15(OSC32_IN/OUT)는 32 kHz 발진기에 연결 → 일반 GPIO로 쓰지 않음, RTC 안 쓰므로 LSE 끔 |
| Arduino 헤더 핀 이름 ↔ MCU 핀 대응 | Extension connectors → Arduino 커넥터 표 | PA5/D13(6, CN5)/11(CN10), PC13/-/23(CN7), PD0/-/29(CN7), PA0/A0(1, CN8)/28(CN7), PA8/D7(8, CN9)/23(CN10), PB5/D4(5, CN9)/29(CN10) | pin name/arduino pin name(num)/ST morpho connector num |
| Morpho 헤더(CN7/CN10) 배치 | Extension connectors → ST morpho 커넥터 표 | | UM1724 참고(너무 많음) |
| 5V, 3.3V, GND 핀 위치와 5V 핀에서 끌어쓸 수 있는 전류 | Power supply and power selection | +5V/18(CN7 even), +3.3V/16(CN7, even), GND/9(CN10, odd), GND/19(CN7, odd), GND/(8, 20, 22)(CN7, even) ※ CN7-18은 +5V, GND/20(CN10, even) | |

- [x] 결론: 보드가 이미 점유한 핀 목록 → PA2/PA3(USART2 ↔ ST-LINK VCP), PA5(LD2), PC13(B1), PD0/PD1(OSC_IN/OUT, ST-LINK MCO 8 MHz → HSE는 BYPASS), PC14/PC15(32 kHz LSE), PA13/PA14(SWDIO/SWCLK, ST-LINK 디버깅·업로드)
  - 가변저항 전원: +3.3V(CN7-16) – GND(CN7-19 또는 20). 5V 금지(ADC 핀은 FT 아님)

---

## 2. DS5319 — STM32F103x8 / STM32F103xB 데이터시트

ST 홈페이지 제품 페이지(STM32F103RB) → Documentation → Datasheet.
**내 칩은 LQFP64 패키지**라는 점을 기억하고 표에서 해당 열만 봐.

| 찾을 것 | 볼 곳(장 이름) | 찾은 값 | 메모 |
|---|---|---|---|
| ADC 입력 채널(ADC12_INx)이 나오는 핀 후보 | Pinouts and pin descriptions → pin definitions 표의 Alternate functions 열 | ~~PC0(ADC12_IN10), PC1(ADC12_IN11), PC2(ADC12_IN12), PC3(ADC12_IN13)~~, PA0(ADC12_IN0), PA1(ADC12_IN1), ~~PA2(ADC12_IN2), PA3(ADC12_IN3)~~, PA4(ADC12_IN4), ~~PA5(ADC12_IN5)~~, PA6(ADC12_IN6), PA7(ADC12_IN7), ~~PC4(ADC12_IN14), PC5(ADC12_IN15)~~, PB0(ADC12_IN8), PB1(ADC12_IN9) | 전부 FT 아님. PA2/PA3(USART2)·PA5(LD2)는 보드 점유라 제외 |
| PWM용 타이머 채널(TIMx_CHy)이 나오는 핀 후보 (기본 / Remap 각각) | 같은 표의 Default / Remap 열 | ~~PA0(TIM2_CH1_ETR/-)~~, PA1(TIM2_CH2/-), PA2(TIM2_CH3/-), PA3(TIM2_CH4/-), PA6(TIM3_CH1/TIM1_BKIN), PA7(TIM3_CH2/TIM1_CH1N), PB0(TIM3_CH3/TIM1_CH2N), PB1(TIM3_CH4/TIM1_CH3N), ~~PB10(-/TIM2_CH3), PB11(-/TIM2_CH4)~~, ~~PB12(TIM1_BKIN/-), PB13(TIM1_CH1N/-), PB14(TIM1_CH2N/-), PB15(TIM1_CH3N/-)~~, ~~PC6(-/TIM3_CH1), PC7(-/TIM3_CH2), PC8(-/TIM3_CH3), PC9(-/TIM3_CH4)~~, PA8(TIM1_CH1/-), PA9(TIM1_CH2/-), PA10(TIM1_CH3/-), PA11(TIM1_CH4/-), ~~PA12(TIM1_ETR/-)~~, ~~JTDI(-/TIM2_CH1_ETR)~~, ~~PD2(TIM3_ETR/-)~~, ~~JTDO(-/TIM2_CH2), JNTRST(-/TIM3_CH1), PB5(-/TIM3_CH2)~~, PB6(TIM4_CH1/-), PB7(TIM4_CH2/-), PB8(TIM4_CH3/-), PB9(TIM4_CH4/-) | pin name(Default/Remap). PB10/PB11은 C8에도 있지만 TIM2 Remap 필요해서 제외 |
| USART2 TX/RX 기본 핀 | 같은 표 | PA2(USART2_TX/-), PA3(USART2_RX/-) | UM1724 결과와 일치하는지. 일치함 |
| 각 후보 핀이 **FT(5V 허용)** 인지 | 같은 표의 I/O structure 열 + 표 아래 약어 설명 | ADC 핀은 전부 FT 아님 | ADC 핀은 FT인지 아닌지 꼭 확인 |
| ADC 입력 전압 범위(VREF−~VREF+) | Electrical characteristics → 12-bit ADC characteristics | V_DDA(2.4V/3.6V/Power supply), V_REF+(2.4V/V_DDAV/Positive reference voltage), **V_AIN = 0 ~ V_REF+** (LQFP64는 VREF+가 내부에서 VDDA에 연결 → 실제 0~3.3V) | Symbol(min/max/Parameter) |
| ADC 외부 입력 임피던스 최대값(R_AIN) 조건 | 같은 절 | R_AIN,max(External input impedence) = 50kOhm | 분압 저항 크기 정할 때 필요. 단, R_AIN 값은 T_s(Cycles), t_s(us)에 따라 달라짐(선형 증가, −R_ADC 항 때문에 정비례는 아님), R_AIN < T_s/(f_ADC*C_ADC*ln(2^(N+2)))-R_ADC. T_s = 55.5, f_ADC = 14MHz, t_s = 3.96us일 때, 최대. |
| ADC 클럭 최대 주파수(f_ADC) | 같은 절 | 14MHz | RM0008 값과 비교. p.215 11.1 ADC introduction "The ADC input clock is generated from the PCLK2 clock divided by a prescaler and it must not exceed 14 MHz" |

- [x] 결론: ADC 핀 = PA0 / PWM 핀 = PA8 (타이머 TIM1 채널 CH1) / 샘플링 토글 핀 = PB5

| 기능 | 핀 | Arduino / Morpho | 이유 |
|---|---|---|---|
| ADC(가변저항) | PA0 = ADC12_IN0 | A0 / CN7-28 | C8에도 있음, 보드 미사용. FT 아님 → 입력 0~3.3V |
| PWM 20 kHz | PA8 = TIM1_CH1 (기본, Remap 없음) | D7 / CN10-23 | C8에도 있음. TIM1은 APB2라 72 MHz 그대로. 고급 타이머라 MOE 필요 |
| USART2 | PA2 / PA3 | ST-LINK VCP | 보드가 PC와 이미 연결 |
| 샘플링 토글 GPIO | PB5 (출력) | D4 / CN10-29 | C8에도 있음, 다른 기능과 안 겹침. AD2로 1 kHz 주기 측정 |
| ADC 트리거 | TIM3 TRGO (내부) | 핀 없음 | PWM용 TIM1과 분리 → 1 kHz / 20 kHz 독립 설정 |

- 모든 핀이 RB·C8 양쪽에 있음 → Proteus도 같은 매핑. (Proteus에서 HSE bypass 동작은 확인 필요)

---

## 3. 가변저항(ADC 입력)

- [x] 가변저항 양 끝을 연결할 전원 핀과 GND 핀 (1장 표 참고) — 찾은 값: +3.3V(CN7-16), GND(CN7-19), 와이퍼 → PA0(A0). 5V 금지
- [x] 와이퍼 전압 범위가 ADC 입력 범위(2장) 안에 드는지 — 결과: 0~3.3V로 V_AIN 범위와 일치 (ADC 값 0~4095)
- [x] 와이퍼 쪽에서 본 출력 임피던스(테브난 저항) 최대값과 그때 와이퍼 위치 — 계산값: x(10k−x)/10k → 정중앙(x = 5k)에서 최대 2.5 kΩ
- [x] → 이걸 보고 정할 것: R_AIN 조건(2장)을 만족하는 최소 샘플링 시간 = 7.5 cycles (f_ADC 12 MHz, C_ADC 8 pF, R_ADC 1 kΩ 가정 시 허용 ≈ 7.0 kΩ). 여유를 두고 **55.5 cycles** 사용(허용 ≈ 58 kΩ)

---

## 4. RM0008 — STM32F101/102/103/105/107 레퍼런스 매뉴얼

가장 두꺼운 문서. 필요한 장만 골라 읽어. 제목에 "STM32F101xx, STM32F102xx, STM32F103xx, STM32F105xx and STM32F107xx"가 붙은 문서야.

### 4-1. Reset and clock control (RCC)
- [x] 클럭 트리 그림에서 SYSCLK → AHB → APB1 / APB2로 나뉘는 경로 따라가기
- [X] 내가 쓸 타이머가 APB1 쪽인지 APB2 쪽인지 — 찾은 값: APB1(TIM2,3,4,5,6,7,12,13,14), APB2(TIM1,8,9,10,11)
- [x] **APB 프리스케일러가 1이 아닐 때 타이머 클럭이 어떻게 되는지** (클럭 트리 그림의 ×2 표시 근처) — 찾은 값: APB 프리스케일러가 1이면 TIMxCLK = PCLKx, 1이 아니면 **TIMxCLK = PCLKx × 2** (APB1 36 MHz → TIM2~4는 72 MHz)
- [x] ADC 클럭은 어디서 오고 프리스케일러 선택지는 무엇인지 — 찾은 값: ADC1,2,3 클럭은 SYSCLK → AHB → APB2 → ADC 순임
- [x] ADC 클럭 최대값 — 찾은 값: **최대 14 MHz** (프리스케일러 /2, 4, 6, 8 중 72 MHz에서는 /6 = 12 MHz가 허용 범위 안 최댓값)
- [x] HSI를 PLL에 넣을 때 앞에 붙는 분주 — 찾은 값: 8MHz HSI RC인데, /2한 뒤에, PLLSRC MUX를 지나, PLLMUL에서 ...x16, x2, x3, x4 PLL 옵션이 있음. 
- [x] → 결정: SYSCLK = 72MHz(HSE 8MHz bypass → PLLx9), AHB /1 = 72 MHz, APB1 /2 = 36 MHz(USART2), APB2 /1 = 72 MHz(TIM1, ADC1), TIM 클럭 = TIM1·TIM3 모두 72 MHz, ADC 클럭 = 72/6 = 12 MHz, Flash latency 2

### 4-2. Analog-to-digital converter (ADC)
- [x] 정규(regular) 그룹 **외부 트리거 이벤트 목록 표** (어떤 타이머의 어떤 신호가 ADC를 깨울 수 있는지) — 내가 쓸 트리거: **TIM3_TRGO** (목록: TIM1_CC1/2/3, TIM2_CC2, TIM3_TRGO, TIM4_CC4, EXTI11, SWSTART)
- [x] 외부 트리거를 켜는 비트 이름(EXTTRIG / EXTSEL) — 찾은 값: ADC_CR2의 EXTTRIG = 1, EXTSEL[2:0] = 100(TIM3_TRGO)
- [x] 샘플링 시간 선택지 목록 — 찾은 값: 1.5 / 7.5 / 13.5 / 28.5 / 41.5 / 55.5 / 71.5 / 239.5 cycles
- [x] 총 변환 시간 공식 (T_conv = 샘플링 시간 + ? 사이클) — 공식: T_conv = 샘플링 시간 + 12.5 cycles
- [x] 내 설정에서 변환 1회 시간이 1 ms보다 충분히 짧은지 — 계산값: (55.5 + 12.5) / 12 MHz = 68 / 12 MHz ≈ 5.67 µs ≪ 1 ms
- [x] DMA를 지원하는 ADC가 어느 것인지 (ADC1 / ADC2 차이) — 찾은 값: ADC1만 DMA 요청 있음(ADC2는 없음) → ADC1 사용
- [x] 캘리브레이션 절차 — 메모: ADC를 켠 뒤 변환 시작 전에 `HAL_ADCEx_Calibration_Start(&hadc1)` 1회 (인자 개수는 F1 HAL 헤더에서 확인 필요)

### 4-3. General-purpose timers (TIM2 to TIM5) / 필요하면 Advanced-control timers (TIM1 and TIM8)
- [x] 카운터 주기 = f(타이머 클럭, PSC, ARR) 관계식 — 공식: f = f_TIM / ((PSC+1)(ARR+1))
- [x] PWM 모드 1 / 모드 2 차이 — 메모: 모드 1은 CNT < CCR이면 High(업카운트), 모드 2는 반대. 모드 1 사용
- [x] 듀티비 = f(CCR, ARR) 관계식 — 공식: Duty = CCR / (ARR+1)
- [x] ARR이 작을수록 해상도가 어떻게 바뀌는지 → 20 kHz에서 PWM 단계 수 — 계산값: ARR 작을수록 해상도 감소. PSC 0, ARR 3599 → 3600단계(약 11.8비트)
- [x] 프리로드(ARPE, OCxPE)를 켜야 하는 이유 — 메모: 주기 중간에 CCR/ARR을 바꿔도 다음 Update 때 반영 → 글리치(짧게 튀는 펄스) 방지
- [x] **TRGO 출력 선택(MMS 비트)** 중 ADC 트리거로 쓸 항목 — 찾은 값: MMS = 010 (Update event)
- [x] (TIM1을 고르면) 출력을 실제로 내보내려면 추가로 켜야 하는 비트(MOE) — 메모: TIM1_BDTR의 MOE = 1이어야 출력. HAL_TIM_PWM_Start가 켜 줌(HAL 소스에서 확인 필요)
- [x] → 결정: ADC 트리거용 타이머 = TIM3 (PSC 71, ARR 999 → 72 MHz / (72×1000) = 1 kHz) / PWM용 타이머 = TIM1 CH1 (PSC 0, ARR 3599 → 72 MHz / 3600 = 20 kHz), CCR = ADC평균 × 3600 / 4096

### 4-4. Direct memory access controller (DMA)
- [x] **DMA1 요청 매핑 표**(채널별로 어떤 주변장치 요청이 묶여 있는지) 찾기
- [x] ADC1 요청이 들어가는 채널 — 찾은 값: DMA1 Channel 1
- [x] 순환(Circular) 모드 / 일반(Normal) 모드 차이 → ADC는 어느 쪽 — 결정: Circular (버퍼 끝나면 자동으로 처음부터. Normal은 한 번 채우고 멈춤)
- [x] 데이터 폭(byte / half-word / word) 설정: 메모리 쪽과 주변장치 쪽 — 결정: 둘 다 Half-word(12비트 결과가 16비트 DR에 들어감), 메모리 주소 증가, 버퍼 uint16_t[100]
- [x] Half-transfer / Transfer-complete 인터럽트 의미 — 메모: HT = 앞 절반(50개) 채움, TC = 뒤 절반 채움 → 50 ms마다 채워진 절반을 평균(더블 버퍼링) → CCR 갱신·로그

### 4-5. Interrupts and events (EXTI) + General-purpose and alternate-function I/Os (GPIO/AFIO)
- [x] GPIO 핀 번호 ↔ EXTI 라인 번호 규칙 — 찾은 값: Px_n → EXTI 라인 n (포트 무관)
- [x] 같은 번호의 다른 포트 핀(예: PA_n, PB_n)을 동시에 EXTI로 못 쓰는 이유 (AFIO_EXTICR) — 메모: EXTICR이 라인마다 포트를 하나만 선택하기 때문
- [x] EXTI 라인별 인터럽트 벡터가 어떻게 묶여 있는지 (단독 / 공유) — 찾은 값: EXTI0~4 단독, EXTI9_5 공유, EXTI15_10 공유
- [x] 버튼(B1, PC13)이 쓰는 EXTI 라인 번호와 그 인터럽트 벡터 — 찾은 값: EXTI13 → EXTI15_10_IRQn, 하강 엣지(누르면 Low, 보드 회로로 확인 필요)
- [x] 타이머 핀 Remap(부분/전체) 표 — 내 PWM 핀이 Remap이 필요한지: 불필요 (PA8은 TIM1_CH1 기본 핀)

### 4-6. Universal synchronous asynchronous receiver transmitter (USART)
- [x] 보레이트 계산식(USARTDIV, 정수부·소수부) — 공식: USARTDIV = f_PCLK / (16 × baud), BRR = Mantissa(정수부) << 4 | Fraction(소수부 × 16)
- [x] USART2가 붙은 버스(APB1/APB2)와 그 클럭 — 찾은 값: APB1, 36 MHz
- [x] 115200 bps에서 실제 보레이트와 오차율 — 계산값: 36 MHz / (16 × 115200) = 19.53125 → Mantissa 19, Fraction 8 → BRR 0x138 → 115384.6 bps, 오차 +0.16%

---

## 5. 도구 문서 (막힐 때만)

| 문서 | 언제 보나 | 볼 곳 |
|---|---|---|
| **UM1718** STM32CubeMX 사용자 매뉴얼 | 화면에서 설정 위치를 못 찾을 때, 코드 생성 옵션(USER CODE 영역 유지 등) | Pinout & Configuration / Clock Configuration / Project Manager 관련 장 |
| **UM1850** STM32F1 HAL·LL 드라이버 설명서 | `HAL_ADC_Start_DMA`, `HAL_TIM_PWM_Start_DMA`, `HAL_UART_Transmit` 같은 함수 인자·콜백 이해 | 각 드라이버(ADC / TIM / DMA / UART / GPIO) 장의 "How to use this driver" 절 |
| PM0056 Cortex-M3 프로그래밍 매뉴얼 (선택) | NVIC 우선순위 의미가 궁금할 때 | Nested vectored interrupt controller 장 |
| STM32F103xB 에라타 시트 (선택) | 설명대로 했는데 이상하게 동작할 때 | 해당 주변장치 항목 |

---

## 6. 최종 정리표 (CubeMX 입력 직전에 채우기)

| 기능 | 주변장치·채널 | 핀 | 핵심 설정값 | 근거 문서·장 |
|---|---|---|---|---|
| 시스템 클럭 | RCC, HSE bypass → PLL ×9 | — | SYSCLK 72 MHz, APB1 36 MHz, APB2 72 MHz, Flash latency 2 | UM1724 OSC clock, RM0008 RCC |
| 가변저항 ADC | ADC1 IN0 | PA0 (A0) | /6 = 12 MHz, 55.5 cycles, 12비트 오른쪽 정렬 | DS5319 pin definitions·ADC characteristics, RM0008 ADC |
| ADC 1 kHz 트리거 | TIM3 TRGO (Update) | — | PSC 71, ARR 999, MMS = Update | RM0008 ADC 외부 트리거 표, TIM2~5 |
| ADC DMA | DMA1 Channel 1 | — | Circular, Half-word/Half-word, 버퍼 100, HT/TC 인터럽트 | RM0008 DMA 요청 매핑 표 |
| PWM 20 kHz | TIM1 CH1, PWM 모드 1 | PA8 (D7) | PSC 0, ARR 3599, ARPE·OC1PE on, MOE | RM0008 TIM1, DS5319 |
| 샘플링 토글 GPIO | GPIO 출력 (TIM3 Update 인터럽트에서 토글) | PB5 (D4) | Push-pull, AD2에서 2 ms 주기 구형파 | 과제 PDF 측정표 |
| B1 버튼 / LD2 | EXTI13 하강 엣지 / GPIO 출력 | PC13 / PA5 | EXTI15_10_IRQn | UM1724, RM0008 EXTI |
| USART2 로그 | USART2 비동기 | PA2 / PA3 | 115200 8N1, BRR 0x138 (+0.16%) | UM1724 USART, RM0008 USART |

- [x] 위 표를 `03_CubeMX_체크리스트.md`와 비교 → 다른 부분과 그 이유: 클럭·TIM3·TIM1·ADC 프리스케일러·샘플링 시간·DMA1 Ch1은 동일. ADC는 IN0 한 채널만(IN1 RC 피드백 제거, Scan 끔), USART2 TX DMA와 IWDG는 선택 사항으로 뺌(후보 2종은 ADC DMA + GPIO로 충족), 테스트 핀은 PB5만(PA10 TP_WDG 불필요)
