<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Ch10. UART (Universal Asynchronous Receiver/Transmitter)</h1>
<blockquote>
<p>[[Bare-metal-C-00-필수개념|00]] 을 먼저 읽으면 레지스터 직접 조작 방식, volatile, 비트 연산 4종 세트가 왜 나오는지 이해하기 쉽다.</p>
</blockquote>
<h2>이 챕터가 하는 일 (한 줄 요약)</h2>
<p>USART3라는 하드웨어 모듈을 설정해서, 1초마다 문자열 하나를 PC로 보내고 LED를 깜빡인다. <strong>PC 쪽에서는 터미널 프로그램(PuTTY 등)을 열어두면 그 문자열이 그대로 보인다.</strong></p>
<h2>1. 이론</h2>
<h3>UART가 뭔지, 왜 필요한지</h3>
<p>UART는 두 장치가 클럭선 없이 데이터를 주고받는 가장 기본적인 시리얼 통신 방식이다. 선이 TX(보내기), RX(받기) 딱 2개뿐이다. 이 챕터는 TX만 쓰는 "보드 → PC" 단방향 로그 출력용 UART다.</p>
<p><strong>왜 클럭선이 없어도 되는가?</strong> 미리 약속한 속도(Baud rate, 여기선 초당 115200비트)로 양쪽이 똑같이 타이밍을 맞춰서 비트를 하나씩 읽고 쓴다. 그래서 <code>BRR</code>(Baud Rate Register)에 정확한 분주값을 넣는 게 핵심이다 — 이 값이 틀리면 타이밍이 어긋나서 글자가 깨져서 온다(흔히 보는 "터미널에 이상한 문자 나온다" 증상의 원인).</p>
<h3>보드 차이 — 이 챕터에서 제일 중요한 함정</h3>
<p>원서(NUCLEO-F411)는 USB로 연결된 ST-LINK가 <strong>USART2</strong>(PA2)에 물려있다고 가정한다. 근데 이 보드(NUCLEO-F439ZI, Nucleo-144 폼팩터)는 회로 설계 자체가 달라서 <strong>USART3</strong>(PD8=TX, PD9=RX)에 물려있다. 원서 코드를 그대로 복붙하면 컴파일은 되지만 <strong>PC에 아무것도 안 뜬다</strong> — 엉뚱한 USART를 초기화했으니까.</p>

항목 | 원서 (F411) | 이 보드 (F439ZI)
-- | -- | --
VCP가 물린 USART | USART2 | USART3
TX 핀 | PA2 | PD8
RX 핀 | PA3 | PD9
APB1ENR enable 비트 | USART2EN (bit17) | USART3EN (bit18)
AFR 레지스터 | AFR[0](AFRL, 핀0~7용) | AFR[1](AFRH, 핀8~15용)


<h3>Baud Rate 계산 — 공식이 왜 이 모양인가</h3>
<pre><code class="language-c">BRR = (주변장치클럭 + baudrate/2) / baudrate;
</code></pre>
<p>순수하게 <code>클럭/baud</code>만 하면 정수 나눗셈이라 소수점 아래가 버려져서 <strong>항상 실제값보다 작게</strong> 나온다(버림 오차가 누적). <code>baudrate/2</code>를 미리 더해주는 건 "반올림" 트릭이다 — 나눗셈 전에 절반을 더하면 나눈 결과가 반올림한 것과 같아진다. <code>APB1_CLK=16,000,000</code>, <code>baud=115200</code>일 때 <code>BRR=(16,000,000+57,600)/115,200 ≈ 139</code>.</p>
<h2>2. 코드</h2>
<h3>uart.h</h3>
<pre><code class="language-c">#ifndef __UART_H__
#define __UART_H__
#include "stm32f4xx.h"

void uart_init(void);
void uart_write_string(const char *s);

/* newlib-nano(printf)를 링크하는 환경(예: CubeIDE)에서만 쓰인다 */
int __io_putchar(int ch);

#endif
</code></pre>
<h3>uart.c</h3>
<pre><code class="language-c">#include &lt;stdint.h&gt;
#include "uart.h"

#define GPIODEN         (1U &lt;&lt; 3)   /* RCC_AHB1ENR.GPIODEN */
#define USART3EN        (1U &lt;&lt; 18)  /* RCC_APB1ENR.USART3EN */

