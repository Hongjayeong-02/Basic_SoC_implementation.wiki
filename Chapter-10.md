<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>10. UART — USART3</span></h1><h2><span>Goal</span></h2><p><span>NUCLEO-F439ZI의 </span><strong><span>USART3</span></strong><span>를 register level에서 설정하고, ST-LINK Virtual COM Port를 통해 PC terminal로 문자열을 전송한다.</span></p><p><span>이번 실습:</span></p><pre><code><span>STM32F439ZI
    │
    │ USART3
    │
    └── PD8 (TX)
          ↓
       ST-LINK
          ↓
       USB VCP
          ↓
         PC
          ↓
"Hello from NUCLEO-F439ZI!"</span></code></pre><p><span>설정:</span></p><pre><code><span>USART  : USART3
TX     : PD8
RX     : PD9
AF     : AF7
Baud   : 115200 bps
Clock  : 16 MHz
Format : 115200-8-N-1</span></code></pre><div><hr></div><h1><span>1. Board Mapping</span></h1><p><span>원서의 NUCLEO-F411과 현재 사용하는 NUCLEO-F439ZI는 Virtual COM Port 연결이 다르다.</span></p>
  | NUCLEO-F411 | NUCLEO-F439ZI
-- | -- | --
USART | USART2 | USART3
TX | PA2 | PD8
RX | PA3 | PD9
AF | AF7 | AF7
APB1 Enable | USART2EN | USART3EN
AFR | AFR[0] | AFR[1]

<p><span>따라서 원서 코드를 그대로 사용하면 compile은 되더라도 VCP에 출력이 나타나지 않을 수 있다.</span></p><p><span>이번 board에서는:</span></p><pre><code><span>USART3 TX → PD8
USART3 RX → PD9</span></code></pre><p><span>를 사용한다.</span></p><div><hr></div><h1><span>2. UART Registers</span></h1><p><span>이번 코드에서 직접 사용하는 register:</span></p><pre><code><span>RCC-&gt;AHB1ENR
RCC-&gt;APB1ENR

GPIOD-&gt;MODER
GPIOD-&gt;AFR<span>[1]</span>

USART3-&gt;BRR
USART3-&gt;CR1
USART3-&gt;SR
USART3-&gt;DR</span></code></pre><p><span>USART 주요 bit:</span></p><pre><code><span>CR1 bit3   TE
→ Transmitter Enable

CR1 bit13  UE
→ USART Enable

SR bit7    TXE
→ Transmit Data Register Empty</span></code></pre><div><hr></div><h1><span>3. Baud Rate</span></h1><p><span>Peripheral clock:</span></p><pre><code><span>APB1 Clock = 16 MHz</span></code></pre><p><span>Target:</span></p><pre><code><span>Baud Rate = 115200</span></code></pre><p><span>기존 실습 코드:</span></p><pre><code><span>BRR = (periph_clk + baudrate / 2) / baudrate;</span></code></pre><p><span>따라서:</span></p><pre><code><span>16,000,000 + 57,600
───────────────────
      115,200

≈ 139</span></code></pre><p><span>즉:</span></p><pre><code><span>USART3-&gt;BRR ≈ 139</span></code></pre><p><span>를 사용한다.</span></p><p><code><span>baudrate / 2</span></code><span>를 먼저 더하는 것은 정수 나눗셈에서 </span><strong><span>반올림 효과</span></strong><span>를 주기 위한 것이다.</span></p><div><hr></div><h1><span>4. Practice Code</span></h1><p><span>Project:</span></p><pre><code><span>Inc/
├── gpio.h
├── systick.h
└── uart.h

Src/
├── gpio.c
├── systick.c
├── uart.c
└── main.c</span></code></pre><p><code><span>gpio.c</span></code><span>와 </span><code><span>systick.c</span></code><span>는 앞 chapter에서 만든 driver를 재사용한다.</span></p><div><hr></div><h1><span>5. </span><code><span>uart.h</span></code></h1><pre><code><span>#ifndef __UART_H__
#define __UART_H__

#include "stm32f4xx.h"

