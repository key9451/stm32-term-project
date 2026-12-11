# 주변장치별 코드 설명

`firmware/Core/Src/main.c`의 USER CODE 블록에 넣은 코드를 주변장치 단위로 설명한다. 보고서 4장(개발 과정)에 옮겨 쓸 수 있도록 각 섹션마다 코드, 줄별 설명, HAL 함수, 계산, AD2 확인 항목, 커밋 메시지를 정리했다.

## 0. 공통 전제 (CubeMX 생성 코드 기준)

| 항목 | 값 | 근거 (`main.c` / `main.h`) |
|---|---|---|
| 클럭 | HSE 8 MHz (BYPASS) × PLL 9 = SYSCLK 72 MHz, APB1 36 MHz, APB2 72 MHz | `SystemClock_Config()` |
| ADC 클럭 | PCLK2 72 MHz / 6 = 12 MHz | `RCC_ADCPCLK2_DIV6` |
| 핸들 | `hadc1`, `hdma_adc1`, `htim1`, `htim3`, `huart2` | 전역 변수 선언부 |
| 라벨 | `B1`(PC13), `LD2`(PA5), `SAMPLE_TP`(PB5) | `main.h` |
| 인터럽트 우선순위 | DMA1_Ch1 = 0, EXTI15_10 = 0, SysTick = 15 | `MX_DMA_Init`, `MX_GPIO_Init`, `TICK_INT_PRIORITY` |

전체 흐름:

```
TIM3 (1 kHz, TRGO=Update) ─트리거→ ADC1 CH0 (PA0) ─DMA1 Ch1 순환→ adc_buf[2]
   → Half/Full 콜백마다 on_sample(): PB5 토글 + 누적
   → 100개마다 평균(avg) → while(1)에서 TIM1 CH1 (PA8) CCR 갱신 + USART2 로그
B1 (PC13 EXTI 하강엣지) → PWM ON/OFF 전환 + LD2 토글
```

---

## 1. UART: USART2 115200 8N1 부팅 메시지

### 코드

```c
/* USER CODE BEGIN Includes */
#include <stdio.h>
/* USER CODE END Includes */

/* USER CODE BEGIN 2 */
char msg[64];
int n = snprintf(msg, sizeof msg, "boot: ADC1k PWM20k UART115200\r\n");
HAL_UART_Transmit(&huart2, (uint8_t*)msg, n, 100);
/* USER CODE END 2 */
```

### 줄별 설명

| 줄 | 설명 |
|---|---|
| `#include <stdio.h>` | `snprintf`를 쓰기 위해 포함한다. |
| `char msg[64];` | 송신할 문자열 버퍼. `main()` 안에 선언해서 while 루프에서도 재사용한다. |
| `snprintf(...)` | 버퍼 크기를 넘지 않게 문자열을 만들고, 실제 길이를 `n`에 돌려준다. |
| `HAL_UART_Transmit(...)` | 폴링 방식으로 `n` 바이트를 보낸다. 끝날 때까지 블로킹된다. |

### HAL 함수

| 함수 | 인자 | 의미 |
|---|---|---|
| `HAL_UART_Transmit(&huart2, buf, len, timeout)` | `&huart2`, `(uint8_t*)msg`, `n`, `100` | USART2로 `n`바이트 송신, 100 ms 안에 못 끝내면 `HAL_TIMEOUT` 반환 |

### 계산

- 보드레이트 분주
  - 식: USARTDIV = f_PCLK1 / (16 × Baud)
  - 대입: 36,000,000 / (16 × 115,200)
  - 결과: 19.53 → 정수부 19, 소수부 0.53 × 16 ≈ 8 → USARTDIV = 19.5
  - 레지스터: `USART2->BRR = 0x138` (HAL이 `HAL_UART_Init`에서 계산), 실제 보드레이트 = 36 MHz / (16 × 19.5) = 115,385 bps, 오차 +0.16 %
  - *BRR 값은 HAL 계산식 기준 추정치라서 디버거로 `USART2->BRR`을 읽어 확인할 것.*
