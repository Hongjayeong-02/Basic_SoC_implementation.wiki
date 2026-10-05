<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>16. Independent Watchdog (IWDG)</span></h1><h2><span>Goal</span></h2><p><span>STM32F439ZI의 </span><strong><span>Independent Watchdog Timer(IWDG)</span></strong><span> 를 직접 설정하고, software가 정상적으로 동작하는 동안에는 watchdog counter를 주기적으로 reload한다.</span></p><p><span>B1을 누르면 의도적으로 reload를 중단하여 약 4초 후 hardware reset이 발생하도록 만든다.</span></p><pre><code><span>Normal Operation

main()
  ↓
IWDG Reload
  ↓
IWDG Reload
  ↓
IWDG Reload
  ↓
System keeps running</span></code></pre><p><span>B1을 누르면:</span></p><pre><code><span>B1 Press
   ↓
g_btn_press = 1
   ↓
Stop IWDG Reload
   ↓
Counter ↓↓↓
   ↓
0
   ↓
Hardware Reset
   ↓
main() Restart
   ↓
RCC-&gt;CSR.IWDGRSTF
   ↓
"IWDG reset" 확인</span></code></pre><div><hr></div><h1><span>1. What is a Watchdog?</span></h1><p><span>Embedded software가 다음과 같은 상태에 빠질 수 있다.</span></p><pre><code><span>Infinite Loop
Deadlock
Bus Hang
Unexpected Software Fault</span></code></pre><p><span>이때 software 자체가 이미 멈췄다면 software가 자기 자신을 복구시키기 어렵다.</span></p><p><span>Watchdog은 별도의 hardware counter를 계속 감소시키고:</span></p><pre><code><span>정상 software
→ timeout 전에 counter reload

software failure
→ reload 없음
→ counter = 0
→ system reset</span></code></pre><p><span>하도록 만든다.</span></p><div><hr></div><h1><span>2. Why </span><code><span>Independent</span></code><span> Watchdog?</span></h1><p><span>IWDG는 STM32의 main system clock이 아니라 </span><strong><span>LSI 저속 내부 oscillator</span></strong><span>를 사용한다.</span></p><pre><code><span>Main CPU Clock
      X

LSI
 ↓
IWDG
 ↓
Independent Counter</span></code></pre><p><span>따라서 main clock 쪽에 문제가 생겨도 watchdog은 독립적으로 동작할 수 있다.</span></p><div><hr></div><h1><span>3. Important Registers</span></h1>
Register | 역할
-- | --
IWDG->KR | Watchdog key command
IWDG->PR | Prescaler
IWDG->RLR | Reload value
IWDG->SR | Prescaler / reload update status
RCC->CSR | Reset cause 확인

<div><hr></div><h1><span>4. IWDG Key Register</span></h1><p><span>IWDG는 일반적인 control bit 대신 특별한 key 값을 </span><code><span>KR</span></code><span>에 write해서 제어한다.</span></p><pre><code><span>0xCCCC
→ IWDG Start

0x5555
→ PR / RLR Write Access Enable

0xAAAA
→ Counter Reload</span></code></pre><p><span>즉:</span></p><pre><code><span>START
0xCCCC

CONFIG UNLOCK
0x5555

FEED / RELOAD
0xAAAA</span></code></pre><p><span>로 기억하면 된다.</span></p><div><hr></div><h1><span>5. Timeout Calculation</span></h1><p><span>공식:</span></p><pre><code><span>Timeout
≈
Prescaler × (RLR + 1)
─────────────────────
      LSI Clock</span></code></pre><p><span>이번 실습:</span></p><pre><code><span>LSI ≈ 32 kHz

Prescaler = /32

RLR = 0xFFF
    = 4095</span></code></pre><p><span>따라서:</span></p><pre><code><span>32 × (4095 + 1)
────────────────
     32000

=
32 × 4096
─────────
  32000

≈ 4.096 sec</span></code></pre><p><span>즉 약:</span></p><pre><code><span>4.1 seconds</span></code></pre><p><span>동안 reload가 없으면 reset이 발생한다.</span></p><div><hr></div><h1><span>6. Why </span><code><span>/32</span></code><span>?</span></h1><p><span>처음 원서 설정은:</span></p><pre><code><span>Prescaler = /4</span></code></pre><p><span>였다.</span></p><p><span>계산:</span></p><pre><code><span>4 × 4096
────────
 32000

