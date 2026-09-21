<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Ch18. Power Management — Standby 모드 + PA0 웨이크업</h1>
<blockquote>
<p>[[Bare-metal-C-00-필수개념|00]] 와 [[Bare-metal-C-Ch14-EXTI|Ch14. EXTI]](이 챕터가 Standby 진입 트리거로 EXTI를 재사용)를 먼저 보면 좋다.</p>
<p>🎉 <strong>원서 실습 마지막 챕터</strong>. 컴파일/링크 검증 완료, B1→Standby 진입은 실기로 확인. <strong>PA0(WKUP) 웨이크업만 점퍼선이 없어 아직 미검증</strong> — 재개 절차는 저장소의 <code>docs/PENDING_TESTS.md</code> 참고.</p>
</blockquote>
<h2>이 챕터가 하는 일 (한 줄 요약)</h2>
<p>B1(PC13) 버튼을 눌러 보드를 <strong>Standby 모드</strong>(가장 깊은 저전력 모드)로 재우고, PA0(WKUP 핀)에 배선한 점퍼를 GND에서 3.3V로 옮겨서 다시 깨운다.</p>
<h2>1. 이론</h2>
<h3>저전력 모드 3단계</h3>

모드 | 절전 정도 | 웨이크업 시간 | 유지되는 것
-- | -- | -- | --
Sleep | 낮음 | 매우 빠름 | 코어 클럭만 정지, 나머지는 그대로
Stop | 중간 | 보통 | 메인 레귤레이터+시스템 클럭 정지, LSI/LSE만 유지
Standby | 최대 | 가장 느림 | 대부분의 회로 전원 차단, 웨이크업 감지 회로만 생존


<h3>이 챕터도 보드 차이가 없다</h3>
<p>PWR/RCC 저전력 레지스터는 F411/F439 공통이고, PA0은 이 보드에서도 Morpho 커넥터의 WKUP 핀으로 그대로 쓸 수 있다. B1을 Standby 진입 트리거로 쓰는 부분은 Ch14/16에서 쓴 것과 같은 <code>gpio_exti.c</code>(active-HIGH RTSR)를 그대로 재사용.</p>
<h2>2. 코드</h2>
<h3>standby_mode.c</h3>
<pre><code class="language-c">void wakeup_pin_init(void)
{
    RCC-&gt;AHB1ENR |= RCC_AHB1ENR_GPIOAEN;

    /* PA0을 입력으로, 풀업/풀다운 없음(외부 배선이 직접 High/Low 결정) */
    GPIOA-&gt;MODER &amp;= ~(1U &lt;&lt; 0);
    GPIOA-&gt;MODER &amp;= ~(1U &lt;&lt; 1);
    GPIOA-&gt;PUPDR &amp;= ~(1U &lt;&lt; 0);
    GPIOA-&gt;PUPDR &amp;= ~(1U &lt;&lt; 1);
}

void standby_wakeup_pin_setup(void)
{
    /* PA0(WKUP)이 Low로 안정될 때까지 대기 (잔여 노이즈 방지) */
    while (get_wakeup_pin_state() == 0) {}

    /* 웨이크업 핀 기능 껐다가(잔여 플래그 정리) 다시 켠다 */
    PWR-&gt;CSR &amp;= ~(1U &lt;&lt; 8);
    PWR-&gt;CR  |=  (1U &lt;&lt; 2);   /* CWUF */
    PWR-&gt;CSR |=  (1U &lt;&lt; 8);

    set_power_mode(PWR_MODE_STANDBY);   /* PDDS 세팅 */
    SCB-&gt;SCR |= (1U &lt;&lt; 2);              /* SLEEPDEEP */

    __WFI();   /* 여기서 실제로 Standby 진입, 코드 실행이 멈춤 */
}
</code></pre>
<h3>main.c (핵심)</h3>
<pre><code class="language-c">int main(void)
{
    uart_init();
    led_init();
    wakeup_pin_init();

    check_reset_source();   /* Standby에서 깨어난 것인지 확인 */
    led_on();                /* 정상 동작 중 표시 */

    pc13_exti_init();        /* B1 -&gt; Standby 진입 트리거 */

    while (1) { }             /* 모든 동작은 인터럽트로만 이뤄짐 */
}