/*
 * Initialize USART3.
 *
 * Board:
 *     NUCLEO-F439ZI
 *
 * Pin:
 *     PD8 → USART3_TX
 *     PD9 → USART3_RX
 *
 * Alternate Function:
 *     AF7
 *
 * Baud:
 *     115200 bps
 */
void uart_init(void);


/*
 * Send a null-terminated string through USART3.
 *
 * Example:
 *
 * uart_write_string("Hello\r\n");
 */
void uart_write_string(const char *s);


/*
 * printf redirection hook.
 *
 * This function is useful when the project is built
 * in an environment where newlib/newlib-nano is linked.
 *
 * The standalone bare-metal Make build does not depend
 * on printf, so uart_write_string() is used directly.
 */
int __io_putchar(int ch);

#endif</span></code></pre><div><hr></div><h1><span>6. </span><code><span>uart.c</span></code></h1><pre><code><span>#include &lt;stdint.h&gt;
#include "uart.h"

/*
 * ============================================================
 * RCC Clock Enable Bits
 * ============================================================
 */

/*
 * RCC AHB1ENR bit3:
 *
 * Enable GPIOD peripheral clock.
 *
 * PD8 / PD9 cannot be configured until
 * the GPIOD clock is enabled.
 */
#define GPIODEN         (1U &lt;&lt; 3)


/*
 * RCC APB1ENR bit18:
 *
 * Enable USART3 peripheral clock.
 */
#define USART3EN        (1U &lt;&lt; 18)


/*
 * ============================================================
 * UART Clock / Baud Configuration
 * ============================================================
 */

/*
 * Target communication speed.
 */
#define DBG_UART_BAUDRATE   115200U


/*
 * This Bare-Metal project does not configure the PLL.
 *
 * System clock:
 *
 *     HSI = 16 MHz
 */
#define SYS_FREQ            16000000U


/*
 * USART3 is connected to APB1.
 *
 * In this project APB1 clock is also 16 MHz.
 */
#define APB1_CLK            SYS_FREQ


/*
 * ============================================================
 * USART Register Bits
 * ============================================================
 */

/*
 * USART CR1 bit3:
 *
 * TE = Transmitter Enable
 *
 * 0 → transmitter disabled
 * 1 → transmitter enabled
 */
#define CR1_TE              (1U &lt;&lt; 3)


/*
 * USART CR1 bit13:
 *
 * UE = USART Enable
 *
 * 0 → USART disabled
 * 1 → USART enabled
 */
#define CR1_UE              (1U &lt;&lt; 13)


/*
 * USART SR bit7:
 *
 * TXE = Transmit Data Register Empty
 *
 * 0 → DR is not ready for new data
 * 1 → next byte may be written to DR
 */
#define SR_TXE              (1U &lt;&lt; 7)


/*
 * ============================================================
 * Private Function Prototypes
 * ============================================================
 */

/*
 * Send one byte.
 *
 * This is kept static because it is used only
 * inside uart.c.
 */
static void uart_write(int ch);


/*
 * Calculate BRR value from peripheral clock
 * and target baud rate.
 */
static uint16_t compute_uart_bd(uint32_t periph_clk,
                                uint32_t baudrate);


/*
 * Program the calculated baud rate into USART3 BRR.
 */
static void uart_set_baudrate(uint32_t periph_clk,
                              uint32_t baudrate);


/*
 * ============================================================
 * printf Redirection
 * ============================================================
 */

int __io_putchar(int ch)
{
    /*
     * Redirect one character to USART3.
     */
    uart_write(ch);

    /*
     * Standard putchar-style function returns
     * the transmitted character.
     */
    return ch;
}


/*
 * ============================================================
 * USART3 Initialization
 * ============================================================
 */

