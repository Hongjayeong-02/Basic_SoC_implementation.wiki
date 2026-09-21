<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Ch14. 외부 인터럽트 (EXTI) ✅</h1>
<blockquote>
<p>[[Bare-metal-C-00-필수개념|00]] 의 NVIC 기본 개념을 먼저 보면 좋다.</p>
<p>✅ <strong>실기 검증 완료</strong>: STM32CubeIDE로 빌드+다운로드+런까지 실제 보드에서 확인. B1을 누를 때마다 LD1이 토글되고, 터미널에 "BTN Pressed..."가 매번 출력.</p>
</blockquote>
<h2>이 챕터가 하는 일 (한 줄 요약)</h2>
<p>B1(PC13) 버튼을 <strong>폴링 없이 인터럽트로</strong> 감지해서 누르는 순간 LED를 토글하고 UART로 메시지를 출력한다. Ch07에서 폴링으로 읽던 버튼을 이번엔 EXTI+NVIC로 다시 구현하는 셈.</p>
<h2>1. 이론</h2>
<h3>왜 폴링이 아니라 인터럽트인가</h3>
<p>Ch07처럼 <code>while(1)</code> 안에서 버튼 상태를 계속 읽으면(폴링), CPU는 다른 일을 못 하고 계속 그 확인만 해야 한다. 버튼은 사람이 누르는 거라 수백 ms에 한 번 정도밖에 안 바뀌는데, CPU는 초당 수백만번씩 같은 값을 확인하는 낭비가 생긴다. <strong>인터럽트</strong>는 반대로, 평소엔 CPU가 자기 일(또는 절전 모드)을 하다가 실제 이벤트가 발생한 그 순간에만 하드웨어가 CPU를 깨워 정해진 함수(ISR)를 실행시킨다. 이 챕터의 <code>main()</code>의 <code>while(1)</code>이 완전히 비어있는 게 바로 그 증거다 — 모든 동작이 인터럽트만으로 이뤄진다.</p>
<h3>인터럽트 개념 3형제</h3>
<ul>
<li><strong>ISR (Interrupt Service Routine)</strong>: 인터럽트 발생 시 CPU가 실행하는 특수 함수. 인터럽트마다 고유의 ISR이 있다.</li>
<li><strong>IVT (Interrupt Vector Table)</strong>: 모든 ISR의 주소를 담은 테이블. <code>common/startup/startup_stm32f439zi.s</code>의 벡터테이블이 이 역할.</li>
<li><strong>NVIC (Nested Vectored Interrupt Controller)</strong>: 인터럽트 우선순위 관리, nested interrupt(더 높은 우선순위가 낮은 우선순위를 선점) 지원.</li>
</ul>
<h3>EXTI 라인 ↔ GPIO 핀 매핑 — 왜 SYSCFG가 필요한가</h3>
<p>EXTI는 16개 라인(EXTI0~15)이 있는데, <strong>핀 번호가 같으면 포트가 달라도 같은 라인을 공유</strong>한다(PA0/PB0/PC0/.../PH0 → 전부 EXTI0). 그래서 "EXTI13 라인은 지금 어느 포트의 13번 핀을 쓸 건지"를 <code>SYSCFG-&gt;EXTICR</code>로 미리 선택해줘야 한다 — 같은 번호의 핀을 여러 포트에서 동시에 EXTI로 못 쓴다는 뜻이기도 하다. PC13은 EXTI13이고, EXTI10~15는 <code>EXTI15_10_IRQHandler</code> 하나를 공유한다(핸들러 안에서 어느 라인인지 직접 <code>PR</code> 비트로 구분해야 함).</p>
<h3>⚠️ 이 챕터의 유일한 보드 차이: 트리거 방향</h3>
<p>Ch07에서 확인했듯 이 보드의 B1은 <strong>active-HIGH</strong>다(원서 F411은 active-LOW).</p>

  | 원서 (F411, active-LOW) | 이 저장소 (F439ZI, active-HIGH)
