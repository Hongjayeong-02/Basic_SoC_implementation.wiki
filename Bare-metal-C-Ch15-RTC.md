<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Ch15. Real-Time Clock (RTC) ✅</h1>
<blockquote>
<p>[[Bare-metal-C-00-필수개념|00]] 를 먼저 보면 좋다.</p>
<p>✅ <strong>실기 검증 완료</strong>: STM32CubeIDE로 빌드+다운로드+런까지 실제 보드에서 확인. 매초 시:분:초가 정확히 올라가고, 자정을 넘어가며 날짜(09-19→09-20)까지 정상 롤오버되는 것을 확인.</p>
</blockquote>
<h2>이 챕터가 하는 일 (한 줄 요약)</h2>
<p>STM32 RTC 페리페럴을 LSI(내부 저속 오실레이터) 클럭으로 초기화해서 시/분/초, 월/일/년 달력을 1초마다 UART로 출력한다.</p>
<h2>1. 이론</h2>
<h3>RTC가 다른 타이머(Ch09)와 다른 점</h3>
<p>Ch09의 TIM은 코어 클럭이 꺼지면(저전력 모드 등) 같이 멈춘다. RTC는 <strong>백업 도메인</strong>이라는 별도 전원 영역에 있어서, 메인 전원이 나가도(코인 셀 배터리로) 계속 돌아가도록 설계된 페리페럴이다. 그래서 RTC 레지스터를 만지려면 일반 페리페럴과 달리 "백업 도메인 접근 허용"이라는 별도 절차(<code>PWR-&gt;CR</code>의 <code>DBP</code> 비트)가 필요하다 — 아무 때나 막 쓰면 실수로 배터리 백업 데이터를 건드릴 수 있기 때문에 걸어둔 안전장치다.</p>
<h3>클럭 소스와 프리스케일러 — 왜 두 단계로 나누는가</h3>
<p>RTC는 LSE(외부 크리스탈, 정확)/LSI(내부 RC, 부정확하지만 배선 불필요)/HSE 중 하나를 쓸 수 있다. 이 저장소는 원서와 동일하게 배선 없이 바로 되는 <strong>LSI</strong>를 쓴다(정확도가 중요한 실제 제품이면 LSE를 써야 함 — Ch08 SysTick에서 봤던 "용도에 따라 클럭 소스를 고른다"는 원칙이 여기서도 반복).</p>
<pre><code class="language-text">LSI(~32kHz) --(Asynchronous, /128)--&gt; --(Synchronous, /256)--&gt; 1Hz
</code></pre>
<p><strong>왜 프리스케일러를 한 번에 안 나누고 Asynch/Synch 두 단계로 나누는가?</strong> RTC 하드웨어 자체가 이렇게 설계돼 있다 — Asynchronous 단은 저전력 상태에서도 안정적으로 도는 1차 분주기이고, Synchronous 단은 이후 세밀한 서브초(subsecond) 타임스탬프 기능에 쓰려고 마련된 2차 분주기다. <code>RTC_ASYNCH_PREDIV=0x7F</code>(127, /128), <code>RTC_SYNCH_PREDIV=0x00F9</code>(249, /250)를 곱하면 32768에 가까워져서 결과적으로 약 1Hz 캘린더 클럭이 나온다.</p>
<h3>핵심 레지스터</h3>

레지스터 | 역할
-- | --
RTC->TR | 시간 레지스터. 시/분/초를 BCD로 저장
RTC->DR | 날짜 레지스터. 연/월/일/요일을 BCD로 저장
RTC->CR | 제어. FMT 비트로 12/24시간제 선택
RTC->ISR | 초기화 모드 진입 여부(INITF), 레지스터 동기화 여부(RSF)
RTC->PRER | Asynch/Synch 프리스케일러 값
RTC->WPR | 쓰기 보호. 0xCA→0x53 순서로 써야 잠금 해제
PWR->CR | DBP 비트로 백업 도메인 접근 허용
RCC->BDCR | 백업 도메인 제어: RTC 클럭 소스 선택, RTC 활성화
RCC->CSR | LSI 오실레이터 LSION/LSIRDY


