<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Ch02. Memory-Mapped Register Access — 메모리 주소로 레지스터 직접 정의</h1>
<h2>1. 목표</h2>
<p>CMSIS나 HAL 없이 <strong>Reference Manual의 주소 정보만 사용해서 GPIO 레지스터를 직접 정의하고 LED를 제어</strong>한다.</p>
<p>핵심은 다음 한 문장이다.</p>
<blockquote>
<p><strong>Peripheral register는 CPU 입장에서 특정 memory address에 배치된 32-bit 값이다.</strong></p>
</blockquote>
<p>이번 실습에서는 NUCLEO-F439ZI의 <strong>LD1(녹색 LED, PB0)</strong> 을 대상으로 한다.</p>
<hr>
<h2>2. 원서와 실제 실습 보드 차이</h2>

항목 | 원서 NUCLEO-F411 | 실습 NUCLEO-F439ZI
-- | -- | --
MCU | STM32F411RE | STM32F439ZI
LED | LD2 / PA5 | LD1 / PB0
GPIO Port | GPIOA | GPIOB
GPIO Clock Enable | RCC_AHB1ENR bit0 | RCC_AHB1ENR bit1
Reference Manual | STM32F411 계열 | RM0090


<p>따라서 원서 코드를 그대로 복사하지 않고 <strong>PB0 기준으로 주소와 bit를 다시 계산</strong>했다.</p>
<hr>
<h2>3. Register 주소 계산</h2>
<p>STM32F4의 peripheral 영역은 <code>0x4000_0000</code>에서 시작한다.</p>
<pre><code class="language-text">PERIPH_BASE
= 0x4000_0000

AHB1PERIPH_BASE
= PERIPH_BASE + 0x0002_0000
= 0x4002_0000
</code></pre>
<p>GPIOB와 RCC의 base address:</p>
<pre><code class="language-text">GPIOB_BASE
= AHB1PERIPH_BASE + 0x0400
= 0x4002_0400

RCC_BASE
= AHB1PERIPH_BASE + 0x3800
= 0x4002_3800
</code></pre>
<p>필요한 register:</p>
<pre><code class="language-text">RCC_AHB1ENR
= RCC_BASE + 0x30
= 0x4002_3830

GPIOB_MODER
= GPIOB_BASE + 0x00
= 0x4002_0400

GPIOB_ODR
= GPIOB_BASE + 0x14
= 0x4002_0414
</code></pre>
<h3>핵심 공식</h3>
<pre><code class="language-text">Register Address = Peripheral Base Address + Register Offset
</code></pre>
<hr>
<h2>4. 구현 순서</h2>
<pre><code class="language-text">RCC_AHB1ENR
     │
     └─ GPIOB clock enable
              │
              ▼
        GPIOB_MODER
              │
              └─ PB0 = General Purpose Output
                       │
                       ▼
                  GPIOB_ODR
                       │
                       └─ PB0 Toggle
                              │
                              ▼
                           LD1 LED
</code></pre>
<h3>Step 1 — GPIOB Clock Enable</h3>
<p><code>RCC_AHB1ENR</code>의 bit1을 <code>1</code>로 설정한다.</p>
<pre><code class="language-c">RCC_AHB1ENR |= GPIOBEN;
</code></pre>
<p>STM32는 사용하지 않는 peripheral의 clock을 차단하는 <strong>clock gating</strong>을 사용하므로, GPIOB를 설정하기 전에 clock을 먼저 활성화해야 한다.</p>
<h3>Step 2 — PB0 Output Mode</h3>
<p><code>GPIOx_MODER</code>는 pin 하나당 2bit를 사용한다.</p>
<pre><code class="language-text">00 : Input
01 : General-purpose output
10 : Alternate function
11 : Analog
</code></pre>
<p>PB0은 MODER의 bit <code>[1:0]</code>을 사용한다.</p>
<p>먼저 2bit field를 <code>00</code>으로 clear한 뒤 <code>01</code>을 설정한다.</p>
<pre><code class="language-c">GPIOB_MODER &amp;= ~(0x3UL &lt;&lt; (0 * 2));
GPIOB_MODER |=  (0x1UL &lt;&lt; (0 * 2));
</code></pre>
<h3>Step 3 — PB0 Toggle</h3>
<p><code>GPIOB_ODR</code>의 bit0은 PB0 output 값과 대응된다.</p>
<pre><code class="language-c">GPIOB_ODR ^= LD1_PIN;
</code></pre>
<p>XOR 연산으로 bit0을 반복해서 뒤집어 LED를 점멸한다.</p>
<hr>
<h2>5. 전체 코드</h2>
<p>실제 <code>Ch02_register/Src/main.c</code>에서 사용한 코드다.</p>
<pre><code class="language-c">#define PERIPH_BASE       (0x40000000UL)
#define AHB1PERIPH_BASE    (PERIPH_BASE + 0x00020000UL)

#define RCC_BASE           (AHB1PERIPH_BASE + 0x3800UL)
#define GPIOB_BASE          (AHB1PERIPH_BASE + 0x0400UL)

