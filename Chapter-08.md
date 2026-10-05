<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>08. SysTick Timer</span></h1><h2><span>Goal</span></h2><p><span>Ch02~07에서 사용했던 단순 loop delay 대신 </span><strong><span>Cortex-M4 내부의 SysTick timer</span></strong><span>를 이용해 millisecond 단위 delay를 만든다.</span></p><p><span>이번 실습:</span></p><pre><code><span>System Clock = 16 MHz
        ↓
SysTick 16000 clocks
        ↓
1 ms
        ↓
500회 반복
        ↓
500 ms delay
        ↓
LD1 Toggle</span></code></pre><p><span>핵심 register:</span></p><pre><code><span>SysTick-&gt;CTRL
SysTick-&gt;LOAD
SysTick-&gt;VAL
SysTick-&gt;CALIB</span></code></pre><div><hr></div><h1><span>1. SysTick</span></h1><p><span>SysTick은 STM32 전용 peripheral이 아니라 </span><strong><span>ARM Cortex-M core 내부 timer</span></strong><span>다.</span></p><pre><code><span>Cortex-M4 Core
│
├── NVIC
├── SysTick
├── Debug
└── CPU</span></code></pre><p><span>따라서 GPIO나 USART처럼 ST가 만든 peripheral과 성격이 다르다.</span></p><pre><code><span>SysTick
→ Cortex-M 공통

TIM2, TIM3 ...
→ STM32 Peripheral</span></code></pre><div><hr></div><h1><span>2. SysTick Registers</span></h1>
Register | 역할
-- | --
SysTick->CTRL | Timer enable, clock source, status
SysTick->LOAD | Reload value
SysTick->VAL | 현재 counter value
SysTick->CALIB | Calibration information

<p><span>SysTick은 </span><strong><span>24-bit down counter</span></strong><span>다.</span></p><p><span>동작:</span></p><pre><code><span>LOAD
 ↓
15999
 ↓
15998
 ↓
...
 ↓
1
 ↓
0
 ↓
COUNTFLAG = 1
 ↓
Reload</span></code></pre><div><hr></div><h1><span>3. CTRL Important Bits</span></h1><p><span>이번 실습에서 사용하는 bit:</span></p><pre><code><span>#define CTRL_ENABLE     (1UL &lt;&lt; 0)
#define CTRL_CLKSRC     (1UL &lt;&lt; 2)
#define CTRL_COUNTFLAG  (1UL &lt;&lt; 16)</span></code></pre><p><span>의미:</span></p><pre><code><span>bit 0  ENABLE
       1 = SysTick counter enable

bit 1  TICKINT
       1 = SysTick interrupt enable
       이번 실습에서는 사용하지 않음

bit 2  CLKSOURCE
       1 = Processor clock 사용

bit16  COUNTFLAG
       Counter가 0까지 내려가면 1</span></code></pre><p><span>이번 실습은 interrupt 방식이 아니라:</span></p><pre><code><span>COUNTFLAG Polling</span></code></pre><p><span>방식이다.</span></p><div><hr></div><h1><span>4. 1 ms Reload Calculation</span></h1><p><span>현재 Bare-Metal project의 core clock은:</span></p><pre><code><span>16 MHz</span></code></pre><p><span>이다.</span></p><p><span>즉:</span></p><pre><code><span>16,000,000 clocks / second</span></code></pre><p><span>1 ms는:</span></p><pre><code><span>1 ms
=
0.001 second</span></code></pre><p><span>따라서:</span></p><pre><code><span>16,000,000 × 0.001
=
16,000 clocks</span></code></pre><p><span>SysTick은 0까지 포함해서 count하므로:</span></p><pre><code><span>LOAD = 16000 - 1
     = 15999</span></code></pre><p><span>를 사용한다.</span></p><pre><code><span>#define ONE_MSEC_LOAD 16000UL</span></code></pre><p><span>그리고 실제 register에는:</span></p><pre><code><span>SysTick-&gt;LOAD = ONE_MSEC_LOAD - 1UL;</span></code></pre><p><span>을 넣는다.</span></p><div><hr></div><h1><span>5. Why 16 MHz?</span></h1><p><span>이 Bare-Metal project에서는 별도로 PLL을 설정하는 </span><code><span>SystemClock_Config()</span></code><span>를 호출하지 않는다.</span></p><p><span>따라서 clock은 reset 기본 HSI를 사용한다.</span></p><pre><code><span>HSI
