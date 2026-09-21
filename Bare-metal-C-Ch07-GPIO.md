<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Ch07. GPIO</h1><blockquote><p><strong>목표</strong><br>GPIO code를 <code inline="">gpio.c</code> / <code inline="">gpio.h</code>로 모듈화하고, PB0 LED 출력과 PC13 Button 입력을 구현한다.</p></blockquote><hr><h2>1. 사용 Pin</h2>
기능 | Pin
-- | --
LD1 Green LED | PB0
B1 User Button | PC13

<hr><h2>3. <code inline="">BSRR</code>를 사용하는 이유</h2><pre><code class="language-c">GPIOB-&gt;BSRR = (1UL &lt;&lt; LED_PIN);
</code></pre><p>은 read 없이 한 번의 write로 pin을 set한다.</p><pre><code class="language-text">bit  0~15 : Set
bit 16~31 : Reset
</code></pre><p>PB0:</p><pre><code class="language-c">GPIOB-&gt;BSRR = (1UL &lt;&lt; 0);
GPIOB-&gt;BSRR = (1UL &lt;&lt; 16);
</code></pre><hr><h2>4. 모듈화</h2><pre><code class="language-text">main.c  → 무엇을 할지
gpio.c  → GPIO를 어떻게 제어할지
gpio.h  → 외부에 공개할 interface
</code></pre><hr><h2>5. 실제 프로젝트 구조</h2><pre><code class="language-text">Ch07_gpio/
├── Inc/
│   └── gpio.h
└── Src/
    ├── gpio.c
    └── main.c
</code></pre><hr><h2>6. 전체 코드</h2><h3><code inline="">Inc/gpio.h</code></h3><pre><code class="language-c">#ifndef GPIO_H
#define GPIO_H

#include &lt;stdbool.h&gt;

/* ---- LED (PB0, LD1 녹색) ---- */
void led_init(void);
void led_on(void);
void led_off(void);

/* ---- Push Button (PC13, B1) ---- */
void button_init(void);
bool get_btn_state(void);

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
</code></pre><h3><code inline="">Src/main.c</code></h3><pre><code class="language-c">#include "gpio.h"

int main(void)
{
    bool btn_state;

    led_init();
    button_init();

    while (1)
    {
        btn_state = get_btn_state();

        if (btn_state)
        {
            led_on();
        }
        else
        {
            led_off();
        }
    }
}
</code></pre><hr><h2>7. 코드 동작</h2><h3><code inline="">led_init()</code></h3><p>GPIOB clock을 켜고 PB0을 output으로 설정한다.</p><h3><code inline="">led_on()</code></h3><pre><code class="language-c">GPIOB-&gt;BSRR = (1UL &lt;&lt; LED_PIN);
</code></pre><h3><code inline="">led_off()</code></h3><pre><code class="language-c">GPIOB-&gt;BSRR = (1UL &lt;&lt; (LED_PIN + 16));
</code></pre><h3><code inline="">button_init()</code></h3><p>GPIOC clock을 켜고 PC13을 input/no-pull로 설정한다.</p><h3><code inline="">get_btn_state()</code></h3><pre><code class="language-c">return (GPIOC-&gt;IDR &amp; (1UL &lt;&lt; BTN_PIN)) != 0U;
</code></pre><p>PC13 input 상태를 boolean으로 반환한다.</p><hr><h2>8. Hardware 흐름</h2><pre><code class="language-text">B1
 │
 ▼
PC13
 │
 ▼
GPIOC-&gt;IDR
 │
 ▼
get_btn_state()
 │
 ├─ true  → led_on()
 │
 └─ false → led_off()
              │
              ▼
         GPIOB-&gt;BSRR
              │
              ▼
             PB0
              │
              ▼
             LD1
</code></pre><hr><h2>9. 실습 기록</h2><p>Notion 기록:</p><pre><code class="language-text">text = 800 bytes
data = 0 bytes
bss  = 2560 bytes
</code></pre><hr><h2>10. 핵심 정리</h2><ul><li><p>GPIO input은 <code inline="">IDR</code>로 읽는다.</p></li><li><p>출력 set/reset은 <code inline="">BSRR</code>로 처리할 수 있다.</p></li><li><p>B1(PC13)은 project 기록상 active-HIGH다.</p></li><li><p>이 Chapter부터 peripheral driver를 <code inline="">.c/.h</code>로 분리한다.</p></li></ul></body></html><!--EndFragment-->
</body>
</html>