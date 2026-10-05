<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>15. Real-Time Clock (RTC)</span></h1><h2><span>Goal</span></h2><p><span>STM32F439ZI의 </span><strong><span>RTC peripheral</span></strong><span>을 LSI clock으로 동작시키고, 현재 시간과 날짜를 UART로 출력한다.</span></p><p><span>이번 실습:</span></p><pre><code><span>LSI
 ↓
RTC Clock
 ↓
Prescaler
 ↓
1 Hz Calendar Clock
 ↓
RTC Time / Date
 ↓
UART
 ↓
PC Terminal</span></code></pre><p><span>실제 board에서 다음까지 확인했다.</span></p><pre><code><span>Time count     : PASS
1-second tick  : PASS
Date rollover  : PASS

09-19
  ↓
09-20</span></code></pre><div><hr></div><h1><span>1. RTC vs General-Purpose Timer</span></h1><p><span>Ch09 TIM2:</span></p><pre><code><span>System / Peripheral Clock
        ↓
Timer Counter
        ↓
Periodic Event</span></code></pre><p><span>RTC:</span></p><pre><code><span>Low-Speed Clock
      ↓
Backup Domain
      ↓
Calendar Hardware
      ↓
Second / Minute / Hour
Day / Month / Year</span></code></pre><p><span>RTC는 단순 counter가 아니라 </span><strong><span>시간과 날짜를 관리하는 calendar peripheral</span></strong><span>이다.</span></p><div><hr></div><h1><span>2. Backup Domain</span></h1><p><span>RTC는 일반 peripheral과 달리 </span><strong><span>Backup Domain</span></strong><span>에 존재한다.</span></p><p><span>따라서 바로 register를 수정할 수 없다.</span></p><p><span>먼저:</span></p><pre><code><span>PWR Clock Enable
       ↓
DBP = 1
       ↓
Backup Domain Write Access</span></code></pre><p><span>순서가 필요하다.</span></p><p><span>핵심:</span></p><pre><code><span>RCC-&gt;APB1ENR |= PWREN;
PWR-&gt;CR |= CR_DBP;</span></code></pre><div><hr></div><h1><span>3. RTC Clock Source</span></h1><p><span>RTC는 여러 clock source를 사용할 수 있다.</span></p><pre><code><span>LSE
→ External 32.768 kHz crystal

LSI
→ Internal low-speed RC oscillator

HSE
→ External high-speed clock division</span></code></pre><p><span>이번 실습에서는:</span></p><pre><code><span>LSI</span></code></pre><p><span>를 사용한다.</span></p><p><span>장점:</span></p><pre><code><span>External crystal 불필요
배선 불필요
간단한 실습에 적합</span></code></pre><p><span>단점:</span></p><pre><code><span>LSE보다 정확도가 낮음</span></code></pre><p><span>즉 실제 정밀 RTC application에서는 보통 LSE가 더 적합하다.</span></p><div><hr></div><h1><span>4. RTC Clock Flow</span></h1><p><span>이번 실습의 설정:</span></p><pre><code><span>LSI ≈ 32 kHz
    ↓
Asynchronous Prescaler
    ↓
Synchronous Prescaler
    ↓
≈ 1 Hz
    ↓
Calendar</span></code></pre><p><span>사용값:</span></p><pre><code><span>RTC_ASYNCH_PREDIV = 0x7F
                   = 127
                   → divide by 128

RTC_SYNCH_PREDIV  = 0x00F9
                   = 249
                   → divide by 250</span></code></pre><p><span>따라서:</span></p><pre><code><span>128 × 250
=
32000</span></code></pre><p><span>LSI가 약 32kHz라는 가정에 맞춘 설정이다.</span></p><div><hr></div><h1><span>5. Important Registers</span></h1>
Register | 역할
-- | --
RTC->TR | Hour / Minute / Second
RTC->DR | Year / Month / Day / Weekday
RTC->CR | RTC control / format
RTC->ISR | Initialization / synchronization status
RTC->PRER | Async / Sync prescaler
RTC->WPR | Write protection
RCC->CSR | LSI enable / ready
RCC->BDCR | RTC clock select / RTC enable
PWR->CR | Backup domain write access