static void check_reset_source(void)
{
    RCC-&gt;APB1ENR |= RCC_APB1ENR_PWREN;

    if ((PWR-&gt;CSR &amp; PWR_CSR_SBF) == PWR_CSR_SBF)
    {
        PWR-&gt;CR |= PWR_CR_CSBF;   /* Standby 플래그 클리어 */
        uart_write_string("System resume from Standby.....\r\n");
        while (get_wakeup_pin_state() == 0) {}
    }

    if ((PWR-&gt;CSR &amp; PWR_CSR_WUF) == PWR_CSR_WUF)
    {
        PWR-&gt;CR |= PWR_CR_CWUF;
    }
}

static void exti_callback(void)
{
    led_off();   /* Standby 진입 직전 마지막으로 실행되는 코드 */
    standby_wakeup_pin_setup();
}
</code></pre>
<h2>3. 코드 설명 — "왜 이렇게 쓰는가"</h2>
<p><strong>왜 <code>set_power_mode()</code>(PDDS 세팅)와 <code>SLEEPDEEP</code> 세팅을 각각 따로 하는가?</strong> 이 둘은 서로 다른 계층의 설정이다. <code>SLEEPDEEP</code>은 ARM Cortex-M 코어(모든 ARM 칩에 공통) 차원의 설정으로 "WFI를 실행하면 얕은 잠이 아니라 깊은 잠으로 들어가라"를 의미하고, <code>PDDS</code>는 STM32(ST가 만든 주변장치) 차원의 설정으로 "그 깊은 잠 중에서도 Stop이 아니라 Standby로 가라"를 의미한다. 즉 <code>SLEEPDEEP</code>은 "얼마나 깊이 잘지"의 스위치, <code>PDDS</code>는 "어떤 종류의 깊은 잠인지"의 스위치라서 둘 다 세팅해야 Standby가 된다.</p>
<p><strong>왜 <code>standby_wakeup_pin_setup()</code> 맨 처음에 PA0이 Low로 안정될 때까지 기다리는가?</strong> 배선을 만지거나 점퍼를 꽂는 순간 전기적 노이즈로 순간적인 High 신호가 생길 수 있다. 이 대기가 없으면 아직 준비도 안 됐는데 노이즈 때문에 곧바로 웨이크업 조건이 충족된 걸로 오판할 수 있다 — "진짜 안정된 Low 상태"부터 시작해야 다음에 오는 Low→High 전환이 진짜 의도된 웨이크업 신호라고 믿을 수 있다.</p>
<p><strong>왜 웨이크업 핀 기능을 껐다가(bit8=0) 다시 켜는가(bit8=1) — 그냥 켜두면 안 되나?</strong> 이전에 남아있을 수 있는 <code>WUF</code>(웨이크업 이벤트 발생) 플래그를 깨끗하게 정리하기 위해서다. 웨이크업 핀 감지 기능을 잠깐 끄고 <code>CWUF</code>로 잔여 플래그를 지운 다음 다시 켜면, "방금부터 새로 감지를 시작한다"는 걸 보장할 수 있다 — 이전 세션에서 남은 낡은 플래그 때문에 방금 Standby에 들어가자마자 곧바로(아직 점퍼를 안 옮겼는데도) 깨어나 버리는 오동작을 막는다.</p>
<p><strong>왜 <code>exti_callback()</code>에서 <code>led_off()</code>를 <code>standby_wakeup_pin_setup()</code> <em>전에</em> 호출하는가?</strong> <code>standby_wakeup_pin_setup()</code> 안의 <code>__WFI()</code>가 실행되는 순간부터 실제로 대부분의 회로 전원이 차단된다 — 즉 그 시점 이후로는 어떤 코드도 실행될 수 없다. LED를 끄는 동작(GPIO 레지스터 쓰기)은 전원이 살아있을 때만 가능하므로, WFI 직전이 "코드로 뭔가를 할 수 있는 마지막 순간"이다. 순서를 반대로 하면(WFI 먼저) LED를 끄는 코드 자체가 실행되지 못한다.</p>
<p><strong>왜 <code>check_reset_source()</code>를 <code>main()</code> 맨 처음, <code>led_on()</code>보다도 먼저 부르는가?</strong> Standby에서 깨어나는 것도 완전한 리셋이라 <code>main()</code>이 처음부터 다시 실행된다는 걸 앞서 설명했다. 이 리셋이 "방금 Standby 탈출"인지 "그냥 평범한 전원 켬"인지는 가장 먼저 확인해야, 그에 맞는 메시지("System resume from Standby.....")를 정확한 타이밍에 낼 수 있다. <code>led_on()</code>을 그 뒤에 두는 건 리셋 원인 확인/플래그 정리까지 끝낸 뒤에야 "이제 정상 동작을 시작한다"는 상태 표시가 의미를 갖기 때문이다.</p>
<h2>4. 실습 결과</h2>
<p>B1을 누르면 EXTI 인터럽트 → LED 꺼짐 → Standby 진입까지 실기로 확인(회로 대부분의 전원이 차단돼 UART도 응답 없음). <strong>PA0(WKUP) 웨이크업은 점퍼선이 없어 아직 미검증</strong> — 점퍼선 확보 후 PA0을 GND↔3.3V로 옮기는 테스트가 남아있음. 자세한 재개 절차는 저장소 <code>docs/PENDING_TESTS.md</code> 참고.</p>
<p>검증 결과 (<code>arm-none-eabi-size</code>): text=1660, data=0, bss=2560, 경고 없음.</p>
<h3>LED(LD1) 상태 표시</h3>
<p><code>gpio.c</code>(Ch07/16과 동일, PB0=LD1)를 재사용해 Standby 진입/탈출을 눈으로 볼 수 있게 했다.</p>
<ul>
<li>부팅/웨이크업 후: LED 켜짐 (정상 동작 중)</li>
<li>B1을 눌러 Standby 진입 직전: LED 꺼짐 (WFI 직전 마지막 코드, 실제로도 이 시점부터 대부분의 회로 전원 차단)</li>
<li>PA0을 3.3V로 옮겨 웨이크업(=리셋) 후: LED 다시 켜짐</li>
</ul>
<h2>5. 시험 대비 핵심 정리</h2>
<ul>
<li>Q. Standby가 Sleep/Stop과 근본적으로 다른 점은? → SRAM 전원까지 끊겨서 깨어날 때 이전 상태로 복귀가 불가능 → 완전한 리셋으로 취급됨</li>
<li>Q. SLEEPDEEP과 PDDS의 역할 차이는? → SLEEPDEEP은 ARM 코어 차원의 "얼마나 깊이 잘지", PDDS는 STM32 차원의 "어떤 저전력 모드인지"</li>
<li>Q. SBF 플래그의 역할은? → 방금 리셋이 Standby 탈출로 인한 것인지 구분</li>
<li>Q. 웨이크업 핀 기능을 껐다 다시 켜는 이유는? → 이전 세션의 잔여 WUF 플래그로 인한 오동작(즉시 재웨이크업) 방지</li>
<li>Q. exti_callback에서 LED를 먼저 끄는 이유는? → WFI 실행 후엔 전원이 차단돼 어떤 코드도 실행 불가하므로 그 전이 마지막 실행 기회</li>
</ul>
<hr>
<p><strong>네비게이션</strong>: 이전: [[Bare-metal-C-Ch17-DMA|Ch17. DMA]] · [[Bare‐metal-C-Programming|전체 목차]]</p>
<p>🎉 여기까지가 Packt <em>Bare-Metal Embedded C Programming</em> 원서 실습 18개 챕터 전체입니다.</p></body></html><!--EndFragment-->
</body>
</html>