void uart_init(void)
{
    /*
     * --------------------------------------------------------
     * Step 1. Enable GPIOD Clock
     * --------------------------------------------------------
     *
     * USART3 VCP pins:
     *
     *     PD8 → TX
     *     PD9 → RX
     *
     * Before configuring these pins,
     * GPIOD must receive an AHB1 clock.
     */
    RCC-&gt;AHB1ENR |= GPIODEN;


    /*
     * --------------------------------------------------------
     * Step 2. Configure PD8 as Alternate Function
     * --------------------------------------------------------
     *
     * GPIO MODER uses 2 bits per pin.
     *
     * PD8:
     *
     *     MODER<span>[17:16]</span>
     *
     * Mode:
     *
     *     00 → Input
     *     01 → Output
     *     10 → Alternate Function
     *     11 → Analog
     *
     * First clear the field.
     */
    GPIOD-&gt;MODER &amp;= ~(0x3UL &lt;&lt; (8 * 2));

    /*
     * Then write 10b.
     *
     * PD8 becomes Alternate Function mode.
     */
    GPIOD-&gt;MODER |=  (0x2UL &lt;&lt; (8 * 2));


    /*
     * --------------------------------------------------------
     * Step 3. Configure PD9 as Alternate Function
     * --------------------------------------------------------
     *
     * PD9:
     *
     *     MODER<span>[19:18]</span>
     */
    GPIOD-&gt;MODER &amp;= ~(0x3UL &lt;&lt; (9 * 2));
    GPIOD-&gt;MODER |=  (0x2UL &lt;&lt; (9 * 2));


    /*
     * --------------------------------------------------------
     * Step 4. Select AF7 for PD8
     * --------------------------------------------------------
     *
     * AFR register:
     *
     *     AFR<span>[0]</span> → Pin 0 ~ 7
     *     AFR<span>[1]</span> → Pin 8 ~ 15
     *
     * PD8 is therefore controlled by AFR<span>[1]</span>.
     *
     * Each pin uses 4 bits.
     *
     * PD8 position:
     *
     *     (8 - 8) × 4
     *     = bit <span>[3:0]</span>
     *
     * Clear existing AF field first.
     */
    GPIOD-&gt;AFR<span>[1]</span> &amp;= ~(0xFUL &lt;&lt; ((8 - 8) * 4));

    /*
     * AF7 = 0111b
     *
     * PD8 → USART3_TX
     */
    GPIOD-&gt;AFR<span>[1]</span> |=  (0x7UL &lt;&lt; ((8 - 8) * 4));


    /*
     * --------------------------------------------------------
     * Step 5. Select AF7 for PD9
     * --------------------------------------------------------
     *
     * PD9 position:
     *
     *     (9 - 8) × 4
     *     = bit <span>[7:4]</span>
     */
    GPIOD-&gt;AFR<span>[1]</span> &amp;= ~(0xFUL &lt;&lt; ((9 - 8) * 4));

    /*
     * PD9 → AF7 → USART3_RX
     */
    GPIOD-&gt;AFR<span>[1]</span> |=  (0x7UL &lt;&lt; ((9 - 8) * 4));


    /*
     * --------------------------------------------------------
     * Step 6. Enable USART3 Clock
     * --------------------------------------------------------
     *
     * USART3 belongs to APB1.
     *
     * RCC APB1ENR bit18:
     *
     *     USART3EN = 1
     */
    RCC-&gt;APB1ENR |= USART3EN;


    /*
     * --------------------------------------------------------
     * Step 7. Configure Baud Rate
     * --------------------------------------------------------
     *
     * Peripheral clock:
     *
     *     16 MHz
     *
     * Baud:
     *
     *     115200 bps
     *
     * Calculated BRR:
     *
     *     approximately 139
     */
    uart_set_baudrate(APB1_CLK,
                      DBG_UART_BAUDRATE);


    /*
     * --------------------------------------------------------
     * Step 8. Enable Transmitter
     * --------------------------------------------------------
     *
     * This chapter transmits only.
     *
     * TE = 1
     *
     * Note:
     * PD9 is configured for USART3_RX,
     * but RE(receiver enable) is not set here.
     *
     * Therefore actual communication in this exercise
     * is board → PC TX only.
     */
    USART3-&gt;CR1 = CR1_TE;


    /*
     * --------------------------------------------------------
     * Step 9. Enable USART3
     * --------------------------------------------------------
     *
     * UE = 1
     *
     * USART3 is now operational.
     */
    USART3-&gt;CR1 |= CR1_UE;
}


/*
 * ============================================================
 * Send One Character
 * ============================================================
 */