<div><hr></div><h1><span>6. BCD</span></h1><p><span>RTC의 시간과 날짜는 일반 binary integer가 아니라 </span><strong><span>BCD</span></strong><span> 형태로 저장된다.</span></p><p><span>예:</span></p><pre><code><span>Decimal 59</span></code></pre><p><span>일반 binary:</span></p><pre><code><span>0x3B</span></code></pre><p><span>BCD:</span></p><pre><code><span>0x59</span></code></pre><p><span>BCD에서는 각 decimal digit을 4bit씩 저장한다.</span></p><pre><code><span>5 → 0101
9 → 1001

59
→ 0101 1001
→ 0x59</span></code></pre><p><span>따라서 RTC register에:</span></p><pre><code><span>0x59</span></code></pre><p><span>가 보이면 실제 값:</span></p><pre><code><span>59</span></code></pre><p><span>로 읽을 수 있다.</span></p><div><hr></div><h1><span>7. BCD to Decimal</span></h1><p><span>원본 실습 코드:</span></p><pre><code><span>uint8_t rtc_convert_bcd2dec(uint8_t value)
{
    return (uint8_t)(((value &gt;&gt; 4U) * 10U)
                     + (value &amp; 0x0FU));
}</span></code></pre><p><span>예:</span></p><pre><code><span>value = 0x59</span></code></pre><p><span>상위 nibble:</span></p><pre><code><span>0x5 × 10
=
50</span></code></pre><p><span>하위 nibble:</span></p><pre><code><span>0x9
=
9</span></code></pre><p><span>결과:</span></p><pre><code><span>50 + 9
=
59</span></code></pre><div><hr></div><h1><span>8. RTC Write Protection</span></h1><p><span>RTC 주요 register는 실수로 변경되는 것을 방지하기 위해 write protection이 걸려 있다.</span></p><p><span>Unlock sequence:</span></p><pre><code><span>RTC-&gt;WPR = 0xCA;
RTC-&gt;WPR = 0x53;</span></code></pre><p><span>순서가 중요하다.</span></p><pre><code><span>0xCA
 ↓
0x53
 ↓
RTC Write Protection Disabled</span></code></pre><p><span>설정이 끝난 후:</span></p><pre><code><span>RTC-&gt;WPR = 0xFF;</span></code></pre><p><span>로 write protection을 다시 활성화한다.</span></p><div><hr></div><h1><span>9. Practice Code Status</span></h1><p><span>현재 Notion에 전체가 명확히 남아 있는 핵심:</span></p><pre><code><span>rtc_init()
rtc_convert_bcd2dec()
main()</span></code></pre><p><span>다음 helper는 호출 구조와 역할은 남아 있지만 </span><strong><span>전체 함수 본문은 현재 기록에 보존되어 있지 않다.</span></strong></p><pre><code><span>rtc_init_seq()
exit_init_seq()

rtc_date_config()
rtc_time_config()

rtc_set_asynch_prescaler()
rtc_set_synch_prescaler()

display_rtc_calendar()</span></code></pre><p><span>따라서 없는 원본 코드를 임의로 만들어 넣지는 않는다.</span></p><div><hr></div><h1><span>10. </span><code><span>rtc.h</span></code></h1><pre><code><span>#ifndef RTC_H__
#define RTC_H__

#include &lt;stdint.h&gt;
#include "stm32f4xx.h"

/*
 * Initialize RTC using the LSI clock.
 */
void rtc_init(void);


/*
 * Convert one BCD encoded value
 * into normal decimal integer form.
 *
 * Example:
 *
 *     0x59 → 59
 */
uint8_t rtc_convert_bcd2dec(uint8_t value);


/*
 * Read RTC time/date registers and
 * print current calendar data through UART.
 *
 * Full archived implementation body
 * is not currently available.
 */
void display_rtc_calendar(void);

#endif</span></code></pre><div><hr></div><h1><span>11. RTC Definitions</span></h1><pre><code><span>#include "rtc.h"

/*
 * ============================================================
 * RCC / PWR Control Bits
 * ============================================================
 */

/*
 * APB1 PWR peripheral clock enable.
 */
#define PWREN               (1U &lt;&lt; 28)


/*
 * PWR CR DBP:
 *
 * Enable write access to Backup Domain.
 */
#define CR_DBP              (1U &lt;&lt; 8)


/*
 * RCC CSR LSION:
 *
 * Enable internal low-speed oscillator.
 */
#define CSR_LSION           (1U &lt;&lt; 0)


/*
 * RCC CSR LSIRDY:
 *
 * Indicates LSI oscillator is stable.
 */
#define CSR_LSIRDY          (1U &lt;&lt; 1)