- 한 줄 송신 시간: 부팅 메시지 31바이트 × 10비트(8N1) / 115,200 ≈ 2.7 ms

### AD2 확인

- PA2(TX)는 모르포 CN10-35에서 프로브한다 (UM1724에서 핀 번호 재확인). AD2 GND는 Nucleo GND와 묶는다.
- Logic/Protocol 툴에서 UART 115200, 8N1로 디코드해 `boot:` 문자열이 보이는지 확인한다.
- 1비트 폭 ≈ 8.68 µs인지 커서로 잰다.
- 참고: Nucleo에서 PA2/PA3은 ST-LINK 가상 COM 포트에 연결돼 있어서 PC 터미널(115200)로도 같은 내용이 보인다.

### 커밋

```
git add firmware/Core/Src/main.c
git commit -m "[UART] USART2 115200 부팅 메시지 출력"
```

---

## 2. PWM: TIM1 CH1 (PA8) 20 kHz

### 코드

```c
/* USER CODE BEGIN 2 */   (UART 코드 앞에 추가)
HAL_TIM_PWM_Start(&htim1, TIM_CHANNEL_1);   // PA8 20 kHz
/* USER CODE END 2 */
```

### 줄별 설명

`MX_TIM1_Init()`은 타이머 설정만 하고 카운터와 출력은 켜지 않는다. `HAL_TIM_PWM_Start`가 CH1 출력(CC1E)을 켜고, TIM1은 고급 타이머라 메인 출력(MOE)도 같이 켠 뒤 카운터를 시작한다. 초기 Pulse가 1800이라 이 단계에서는 듀티 50 %가 나와야 한다.

### HAL 함수

| 함수 | 인자 | 의미 |
|---|---|---|
| `HAL_TIM_PWM_Start(&htim1, TIM_CHANNEL_1)` | TIM1 핸들, 채널 1 | CC1E·MOE 설정, CEN=1로 PWM 출력 시작 |

### 계산

- PWM 주파수
  - 식: f_PWM = f_TIM1 / ((PSC + 1) × (ARR + 1))
  - 대입: 72,000,000 / ((0 + 1) × (3599 + 1))
  - 결과: 20,000 Hz (주기 50 µs)
  - 레지스터: `TIM1->PSC = 0`, `TIM1->ARR = 3599`
- 초기 듀티
  - 식: Duty = CCR1 / (ARR + 1)
  - 대입: 1800 / 3600
  - 결과: 50 % (High 25 µs)
  - 레지스터: `TIM1->CCR1 = 1800`, 모드 PWM1, 극성 High
- 분해능: 1/3600 ≈ 0.028 % (약 11.8비트)

### AD2 확인

- Scope로 PA8을 본다 (시간축 10 µs/div, 전압축 1 V/div). 주파수 20 kHz, 듀티 50 %, High ≈ 3.3 V인지 Measure로 확인한다.

### 커밋

```
git commit -am "[PWM] TIM1 CH1 PA8 20kHz PWM 출력"
```

---

## 3. ADC + DMA: TIM3 트리거 1 kHz 샘플링, PB5 샘플 표시

### 코드

