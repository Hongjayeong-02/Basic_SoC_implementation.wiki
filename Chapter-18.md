<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>18. Power Management — Standby Mode + Wakeup Pin</span></h1><blockquote><p><strong><span>Verification Status</span></strong></p><pre><code><span>Build / Link       : PASS
B1 → Standby Entry : PASS
PA0 WKUP → Wakeup  : NOT VERIFIED</span></code></pre><p><span>Standby 진입까지는 실제 NUCLEO-F439ZI에서 확인했다.</span></p><p><span>PA0(WKUP)을 이용한 wake-up은 점퍼선이 없어 아직 검증하지 못했다.</span></p></blockquote><div><hr></div><h2><span>Goal</span></h2><p><span>NUCLEO-F439ZI의 B1 버튼을 눌러 STM32F439ZI를 </span><strong><span>Standby Mode</span></strong><span>로 진입시킨다.</span></p><p><span>이후 PA0의 WKUP 기능을 사용하여 다시 system을 깨우는 구조를 이해한다.</span></p><pre><code><span>Normal Operation
      ↓
B1 Press
      ↓
PC13 EXTI
      ↓
LED OFF
      ↓
Configure Standby
      ↓
SLEEPDEEP = 1
      ↓
__WFI()
      ↓
STANDBY</span></code></pre><p><span>Wake-up 목표:</span></p><pre><code><span>PA0 WKUP
LOW → HIGH
      ↓
Wakeup Event
      ↓
System Reset
      ↓
main() from beginning
      ↓
SBF Check
      ↓
"System resume from Standby....."</span></code></pre><div><hr></div><h1><span>1. STM32 Low-Power Modes</span></h1><p><span>STM32F4의 대표적인 low-power mode:</span></p>
Mode | 절전 수준 | Wake-up | 특징
-- | -- | -- | --
Sleep | 낮음 | 빠름 | CPU core 중심으로 정지
Stop | 중간 | 보통 | 주요 system clock 정지
Standby | 가장 높음 | 가장 느림 | 대부분의 회로와 SRAM 상태 소실

<div><hr></div><h1><span>5. Board Signals</span></h1><p><span>이번 실습:</span></p><pre><code><span>B1
→ PC13
→ EXTI13
→ Standby 진입</span></code></pre><p><span>Wake-up target:</span></p><pre><code><span>PA0
→ WKUP pin</span></code></pre><p><span>LED:</span></p><pre><code><span>LD1
→ PB0</span></code></pre><p><span>LED 상태를 이용해:</span></p><pre><code><span>ON
→ Normal Operation

OFF
→ Entering Standby</span></code></pre><p><span>를 표시한다.</span></p><div><hr></div><h1><span>6. Practice Code</span></h1><p><span>Project:</span></p><pre><code><span>Inc/
├── gpio.h
├── gpio_exti.h
├── standby_mode.h
└── uart.h

Src/
├── gpio.c
├── gpio_exti.c
├── standby_mode.c
├── uart.c
└── main.c</span></code></pre><p><span>Ch07:</span></p><pre><code><span>GPIO</span></code></pre><p><span>Ch10:</span></p><pre><code><span>UART</span></code></pre><p><span>Ch14:</span></p><pre><code><span>EXTI</span></code></pre><p><span>driver를 재사용한다.</span></p><div><hr></div><h1><span>7. </span><code><span>standby_mode.h</span></code></h1><pre><code><span>#ifndef STANDBY_MODE_H__
#define STANDBY_MODE_H__

#include &lt;stdint.h&gt;
#include "stm32f4xx.h"

/*
 * Configure PA0 as the external WKUP input.
 */
void wakeup_pin_init(void);


/*
 * Configure Standby mode and enter low-power state.
 */
void standby_wakeup_pin_setup(void);


/*
 * Return the current PA0 input state.
 *
 * Complete archived function body was not preserved
 * in the current Notion source.
 */
uint8_t get_wakeup_pin_state(void);

