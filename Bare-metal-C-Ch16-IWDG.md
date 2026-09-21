<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Ch16. Independent Watchdog (IWDG)</h1><blockquote><p><strong>한 줄 요약</strong>: 정상 동작 중 IWDG를 주기적으로 reload하고, B1을 누르면 reload를 중단해 약 4초 뒤 hardware reset을 유도한다.</p></blockquote><h2>1. 핵심 이론</h2><p>Watchdog Timer는 software가 정상적으로 동작하고 있음을 주기적인 reload로 확인하고, 일정 시간 동안 reload되지 않으면 system reset을 발생시키는 안전장치다.</p><p>IWDG는 LSI를 사용하므로 main clock과 독립적으로 동작한다.</p><h3>Key Register</h3>
Key | 의미
-- | --
0xCCCC | IWDG 시작
0xAAAA | Counter reload
0x5555 | PR/RLR write access enable

<h3>Timeout 계산</h3><p>Notion 기록의 최종 설정:</p><pre><code class="language-text">Prescaler = /32
RLR       = 0xFFF
LSI       ≈ 32 kHz

Timeout ≈ (32 × 4096) / 32000
        ≈ 4.1 s
</code></pre><h3>Reset source 확인</h3><p>IWDG reset 이후:</p><pre><code class="language-c">RCC-&gt;CSR &amp; RCC_CSR_IWDGRSTF
</code></pre><p>로 직전 reset 원인을 확인하고 <code inline="">RMVF</code>로 flag를 clear한다.</p><h2>2. 동작 흐름</h2><pre><code class="language-text">iwdg_init()
   │
   ├─ 0xCCCC → start
   ├─ 0x5555 → unlock
   ├─ PR=/32
   ├─ RLR=0xFFF
   ├─ PVU/RVU wait
   └─ 0xAAAA → reload
           │
           ▼
       main loop
           │
   B1 not pressed?
      │        │
     Yes      No
      │        │
      ▼        ▼
  reload     reload 중단
  LED toggle    │
                 ▼
           timeout ≈4 s
                 │
                 ▼
          Hardware Reset
                 │
                 ▼
          IWDGRSTF 확인
</code></pre><h2>3. 실제 프로젝트 구조</h2><pre><code class="language-text">
Ch16_iwdg/

├── Inc/gpio.h

├── Src/gpio.c

├── Inc/gpio_exti.h

├── Src/gpio_exti.c

├── Inc/iwdg.h

├── Src/iwdg.c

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
</code></pre><h3><code inline="">Inc/iwdg.h</code></h3><pre><code class="language-c">#ifndef IWDG_H__
#define IWDG_H__

#include &lt;stdint.h&gt;
#include "stm32f4xx.h"

#define IWDG_KEY_RELOAD 0x0000AAAAU

void iwdg_init(void);

#endif
</code></pre><h3><code inline="">Src/iwdg.c</code></h3><pre><code class="language-c">#include "iwdg.h"

#define IWDG_KEY_ENABLE            0x0000CCCCU
#define IWDG_KEY_WR_ACCESS_ENABLE  0x00005555U
#define IWDG_PRESCALER_32          0x00000003U   /* /256(0x6) -&gt; /32로 변경 */
#define IWDG_RELOAD_VAL            0xFFFU

static uint8_t isIwdg_ready(void);

void iwdg_init(void)
{
    IWDG-&gt;KR = IWDG_KEY_ENABLE;
    IWDG-&gt;KR = IWDG_KEY_WR_ACCESS_ENABLE;
    IWDG-&gt;PR = IWDG_PRESCALER_32;   /* /4 -&gt; /32로 변경, 타임아웃 ≈ 4초 */
    IWDG-&gt;RLR = IWDG_RELOAD_VAL;
    while (isIwdg_ready() != 1U) {}
    IWDG-&gt;KR = IWDG_KEY_RELOAD;
}

static uint8_t isIwdg_ready(void)
{
    return (uint8_t)((READ_BIT(IWDG-&gt;SR, IWDG_SR_PVU | IWDG_SR_RVU) == 0U) ? 1U : 0U);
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
#include "iwdg.h"

extern void uart_init(void);

uint8_t g_btn_press;

static void check_reset_source(void);

int main(void)
{
    uart_init();
    led_init();
    pc13_exti_init();

    check_reset_source();

    iwdg_init();

    while (1)
    {
        if (g_btn_press != 1U)
        {
            IWDG-&gt;KR = IWDG_KEY_RELOAD;
            led_toggle();

            for (volatile int i = 0; i &lt; 90000; i++) {}
        }
    }
}

static void check_reset_source(void)
{
    if ((RCC-&gt;CSR &amp; RCC_CSR_IWDGRSTF) == RCC_CSR_IWDGRSTF)
    {
        RCC-&gt;CSR = RCC_CSR_RMVF;

        led_on();
        printf("RESET was caused by IWDG.....\r\n");

        while (g_btn_press != 1U) {}
        g_btn_press = 0U;
    }
}

static void exti_callback(void)
{
    g_btn_press = 1U;
}

void EXTI15_10_IRQHandler(void)
{
    if ((EXTI-&gt;PR &amp; LINE13) != 0)
    {
        EXTI-&gt;PR |= LINE13;
        exti_callback();
    }
}
</code></pre><h2>5. 실습 결과 및 문제 해결</h2><p>Notion에는 이 chapter에서 실제로 만난 <strong>무한 재리셋 문제</strong>가 기록되어 있다.</p><p>초기 원서 설정 <code inline="">/4</code>에서는 timeout이 약 0.5초라, IWDG reset 직후 메시지를 확인하고 button을 다시 누르기 전에 watchdog가 다시 timeout되어 reset이 반복되었다.</p><p>조정 과정:</p><pre><code class="language-text">/4    → 약 0.5 s : 너무 짧음, 재리셋 반복
/256  → 약 33 s  : 너무 김
/32   → 약 4.1 s : 최종 사용
</code></pre><p>최종 실제 보드 검증:</p><ul><li><p>정상 상태에서 LD1 toggle</p></li><li><p>B1 누름 → reload 중단</p></li><li><p>약 4초 후 hardware reset</p></li><li><p>UART에 <code inline="">RESET was caused by IWDG.....</code> 1회 출력</p></li><li><p>button 입력 후 다음 cycle 진행</p></li></ul><pre><code class="language-text">text = 1536 bytes
data = 0 bytes
bss  = 2568 bytes
warning 없음
</code></pre><h3>코드 확인 메모</h3><p>현재 첨부 ZIP의 <code inline="">g_btn_press</code>는 ISR과 <code inline="">main()</code>이 공유하지만 <code inline="">volatile</code> 없이 <code inline="">uint8_t</code>로 선언되어 있다. 이 Wiki에서는 실제 소스를 그대로 기록한다.</p><h2>6. 핵심 정리</h2><ul><li><p>IWDG는 LSI 기반 독립 watchdog이다.</p></li><li><p>정상 실행 시 0xAAAA reload를 반복하고 중단되면 timeout reset이 발생한다.</p></li><li><p>실기에서 timeout을 /32 약 4.1초로 조정해 재리셋 문제를 해결했다.</p></li></ul></body></html><!--EndFragment-->
</body>
</html>