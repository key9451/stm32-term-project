# 시스템 흐름 정리

> 최종 펌웨어(`firmware/Core/Src/main.c`) 기준으로 정리한 전체 흐름. 핀·설정값의 근거는 `reference-guide.md`, 코드 한 줄씩 설명은 `code-explanation.md`, 개발·디버깅 기록은 `devlog.md`에 있다.
> 기준일 2026-12-12.

## 1. 한 줄 요약

가변저항(또는 AD2 파형 발생기) 전압을 **1 kHz로 샘플링**해서 100개(100 ms)마다 평균을 내고, 그 값으로 **20 kHz PWM의 듀티**를 바꾸고, 결과를 **USART2(115200 8N1)** 로 PC에 보낸다.

- 필수 3종: ADC(1 kHz), PWM(20 kHz), USART2(115200)
- 후보 2종: **DMA**(ADC → 메모리), **GPIO**(샘플링 토글 핀 PB5, B1 버튼, LD2)
- 뺀 것: MQ-135, PIR, 스피커/음성 DMA, USART TX DMA, IWDG (2026-12-10 결정)

## 2. 블록도

```
 [가변저항 10k]      [AD2 W1 (0~3.3V)]
  3.3V─┬─GND               │  (측정할 때만, 둘 중 하나만 연결)
       └─와이퍼────────────┴──► PA0 (ADC1_IN0)
                                   │
  TIM3 (72 MHz, PSC 71, ARR 999)   │
   └─ Update 1 kHz ─ TRGO ───────► ADC1 변환 시작 (55.5 cycles, ≈5.67 µs)
                                   │ 변환 완료(EOC)마다 DMA 요청
                                   ▼
                        DMA1 Channel 1 (Circular, Half-word)
                        adc_buf[2]  ── 샘플 1개마다 HT 또는 TC 인터럽트
                          ├─ HT 콜백: adc_buf[0] → on_sample()
                          └─ TC 콜백: adc_buf[1] → on_sample()
                                   │ on_sample(): PB5 토글 + 누적
                                   │ 100개 모이면 avg 계산, avg_ready = 1
                                   ▼
             main 루프: CCR = pwm_on ? avg × ARR / 4095 : 0
                                   │
  TIM1 (72 MHz, PSC 0, ARR 3599)   ▼
   └─ CH1 PWM 모드 1 ───────────► PA8 (D7) ──► [AD2: 20 kHz, 듀티]
                                   │
                                   ▼
                        USART2 115200 8N1 ──► PA2 TX ──► ST-LINK VCP ──► PC 터미널

  PB5 (D4) ── 샘플마다 토글 ──► [AD2: 엣지 간격 = 샘플링 주기 1 ms]
  B1 (PC13, EXTI13 하강 엣지, 200 ms 디바운스) ──► pwm_on 토글 (PWM ON/OFF)
  LD2 (PA5) ◄── PWM 상태 표시 (켜짐 = ON)
```

## 3. 시간 흐름

| 주기 | 무슨 일이 일어나나 | 누가 하나 |
|---|---|---|
| 50 µs | PWM 한 주기 (20 kHz) | TIM1 하드웨어 |
| 1 ms | ADC 변환 1회 → DMA가 adc_buf에 저장 → HT/TC 콜백에서 PB5 토글·누적 | TIM3 TRGO → ADC1 → DMA1 Ch1 → DMA 인터럽트 |
| 100 ms | 100개 평균 → CCR 갱신 → UART 로그 1줄 (약 3 ms, 블로킹 전송) | 콜백이 avg_ready 세움 → main 루프가 처리 |
| 버튼 누를 때 | PWM ON/OFF, LD2 토글 (듀티 반영은 다음 평균 시점, 최대 100 ms 뒤) | EXTI15_10 인터럽트 |

샘플링 시점은 하드웨어(TIM3 → ADC)가 정하므로 CPU가 UART 전송 중이어도 흔들리지 않는다. 콜백은 누적과 플래그만 처리하고, 오래 걸리는 UART 전송은 main 루프에서 한다.

## 4. 핀 배정 (RB · C8 공통)

| 기능 | 핀 | Nucleo 헤더 | 비고 |
|---|---|---|---|
| ADC 입력 | PA0 (ADC1_IN0) | A0 / CN7-28 | 입력은 0~3.3V |
| PWM 출력 | PA8 (TIM1_CH1) | D7 / CN10-23 | Remap 없음 |
| 샘플링 토글 | PB5 (CubeMX 라벨 SAMPLE_TP) | D4 / CN10-29 | GPIO 출력 |
| USART2 TX / RX | PA2 / PA3 | ST-LINK VCP | 공장 설정 SB62/63 OFF라 헤더로 안 나옴 |
| B1 | PC13 | 보드 버튼 | EXTI13 하강 엣지, 보드에 외부 풀업 |
| LD2 | PA5 | 보드 LED | GPIO 출력 |
| HSE 입력 | PD0 (OSC_IN) | ST-LINK MCO 8 MHz | HSE = BYPASS |
| 가변저항 전원 | +3.3V / GND | CN7-16 / CN7-19 | **5V 금지** |

## 5. 핵심 설정값