#endif</span></code></pre><div><hr></div><h1><span>8. </span><code><span>wakeup_pin_init()</span></code></h1><pre><code><span>void wakeup_pin_init(void)
{
    /*
     * --------------------------------------------------------
     * Step 1. Enable GPIOA Clock
     * --------------------------------------------------------
     *
     * PA0 is used as the WKUP input pin.
     */
    RCC-&gt;AHB1ENR |= RCC_AHB1ENR_GPIOAEN;


    /*
     * --------------------------------------------------------
     * Step 2. Configure PA0 as Input
     * --------------------------------------------------------
     *
     * MODER<span>[1:0]</span>:
     *
     *     00 = Input
     *
     * Clear both bits.
     */
    GPIOA-&gt;MODER &amp;= ~(1U &lt;&lt; 0);
    GPIOA-&gt;MODER &amp;= ~(1U &lt;&lt; 1);


    /*
     * --------------------------------------------------------
     * Step 3. Disable Internal Pull-up / Pull-down
     * --------------------------------------------------------
     *
     * PUPDR<span>[1:0]</span>:
     *
     *     00 = No Pull
     *
     * External wiring directly determines
     * whether PA0 is LOW or HIGH.
     */
    GPIOA-&gt;PUPDR &amp;= ~(1U &lt;&lt; 0);
    GPIOA-&gt;PUPDR &amp;= ~(1U &lt;&lt; 1);
}</span></code></pre><div><hr></div><h1><span>9. </span><code><span>standby_wakeup_pin_setup()</span></code></h1><p><span>아래는 기존 실습에 보존된 핵심 코드다.</span></p><pre><code><span>void standby_wakeup_pin_setup(void)
{
    /*
     * --------------------------------------------------------
     * Step 1. Check Wakeup Pin State
     * --------------------------------------------------------
     *
     * ORIGINAL PRACTICE CODE:
     */
    while (get_wakeup_pin_state() == 0U)
    {
    }


    /*
     * IMPORTANT — RE-TEST REQUIRED
     *
     * Existing notes described the code above as:
     *
     *     "wait until PA0 is stably LOW"
     *
     * However the actual C condition means:
     *
     *     while PA0 == 0
     *         keep waiting
     *
     * Therefore this loop exits only when:
     *
     *     PA0 != 0
     *     → HIGH
     *
     * The code and archived explanation do not agree.
     *
     * Because PA0 wake-up was NOT hardware-tested,
     * do not silently change this condition.
     *
     * Verify the intended PA0 sequence during re-test.
     */


    /*
     * --------------------------------------------------------
     * Step 2. Temporarily Disable Wakeup Pin
     * --------------------------------------------------------
     *
     * PWR-&gt;CSR bit8 controls the wakeup pin.
     *
     * Disable it before clearing the old
     * wakeup condition.
     */
    PWR-&gt;CSR &amp;= ~(1U &lt;&lt; 8);


    /*
     * --------------------------------------------------------
     * Step 3. Clear Wakeup Flag
     * --------------------------------------------------------
     *
     * PWR-&gt;CR bit2:
     *
     *     CWUF
     *
     * Clears a previously latched wakeup event.
     */
    PWR-&gt;CR |= (1U &lt;&lt; 2);


    /*
     * --------------------------------------------------------
     * Step 4. Enable Wakeup Pin Again
     * --------------------------------------------------------
     *
     * PA0 WKUP detection becomes active.
     */
    PWR-&gt;CSR |= (1U &lt;&lt; 8);


    /*
     * --------------------------------------------------------
     * Step 5. Select Standby Mode
     * --------------------------------------------------------
     *
     * set_power_mode(PWR_MODE_STANDBY)
     *
     * configures PWR-&gt;CR.PDDS.
     *
     * Full helper implementation is not preserved
     * in the archived chapter source.
     */
    set_power_mode(PWR_MODE_STANDBY);


    /*
     * --------------------------------------------------------
     * Step 6. Enable Deep Sleep at Cortex-M4 Level
     * --------------------------------------------------------
     *
     * SCB SCR bit2:
     *
     *     SLEEPDEEP = 1
     *
     * Tells the Cortex-M core that WFI should
     * enter a deep low-power mode.
     */
    SCB-&gt;SCR |= (1U &lt;&lt; 2);


    /*
     * --------------------------------------------------------
     * Step 7. Wait For Interrupt
     * --------------------------------------------------------
     *
     * __WFI()
     *
     * WFI = Wait For Interrupt
     *
     * With:
     *
     *     PDDS = 1
     *     SLEEPDEEP = 1
     *
     * this instruction causes the MCU
     * to enter Standby.
     *
     * After this point normal code execution stops.
     */
    __WFI();


    /*
     * In Standby mode, successful wake-up causes
     * a reset-like restart.
     *
     * Therefore normal execution is not expected
     * to continue here.
     */
}</span></code></pre><div><hr></div><h1><span>10. Critical Re-Test Item — PA0 Condition</span></h1><p><span>이 chapter에서 가장 중요한 미확인 부분이다.</span></p><p><span>현재 코드:</span></p><pre><code><span>while (get_wakeup_pin_state() == 0U)
{
}</span></code></pre><p><span>logic:</span></p><pre><code><span>PA0 = 0
 ↓