<h3>왜 초기화 모드에 진입/해제하는 절차가 따로 있는가</h3>
<p><code>RTC-&gt;TR</code>/<code>DR</code>은 실시간으로 계속 카운트업되는 레지스터라서, 카운트가 도는 도중에 값을 직접 쓰면 하드웨어와 충돌이 난다. 그래서 값을 설정하기 전엔 반드시 "초기화 모드"(카운터를 잠시 멈춘 상태)로 들어가야 하고, 다 설정한 뒤엔 모드를 해제해 다시 카운트를 재개시켜야 한다 — <code>RSF</code>(Register Synchronization Flag) 대기는 "방금 설정한 값이 실제로 레지스터에 반영됐다"를 확인하는 절차다.</p>
<h2>2. 코드</h2>
<h3>rtc_init() 흐름 요약</h3>
<pre><code class="language-c">void rtc_init(void)
{
    RCC-&gt;APB1ENR |= PWREN;
    PWR-&gt;CR |= CR_DBP;                 /* 백업 도메인 접근 허용 */

    RCC-&gt;CSR |= CSR_LSION;
    while ((RCC-&gt;CSR &amp; CSR_LSIRDY) != CSR_LSIRDY) {}  /* LSI 준비 대기 */

    RCC-&gt;BDCR |= BDCR_BDRST;           /* 백업 도메인 리셋 */
    RCC-&gt;BDCR &amp;= ~BDCR_BDRST;

    RCC-&gt;BDCR &amp;= ~(1U &lt;&lt; 8);           /* RTCSEL = 10 (LSI) */
    RCC-&gt;BDCR |= (1U &lt;&lt; 9);
    RCC-&gt;BDCR |= BDCR_RTCEN;

    RTC-&gt;WPR = RTC_WRITE_PROTECTION_KEY_1;  /* 0xCA */
    RTC-&gt;WPR = RTC_WRITE_PROTECTION_KEY_2;  /* 0x53 */

    rtc_init_seq();                    /* 초기화 모드 진입 */

    rtc_date_config(WEEKDAY_FRIDAY, 0x19, 0x09, 0x26);
    rtc_time_config(TIME_FORMAT_PM, 0x11, 0x59, 0x55);
    RTC-&gt;CR |= CR_FMT;                 /* 24시간제 */

    rtc_set_asynch_prescaler(RTC_ASYNCH_PREDIV);
    rtc_set_synch_prescaler(RTC_SYNCH_PREDIV);

    exit_init_seq();                   /* 초기화 모드 해제 + 동기화 대기 */
    RTC-&gt;WPR = 0xFF;                   /* 쓰기 보호 재활성화 */
}

