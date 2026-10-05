<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>14. EXTI &amp; NVIC — External Interrupt</span></h1><h2><span>Goal</span></h2><p><span>Ch07에서는 </span><code><span>while(1)</span></code><span> 안에서 PC13 button을 계속 읽는 </span><strong><span>Polling 방식</span></strong><span>을 사용했다.</span></p><p><span>이번에는 B1을 누르는 순간 hardware interrupt가 발생하도록 구성한다.</span></p><pre><code><span>B1 Press
   ↓
PC13 LOW → HIGH
   ↓
EXTI13
   ↓
Pending Request
   ↓
NVIC
   ↓
Cortex-M4
   ↓
EXTI15_10_IRQHandler()
   ↓
UART Message
+
LD1 Toggle</span></code></pre><p><span>Board:</span></p><pre><code><span>B1  → PC13
LD1 → PB0</span></code></pre><p><span>이번 NUCLEO-F439ZI의 B1은:</span></p><pre><code><span>Released → LOW
Pressed  → HIGH</span></code></pre><p><span>이므로 </span><strong><span>Rising Edge</span></strong><span>를 사용한다.</span></p><div><hr></div><h1><span>1. Polling vs Interrupt</span></h1><p><span>Ch07:</span></p><pre><code><span>while (1)
{
    if (get_btn_state())
    {
        led_on();
    }
}</span></code></pre><p><span>CPU가 계속:</span></p><pre><code><span>Button?
Button?
Button?
Button?
...</span></code></pre><p><span>을 확인한다.</span></p><p><span>이번 Ch14:</span></p><pre><code><span>CPU doing other work
       ↓

Button Event
       ↓
Interrupt
       ↓
ISR</span></code></pre><p><span>CPU가 button을 계속 읽을 필요가 없다.</span></p><div><hr></div><h1><span>2. Interrupt Components</span></h1><p><span>이번 실습에서 필요한 구성:</span></p><pre><code><span>GPIO
 ↓
SYSCFG
 ↓
EXTI
 ↓
NVIC
 ↓
Vector Table
 ↓
ISR</span></code></pre><p><span>각 역할:</span></p>
Block | 역할
-- | --
GPIO | PC13 pin input
SYSCFG | PC13을 EXTI13에 연결
EXTI | edge 검출 및 pending 생성
NVIC | CPU interrupt enable / priority 관리
Vector Table | IRQ와 ISR 주소 연결
ISR | 실제 interrupt 처리 코드

<p><span>이번 설정:</span></p><pre><code><span>IMR13  = 1
→ EXTI13 interrupt unmask

RTSR13 = 1
→ Rising edge detect

FTSR13 = 0
→ Falling edge unused</span></code></pre><div><hr></div><h1><span>6. Practice Code</span></h1><p><span>Project:</span></p><pre><code><span>Inc/
├── gpio.h
├── gpio_exti.h
└── uart.h

Src/
├── gpio.c
├── gpio_exti.c
├── uart.c
└── main.c</span></code></pre><p><span>Ch07 </span><code><span>gpio.c</span></code><span>와 Ch10 </span><code><span>uart.c</span></code><span>를 재사용한다.</span></p><div><hr></div><h1><span>7. </span><code><span>gpio_exti.h</span></code></h1><pre><code><span>#ifndef GPIO_EXTI_H__
#define GPIO_EXTI_H__

#include &lt;stdint.h&gt;
#include "stm32f4xx.h"

/*
 * EXTI line 13 mask.
 *
 * PC13 is connected to:
 *
 *     EXTI13
 */
#define LINE13   (1U &lt;&lt; 13)


/*
 * Configure PC13 as an external interrupt source.
 *
 * Board:
 *
 *     B1 → PC13
 *
 * Trigger:
 *
 *     Rising Edge
 */
void pc13_exti_init(void);

#endif</span></code></pre><div><hr></div><h1><span>8. </span><code><span>gpio_exti.c</span></code></h1><pre><code><span>#include "gpio_exti.h"

/*
 * ============================================================
 * RCC Clock Enable Bits
 * ============================================================
 */

/*
 * RCC AHB1ENR bit2:
 *
 * GPIOC clock enable.
 *
 * B1 is connected to PC13.
 */
#define GPIOCEN    (1U &lt;&lt; 2)