≈ 0.512 sec</span></code></pre><p><span>즉 약 0.5초다.</span></p><p><span>실기에서는 이 값이 너무 짧아서 IWDG reset 직후 사용자가 버튼을 누르기도 전에 다시 timeout이 발생해 </span><strong><span>재reset loop</span></strong><span>가 발생했다.</span></p><p><span>중간에:</span></p><pre><code><span>/256
→ 약 33초</span></code></pre><p><span>도 시험했지만 너무 길었다.</span></p><p><span>최종:</span></p><pre><code><span>/32
→ 약 4.1초</span></code></pre><p><span>로 결정했다.</span></p><div><hr></div><h1><span>7. Practice Code</span></h1><p><span>Project:</span></p><pre><code><span>Inc/
├── gpio.h
├── gpio_exti.h
├── iwdg.h
└── uart.h

Src/
├── gpio.c
├── gpio_exti.c
├── iwdg.c
├── uart.c
└── main.c</span></code></pre><p><span>Ch07 GPIO, Ch10 UART, Ch14 EXTI 코드를 재사용한다.</span></p><div><hr></div><h1><span>8. </span><code><span>iwdg.h</span></code></h1><pre><code><span>#ifndef IWDG_H__
#define IWDG_H__

#include &lt;stdint.h&gt;
#include "stm32f4xx.h"

/*
 * ============================================================
 * IWDG Reload Key
 * ============================================================
 *
 * Writing 0xAAAA to IWDG-&gt;KR reloads the watchdog
 * counter from IWDG-&gt;RLR.
 *
 * Application code uses this periodically to tell
 * the watchdog:
 *
 *     "software is still alive"
 */
#define IWDG_KEY_RELOAD   0x0000AAAAU


/*
 * Initialize and start Independent Watchdog.
 */
void iwdg_init(void);

#endif /* IWDG_H__ */</span></code></pre><div><hr></div><h1><span>9. </span><code><span>iwdg.c</span></code></h1><pre><code><span>#include "iwdg.h"

/*
 * ============================================================
 * IWDG Key Values
 * ============================================================
 */

/*
 * Start Independent Watchdog.
 *
 * After this value is written,
 * the watchdog begins counting down.
 */
#define IWDG_KEY_ENABLE            0x0000CCCCU


/*
 * Unlock write access to:
 *
 *     IWDG-&gt;PR
 *     IWDG-&gt;RLR
 */
#define IWDG_KEY_WR_ACCESS_ENABLE  0x00005555U


/*
 * ============================================================
 * Timeout Configuration
 * ============================================================
 */

/*
 * PR = 0x3
 *
 * Prescaler:
 *
 *     LSI / 32
 *
 * Original book example used /4.
 *
 * Final board test uses /32 because /4 produced
 * an approximately 0.5-second watchdog timeout,
 * which was too short for the reset test flow.
 */
#define IWDG_PRESCALER_32          0x00000003U


/*
 * Maximum 12-bit reload value.
 *
 * 0xFFF
 * =
 * 4095
 */
#define IWDG_RELOAD_VAL            0x00000FFFU


/*
 * Private helper.
 *
 * Returns 1 when both prescaler and reload-value
 * updates have completed.
 */
static uint8_t isIwdg_ready(void);


/*
 * ============================================================
 * IWDG Initialization
 * ============================================================
 */

