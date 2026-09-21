<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Ch08. SysTick 타이머</h1>
<blockquote>
<p>([[Bare-metal-C-00-필수개념|00 참고]]) Ch02~07에서 "빈 루프 카운트" 방식으로 지연을 만들었다면, 이 챕터부터는 <strong>Arm Cortex-M 코어 내장 SysTick 타이머</strong>로 정확한 밀리초 단위 지연을 만든다.</p>
</blockquote>
<h2>1. 이론</h2>
<h3>1.1 SysTick이 특별한 이유</h3>
<p>SysTick은 GPIO/RCC처럼 ST가 만든 벤더 주변장치가 아니라 <strong>Cortex-M 코어 자체에 내장된 기능</strong>이다. 그래서 STM32든 다른 회사의 Cortex-M 칩이든 코드가 그대로 이식된다 — "벤더 종속" vs "코어 공통"의 첫 번째 사례.</p>
<h3>1.2 SysTick 레지스터 (24비트 다운카운터)</h3>

Arm 문서 이름 | CMSIS 이름 | 역할
-- | -- | --
SYST_CSR | SysTick->CTRL | 제어/상태 (ENABLE, TICKINT, CLKSOURCE, COUNTFLAG)
SYST_RVR | SysTick->LOAD | 리로드 값 (카운트다운 시작값)
SYST_CVR | SysTick->VAL | 현재 카운터 값 (아무 값이나 write하면 0으로 clear)
SYST_CALIB | SysTick->CALIB | 캘리브레이션 값


<p><code>CTRL</code> 주요 비트: <code>ENABLE</code>(bit0, 카운터 동작), <code>TICKINT</code>(bit1, 인터럽트 사용여부 — 이번 챕터는 폴링 방식이라 미사용), <code>CLKSOURCE</code>(bit2, 1=코어클럭/0=외부기준클럭), <code>COUNTFLAG</code>(bit16, 0까지 카운트되면 1 — <strong>읽으면 자동으로 clear</strong>된다).</p>
<h3>1.3 RELOAD 값 계산</h3>
<pre><code class="language-text">RELOAD = (원하는 주기의 클럭 사이클 수) - 1
</code></pre>
<p>코어클럭 16MHz에서 1ms 주기를 원하면: <code>16,000,000 * 0.001 = 16,000</code> 사이클 → <code>RELOAD = 16000 - 1 = 15999</code> (0부터 15999까지 세면 16000틱).</p>
<p><strong>왜 16MHz인가</strong>: 이 저장소는 Ch06부터 CMSIS의 <code>SystemInit()</code>를 링크하지만, 이 함수는 PLL을 켜지 않고 클럭을 리셋 기본값(HSI, 16MHz) 그대로 둔다 — <code>SystemClock_Config()</code>(CubeMX 생성 함수)를 직접 호출하지 않는 한 코어클럭은 계속 16MHz다. 그래서 원서(NUCLEO-F411 기본설정)와 동일하게 <code>ONE_MSEC_LOAD = 16000</code>을 그대로 쓸 수 있다.</p>
<h2>2. 코드</h2>
<pre><code class="language-c">#define CTRL_ENABLE     (1UL &lt;&lt; 0)
#define CTRL_CLKSRC     (1UL &lt;&lt; 2)
#define CTRL_COUNTFLAG  (1UL &lt;&lt; 16)
#define ONE_MSEC_LOAD   16000UL

void systick_msec_delay(uint32_t delay)
{
    SysTick-&gt;LOAD = ONE_MSEC_LOAD - 1UL;
    SysTick-&gt;VAL = 0UL;
    SysTick-&gt;CTRL = CTRL_CLKSRC;
    SysTick-&gt;CTRL |= CTRL_ENABLE;

    for (uint32_t i = 0; i &lt; delay; i++)
    {
        while ((SysTick-&gt;CTRL &amp; CTRL_COUNTFLAG) == 0UL) { }
    }

    SysTick-&gt;CTRL = 0UL;
}

/* main.c */
#include "gpio.h"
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
</code></pre>
<h2>3. 코드 설명</h2>
<h3>3.1 왜 <code>for</code>루프 안에 <code>while</code>이 들어가는가</h3>
<p><code>delay</code> 밀리초를 기다리는 건 <strong>"1ms가 끝났다"를 <code>delay</code>번 반복하는</strong> 구조다. 바깥 <code>for</code>는 몇 번 반복할지를 세고, 안쪽 <code>while</code>은 매번 "지금 1ms가 마쳤는가(<code>COUNTFLAG</code>==1)"를 폴링해서 확인한다.</p>
<h3>3.2 <code>COUNTFLAG</code>를 읽기만 해도 clear되는 특이한 하드웨어 동작</h3>
<p>다른 레지스터는 보통 "1을 써야" 플래그가 지워지는데, <code>COUNTFLAG</code>는 <strong>그냥 읽는 행위만으로</strong> 자동 clear된다. 그래서 <code>while ((...COUNTFLAG) == 0)</code>로 확인만 해도 다음 1ms를 위해 다시 0부터 카운트할 준비가 된다.</p>
<h3>3.3 <code>led_toggle()</code>은 왜 여전히 <code>ODR ^=</code> 방식인가</h3>
<pre><code class="language-c">void led_toggle(void) { GPIOB-&gt;ODR ^= (1UL &lt;&lt; LED_PIN); }
</code></pre>
<p>Ch07에서 <code>BSRR</code>로 set/reset을 바꾸는 걸 배웠지만, <code>BSRR</code>은 <strong>set/reset 전용</strong>이라 토글 기능 자체가 없다. 그래서 토글만큼은 여전히 <code>ODR ^=</code> 방식을 쓴다(원서와 동일).</p>
<h2>4. 실습 결과</h2>
<p>검증 결과 (<code>arm-none-eabi-size</code>): text=764, data=0, bss=2560, 경고 없음.</p>
<h2>5. 시험 대비 핵심 정리</h2>
<ul>
<li><strong>Q. SysTick이 TIM과 어떻게 다른가?</strong> → SysTick은 Cortex-M 코어 공통 기능(1개만 존재), TIM은 STM32 벤더 주변장치(여러 개 존재)</li>
<li><strong>Q. RELOAD 값 계산 공식은?</strong> → (원하는 주기의 클럭 사이클 수) - 1</li>
<li><strong>Q. 이 저장소에서 코어클럭이 계속 16MHz인 이유는?</strong> → <code>SystemInit()</code>가 PLL을 켜지 않아 리셋 기본값(HSI)을 그대로 유지</li>
<li><strong>Q. <code>COUNTFLAG</code>의 특이한 동작은?</strong> → 읽기만 해도 자동으로 clear됨 (다른 레지스터는 보통 명시적으로 1을 써야 하는데, 이건 예외)</li>
</ul>
<hr>
<p><strong>네비게이션</strong>: 이전: [[Bare-metal-C-Ch07-GPIO|Ch07. GPIO]] · [[Bare‐metal-C-Programming|전체 목차]] · 다음: [[Bare-metal-C-Ch09-TIM|Ch09. TIM]]</p></body></html><!--EndFragment-->
</body>
</html>