/*
 * Backup Domain Reset.
 */
#define BDCR_BDRST          (1U &lt;&lt; 16)


/*
 * RTC Enable.
 */
#define BDCR_RTCEN          (1U &lt;&lt; 15)


/*
 * ============================================================
 * RTC Write Protection
 * ============================================================
 */

#define RTC_WRITE_PROTECTION_KEY_1   0xCAU
#define RTC_WRITE_PROTECTION_KEY_2   0x53U


/*
 * ============================================================
 * Prescaler
 * ============================================================
 */

#define RTC_ASYNCH_PREDIV   0x7FU
#define RTC_SYNCH_PREDIV    0x00F9U</span></code></pre><div><hr></div><h1><span>12. </span><code><span>rtc_init()</span></code></h1><pre><code><span>void rtc_init(void)
{
    /*
     * --------------------------------------------------------
     * Step 1. Enable PWR Peripheral Clock
     * --------------------------------------------------------
     *
     * RTC belongs to the Backup Domain.
     *
     * Backup-domain write permission is controlled
     * through the PWR peripheral.
     */
    RCC-&gt;APB1ENR |= PWREN;


    /*
     * --------------------------------------------------------
     * Step 2. Enable Backup Domain Write Access
     * --------------------------------------------------------
     *
     * DBP = Disable Backup-domain Protection.
     *
     * DBP = 1
     *
     * allows RTC / backup domain registers
     * to be modified.
     */
    PWR-&gt;CR |= CR_DBP;


    /*
     * --------------------------------------------------------
     * Step 3. Enable LSI
     * --------------------------------------------------------
     *
     * LSI:
     *
     *     Low-Speed Internal RC oscillator
     *
     * Used as the RTC source in this project.
     */
    RCC-&gt;CSR |= CSR_LSION;


    /*
     * --------------------------------------------------------
     * Step 4. Wait Until LSI Is Stable
     * --------------------------------------------------------
     *
     * LSIRDY = 1
     *
     * means the LSI oscillator is ready.
     *
     * RTC clock should not be configured until
     * the selected source clock is stable.
     */
    while ((RCC-&gt;CSR &amp; CSR_LSIRDY) != CSR_LSIRDY)
    {
    }


    /*
     * --------------------------------------------------------
     * Step 5. Reset Backup Domain
     * --------------------------------------------------------
     *
     * BDRST = 1
     *
     * resets RTC / backup-domain configuration.
     */
    RCC-&gt;BDCR |= BDCR_BDRST;


    /*
     * Release reset.
     */
    RCC-&gt;BDCR &amp;= ~BDCR_BDRST;


    /*
     * --------------------------------------------------------
     * Step 6. Select LSI as RTC Clock
     * --------------------------------------------------------
     *
     * RTCSEL field is configured to:
     *
     *     10b
     *
     * for LSI.
     *
     * Existing code performs this by:
     *
     * bit8 = 0
     * bit9 = 1
     */
    RCC-&gt;BDCR &amp;= ~(1U &lt;&lt; 8);
    RCC-&gt;BDCR |=  (1U &lt;&lt; 9);


    /*
     * --------------------------------------------------------
     * Step 7. Enable RTC
     * --------------------------------------------------------
     */
    RCC-&gt;BDCR |= BDCR_RTCEN;


    /*
     * --------------------------------------------------------
     * Step 8. Disable RTC Write Protection
     * --------------------------------------------------------
     *
     * Hardware-defined unlock sequence:
     *
     *     0xCA
     *       ↓
     *     0x53
     */
    RTC-&gt;WPR = RTC_WRITE_PROTECTION_KEY_1;
    RTC-&gt;WPR = RTC_WRITE_PROTECTION_KEY_2;


    /*
     * --------------------------------------------------------
     * Step 9. Enter RTC Initialization Mode
     * --------------------------------------------------------
     *
     * RTC calendar registers must be configured
     * while the RTC is in initialization mode.
     *
     * Full helper body is not preserved
     * in the current archive.
     */
    rtc_init_seq();


    /*
     * --------------------------------------------------------
     * Step 10. Configure Date
     * --------------------------------------------------------
     *
     * Existing practice value:
     *
     *     Weekday : Friday
     *     Date    : 19
     *     Month   : 09
     *     Year    : 26
     *
     * Values are BCD encoded.
     */
    rtc_date_config(
        WEEKDAY_FRIDAY,
        0x19,
        0x09,
        0x26
    );


    /*
     * --------------------------------------------------------
     * Step 11. Configure Time
     * --------------------------------------------------------
     *
     * Existing practice:
     *
     *     11:59:55 PM
     *
     * Starting close to midnight allows
     * date rollover to be tested quickly.
     */
    rtc_time_config(
        TIME_FORMAT_PM,
        0x11,
        0x59,
        0x55
    );


    /*
     * --------------------------------------------------------
     * Step 12. RTC Time Format
     * --------------------------------------------------------
     *
     * IMPORTANT:
     *
     * The archived Notion source contains:
     *
     *     RTC-&gt;CR |= CR_FMT;
     *
     * together with the comment "24-hour format".
     *
     * However the same source calls:
     *
     *     TIME_FORMAT_PM
     *
     * so the archived notes are internally inconsistent
     * regarding 12-hour / 24-hour format.
     *
     * Keep this as a re-test item and verify CR.FMT
     * against the STM32F439 RTC Reference Manual
     * before finalizing the driver.
     */
    RTC-&gt;CR |= CR_FMT;


    /*
     * --------------------------------------------------------
     * Step 13. Configure Asynchronous Prescaler
     * --------------------------------------------------------
     *
     * 0x7F = 127
     *
     * Actual division:
     *
     *     127 + 1
     *     = 128
     */
    rtc_set_asynch_prescaler(
        RTC_ASYNCH_PREDIV
    );


    /*
     * --------------------------------------------------------
     * Step 14. Configure Synchronous Prescaler
     * --------------------------------------------------------
     *
     * 0xF9 = 249
     *
     * Actual division:
     *
     *     249 + 1
     *     = 250
     */
    rtc_set_synch_prescaler(
        RTC_SYNCH_PREDIV
    );


    /*
     * --------------------------------------------------------
     * Step 15. Exit Initialization Mode
     * --------------------------------------------------------
     *
     * Calendar counting starts/resumes.
     *
     * Helper also waits for register synchronization
     * in the original experiment flow.
     */
    exit_init_seq();


    /*
     * --------------------------------------------------------
     * Step 16. Re-enable RTC Write Protection
     * --------------------------------------------------------
     */
    RTC-&gt;WPR = 0xFF;
}</span></code></pre><div><hr></div><h1><span>13. Why Start at </span><code><span>11:59:55 PM</span></code><span>?</span></h1><p><span>이 값은 임의로 고른 것이 아니라 </span><strong><span>날짜 rollover를 빠르게 검증하기 위해 유리한 test condition</span></strong><span>이다.</span></p><pre><code><span>11:59:55 PM
 ↓