```c
/* USER CODE BEGIN PV */
#define ADC_BUF_LEN 2        // half/full 콜백이 1 ms마다 오도록 2칸
#define AVG_N       100      // 100 샘플 = 100 ms 평균
volatile uint16_t adc_buf[ADC_BUF_LEN];
volatile uint32_t acc = 0, cnt = 0;
volatile uint16_t avg = 0;
volatile uint8_t  avg_ready = 0;
/* USER CODE END PV */

/* USER CODE BEGIN 2 */   (PWM 시작 앞에 추가)
HAL_ADCEx_Calibration_Start(&hadc1);
HAL_ADC_Start_DMA(&hadc1, (uint32_t*)adc_buf, ADC_BUF_LEN);
HAL_TIM_Base_Start(&htim3);                 // TRGO → ADC 트리거
/* USER CODE END 2 */

/* USER CODE BEGIN 4 */
static void on_sample(uint16_t v) {
  HAL_GPIO_TogglePin(SAMPLE_TP_GPIO_Port, SAMPLE_TP_Pin); // 엣지 1개 = 샘플 1개
  acc += v;
  if (++cnt >= AVG_N) { avg = acc / AVG_N; acc = 0; cnt = 0; avg_ready = 1; }
}
void HAL_ADC_ConvHalfCpltCallback(ADC_HandleTypeDef *h) { if (h == &hadc1) on_sample(adc_buf[0]); }
void HAL_ADC_ConvCpltCallback(ADC_HandleTypeDef *h)     { if (h == &hadc1) on_sample(adc_buf[1]); }
/* USER CODE END 4 */
```

### 줄별 설명

| 줄 | 설명 |
|---|---|
| `ADC_BUF_LEN 2` | DMA는 버퍼 절반(1칸)이 차면 Half, 전부(2칸) 차면 Full 인터럽트를 낸다. 2칸이면 샘플 하나마다 콜백 하나가 와서 매 샘플을 1 ms마다 처리할 수 있다. |
| `AVG_N 100` | 100개 × 1 ms = 100 ms 이동 없는 블록 평균. 가변저항 노이즈를 줄이고 로그 주기(10 Hz)를 정한다. |
| `volatile` | ISR(콜백)과 main이 같이 쓰는 변수라서 컴파일러가 레지스터에 캐시하지 않도록 한다. `adc_buf`는 DMA가 CPU 몰래 쓰는 메모리라서 필요하다. |
| `HAL_ADCEx_Calibration_Start` | ADC 내부 오프셋 보정. ADC 시작 전에 한 번 한다. |
| `HAL_ADC_Start_DMA` | ADC를 외부 트리거 대기 상태로 켜고, DMA1 Ch1을 ADC1->DR → `adc_buf` 방향으로 2개 단위 순환 전송하게 설정한다. |
| `HAL_TIM_Base_Start(&htim3)` | TIM3 카운터 시작. 인터럽트는 쓰지 않고 Update 이벤트를 TRGO로만 내보낸다. ADC보다 늦게 시작해야 첫 트리거를 놓치지 않는다. |
| `on_sample()` | 샘플마다 PB5를 토글해 샘플링 시점을 핀으로 보이게 하고, 값을 누적한다. 100개가 차면 평균을 내고 `avg_ready` 플래그를 세운다. |
| Half/Full 콜백 | Half는 `adc_buf[0]`, Full은 `adc_buf[1]`이 막 채워진 시점이다. `h == &hadc1` 검사로 다른 ADC 콜백과 구분한다. |

무거운 작업(UART, 나눗셈 출력)은 콜백에서 하지 않고 플래그만 세운 뒤 main 루프에서 처리한다. ISR이 짧아야 1 ms 주기를 놓치지 않는다.

### HAL 함수

| 함수 | 인자 | 의미 |
|---|---|---|
| `HAL_ADCEx_Calibration_Start(&hadc1)` | ADC 핸들 하나 (F1 버전은 인자 1개, 리포의 `stm32f1xx_hal_adc_ex.h` 646행에서 확인) | 셀프 캘리브레이션 |
| `HAL_ADC_Start_DMA(&hadc1, buf, len)` | 핸들, 버퍼 주소(`uint32_t*`로 캐스팅), 전송 개수 2 | ADC+DMA 시작, 외부 트리거 사용 |
| `HAL_TIM_Base_Start(&htim3)` | TIM3 핸들 | 카운터만 시작(인터럽트 없음) |
| `HAL_GPIO_TogglePin(port, pin)` | `SAMPLE_TP_GPIO_Port`, `SAMPLE_TP_Pin` | PB5 출력 반전 |
| `HAL_ADC_ConvHalfCpltCallback` / `HAL_ADC_ConvCpltCallback` | ADC 핸들 | HAL의 weak 함수를 재정의. DMA1_Channel1_IRQHandler → `HAL_DMA_IRQHandler` → 여기로 호출됨 |

