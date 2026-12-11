# 개발 로그

### 2026-12-11 [CubeMX] 클럭 및 주변장치 초기 설정
- Change: SYSCLK 72 MHz(HSE bypass 8 MHz × PLL 9), APB1 36 MHz, APB2 72 MHz. ADC1 IN0(PA0) + TIM3 TRGO + DMA1 Ch1 순환, TIM1 CH1(PA8) PWM, USART2 115200 8N1, B1(PC13) EXTI 하강 엣지, LD2(PA5)·PB5 출력 설정
- Reason: 필수 3종(ADC, PWM, UART)과 후보 2종(DMA, GPIO)을 한 번에 구성. 모든 핀을 RB와 C8에 공통으로 있는 핀으로 골라 Proteus에서도 같은 핀 매핑 사용
- Commit: 1345c6e

### 2026-12-11 [Build] PlatformIO 빌드 환경 구성
- Change: platformio.ini 추가(src_dir = Core/Src, include_dir = Core/Inc, framework = stm32cube), .pio 등 빌드 산출물을 .gitignore에 추가. 빌드와 업로드 확인
- Reason: CubeMX 폴더 구조가 PlatformIO 기본 구조(src/, include/)와 달라 경로 지정 필요
- Commit: a8ab64e

### 2026-12-11 [UART] USART2 115200 부팅 메시지 출력
- Change: snprintf + HAL_UART_Transmit으로 부팅 메시지 전송. 이후 메시지 문자열과 줄바꿈(\n\n → \r\n) 수정
- Reason: 다른 기능을 붙이기 전에 로그 출력 경로(PA2 → ST-LINK VCP)부터 확보
- 계산: BRR = 36 MHz / 115200 = 312.5 → 0x138(312) → 실제 115384.6 bps(오차 +0.16%)
- Commit: 4c6ea0f, 67eb91b(문자열 수정)

### 2026-12-11 [DEBUG] Proteus에서 UART 무출력/문자 깨짐
- Symptom: Proteus(C8) Virtual Terminal 무출력. OSC_IN에 8 MHz DCLOCK 추가 후에는 문자 깨짐. 실보드는 정상
- Hypothesis: ① HSE 미공급으로 SystemClock_Config에서 정지 ② 시뮬 클럭과 BRR 계산 기준 불일치 ③ Proteus Clock Scale 설정 영향
- Verification:
  - ① 일시정지 시 hadc1/huart2 핸들이 전부 0x00 → MX_*_Init 이전(클럭 설정)에서 정지 확인
  - ② Proteus Digital Oscilloscope로 PA2 측정(0.1 ms/div): 비트폭 약 78 µs ≈ 12800 baud = 115200의 1/9. 터미널을 12800으로 설정하자 정상 출력됨
  - ③ Clock Scale을 바꿔도 동작이 같아 기각
- Cause: Proteus STM32F103 모델이 PLL(×9)을 반영하지 않음. 코드는 72 MHz 기준으로 BRR을 계산하지만 시뮬은 8 MHz로 동작
- Fix: platformio.ini에 [env:sim](-DSIM) 추가. SIM일 때 SYSCLK = HSI 8 MHz 직결(PLL 미사용), TIM3 PSC 7 / TIM1 ARR 399로 1 kHz·20 kHz 유지. CCR 계산은 GET_AUTORELOAD 기준으로 작성. 실보드는 기존 HSE 8 MHz × 9 = 72 MHz 그대로
- Commit: e6de36d(코드 수정), 7618cda(CCR 계산), 67eb91b(Proteus 회로 파일 갱신)

### 2026-12-11 [PWM] TIM1 CH1 20 kHz 출력
- Change: HAL_TIM_PWM_Start로 PA8 PWM 출력 시작. PSC 0, ARR 3599, 초기 CCR 1800(듀티 50%)
- Reason: 72 MHz / (1 × 3600) = 20 kHz, 듀티 3600단계. ADC 트리거용 TIM3와 타이머를 분리해 1 kHz와 20 kHz를 독립적으로 설정
- Commit: 22fd8ff

### 2026-12-11 [ADC] TIM3 트리거 1 kHz 샘플링 및 DMA
- Change: TIM3 TRGO(PSC 71, ARR 999)로 ADC1 변환, DMA 순환 버퍼 2개로 수신. HT/TC 콜백에서 샘플마다 PB5를 토글하고 100개(100 ms)를 평균
- Reason: 72 MHz / (72 × 1000) = 1 kHz. 하드웨어 트리거라 CPU 부하와 관계없이 샘플링 주기가 일정함. 버퍼가 2개면 HT/TC가 샘플 1개마다 발생하므로 PB5 엣지 간격으로 샘플링 주기를 직접 측정 가능
- Commit: bb187e7