#define DBG_UART_BAUDRATE 115200U
#define SYS_FREQ          16000000U
#define APB1_CLK          SYS_FREQ

#define CR1_TE   (1U &lt;&lt; 3)
#define CR1_UE   (1U &lt;&lt; 13)
#define SR_TXE   (1U &lt;&lt; 7)

static void uart_write(int ch);
static uint16_t compute_uart_bd(uint32_t periph_clk, uint32_t baudrate);
static void uart_set_baudrate(uint32_t periph_clk, uint32_t baudrate);

int __io_putchar(int ch)
{
    uart_write(ch);
    return ch;
}

void uart_init(void)
{
    RCC-&gt;AHB1ENR |= GPIODEN;

    /* PD8, PD9를 Alternate Function 모드(10)로 */
    GPIOD-&gt;MODER &amp;= ~(0x3UL &lt;&lt; (8 * 2));
    GPIOD-&gt;MODER |=  (0x2UL &lt;&lt; (8 * 2));
    GPIOD-&gt;MODER &amp;= ~(0x3UL &lt;&lt; (9 * 2));
    GPIOD-&gt;MODER |=  (0x2UL &lt;&lt; (9 * 2));

    /* 핀 8~15는 AFRH(AFR[1])가 담당, (핀번호-8)*4 위치 */
    GPIOD-&gt;AFR[1] &amp;= ~(0xFUL &lt;&lt; ((8 - 8) * 4));
    GPIOD-&gt;AFR[1] |=  (0x7UL &lt;&lt; ((8 - 8) * 4));   /* PD8 -&gt; AF7 */
    GPIOD-&gt;AFR[1] &amp;= ~(0xFUL &lt;&lt; ((9 - 8) * 4));
    GPIOD-&gt;AFR[1] |=  (0x7UL &lt;&lt; ((9 - 8) * 4));   /* PD9 -&gt; AF7 */

    RCC-&gt;APB1ENR |= USART3EN;
    uart_set_baudrate(APB1_CLK, DBG_UART_BAUDRATE);

    USART3-&gt;CR1 = CR1_TE;
    USART3-&gt;CR1 |= CR1_UE;
}

static void uart_write(int ch)
{
    while (!(USART3-&gt;SR &amp; SR_TXE)) { }
    USART3-&gt;DR = (ch &amp; 0xFF);
}

void uart_write_string(const char *s)
{
    while (*s) { uart_write((int)*s++); }
}

static uint16_t compute_uart_bd(uint32_t periph_clk, uint32_t baudrate)
{
    return (uint16_t)((periph_clk + (baudrate / 2U)) / baudrate);
}

static void uart_set_baudrate(uint32_t periph_clk, uint32_t baudrate)
{
    USART3-&gt;BRR = compute_uart_bd(periph_clk, baudrate);
}
</code></pre>
<h3>main.c</h3>
<pre><code class="language-c">#include "gpio.h"
#include "systick.h"
#include "uart.h"