Stay in while()

PA0 = 1
 ↓
Exit while()</span></code></pre><p><span>즉 코드만 해석하면:</span></p><pre><code><span>Wait until PA0 becomes HIGH</span></code></pre><p><span>이다.</span></p><p><span>하지만 기존 설명은:</span></p><pre><code><span>PA0이 LOW로 안정될 때까지 대기</span></code></pre><p><span>라고 기록되어 있었다.</span></p><p><span>둘은 같은 의미가 아니다.</span></p><p><span>따라서 재실습에서는 debugger나 UART를 사용해서 반드시:</span></p><pre><code><span>PA0 LOW일 때 함수 진행 여부
PA0 HIGH일 때 함수 진행 여부</span></code></pre><p><span>를 먼저 확인한다.</span></p><p><span>이 부분은 </span><strong><span>PA0 wake-up 자체가 아직 미검증이므로 현재 임의로 수정하지 않는다.</span></strong></p><div><hr></div><h1><span>11. </span><code><span>main.c</span></code></h1><pre><code><span>#include "gpio.h"
#include "gpio_exti.h"
#include "standby_mode.h"
#include "uart.h"


/*
 * Check whether this boot occurred
 * after leaving Standby mode.
 */
static void check_reset_source(void);


/*
 * Called from EXTI interrupt path.
 */
static void exti_callback(void);