| 항목 | 값 | 계산 |
|---|---|---|
| 클럭 | SYSCLK 72 MHz, APB1 36 MHz, APB2 72 MHz | HSE 8 MHz × PLL 9 |
| 타이머 클럭 | TIM1, TIM3 모두 72 MHz | TIM3: APB1 분주 ≠ 1 → ×2 |
| ADC 클럭 | 12 MHz | 72 / 6 (최대 14 MHz) |
| TIM3 (ADC 트리거) | PSC 71, ARR 999, TRGO = Update, 인터럽트 없음 (`HAL_TIM_Base_Start`) | 72 MHz / (72 × 1000) = 1 kHz |
| ADC1 | IN0, 55.5 cycles, 단일 변환, 외부 트리거 TIM3 TRGO | 변환 (55.5 + 12.5) / 12 MHz ≈ 5.67 µs |
| DMA1 Ch1 | Periph→Mem, Circular, Half-word/Half-word, 버퍼 길이 2 | HT/TC가 번갈아 샘플 1개마다 발생 |
| 평균 | AVG_N = 100 | 100 × 1 ms = 100 ms |
| TIM1 (PWM) | PSC 0, ARR 3599, PWM 모드 1, 초기 CCR 1800, ARR 프리로드 off | 72 MHz / 3600 = 20 kHz, 3600단계 |
| 듀티 | CCR = avg × ARR / 4095 (ARR은 `__HAL_TIM_GET_AUTORELOAD`로 읽음) | 0 V → 0 %, 3.3 V → 3599/3600 |
| USART2 | 115200 8N1, BRR 0x138 | 36 MHz / (16 × 19.5) = 115384.6 bps, +0.16 % |
| B1 디바운스 | 200 ms | `HAL_GetTick() - last_btn > 200` |

## 6. 펌웨어 구조

시작 순서 (main.c):

1. `HAL_Init` → `SystemClock_Config` (72 MHz) → (`SIM` 빌드만) `SIM_ClockConfig` (HSI 8 MHz)
2. `MX_GPIO_Init` → `MX_DMA_Init` → `MX_ADC1_Init` → `MX_TIM1_Init` → `MX_TIM3_Init` → `MX_USART2_UART_Init`
3. `USER CODE BEGIN 2`:
   - (`SIM` 빌드만) TIM3 PSC = 7, TIM1 ARR = 399
   - `HAL_ADCEx_Calibration_Start(&hadc1)`
   - `HAL_ADC_Start_DMA(&hadc1, adc_buf, 2)`
   - `HAL_TIM_Base_Start(&htim3)` (TRGO 출력만, 인터럽트 없음)
   - `HAL_TIM_PWM_Start(&htim1, TIM_CHANNEL_1)`
   - 부팅 메시지 `boot: ADC 1k PWM 20k UART 115200` 전송, LD2 켜기

콜백·루프 (모두 `USER CODE BEGIN/END` 블록 안):

| 함수 | 하는 일 |
|---|---|
| `HAL_ADC_ConvHalfCpltCallback` | `on_sample(adc_buf[0])` |
| `HAL_ADC_ConvCpltCallback` | `on_sample(adc_buf[1])` |
| `on_sample` | PB5 토글, 누적, 100개마다 `avg` 계산 후 `avg_ready = 1` |
| `HAL_GPIO_EXTI_Callback` (B1) | 200 ms 디바운스, `pwm_on` 토글, LD2 토글 |
| main `while(1)` | `avg_ready`면 CCR 갱신(`__HAL_TIM_SET_COMPARE`), UART 로그 1줄 전송 |

로그 형식: `adc=%4u  %4lumV  duty=%3lu%%  pwm=ON|OFF` (예: `adc=2048  1650mV  duty= 49%  pwm=ON`)

## 7. AD2 측정 포인트 (보고서 6장 필수 측정)

**연결 전에 확인:** AD2 GND를 Nucleo GND에 공통 연결. W1 출력은 0~3.3V 안(예: 오프셋 1.5 V, 진폭 1.5 V).

| 측정 | AD2 연결 | 기대값 | 결과 |
|---|---|---|---|
| PWM 주파수·듀티 | 오실로스코프 → PA8 (D7) | 20 kHz (주기 50 µs), 듀티 = 입력 전압 비례 | 실보드 확인 |
| 샘플링 주기 | 오실로스코프 → PB5 (D4) | 엣지 간격 1 ms | ΔX = 1.005 ms |
| UART 프레임 | PC 터미널 (PA2는 헤더 미연결) | 115200 8N1, 1비트 ≈ 8.68 µs | 터미널 정상 출력, 비트폭은 Proteus 스코프로 측정 |
| 입력 신호 | W1 → PA0 (가변저항 대신) | 로그의 adc 값이 입력을 따라감 | 0↔3 V 구형파에서 듀티 0↔90 %, 응답 지연 100~200 ms |

## 8. 시뮬레이션(C8) vs 실보드(RB)

- 핀 매핑은 같다 (사용 핀이 모두 LQFP48에도 있음).
- Proteus 모델이 PLL을 반영하지 않아 `[env:sim]`(`-DSIM`) 빌드를 따로 쓴다: SYSCLK = HSI 8 MHz 직결, TIM3 PSC 7, TIM1 ARR 399로 1 kHz / 20 kHz / 115200을 유지.
- Proteus에서는 `.pio/build/sim/firmware.elf`를 Program File로 지정한다.
- 가변저항은 POT-HG, 측정은 가상 오실로스코프/가상 터미널로 대체한다.
- 자세한 차이표와 시뮬레이션 불가 사유는 README 4·5장 참고.

## 9. 시간 남으면 (선택, 미구현)

- 급상승 감지: 평균값이 짧은 시간에 크게 오르면 "경고 모드"로 바꾸고, PWM 듀티 패턴과 LD2 점멸로 알림, UART에 `ALERT` 출력
- USART2 TX DMA (CPU 부담 감소)
- IWDG 1.0 s (DMA가 멈추면 리셋)
- 이동평균으로 응답 지연 축소