void iwdg_init(void)
{
    /*
     * --------------------------------------------------------
     * Step 1. Start IWDG
     * --------------------------------------------------------
     *
     * KR = 0xCCCC
     *
     * Once started, IWDG begins counting down.
     */
    IWDG-&gt;KR = IWDG_KEY_ENABLE;


    /*
     * --------------------------------------------------------
     * Step 2. Unlock PR / RLR Write Access
     * --------------------------------------------------------
     *
     * KR = 0x5555
     *
     * The prescaler and reload registers are protected
     * against accidental modification.
     */
    IWDG-&gt;KR = IWDG_KEY_WR_ACCESS_ENABLE;


    /*
     * --------------------------------------------------------
     * Step 3. Configure Prescaler
     * --------------------------------------------------------
     *
     * PR = 0x3
     *
     * LSI clock division:
     *
     *     /32
     */
    IWDG-&gt;PR = IWDG_PRESCALER_32;


    /*
     * --------------------------------------------------------
     * Step 4. Configure Reload Value
     * --------------------------------------------------------
     *
     * RLR = 0xFFF
     *
     * Timeout estimate:
     *
     *     (32 × 4096) / 32000
     *
     *     ≈ 4.096 seconds
     */
    IWDG-&gt;RLR = IWDG_RELOAD_VAL;


    /*
     * --------------------------------------------------------
     * Step 5. Wait Until PR / RLR Update Completes
     * --------------------------------------------------------
     *
     * IWDG-&gt;SR contains:
     *
     *     PVU
     *     RVU
     *
     * These flags are set while new values
     * are being transferred internally.
     *
     * Continue only when BOTH become zero.
     */
    while (isIwdg_ready() != 1U)
    {
    }


    /*
     * --------------------------------------------------------
     * Step 6. Reload Counter
     * --------------------------------------------------------
     *
     * KR = 0xAAAA
     *
     * Load the new RLR value into the internal
     * watchdog down-counter.
     *
     * From here the approximately 4.1-second
     * timeout is active.
     */
    IWDG-&gt;KR = IWDG_KEY_RELOAD;
}


/*
 * ============================================================
 * Check IWDG Configuration Update Status
 * ============================================================
 */

static uint8_t isIwdg_ready(void)
{
    /*
     * IWDG_SR_PVU
     *
     *     Prescaler Value Update
     *
     * IWDG_SR_RVU
     *
     *     Reload Value Update
     *
     * If either bit is still set:
     *
     *     configuration update is still in progress.
     *
     * If both are zero:
     *
     *     PR / RLR configuration is ready.
     */
    if (READ_BIT(
            IWDG-&gt;SR,
            IWDG_SR_PVU | IWDG_SR_RVU
        ) == 0U)
    {
        return 1U;
    }

    return 0U;
}</span></code></pre><p><span>원본 한 줄 형태:</span></p><pre><code><span>return (uint8_t)(
    (READ_BIT(IWDG-&gt;SR,
              IWDG_SR_PVU | IWDG_SR_RVU) == 0U)
    ? 1U
    : 0U
);</span></code></pre><p><span>와 동일하다.</span></p><div><hr></div><h1><span>10. Why Wait for </span><code><span>PVU / RVU</span></code><span>?</span></h1><p><span>다음 코드를 썼다고 해서:</span></p><pre><code><span>IWDG-&gt;PR  = IWDG_PRESCALER_32;
IWDG-&gt;RLR = IWDG_RELOAD_VAL;</span></code></pre><p><span>IWDG 내부 counter logic에 즉시 반영됐다고 가정하면 안 된다.</span></p><p><span>Hardware 내부에서는:</span></p><pre><code><span>CPU Register Write
       ↓
Update in progress
       ↓
PVU / RVU = 1
       ↓
Internal configuration updated
       ↓
PVU / RVU = 0</span></code></pre><p><span>과정이 있을 수 있다.</span></p><p><span>그래서:</span></p><pre><code><span>while (isIwdg_ready() != 1U)
{
}</span></code></pre><p><span>를 사용한다.</span></p><div><hr></div><h1><span>11. </span><code><span>main.c</span></code></h1><blockquote><p><strong><span>Wiki correction 1</span></strong></p><p><span>기존 실습 코드에는 </span><code><span>uint8_t g_btn_press;</span></code><span>로 기록되어 있었다.</span></p><p><span>이 변수는 </span><strong><span>ISR에서 write하고 main에서 read</span></strong><span>하므로 최종 Wiki에서는 compiler에게 비동기 변경 가능성을 명확히 알리기 위해 </span><code><span>volatile</span></code><span>을 사용한다.</span></p></blockquote><pre><code><span>#include &lt;stdint.h&gt;

#include "gpio.h"
#include "gpio_exti.h"
#include "iwdg.h"
#include "uart.h"


/*
 * ============================================================
 * Button Event Flag
 * ============================================================
 *
 * Modified by:
 *
 *     EXTI15_10_IRQHandler()
 *
 * Read by:
 *
 *     main()
 *
 * Because ISR and normal code share this variable,
 * volatile is used.
 */
