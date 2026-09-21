<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Ch16. Independent Watchdog (IWDG) ✅</h1>
<p><strong>한 줄 요약</strong>: 소프트웨어가 멈춤 → 정해진 시간 안에 "나 살아있어"(리로드) 신호를 안 보내면 → 하드웨어가 스스로 CPU를 리셋시키는 감시장치(Watchdog Timer, WDT). IWDG(Independent WDT)는 그 중에서도 <strong>메인 클럭과 완전히 독립된 자체 클럭</strong>으로 동작해서, 메인 클럭이 죽어도 동작하는 가장 독립적인 안전장치다.</p>
<hr>
<h2>1. 이론</h2>
<h3>1.1 왜 Watchdog Timer가 필요한가</h3>
<p>임베디드 시스템은 사람이 옆에서 지켜보다가 재부팅해줄 수 없는 환경에서 동작하는 경우가 많다(산업 제어, 의료기기, IoT 센서). 소프트웨어가 무한루프에 갇히거나, 데드락에 빠지거나, 버스가 행(hang)되면 시스템이 영원히 먹통이 될 수 있다.</p>
<p>WDT는 이걸 막는 최후의 안전장치다. 개념은 단순하다: <strong>"정해진 시간 안에 정상 동작 신호(=리로드, feed the dog)가 안 오면 무조건 리셋"</strong>. 개가 배고프면(=타임아웃 되면) 짖는(=리셋시키는) 걸 막으려면 주기적으로 밥을 줘야(=리로드해야) 한다는 비유에서 "feed the dog"이라는 표현을 쓴다.</p>
<blockquote>
<p>📌 실전 예시(원서): 환자 모니터(심박수/혈압 측정 장비)에 2초짜리 WDT를 걸어두면, 소프트웨어가 멈춰도 2초 안에 자동 재부팅되어 환자 감시가 끊기지 않는다.</p>
</blockquote>
<h3>1.2 WDT의 종류</h3>

종류 | 특징 | 적합한 상황
-- | -- | --
Internal WDT | MCU 내장, 외부 회로 불필요, 레지스터로 설정 | 저전력 소형 기기(IoT)
External WDT | MCU 밖의 별도 칩, MCU 클럭/전원과 완전 독립 | 자동차 등 고신뢰성 시스템(이중 안전장치)
Windowed WDT(WWDT) | 리로드를 "너무 빨리 해도, 너무 늦게 해도" 리셋 — 정해진 시간 창(window) 안에만 리로드 허용 | 정밀한 타이밍 검증이 필요한 의료기기
IWDG | 독립 클럭(LSI)으로 동작, 메인 클럭이 죽어도 살아있음 | 범용 견고성이 필요한 산업 제어


<h3>1.7 타임아웃 계산 공식</h3>
<pre><code class="language-text">타임아웃(초) ≈ (프리스케일러 분주값 × (RLR + 1)) / LSI 클럭 주파수(~32kHz)
</code></pre>
<p>원서 예제(<code>/4</code>, RLR=0xFFF)로 계산하면:</p>
<pre><code class="language-text">(4 × 4096) / 32000 ≈ 0.512초
</code></pre>
<h3>1.8 실기에서 드러난 STM32F4의 중요한 하드웨어 동작 ⭐</h3>
<p>이 항목은 데이터시트/레퍼런스 매뉴얼에 명시돼 있지만 원서 예제만 따라 하면 놓치기 쉬운 부분이다:</p>
<blockquote>
<p><strong>IWDG는 파워온 리셋(POR)으로만 완전히 초기화된다. NRST 핀 리셋이나 IWDG 자신이 유발한 리셋으로는 리셋되지 않는다.</strong></p>
</blockquote>
<p>즉 IWDG가 한 번 타임아웃되어 시스템을 리셋시켜도, <strong>그 IWDG 자체는 계속 카운트다운 중인 상태로 살아남는다.</strong> 리셋 직후 코드가 "리셋 원인을 확인하고 사용자에게 알리는" 짧은 대기 구간에도 IWDG는 여전히 이전 타임아웃 값으로 카운트다운하고 있으므로, 그 대기 시간이 타임아웃보다 길면 <strong>사람이 반응하기도 전에 또 리셋되는 무한 재리셋 루프</strong>에 빠질 수 있다. (아래 4번 "실습 결과"에서 실제로 이 문제를 만나고 해결한 과정을 다룬다.)</p>
<hr>
<h2>2. 코드</h2>
<p>전체 코드는 3개 파일로 구성된다: <code>iwdg.h</code>(인터페이스), <code>iwdg.c</code>(드라이버), <code>main.c</code>(사용 예제). 버튼(B1/PC13)과 LED(LD1/PB0)는 이전 챕터([[Bare-metal-C-Ch07-GPIO|Ch07 GPIO]], [[Bare-metal-C-Ch14-EXTI|Ch14 EXTI]])에서 만든 <code>gpio.c</code>/<code>gpio_exti.c</code>를 재사용한다.</p>
<h3>iwdg.h</h3>
<pre><code class="language-c">#ifndef IWDG_H__
#define IWDG_H__