### 2026-12-11 [Integration] ADC 평균으로 PWM 듀티 제어 및 UART 로그
- Change: 100 ms마다 평균값으로 CCR = avg × ARR / 4095를 계산해 듀티 갱신, ADC 값·전압·듀티·PWM 상태를 UART로 1줄 출력
- Reason: ADC → DMA → PWM → UART를 하나의 흐름으로 연계. 콜백은 avg_ready 플래그만 세우고 UART 전송은 main 루프에서 처리해 인터럽트 시간을 짧게 유지
- Commit: 7618cda

### 2026-12-11 [GPIO] B1 버튼으로 PWM ON/OFF 및 LD2 표시
- Change: B1 EXTI 콜백에서 pwm_on 토글, LD2로 상태 표시. HAL_GetTick 기준 200 ms 디바운스 적용. 듀티 반영은 다음 평균 갱신 때(최대 100 ms) 이뤄짐
- Reason: 버튼 입력과 상태 표시를 PWM 제어에 연계. 디바운스로 한 번 누를 때 중복 토글 방지
- Commit: 04b3724

### 2026-12-11 [DEBUG][AD2] Nucleo 헤더(CN10)에서 PA2 UART 파형 미관측
- Symptom: 시리얼 모니터는 정상인데, 모르포 헤더 PA2 핀에서 AD2 Scope/Logic 모두 무신호
- Hypothesis: ① 핀 위치 오류 ② 솔더 브리지 설정으로 헤더가 MCU와 분리됨
- Verification: UM1724로 핀 위치 재확인(정상). 공장 기본값 SB13/14 ON(ST-LINK VCP), SB62/63 OFF(헤더 미연결) 확인
- Cause: SB62/63 OFF라 PA2/PA3가 헤더에 연결되지 않음
- Fix: 납땜 없이 Proteus 스코프로 UART 비트폭을 측정하고, 실보드는 시리얼 출력으로 검증. 보고서에 측정 불가 사유로 명시
- Commit: 없음(코드 변경 없음)

### 2026-12-11 [AD2] PB5 샘플링 표시 신호 측정 및 크로스토크 관찰
- Change: AD2 CH2를 PB5, CH1을 PA8에 연결. X Cursors로 엣지 간격 측정 → ΔX = 1.005 ms(샘플링 1 kHz 확인, 이론값 1 ms 대비 +0.5%)
- 관찰: PA8 PWM 엣지 시점마다 PB5에 스파이크 발생 → 인접 배선/프로브 리드 간 크로스토크로 판단. 측정값에는 영향 없음
- Reason: 샘플 1개마다 PB5가 토글되므로 엣지 간격이 곧 샘플링 주기
- Commit: bb187e7(PB5 토글 코드)

### 2026-12-11 [DEBUG][AD2] 입력이 0 V인데 PWM 듀티가 90%로 보임 (응답 지연 측정)
- Symptom: W1(PA0) 0↔3 V 구형파(0.5 Hz) 입력 시, 스코프에서 W1 = 0 V인데 PA8은 듀티 90%로 관측됨. 시리얼은 정상(0%↔90%, 전환 시 8%/81% 중간값 1줄)
- Hypothesis: ① 회로/코드 오류 ② 스코프 트리거 설정 문제 + 100샘플 평균에 의한 응답 지연
- Verification (AD2): CH1 = W1/PA0(1 V/div), CH2 = PA8(2 V/div), W1 Square 0.5 Hz, Offset 1.5 V, Amp 1.5 V. 트리거를 CH2 Falling → CH1 Edge로 변경, 500 ms/div 전체 + 5 ms/div 확대, X Cursors로 측정

  | 구간 | t1 (첫 변화) | t2 (최종값) | t2 − t1 |
  |---|---|---|---|
  | 상승 (0→3 V) | 12.85 ms | 115.3 ms | 102.5 ms |
  | 하강 (3→0 V) | 16.31 ms | 116.3 ms | 100.0 ms |

  - 이론: 평균 창 100 × 1 ms = 100 ms → t1 ∈ [0, 100] ms, t2 ∈ [100, 200] ms, t2 − t1 = 100 ms(실측과 일치)
  - 캡처: 전체 파형, 상승/하강 t1·t2 4장, 시리얼 로그
- Cause: 코드 정상. CH2 트리거는 듀티 0%(엣지 없음)일 때 걸리지 않아 마지막 지연 구간 화면이 남아 있었음 + 평균 필터의 구조적 지연(최대 200 ms)
- Fix: 트리거를 입력(CH1) 기준으로 변경. 지연은 설계 특성으로 문서화(줄이려면 AVG_N 축소 또는 이동평균 사용)
- Commit: 없음(측정/분석)