11:59:56
 ↓
11:59:57
 ↓
11:59:58
 ↓
11:59:59
 ↓
12:00:00</span></code></pre><p><span>동시에 날짜:</span></p><pre><code><span>09-19
  ↓
09-20</span></code></pre><p><span>이 되는지 확인할 수 있다.</span></p><p><span>즉 단순히 RTC가 증가하는 것뿐 아니라:</span></p><pre><code><span>Second rollover
Minute rollover
Hour rollover
Date rollover</span></code></pre><p><span>를 한 번에 검증할 수 있다.</span></p><div><hr></div><h1><span>14. Initialization Mode</span></h1><p><span>RTC는 계속 시간을 count하고 있기 때문에 calendar register를 동작 중에 아무 때나 수정하면 안 된다.</span></p><p><span>설정 과정:</span></p><pre><code><span>Normal RTC Operation
        ↓
Enter Init Mode
        ↓
Calendar Counter Paused
        ↓
Configure
TR / DR / PRER / CR
        ↓
Exit Init Mode
        ↓
RTC Counting Starts</span></code></pre><p><span>이 과정을 helper:</span></p><pre><code><span>rtc_init_seq()
exit_init_seq()</span></code></pre><p><span>가 담당한다.</span></p><div><hr></div><h1><span>15. Why Wait for Flags?</span></h1><p><span>Bare-metal peripheral initialization에서는:</span></p><pre><code><span>Write configuration</span></code></pre><p><span>만 하고 바로 다음 단계로 넘어가면 안 되는 경우가 많다.</span></p><p><span>예:</span></p><pre><code><span>RCC-&gt;CSR |= CSR_LSION;

while ((RCC-&gt;CSR &amp; CSR_LSIRDY)
       != CSR_LSIRDY)
{
}</span></code></pre><p><span>이는:</span></p><pre><code><span>LSI Enable
   ↓