int main(void)
{
    /*
     * --------------------------------------------------------
     * Step 1. Initialize UART
     * --------------------------------------------------------
     *
     * Used to report wakeup status.
     */
    uart_init();


    /*
     * --------------------------------------------------------
     * Step 2. Initialize LD1
     * --------------------------------------------------------
     *
     * PB0 → LD1
     */
    led_init();


    /*
     * --------------------------------------------------------
     * Step 3. Initialize PA0 Wakeup Input
     * --------------------------------------------------------
     */
    wakeup_pin_init();


    /*
     * --------------------------------------------------------
     * Step 4. Check Previous Reset Source
     * --------------------------------------------------------
     *
     * Standby wake-up causes main() to restart.
     *
     * Therefore check SBF early during boot.
     */
    check_reset_source();


    /*
     * --------------------------------------------------------
     * Step 5. Indicate Normal Operation
     * --------------------------------------------------------
     *
     * LED ON:
     *
     *     board is awake
     */
    led_on();


    /*
     * --------------------------------------------------------
     * Step 6. Configure B1 EXTI
     * --------------------------------------------------------
     *
     * B1:
     *
     *     PC13
     *        ↓
     *     EXTI13
     *        ↓
     *     Standby entry
     */
    pc13_exti_init();


    while (1)
    {
        /*
         * Main loop has no polling task.
         *
         * B1 interrupt triggers Standby entry.
         */
    }
}</span></code></pre><div><hr></div><h1><span>12. </span><code><span>check_reset_source()</span></code></h1><pre><code><span>static void check_reset_source(void)
{
    /*
     * --------------------------------------------------------
     * Step 1. Enable Power Controller Clock
     * --------------------------------------------------------
     *
     * PWR peripheral belongs to APB1.
     */
    RCC-&gt;APB1ENR |= RCC_APB1ENR_PWREN;


    /*
     * --------------------------------------------------------
     * Step 2. Check Standby Flag
     * --------------------------------------------------------
     *
     * SBF:
     *
     *     Standby Flag
     *
     * If set:
     *
     *     this boot followed Standby mode.
     */
    if ((PWR-&gt;CSR &amp; PWR_CSR_SBF)
        == PWR_CSR_SBF)
    {
        /*
         * -----------------------------------------------
         * Clear Standby Flag
         * -----------------------------------------------
         *
         * CSBF:
         *
         *     Clear Standby Flag
         */
        PWR-&gt;CR |= PWR_CR_CSBF;


        /*
         * Inform the user that this boot occurred
         * after Standby wake-up.
         *
         * NOTE:
         *
         * This exact message is the EXPECTED output.
         *
         * Actual PA0 wake-up has not yet been verified.
         */
        uart_write_string(
            "System resume from Standby.....\r\n"
        );


        /*
         * ORIGINAL PRACTICE CODE
         *
         * Same PA0 condition appears here.
         *
         * Again:
         *
         *     while state == 0
         *
         * means the function waits while LOW
         * and exits when HIGH.
         *
         * Re-test required.
         */
        while (get_wakeup_pin_state() == 0U)
        {
        }
    }


    /*
     * --------------------------------------------------------
     * Step 3. Check Wakeup Flag
     * --------------------------------------------------------
     *
     * WUF:
     *
     *     Wakeup Flag
     */
    if ((PWR-&gt;CSR &amp; PWR_CSR_WUF)
        == PWR_CSR_WUF)
    {
        /*
         * Clear WUF for the next low-power cycle.
         */
        PWR-&gt;CR |= PWR_CR_CWUF;
    }
}</span></code></pre><div><hr></div><h1><span>13. EXTI Callback</span></h1><pre><code><span>static void exti_callback(void)
{
    /*
     * --------------------------------------------------------
     * Step 1. Turn LED OFF
     * --------------------------------------------------------
     *
     * This is the last visible indication
     * before entering Standby.
     *
     * It must happen BEFORE __WFI().
     */
    led_off();


    /*
     * --------------------------------------------------------
     * Step 2. Enter Standby
     * --------------------------------------------------------
     */
    standby_wakeup_pin_setup();


    /*
     * Once __WFI() enters Standby,
     * normal execution stops.
     */
}</span></code></pre><div><hr></div><h1><span>14. Why LED OFF Before </span><code><span>__WFI()</span></code><span>?</span></h1><p><span>Consider:</span></p><pre><code><span>standby_wakeup_pin_setup();
led_off();</span></code></pre><p><span>If </span><code><span>standby_wakeup_pin_setup()</span></code><span> reaches:</span></p><pre><code><span>__WFI();</span></code></pre><p><span>and Standby is successfully entered:</span></p><pre><code><span>CPU execution stops</span></code></pre><p><span>so:</span></p><pre><code><span>led_off();</span></code></pre><p><span>is never executed.</span></p><p><span>Therefore correct ordering:</span></p><pre><code><span>led_off();

standby_wakeup_pin_setup();</span></code></pre><p><span>이다.</span></p><p><span>즉:</span></p><pre><code><span>LED OFF
 ↓
WFI
 ↓
Standby</span></code></pre><p><span>이다.</span></p><div><hr></div><h1><span>15. Standby Entry Flow</span></h1><p><span>B1 press:</span></p><pre><code><span>B1
 ↓
PC13 Rising Edge
 ↓
EXTI13
 ↓
EXTI15_10_IRQHandler
 ↓
exti_callback()
 ↓
LED OFF
 ↓
Wakeup Flag Clear
 ↓
Wakeup Pin Enable
 ↓
PDDS = 1
 ↓
