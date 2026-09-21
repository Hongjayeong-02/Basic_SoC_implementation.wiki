<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Ch06. CMSIS</h1><blockquote><p><strong>목표</strong><br>Ch02의 직접 주소/포인터 방식에서 CMSIS peripheral structure 방식으로 전환한다.</p></blockquote><hr><h2>1. CMSIS란?</h2><p>CMSIS는 Cortex-M 기반 MCU software interface를 표준화하는 header/interface 체계다.</p><p>Ch02:</p><pre><code class="language-c">#define GPIOB_ODR (*(volatile unsigned int *)0x40020414UL)
</code></pre><p>Ch06:</p><pre><code class="language-c">GPIOB-&gt;ODR
</code></pre><p>개념적으로 CMSIS는 peripheral register layout을 C structure로 표현한다.</p><pre><code class="language-c">typedef struct
{
    volatile uint32_t MODER;
    volatile uint32_t OTYPER;
    volatile uint32_t OSPEEDR;
    volatile uint32_t PUPDR;
    volatile uint32_t IDR;
    volatile uint32_t ODR;
} GPIO_TypeDef;
</code></pre><p>그리고 base address에 structure pointer를 연결한다.</p><hr><h2>2. 직접 주소 방식과 CMSIS 비교</h2>
항목 | 직접 주소 방식 | CMSIS
-- | -- | --
Register 주소 | 직접 계산 | Header에 정의
표현 | *(volatile uint32_t *)... | GPIOB->MODER
Bit 이름 | 직접 정의 | ST header에 정의
가독성 | 낮음 | 높음
실제 HW access | 동일 | 동일

<p>CMSIS도 여전히 <strong>register 직접 접근</strong>이다.</p><hr><h2>3. 핵심 변화</h2><pre><code class="language-c">RCC-&gt;AHB1ENR |= RCC_AHB1ENR_GPIOBEN;
</code></pre><p>은 Ch02의 direct register write와 같은 의미다.</p><hr><h2>4. 실제 프로젝트 구조</h2><pre><code class="language-text">Ch06_cmsis/
├── Src/
│   └── main.c
├── Startup/
│   └── startup_stm32f439zitx.s
├── STM32F439ZITX_FLASH.ld
└── STM32F439ZITX_RAM.ld
</code></pre><p>공통 startup/linker/syscalls는 Ch04에서 다뤘으므로 Chapter 기능 코드인 <code inline="">main.c</code>를 아래에 전부 기록한다.</p><hr><h2>5. 전체 코드</h2><h3><code inline="">Src/main.c</code></h3><pre><code class="language-c">/*
 * Ch06 - The Common Microcontroller Software Interface Standard (CMSIS)
 */

#include "stm32f4xx.h"   /* STM32F439xx 매크로에 따라 stm32f439xx.h를 자동 포함 */

#define LD1_PIN (1UL &lt;&lt; 0)   /* PB0 = LD1 (녹색) */

static void delay(volatile unsigned int count)
{
    while (count--) { __NOP(); }
}

int main(void)
{
    RCC-&gt;AHB1ENR |= RCC_AHB1ENR_GPIOBEN;

    GPIOB-&gt;MODER &amp;= ~(0x3UL &lt;&lt; (0 * 2));
    GPIOB-&gt;MODER |=  (0x1UL &lt;&lt; (0 * 2));

    while (1)
    {
        GPIOB-&gt;ODR ^= LD1_PIN;
        delay(800000);
    }
}
</code></pre><hr><h2>6. 코드 해석</h2><h3>Header</h3><pre><code class="language-c">#include "stm32f4xx.h"
</code></pre><p>이 header를 통해 <code inline="">RCC</code>, <code inline="">GPIOB</code>, <code inline="">RCC_AHB1ENR_GPIOBEN</code>, <code inline="">__NOP()</code> 등을 사용할 수 있다.</p><h3>GPIOB Clock Enable</h3><pre><code class="language-c">RCC-&gt;AHB1ENR |= RCC_AHB1ENR_GPIOBEN;
</code></pre><h3>PB0 Output Mode</h3><pre><code class="language-c">GPIOB-&gt;MODER &amp;= ~(0x3UL &lt;&lt; (0 * 2));
GPIOB-&gt;MODER |=  (0x1UL &lt;&lt; (0 * 2));
</code></pre><h3>LED Toggle</h3><pre><code class="language-c">GPIOB-&gt;ODR ^= LD1_PIN;
</code></pre><hr><h2>7. Ch02와 비교</h2><pre><code class="language-text">Ch02
주소를 직접 계산
↓
volatile pointer 직접 생성
↓
register access

Ch06
CMSIS header
↓
Peripheral structure
↓
register access
</code></pre><p>실제 hardware access의 의미는 동일하다.</p><hr><h2>8. 실습 기록</h2><p>Notion 기록 기준:</p><ul><li><p>STM32CubeIDE CMSIS include 구성</p></li><li><p>Build / Debug / Run</p></li><li><p>LD1(PB0) 점멸 확인</p></li><li><p><code inline="">.text = 664 bytes</code></p></li></ul><hr><h2>9. 핵심 정리</h2><ul><li><p>CMSIS도 register-level programming이다.</p></li><li><p><code inline="">GPIOB-&gt;MODER</code>는 base address + structure member offset으로 접근한다.</p></li><li><p>직접 pointer 방식보다 가독성과 유지보수성이 좋다.</p></li><li><p>이후 Chapter는 CMSIS 구조체 방식을 기본으로 사용한다.</p></li></ul></body></html><!--EndFragment-->
</body>
</html>