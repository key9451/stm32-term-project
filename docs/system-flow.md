# 시스템 흐름 정리

> 프로젝트 흐름을 볼 때 참고하는 문서. 핀·설정값의 근거는 `reference-guide.md`에 있다.
> 기준일 2026-12-10. 마감 2026-12-13(일) 23:59, 태그 `v1.0-final`.

## 1. 한 줄 요약

가변저항(또는 AD2 파형 발생기) 전압을 **1 kHz로 샘플링**해서 50 ms마다 평균을 내고, 그 값으로 **20 kHz PWM의 듀티**를 바꾸고, 결과를 **USART2(115200 8N1)** 로 PC에 보낸다.

- 필수 3종: ADC(1 kHz), PWM(20 kHz), USART2(115200)
- 후보 2종: **DMA**(ADC → 메모리), **GPIO**(샘플링 토글 핀 PB5, B1 버튼, LD2)
- 뺀 것: MQ-135, PIR, 스피커/음성 DMA (2026-12-10 결정)

## 2. 블록도

```
 [가변저항 10k]      [AD2 W1 (0~3.3V)]
  3.3V─┬─GND               │  (측정할 때만, 둘 중 하나만 연결)
       └─와이퍼────────────┴──► PA0 (ADC1_IN0)
                                   │
  TIM3 (72 MHz, PSC 71, ARR 999)   │
   └─ Update 1 kHz ─ TRGO ───────► ADC1 변환 시작 (55.5 cycles, ≈5.67 µs)
   └─ Update 인터럽트 ──► PB5 토글 ──► [AD2 CH1: 샘플링 주기]
                                   │ EOC마다 DMA 요청
                                   ▼
                        DMA1 Channel 1 (Circular, Half-word)
                        adc_buf[100]  ── 1 kHz면 100 ms에 한 바퀴
                          ├─ HT 콜백: adc_buf[0..49] 다 참 (50 ms)
                          └─ TC 콜백: adc_buf[50..99] 다 참 (50 ms)
                                   │ 채워진 절반을 CPU가 평균
                                   ▼
                        avg (0~4095) → CCR = avg × 3600 / 4096
                                   │
  TIM1 (72 MHz, PSC 0, ARR 3599)   ▼
   └─ CH1 PWM 모드 1 ───────────► PA8 (D7) ──► [AD2 CH2: 20 kHz, 듀티]
                                   │
                                   ▼
                        USART2 115200 8N1 ──► PA2 TX ──► ST-LINK VCP ──► PC 터미널
                                                          (AD2 로직 분석기로 프레임 확인 가능)

  B1 (PC13, EXTI13 하강 엣지) ──► 모드 전환 (예: 로그 ON/OFF)
  LD2 (PA5) ◄── 현재 모드/동작 상태 표시
```

## 3. 시간 흐름

| 주기 | 무슨 일이 일어나나 | 누가 하나 |
|---|---|---|
| 50 µs | PWM 한 주기 (20 kHz) | TIM1 하드웨어 |
| 1 ms | ADC 변환 1회, 결과를 DMA가 버퍼에 저장, PB5 토글 | TIM3 TRGO → ADC1 → DMA1 Ch1 / TIM3 인터럽트 |
| 50 ms | 절반 버퍼(50개) 평균 → CCR 갱신 → 로그 1줄 | DMA HT/TC 콜백 + main 루프 |
| 버튼 누를 때 | 모드 전환, LD2 상태 변경 | EXTI15_10 인터럽트 |

CPU는 50 ms마다 한 번만 일하면 된다. 샘플링은 하드웨어(TIM3 → ADC → DMA)가 맡아서 지터가 없다. 이것이 DMA를 쓰는 이유다.

## 4. 핀 배정 (RB · C8 공통)

| 기능 | 핀 | Nucleo 헤더 | 비고 |
|---|---|---|---|
| ADC 입력 | PA0 (ADC1_IN0) | A0 / CN7-28 | FT 아님, 입력은 0~3.3V |
| PWM 출력 | PA8 (TIM1_CH1) | D7 / CN10-23 | Remap 없음 |
| 샘플링 토글 | PB5 | D4 / CN10-29 | GPIO 출력 |
| USART2 TX / RX | PA2 / PA3 | ST-LINK VCP | 헤더로 안 나옴 (SB62/63 OFF) |
| B1 | PC13 | 보드 버튼 | EXTI13 |
| LD2 | PA5 | 보드 LED | GPIO 출력 |
| HSE 입력 | PD0 (OSC_IN) | ST-LINK MCO 8 MHz | HSE = BYPASS |
| 가변저항 전원 | +3.3V / GND | CN7-16 / CN7-19 | **5V 금지** |

## 5. 핵심 설정값