SLEEPDEEP = 1
 ↓
__WFI()
 ↓
STANDBY</span></code></pre><p><span>이 부분은 실제 board에서 확인했다.</span></p><div><hr></div><h1><span>16. Why </span><code><span>SLEEPDEEP</span></code><span> + </span><code><span>PDDS</span></code><span>?</span></h1><p><span>둘은 역할이 다르다.</span></p><h2><code><span>SLEEPDEEP</span></code></h2><p><span>ARM Cortex-M4 core setting:</span></p><pre><code><span>SCB-&gt;SCR |= (1U &lt;&lt; 2);</span></code></pre><p><span>의미:</span></p><pre><code><span>WFI
 ↓
Deep Sleep</span></code></pre><div><hr></div><h2><code><span>PDDS</span></code></h2><p><span>STM32-specific power setting:</span></p><pre><code><span>PWR-&gt;CR.PDDS = 1</span></code></pre><p><span>의미:</span></p><pre><code><span>Deep Sleep Mode
중에서도
Standby 선택</span></code></pre><p><span>따라서:</span></p><pre><code><span>SLEEPDEEP only
→ Deep Sleep category

PDDS + SLEEPDEEP
→ Standby</span></code></pre><p><span>로 이해한다.</span></p><div><hr></div><h1><span>17. </span><code><span>__WFI()</span></code></h1><pre><code><span>__WFI();</span></code></pre><p><span>는 ARM instruction:</span></p><pre><code><span>Wait For Interrupt</span></code></pre><p><span>이다.</span></p><p><span>일반 상황에서는 CPU가 interrupt/event를 기다리며 sleep할 때 사용한다.</span></p><p><span>이번에는 미리:</span></p><pre><code><span>SLEEPDEEP = 1
PDDS      = 1</span></code></pre><p><span>을 설정했기 때문에:</span></p><pre><code><span>__WFI()
 ↓
Standby</span></code></pre><p><span>로 이어진다.</span></p><div><hr></div><h1><span>18. What Happens to SRAM?</span></h1><p><span>Standby에서는 SRAM 상태가 유지되지 않는다.</span></p><p><span>예:</span></p><pre><code><span>uint32_t counter = 1234;</span></code></pre><p><span>Standby 진입 전:</span></p><pre><code><span>counter = 1234</span></code></pre><p><span>라고 해도 wake-up 후:</span></p><pre><code><span>이 변수 값에서 계속 실행</span></code></pre><p><span>하는 구조가 아니다.</span></p><p><span>Wake-up:</span></p><pre><code><span>Reset
 ↓
Startup
 ↓
.data initialize
 ↓
.bss clear
 ↓
main()</span></code></pre><p><span>과정을 다시 거친다.</span></p><p><span>따라서 Standby는:</span></p><pre><code><span>Pause / Resume</span></code></pre><p><span>가 아니라:</span></p><pre><code><span>Power Down
+
Reboot</span></code></pre><p><span>에 가깝다.</span></p><div><hr></div><h1><span>19. Standby Flag — </span><code><span>SBF</span></code></h1><p><span>Wake-up 후 CPU는 다시 </span><code><span>main()</span></code><span>부터 시작하기 때문에 software 입장에서는:</span></p><pre><code><span>Power-on reset?
NRST?
Standby wake?</span></code></pre><p><span>를 구분해야 한다.</span></p><p><span>여기서:</span></p><pre><code><span>PWR-&gt;CSR &amp; PWR_CSR_SBF</span></code></pre><p><span>를 확인한다.</span></p><pre><code><span>SBF = 1
 ↓
Previous state was Standby</span></code></pre><p><span>따라서:</span></p><pre><code><span>uart_write_string(
    "System resume from Standby.....\r\n"
);</span></code></pre><p><span>과 같은 처리가 가능하다.</span></p><div><hr></div><h1><span>20. Wakeup Flag — </span><code><span>WUF</span></code></h1><p><span>Wakeup event가 발생하면:</span></p><pre><code><span>WUF = 1</span></code></pre><p><span>이 될 수 있다.</span></p><p><span>다음 low-power cycle을 위해 이전 flag를 남겨두면 안 된다.</span></p><p><span>따라서:</span></p><pre><code><span>PWR-&gt;CR |= PWR_CR_CWUF;</span></code></pre><p><span>로 clear한다.</span></p><p><span>패턴:</span></p><pre><code><span>Check Event
 ↓