/*
 * RCC APB2ENR bit14:
 *
 * SYSCFG peripheral clock enable.
 *
 * SYSCFG is required to connect a GPIO port
 * to an EXTI line.
 */
#define SYSCFGEN   (1U &lt;&lt; 14)


/*
 * ============================================================
 * PC13 EXTI Initialization
 * ============================================================
 */

void pc13_exti_init(void)
{
    /*
     * --------------------------------------------------------
     * Step 1. Disable Global Interrupts Temporarily
     * --------------------------------------------------------
     *
     * Several registers must be configured in sequence.
     *
     * We do not want an interrupt to occur while
     * configuration is only partially complete.
     */
    __disable_irq();


    /*
     * --------------------------------------------------------
     * Step 2. Enable GPIOC Clock
     * --------------------------------------------------------
     *
     * PC13 belongs to GPIOC.
     */
    RCC-&gt;AHB1ENR |= GPIOCEN;


    /*
     * --------------------------------------------------------
     * Step 3. Configure PC13 as Input
     * --------------------------------------------------------
     *
     * MODER uses 2 bits per pin.
     *
     * PC13:
     *
     *     MODER<span>[27:26]</span>
     *
     * Input mode:
     *
     *     00
     */

    GPIOC-&gt;MODER &amp;= ~(1U &lt;&lt; 26);
    GPIOC-&gt;MODER &amp;= ~(1U &lt;&lt; 27);


    /*
     * --------------------------------------------------------
     * Step 4. Enable SYSCFG Clock
     * --------------------------------------------------------
     *
     * SYSCFG is on APB2.
     */
    RCC-&gt;APB2ENR |= SYSCFGEN;


    /*
     * --------------------------------------------------------
     * Step 5. Connect PC13 → EXTI13
     * --------------------------------------------------------
     *
     * EXTI12 ~ EXTI15 are controlled by:
     *
     *     EXTICR<span>[3]</span>
     *
     * EXTI13 field selects which GPIO port
     * supplies line13.
     *
     * Port encoding:
     *
     *     A = 0000
     *     B = 0001
     *     C = 0010
     *
     * For EXTI13:
     *
     *     EXTICR3<span>[7:4]</span>
     *
     * Port C = 0010
     *
     * Original practice code:
     *
     *     SYSCFG-&gt;EXTICR<span>[3]</span> |= (1U &lt;&lt; 5);
     *
     * Reset value is 0000, so setting bit5 produces:
     *
     *     0010 = Port C
     */
    SYSCFG-&gt;EXTICR<span>[3]</span> |= (1U &lt;&lt; 5);


    /*
     * --------------------------------------------------------
     * Step 6. Unmask EXTI13
     * --------------------------------------------------------
     *
     * IMR:
     *
     *     0 → interrupt masked
     *     1 → interrupt allowed
     */
    EXTI-&gt;IMR |= LINE13;


    /*
     * --------------------------------------------------------
     * Step 7. Select Rising Edge
     * --------------------------------------------------------
     *
     * NUCLEO-F439ZI B1:
     *
     *     Released = LOW
     *     Pressed  = HIGH
     *
     * Button press therefore produces:
     *
     *     LOW → HIGH
     *
     * so Rising Trigger Selection Register
     * is used.
     */
    EXTI-&gt;RTSR |= LINE13;


    /*
     * Optional defensive configuration:
     *
     * Make sure falling-edge trigger is disabled.
     */
    EXTI-&gt;FTSR &amp;= ~LINE13;


    /*
     * --------------------------------------------------------
     * Step 8. Enable IRQ in NVIC
     * --------------------------------------------------------
     *
     * EXTI lines 10 ~ 15 share:
     *
     *     EXTI15_10_IRQn
     */
    NVIC_EnableIRQ(EXTI15_10_IRQn);


    /*
     * --------------------------------------------------------
     * Step 9. Enable Global Interrupts
     * --------------------------------------------------------
     *
     * Initialization is complete.
     */
    __enable_irq();
}</span></code></pre><div><hr></div><h1><span>9. </span><code><span>main.c</span></code></h1><pre><code><span>#include "gpio.h"
#include "gpio_exti.h"
#include "uart.h"


/*
 * ============================================================
 * EXTI Callback
 * ============================================================
 *
 * This function contains the application action
 * performed when B1 is pressed.
 */