#define RCC_AHB1ENR   (*(volatile unsigned int *)(RCC_BASE + 0x30UL))
#define GPIOB_MODER   (*(volatile unsigned int *)(GPIOB_BASE + 0x00UL))
#define GPIOB_ODR     (*(volatile unsigned int *)(GPIOB_BASE + 0x14UL))

#define GPIOBEN       (1UL &lt;&lt; 1)
#define LD1_PIN       (1UL &lt;&lt; 0)

static void delay(volatile unsigned int count)
{
    while (count--) { __asm("nop"); }
}

int main(void)
{
    RCC_AHB1ENR |= GPIOBEN;

    GPIOB_MODER &amp;= ~(0x3UL &lt;&lt; (0 * 2));
    GPIOB_MODER |=  (0x1UL &lt;&lt; (0 * 2));

    while (1)
    {
        GPIOB_ODR ^= LD1_PIN;
        delay(800000);
    }
}
</code></pre>
<hr>
<h2>6. 코드 문법 핵심</h2>
<h3><code>volatile</code></h3>
<pre><code class="language-c">volatile unsigned int
</code></pre>
<p>Hardware register나 delay counter처럼 컴파일러가 임의로 접근을 생략하면 안 되는 대상에 사용한다.</p>
<h3>Register 직접 접근</h3>
<pre><code class="language-c">(*(volatile unsigned int *)ADDRESS)
</code></pre>
<p>해석 순서:</p>
<pre><code class="language-text">ADDRESS
  ↓
해당 숫자를 pointer로 변환
  ↓
volatile unsigned int *
  ↓
* 연산자로 역참조
  ↓
해당 주소의 32-bit register에 직접 접근
</code></pre>
<h3>Bit Set</h3>
<pre><code class="language-c">reg |= (1UL &lt;&lt; n);
</code></pre>
<p>특정 bit를 <code>1</code>로 만든다.</p>
<h3>Bit Clear</h3>
<pre><code class="language-c">reg &amp;= ~(1UL &lt;&lt; n);
</code></pre>
<p>특정 bit를 <code>0</code>으로 만든다.</p>
<h3>Bit Toggle</h3>
<pre><code class="language-c">reg ^= (1UL &lt;&lt; n);
</code></pre>
<p>특정 bit를 <code>0 ↔ 1</code>로 반전한다.</p>
<hr>
<h2>7. Hardware 관점에서 코드 읽기</h2>
<p>예를 들어:</p>
<pre><code class="language-c">GPIOB_ODR ^= LD1_PIN;
</code></pre>
<p>은 단순 C 변수 연산이 아니다.</p>
<pre><code class="language-text">Cortex-M4
   │
   │ Memory-Mapped Write
   ▼
AHB1 Bus
   │
   ▼
GPIOB Peripheral
   │
   ▼
ODR bit0 Toggle
   │
   ▼
PB0 HIGH / LOW
   │
   ▼
LD1 ON / OFF
</code></pre>
<p>즉 <strong>C 코드 → bus transaction → peripheral register → 실제 pin 출력</strong>으로 이어진다.</p>
<hr>
<h2>8. 프로젝트에서 확인한 파일</h2>
<pre><code class="language-text">Ch02_register/
├── Src/
│   ├── main.c
│   ├── syscalls.c
│   └── sysmem.c
├── Startup/
│   └── startup_stm32f439zitx.s
├── STM32F439ZITX_FLASH.ld
└── STM32F439ZITX_RAM.ld
</code></pre>
<p>Chapter 02에서는 핵심 학습 대상이 <code>main.c</code>이며, startup/linker 관련 파일은 이후 Chapter 04에서 별도로 분석한다.</p>
<hr>
<h2>9. 검증 상태</h2>
<ul>
<li>코드 작성: ✅</li>
<li>STM32CubeIDE Build: ✅</li>
<li>ELF 생성: ✅</li>
<li>Register 직접 접근 구조 확인: ✅</li>
</ul>
<blockquote>
<p>Hardware 실기 검증 여부는 실제 보드 테스트 기록에 맞춰 별도로 갱신한다.</p>
</blockquote>
<hr>
<h2>10. 핵심 정리</h2>
<ul>
<li>Memory-Mapped I/O에서는 peripheral register가 memory address에 배치된다.</li>
<li>STM32 peripheral 사용 전에는 RCC를 통해 해당 peripheral clock을 활성화한다.</li>
<li>Register 주소는 <code>Base Address + Offset</code>으로 계산한다.</li>
<li><code>MODER</code>는 GPIO pin의 mode를 설정한다.</li>
<li><code>ODR</code>은 output pin의 실제 HIGH/LOW 상태를 제어한다.</li>
<li><code>volatile</code>은 hardware register 접근에서 필수적으로 이해해야 하는 C qualifier다.</li>
</ul>
<hr>
<p><strong>네비게이션</strong>: 이전: [[Bare-metal-C-Ch01-툴체인설정|Ch01. 툴체인 설정]] · [[Bare‐metal-C-Programming|전체 목차]] · 다음: [[Bare-metal-C-Ch03-빌드과정과-GNU툴체인|Ch03. 빌드 과정과 GNU 툴체인]]</p></body></html><!--EndFragment-->
</body>
</html>