<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Ch10. UART (Universal Asynchronous Receiver/Transmitter)</h1><blockquote><p><strong>한 줄 요약</strong>: NUCLEO-F439ZI의 ST-LINK VCP에 연결된 USART3를 115200 bps로 설정하고, 1초마다 문자열을 PC 터미널로 출력한다.</p></blockquote><h2>1. 핵심 이론</h2><p>UART는 별도의 clock line 없이 TX/RX 선으로 데이터를 주고받는 비동기 직렬 통신이다. 양쪽 장치가 같은 baud rate를 사용해야 하므로 baud-rate 설정이 중요하다.</p><h3>원서 보드와 F439ZI의 차이</h3>
항목 | 원서 NUCLEO-F411 | NUCLEO-F439ZI 실습
-- | -- | --
ST-LINK VCP | USART2 | USART3
TX | PA2 | PD8
RX | PA3 | PD9
Clock enable | USART2EN | USART3EN, APB1ENR bit18
Alternate Function | AF7 | AF7
AFR | PA2/3 → AFR[0] | PD8/9 → AFR[1]

<h3>Baud rate</h3><p>Notion과 실제 코드에서는:</p><pre><code class="language-c">(periph_clk + baudrate / 2U) / baudrate
</code></pre><p>형태로 정수 나눗셈의 반올림을 구현한다.</p><pre><code class="language-text">APB1 clock = 16 MHz
baud       = 115200
BRR        ≈ 139
</code></pre><h3>Polling 송신</h3><pre><code class="language-c">while (!(USART3-&gt;SR &amp; SR_TXE)) { }
USART3-&gt;DR = data;
</code></pre><p>CPU가 <code inline="">TXE</code>가 set될 때까지 기다린 뒤 다음 byte를 DR에 쓴다.</p><h2>2. 동작 흐름</h2><pre><code class="language-text">GPIOD clock enable
      │
      ▼
PD8 / PD9 → Alternate Function
      │
      ▼
AF7 → USART3
      │
      ▼
USART3 clock enable
      │
      ▼
BRR = 115200 bps 설정
      │
      ▼
TE + UE enable
      │
      ▼
TXE polling
      │
      ▼
DR write
      │
      ▼
ST-LINK VCP → PC terminal
</code></pre><h2>3. 실제 프로젝트 구조</h2><pre><code class="language-text">
Ch10_uart/

├── Inc/gpio.h

├── Src/gpio.c

├── Inc/systick.h

├── Src/systick.c

├── Inc/uart.h

├── Src/uart.c

├── Src/main.c

</code></pre><blockquote><p><code inline="">syscalls.c</code>, <code inline="">sysmem.c</code>, startup file, linker script, CubeIDE metadata/build output은 Ch04에서 다룬 공통 기반이므로 이 페이지에서는 반복하지 않는다. 아래에는 이 chapter 기능 구현에 직접 사용한 source/header를 전부 기록한다.</p></blockquote><h2>4. 전체 코드</h2><h3><code inline="">Inc/gpio.h</code></h3><pre><code class="language-c">#ifndef GPIO_H
#define GPIO_H

#include &lt;stdbool.h&gt;

/* ---- LED (PB0, LD1 녹색) ---- */
void led_init(void);
void led_on(void);
void led_off(void);

/* ---- Push Button (PC13, B1) ---- */
void button_init(void);
bool get_btn_state(void);

void led_toggle(void);   /* Ch08에서 추가 */

#endif /* GPIO_H */
</code></pre><h3><code inline="">Src/gpio.c</code></h3><pre><code class="language-c">#include "stm32f4xx.h"
#include "gpio.h"

#define LED_PIN    0U   /* PB0 = LD1 (녹색) */
#define BTN_PIN    13U  /* PC13 = B1 */

void led_init(void)
{
    RCC-&gt;AHB1ENR |= RCC_AHB1ENR_GPIOBEN;

    GPIOB-&gt;MODER &amp;= ~(0x3UL &lt;&lt; (LED_PIN * 2));
    GPIOB-&gt;MODER |=  (0x1UL &lt;&lt; (LED_PIN * 2));
}

void led_on(void)
{
    GPIOB-&gt;BSRR = (1UL &lt;&lt; LED_PIN);        /* Set */
}

void led_off(void)
{
    GPIOB-&gt;BSRR = (1UL &lt;&lt; (LED_PIN + 16)); /* Reset */
}

void button_init(void)
{
    RCC-&gt;AHB1ENR |= RCC_AHB1ENR_GPIOCEN;

    GPIOC-&gt;MODER &amp;= ~(0x3UL &lt;&lt; (BTN_PIN * 2));  /* Input */
    GPIOC-&gt;PUPDR &amp;= ~(0x3UL &lt;&lt; (BTN_PIN * 2));  /* No pull (보드가 자체 처리) */
}