#include &lt;stdint.h&gt;
#include "stm32f4xx.h"

#define IWDG_KEY_RELOAD 0x0000AAAAU

void iwdg_init(void);

#endif /* IWDG_H__ */
</code></pre>
<h3>iwdg.c</h3>
<pre><code class="language-c">#include "iwdg.h"

#define IWDG_KEY_ENABLE            0x0000CCCCU
#define IWDG_KEY_WR_ACCESS_ENABLE  0x00005555U
#define IWDG_PRESCALER_32          0x00000003U   /* 원서는 /4(0x0), 이 보드는 /32(0x3) */
#define IWDG_RELOAD_VAL            0xFFFU

static uint8_t isIwdg_ready(void);

void iwdg_init(void)
{
    /* IWDG 시작 (0xCCCC를 KR에 쓰면 다운카운터가 0xFFF부터 시작) */
    IWDG-&gt;KR = IWDG_KEY_ENABLE;

    /* PR/RLR 레지스터 쓰기 보호 해제 */
    IWDG-&gt;KR = IWDG_KEY_WR_ACCESS_ENABLE;

    /* 프리스케일러: LSI(~32kHz)를 32분주 */
    IWDG-&gt;PR = IWDG_PRESCALER_32;

    /* 리로드 값: 최대(0xFFF) -&gt; 타임아웃 ≈ (32 x 4096) / 32000 ≈ 4.1초 */
    IWDG-&gt;RLR = IWDG_RELOAD_VAL;

    /* PR/RLR 값이 실제로 반영될 때까지 대기 */
    while (isIwdg_ready() != 1U) {}

    /* 카운터를 RLR 값으로 리로드 -&gt; 여기서부터 카운트다운 시작 */
    IWDG-&gt;KR = IWDG_KEY_RELOAD;
}

static uint8_t isIwdg_ready(void)
{
    return (uint8_t)((READ_BIT(IWDG-&gt;SR, IWDG_SR_PVU | IWDG_SR_RVU) == 0U) ? 1U : 0U);
}
</code></pre>
<h3>main.c</h3>
<pre><code class="language-c">#include "gpio.h"
#include "gpio_exti.h"
#include "iwdg.h"
#include "uart.h"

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
            /* IWDG 다운카운터를 리로드값으로 되돌려 리셋을 막는다 */
            IWDG-&gt;KR = IWDG_KEY_RELOAD;
            led_toggle();

            for (volatile int i = 0; i &lt; 90000; i++) {}
        }
        /* g_btn_press가 1이면 이 블록을 건너뛰므로 리로드가 멈추고,
         * IWDG 타임아웃 후 시스템이 리셋된다 */
    }
}