volatile uint8_t g_btn_press = 0U;


/*
 * Check whether the previous reset
 * was caused by the IWDG.
 */
static void check_reset_source(void);


/*
 * Set the button-event flag.
 *
 * Keep ISR-side processing short.
 */
static void exti_callback(void);


int main(void)
{
    /*
     * --------------------------------------------------------
     * Step 1. Initialize UART
     * --------------------------------------------------------
     *
     * Used to report watchdog reset cause.
     */
    uart_init();


    /*
     * --------------------------------------------------------
     * Step 2. Initialize LD1
     * --------------------------------------------------------
     *
     * LD1 → PB0
     */
    led_init();


    /*
     * --------------------------------------------------------
     * Step 3. Initialize B1 EXTI
     * --------------------------------------------------------
     *
     * B1 → PC13
     *
     * Button press generates EXTI interrupt.
     */
    pc13_exti_init();


    /*
     * --------------------------------------------------------
     * Step 4. Check Previous Reset Cause
     * --------------------------------------------------------
     *
     * RCC-&gt;CSR retains information that tells us
     * why the MCU was reset.
     *
     * If IWDGRSTF is set:
     *
     *     previous reset was caused by watchdog.
     */
    check_reset_source();


    /*
     * --------------------------------------------------------
     * Step 5. Start IWDG
     * --------------------------------------------------------
     *
     * Final configuration:
     *
     *     Prescaler = /32
     *     RLR       = 0xFFF
     *     Timeout   ≈ 4.1 sec
     */
    iwdg_init();


    while (1)
    {
        /*
         * ----------------------------------------------------
         * Normal Case
         * ----------------------------------------------------
         *
         * If B1 has NOT been pressed:
         *
         *     g_btn_press = 0
         *
         * continue feeding the watchdog.
         */
        if (g_btn_press != 1U)
        {
            /*
             * -----------------------------------------------
             * Feed the Watchdog
             * -----------------------------------------------
             *
             * KR = 0xAAAA
             *
             * Reload internal counter from RLR.
             *
             * This prevents the watchdog from reaching zero.
             */
            IWDG-&gt;KR = IWDG_KEY_RELOAD;


            /*
             * Toggle LED as a visible indication
             * that main() is still running normally.
             */
            led_toggle();


            /*
             * Intentional busy-wait delay.
             *
             * This delay must remain much shorter than
             * the approximately 4.1-second watchdog timeout.
             *
             * volatile prevents the compiler from simply
             * deleting an empty loop during optimization.
             */
            for (volatile int i = 0;
                 i &lt; 90000;
                 i++)
            {
            }
        }


        /*
         * ----------------------------------------------------
         * Failure Simulation
         * ----------------------------------------------------
         *
         * If B1 is pressed:
         *
         *     g_btn_press = 1
         *
         * The if block above is skipped.
         *
         * Therefore:
         *
         *     NO KR = 0xAAAA
         *
         * is written.
         *
         * The watchdog counter keeps decreasing:
         *
         *     ... → 3 → 2 → 1 → 0
         *
         * At zero:
         *
         *     Hardware Reset
         *
         * No software reset instruction is executed.
         */
    }
}</span></code></pre><div><hr></div><h1><span>12. </span><code><span>check_reset_source()</span></code></h1><pre><code><span>static void check_reset_source(void)
{
    /*
     * --------------------------------------------------------
     * Check IWDG Reset Flag
     * --------------------------------------------------------
     *
     * RCC_CSR_IWDGRSTF:
     *
     *     1
     *
     * means the previous system reset was
     * generated by the Independent Watchdog.
     */
    if ((RCC-&gt;CSR &amp; RCC_CSR_IWDGRSTF)
        == RCC_CSR_IWDGRSTF)
    {
        /*
         * ----------------------------------------------------
         * Clear Reset Flags
         * ----------------------------------------------------
         *
         * RMVF:
         *
         *     Remove Reset Flags
         *
         * If this is not cleared, a later reset could
         * incorrectly appear to have been caused by IWDG.
         */
        RCC-&gt;CSR = RCC_CSR_RMVF;


        /*
         * Turn LD1 ON so the watchdog-reset state
         * is visually obvious.
         */
        led_on();


        /*
         * Report reset cause through UART.
         */
        uart_write_string(
            "RESET was caused by IWDG.....\r\n"
        );


        /*
         * ----------------------------------------------------
         * Wait for User Confirmation
         * ----------------------------------------------------
         *
         * After an IWDG reset, wait until B1 is
         * pressed again before proceeding.
         *
         * This allows the reset message to be observed.
         *
         * IMPORTANT:
         *
         * The practical experiment showed that the
         * watchdog remains relevant through this sequence,
         * which is why an excessively short timeout such as
         * approximately 0.5 seconds caused repeated resets.
         */
        while (g_btn_press != 1U)
        {
        }


        /*
         * Consume the button event before
         * entering the next watchdog cycle.
         */
        g_btn_press = 0U;
    }
}</span></code></pre><div><hr></div><h1><span>13. EXTI Callback</span></h1><pre><code><span>static void exti_callback(void)
{
    /*
     * Do only the minimum work inside the ISR path.
     *
     * The main loop decides what action to take
     * after seeing this flag.
     */
    g_btn_press = 1U;
}</span></code></pre><div><hr></div><h1><span>14. EXTI Handler</span></h1><blockquote><p><strong><span>Wiki correction 2</span></strong></p><p><span>기존 실습 기록:</span></p><pre><code><span>EXTI-&gt;PR |= LINE13;</span></code></pre><p><span>Ch14에서 정리했듯 </span><code><span>EXTI-&gt;PR</span></code><span>은 W1C register이므로 최종 Wiki에서는 직접 assignment를 사용한다.</span></p></blockquote><pre><code><span>void EXTI15_10_IRQHandler(void)
{
    /*
     * EXTI10 ~ EXTI15 share one IRQ handler.
     *
     * Confirm that EXTI13 caused this interrupt.
     */
    if ((EXTI-&gt;PR &amp; LINE13) != 0U)
    {
        /*
         * Clear EXTI13 pending bit.
         *
         * PR is W1C:
         *
         *     Write 1 → Clear
         */
        EXTI-&gt;PR = LINE13;


        /*
         * Set button event flag.
         */
        exti_callback();
    }
}</span></code></pre><div><hr></div><h1><span>15. Normal Runtime Flow</span></h1><pre><code><span>Power On
   ↓