uint8_t rtc_convert_bcd2dec(uint8_t value)
{
    return (uint8_t)(((value &gt;&gt; 4U) * 10U) + (value &amp; 0x0FU));
}
</code></pre>
<h3>main.c</h3>
<pre><code class="language-c">int main(void)
{
    uart_init();
    rtc_init();

    while (1)
    {
        display_rtc_calendar();
        systick_msec_delay(1000);
    }
}
</code></pre>
<h2>3. 코드 설명 — "왜 이렇게 쓰는가"</h2>
<p><strong>왜 <code>RTC-&gt;WPR</code>에 <code>0xCA</code>, <code>0x53</code> 두 개의 "매직 넘버"를 순서대로 써야 하는가?</strong> 이건 하드웨어가 정한 키 시퀀스다. RTC 레지스터는 실수로 잘못 쓰면 시계가 완전히 틀어지는 민감한 영역이라, ST가 "의도적으로 두 개의 정확한 값을 정확한 순서로 쓴 경우에만" 잠금을 풀도록 설계해뒀다 — 랜덤한 버그로 인해 실수로 RTC 레지스터에 값이 써지는 걸 방지하는 하드웨어 차원의 안전장치다. [[Bare-metal-C-Ch16-IWDG|Ch16(IWDG)]]의 <code>KR</code> 키 시퀀스(0xCCCC/0xAAAA/0x5555)와 같은 발상.</p>
<p><strong>왜 시/분/초를 BCD(Binary-Coded Decimal)로 저장하는가?</strong> 이건 RTC 하드웨어의 설계 선택이다. BCD는 10진수 한 자리(0~9)를 4비트에 그대로 담는 방식이라(예: 59분 = <code>0b0101_1001</code> = <code>0x59</code>), 사람이 레지스터 값을 16진수로 봤을 때 그대로 "59"처럼 읽힌다는 장점이 있다. 대신 CPU 입장에선 일반 이진수가 아니라서 산술 연산(더하기 등)을 하려면 <code>rtc_convert_bcd2dec()</code>처럼 변환을 거쳐야 한다 — <code>(상위 4비트 * 10) + 하위 4비트</code>가 그 변환 공식이다.</p>
<p><strong>왜 <code>rtc_date_config()</code>/<code>rtc_time_config()</code>에서 매번 read-modify-write 헬퍼를 쓰는가?</strong> <code>RTC-&gt;TR</code> 하나의 32비트 레지스터 안에 시/분/초가 각각 몇 비트씩 나눠서 들어있다(비트필드). 시만 바꾸고 싶어도 분/초 비트는 그대로 유지해야 하므로, 항상 "해당 비트필드만 지우고(clear) 새 값을 그 자리에 끼워 넣는다(OR)" 패턴을 쓴다 — Ch02부터 계속 봐온 <code>REG &amp;= ~mask; REG |= value;</code> 패턴의 다중 필드 버전이다.</p>
<p><strong>리셋 직후 날짜가 잠깐 <code>01-01-2000</code>으로 나오는 건 왜인가?</strong> <code>RTC-&gt;DR</code>은 내부적으로 "shadow 레지스터"를 거쳐서 읽힌다. <code>exit_init_seq()</code>에서 <code>RSF</code>가 설정된 걸 확인했어도, 그 shadow 레지스터가 실제 최신 값으로 갱신되기까지 RTC 클럭 기준 한두 사이클이 더 걸릴 수 있다 — 코드 버그가 아니라 원서 예제에도 있는 하드웨어 특성이고, 몇 초 지나면 저절로 정상화된다.</p>
<h2>4. 실습 결과</h2>
<p>STM32CubeIDE 빌드+다운로드+런까지 실제 보드에서 확인 완료. 매초 시:분:초가 정확히 올라가고, 자정 롤오버(날짜가 09-19→09-20으로 넘어감)까지 확인.</p>
<p>검증 결과 (<code>arm-none-eabi-size</code>): text=2260, data=0, bss=2560, 경고 없음.</p>
<h2>5. 시험 대비 핵심 정리</h2>
<ul>
<li>Q. RTC가 일반 TIM과 다른 점은? → 백업 도메인에 있어서 메인 전원이 꺼져도(배터리로) 계속 동작하도록 설계됨</li>
<li>Q. RTC 레지스터를 만지기 전에 필요한 절차는? → PWR 클럭 활성화 → DBP로 백업 도메인 접근 허용 → WPR 키 시퀀스로 쓰기 보호 해제 → 초기화 모드 진입</li>
<li>Q. BCD로 저장하는 이유는? → 레지스터 값을 16진수로 봐도 사람이 바로 10진수처럼 읽을 수 있게 하는 하드웨어 설계</li>
<li>Q. Asynch/Synch 프리스케일러를 나누는 이유는? → Asynch는 저전력에서도 안정적인 1차 분주, Synch는 서브초 타임스탬프용 2차 분주</li>
</ul>
<hr>
<p><strong>네비게이션</strong>: 이전: [[Bare-metal-C-Ch14-EXTI|Ch14. EXTI]] · [[Bare‐metal-C-Programming|전체 목차]] · 다음: [[Bare-metal-C-Ch16-IWDG|Ch16. IWDG]]</p></body></html><!--EndFragment-->
</body>
</html>