static void check_reset_source(void)
{
    if ((RCC-&gt;CSR &amp; RCC_CSR_IWDGRSTF) == RCC_CSR_IWDGRSTF)
    {
        /* IWDG 리셋 플래그 클리어 (다음 리셋 원인 판별을 위해 필요) */
        RCC-&gt;CSR = RCC_CSR_RMVF;

        led_on();
        uart_write_string("RESET was caused by IWDG.....\r\n");

        /* 버튼을 다시 눌러야 다음 사이클로 넘어가도록 대기 */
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
</code></pre>
<hr>
<h2>3. 코드 설명</h2>
<h3>3.1 <code>iwdg_init()</code> — 왜 이 순서인가</h3>
<ol>
<li><code>KR = 0xCCCC</code> → IWDG를 켠다. 이 순간부터 카운터는 <strong>이전에 설정된 값</strong>(리셋 직후엔 기본값)으로 카운트다운을 이미 시작한다.</li>
<li><code>KR = 0x5555</code> → PR/RLR을 고치려면 먼저 쓰기 보호를 풀어야 한다. <strong>이 값을 쓴 직후부터 일정 시간 안에</strong> PR/RLR을 써야 하고, 늦어지면 보호가 자동으로 다시 걸린다 — 그래서 항상 0x5555 직후 곧바로 PR/RLR을 쓰는 순서가 고정된다.</li>
<li><code>PR = 0x3</code>(÷32), <code>RLR = 0xFFF</code> → 원하는 타임아웃을 설정. 이 시점에는 아직 카운터에 반영되지 않고 "업데이트 대기" 상태다.</li>
<li><code>while (isIwdg_ready() != 1)</code> → <code>IWDG_SR</code>의 <code>PVU</code>/<code>RVU</code> 비트를 폴링해서 새 PR/RLR 값이 실제로 내부 카운터 로직에 반영될 때까지 기다린다. 이걸 건너뛰면 이전 설정값이 여전히 적용된 상태로 뒤 코드가 실행될 수 있다.</li>
<li><code>KR = 0xAAAA</code> → 카운터를 방금 설정한 <code>RLR</code> 값으로 리로드해서 새 타임아웃 기준으로 카운트다운을 시작시킨다.</li>
</ol>
<h3>3.2 <code>isIwdg_ready()</code> — 왜 PVU/RVU를 동시에 검사하나</h3>
<p><code>READ_BIT(IWDG-&gt;SR, IWDG_SR_PVU | IWDG_SR_RVU)</code>는 두 비트를 OR로 묶어서 한 번에 검사한다. PR(prescaler)과 RLR(reload) 갱신은 별도 플래그로 진행 상태가 표시되므로, <strong>둘 다 0이어야</strong> 완전히 반영이 끝난 것이다. 하나만 검사하면 다른 값이 아직 반영 중인데도 통과해버리는 버그가 생길 수 있다.</p>
<h3>3.3 <code>main()</code>의 while(1) 루프 — "먹이주기" 타이밍</h3>
<ul>
<li><code>g_btn_press != 1</code> 조건이 참인 동안(=버튼을 안 눌렀으면)만 <code>IWDG-&gt;KR = IWDG_KEY_RELOAD</code>를 실행한다. 이게 바로 "밥 주기"다.</li>
<li><code>for (volatile int i = 0; i &lt; 90000; i++) {}</code>는 의도적인 지연(busy-wait)이다. 이 루프 한 바퀴 도는 시간이 IWDG 타임아웃(≈4.1초)보다 훨씬 짧아야 리셋 없이 계속 도는 게 정상이다. <code>volatile</code>을 붙인 이유는 컴파일러가 "아무 효과 없는 빈 루프"라고 판단해 최적화로 통째로 지워버리는 걸 막기 위함(<code>-O0</code>에서는 사실 최적화가 안 걸리지만, 습관적으로/이식성 위해 붙인다).</li>
<li><code>g_btn_press == 1</code>이 되는 순간(버튼을 누르는 순간) 이 블록 전체가 건너뛰어지므로 리로드가 멈추고, IWDG 카운터가 계속 줄어들다가 0에 도달 → <strong>하드웨어가 강제로 CPU를 리셋</strong>시킨다. 이건 소프트웨어 명령이 아니라 리셋 회로 레벨의 강제 동작이라, 이 시점의 <code>main()</code> 실행 흐름은 그냥 끊기고 처음부터 다시 시작된다.</li>
</ul>
<h3>3.4 <code>check_reset_source()</code> — "방금 왜 리셋됐는지" 알아내는 법</h3>
<p>리셋 후 <code>main()</code>은 항상 처음부터 실행되기 때문에, 코드 자체는 "이번 리셋이 IWDG 때문인지, 그냥 전원을 새로 넣은 건지" 구분할 방법이 없어 보인다. 하지만 <code>RCC-&gt;CSR</code>(Control/Status Register)은 리셋을 관통해서 살아남는 <strong>리셋 원인 플래그 레지스터</strong>다.</p>
<ul>
<li><code>IWDGRSTF</code> 비트가 1이면 "직전 리셋의 원인이 IWDG 타임아웃이었다"는 뜻</li>
<li>확인 후 <code>RCC-&gt;CSR = RCC_CSR_RMVF</code>로 반드시 플래그를 지워야 한다 — 안 지우면 다음번 리셋이 다른 이유(예: 버튼 리셋)로 일어나도 계속 "IWDG 때문"이라고 잘못 판단하게 된다</li>
<li>이후 <code>while (g_btn_press != 1U) {}</code>로 대기하는 이유: 리셋 직후 곧바로 <code>iwdg_init()</code>으로 넘어가버리면 사용자가 UART 메시지("RESET was caused by IWDG.....")를 읽을 틈도 없이 다음 사이클이 시작돼버린다. 그래서 버튼을 다시 눌러야 다음으로 넘어가도록 일부러 막아둔다.</li>
</ul>
<h3>3.5 EXTI 핸들러 — 버튼 = "먹이주기 중단 스위치"</h3>
<p>버튼(B1/PC13) 인터럽트가 걸리면 <code>exti_callback()</code>이 <code>g_btn_press = 1</code>만 세팅한다. 인터럽트 핸들러 안에서는 최소한의 일만 하고(플래그만 세팅), 실제 "먹이주기를 멈춘다"는 로직은 <code>main()</code>의 while 루프 쪽에서 그 플래그를 검사하는 방식으로 처리한다 — 인터럽트 핸들러를 짧게 유지하는 임베디드 기본 원칙.</p>
<hr>
<h2>4. 실습 결과 (실기 검증)</h2>
<h3>4.1 문제 발견: 무한 재리셋 루프</h3>
<p>원서 그대로 프리스케일러 <code>/4</code>(타임아웃 ≈0.5초)로 빌드해서 NUCLEO-F439ZI에 플래시하고 실행했더니, 버튼을 눌러 IWDG 리셋을 유도한 직후부터 <strong>"RESET was caused by IWDG....."</strong> 메시지가 UART 터미널에 <strong>끊임없이 아주 빠르게 반복 출력</strong>되는 현상이 나타났다. 정상이라면 리셋 메시지가 한 번 뜨고 다음 버튼 입력을 기다려야 하는데, 그럴 틈도 없이 계속 리셋되고 있었다.</p>
<h3>4.2 원인 분석</h3>
<p>1절 1.8에서 다룬 STM32F4의 하드웨어 특성이 원인이었다: <strong>IWDG는 POR(전원 인가 리셋)로만 완전히 초기화되고, IWDG 자신이 유발한 리셋으로는 초기화되지 않는다.</strong></p>
<p>리셋 흐름을 시간순으로 보면:</p>
<ol>
<li>버튼을 눌러 리로드가 멈춤 → 0.5초 후 IWDG 타임아웃 → 시스템 리셋</li>
<li><code>main()</code>이 처음부터 재실행 → <code>check_reset_source()</code>가 <code>IWDGRSTF</code>를 감지하고 메시지 출력, <code>while (g_btn_press != 1U) {}</code>로 대기 시작</li>
<li><strong>그런데 이 대기 구간에서도 IWDG는 리셋되지 않고 살아남아서, 이전 설정값(≈0.5초) 그대로 계속 카운트다운 중</strong>이었다</li>
<li>사람이 버튼을 다시 누르기도 전에(반응 시간 &gt; 0.5초) IWDG가 또 타임아웃 → 재리셋 → 2번으로 돌아가는 무한 루프</li>
</ol>
<p>즉 겉보기엔 "리셋이 안 멈춘다"는 버그처럼 보였지만, 실제로는 IWDG가 설계 의도대로 정확히 동작한 결과였다 — 다만 타임아웃이 사람의 반응 속도보다 짧았을 뿐이다.</p>
<h3>4.3 해결 과정 (두 번의 조정)</h3>
<ul>
<li><strong>1차 시도</strong>: 프리스케일러를 최댓값인 <code>/256</code>으로 늘려 타임아웃을 ≈33초로 확보 → 재리셋 루프는 해결됐지만, 실사용하기엔 "33초나 기다려야 하냐"는 피드백으로 너무 길다는 문제가 발견됨</li>
<li><strong>2차 조정(최종)</strong>: <code>/32</code>로 다시 낮춰 타임아웃을 ≈4.1초로 맞춤 → 사람이 충분히 반응할 수 있으면서도 테스트가 늘어지지 않는 절충값으로 확정</li>
</ul>
<h3>4.4 최종 검증 결과 ✅</h3>
<p><code>/32</code> 프리스케일러로 재빌드 후 실기 테스트:</p>
<ul>
<li>평상시: LED(LD1)가 매 루프마다 토글되며 정상 동작 확인(≈매 90000회 빈 루프마다 토글)</li>
<li>B1 버튼을 누르면: 리로드가 멈추고 ≈4초 후 시스템이 실제로 리셋됨(LED 토글이 멈췄다가 리셋으로 다시 시작)</li>
<li>리셋 직후: LED가 켜진 상태로 고정되고 UART에 "RESET was caused by IWDG....." 메시지가 <strong>정확히 한 번만</strong> 출력됨</li>
<li>이 상태에서 버튼을 다시 누르면 다음 사이클로 정상 진행</li>
</ul>
<p>빌드 검증: <code>arm-none-eabi-size</code> 기준 text=1536, data=0, bss=2568, 경고 없음.</p>
<h3>4.5 이 챕터의 보드 차이</h3>
<p>IWDG는 코어/버스 클럭과 완전히 분리된 자체 내부 RC 오실레이터(LSI)로 동작하는 독립 블록이라 <strong>F411(원서)과 F439(이 보드) 사이에 차이가 없다.</strong> 다만 이 챕터가 재사용하는 버튼 EXTI 설정(<code>gpio_exti.c</code>)은 이 보드의 B1이 active-HIGH라 RTSR(Rising-edge)을 쓴다는 점이 Ch14에서 확인한 차이 그대로 이어진다.</p>
<hr>
<h2>5. 시험 대비 핵심 정리</h2>
<ul>
<li><strong>Q. IWDG를 시작시키는 키 값은?</strong> → <code>KR = 0xCCCC</code></li>
<li><strong>Q. IWDG 카운터를 리로드("밥 주기")하는 키 값은?</strong> → <code>KR = 0xAAAA</code></li>
<li><strong>Q. PR/RLR을 수정하려면 먼저 뭘 해야 하나?</strong> → <code>KR = 0x5555</code>로 쓰기 보호 해제, 그 직후 즉시 값을 써야 함(지연되면 보호 재활성화)</li>
<li><strong>Q. PR/RLR 변경이 실제로 반영됐는지 어떻게 확인하나?</strong> → <code>IWDG_SR</code>의 <code>PVU</code>/<code>RVU</code> 비트가 둘 다 0인지 확인</li>
<li><strong>Q. 타임아웃 계산 공식은?</strong> → (프리스케일러 분주값 × (RLR+1)) / LSI 클럭(~32kHz)</li>
<li><strong>Q. IWDG와 WWDG의 가장 큰 차이는?</strong> → IWDG는 독립 클럭(LSI)이라 메인 클럭이 죽어도 동작, WWDG는 APB1(메인) 클럭에 종속되고 정해진 시간 "창" 안에서만 리로드 허용</li>
<li><strong>Q. 마지막 리셋이 IWDG 때문인지 어떻게 판별하나?</strong> → <code>RCC_CSR</code>의 <code>IWDGRSTF</code> 비트 확인 후 <code>RMVF</code>로 클리어</li>
<li><strong>Q. IWDG는 어떤 리셋으로 초기화되나?</strong> → <strong>POR(전원 인가 리셋)로만</strong> 완전 초기화. NRST나 IWDG 자신이 유발한 리셋으로는 초기화 안 됨 — 이 특성을 놓치면 재리셋 루프에 빠질 수 있음(실습 결과 4.2 참고)</li>
<li><strong>보드 차이</strong>: 없음(IWDG는 F411/F439 공통 동작)</li>
</ul>
<hr>
<p><strong>네비게이션</strong>: 이전: [[Bare-metal-C-Ch15-RTC|Ch15. RTC]] · [[Bare‐metal-C-Programming|전체 목차]] · 다음: [[Bare-metal-C-Ch17-DMA|Ch17. DMA]]</p></body></html><!--EndFragment-->
</body>
</html>