UART Init
   ↓
LED Init
   ↓
EXTI Init
   ↓
Check Reset Cause
   ↓
IWDG Init
   ↓
┌───────────────────────┐
│ g_btn_press == 0      │
│                       │
│ KR = 0xAAAA           │
│ LED Toggle            │
│ Delay                 │
│                       │
│ Repeat                │
└───────────────────────┘</span></code></pre><p><span>Watchdog counter는 매 loop마다:</span></p><pre><code><span>Reload
 ↓
0xFFF
 ↓
Counting...
 ↓
Reload
 ↓
0xFFF</span></code></pre><p><span>가 반복된다.</span></p><p><span>따라서 reset되지 않는다.</span></p><div><hr></div><h1><span>16. Failure Simulation Flow</span></h1><p><span>B1:</span></p><pre><code><span>B1 Press
  ↓
PC13 Rising Edge
  ↓
EXTI13
  ↓
ISR
  ↓
g_btn_press = 1</span></code></pre><p><span>main:</span></p><pre><code><span>g_btn_press == 1
       ↓
Skip Reload
       ↓
No 0xAAAA
       ↓
IWDG Counter
       ↓
0
       ↓
SYSTEM RESET</span></code></pre><div><hr></div><h1><span>17. Reset Cause Detection</span></h1><p><span>Reset이 발생하면 CPU는 다시:</span></p><pre><code><span>Reset_Handler
 ↓
Startup
 ↓
main()</span></code></pre><p><span>부터 실행한다.</span></p><p><span>그러나 </span><code><span>RCC-&gt;CSR</span></code><span>에는 reset cause flag가 남아 있어서:</span></p><pre><code><span>RCC-&gt;CSR &amp; RCC_CSR_IWDGRSTF</span></code></pre><p><span>로 직전 reset 원인을 확인할 수 있다.</span></p><p><span>흐름:</span></p><pre><code><span>IWDG Timeout
    ↓
Reset
    ↓
main()
    ↓
check_reset_source()
    ↓
IWDGRSTF == 1
    ↓