static void exti_callback(void)
{
    /*
     * Send a message through USART3.
     *
     * Expected terminal output:
     *
     *     BTN Pressed...
     */
    uart_write_string("BTN Pressed...\r\n");


    /*
     * Toggle LD1 connected to PB0.
     *
     * Every valid button interrupt changes
     * the LED state.
     */
    led_toggle();
}


int main(void)
{
    /*
     * --------------------------------------------------------
     * Step 1. Initialize USART3
     * --------------------------------------------------------
     *
     * Used to print the button event.
     */
    uart_init();


    /*
     * --------------------------------------------------------
     * Step 2. Initialize LD1
     * --------------------------------------------------------
     *
     * PB0 → Output
     */
    led_init();


    /*
     * --------------------------------------------------------
     * Step 3. Configure PC13 EXTI
     * --------------------------------------------------------
     *
     * B1 press:
     *
     *     PC13 Rising Edge
     *        ↓
     *     EXTI13
     *        ↓
     *     NVIC
     *        ↓
     *     ISR
     */
    pc13_exti_init();


    while (1)
    {
        /*
         * No button polling.
         *
         * The CPU does NOT repeatedly execute:
         *
         *     get_btn_state()
         *
         * Button processing happens only when
         * an interrupt occurs.
         *
         * A later low-power version could use:
         *
         *     __WFI();
         *
         * here to sleep until an interrupt arrives.
         */
    }
}


/*
 * ============================================================
 * EXTI10 ~ EXTI15 Shared Interrupt Handler
 * ============================================================
 */

void EXTI15_10_IRQHandler(void)
{
    /*
     * --------------------------------------------------------
     * Step 1. Identify the Interrupt Source
     * --------------------------------------------------------
     *
     * EXTI10 ~ EXTI15 share one ISR.
     *
     * Therefore check whether EXTI13 is actually pending.
     */
    if ((EXTI-&gt;PR &amp; LINE13) != 0U)
    {
        /*
         * ----------------------------------------------------
         * Step 2. Clear Pending Flag
         * ----------------------------------------------------
         *
         * EXTI PR is W1C:
         *
         *     Write 1 → clear pending bit
         *     Write 0 → no effect
         *
         * IMPORTANT:
         *
         * Use direct assignment:
         *
         *     EXTI-&gt;PR = LINE13;
         *
         * instead of:
         *
         *     EXTI-&gt;PR |= LINE13;
         *
         * because '|=' performs a Read-Modify-Write.
         *
         * Since PR is W1C, reading multiple pending bits
         * and writing them back as 1 could accidentally
         * clear other pending EXTI lines.
         */
        EXTI-&gt;PR = LINE13;


        /*
         * ----------------------------------------------------
         * Step 3. Execute Application Callback
         * ----------------------------------------------------
         *
         * Pending is cleared BEFORE the callback.
         *
         * If another edge occurs later,
         * hardware can set PR again.
         */
        exti_callback();
    }
}</span></code></pre><div><hr></div><h1><span>10. Important Correction — </span><code><span>PR</span></code><span> Is W1C</span></h1><p><span>원본 실습 코드는:</span></p><pre><code><span>EXTI-&gt;PR |= LINE13;</span></code></pre><p><span>이었다.</span></p><p><span>기능적으로 line13 하나만 pending인 단순 실습에서는 정상 동작했고 실제 board test도 PASS했다.</span></p><p><span>하지만 register 특성을 고려하면 최종 코드는:</span></p><pre><code><span>EXTI-&gt;PR = LINE13;</span></code></pre><p><span>이 더 적절하다.</span></p><p><span>왜냐하면 </span><code><span>PR</span></code><span>은:</span></p><pre><code><span>W1C
=
Write 1 to Clear</span></code></pre><p><span>register이기 때문이다.</span></p><p><code><span>|=</span></code><span>는 실제로:</span></p><pre><code><span>Read PR
   ↓
OR LINE13
   ↓
Write PR</span></code></pre><p><span>를 수행한다.</span></p><p><span>만약 읽은 순간:</span></p><pre><code><span>PR<span>[13]</span> = 1
PR<span>[12]</span> = 1</span></code></pre><p><span>이었다면:</span></p><pre><code><span>Read
→ bit13 = 1
→ bit12 = 1

