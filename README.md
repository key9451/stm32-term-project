# 가변저항 전압으로 PWM 듀티를 제어하는 STM32 ADC·PWM·UART 연계 시스템

> **한 줄 요약:** PA0 입력 전압을 TIM3 트리거로 **1 kHz** 샘플링해 DMA로 받고, 100개(100 ms) 평균값으로 PA8의 **20 kHz PWM 듀티**를 바꾸며, 그 결과를 **USART2(115200 8N1)** 로 PC에 출력하는 Nucleo-F103RB 펌웨어

- 보드: Nucleo-F103RB (STM32F103RB) / 시뮬레이션: Proteus (STM32F103C8) / 측정: Analog Discovery 2
- 개발 환경: STM32CubeMX + VS Code + PlatformIO (`framework = stm32cube`, HAL)

---

## 1. 스펙

### 사용 주변장치 (필수 3종 + 후보 2종)

| 구분 | 장치 | 핀 | 역할 |
|---|---|---|---|
| 필수 | **ADC1** (IN0) | PA0 | 가변저항 / AD2 W1 전압 입력 (0~3.3 V) |
| 필수 | **TIM1 CH1 PWM** | PA8 | 20 kHz PWM 출력, 듀티 = 입력 전압에 비례 |
| 필수 | **USART2** | PA2(TX) / PA3(RX) | 115200 8N1, ST-LINK 가상 COM 포트로 PC에 로그 출력 |
| 후보 ① | **DMA** (DMA1 Channel 1) | - | ADC 변환 결과를 CPU 개입 없이 메모리로 전송 |
| 후보 ② | **GPIO** | PB5, PC13(B1), PA5(LD2) | PB5: 샘플마다 토글(샘플링 주기 측정용), B1: PWM ON/OFF (EXTI), LD2: PWM 상태 표시 |
| (보조) | TIM3 | - | ADC 변환 트리거 1 kHz (TRGO = Update) |

### 핵심 설정값 (실보드 기준)

| 항목 | 설정 | 계산 |
|---|---|---|
| 시스템 클럭 | HSE 8 MHz(ST-LINK MCO, BYPASS) × PLL 9 = **SYSCLK 72 MHz**, APB2 72 MHz, APB1 36 MHz | 타이머 클럭: TIM1 72 MHz, TIM3 36 MHz × 2 = 72 MHz |
| ADC 샘플링 | **1채널(IN0), 1 kHz**, 외부 트리거 TIM3 TRGO | TIM3: PSC = 71, ARR = 999 → 72 MHz / (72 × 1000) = **1 kHz** |
| ADC 변환 | ADC 클럭 72 MHz / 6 = 12 MHz, 샘플링 타임 55.5 cycles, 12 bit | (55.5 + 12.5) / 12 MHz ≈ 5.67 µs (1 ms 주기 안에 충분) |
| DMA | Peripheral → Memory, Circular, Half-word, 버퍼 길이 2 | HT/TC 인터럽트가 샘플 1개마다 발생 → 콜백에서 누적·평균 |
| 평균 | 100샘플 평균 (`AVG_N = 100`) | 100 × 1 ms = **100 ms마다** 듀티·로그 갱신 |
| PWM | **20 kHz**, TIM1 CH1, PWM 모드 1 | TIM1: PSC = 0, ARR = 3599 → 72 MHz / 3600 = **20 kHz**, 분해능 3600단계(≈11.8 bit) |
| 듀티 | CCR = avg × ARR / 4095 | 0 V → 0 %, 3.3 V → 약 100 % |
| UART | **USART2, 115200 bps, 8N1**, TX 블로킹 전송 | BRR = 36 MHz / (16 × 115200) = 19.53 → 0x138 → 실제 115384.6 bps (오차 +0.16 %) |
| B1 디바운스 | EXTI13 하강 엣지, 200 ms | `HAL_GetTick()` 기준 |

---

## 2. 동작 요약

### 데이터 흐름

```
 가변저항 10k (3.3V–GND, 와이퍼) 또는 AD2 W1
        │
        ▼
 PA0 ── ADC1 ◄── TIM3 TRGO (1 kHz)          … 샘플링 시점이 하드웨어로 고정(지터 없음)
        │ 변환 완료마다
        ▼
 DMA1 Ch1 (Circular) ── HT/TC 콜백 ──► PB5 토글 + 누적
        │ 100개 모이면 평균(avg) 계산, 플래그 세움
        ▼
 main 루프: CCR = avg × ARR / 4095 ──► TIM1 CH1 ──► PA8 PWM 20 kHz
        │
        └──► USART2 ──► ST-LINK 가상 COM ──► PC 터미널 (115200)

 B1 (PC13, EXTI) ──► PWM ON/OFF 토글 ──► LD2 (PA5) 점등/소등
```

### 각 장치의 역할