↓
16 MHz
↓
System Clock</span></code></pre><p><span>여기서 중요한 점은 다른 STM32 실습에서 사용했던:</span></p><pre><code><span>168 MHz</span></code></pre><p><span>설정과 섞으면 안 된다는 것이다.</span></p><p><span>이 Bare-Metal Wiki 기준:</span></p><pre><code><span>Core Clock = 16 MHz</span></code></pre><p><span>이다.</span></p><div><hr></div><h1><span>6. Practice Code</span></h1><p><span>Notion 원본에는 </span><code><span>systick_msec_delay()</span></code><span>와 </span><code><span>main.c</span></code><span> 핵심 코드가 기록되어 있다. 아래는 이를 실제 project에서 사용하기 쉽도록 </span><code><span>systick.h / systick.c / main.c</span></code><span> 구조로 정리한 것이다.</span></p><p><span>Project:</span></p><pre><code><span>Inc/
├── gpio.h
└── systick.h

Src/
├── gpio.c
├── systick.c
└── main.c</span></code></pre><div><hr></div><h2><code><span>systick.h</span></code></h2><pre><code><span>#ifndef SYSTICK_H__
#define SYSTICK_H__

#include &lt;stdint.h&gt;

/*
 * Delay execution for the requested number of milliseconds.
 *
 * This implementation assumes:
 *
 *     Core Clock = 16 MHz
 *
 * Example:
 *
 *     systick_msec_delay(500);
 *
 *     → approximately 500 ms delay
 */
void systick_msec_delay(uint32_t delay);

#endif</span></code></pre><div><hr></div><h1><span>7. </span><code><span>systick.c</span></code></h1><pre><code><span>#include "stm32f4xx.h"
#include "systick.h"

/*
 * ============================================================
 * SysTick CTRL Register Bit Definitions
 * ============================================================
 */

/*
 * SysTick CTRL bit0 : ENABLE
 *
 * 0 = Counter disabled
 * 1 = Counter enabled
 */
#define CTRL_ENABLE     (1UL &lt;&lt; 0)

/*
 * SysTick CTRL bit2 : CLKSOURCE
 *
 * 0 = External/reference clock
 * 1 = Processor clock
 *
 * This project uses the processor clock.
 */
#define CTRL_CLKSRC     (1UL &lt;&lt; 2)

/*
 * SysTick CTRL bit16 : COUNTFLAG
 *
 * Hardware sets this flag when the SysTick counter
 * counts down to zero.
 *
 * The delay routine polls this bit to detect
 * the completion of each 1 ms period.
 */
#define CTRL_COUNTFLAG  (1UL &lt;&lt; 16)


/*
 * ============================================================
 * SysTick Timing Definition
 * ============================================================
 */

/*
 * Current core clock:
 *
 *     16 MHz = 16,000,000 clocks/sec
 *
 * Number of clocks in 1 ms:
 *
 *     16,000,000 × 0.001
 *     = 16,000 clocks
 *
 * SysTick counts:
 *
 *     LOAD → ... → 1 → 0
 *
 * Therefore the actual value written to LOAD is:
 *
 *     16,000 - 1
 *     = 15,999
 */
#define ONE_MSEC_LOAD   16000UL


/*
 * ============================================================
 * Millisecond Delay
 * ============================================================
 */