| 항목 | 값 | 계산 |
|---|---|---|
| 클럭 | SYSCLK 72 MHz, APB1 36 MHz, APB2 72 MHz | HSE 8 MHz × PLL 9 |
| 타이머 클럭 | TIM1, TIM3 모두 72 MHz | APB1 분주 ≠ 1 → ×2 |
| ADC 클럭 | 12 MHz | 72 / 6 (최대 14 MHz) |
| TIM3 (ADC 트리거) | PSC 71, ARR 999, TRGO = Update | 72 MHz / (72 × 1000) = 1 kHz |
| ADC1 | IN0, 55.5 cycles, 외부 트리거 TIM3 TRGO | 변환 (55.5 + 12.5) / 12 MHz ≈ 5.67 µs |
| DMA1 Ch1 | Periph→Mem, Circular, Half-word/Half-word, 버퍼 100 | HT/TC마다 50개 |
| TIM1 (PWM) | PSC 0, ARR 3599, PWM 모드 1, ARPE·OC1PE on | 72 MHz / 3600 = 20 kHz, 3600단계 |
| USART2 | 115200 8N1, BRR 0x138 | 36 MHz / (16 × 19.5) = 115384.6 bps, +0.16% |

## 6. 펌웨어 구조

시작 순서 (main.c, `USER CODE BEGIN 2` 안):

1. CubeMX가 만든 `MX_GPIO_Init` → `MX_DMA_Init` → `MX_ADC1_Init` → `MX_TIM1_Init` → `MX_TIM3_Init` → `MX_USART2_Init` (DMA Init이 ADC Init보다 먼저인지 확인)
2. ADC 캘리브레이션 (`HAL_ADCEx_Calibration_Start`, 인자 수는 F1 HAL 헤더에서 확인)
3. `HAL_ADC_Start_DMA(&hadc1, adc_buf, 100)`
4. `HAL_TIM_PWM_Start(&htim1, TIM_CHANNEL_1)`
5. `HAL_TIM_Base_Start_IT(&htim3)` (TRGO + PB5 토글용 인터럽트)

콜백 (모두 `USER CODE BEGIN/END` 블록 안):

| 콜백 | 하는 일 |
|---|---|
| `HAL_ADC_ConvHalfCpltCallback` | 앞 절반 평균 → 플래그 세움 |
| `HAL_ADC_ConvCpltCallback` | 뒤 절반 평균 → 플래그 세움 |
| `HAL_TIM_PeriodElapsedCallback` (TIM3) | PB5 토글 |
| `HAL_GPIO_EXTI_Callback` (B1) | 모드 바꿈 |
| main `while(1)` | 플래그 보고 CCR 갱신(`__HAL_TIM_SET_COMPARE`), UART 로그 전송, LD2 표시 |

콜백 안에서는 짧게 처리하고, UART 전송처럼 오래 걸리는 일은 main 루프에서 한다.

로그 형식 예: `t_ms,adc_avg,mv,duty_pct` (CSV라 보고서 그래프로 바로 쓸 수 있다)

## 7. AD2 측정 포인트 (보고서 6장 필수 측정)

**연결 전에 확인:** AD2 GND를 Nucleo GND에 공통 연결. W1 출력은 0~3.3V 안(예: 사인파 진폭 1.5 V, 오프셋 1.65 V).

| 측정 | AD2 연결 | 기대값 |
|---|---|---|
| PWM 주파수·듀티 | 오실로스코프 CH → PA8 | 20 kHz (주기 50 µs), 듀티 = 가변저항 위치에 비례 |
| 샘플링 주기 | 오실로스코프 또는 로직 → PB5 | 토글 간격 1 ms (구형파 주기 2 ms, 500 Hz) |
| UART 프레임 | 로직 분석기 → PA2 (또는 PC 터미널) | 115200 bps, 1비트 ≈ 8.68 µs, 8N1 |
| 입력 신호 | W1 → PA0 (가변저항 대신) | 로그의 adc_avg가 입력 파형을 따라감 |

디버깅 기록 가산점(최대 3건) 후보: PWM 주파수 오류(클럭/분주 실수), 샘플링 주기 지터, UART 보레이트 오류처럼 AD2로 원인을 확인한 건.

## 8. 시뮬레이션(C8) vs 실보드(RB)

- 핀 매핑은 같다 (모든 핀이 LQFP48에도 있음).
- 같은 `firmware.elf`를 Proteus가 읽는다.
- 확인 필요: Proteus에서 HSE bypass 72 MHz가 도는지. 안 되면 HSI 64 MHz로 바꾸고(TIM1 ARR 3199, TIM3 PSC 63) 그 차이를 표와 사유로 보고서에 쓴다.
- 가변저항은 Proteus POT-HG, 측정은 가상 오실로스코프/가상 터미널로 대체한다.

## 9. 남은 순서

1. CubeMX 설정 입력 → 코드 생성 → PlatformIO 빌드 (`[CubeMX] ...` 커밋, .ioc 포함)
2. 단독 동작 확인: UART 출력 → PWM 20 kHz → ADC 1 kHz(PB5) → 연계(가변저항 → 듀티)
3. 기능마다 커밋, 버그는 따로 커밋해서 devlog에 해시 기록
4. Proteus 시뮬레이션 + 캡처
5. AD2 측정 4종 + 캡처
6. README 필수 4항목, 보고서, 영상 → 개인정보 점검 → `v1.0-final` 태그 푸시 (12/13 23:59 전)

## 10. 시간 남으면 (선택)

- 급상승 감지: 평균값이 짧은 시간에 크게 오르면 "경고 모드"로 바꾸고, PWM 듀티 패턴과 LD2 점멸로 알림, UART에 `ALERT` 출력
- USART2 TX DMA (CPU 부담 감소)
- IWDG 1.0 s (DMA가 멈추면 리셋, AD2로 리셋 주기 측정 → 가산점 후보)