1. **TIM3**가 1 ms마다 TRGO를 내서 **ADC1**이 PA0 전압을 한 번 변환한다. 소프트웨어가 아니라 타이머가 변환을 시작하므로 CPU 부하와 관계없이 주기가 일정하다.
2. 변환 결과는 **DMA**가 메모리 버퍼로 옮긴다. 샘플이 들어올 때마다 콜백에서 **PB5를 토글**하므로, PB5 엣지 간격이 곧 샘플링 주기다(AD2로 측정: 1.005 ms).
3. 100개(100 ms)가 모이면 평균을 내고, main 루프가 그 값으로 **TIM1 PWM 듀티**(PA8)를 바꾼다.
4. 같은 시점에 **USART2**로 한 줄씩 로그를 보낸다. 오래 걸리는 UART 전송은 인터럽트가 아니라 main 루프에서 처리한다.
5. **B1**을 누르면 PWM 출력이 켜지거나 꺼지고, **LD2**가 그 상태를 표시한다.

### 이렇게 하면 이런 결과가 나온다

| 조작 | 결과 |
|---|---|
| 전원 인가(리셋) | 터미널에 `boot: ADC 1k PWM 20k UART 115200` 출력, LD2 켜짐(PWM ON) |
| 가변저항을 0 V 쪽으로 돌림 | PA8 듀티 0 %, 로그 `adc=   0     0mV  duty=  0%  pwm=ON` |
| 가변저항을 3.3 V 쪽으로 돌림 | PA8 듀티 약 99 %(로그 `duty= 99%`), adc 값 약 4095 |
| 가변저항을 중간에 둠 | 듀티 약 50 % (전압에 비례) |
| B1을 누름 | PWM 꺼짐(PA8 Low 유지), LD2 꺼짐, 로그 `pwm=OFF`. 다시 누르면 복귀 |
| AD2 W1로 0↔3 V 구형파 입력 | 듀티가 0 %↔90 %로 바뀜. 평균 필터 때문에 입력 변화 후 최대 약 200 ms 뒤 최종값 도달 |

UART 로그 형식 (100 ms마다 1줄):

```
adc=2048  1650mV  duty= 49%  pwm=ON
```

---

## 3. 시연 동영상