int main(void)
{
    led_init();
    uart_init();

    while (1)
    {
        uart_write_string("Hello from NUCLEO-F439ZI! (USART3, 115200bps)\r\n");
        led_toggle();
        systick_msec_delay(1000);
    }
}
</code></pre>
<h2>3. 코드 설명 — "왜 이렇게 쓰는가"</h2>
<p><strong>왜 <code>uart_init()</code>은 GPIO 설정부터 하고 USART 활성화는 맨 마지막에 하는가?</strong> 순서가 논리적으로 강제된다: ①GPIO 핀을 UART 전용 모드(AF)로 바꿔야 물리적으로 신호가 나갈 통로가 열린다 → ②USART 모듈에 클럭을 공급해야 레지스터가 반응한다(클럭 없는 주변장치는 레지스터를 써도 씹힌다) → ③Baud rate를 설정한다 → ④마지막에 <code>TE</code>/<code>UE</code>로 "이제 진짜 켠다"를 한다. 이 순서를 바꾸면(예: 클럭 켜기 전에 BRR을 쓰면) 그 값이 무시되거나 예측 불가능한 동작이 나올 수 있다.</p>
<p><strong>왜 <code>while (!(USART3-&gt;SR &amp; SR_TXE)) { }</code> 처럼 빈 루프로 기다리는가?</strong> 이걸 "폴링(polling)"이라 한다. UART는 한 글자를 실제로 선으로 내보내는 데 시간이 걸린다(115200bps면 한 바이트에 대략 87마이크로초). CPU가 <code>DR</code>에 다음 글자를 너무 빨리 쓰면 이전 글자가 덮어씌워질 수 있다. 그래서 "이전 글자 다 보냈다"는 신호(<code>TXE</code>=1)가 뜰 때까지 CPU가 제자리에서 계속 그 비트만 확인하는 것 — 이게 가장 단순한 동기화 방법이다(더 효율적인 방법은 인터럽트나 DMA, Ch17에서 다룬다).</p>
<p><strong>왜 <code>AFR[1]</code>을 쓰는가 (AFR[0]이 아니라)?</strong> STM32의 GPIO Alternate Function 레지스터는 핀 하나당 4비트를 쓰는데, 32비트 레지스터 하나로는 8개 핀(0~7)밖에 못 담는다. 그래서 핀 0~7은 <code>AFR[0]</code>(AFRL), 핀 8~15는 <code>AFR[1]</code>(AFRH) 두 개로 나눠놨다. PD8/PD9를 쓰니까 당연히 <code>AFR[1]</code>을 써야 하고, 비트 위치 계산도 "핀번호"가 아니라 "핀번호-8"을 기준으로 해야 한다 — 이 계산을 틀리는 게 초보자가 UART/타이머 핀 설정에서 제일 흔히 하는 실수다.</p>
<p><strong>왜 <code>printf</code> 대신 <code>uart_write_string()</code>을 직접 만들었는가?</strong> <code>printf</code>는 C 표준 라이브러리(newlib 등) 안에 있는데, 이 저장소의 make 빌드는 <code>-nostdlib</code>(표준 라이브러리를 링크하지 않음) 옵션을 쓴다. 임베디드에서 표준 라이브러리를 안 쓰는 이유는 크기(수십 KB가 그냥 Flash를 잡아먹음)와 동작 예측 가능성 때문이다. 그래서 이 저장소 전체는 필요한 기능(문자열 출력, 정수→문자열 변환 등)을 직접 몇 줄로 구현한다. CubeIDE(newlib-nano 링크)로 옮기면 <code>__io_putchar()</code> 덕분에 <code>printf</code>도 그대로 쓸 수 있게 만들어뒀다 — 두 세계를 다 지원하는 설계.</p>
<h2>4. 실습 결과</h2>
<p>CubeIDE로 빌드+다운로드+런까지 실제 보드에서 확인 완료 — VCP(115200-8-N-1)로 터미널을 열면 1초 간격으로 문자열이 출력되고 LD1이 같이 토글된다.</p>
<p>검증 결과 (<code>arm-none-eabi-size</code>): text=1168, data=0, bss=2560, 경고 없음.</p>
<h2>5. 시험 대비 핵심 정리</h2>
<ul>
<li>Q. UART가 클럭선 없이 통신 가능한 이유는? → 양쪽이 미리 합의한 Baud rate로 타이밍을 맞춰서 비트를 샘플링하기 때문</li>
<li>Q. <code>BRR</code> 계산에서 <code>baudrate/2</code>를 더하는 이유는? → 정수 나눗셈의 버림 오차를 줄이기 위한 반올림 트릭</li>
<li>Q. <code>TXE</code> 플래그를 폴링하는 이유는? → 이전 바이트 전송이 끝나기 전에 <code>DR</code>에 새 값을 덮어쓰는 걸 막기 위해(동기화)</li>
<li>Q. 왜 이 보드는 USART3를 쓰는가? → NUCLEO-F439ZI(Nucleo-144)는 ST-LINK VCP 회로가 USART2가 아니라 USART3에 연결되도록 설계돼 있어서</li>
<li>Q. AFR[0]과 AFR[1]을 나누는 기준은? → 핀 번호 0~7이면 AFR<a href="https://claude.ai/cowork/AFRL">0</a>, 8~15면 AFR<a href="https://claude.ai/cowork/AFRH">1</a></li>
</ul>
<hr>
<p><strong>네비게이션</strong>: 이전: [[Bare-metal-C-Ch09-TIM|Ch09. TIM]] · [[Bare‐metal-C-Programming|전체 목차]] · 다음: [[Bare-metal-C-Ch11-ADC|Ch11. ADC]]</p></body></html><!--EndFragment-->
</body>
</html># Ch10. UART (Universal Asynchronous Receiver/Transmitter)

