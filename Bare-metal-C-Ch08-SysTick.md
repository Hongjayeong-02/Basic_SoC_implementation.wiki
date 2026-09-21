<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Ch08. SysTick</h1><blockquote><p><strong>목표</strong><br>빈 loop delay 대신 Cortex-M4 core의 SysTick timer를 사용해 millisecond 단위 delay를 구현한다.</p></blockquote><hr><h2>1. SysTick이란?</h2><p>SysTick은 STM32 vendor peripheral이 아니라 <strong>ARM Cortex-M core에 포함된 system timer</strong>다.</p><hr><h2>2. SysTick Register</h2>
CMSIS | 역할
-- | --
SysTick->CTRL | Enable / Clock source / Count flag
SysTick->LOAD | Reload value
SysTick->VAL | Current counter
SysTick->CALIB | Calibration

<p>SysTick은 24-bit down counter다.</p><hr><h2>3. 주요 CTRL Bit</h2><pre><code class="language-text">bit 0  ENABLE
bit 1  TICKINT
bit 2  CLKSOURCE
bit 16 COUNTFLAG
</code></pre><p>이번 실습은 polling 방식이므로 <code inline="">TICKINT</code>는 사용하지 않는다.</p><hr><h2>4. 1 ms Reload 계산</h2><p>Project 기록의 system clock은 16 MHz다.</p><pre><code class="language-text">16,000,000 × 0.001
= 16,000 cycles
</code></pre><p>따라서:</p><pre><code class="language-text">LOAD = 16000 - 1
     = 15999
</code></pre><hr><h2>5. COUNTFLAG Polling</h2><pre><code class="language-c">while ((SysTick-&gt;CTRL &amp; CTRL_COUNTFLAG) == 0UL)
{
}
</code></pre><p>Notion에서는 COUNTFLAG를 읽으면 clear되는 SysTick 특성을 핵심 포인트로 정리했다.</p><hr><h2>6. 실제 프로젝트 구조</h2><pre><code class="language-text">Ch08_systick/
├── Inc/
│   ├── gpio.h
│   └── systick.h
└── Src/
    ├── gpio.c
    ├── systick.c
    └── main.c
</code></pre><hr><h2>7. 전체 코드</h2><h3><code inline="">Inc/gpio.h</code></h3><pre><code class="language-c">#ifndef GPIO_H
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
</code></pre><h3><code inline="">Src/main.c</code></h3><pre><code class="language-c">#include "gpio.h"
#include "systick.h"

int main(void)
{
    led_init();

    while (1)
    {
        systick_msec_delay(500);
        led_toggle();
    }
}
</code></pre><hr><h2>8. <code inline="">systick_msec_delay()</code> 동작</h2><pre><code class="language-text">LOAD = 15999
   │
   ▼
VAL = 0
   │
   ▼
CLKSOURCE 설정
   │
   ▼
ENABLE
   │
   ▼
COUNTFLAG polling
   │
   ├─ 1 ms 완료
   │
   └─ delay 횟수만큼 반복
   │
   ▼
SysTick disable
</code></pre><hr><h2>9. 왜 <code inline="">for</code> 안에 <code inline="">while</code>이 있는가?</h2><pre><code class="language-c">systick_msec_delay(500);
</code></pre><p>은 1 ms 완료를 500번 반복해서 500 ms delay를 만든다.</p><hr><h2>10. <code inline="">led_toggle()</code>이 ODR을 쓰는 이유</h2><p>BSRR에는 toggle 기능이 없으므로:</p><pre><code class="language-c">GPIOB-&gt;ODR ^= (1UL &lt;&lt; 0);
</code></pre><p>으로 PB0 bit를 XOR toggle한다.</p><hr><h2>11. Hardware 흐름</h2><pre><code class="language-text">Cortex-M4 Core
      │
      ▼
SysTick 24-bit Counter
      │
      ▼
1 ms COUNTFLAG
      │
      ▼
500회 반복
      │
      ▼
led_toggle()
      │
      ▼
GPIOB ODR bit0
      │
      ▼
LD1 Toggle
</code></pre><hr><h2>12. 실습 기록</h2><p>Notion 기록:</p><pre><code class="language-text">text = 764 bytes
data = 0 bytes
bss  = 2560 bytes
warning 없음
</code></pre><hr><h2>13. 핵심 정리</h2><ul><li><p>SysTick은 Cortex-M core peripheral이다.</p></li><li><p>16 MHz에서 1 ms는 16,000 cycle이다.</p></li><li><p>Reload value는 <code inline="">16000 - 1</code>을 사용한다.</p></li><li><p>COUNTFLAG polling으로 delay를 구현한다.</p></li><li><p>GPIO/TIM 같은 STM32 peripheral과 달리 SysTick은 ARM core 공통 기능이다.</p></li></ul></body></html><!--EndFragment-->
</body>
</html>