- YouTube: [**stm32-term-project**](https://youtu.be/mdpB89Qkn7A)
- 공개 방식: **일부 공개**
- 내용: Proteus 시뮬레이션 + Nucleo 실보드 구동, 설계 해설 (최대 5분)

---

## 4. 시뮬레이션(C8)과 실보드(RB) 설정 차이

모든 사용 핀(PA0, PA2, PA3, PA5, PA8, PB5, PC13)은 STM32F103C8(LQFP48)에도 있으므로 **핀 매핑은 같다**. 차이는 클럭이다. Proteus의 STM32F103 모델이 PLL 배율을 반영하지 않아(실측: UART 12800 baud = 115200의 1/9), 시뮬레이션용 빌드(`[env:sim]`, `-DSIM`)에서는 HSI 8 MHz를 SYSCLK로 직접 쓰고 분주값만 바꿔 같은 1 kHz / 20 kHz / 115200을 맞췄다.

| 항목 | 실보드 RB (`env:nucleo_f103rb`) | 시뮬레이션 C8 (`env:sim`) |
|---|---|---|
| MCU | STM32F103RB (LQFP64) | STM32F103C8 (LQFP48) |
| 클럭 소스 | HSE 8 MHz BYPASS (ST-LINK MCO) × PLL 9 | HSI 8 MHz 직결, PLL 미사용 (`SIM_ClockConfig`) |
| SYSCLK / APB2 / APB1 | 72 / 72 / 36 MHz | 8 / 8 / 8 MHz |
| TIM3 (ADC 트리거 1 kHz) | PSC 71, ARR 999 | PSC 7, ARR 999 → 8 MHz / (8 × 1000) = 1 kHz |
| TIM1 (PWM 20 kHz) | PSC 0, ARR 3599 (3600단계) | PSC 0, ARR 399 (400단계) → 8 MHz / 400 = 20 kHz |
| CCR 계산 | `__HAL_TIM_GET_AUTORELOAD` 기준이라 두 빌드에서 같은 코드 | 〃 |
| ADC 클럭 / 변환 시간 | 12 MHz / 약 5.67 µs | 1.33 MHz / 약 51 µs (1 ms 안) |
| USART2 BRR | 0x138 → 115384.6 bps (+0.16 %) | 0x45 → 115942 bps (+0.64 %) |
| OSC_IN 입력 | ST-LINK MCO 8 MHz | DCLOCK 8 MHz 부품 연결 |
| ADC 입력 | 가변저항 10k 또는 AD2 W1 | POT-HG |
| UART 확인 | ST-LINK 가상 COM → PC 터미널 | Virtual Terminal (PA2) |
| 버튼 / LED | 보드 B1(PC13) / LD2(PA5) | LED는 IO13(PA5)에 연결. 회로의 버튼은 nReset에 연결돼 있고 PC13은 미연결 → B1 PWM ON/OFF는 실보드에서 확인 |
| 파형 측정 | AD2 오실로스코프·로직 분석기 | 가상 오실로스코프 |
| 실행 파일 | `.pio/build/nucleo_f103rb/firmware.elf` | `.pio/build/sim/firmware.elf` |

## 5. 시뮬레이션으로 확인할 수 없는 항목과 사유

| 항목 | 사유 | 대신 확인한 방법 |
|---|---|---|
| 72 MHz(PLL × 9) 클럭 동작 | Proteus 모델이 PLL 배율을 반영하지 않음 (모델 미지원). 시뮬레이션은 8 MHz로 동작 | 실보드에서 72 MHz 설정으로 PWM 20 kHz·샘플링 1 kHz를 AD2로 측정 |
| HSE BYPASS(ST-LINK MCO) 입력 | ST-LINK 회로가 모델에 없음 (모델 미지원) | 시뮬레이션은 DCLOCK로 대체, 실보드에서 확인 |
| ST-LINK 가상 COM 경로 | 보드의 ST-LINK USB 브리지가 모델에 없음 | 시뮬레이션은 Virtual Terminal로 같은 UART 출력 확인 |
| ADC 노이즈·배선 크로스토크 등 아날로그 특성 | 시뮬레이션 모델은 이상적인 입력·배선을 가정 | 실보드 AD2 측정에서 관찰 |

참고(실보드 측 제약): Nucleo 공장 설정에서 SB62/SB63이 OFF라 PA2/PA3가 모르포 헤더에 연결되어 있지 않다. 그래서 실보드의 UART 파형은 헤더에서 AD2로 프로브할 수 없어, UART 비트폭은 Proteus 가상 오실로스코프로 측정하고 실보드는 PC 터미널 출력으로 확인했다.

---

## 6. 실보드 배선

회로도 `schematic/schematic.png`는 Proteus(C8) 회로다. 실보드는 Nucleo에 아래처럼 연결했다(USART2·B1·LD2는 보드 내부 연결이라 배선 없음).

| 연결 | Nucleo 핀 (헤더) | 상대편 |
|---|---|---|
| 가변저항 전원 | +3.3V (CN7-16) / GND (CN7-19) | 가변저항 10k 양 끝 |
| ADC 입력 | PA0 (A0) | 가변저항 와이퍼, 또는 AD2 W1 (둘 중 하나만) |
| PWM 측정 | PA8 (D7) | AD2 오실로스코프 CH1 |
| 샘플링 주기 측정 | PB5 (D4) | AD2 오실로스코프 CH2 |
| 공통 접지 | GND | AD2 GND (반드시 연결) |
| UART | PA2/PA3 → ST-LINK 가상 COM | USB로 PC 터미널 (헤더로는 안 나옴, SB62/63 OFF) |

## 7. 빌드와 실행

```bash
cd firmware
pio run -e nucleo_f103rb -t upload   # 실보드 (72 MHz)
pio run -e sim                       # Proteus용 (HSI 8 MHz)
pio device monitor -b 115200         # UART 로그 확인
```

- Proteus: 빌드 산출물(`.pio/`)은 저장소에 없으므로 먼저 `pio run -e sim`으로 빌드한다. 그다음 `firmware/STM32F103R_ArduinoPinmap.pdsprj`를 열고 MCU의 Program File을 `.pio\build\sim\firmware.elf`로 지정한다. 저장된 회로 파일의 기본값은 `.pio\build\nucleo_f103rb\firmware.elf`(72 MHz 빌드)라, 그대로 실행하면 PLL 미반영 때문에 UART가 1/9 속도(12800 baud)로 나온다.
- ADC 입력은 0~3.3 V를 넘기지 않는다(가변저항은 3.3 V 핀에 연결, 5 V 금지). AD2를 쓸 때는 AD2 GND와 Nucleo GND를 연결한다.

## 8. 알려진 한계

- 100샘플 단순 평균이라 입력이 바뀐 뒤 듀티가 최종값에 도달하기까지 100~200 ms 지연이 있다(AD2 측정으로 확인). 줄이려면 `AVG_N`을 줄이거나 이동평균을 쓴다.
- PWM 모드 1에서 CCR = ARR이면 듀티는 3599/3600(약 99.97 %)으로, 완전한 100 %는 나오지 않는다.
- UART 전송이 블로킹(`HAL_UART_Transmit`) 방식이다. 로그 한 줄이 약 3 ms라 100 ms 주기에는 문제없지만, 출력량을 늘리면 USART TX DMA로 바꾸는 것이 낫다.

## 9. 폴더 구성

```
docs/        개발 로그(devlog.md), 시스템 흐름, 코드 설명, 참고 문서 가이드
firmware/    CubeMX 프로젝트(firmware.ioc), 소스(Core/), platformio.ini, Proteus 회로(.pdsprj)
schematic/   회로도 (Proteus C8 회로 캡처)
```