Write back
→ bit13 = 1 → clear
→ bit12 = 1 → clear</span></code></pre><p><span>가 되어 </span><strong><span>처리하지 않은 EXTI12까지 clear될 위험</span></strong><span>이 있다.</span></p><p><span>그래서 W1C register에서는 보통:</span></p><pre><code><span>EXTI-&gt;PR = LINE13;</span></code></pre><p><span>처럼 </span><strong><span>clear하려는 bit에만 1을 직접 write</span></strong><span>한다.</span></p><div><hr></div><h1><span>11. Complete Interrupt Flow</span></h1><pre><code><span>B1 Released
PC13 = 0

      ↓ User presses B1

PC13 = 1

      ↓

LOW → HIGH

      ↓

EXTI13 Rising Edge Detect

      ↓

PR<span>[13]</span> = 1

      ↓

EXTI15_10 IRQ Request

      ↓

NVIC

      ↓

Cortex-M4 pauses normal execution

      ↓

Vector Table Lookup

      ↓

EXTI15_10_IRQHandler()

      ↓

Check PR<span>[13]</span>

      ↓

Clear PR<span>[13]</span>

      ↓

exti_callback()

      ├── UART Print
      └── LED Toggle

      ↓

Return From Interrupt

      ↓

main() resumes</span></code></pre><div><hr></div><h1><span>12. NVIC</span></h1><p><span>NVIC:</span></p><pre><code><span>Nested
Vectored
Interrupt
Controller</span></code></pre><p><span>역할:</span></p><pre><code><span>Interrupt Enable
Interrupt Disable
Priority
Pending
Nested Interrupt</span></code></pre><p><span>이번 코드는:</span></p><pre><code><span>NVIC_EnableIRQ(EXTI15_10_IRQn);</span></code></pre><p><span>을 사용한다.</span></p><p><span>즉:</span></p><pre><code><span>EXTI peripheral</span></code></pre><p><span>에서 interrupt request가 만들어져도 NVIC에서 해당 IRQ가 enable되어 있어야 CPU까지 전달된다.</span></p><div><hr></div><h1><span>13. Vector Table</span></h1><p><span>IRQ가 들어오면 Cortex-M4는 함수 이름을 검색하는 것이 아니다.</span></p><p><span>Startup file에 있는 </span><strong><span>Vector Table</span></strong><span>에 ISR address가 저장되어 있다.</span></p><p><span>개념적으로:</span></p><pre><code><span>Vector Table

...
EXTI15_10_IRQn
      ↓
EXTI15_10_IRQHandler address
...</span></code></pre><p><span>따라서 우리가:</span></p><pre><code><span>void EXTI15_10_IRQHandler(void)</span></code></pre><p><span>를 구현하면 startup의 weak handler 대신 이 함수가 사용된다.</span></p><div><hr></div><h1><span>14. Why One Handler for 6 Lines?</span></h1><p><span>EXTI10~15는 하나의 IRQ를 공유한다.</span></p><pre><code><span>EXTI10 ─┐
EXTI11 ─┤
EXTI12 ─┤
EXTI13 ─┼── EXTI15_10_IRQHandler
EXTI14 ─┤
EXTI15 ─┘</span></code></pre><p><span>따라서 ISR 내부에서:</span></p><pre><code><span>if ((EXTI-&gt;PR &amp; LINE13) != 0U)</span></code></pre><p><span>처럼 실제 pending source를 확인해야 한다.</span></p><p><span>여러 line을 사용할 경우:</span></p><pre><code><span>if (EXTI-&gt;PR &amp; LINE10)
{
    ...
}

if (EXTI-&gt;PR &amp; LINE13)
{
    ...
}

if (EXTI-&gt;PR &amp; LINE15)
{
    ...
}</span></code></pre><p><span>처럼 구분할 수 있다.</span></p><div><hr></div><h1><span>15. Rising Edge</span></h1><p><span>이번 board:</span></p><pre><code><span>Not Pressed
PC13 = LOW

Pressed
PC13 = HIGH</span></code></pre><p><span>따라서 button press:</span></p><pre><code><span>0 → 1</span></code></pre><p><span>이므로:</span></p><pre><code><span>EXTI-&gt;RTSR |= LINE13;</span></code></pre><p><span>을 사용한다.</span></p><p><span>원서처럼 active-LOW button이면:</span></p><pre><code><span>1 → 0</span></code></pre><p><span>이므로 </span><code><span>FTSR</span></code><span>을 사용했을 수 있다.</span></p><p><span>즉 interrupt edge는 </span><strong><span>board 회로 polarity에 따라 결정</span></strong><span>해야 한다.</span></p><div><hr></div><h1><span>16. Why Clear Pending First?</span></h1><p><span>ISR:</span></p><pre><code><span>if (EXTI-&gt;PR &amp; LINE13)
{
    EXTI-&gt;PR = LINE13;
    exti_callback();
}</span></code></pre><p><span>처럼 pending flag를 callback 전에 지운다.</span></p><p><span>이유:</span></p><pre><code><span>IRQ 발생
 ↓