CubeMX 설정(생성 코드에서 확인): `ExternalTrigConv = ADC_EXTERNALTRIGCONV_T3_TRGO`, `ContinuousConvMode = DISABLE`, `ScanConvMode = DISABLE`, 채널 0, 샘플링 55.5 cycles, DMA `DMA_CIRCULAR`, Half-word ↔ Half-word, 메모리 증가.

### 계산

- 샘플링 주파수 (TIM3)
  - 식: f_TRGO = f_TIM3 / ((PSC + 1) × (ARR + 1))
  - 대입: f_TIM3 = APB1 36 MHz × 2 = 72 MHz (APB1 분주가 1이 아니면 타이머 클럭은 2배) → 72,000,000 / ((71 + 1) × (999 + 1))
  - 결과: 1,000 Hz (1 ms)
  - 레지스터: `TIM3->PSC = 71`, `TIM3->ARR = 999`, `TIM3->CR2.MMS = 010`(Update → TRGO)
- ADC 변환 시간
  - 식: T_conv = (샘플링 사이클 + 12.5) / f_ADC
  - 대입: (55.5 + 12.5) / 12 MHz
  - 결과: 68 / 12 MHz ≈ 5.67 µs (1 ms 주기의 0.6 %, 충분히 여유)
  - 레지스터: `RCC_CFGR.ADCPRE = /6`, `ADC1->SMPR2.SMP0 = 101`(55.5 cycles)
- 전압 변환
  - 식: V = ADC × 3.3 / 4095
  - 대입 예: 2048 × 3.3 / 4095
  - 결과: ≈ 1.65 V (분해능 3.3 / 4095 ≈ 0.81 mV)
- PB5 파형
  - 식: f_PB5 = f_sample / 2 (샘플마다 한 번 토글, 두 번 토글이 한 주기)
  - 대입: 1000 / 2
  - 결과: 500 Hz 구형파, High·Low 각 1 ms

### AD2 확인

- Scope CH1을 PB5에 연결 (시간축 1 ms/div, 1 V/div). 500 Hz, 듀티 50 %, 엣지 간격 1 ms인지 측정한다. 이것이 "ADC 1 kHz 샘플링" 요구사항의 증거다.
- 필요하면 CH2를 PA0에 걸어서 입력 전압과 샘플 시점을 같이 본다.
- **주의:** ADC 입력은 0–3.3 V 범위만. 가변저항 양 끝은 3.3 V와 GND(5 V 금지), 와이퍼를 PA0에. AD2 파형발생기로 입력을 줄 때도 오프셋·진폭을 0–3.3 V 안으로 맞춘다. AD2 GND는 Nucleo GND와 반드시 묶는다.

### 커밋

```
git commit -am "[ADC] TIM3 TRGO 1kHz 트리거 ADC1 DMA 순환 및 PB5 샘플 표시"
```

---

## 4. 통합: ADC 평균으로 PWM 듀티 제어 + UART 로그

### 코드

```c
/* USER CODE BEGIN PV */   (추가)
volatile uint8_t  pwm_on = 1;
/* USER CODE END PV */

/* USER CODE BEGIN 3 */   (while(1) 안)
if (avg_ready) {
  avg_ready = 0;
  uint32_t ccr = pwm_on ? (uint32_t)avg * 3599u / 4095u : 0;
  __HAL_TIM_SET_COMPARE(&htim1, TIM_CHANNEL_1, ccr);
  uint32_t mv = (uint32_t)avg * 3300u / 4095u;
  n = snprintf(msg, sizeof msg, "adc=%4u  %4lumV  duty=%3lu%%  pwm=%s\r\n",
               avg, mv, ccr * 100u / 3600u, pwm_on ? "ON" : "OFF");
  HAL_UART_Transmit(&huart2, (uint8_t*)msg, n, 100);
}
/* USER CODE END 3 */
```