Oscillator starting...
   ↓
Not Ready
   ↓
Not Ready
   ↓
LSIRDY = 1
   ↓
Continue</span></code></pre><p><span>라는 hardware synchronization 과정이다.</span></p><p><span>이 패턴은 이후에도 반복된다.</span></p><pre><code><span>Enable
 ↓
Wait Ready Flag
 ↓
Configure Next Stage</span></code></pre><div><hr></div><h1><span>16. </span><code><span>rtc_convert_bcd2dec()</span></code></h1><pre><code><span>uint8_t rtc_convert_bcd2dec(uint8_t value)
{
    /*
     * Upper nibble contains the tens digit.
     *
     * Example:
     *
     *     0x59 &gt;&gt; 4
     *     =
     *     0x05
     *
     *     5 × 10
     *     =
     *     50
     */
    uint8_t tens =
        (uint8_t)((value &gt;&gt; 4U) * 10U);


    /*
     * Lower nibble contains the ones digit.
     *
     *     0x59 &amp; 0x0F
     *     =
     *     9
     */
    uint8_t ones =
        (uint8_t)(value &amp; 0x0FU);


    /*
     * 50 + 9 = 59
     */
    return (uint8_t)(tens + ones);
}</span></code></pre><p><span>원본의 한 줄 형태:</span></p><pre><code><span>return (uint8_t)(((value &gt;&gt; 4U) * 10U)
                 + (value &amp; 0x0FU));</span></code></pre><p><span>과 동일한 동작이다.</span></p><div><hr></div><h1><span>17. </span><code><span>main.c</span></code></h1><pre><code><span>#include "rtc.h"
#include "uart.h"
#include "systick.h"

int main(void)
{
    /*
     * --------------------------------------------------------
     * Step 1. Initialize UART
     * --------------------------------------------------------
     *
     * Current RTC date/time is printed
     * through USART3.
     */
    uart_init();


    /*
     * --------------------------------------------------------
     * Step 2. Initialize RTC
     * --------------------------------------------------------
     *
     * RTC setup:
     *
     *     Clock Source → LSI
     *     Prescaler
     *     Date
     *     Time
     */
    rtc_init();


    while (1)
    {
        /*
         * ----------------------------------------------------
         * Step 3. Read and Display RTC Calendar
         * ----------------------------------------------------
         *
         * Expected information:
         *
         *     Hour
         *     Minute
         *     Second
         *     Month
         *     Day
         *     Year
         *
         * The complete archived implementation of
         * display_rtc_calendar() is not currently
         * preserved in the source notes.
         */
        display_rtc_calendar();


        /*
         * ----------------------------------------------------
         * Step 4. Print Approximately Once Per Second
         * ----------------------------------------------------
         *
         * SysTick driver from Ch08 is reused.
         */
        systick_msec_delay(1000);
    }
}</span></code></pre><div><hr></div><h1><span>18. Complete RTC Initialization Flow</span></h1><pre><code><span>rtc_init()
   │
   ├── PWR Clock Enable
   │
   ├── DBP = 1
   │
   ├── LSI Enable
   │
   ├── Wait LSIRDY
   │
   ├── Backup Domain Reset
   │
   ├── RTCSEL = LSI
   │
   ├── RTC Enable
   │
   ├── WPR Unlock
   │
   ├── Enter Init Mode
   │
   ├── Date Configure
   │
   ├── Time Configure
   │
   ├── Prescaler Configure
   │
   ├── Exit Init Mode
   │
   └── WPR Lock</span></code></pre><div><hr></div><h1><span>19. Runtime Flow</span></h1><pre><code><span>LSI
 ↓
RTC Prescaler
 ↓
1-second Calendar Tick
 ↓
TR / DR Update
 ↓
display_rtc_calendar()
 ↓
BCD → Decimal
 ↓
UART
 ↓