> [[Bare-metal-C-00-필수개념|00]] 을 먼저 읽으면 레지스터 직접 조작 방식, volatile, 비트 연산 4종 세트가 왜 나오는지 이해하기 쉽다.

## 이 챕터가 하는 일 (한 줄 요약)

USART3라는 하드웨어 모듈을 설정해서, 1초마다 문자열 하나를 PC로 보내고 LED를 깜빡인다. **PC 쪽에서는 터미널 프로그램(PuTTY 등)을 열어두면 그 문자열이 그대로 보인다.**

## 1. 이론

### UART가 뭔지, 왜 필요한지

UART는 두 장치가 클럭선 없이 데이터를 주고받는 가장 기본적인 시리얼 통신 방식이다. 선이 TX(보내기), RX(받기) 딱 2개뿐이다. 이 챕터는 TX만 쓰는 "보드 → PC" 단방향 로그 출력용 UART다.

**왜 클럭선이 없어도 되는가?** 미리 약속한 속도(Baud rate, 여기선 초당 115200비트)로 양쪽이 똑같이 타이밍을 맞춰서 비트를 하나씩 읽고 쓴다. 그래서 `BRR`(Baud Rate Register)에 정확한 분주값을 넣는 게 핵심이다 — 이 값이 틀리면 타이밍이 어긋나서 글자가 깨져서 온다(흔히 보는 "터미널에 이상한 문자 나온다" 증상의 원인).

### 보드 차이 — 이 챕터에서 제일 중요한 함정

원서(NUCLEO-F411)는 USB로 연결된 ST-LINK가 **USART2**(PA2)에 물려있다고 가정한다. 근데 이 보드(NUCLEO-F439ZI, Nucleo-144 폼팩터)는 회로 설계 자체가 달라서 **USART3**(PD8=TX, PD9=RX)에 물려있다. 원서 코드를 그대로 복붙하면 컴파일은 되지만 **PC에 아무것도 안 뜬다** — 엉뚱한 USART를 초기화했으니까.

| 항목 | 원서 (F411) | 이 보드 (F439ZI) |
|---|---|---|
| VCP가 물린 USART | USART2 | **USART3** |
| TX 핀 | PA2 | **PD8** |
| RX 핀 | PA3 | **PD9** |
| APB1ENR enable 비트 | `USART2EN` (bit17) | `USART3EN` (**bit18**) |
| AFR 레지스터 | `AFR[0]`(AFRL, 핀0~7용) | **`AFR[1]`**(AFRH, 핀8~15용) |

USART3도 USART2와 똑같이 APB1 버스에 물려있고, 이 보드도 `SystemInit()`이 PLL을 안 켜서 APB1 클럭이 16MHz 그대로다 — 그래서 **Baud rate 계산식 자체는 원서와 동일**하다. "핀/레지스터 이름"만 바뀌고 "클럭 계산 로직"은 안 바뀐 전형적인 케이스.

### 핵심 레지스터

| 레지스터 | 역할 |
|---|---|
| `USARTx_SR` | 상태. bit7 `TXE`=송신 데이터 레지스터가 비었다(=다음 글자 넣어도 됨) |
| `USARTx_DR` | 송/수신 데이터 레지스터. 여기에 쓰면 바로 전송 시작 |
| `USARTx_BRR` | Baud Rate Register |
| `USARTx_CR1` | bit3 `TE`=송신 활성화, bit13 `UE`=USART 모듈 자체 활성화 |

### Baud Rate 계산 — 공식이 왜 이 모양인가

```c
BRR = (주변장치클럭 + baudrate/2) / baudrate;
```

순수하게 `클럭/baud`만 하면 정수 나눗셈이라 소수점 아래가 버려져서 **항상 실제값보다 작게** 나온다(버림 오차가 누적). `baudrate/2`를 미리 더해주는 건 "반올림" 트릭이다 — 나눗셈 전에 절반을 더하면 나눈 결과가 반올림한 것과 같아진다. `APB1_CLK=16,000,000`, `baud=115200`일 때 `BRR=(16,000,000+57,600)/115,200 ≈ 139`.