### 줄별 설명

| 줄 | 설명 |
|---|---|
| `if (avg_ready)` | 콜백이 평균을 다 만들었을 때만(100 ms마다) 처리한다. |
| `avg_ready = 0` | 플래그를 먼저 내려서 다음 평균을 놓치지 않게 한다. |
| `ccr = avg × 3599 / 4095` | ADC 0–4095를 CCR 0–3599로 선형 변환. `pwm_on`이 0이면 CCR 0(출력 Low 고정). |
| `__HAL_TIM_SET_COMPARE` | `TIM1->CCR1`에 바로 쓰는 매크로. 타이머를 멈추지 않고 듀티만 바꾼다. |
| `mv = avg × 3300 / 4095` | 정수 연산으로 mV 계산(부동소수점 printf 불필요). `uint32_t`로 먼저 캐스팅해서 곱셈 오버플로를 막는다(4095 × 3600 < 2³²). |
| `snprintf` 서식 | `%4u`는 `uint16_t`(int로 승격), `%lu`는 `uint32_t`(arm-none-eabi에서 `unsigned long`). |
| `HAL_UART_Transmit` | 한 줄(약 45바이트)을 블로킹 송신. |

`msg`, `n`은 USER CODE 2에서 선언한 것을 재사용한다(같은 `main()` 스코프).

### HAL 함수/매크로

| 이름 | 인자 | 의미 |
|---|---|---|
| `__HAL_TIM_SET_COMPARE(&htim1, TIM_CHANNEL_1, ccr)` | 핸들, 채널, 비교값 | CCR1 레지스터 갱신 |
| `HAL_UART_Transmit` | 1장과 같음 | 로그 송신 |

### 계산

- 듀티 매핑
  - 식: CCR = ADC × 3599 / 4095, Duty = CCR / (ARR + 1)
  - 대입 예: ADC = 2048 → CCR = 2048 × 3599 / 4095 = 1799 → 1799 / 3600
  - 결과: ≈ 50.0 % (ADC 0 → 0 %, ADC 4095 → CCR 3599 → 99.97 %)
  - 레지스터: `TIM1->CCR1 = 1799`
- UART 부하
  - 식: T_tx = 바이트 수 × 10 / Baud
  - 대입: 45 × 10 / 115,200
  - 결과: ≈ 3.9 ms (100 ms 주기의 약 4 %). 블로킹이어도 ADC는 DMA·인터럽트로 돌기 때문에 샘플을 놓치지 않는다.

### AD2 확인

- Scope로 PA8을 보면서 가변저항을 돌린다. 주파수는 20 kHz로 고정되고 듀티만 0 %에서 약 100 %까지 바뀌는지 확인한다.
- 동시에 Protocol 툴로 PA2를 디코드해서 로그의 `duty=` 값과 Scope 측정 듀티가 맞는지 비교한다(결과 6장에 표로 쓰기 좋음).
- PA0 전압을 AD2 Voltmeter로 재서 로그의 `mV` 값과 비교한다.

### 커밋

```
git commit -am "[Integration] ADC 평균으로 PWM 듀티 제어 및 UART 로그"
```

---

## 5. GPIO: B1 EXTI로 PWM ON/OFF, LD2 표시

### 코드

```c
/* USER CODE BEGIN PV */   (추가)
volatile uint32_t last_btn = 0;
/* USER CODE END PV */

/* USER CODE BEGIN 2 */   (추가)
HAL_GPIO_WritePin(LD2_GPIO_Port, LD2_Pin, GPIO_PIN_SET);   // 시작 시 PWM ON 표시
/* USER CODE END 2 */

/* USER CODE BEGIN 4 */   (추가)
void HAL_GPIO_EXTI_Callback(uint16_t pin) {
  if (pin == B1_Pin && HAL_GetTick() - last_btn > 200) {  // 200 ms 디바운스
    last_btn = HAL_GetTick();
    pwm_on ^= 1;
    HAL_GPIO_TogglePin(LD2_GPIO_Port, LD2_Pin);
  }
}
/* USER CODE END 4 */
```