UART:
RESET was caused by IWDG.....</span></code></pre><div><hr></div><h1><span>18. Why Clear Reset Flags?</span></h1><p><span>만약:</span></p><pre><code><span>RCC-&gt;CSR = RCC_CSR_RMVF;</span></code></pre><p><span>를 하지 않는다면 과거 reset 정보가 남을 수 있다.</span></p><p><span>그러면 나중에 다른 이유로 reset되어도:</span></p><pre><code><span>Previous IWDG Flag
still present</span></code></pre><p><span>때문에 잘못된 reset cause를 판단할 수 있다.</span></p><p><span>따라서:</span></p><pre><code><span>Read Cause
   ↓
Handle Cause
   ↓
Clear Cause Flags</span></code></pre><p><span>순서를 사용한다.</span></p><div><hr></div><h1><span>19. 실기에서 발견한 문제</span></h1><p><span>초기 설정:</span></p><pre><code><span>Prescaler = /4
Timeout ≈ 0.5 sec</span></code></pre><p><span>이었다.</span></p><p><span>B1을 눌러 watchdog reset을 발생시켰더니 terminal에서:</span></p><pre><code><span>RESET was caused by IWDG.....
RESET was caused by IWDG.....
RESET was caused by IWDG.....
...</span></code></pre><p><span>처럼 빠르게 반복되는 현상이 발생했다.</span></p><p><span>즉:</span></p><pre><code><span>IWDG Reset
 ↓
main Restart
 ↓
Reset Cause Message
 ↓
Wait for User
 ↓
Before User Can Respond
 ↓
IWDG Timeout Again
 ↓
Reset</span></code></pre><p><span>이 반복됐다.</span></p><div><hr></div><h1><span>20. Timeout Tuning</span></h1><h3><span>First</span></h3><pre><code><span>/4
≈ 0.5 sec</span></code></pre><p><span>문제:</span></p><pre><code><span>Too Short
→ repeated reset</span></code></pre><h3><span>Second</span></h3><pre><code><span>/256
≈ 33 sec</span></code></pre><p><span>문제:</span></p><pre><code><span>Too Long
→ test takes too long</span></code></pre><h3><span>Final</span></h3><pre><code><span>/32
≈ 4.1 sec</span></code></pre><p><span>결과:</span></p><pre><code><span>Long enough for user interaction
+
Short enough for practical test</span></code></pre><p><span>로 사용했다.</span></p><div><hr></div><h1><span>21. Why ISR Only Sets a Flag?</span></h1><p><span>Button interrupt가 발생했다고 ISR 안에서:</span></p><pre><code><span>UART
Delay
Complex Logic</span></code></pre><p><span>을 모두 수행하지 않는다.</span></p><p><span>현재 구조:</span></p><pre><code><span>ISR
 ↓
g_btn_press = 1
 ↓
Return</span></code></pre><p><span>main:</span></p><pre><code><span>Check flag
 ↓
Change application behavior</span></code></pre><p><span>이 방식은 ISR을 짧게 유지할 수 있다.</span></p><p><span>Ch14에서 바로 callback 안에서 UART를 실행했던 단순 구조보다 한 단계 더 실무적인 pattern이다.</span></p><div><hr></div><h1><span>22. Build Result</span></h1><p><span>실제 실습:</span></p><pre><code><span>Build    : PASS
Download : PASS
Run      : PASS</span></code></pre><p><span>Program size:</span></p><pre><code><span>text = 1536 bytes
data = 0 bytes
bss  = 2568 bytes</span></code></pre><p><span>경고 없이 build 완료.</span></p><div><hr></div><h1><span>23. Board Verification</span></h1><p><span>정상 동작:</span></p><pre><code><span>LD1 Toggle
LD1 Toggle
LD1 Toggle
...</span></code></pre><p><span>→ watchdog이 계속 reload되고 있음.</span></p><p><span>B1 press:</span></p><pre><code><span>B1 Press
 ↓
LED normal activity stops
 ↓
approximately 4 sec
 ↓