static void uart_write(int ch)
{
    /*
     * --------------------------------------------------------
     * Step 1. Wait Until DR Can Accept New Data
     * --------------------------------------------------------
     *
     * TXE:
     *
     *     0 → transmit data register is not ready
     *     1 → transmit data register is empty
     *
     * CPU continuously checks TXE.
     *
     * This is polling / busy waiting.
     */
    while (!(USART3-&gt;SR &amp; SR_TXE))
    {
        /*
         * Wait here until TXE becomes 1.
         */
    }


    /*
     * --------------------------------------------------------
     * Step 2. Write Data
     * --------------------------------------------------------
     *
     * Only the lower 8 bits are transmitted.
     */
    USART3-&gt;DR = (ch &amp; 0xFF);
}


/*
 * ============================================================
 * Send String
 * ============================================================
 */

void uart_write_string(const char *s)
{
    /*
     * C string:
     *
     *     H e l l o \0
     *
     * Continue until null terminator '\0'.
     */
    while (*s)
    {
        /*
         * Send current character.
         */
        uart_write((int)*s);

        /*
         * Move pointer to next character.
         */
        s++;
    }
}


/*
 * ============================================================
 * Baud Rate Calculation
 * ============================================================
 */

static uint16_t compute_uart_bd(uint32_t periph_clk,
                                uint32_t baudrate)
{
    /*
     * Integer arithmetic would normally truncate
     * the fractional part.
     *
     * Adding baudrate / 2 before division gives
     * a rounding effect.
     *
     * Example:
     *
     * periph_clk = 16,000,000
     * baudrate   = 115,200
     *
     * BRR =
     *
     * (16,000,000 + 57,600)
     * --------------------
     *       115,200
     *
     * ≈ 139
     */
    return (uint16_t)
           ((periph_clk + (baudrate / 2U))
            / baudrate);
}


/*
 * ============================================================
 * Program Baud Rate Register
 * ============================================================
 */

static void uart_set_baudrate(uint32_t periph_clk,
                              uint32_t baudrate)
{
    /*
     * Store the calculated divider into BRR.
     */
    USART3-&gt;BRR =
        compute_uart_bd(periph_clk, baudrate);
}</span></code></pre><div><hr></div><h1><span>7. </span><code><span>main.c</span></code></h1><pre><code><span>#include "gpio.h"
#include "systick.h"
#include "uart.h"

int main(void)
{
    /*
     * --------------------------------------------------------
     * Step 1. Initialize LD1
     * --------------------------------------------------------
     *
     * NUCLEO-F439ZI:
     *
     *     LD1 → PB0
     */
    led_init();


    /*
     * --------------------------------------------------------
     * Step 2. Initialize USART3
     * --------------------------------------------------------
     *
     * Configuration:
     *
     *     USART3
     *     PD8  → TX
     *     PD9  → RX pin mapping
     *     AF7
     *     115200 bps
     */
    uart_init();


    while (1)
    {
        /*
         * ----------------------------------------------------
         * Step 3. Send String to PC
         * ----------------------------------------------------
         *
         * uart_write_string() sends the string
         * one character at a time.
         *
         * '\r\n':
         *
         *     \r → Carriage Return
         *     \n → Line Feed
         *
         * Terminal output moves to the next line.
         */
        uart_write_string(
            "Hello from NUCLEO-F439ZI! "
            "(USART3, 115200bps)\r\n"
        );


        /*
         * ----------------------------------------------------
         * Step 4. Toggle LD1
         * ----------------------------------------------------
         *
         * Provides a visual indication that
         * the main loop is running.
         */
        led_toggle();


        /*
         * ----------------------------------------------------
         * Step 5. Wait 1 Second
         * ----------------------------------------------------
         *
         * Ch08 SysTick driver is reused.
         */
        systick_msec_delay(1000);
    }
}</span></code></pre><div><hr></div><h1><span>8. UART Initialization Flow</span></h1><p><span>전체 초기화 순서:</span></p><pre><code><span>uart_init()
    │
    ├── GPIOD Clock Enable
    │
    ├── PD8 → Alternate Function
    │
    ├── PD9 → Alternate Function
    │
    ├── PD8 → AF7
    │
    ├── PD9 → AF7
    │
    ├── USART3 Clock Enable
    │
    ├── BRR = 139
    │
    ├── TE = 1
    │
    └── UE = 1</span></code></pre><p><span>이후:</span></p><pre><code><span>USART3 Ready</span></code></pre><p><span>상태가 된다.</span></p><div><hr></div><h1><span>9. Why Alternate Function?</span></h1><p><span>GPIO pin 하나는 GPIO 기능만 수행하는 것이 아니다.</span></p><p><span>예를 들어 PD8은 설정에 따라 여러 peripheral function으로 연결될 수 있다.</span></p><pre><code><span>PD8
 │
 ├── GPIO
 ├── USART
 ├── Timer
 └── Other Peripheral</span></code></pre><p><code><span>MODER=10</span></code><span>은:</span></p><pre><code><span>이 pin을 GPIO output으로 직접 쓰지 않고