Handle Event
 ↓
Clear Flag
 ↓
Prepare Next Event</span></code></pre><p><span>이다.</span></p><div><hr></div><h1><span>21. PA0 WKUP Re-Test Procedure</span></h1><blockquote><p><strong><span>이 부분은 아직 실제 검증 전이다.</span></strong></p></blockquote><p><span>점퍼선을 준비한 후:</span></p><h3><span>Initial State</span></h3><pre><code><span>PA0
→ GND
→ LOW</span></code></pre><h3><span>Enter Standby</span></h3><pre><code><span>B1 Press
 ↓
LED OFF
 ↓
Standby</span></code></pre><h3><span>Wake-up Test</span></h3><p><span>PA0을:</span></p><pre><code><span>LOW
 ↓
HIGH</span></code></pre><p><span>으로 변경한다.</span></p><p><span>예:</span></p><pre><code><span>GND
 ↓
3.3 V</span></code></pre><p><span>Expected:</span></p><pre><code><span>Wakeup Event
 ↓
System Reset
 ↓
main()
 ↓
SBF detected
 ↓
UART:
System resume from Standby.....
 ↓
LD1 ON</span></code></pre><div><hr></div><h1><span>22. Re-Test Priority</span></h1><p><span>실기 재검증 때 순서는 다음이 좋다.</span></p><pre><code><span>1. PA0 IDR 확인
2. get_wakeup_pin_state() return 확인
3. while 조건 확인
4. WUF clear 확인
5. EWUP enable 확인
6. PDDS 확인
7. SLEEPDEEP 확인
8. WFI
9. PA0 LOW → HIGH
10. SBF 확인</span></code></pre><p><span>특히 가장 먼저:</span></p><pre><code><span>while (get_wakeup_pin_state() == 0U)
{
}</span></code></pre><p><span>가 원래 의도한 sequence와 맞는지 확인해야 한다.</span></p><div><hr></div><h1><span>23. Actual Verification Result</span></h1><p><span>현재 실제 확인한 부분:</span></p><pre><code><span>Build
PASS

Download
PASS

B1 EXTI
PASS

LED OFF before Standby
PASS

Standby Entry
PASS</span></code></pre><p><span>실제 현상:</span></p><pre><code><span>Normal
→ LD1 ON

B1 Press
→ LD1 OFF

Standby
→ UART communication stops</span></code></pre><p><span>Standby 진입 자체는 확인했다.</span></p><div><hr></div><h1><span>24. Pending Verification</span></h1><p><span>아직 확인하지 못한 부분:</span></p><pre><code><span>PA0 WKUP
        ↓
Standby Exit
        ↓
System Reset
        ↓
SBF = 1
        ↓
UART Resume Message</span></code></pre><p><span>이유:</span></p><pre><code><span>PA0 wake-up test용 jumper wire 없음</span></code></pre><p><span>따라서 현재:</span></p><pre><code><span>Standby Entry
=
Verified