## 2. 코드

### uart.h

```c
#ifndef __UART_H__
#define __UART_H__
#include "stm32f4xx.h"

void uart_init(void);
void uart_write_string(const char *s);

/* newlib-nano(printf)를 링크하는 환경(예: CubeIDE)에서만 쓰인다 */
int __io_putchar(int ch);

#endif
```

### uart.c

```c
#include <stdint.h>
#include "uart.h"

#define GPIODEN         (1U << 3)   /* RCC_AHB1ENR.GPIODEN */
#define USART3EN        (1U << 18)  /* RCC_APB1ENR.USART3EN */

#define DBG_UART_BAUDRATE 115200U
#define SYS_FREQ          16000000U
#define APB1_CLK          SYS_FREQ

#define CR1_TE   (1U << 3)
#define CR1_UE   (1U << 13)
#define SR_TXE   (1U << 7)

static void uart_write(int ch);
static uint16_t compute_uart_bd(uint32_t periph_clk, uint32_t baudrate);
static void uart_set_baudrate(uint32_t periph_clk, uint32_t baudrate);

int __io_putchar(int ch)
{
    uart_write(ch);
    return ch;
}

void uart_init(void)
{
    RCC->AHB1ENR |= GPIODEN;

    /* PD8, PD9를 Alternate Function 모드(10)로 */
    GPIOD->MODER &= ~(0x3UL << (8 * 2));
    GPIOD->MODER |=  (0x2UL << (8 * 2));
    GPIOD->MODER &= ~(0x3UL << (9 * 2));
    GPIOD->MODER |=  (0x2UL << (9 * 2));

    /* 핀 8~15는 AFRH(AFR[1])가 담당, (핀번호-8)*4 위치 */
    GPIOD->AFR[1] &= ~(0xFUL << ((8 - 8) * 4));
    GPIOD->AFR[1] |=  (0x7UL << ((8 - 8) * 4));   /* PD8 -> AF7 */
    GPIOD->AFR[1] &= ~(0xFUL << ((9 - 8) * 4));
    GPIOD->AFR[1] |=  (0x7UL << ((9 - 8) * 4));   /* PD9 -> AF7 */

    RCC->APB1ENR |= USART3EN;
    uart_set_baudrate(APB1_CLK, DBG_UART_BAUDRATE);

    USART3->CR1 = CR1_TE;
    USART3->CR1 |= CR1_UE;
}

static void uart_write(int ch)
{
    while (!(USART3->SR & SR_TXE)) { }
    USART3->DR = (ch & 0xFF);
}

void uart_write_string(const char *s)
{
    while (*s) { uart_write((int)*s++); }
}

static uint16_t compute_uart_bd(uint32_t periph_clk, uint32_t baudrate)
{
    return (uint16_t)((periph_clk + (baudrate / 2U)) / baudrate);
}

static void uart_set_baudrate(uint32_t periph_clk, uint32_t baudrate)
{
    USART3->BRR = compute_uart_bd(periph_clk, baudrate);
}
```

### main.c

```c
#include "gpio.h"
#include "systick.h"
#include "uart.h"

int main(void)
{
    led_init();
    uart_init();

    while (1)
    {
        uart_write_string("Hello from NUCLEO-F439ZI! (USART3, 115200bps)\r\n");
        led_toggle();
        systick_msec_delay(1000);
    }
}
```

## 3. 코드 설명 — "왜 이렇게 쓰는가"

**왜 `uart_init()`은 GPIO 설정부터 하고 USART 활성화는 맨 마지막에 하는가?** 순서가 논리적으로 강제된다: ①GPIO 핀을 UART 전용 모드(AF)로 바꿔야 물리적으로 신호가 나갈 통로가 열린다 → ②USART 모듈에 클럭을 공급해야 레지스터가 반응한다(클럭 없는 주변장치는 레지스터를 써도 씹힌다) → ③Baud rate를 설정한다 → ④마지막에 `TE`/`UE`로 "이제 진짜 켠다"를 한다. 이 순서를 바꾸면(예: 클럭 켜기 전에 BRR을 쓰면) 그 값이 무시되거나 예측 불가능한 동작이 나올 수 있다.