Peripheral에게 넘기겠다</span></code></pre><p><span>는 의미다.</span></p><p><span>그 후:</span></p><pre><code><span>GPIOD-&gt;AFR<span>[1]</span> = ...</span></code></pre><p><span>에서 어떤 peripheral function을 연결할지 선택한다.</span></p><p><span>이번 설정:</span></p><pre><code><span>PD8
 ↓
Alternate Function Mode
 ↓
AF7
 ↓
USART3_TX</span></code></pre><div><hr></div><h1><span>10. Why </span><code><span>AFR<span>[1]</span></span></code><span>?</span></h1><p><span>Alternate Function register는 두 개다.</span></p><pre><code><span>AFR<span>[0]</span>
→ Pin 0 ~ 7

AFR<span>[1]</span>
→ Pin 8 ~ 15</span></code></pre><p><span>PD8과 PD9는 모두 pin number가 8 이상이다.</span></p><p><span>따라서:</span></p><pre><code><span>GPIOD-&gt;AFR<span>[1]</span></span></code></pre><p><span>을 사용한다.</span></p><p><span>PD8 field:</span></p><pre><code><span>AFR<span>[1]</span><span>[3:0]</span></span></code></pre><p><span>PD9 field:</span></p><pre><code><span>AFR<span>[1]</span><span>[7:4]</span></span></code></pre><p><span>그래서 코드가:</span></p><pre><code><span>((8 - 8) * 4)
((9 - 8) * 4)</span></code></pre><p><span>형태가 된다.</span></p><div><hr></div><h1><span>11. Character Transmission</span></h1><p><span>문자 </span><code><span>'A'</span></code><span>를 보낸다고 가정한다.</span></p><p><span>ASCII:</span></p><pre><code><span>'A'
=
0x41</span></code></pre><p><span>호출:</span></p><pre><code><span>uart_write('A');</span></code></pre><p><span>흐름:</span></p><pre><code><span>CPU
 ↓
TXE 확인
 ↓
TXE = 1
 ↓
USART3-&gt;DR = 0x41
 ↓
USART Hardware
 ↓
Serial Frame 생성
 ↓
PD8 TX
 ↓
ST-LINK VCP
 ↓
PC Terminal
 ↓
A</span></code></pre><div><hr></div><h1><span>12. TXE Polling</span></h1><p><span>핵심:</span></p><pre><code><span>while (!(USART3-&gt;SR &amp; SR_TXE))
{
}</span></code></pre><p><span>CPU가 계속:</span></p><pre><code><span>TXE?
 ↓
0 → 기다림
 ↓
0 → 기다림
 ↓
1 → 다음 data write</span></code></pre><p><span>를 수행한다.</span></p><p><span>여기서 </span><code><span>TXE</span></code><span>의 정확한 의미는:</span></p><pre><code><span>Transmit Data Register Empty</span></code></pre><p><span>이다.</span></p><p><span>즉:</span></p><pre><code><span>다음 byte를 DR에 쓸 수 있다</span></code></pre><p><span>는 뜻이다.</span></p><p><code><span>TXE</span></code><span>와 **전체 serial frame 전송 완료를 의미하는 </span><code><span>TC</span></code><span>**는 구분해야 한다.</span></p><p><span>이번 문자열 연속 송신에서는:</span></p><pre><code><span>TXE</span></code></pre><p><span>를 이용하면 다음 character를 연속해서 공급할 수 있다.</span></p><div><hr></div><h1><span>13. String Transmission</span></h1><pre><code><span>uart_write_string("ABC");</span></code></pre><p><span>memory:</span></p><pre><code><span>'A' 'B' 'C' '\0'
 ↑
 s</span></code></pre><p><span>첫 번째 loop:</span></p><pre><code><span>*s = 'A'