### 줄별 설명

| 줄 | 설명 |
|---|---|
| `HAL_GPIO_WritePin(... SET)` | CubeMX는 LD2를 Low로 초기화한다. PWM이 켜진 상태로 시작하므로 LD2도 켜 둔다. |
| `pin == B1_Pin` | EXTI15_10 핸들러는 10–15번 라인을 공유하므로 어떤 핀인지 확인한다. |
| `HAL_GetTick() - last_btn > 200` | 버튼 채터링(눌림 직후 수 ms 동안 여러 번 떨림)을 무시한다. 부호 없는 뺄셈이라 Tick이 넘어가도 안전하다. |
| `pwm_on ^= 1` | 상태 반전. 실제 CCR 반영은 다음 평균 처리(최대 100 ms 뒤) 때 main 루프에서 한다. |
| `HAL_GPIO_TogglePin(LD2)` | 현재 PWM 상태를 LED로 표시한다. |

### HAL 함수

| 함수 | 인자 | 의미 |
|---|---|---|
| `HAL_GPIO_EXTI_Callback(uint16_t GPIO_Pin)` | 인터럽트가 난 핀 | `EXTI15_10_IRQHandler` → `HAL_GPIO_EXTI_IRQHandler(B1_Pin)` → 여기로 호출 |
| `HAL_GetTick()` | 없음 | SysTick 1 ms 카운터 |
| `HAL_GPIO_WritePin` / `HAL_GPIO_TogglePin` | 포트, 핀(, 상태) | 출력 설정/반전 |

CubeMX 설정: PC13 `GPIO_MODE_IT_FALLING`, Pull 없음(Nucleo 보드에 외부 풀업이 있고 B1은 누르면 Low), EXTI15_10 우선순위 0.

### 계산

- 디바운스 시간
  - 식: T_db = 디바운스 상수 × SysTick 주기
  - 대입: 200 × 1 ms
  - 결과: 200 ms (사람이 연속으로 누르는 간격보다 짧고 채터링 시간(수 ms)보다 훨씬 김)
- 반응 지연: LD2는 즉시, PWM은 최대 100 ms(다음 평균 시점) 뒤에 바뀐다.

### AD2 확인

- CH1을 PC13(B1), CH2를 PA8에 걸고 CH1 하강엣지 트리거로 Single 캡처한다. 누른 뒤 PA8이 Low로 멈추는 지연(≤ 100 ms)을 잰다.
- 시간축을 1 ms/div로 줄이면 B1 채터링 파형을 볼 수 있다. 디바운스가 필요한 이유의 근거로 쓸 수 있다(디버깅 기록 후보, [AD2]).

### 커밋

```
git commit -am "[GPIO] B1 EXTI로 PWM ON/OFF 및 LD2 표시"
```

---

## 6. 시뮬레이션(Proteus, C8)과 실보드(RB) 차이 메모

| 항목 | 실보드 RB | Proteus C8 | 비고 |
|---|---|---|---|
| 사용 핀 | PA0, PA2, PA3, PA5, PA8, PB5, PC13 | 모두 C8에 있음 | C8에 없는 PC0–PC12, PD2는 안 씀 |
| HSE | ST-LINK MCO 8 MHz BYPASS | 모델의 클럭 속성으로 설정 | 클럭이 다르게 잡히면 주파수 측정값이 달라짐 |
| B1 풀업 | 보드에 외부 풀업 있음 | 회로도에 풀업 저항 직접 추가 필요 | Pull NOPULL 설정이므로 |
| UART | ST-LINK 가상 COM | Virtual Terminal 연결 | |
| AD2 측정 | 가능 | 불가 (가상 오실로스코프로 대체) | 시뮬레이션 불가 항목에 기록 |