PR = 1
 ↓
ISR 진입
 ↓
PR clear
 ↓
Application processing</span></code></pre><p><span>PR을 안 지우면 ISR 종료 후에도:</span></p><pre><code><span>Pending = 1</span></code></pre><p><span>이 남을 수 있어 다시 interrupt가 발생할 수 있다.</span></p><div><hr></div><h1><span>17. ISR Should Be Short</span></h1><p><span>이번 실습에서는 이해를 위해 ISR 안에서:</span></p><pre><code><span>UART Output
LED Toggle</span></code></pre><p><span>까지 수행한다.</span></p><p><span>하지만 일반적인 embedded design에서는 ISR을 짧게 유지하는 것이 좋다.</span></p><p><span>예:</span></p><pre><code><span>volatile uint8_t g_btn_pressed;

void EXTI15_10_IRQHandler(void)
{
    if (EXTI-&gt;PR &amp; LINE13)
    {
        EXTI-&gt;PR = LINE13;

        g_btn_pressed = 1U;
    }
}</span></code></pre><p><span>main:</span></p><pre><code><span>while (1)
{
    if (g_btn_pressed)
    {
        g_btn_pressed = 0U;

        uart_write_string("BTN Pressed...\r\n");
        led_toggle();
    }
}</span></code></pre><p><span>이 방식은:</span></p><pre><code><span>ISR
→ Event capture only

main
→ Heavy processing</span></code></pre><p><span>으로 역할을 분리한다.</span></p><p><span>이번 Ch14 원본 실습은 interrupt 동작을 직접 확인하기 위한 단순 구조이므로 callback을 ISR에서 바로 수행했다.</span></p><div><hr></div><h1><span>18. Button Bounce</span></h1><p><span>EXTI에서는 mechanical switch bounce가 더 눈에 띌 수 있다.</span></p><p><span>한 번 누른다고 해도 실제 waveform:</span></p><pre><code><span>LOW
 ↓
HIGH
 ↓
LOW
 ↓
HIGH
 ↓
LOW
 ↓
HIGH</span></code></pre><p><span>처럼 여러 edge가 생길 수 있다.</span></p><p><span>따라서 실제로는 한 번 눌렀는데:</span></p><pre><code><span>BTN Pressed...
BTN Pressed...
BTN Pressed...</span></code></pre><p><span>가 여러 번 발생할 가능성이 있다.</span></p><p><span>이를 막으려면:</span></p><pre><code><span>Software Debounce
Timer Debounce
State Machine</span></code></pre><p><span>등을 추가할 수 있다.</span></p><p><span>이번 chapter의 핵심은 </span><strong><span>EXTI + NVIC 구조</span></strong><span>라 debounce는 추가하지 않는다.</span></p><div><hr></div><h1><span>19. Build / Board Result</span></h1><p><span>기존 실습:</span></p><pre><code><span>Build    : PASS
Download : PASS
Run      : PASS</span></code></pre><p><span>실제 board:</span></p><pre><code><span>B1 Press
   ↓
LD1 Toggle
   ↓
UART:
BTN Pressed...</span></code></pre><p><span>확인 완료.</span></p><p><span>Program size:</span></p><pre><code><span>text = 1272 bytes
data = 0 bytes
bss  = 2560 bytes</span></code></pre><p><span>경고 없이 build됐다.</span></p><div><hr></div><h1><span>20. Verification</span></h1><h2><span>1. Build</span></h2><pre><code><span>make clean
make</span></code></pre><p><span>Expected:</span></p><pre><code><span>Build PASS