void systick_msec_delay(uint32_t delay)
{
    /*
     * --------------------------------------------------------
     * Step 1. Set reload value
     * --------------------------------------------------------
     *
     * ONE_MSEC_LOAD = 16000
     *
     * LOAD = 15999
     *
     * With a 16 MHz processor clock,
     * this produces one 1 ms counting period.
     */
    SysTick-&gt;LOAD = ONE_MSEC_LOAD - 1UL;


    /*
     * --------------------------------------------------------
     * Step 2. Clear current counter value
     * --------------------------------------------------------
     *
     * Writing to VAL clears the current SysTick counter.
     *
     * This ensures that the delay starts from
     * a known counter state.
     */
    SysTick-&gt;VAL = 0UL;


    /*
     * --------------------------------------------------------
     * Step 3. Select SysTick clock source
     * --------------------------------------------------------
     *
     * CTRL_CLKSRC = bit2 = 1
     *
     * Use processor clock as the SysTick source.
     *
     * Note:
     * TICKINT(bit1) is NOT enabled.
     *
     * Therefore this implementation does not use
     * SysTick interrupts.
     */
    SysTick-&gt;CTRL = CTRL_CLKSRC;


    /*
     * --------------------------------------------------------
     * Step 4. Enable SysTick
     * --------------------------------------------------------
     *
     * Set CTRL bit0.
     *
     * SysTick now starts counting down.
     */
    SysTick-&gt;CTRL |= CTRL_ENABLE;


    /*
     * --------------------------------------------------------
     * Step 5. Repeat 1 ms delay
     * --------------------------------------------------------
     *
     * Example:
     *
     *     delay = 500
     *
     * The outer for-loop repeats 500 times.
     *
     * Each iteration waits for one SysTick period:
     *
     *     1 ms × 500
     *     = 500 ms
     */
    for (uint32_t i = 0; i &lt; delay; i++)
    {
        /*
         * Wait until COUNTFLAG becomes 1.
         *
         * While counter has NOT yet reached zero:
         *
         *     COUNTFLAG = 0
         *
         * so CPU remains in this while-loop.
         *
         * Once counter reaches zero:
         *
         *     COUNTFLAG = 1
         *
         * and the while-loop terminates.
         *
         * This is polling.
         */
        while ((SysTick-&gt;CTRL &amp; CTRL_COUNTFLAG) == 0UL)
        {
            /*
             * Busy wait.
             *
             * CPU performs no other useful work here.
             */
        }
    }


    /*
     * --------------------------------------------------------
     * Step 6. Stop SysTick
     * --------------------------------------------------------
     *
     * Clear CTRL register.
     *
     * ENABLE = 0
     * CLKSOURCE = 0
     * TICKINT = 0
     *
     * SysTick stops after the requested delay.
     */
    SysTick-&gt;CTRL = 0UL;
}</span></code></pre><div><hr></div><h1><span>8. </span><code><span>main.c</span></code></h1><pre><code><span>#include "gpio.h"
#include "systick.h"

int main(void)
{
    /*
     * Initialize LD1 GPIO.
     *
     * NUCLEO-F439ZI:
     *
     *     LD1 → PB0
     *
     * gpio.c configures PB0 as output.
     */
    led_init();


    while (1)
    {
        /*
         * Wait 500 ms using the Cortex-M4 SysTick timer.
         *
         * Internally:
         *
         *     1 ms period
         *     ×
         *     500 iterations
         *     =
         *     500 ms
         */
        systick_msec_delay(500);


        /*
         * Toggle PB0.
         *
         * GPIOB-&gt;ODR bit0:
         *
         *     0 → 1
         *     1 → 0
         *
         * Therefore LD1 changes state every 500 ms.
         */
        led_toggle();
    }
}</span></code></pre><div><hr></div><h1><span>9. Important Code Flow</span></h1><p><code><span>systick_msec_delay(500)</span></code><span>:</span></p><pre><code><span>LOAD = 15999
    ↓
VAL = 0
    ↓
CLKSOURCE = Core Clock
    ↓
ENABLE = 1
    ↓
Counter Starts
    ↓
15999 → ... → 0
    ↓
COUNTFLAG = 1
    ↓
1 ms complete
    ↓
Repeat 500 times
    ↓
500 ms complete
    ↓
CTRL = 0</span></code></pre><p><span>Main:</span></p><pre><code><span>led_init()
    ↓
500 ms delay
    ↓
LED toggle
    ↓
500 ms delay
    ↓
LED toggle
    ↓