**왜 `while (!(USART3->SR & SR_TXE)) { }` 처럼 빈 루프로 기다리는가?** 이걸 "폴링(polling)"이라 한다. UART는 한 글자를 실제로 선으로 내보내는 데 시간이 걸린다(115200bps면 한 바이트에 대략 87마이크로초). CPU가 `DR`에 다음 글자를 너무 빨리 쓰면 이전 글자가 덮어씌워질 수 있다. 그래서 "이전 글자 다 보냈다"는 신호(`TXE`=1)가 뜰 때까지 CPU가 제자리에서 계속 그 비트만 확인하는 것 — 이게 가장 단순한 동기화 방법이다(더 효율적인 방법은 인터럽트나 DMA, Ch17에서 다룬다).

**왜 `AFR[1]`을 쓰는가 (AFR[0]이 아니라)?** STM32의 GPIO Alternate Function 레지스터는 핀 하나당 4비트를 쓰는데, 32비트 레지스터 하나로는 8개 핀(0~7)밖에 못 담는다. 그래서 핀 0~7은 `AFR[0]`(AFRL), 핀 8~15는 `AFR[1]`(AFRH) 두 개로 나눠놨다. PD8/PD9를 쓰니까 당연히 `AFR[1]`을 써야 하고, 비트 위치 계산도 "핀번호"가 아니라 "핀번호-8"을 기준으로 해야 한다 — 이 계산을 틀리는 게 초보자가 UART/타이머 핀 설정에서 제일 흔히 하는 실수다.

**왜 `printf` 대신 `uart_write_string()`을 직접 만들었는가?** `printf`는 C 표준 라이브러리(newlib 등) 안에 있는데, 이 저장소의 make 빌드는 `-nostdlib`(표준 라이브러리를 링크하지 않음) 옵션을 쓴다. 임베디드에서 표준 라이브러리를 안 쓰는 이유는 크기(수십 KB가 그냥 Flash를 잡아먹음)와 동작 예측 가능성 때문이다. 그래서 이 저장소 전체는 필요한 기능(문자열 출력, 정수→문자열 변환 등)을 직접 몇 줄로 구현한다. CubeIDE(newlib-nano 링크)로 옮기면 `__io_putchar()` 덕분에 `printf`도 그대로 쓸 수 있게 만들어뒀다 — 두 세계를 다 지원하는 설계.

## 4. 실습 결과

CubeIDE로 빌드+다운로드+런까지 실제 보드에서 확인 완료 — VCP(1152[0](https://claude.ai/cowork/AFRL)0-8-N-1)로 터미널을 열면 [1](https://claude.ai/cowork/AFRH)초 간격으로 문자열이 출력되고 LD1이 같이 토글된다.

검증 결과 (`arm-none-eabi-size`): text=1168, data=0, bss=2560, 경고 없음.

## 5. 시험 대비 핵심 정리

- Q. UART가 클럭선 없이 통신 가능한 이유는? → 양쪽이 미리 합의한 Baud rate로 타이밍을 맞춰서 비트를 샘플링하기 때문
- Q. `BRR` 계산에서 `baudrate/2`를 더하는 이유는? → 정수 나눗셈의 버림 오차를 줄이기 위한 반올림 트릭
- Q. `TXE` 플래그를 폴링하는 이유는? → 이전 바이트 전송이 끝나기 전에 `DR`에 새 값을 덮어쓰는 걸 막기 위해(동기화)
- Q. 왜 이 보드는 USART3를 쓰는가? → NUCLEO-F439ZI(Nucleo-144)는 ST-LINK VCP 회로가 USART2가 아니라 USART3에 연결되도록 설계돼 있어서
- Q. AFR[0]과 AFR[1]을 나누는 기준은? → 핀 번호 0~7이면 AFR[0](AFRL), 8~15면 AFR[1](AFRH)

---
**네비게이션**: 이전: [[Bare-metal-C-Ch09-TIM|Ch09. TIM]] · [[Bare‐metal-C-Programming|전체 목차]] · 다음: [[Bare-metal-C-Ch11-ADC|Ch11. ADC]]