text = 1272
data = 0
bss  = 2560</span></code></pre><div><hr></div><h2><span>2. GPIO</span></h2><p><span>Debugger:</span></p><pre><code><span>GPIOC-&gt;MODER</span></code></pre><p><span>Expected:</span></p><pre><code><span>PC13 MODER<span>[27:26]</span>
=
00</span></code></pre><div><hr></div><h2><span>3. SYSCFG</span></h2><p><span>확인:</span></p><pre><code><span>SYSCFG-&gt;EXTICR<span>[3]</span></span></code></pre><p><span>EXTI13 field:</span></p><pre><code><span>0010
=
Port C</span></code></pre><p><span>즉:</span></p><pre><code><span>EXTI13 ← PC13</span></code></pre><div><hr></div><h2><span>4. EXTI</span></h2><p><span>확인:</span></p><pre><code><span>EXTI-&gt;IMR
EXTI-&gt;RTSR
EXTI-&gt;PR</span></code></pre><p><span>Expected:</span></p><pre><code><span>IMR<span>[13]</span>  = 1
RTSR<span>[13]</span> = 1</span></code></pre><p><span>button press 직후:</span></p><pre><code><span>PR<span>[13]</span> = 1</span></code></pre><p><span>ISR 처리 후:</span></p><pre><code><span>PR<span>[13]</span> = 0</span></code></pre><div><hr></div><h2><span>5. Breakpoint</span></h2><p><span>Breakpoint:</span></p><pre><code><span>void EXTI15_10_IRQHandler(void)</span></code></pre><p><span>B1을 누르면 CPU가 해당 ISR로 진입하는지 확인한다.</span></p><p><span>Watch:</span></p><pre><code><span>EXTI-&gt;PR
GPIOC-&gt;IDR
GPIOB-&gt;ODR</span></code></pre><div><hr></div><h2><span>6. UART</span></h2><p><span>Expected:</span></p><pre><code><span>BTN Pressed...</span></code></pre><p><span>button을 누를 때마다 출력된다.</span></p><div><hr></div><h2><span>7. LED</span></h2><p><span>Expected:</span></p><pre><code><span>Press #1
→ LD1 ON

Press #2
→ LD1 OFF

Press #3
→ LD1 ON</span></code></pre><div><hr></div><h1><span>21. Screenshots to Add</span></h1><pre><code><span>images/ch14_build.png
images/ch14_exticr.png
images/ch14_exti_registers.png
images/ch14_isr_breakpoint.png
images/ch14_uart.png
images/ch14_button_led.gif</span></code></pre><p><span>가장 좋은 증거 구성:</span></p><pre><code><span>B1 Press
+
ISR Breakpoint
+
PR<span>[13]</span>
+
UART "BTN Pressed..."
+
LD1 Toggle</span></code></pre><div><hr></div><h1><span>22. Key Points</span></h1><pre><code><span>PC13
 ↓
SYSCFG
 ↓
EXTI13
 ↓
Rising Edge
 ↓
PR<span>[13]</span>
 ↓
NVIC
 ↓
Vector Table
 ↓
EXTI15_10_IRQHandler
 ↓
LED + UART</span></code></pre><ul><li><p><span>Ch07 polling을 EXTI interrupt 구조로 변경했다.</span></p></li><li><p><span>PC13은 EXTI13을 사용한다.</span></p></li><li><p><code><span>SYSCFG-&gt;EXTICR<span>[3]</span></span></code><span>에서 EXTI13을 Port C에 연결한다.</span></p></li><li><p><span>F439ZI B1은 active-HIGH이므로 </span><strong><span>Rising Edge</span></strong><span>를 사용한다.</span></p></li><li><p><code><span>IMR</span></code><span>에서 EXTI13 interrupt를 unmask한다.</span></p></li><li><p><code><span>NVIC_EnableIRQ()</span></code><span>로 CPU interrupt input을 enable한다.</span></p></li><li><p><span>EXTI10~15는 </span><code><span>EXTI15_10_IRQHandler()</span></code><span>를 공유한다.</span></p></li><li><p><span>ISR에서 </span><code><span>PR</span></code><span>을 확인해 실제 interrupt source를 구분한다.</span></p></li><li><p><code><span>PR</span></code><span>은 </span><strong><span>W1C register</span></strong><span>이므로 </span><code><span>EXTI-&gt;PR = LINE13</span></code><span> 형태로 clear하는 것이 안전하다.</span></p></li><li><p><span>실제 board에서 </span><strong><span>B1 → LD1 toggle + UART output</span></strong><span>까지 검증 완료했다.</span></p></li></ul></body></html><!--EndFragment-->
</body>
</html>