→ uart_write('A')
→ s++</span></code></pre><p><span>두 번째:</span></p><pre><code><span>*s = 'B'
→ uart_write('B')
→ s++</span></code></pre><p><span>세 번째:</span></p><pre><code><span>*s = 'C'
→ uart_write('C')
→ s++</span></code></pre><p><span>마지막:</span></p><pre><code><span>*s = '\0'</span></code></pre><p><span>이면:</span></p><pre><code><span>while (*s)</span></code></pre><p><span>조건이 false가 되어 종료된다.</span></p><div><hr></div><h1><span>14. Why No </span><code><span>printf()</span></code><span>?</span></h1><p><span>현재 bare-metal Make build는 표준 library 의존성을 최소화한다.</span></p><p><span>따라서 단순 출력에는:</span></p><pre><code><span>uart_write_string()</span></code></pre><p><span>을 직접 사용한다.</span></p><p><span>장점:</span></p><pre><code><span>작은 코드
명확한 실행 흐름
Library dependency 최소화
UART hardware 동작 직접 확인</span></code></pre><p><code><span>__io_putchar()</span></code><span>는 이후 newlib/newlib-nano가 연결된 환경에서 </span><code><span>printf()</span></code><span> redirection에 활용할 수 있도록 남겨둔 함수다.</span></p><div><hr></div><h1><span>15. TX Only in This Practice</span></h1><p><span>PD9까지 AF7로 설정하지만 현재 CR1에는:</span></p><pre><code><span>TE</span></code></pre><p><span>만 enable한다.</span></p><p><span>즉:</span></p><pre><code><span>Transmitter Enable
= YES

Receiver Enable
= NO</span></code></pre><p><span>이다.</span></p><p><span>따라서 현재 기능:</span></p><pre><code><span>Board
  ↓
 PC</span></code></pre><p><span>단방향이다.</span></p><p><span>RX까지 사용하려면 이후:</span></p><pre><code><span>CR1.RE
SR.RXNE
DR Read</span></code></pre><p><span>등이 추가로 필요하다.</span></p><div><hr></div><h1><span>16. Runtime Flow</span></h1><pre><code><span>main()
  │
  ├── led_init()
  │
  ├── uart_init()
  │
  └── while(1)
       │
       ├── uart_write_string()
       │      │
       │      ├── TXE wait
       │      ├── DR write
       │      ├── TXE wait
       │      ├── DR write
       │      └── ...
       │
       ├── LED toggle
       │
       ├── SysTick 1000 ms
       │
       └── Repeat</span></code></pre><div><hr></div><h1><span>17. Hardware Data Flow</span></h1><pre><code><span>CPU
 │
 │ write
 ▼
USART3-&gt;DR
 │
 ▼
USART3 Transmitter
 │
 ▼
PD8 / AF7
 │
 ▼
ST-LINK VCP
 │
 ▼
USB
 │
 ▼
PC Terminal</span></code></pre><div><hr></div><h1><span>18. Build Result</span></h1><p><span>기존 실습 결과:</span></p><pre><code><span>text = 1168 bytes
data = 0 bytes
bss  = 2560 bytes</span></code></pre><p><span>경고 없이 build되었고, 실제 NUCLEO-F439ZI에 download/run하여 </span><strong><span>VCP 115200-8-N-1에서 1초마다 문자열 출력과 LD1 toggle을 확인</span></strong><span>했다.</span></p><div><hr></div><h1><span>19. Verification</span></h1><h2><span>Build</span></h2><pre><code><span>make clean
make</span></code></pre><p><span>Expected:</span></p><pre><code><span>Build PASS

text = 1168
data = 0
bss  = 2560</span></code></pre><div><hr></div><h2><span>Debugger — GPIO</span></h2><p><span>확인:</span></p><pre><code><span>GPIOD-&gt;MODER
GPIOD-&gt;AFR<span>[1]</span></span></code></pre><p><span>Expected:</span></p><pre><code><span>PD8 MODER = 10
PD9 MODER = 10