Wakeup
=
Pending</span></code></pre><p><span>으로 기록한다.</span></p><div><hr></div><h1><span>25. Build Result</span></h1><p><span>기존 실습 기록:</span></p><pre><code><span>text = 1660 bytes
data = 0 bytes
bss  = 2560 bytes</span></code></pre><pre><code><span>Warnings = 0</span></code></pre><div><hr></div><h1><span>26. Debugger Verification</span></h1><h2><span>PWR Clock</span></h2><p><span>확인:</span></p><pre><code><span>RCC-&gt;APB1ENR</span></code></pre><p><span>Expected:</span></p><pre><code><span>PWREN = 1</span></code></pre><div><hr></div><h2><span>Wakeup Pin</span></h2><p><span>확인:</span></p><pre><code><span>PWR-&gt;CSR</span></code></pre><p><span>PA0 wakeup function enable bit 확인.</span></p><div><hr></div><h2><span>Standby Selection</span></h2><p><span>확인:</span></p><pre><code><span>PWR-&gt;CR</span></code></pre><p><span>Expected before WFI:</span></p><pre><code><span>PDDS = 1</span></code></pre><div><hr></div><h2><span>Cortex-M Deep Sleep</span></h2><p><span>확인:</span></p><pre><code><span>SCB-&gt;SCR</span></code></pre><p><span>Expected:</span></p><pre><code><span>SLEEPDEEP = 1</span></code></pre><div><hr></div><h2><span>Wakeup After Re-Test</span></h2><p><span>PA0 wake 성공 후:</span></p><pre><code><span>PWR-&gt;CSR</span></code></pre><p><span>에서:</span></p><pre><code><span>SBF
WUF</span></code></pre><p><span>상태를 확인한다.</span></p><div><hr></div><h1><span>27. Screenshots to Add</span></h1><p><span>현재 추가 가능:</span></p><pre><code><span>images/ch18_build.png
images/ch18_before_standby.png
images/ch18_standby_led_off.png
images/ch18_power_registers.png</span></code></pre><p><span>재실습 후 추가:</span></p><pre><code><span>images/ch18_pa0_low.png
images/ch18_pa0_high.png
images/ch18_wakeup_flags.png
images/ch18_resume_uart.png
images/ch18_wakeup.gif</span></code></pre><p><span>가장 중요한 최종 evidence:</span></p><pre><code><span>LD1 ON
 ↓
B1 Press
 ↓
LD1 OFF
 ↓
Standby
 ↓
PA0 LOW → HIGH
 ↓
Reset
 ↓
UART:
System resume from Standby.....
 ↓
LD1 ON</span></code></pre><p><span>이다.</span></p><div><hr></div><h1><span>28. Key Points</span></h1><pre><code><span>B1
 ↓
EXTI
 ↓
LED OFF
 ↓
PWR.PDDS
+
SCB.SLEEPDEEP
 ↓
__WFI()
 ↓
STANDBY</span></code></pre><p><span>Wake-up:</span></p><pre><code><span>PA0 WKUP
 ↓
Reset
 ↓
main()
 ↓
SBF
 ↓
Wakeup Detection</span></code></pre><ul><li><p><span>Standby는 STM32F4의 가장 깊은 저전력 mode 중 하나다.</span></p></li><li><p><span>Standby에서는 SRAM과 일반 execution context가 유지되지 않는다.</span></p></li><li><p><span>Standby wake-up 후에는 </span><code><span>main()</span></code><span>부터 다시 실행된다.</span></p></li><li><p><code><span>SCB-&gt;SCR.SLEEPDEEP</span></code><span>은 Cortex-M core 차원의 deep-sleep 설정이다.</span></p></li><li><p><code><span>PWR-&gt;CR.PDDS</span></code><span>는 STM32에서 Standby mode를 선택한다.</span></p></li><li><p><code><span>__WFI()</span></code><span>가 실제 low-power mode 진입 trigger가 된다.</span></p></li><li><p><span>PA0은 WKUP input으로 사용한다.</span></p></li><li><p><code><span>SBF</span></code><span>를 통해 Standby에서 깨어난 boot인지 확인한다.</span></p></li><li><p><code><span>WUF</span></code><span>는 wakeup event flag다.</span></p></li><li><p><span>B1 → EXTI → Standby 진입까지는 실제 보드에서 검증했다.</span></p></li><li><p><strong><span>PA0 wake-up은 아직 hardware 미검증</span></strong><span>이다.</span></p></li><li><p><span>기존 </span><code><span>while (get_wakeup_pin_state() == 0)</span></code><span> 코드와 “LOW 안정 대기” 설명이 일치하지 않으므로 재실습에서 반드시 확인한다.</span></p></li></ul></body></html><!--EndFragment-->
</body>
</html>