...</span></code></pre><div><hr></div><h1><span>10. Why </span><code><span>for</span></code><span> + </span><code><span>while</span></code><span>?</span></h1><p><span>핵심 코드:</span></p><pre><code><span>for (uint32_t i = 0; i &lt; delay; i++)
{
    while ((SysTick-&gt;CTRL &amp; CTRL_COUNTFLAG) == 0UL)
    {
    }
}</span></code></pre><p><span>두 loop의 역할이 다르다.</span></p><h3><code><span>while</span></code></h3><pre><code><span>1 ms가 끝났는가?</span></code></pre><p><span>를 확인한다.</span></p><h3><code><span>for</span></code></h3><pre><code><span>1 ms를 몇 번 기다릴 것인가?</span></code></pre><p><span>를 결정한다.</span></p><p><span>예:</span></p><pre><code><span>systick_msec_delay(500);</span></code></pre><p><span>이면:</span></p><pre><code><span>1 ms 완료 확인
×
500회
=
500 ms</span></code></pre><p><span>가 된다.</span></p><div><hr></div><h1><span>11. COUNTFLAG</span></h1><p><span>Counter가 zero에 도달하면:</span></p><pre><code><span>CTRL<span>[16]</span> = 1</span></code></pre><p><span>즉:</span></p><pre><code><span>COUNTFLAG = 1</span></code></pre><p><span>이 된다.</span></p><p><span>코드는:</span></p><pre><code><span>while ((SysTick-&gt;CTRL &amp; CTRL_COUNTFLAG) == 0UL)
{
}</span></code></pre><p><span>로 이를 polling한다.</span></p><p><span>Notion 실습 기록에서는 </span><code><span>COUNTFLAG</span></code><span>를 읽으면 다음 주기 확인을 위해 flag가 clear되는 동작을 이용했다.</span></p><div><hr></div><h1><span>12. Why </span><code><span>VAL = 0</span></code><span>?</span></h1><pre><code><span>SysTick-&gt;VAL = 0UL;</span></code></pre><p><span>은 단순히 C variable에 0을 저장하는 개념과 조금 다르다.</span></p><p><span>SysTick의 </span><code><span>VAL</span></code><span>에 write하면 current counter가 clear된다.</span></p><p><span>즉:</span></p><pre><code><span>Previous Counter State
        ↓
VAL Write
        ↓
Counter Clear
        ↓
Known Starting State</span></code></pre><p><span>를 만든다.</span></p><p><span>따라서 이전 SysTick 사용 상태에 영향을 받지 않고 새로운 delay를 시작할 수 있다.</span></p><div><hr></div><h1><span>13. Why No </span><code><span>TICKINT</span></code><span>?</span></h1><p><code><span>CTRL</span></code><span> bit1은:</span></p><pre><code><span>TICKINT</span></code></pre><p><span>이다.</span></p><p><span>이를 enable하면 counter가 zero가 되었을 때 SysTick exception을 발생시킬 수 있다.</span></p><p><span>하지만 현재 코드는:</span></p><pre><code><span>while ((SysTick-&gt;CTRL &amp; CTRL_COUNTFLAG) == 0UL)</span></code></pre><p><span>로 직접 기다린다.</span></p><p><span>따라서:</span></p><pre><code><span>SysTick Interrupt
X

SysTick Polling
O</span></code></pre><p><span>이다.</span></p><div><hr></div><h1><span>14. Busy Waiting</span></h1><p><span>현재 delay에서는 CPU가:</span></p><pre><code><span>while ((SysTick-&gt;CTRL &amp; CTRL_COUNTFLAG) == 0UL)
{
}</span></code></pre><p><span>안에서 계속 기다린다.</span></p><p><span>즉 500ms 동안 CPU는 다른 application 작업을 하지 않는다.</span></p><pre><code><span>CPU
 ↓
Wait
 ↓
Wait
 ↓
Wait
 ↓
Timer Complete</span></code></pre><p><span>이를:</span></p><pre><code><span>Busy Waiting</span></code></pre><p><span>이라고 한다.</span></p><p><span>간단한 실습에는 적합하지만 복잡한 embedded system에서는:</span></p><pre><code><span>Interrupt
RTOS Tick
State Machine
Non-blocking Timer</span></code></pre><p><span>등의 방법을 사용할 수 있다.</span></p><div><hr></div><h1><span>15. SysTick vs Software Delay</span></h1><p><span>Ch02에서 사용한 delay:</span></p><pre><code><span>while (count--)
{
    __asm__("nop");
}</span></code></pre><p><span>는 정확도가 compiler와 instruction execution에 영향을 받는다.</span></p><pre><code><span>Software Loop Delay

Compiler Optimization
CPU Instruction
Source Code
      ↓
Delay 변화 가능</span></code></pre><p><span>SysTick:</span></p><pre><code><span>Hardware Counter
      ↓