PD8 AF = 7
PD9 AF = 7</span></code></pre><div><hr></div><h2><span>Debugger — USART</span></h2><p><span>확인:</span></p><pre><code><span>USART3-&gt;BRR
USART3-&gt;CR1
USART3-&gt;SR</span></code></pre><p><span>Expected:</span></p><pre><code><span>BRR ≈ 139

CR1.TE = 1
CR1.UE = 1</span></code></pre><p><span>TX 동작 중:</span></p><pre><code><span>SR.TXE</span></code></pre><p><span>변화를 확인할 수 있다.</span></p><div><hr></div><h2><span>PC Terminal</span></h2><p><span>Terminal configuration:</span></p><pre><code><span>Baud Rate : 115200
Data Bits : 8
Parity    : None
Stop Bits : 1
Flow Ctrl : None</span></code></pre><p><span>즉:</span></p><pre><code><span>115200-8-N-1</span></code></pre><p><span>Expected output:</span></p><pre><code><span>Hello from NUCLEO-F439ZI! (USART3, 115200bps)
Hello from NUCLEO-F439ZI! (USART3, 115200bps)
Hello from NUCLEO-F439ZI! (USART3, 115200bps)
...</span></code></pre><p><span>약 1초 간격으로 출력된다.</span></p><div><hr></div><h1><span>20. If Nothing Appears</span></h1><p><span>가장 먼저 확인할 부분:</span></p><pre><code><span>Board
→ F439ZI 맞는가?

USART
→ USART3인가?

TX
→ PD8인가?

AF
→ AF7인가?

AFR
→ AFR<span>[1]</span>인가?

Clock
→ APB1 USART3EN bit18인가?

Baud
→ 115200인가?

Terminal
→ 올바른 ST-LINK COM Port인가?</span></code></pre><p><span>특히 원서의:</span></p><pre><code><span>USART2 / PA2</span></code></pre><p><span>를 그대로 사용하면 F439ZI VCP에서는 출력이 보이지 않는 것이 핵심 porting issue다.</span></p><div><hr></div><h1><span>21. Screenshots to Add</span></h1><pre><code><span>images/ch10_build.png
images/ch10_gpio_af.png
images/ch10_usart_registers.png
images/ch10_terminal.png
images/ch10_board_led.gif</span></code></pre><p><span>가장 중요한 증거:</span></p><pre><code><span>USART3 Register
+
115200 Terminal Output
+
LD1 Toggle</span></code></pre><div><hr></div><h1><span>22. Key Points</span></h1><pre><code><span>GPIOD Clock
    ↓
PD8 / PD9 AF Mode
    ↓
AF7
    ↓
USART3 Clock
    ↓
BRR = 139
    ↓
TE + UE
    ↓
TXE Polling
    ↓
DR Write
    ↓
PD8
    ↓
PC</span></code></pre><ul><li><p><span>NUCLEO-F439ZI의 ST-LINK VCP는 USART3를 사용한다.</span></p></li><li><p><span>USART3 TX는 PD8, RX는 PD9다.</span></p></li><li><p><span>PD8/PD9는 AF7로 설정한다.</span></p></li><li><p><span>Pin 8~15는 </span><code><span>AFR<span>[1]</span></span></code><span>을 사용한다.</span></p></li><li><p><span>USART3는 APB1 peripheral이다.</span></p></li><li><p><span>이번 project clock은 16MHz다.</span></p></li><li><p><span>115200bps에서 BRR은 약 139다.</span></p></li><li><p><code><span>CR1.TE</span></code><span>는 transmitter를 enable한다.</span></p></li><li><p><code><span>CR1.UE</span></code><span>는 USART peripheral 자체를 enable한다.</span></p></li><li><p><code><span>SR.TXE</span></code><span>는 다음 data를 </span><code><span>DR</span></code><span>에 쓸 수 있음을 나타낸다.</span></p></li><li><p><span>문자열은 한 character씩 TXE를 polling하며 전송한다.</span></p></li><li><p><span>이번 실습은 </span><strong><span>TX-only communication</span></strong><span>이다.</span></p></li><li><p><span>실제 board에서 VCP 115200-8-N-1 출력까지 검증했다.</span></p></li></ul></body></html><!--EndFragment-->
</body>
</html>