bool get_btn_state(void)
{
    return (GPIOC-&gt;IDR &amp; (1UL &lt;&lt; BTN_PIN)) != 0U;  /* active-HIGH */
}

void led_toggle(void)
{
    GPIOB-&gt;ODR ^= (1UL &lt;&lt; 0);  /* PB0 = LD1 */
}
</code></pre><h3><code inline="">Inc/systick.h</code></h3><pre><code class="language-c">#ifndef SYSTICK_H_
#define SYSTICK_H_

#include &lt;stdint.h&gt;
#include "stm32f4xx.h"

void systick_msec_delay(uint32_t delay);

#endif /* SYSTICK_H_ */
</code></pre><h3><code inline="">Src/systick.c</code></h3><pre><code class="language-c">#include "systick.h"

#define CTRL_ENABLE     (1UL &lt;&lt; 0)
#define CTRL_CLKSRC     (1UL &lt;&lt; 2)
#define CTRL_COUNTFLAG  (1UL &lt;&lt; 16)

/* 코어클럭 16MHz(기본 HSI) 기준 1ms당 클럭 사이클 수 */
#define ONE_MSEC_LOAD   16000UL

void systick_msec_delay(uint32_t delay)
{
    SysTick-&gt;LOAD = ONE_MSEC_LOAD - 1UL;
    SysTick-&gt;VAL  = 0UL;
    SysTick-&gt;CTRL = CTRL_CLKSRC;
    SysTick-&gt;CTRL |= CTRL_ENABLE;

    for (uint32_t i = 0; i &lt; delay; i++)
    {
        while ((SysTick-&gt;CTRL &amp; CTRL_COUNTFLAG) == 0UL) { }
    }

    SysTick-&gt;CTRL = 0UL;
}
</code></pre><h3><code inline="">Inc/uart.h</code></h3><pre><code class="language-c">#ifndef __UART_H__
#define __UART_H__

#include "stm32f4xx.h"

void uart_init(void);
void uart_write_string(const char *s);
int __io_putchar(int ch);

#endif
</code></pre><h3><code inline="">Src/uart.c</code></h3><pre><code class="language-c">#include &lt;stdint.h&gt;
#include "uart.h"

#define GPIODEN    (1U &lt;&lt; 3)
#define USART3EN   (1U &lt;&lt; 18)

#define DBG_UART_BAUDRATE 115200U
#define SYS_FREQ           16000000U
#define APB1_CLK           SYS_FREQ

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

    GPIOD-&gt;MODER &amp;= ~(0x3UL &lt;&lt; (8 * 2));
    GPIOD-&gt;MODER |=  (0x2UL &lt;&lt; (8 * 2));
    GPIOD-&gt;MODER &amp;= ~(0x3UL &lt;&lt; (9 * 2));
    GPIOD-&gt;MODER |=  (0x2UL &lt;&lt; (9 * 2));

    GPIOD-&gt;AFR[1] &amp;= ~(0xFUL &lt;&lt; 0);
    GPIOD-&gt;AFR[1] |=  (0x7UL &lt;&lt; 0);   /* PD8 -&gt; AF7 (USART3_TX) */
    GPIOD-&gt;AFR[1] &amp;= ~(0xFUL &lt;&lt; 4);
    GPIOD-&gt;AFR[1] |=  (0x7UL &lt;&lt; 4);   /* PD9 -&gt; AF7 (USART3_RX) */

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
    while (*s) uart_write((int)*s++);
}

static uint16_t compute_uart_bd(uint32_t periph_clk, uint32_t baudrate)
{
    return (uint16_t)((periph_clk + (baudrate / 2U)) / baudrate);
}

static void uart_set_baudrate(uint32_t periph_clk, uint32_t baudrate)
{
    USART3-&gt;BRR = compute_uart_bd(periph_clk, baudrate);
}
</code></pre><h3><code inline="">Src/main.c</code></h3><pre><code class="language-c">#include "gpio.h"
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
</code></pre><h2>5. 실습 결과</h2><p>Notion 기록 기준 실제 보드 검증 완료.</p><ul><li><p>STM32CubeIDE build/download/run 완료</p></li><li><p>VCP를 <code inline="">115200-8-N-1</code>로 열어 문자열 출력 확인</p></li><li><p>1초마다 문자열 출력과 LD1 toggle 확인</p></li></ul><pre><code class="language-text">text = 1168 bytes
data = 0 bytes
bss  = 2560 bytes
warning 없음
</code></pre><h2>6. 핵심 정리</h2><ul><li><p>F439ZI VCP는 USART3 PD8/PD9를 사용한다.</p></li><li><p>GPIO Alternate Function 설정 후 USART clock/BRR/TE/UE를 설정한다.</p></li><li><p>TXE polling 후 DR에 byte를 기록한다.</p></li></ul></body></html><!--EndFragment-->
</body>
</html>