-- | -- | --
버튼 안 누름 | High | Low
버튼 누름 | Low | High
EXTI 트리거 | FTSR (Falling-edge) | RTSR (Rising-edge)


<h2>2. 코드</h2>
<h3>gpio_exti.h</h3>
<pre><code class="language-c">#ifndef GPIO_EXTI_H__
#define GPIO_EXTI_H__
#include &lt;stdint.h&gt;
#include "stm32f4xx.h"

#define LINE13 (1U &lt;&lt; 13)

void pc13_exti_init(void);

#endif
</code></pre>
<h3>gpio_exti.c</h3>
<pre><code class="language-c">#include "gpio_exti.h"

#define GPIOCEN   (1U &lt;&lt; 2)
#define SYSCFGEN  (1U &lt;&lt; 14)

void pc13_exti_init(void)
{
    /* 설정 도중 인터럽트가 끼어들지 않도록 잠시 전역 인터럽트 비활성화 */
    __disable_irq();

    RCC-&gt;AHB1ENR |= GPIOCEN;

    /* PC13을 입력으로 설정 */
    GPIOC-&gt;MODER &amp;= ~(1U &lt;&lt; 26);
    GPIOC-&gt;MODER &amp;= ~(1U &lt;&lt; 27);

    RCC-&gt;APB2ENR |= SYSCFGEN;

    /* EXTI13을 PORTC로 매핑 (EXTICR[3]은 EXTI12~15 담당) */
    SYSCFG-&gt;EXTICR[3] |= (1U &lt;&lt; 5);

    /* EXTI13 라인 마스크 해제 */
    EXTI-&gt;IMR |= (1U &lt;&lt; 13);

    /* Rising-edge 트리거 (이 보드의 B1은 active-HIGH) */
    EXTI-&gt;RTSR |= (1U &lt;&lt; 13);

    NVIC_EnableIRQ(EXTI15_10_IRQn);

    __enable_irq();
}
</code></pre>
<h3>main.c</h3>
<pre><code class="language-c">#include "gpio.h"
#include "gpio_exti.h"
#include "uart.h"

int main(void)
{
    uart_init();
    led_init();
    pc13_exti_init();

    while (1)
    {
        /* 폴링 없이 인터럽트만으로 동작 — 메인 루프는 아무 일도 안 함 */
    }
}

static void exti_callback(void)
{
    uart_write_string("BTN Pressed...\r\n");
    led_toggle();
}