System Reset</span></code></pre><p><span>Reset 후:</span></p><pre><code><span>LD1 ON</span></code></pre><p><span>UART:</span></p><pre><code><span>RESET was caused by IWDG.....</span></code></pre><p><span>가 </span><strong><span>한 번 출력되는 것까지 확인</span></strong><span>했다.</span></p><p><span>다시 B1을 누르면 다음 cycle로 진행했다.</span></p><div><hr></div><h1><span>24. Debugger Verification</span></h1><h2><span>IWDG Prescaler</span></h2><p><span>확인:</span></p><pre><code><span>IWDG-&gt;PR</span></code></pre><p><span>Expected:</span></p><pre><code><span>0x3
→ /32</span></code></pre><div><hr></div><h2><span>Reload Value</span></h2><p><span>확인:</span></p><pre><code><span>IWDG-&gt;RLR</span></code></pre><p><span>Expected:</span></p><pre><code><span>0xFFF</span></code></pre><div><hr></div><h2><span>Status</span></h2><p><span>확인:</span></p><pre><code><span>IWDG-&gt;SR</span></code></pre><p><span>configuration 완료 후:</span></p><pre><code><span>PVU = 0
RVU = 0</span></code></pre><p><span>이어야 한다.</span></p><div><hr></div><h2><span>Reset Cause</span></h2><p><span>watchdog reset 후:</span></p><pre><code><span>RCC-&gt;CSR</span></code></pre><p><span>에서:</span></p><pre><code><span>IWDGRSTF = 1</span></code></pre><p><span>을 확인한다.</span></p><p><code><span>check_reset_source()</span></code><span>가 처리한 뒤 reset flag가 clear되는지도 확인한다.</span></p><div><hr></div><h1><span>25. Screenshots to Add</span></h1><pre><code><span>images/ch16_build.png
images/ch16_iwdg_registers.png
images/ch16_normal_led.gif
images/ch16_before_timeout.png
images/ch16_reset_uart.png
images/ch16_reset_flag.png</span></code></pre><p><span>가장 중요한 evidence:</span></p><pre><code><span>B1 Press
   ↓
~4 sec wait
   ↓
System Reset
   ↓
RCC IWDGRSTF
   ↓
"RESET was caused by IWDG....."</span></code></pre><p><span>이다.</span></p><div><hr></div><h1><span>26. Key Points</span></h1><pre><code><span>LSI
 ↓
IWDG Prescaler /32
 ↓
12-bit Counter
 ↓
RLR = 0xFFF
 ↓
≈ 4.1 sec timeout</span></code></pre><p><span>정상 상태:</span></p><pre><code><span>0xAAAA
 ↓
Reload
 ↓
System Alive</span></code></pre><p><span>오류 상태:</span></p><pre><code><span>No Reload
 ↓
Counter = 0
 ↓
Hardware Reset</span></code></pre><ul><li><p><span>IWDG는 LSI를 사용하는 독립 watchdog이다.</span></p></li><li><p><code><span>0xCCCC</span></code><span>는 IWDG start key다.</span></p></li><li><p><code><span>0x5555</span></code><span>는 PR/RLR write access enable key다.</span></p></li><li><p><code><span>0xAAAA</span></code><span>는 watchdog reload key다.</span></p></li><li><p><span>이번 실습은 </span><code><span>/32</span></code><span>, </span><code><span>RLR=0xFFF</span></code><span>를 사용해 약 4.1초 timeout을 구성했다.</span></p></li><li><p><span>PR/RLR 설정 후 </span><code><span>PVU/RVU</span></code><span>가 clear될 때까지 기다린다.</span></p></li><li><p><span>정상 software는 timeout 전에 주기적으로 </span><code><span>0xAAAA</span></code><span>를 write한다.</span></p></li><li><p><span>B1을 누르면 reload를 중지해 의도적으로 watchdog reset을 발생시킨다.</span></p></li><li><p><code><span>RCC-&gt;CSR.IWDGRSTF</span></code><span>로 직전 reset 원인을 확인한다.</span></p></li><li><p><span>확인 후 </span><code><span>RMVF</span></code><span>로 reset cause flags를 clear한다.</span></p></li><li><p><span>실제 board에서 </span><strong><span>watchdog timeout → hardware reset → reset cause UART 출력</span></strong><span>까지 검증 완료했다.</span></p></li><li><p><span>최종 Wiki에서는 ISR 공유 변수에 </span><code><span>volatile</span></code><span>, EXTI W1C clear에 direct assignment를 사용한다.</span></p></li></ul></body></html><!--EndFragment-->
</body>
</html>