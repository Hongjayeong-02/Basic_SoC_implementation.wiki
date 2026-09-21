<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Ch14. 외부 인터럽트 (EXTI)</h1><blockquote><p><strong>한 줄 요약</strong>: B1(PC13)을 polling하지 않고 EXTI13 + NVIC interrupt로 처리해 LED toggle과 UART message 출력을 수행한다.</p></blockquote><h2>1. 핵심 이론</h2><p>Polling은 CPU가 상태를 계속 반복해서 읽는다. Interrupt 방식에서는 이벤트가 발생했을 때만 CPU가 ISR로 진입한다.</p><h3>핵심 용어</h3><ul><li><p><strong>ISR</strong>: Interrupt Service Routine</p></li><li><p><strong>IVT</strong>: Interrupt Vector Table</p></li><li><p><strong>NVIC</strong>: Cortex-M interrupt controller</p></li><li><p><strong>EXTI</strong>: STM32 external interrupt/event controller</p></li></ul><h3>EXTI line과 GPIO port</h3><p>EXTI는 pin number 기준으로 line이 정해진다.</p><pre><code class="language-text">PA13
PB13
PC13
...
   └─ 모두 EXTI13 후보
</code></pre><p>어느 port의 pin을 EXTI13에 연결할지는 <code inline="">SYSCFG-&gt;EXTICR[]</code>로 선택한다.</p><h3>F439ZI 버튼 극성</h3><p>Notion 기록에서는 NUCLEO-F439ZI B1을 active-HIGH로 정리했다.</p><pre><code class="language-text">버튼 안 누름 : Low
버튼 누름    : High
</code></pre><p>따라서:</p><pre><code class="language-text">Low → High
= Rising Edge
= EXTI-&gt;RTSR
</code></pre><p>을 사용한다.</p><h3>핵심 register</h3>
Register | 역할
-- | --
SYSCFG->EXTICR[3] | EXTI13을 Port C에 연결
EXTI->IMR | interrupt mask
EXTI->RTSR | rising-edge trigger
EXTI->PR | pending flag
NVIC | EXTI15_10_IRQn enable

<p><code inline="">EXTI10 ~ EXTI15</code>는 하나의 <code inline="">EXTI15_10_IRQHandler()</code>를 공유하므로 ISR 안에서 <code inline="">PR</code>을 확인해야 한다.</p><h2>2. 동작 흐름</h2><pre><code class="language-text">B1 / PC13
   │ Rising Edge
   ▼
EXTI13
   │
   ▼
NVIC
   │
   ▼
EXTI15_10_IRQHandler()
   │
   ├─ PR13 clear
   ▼
exti_callback()
   │
   ├─ UART message
   └─ LD1 toggle
</code></pre><h2>3. 실제 프로젝트 구조</h2><pre><code class="language-text">
Ch14_exti/

├── Inc/gpio.h

├── Src/gpio.c

├── Inc/gpio_exti.h

├── Src/gpio_exti.c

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
</code></pre><h3><code inline="">Inc/gpio_exti.h</code></h3><pre><code class="language-c">#ifndef GPIO_EXTI_H__
#define GPIO_EXTI_H__

#include &lt;stdint.h&gt;
#include "stm32f4xx.h"

#define LINE13 (1U &lt;&lt; 13)

void pc13_exti_init(void);

#endif
</code></pre><h3><code inline="">Src/gpio_exti.c</code></h3><pre><code class="language-c">#include "gpio_exti.h"

#define GPIOCEN   (1U &lt;&lt; 2)
#define SYSCFGEN  (1U &lt;&lt; 14)

void pc13_exti_init(void)
{
    __disable_irq();

    RCC-&gt;AHB1ENR |= GPIOCEN;

    GPIOC-&gt;MODER &amp;= ~(1U &lt;&lt; 26);
    GPIOC-&gt;MODER &amp;= ~(1U &lt;&lt; 27);

    RCC-&gt;APB2ENR |= SYSCFGEN;

    /* EXTI13 -&gt; PORTC */
    SYSCFG-&gt;EXTICR[3] |= (1U &lt;&lt; 5);

    EXTI-&gt;IMR |= (1U &lt;&lt; 13);

    /* 이 보드는 B1이 active-HIGH라 Rising-edge (원서는 FTSR/active-LOW) */
    EXTI-&gt;RTSR |= (1U &lt;&lt; 13);

    NVIC_EnableIRQ(EXTI15_10_IRQn);

    __enable_irq();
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
</code></pre><h3><code inline="">Src/main.c</code></h3><pre><code class="language-c">#include &lt;stdio.h&gt;
#include "gpio.h"
#include "gpio_exti.h"

extern void uart_init(void);

int main(void)
{
    uart_init();
    led_init();
    pc13_exti_init();

    while (1)
    {
        /* 인터럽트만으로 동작 — 폴링 없음 */
    }
}

static void exti_callback(void)
{
    printf("BTN Pressed...\r\n");
    led_toggle();
}

void EXTI15_10_IRQHandler(void)
{
    if ((EXTI-&gt;PR &amp; LINE13) != 0)
    {
        EXTI-&gt;PR |= LINE13;
        exti_callback();
    }
}
</code></pre><h2>5. 실습 결과</h2><p>Notion 기록 기준 실제 보드 검증 완료.</p><ul><li><p>B1을 누를 때마다 LD1 toggle</p></li><li><p>Terminal에 <code inline="">BTN Pressed...</code> 출력</p></li><li><p>polling 없이 interrupt 기반으로 동작</p></li></ul><pre><code class="language-text">text = 1272 bytes
data = 0 bytes
bss  = 2560 bytes
warning 없음
</code></pre><h2>6. 핵심 정리</h2><ul><li><p>EXTI는 pin number 기준 line을 사용하고 port는 SYSCFG에서 선택한다.</p></li><li><p>F439ZI B1은 active-HIGH 기록에 따라 Rising Edge를 사용한다.</p></li><li><p>ISR에서는 pending flag를 처리하고 callback으로 동작을 분리했다.</p></li></ul></body></html><!--EndFragment-->
</body>
</html>