PC Terminal</span></code></pre><div><hr></div><h1><span>20. TR — Time Register</span></h1><p><span>RTC time register stores:</span></p><pre><code><span>Hours
Minutes
Seconds</span></code></pre><p><span>개념적으로:</span></p><pre><code><span>TR
┌────────┬─────────┬─────────┐
│ Hour   │ Minute  │ Second  │
└────────┴─────────┴─────────┘</span></code></pre><p><span>각 field는 BCD encoded value다.</span></p><p><span>예:</span></p><pre><code><span>11:59:55</span></code></pre><p><span>이면 register field들을 사람이 hex로 봤을 때:</span></p><pre><code><span>11
59
55</span></code></pre><p><span>처럼 읽기 쉽다.</span></p><div><hr></div><h1><span>21. DR — Date Register</span></h1><p><span>RTC date register에는:</span></p><pre><code><span>Year
Month
Date
Weekday</span></code></pre><p><span>정보가 저장된다.</span></p><p><span>이번 초기값:</span></p><pre><code><span>Year    = 0x26
Month   = 0x09
Date    = 0x19
Weekday = Friday</span></code></pre><p><span>자정이 지나면 hardware calendar가 자동으로:</span></p><pre><code><span>09-19
 ↓
09-20</span></code></pre><p><span>으로 증가시킨다.</span></p><div><hr></div><h1><span>22. Shadow Register Note</span></h1><p><span>RTC register read는 내부 shadow register와 관련된 synchronization이 존재한다.</span></p><p><span>기존 실습에서 reset 직후 순간적으로:</span></p><pre><code><span>01-01-2000</span></code></pre><p><span>처럼 초기값이 표시될 수 있다는 기록이 있었다.</span></p><p><span>그 후 RTC register synchronization이 끝나면 실제 설정한 calendar 값이 표시됐다.</span></p><p><span>따라서 reset 직후 한 번의 잘못된 화면만 보고:</span></p><pre><code><span>RTC initialization failed</span></code></pre><p><span>라고 바로 판단하면 안 된다.</span></p><div><hr></div><h1><span>23. Important Re-Test Item — </span><code><span>CR.FMT</span></code></h1><p><span>현재 보존된 실습 코드에는:</span></p><pre><code><span>rtc_time_config(
    TIME_FORMAT_PM,
    0x11,
    0x59,
    0x55
);

RTC-&gt;CR |= CR_FMT;</span></code></pre><p><span>가 있고, 기존 주석은:</span></p><pre><code><span>24시간제</span></code></pre><p><span>라고 되어 있다.</span></p><p><span>하지만:</span></p><pre><code><span>TIME_FORMAT_PM</span></code></pre><p><span>이라는 설정과 같은 코드 안에 존재하므로 </span><strong><span>12/24-hour format에 대한 기록이 내부적으로 일관되지 않는다.</span></strong></p><p><span>따라서 재실습 시 반드시:</span></p><pre><code><span>STM32F439 RTC CR.FMT definition</span></code></pre><p><span>을 Reference Manual에서 다시 확인하고 최종 코드의:</span></p><pre><code><span>FMT
AM/PM
Hour encoding</span></code></pre><p><span>을 일치시킨다.</span></p><p><span>이 부분은 현재 Wiki에서 “검증 필요” 항목으로 남긴다.</span></p><div><hr></div><h1><span>24. Build Result</span></h1><p><span>기존 실습:</span></p><pre><code><span>Build    : PASS
Download : PASS
Run      : PASS</span></code></pre><p><span>Program size:</span></p><pre><code><span>text = 2260 bytes
data = 0 bytes
bss  = 2560 bytes</span></code></pre><p><span>경고 없이 build 완료.</span></p><div><hr></div><h1><span>25. Board Result</span></h1><p><span>실제 terminal에서:</span></p><pre><code><span>Second
 ↓
Second
 ↓
