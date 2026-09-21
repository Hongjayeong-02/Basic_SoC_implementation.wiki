<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Ch06. CMSIS</h1>
<blockquote>
<p>([[Bare-metal-C-00-필수개념|00 참고]]) Ch02에서 손으로 만들던 <code>#define REG (*(volatile...)0x...)</code> 매크로 방식을, ST가 공식 배포하는 <strong>CMSIS 구조체 기반</strong> 방식으로 전환하는 챕터. Ch07부터는 이 CMSIS 방식이 기본이 된다.</p>
</blockquote>
<h2>1. 이론</h2>
<h3>1.1 CMSIS란 무엇인가</h3>
<p>CMSIS(Cortex Microcontroller Software Interface Standard)는 ARM과 칩 벤더(여기선 ST)가 함께 정의한 <strong>표준 헤더 집합</strong>이다. 핵심은 각 주변장치를 "구조체 타입"으로 정의해두고, 그 구조체 포인터를 주변장치 베이스 주소에 고정시켜둔다는 아이디어다.</p>
<pre><code class="language-c">typedef struct {
    __IO uint32_t MODER;    /* offset 0x00 */
    __IO uint32_t OTYPER;   /* offset 0x04 */
    __IO uint32_t OSPEEDR;  /* offset 0x08 */
    __IO uint32_t PUPDR;    /* offset 0x0C */
    __IO uint32_t IDR;      /* offset 0x10 */
    __IO uint32_t ODR;      /* offset 0x14 */
    ...
} GPIO_TypeDef;

#define GPIOB ((GPIO_TypeDef *)0x40020400UL)
</code></pre>
<p>구조체 멤버가 선언된 순서가 실제 레지스터 오프셋 순서와 정확히 일치하므로, C 컴파일러의 구조체 멤버 오프셋 계산 규칙이 자동으로 올바른 주소를 만들어준다. <code>GPIOB-&gt;MODER</code>는 결국 <code>*(volatile uint32_t*)(0x40020400 + 0x00)</code>와 정확히 같은 코드로 컴파일된다.</p>
<h3>1.2 바뀐 것 vs 안 바뀐 것</h3>

  | Ch02 (직접 매크로) | Ch06 (CMSIS)
-- | -- | --
실제 링크되는 명령어 | 동일 | 동일
레지스터 이름을 누가 정의 | 사용자 직접 | ST가 미리 정의(GPIO_TypeDef, RCC_AHB1ENR_GPIOBEN 등)
데이터시트/RM0090와 이름 일치 | 사용자가 직접 맞춰야 함 | 기본적으로 일치
다른 STM32 칩으로 포팅 | 주소 다시 계산 | -> 방식 그대로 재사용 가능


<h2>2. 코드</h2>
<pre><code class="language-c">#include "stm32f4xx.h"   /* STM32F439xx 매크로에 따라 stm32f439xx.h를 자동 포함 */

#define LD1_PIN (1UL &lt;&lt; 0)   /* PB0 = LD1 (녹색) */

static void delay(volatile unsigned int count)
{
    while (count--) { __NOP(); }
}

int main(void)
{
    /* RCC-&gt;AHB1ENR |= (1UL &lt;&lt; 1) 과 완전히 동일 -- 이름이 붙었을 뿐 */
    RCC-&gt;AHB1ENR |= RCC_AHB1ENR_GPIOBEN;

    GPIOB-&gt;MODER &amp;= ~(0x3UL &lt;&lt; (0 * 2));
    GPIOB-&gt;MODER |=  (0x1UL &lt;&lt; (0 * 2));

    while (1)
    {
        GPIOB-&gt;ODR ^= LD1_PIN;
        delay(800000);
    }
}
</code></pre>
<h2>3. 코드 설명</h2>
<ul>
<li><code>#include "stm32f4xx.h"</code> 하나만으로 <code>RCC</code>, <code>GPIOB</code> 같은 구조체 포인터와 <code>RCC_AHB1ENR_GPIOBEN</code> 같은 비트 매크로가 다 뒤따라온다 (내부적으로 <code>STM32F439xx</code> 매크로를 보고 <code>stm32f439xx.h</code>를 포함하는 구조).</li>
<li><code>RCC-&gt;AHB1ENR |= RCC_AHB1ENR_GPIOBEN;</code>은 "GPIOB 클럭을 켜라"를 "AHB1ENR의 GPIOBEN 비트를 설정하라"로 이름으로 읽힌다 — Ch02의 <code>RCC_AHB1ENR |= GPIOBEN</code>과 동작은 100% 동일하다.</li>
<li>나머지(<code>MODER</code> 설정, <code>ODR</code> 토글, <code>delay</code>)는 Ch02와 로직이 완전히 같다 — 바뀐 건 레지스터 표현법뿐.</li>
</ul>
<h2>4. STM32CubeIDE에서 확인한 절차 (참고)</h2>
<ol>
<li><code>common/cmsis/CMSIS</code> 전체를 프로젝트에 복사 (<code>Include/</code>, <code>Device/ST/STM32F4xx/Include/</code>)</li>
<li>Project Properties → C/C++ Build → Settings → Include paths에 두 경로 추가</li>
<li><code>Src/main.c</code>를 본 챕터 <code>main.c</code>로 교체</li>
<li>Build → Debug → Run: LD1(PB0, 녹색) 정상 점멸 확인</li>
</ol>
<h2>5. 시험 대비 핵심 정리</h2>
<ul>
<li><strong>Q. CMSIS 도입으로 실제 어셈블리 명령어가 바뀌는가?</strong> → 아니다. <code>GPIOB-&gt;MODER</code>와 직접 주소 캐스팅은 동일한 명령어로 컴파일된다</li>
<li><strong>Q. CMSIS 헤더가 주는 가장 큰 이점은?</strong> → 데이터시트/레퍼런스 매뉴얼과 이름이 일치, 타 STM32로 이식 용이, IDE 자동완성 가능</li>
<li><strong>Q. Ch06부터 바이너리가 커지는 이유는?</strong> → CMSIS 자체가 아니라 이번에 함께 켜진 하드웨어 FPU ABI, 전체 벡터테이블, <code>SystemInit()</code> 링크 때문</li>
</ul>
<hr>
<p><strong>네비게이션</strong>: 이전: [[Bare-metal-C-Ch05-Make빌드시스템|Ch05. Make 빌드 시스템]] · [[Bare‐metal-C-Programming|전체 목차]] · 다음: [[Bare-metal-C-Ch07-GPIO|Ch07. GPIO]]</p></body></html><!--EndFragment-->
</body>
</html>