void EXTI15_10_IRQHandler(void)
{
    if ((EXTI-&gt;PR &amp; LINE13) != 0)
    {
        EXTI-&gt;PR |= LINE13;   /* Pending 플래그 먼저 클리어 */
        exti_callback();
    }
}
</code></pre>
<h2>3. 코드 설명 — "왜 이렇게 쓰는가"</h2>
<p><strong>왜 <code>pc13_exti_init()</code> 맨 처음과 끝에 <code>__disable_irq()</code>/<code>__enable_irq()</code>로 전역 인터럽트를 잠그는가?</strong> 설정 도중(IMR을 언마스크했는데 RTSR은 아직 설정 안 된 상태 등) 우연히 EXTI 조건이 맞아떨어지면, 설정이 덜 끝난 상태에서 인터럽트가 걸려버릴 수 있다. 설정 전체를 "원자적으로" 보이게 하려고 설정 도중엔 인터럽트 자체를 막아버리는 것 — 이건 EXTI뿐 아니라 여러 개의 관련 레지스터를 순서대로 건드려야 하는 초기화 코드에서 흔히 쓰는 안전장치다.</p>
<p><strong>왜 <code>EXTI-&gt;PR</code>을 반드시 ISR 안에서, 그것도 <code>exti_callback()</code>을 부르기 <em>전에</em> 클리어하는가?</strong> <code>PR</code>(Pending Register)은 "이 라인에 인터럽트 요청이 대기 중이다"를 나타내는 하드웨어 플래그다. 이걸 클리어하지 않으면 ISR이 끝나자마자 NVIC가 "아직 처리 안 된 요청이 있네"라고 보고 즉시 같은 ISR을 또 실행시킨다 — 무한 재진입에 빠진다. 콜백 <em>전에</em> 클리어하는 이유는, 만약 콜백 실행 중에 버튼이 또 눌리면(디바운싱 없는 상황) 그 새 이벤트도 놓치지 않고 다시 PR에 잡히게 하기 위해서다 — 클리어를 나중에 하면 그 사이 발생한 새 이벤트까지 같이 지워버릴 위험이 있다.</p>
<p><strong>왜 <code>if ((EXTI-&gt;PR &amp; LINE13) != 0)</code>로 라인을 확인하는가, <code>EXTI15_10_IRQHandler</code> 하나면 충분한 거 아닌가?</strong> 이름 그대로 이 핸들러는 EXTI10~15, 즉 6개 라인이 전부 공유한다. 만약 PD10, PE12 같은 다른 핀도 EXTI로 쓰고 있었다면 그 핀의 인터럽트도 같은 핸들러를 부른다. 그래서 핸들러 안에서 "진짜로 어느 라인에서 왔는지"를 <code>PR</code> 비트로 직접 확인해야 한다 — 공유 핸들러의 필수 패턴이다.</p>
<p><strong>왜 <code>main()</code>의 <code>while(1)</code>이 완전히 비어있는가?</strong> 이건 버그가 아니라 이 챕터의 핵심 설계다. 모든 반응형 동작(버튼 누름 감지, LED 토글, 메시지 출력)이 ISR 안에서 끝나기 때문에, <code>main()</code>은 그냥 CPU가 놀지 않고 살아있게만 해주면 된다. 실무에서는 이 자리에 <code>__WFI()</code>(Wait For Interrupt)를 넣어 인터럽트가 올 때까지 CPU를 절전 모드로 재우는 게 일반적이다([[Bare-metal-C-Ch18-StandbyMode|Ch18]]에서 이 개념을 더 깊게 다룬다).</p>
<h2>4. 실습 결과</h2>
<p>STM32CubeIDE로 빌드+다운로드+런까지 실제 보드에서 확인 완료. B1을 누를 때마다 LD1이 토글되고, 터미널에 "BTN Pressed..."가 매번 출력됨.</p>
<p>검증 결과 (<code>arm-none-eabi-size</code>): text=1272, data=0, bss=2560, 경고 없음.</p>
<h2>5. 시험 대비 핵심 정리</h2>
<ul>
<li>Q. 폴링과 인터럽트의 차이는? → 폴링은 CPU가 계속 확인, 인터럽트는 이벤트 발생 시에만 하드웨어가 CPU를 깨움</li>
<li>Q. 같은 번호의 핀이 다른 포트에 있어도 EXTI 라인을 공유하는 이유는? → EXTI 컨트롤러 자체가 핀 번호(0~15) 단위로만 16개 라인을 가지고 있고, 어느 포트인지는 SYSCFG-&gt;EXTICR로 별도 선택하기 때문</li>
<li>Q. PR 플래그를 ISR 안에서 클리어해야 하는 이유는? → 안 지우면 인터럽트가 계속 재진입(무한 반복)됨</li>
<li>Q. 이 보드는 왜 RTSR(Rising-edge)을 쓰는가? → B1이 active-HIGH라서 누르는 순간이 Low→High 전환이기 때문</li>
</ul>
<hr>
<p><strong>네비게이션</strong>: 이전: [[Bare-metal-C-Ch13-I2C|Ch13. I2C]] · [[Bare‐metal-C-Programming|전체 목차]] · 다음: [[Bare-metal-C-Ch15-RTC|Ch15. RTC]]</p></body></html><!--EndFragment-->
</body>
</html>