Second</span></code></pre><p><span>가 약 1초씩 증가하는 것을 확인했다.</span></p><p><span>또한:</span></p><pre><code><span>09-19
11:59:59 PM</span></code></pre><p><span>이후:</span></p><pre><code><span>09-20
12:00:00</span></code></pre><p><span>으로 날짜가 넘어가는 것을 확인했다.</span></p><p><span>즉:</span></p><pre><code><span>Second increment PASS
Minute rollover PASS
Hour rollover PASS
Date rollover PASS</span></code></pre><p><span>로 볼 수 있다.</span></p><div><hr></div><h1><span>26. Verification</span></h1><h2><span>1. Build</span></h2><pre><code><span>make clean
make</span></code></pre><p><span>Expected:</span></p><pre><code><span>text = 2260
data = 0
bss  = 2560</span></code></pre><div><hr></div><h2><span>2. LSI</span></h2><p><span>Debugger:</span></p><pre><code><span>RCC-&gt;CSR</span></code></pre><p><span>확인:</span></p><pre><code><span>LSION  = 1
LSIRDY = 1</span></code></pre><div><hr></div><h2><span>3. Backup Domain</span></h2><p><span>확인:</span></p><pre><code><span>PWR-&gt;CR</span></code></pre><p><span>Expected:</span></p><pre><code><span>DBP = 1</span></code></pre><p><span>initialization 중 backup domain access가 허용되었는지 확인한다.</span></p><div><hr></div><h2><span>4. RTC Clock Source</span></h2><p><span>확인:</span></p><pre><code><span>RCC-&gt;BDCR</span></code></pre><p><span>확인할 항목:</span></p><pre><code><span>RTCSEL
RTCEN</span></code></pre><p><span>Expected:</span></p><pre><code><span>RTC Clock Source = LSI
RTC Enable       = 1</span></code></pre><div><hr></div><h2><span>5. Prescaler</span></h2><p><span>확인:</span></p><pre><code><span>RTC-&gt;PRER</span></code></pre><p><span>Expected:</span></p><pre><code><span>Asynchronous = 0x7F
Synchronous  = 0x00F9</span></code></pre><div><hr></div><h2><span>6. Time Register</span></h2><p><span>Watch:</span></p><pre><code><span>RTC-&gt;TR</span></code></pre><p><span>초가 증가하는지 확인한다.</span></p><pre><code><span>55
56
57
58
59
00</span></code></pre><div><hr></div><h2><span>7. Date Register</span></h2><p><span>자정 전:</span></p><pre><code><span>RTC-&gt;DR
→ 09-19</span></code></pre><p><span>자정 후:</span></p><pre><code><span>RTC-&gt;DR
→ 09-20</span></code></pre><p><span>인지 확인한다.</span></p><div><hr></div><h1><span>27. Screenshots to Add</span></h1><pre><code><span>images/ch15_build.png
images/ch15_lsi.png
images/ch15_rtc_registers.png
images/ch15_time_before_midnight.png
images/ch15_time_after_midnight.png
images/ch15_rollover_terminal.png</span></code></pre><p><span>가장 중요한 evidence:</span></p><pre><code><span>11:59:59 / 09-19
        ↓
12:00:00 / 09-20</span></code></pre><p><span>terminal 화면이다.</span></p><p><span>이 한 장이:</span></p><pre><code><span>RTC counting
+
Time rollover
+
Calendar rollover</span></code></pre><p><span>를 동시에 보여준다.</span></p><div><hr></div><h1><span>28. Key Points</span></h1><pre><code><span>LSI
 ↓
Backup Domain
 ↓
RTC
 ↓
Prescaler
 ↓
Calendar
 ↓
BCD Time / Date
 ↓
UART</span></code></pre><ul><li><p><span>RTC는 일반 timer와 달리 calendar hardware다.</span></p></li><li><p><span>RTC는 Backup Domain에 존재한다.</span></p></li><li><p><span>RTC register를 수정하려면 </span><code><span>DBP</span></code><span>로 backup domain write access를 허용해야 한다.</span></p></li><li><p><span>이번 실습은 LSI를 RTC clock source로 사용한다.</span></p></li><li><p><span>LSI를 enable한 후 </span><code><span>LSIRDY</span></code><span>를 기다린다.</span></p></li><li><p><span>RTC register write 전 </span><code><span>0xCA → 0x53</span></code><span> key sequence로 write protection을 해제한다.</span></p></li><li><p><span>RTC 설정은 initialization mode에서 수행한다.</span></p></li><li><p><code><span>TR</span></code><span>은 time, </span><code><span>DR</span></code><span>은 date를 저장한다.</span></p></li><li><p><span>RTC 값은 BCD 형식으로 저장된다.</span></p></li><li><p><code><span>0x59</span></code><span> BCD는 decimal </span><code><span>59</span></code><span>를 의미한다.</span></p></li><li><p><span>Prescaler는 </span><code><span>0x7F / 0x00F9</span></code><span> 설정을 사용했다.</span></p></li><li><p><span>실제 board에서 </span><strong><span>1초 증가와 09-19 → 09-20 날짜 rollover를 검증 완료</span></strong><span>했다.</span></p></li><li><p><span>기존 기록의 </span><code><span>CR.FMT</span></code><span>와 </span><code><span>TIME_FORMAT_PM</span></code><span> 조합은 재실습 시 다시 확인해야 한다.</span></p></li></ul></body></html><!--EndFragment-->
</body>
</html>