Clock 기준으로 Count</span></code></pre><p><span>이므로 timing 기준이 훨씬 명확하다.</span></p><div><hr></div><h1><span>16. SysTick vs TIM</span></h1><p><span>SysTick:</span></p><pre><code><span>ARM Cortex-M Core
1개
기본적인 system tick/delay 용도
24-bit down counter</span></code></pre><p><span>General Purpose Timer:</span></p><pre><code><span>STM32 Peripheral
여러 개 존재
Prescaler
Auto Reload
PWM
Input Capture
Output Compare
Interrupt
...</span></code></pre><p><span>다음 Ch09에서는:</span></p><pre><code><span>TIM2</span></code></pre><p><span>를 직접 사용한다.</span></p><div><hr></div><h1><span>17. Build Result</span></h1><p><span>기존 실습에서 기록한 결과:</span></p><pre><code><span>text = 764 bytes
data = 0 bytes
bss  = 2560 bytes</span></code></pre><p><span>Warning 없이 build가 완료되었다.</span></p><div><hr></div><h1><span>18. Verification</span></h1><h2><span>1. Build</span></h2><pre><code><span>make clean
make</span></code></pre><p><span>확인:</span></p><pre><code><span>Build PASS</span></code></pre><p><span>기록된 size:</span></p><pre><code><span>text = 764
data = 0
bss  = 2560</span></code></pre><div><hr></div><h2><span>2. Debugger — LOAD</span></h2><p><code><span>systick_msec_delay()</span></code><span>에 breakpoint를 걸고:</span></p><pre><code><span>SysTick-&gt;LOAD = ONE_MSEC_LOAD - 1UL;</span></code></pre><p><span>실행 후:</span></p><pre><code><span>SysTick-&gt;LOAD
=
15999</span></code></pre><p><span>인지 확인한다.</span></p><div><hr></div><h2><span>3. Debugger — VAL</span></h2><p><span>timer 실행 중:</span></p><pre><code><span>SysTick-&gt;VAL</span></code></pre><p><span>을 확인한다.</span></p><p><span>값이:</span></p><pre><code><span>15999
 ↓
...
 ↓
0</span></code></pre><p><span>방향으로 감소하는 것을 확인할 수 있다.</span></p><p><span>SysTick은 </span><strong><span>down counter</span></strong><span>이기 때문이다.</span></p><div><hr></div><h2><span>4. Debugger — CTRL</span></h2><p><span>확인할 bit:</span></p><pre><code><span>CTRL bit0
ENABLE

CTRL bit2
CLKSOURCE

CTRL bit16
COUNTFLAG</span></code></pre><p><span>Timer 실행 중:</span></p><pre><code><span>ENABLE    = 1
CLKSOURCE = 1</span></code></pre><p><span>이어야 한다.</span></p><div><hr></div><h2><span>5. Board</span></h2><p><span>Expected:</span></p><pre><code><span>LD1 state change
every 500 ms</span></code></pre><p><span>즉 LED 전체 ON/OFF cycle은:</span></p><pre><code><span>ON  500 ms
OFF 500 ms

Total period
≈ 1 second</span></code></pre><p><span>이다.</span></p><div><hr></div><h1><span>19. Screenshots to Add</span></h1><pre><code><span>images/ch08_build.png
images/ch08_systick_load.png
images/ch08_systick_val.png
images/ch08_systick_ctrl.png
images/ch08_led.gif</span></code></pre><p><span>가장 중요한 증거:</span></p><pre><code><span>LOAD = 15999
+
VAL Down Counting
+
LD1 500 ms Toggle</span></code></pre><div><hr></div><h1><span>20. Key Points</span></h1><pre><code><span>16 MHz
  ↓
16000 clocks
  ↓
1 ms
  ↓
COUNTFLAG
  ↓
500 repetitions
  ↓
500 ms</span></code></pre><ul><li><p><span>SysTick은 STM32 peripheral이 아니라 Cortex-M core timer다.</span></p></li><li><p><span>SysTick은 24-bit down counter다.</span></p></li><li><p><code><span>LOAD</span></code><span>는 reload value를 설정한다.</span></p></li><li><p><code><span>VAL</span></code><span>은 current counter와 관련된다.</span></p></li><li><p><code><span>CTRL</span></code><span>에서 clock source와 counter enable을 제어한다.</span></p></li><li><p><code><span>COUNTFLAG</span></code><span>로 counter가 zero에 도달했는지 확인한다.</span></p></li><li><p><span>16MHz에서 1ms는 16,000 clock이다.</span></p></li><li><p><span>따라서 </span><code><span>LOAD = 15999</span></code><span>를 사용한다.</span></p></li><li><p><span>현재 구현은 interrupt가 아닌 polling 방식이다.</span></p></li><li><p><code><span>systick_msec_delay(500)</span></code><span>은 1ms period를 500회 기다린다.</span></p></li><li><p><span>이 Bare-Metal project의 clock 기준은 168MHz가 아니라 </span><strong><span>16MHz</span></strong><span>다.</span></p></li></ul></body></html><!--EndFragment-->
</body>
</html>