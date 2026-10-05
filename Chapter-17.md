<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>17. Direct Memory Access (DMA)</span></h1><h2><span>Goal</span></h2><p><span>CPU가 직접 </span><code><span>for</span></code><span>문으로 데이터를 복사하지 않고, </span><strong><span>DMA2 Stream0 hardware</span></strong><span>가 source array를 destination array로 복사하도록 구성한다.</span></p><pre><code><span>sensor_data_arr
{892, 731, 1234, 90, 23}
        │
        │ DMA2 Stream0
        ▼
temp_data_arr
{892, 731, 1234, 90, 23}</span></code></pre><p><span>전송 완료 후:</span></p><pre><code><span>DMA Transfer Complete
        ↓
TCIF0 = 1
        ↓
DMA2_Stream0_IRQHandler()
        ↓
g_transfer_cmplt = 1
        ↓
UART 결과 출력</span></code></pre><p><span>이번 실습:</span></p><pre><code><span>DMA       : DMA2
Stream    : Stream0
Mode      : Memory-to-Memory
Data Size : 16-bit
Source    : sensor_data_arr[]
Dest      : temp_data_arr[]
Length    : 5
Interrupt : Transfer Complete / Transfer Error</span></code></pre><div><hr></div><h1><span>1. Why DMA?</span></h1><p><span>CPU가 직접 배열을 복사한다면:</span></p><pre><code><span>for (int i = 0; i &lt; BUFFER_SIZE; i++)
{
    temp_data_arr<span>[i]</span> = sensor_data_arr<span>[i]</span>;
}</span></code></pre><p><span>동작은:</span></p><pre><code><span>CPU
 ↓
Read Source
 ↓
Write Destination
 ↓
Read Source
 ↓
Write Destination
 ↓
...</span></code></pre><p><span>즉 데이터 이동을 CPU가 직접 수행한다.</span></p><p><span>DMA를 사용하면:</span></p><pre><code><span>CPU
 ↓
DMA 설정
 ↓
Start
 ↓

DMA Hardware
 ├── Read Source
 ├── Write Destination
 ├── Read Source
 ├── Write Destination
 └── ...

CPU
→ 다른 작업 가능</span></code></pre><p><span>이 된다.</span></p><div><hr></div><h1><span>2. DMA Architecture</span></h1><p><span>STM32F439ZI에는 DMA controller가 존재하고 각 controller는 여러 </span><strong><span>Stream</span></strong><span>을 가진다.</span></p><p><span>이번 실습:</span></p><pre><code><span>DMA2
 └── Stream0</span></code></pre><p><span>를 사용한다.</span></p><p><span>DMA transfer의 기본 요소:</span></p><pre><code><span>Source Address
Destination Address
Data Count
Data Width
Transfer Direction
Address Increment
Interrupt</span></code></pre><p><span>이 설정되면 hardware가 데이터를 직접 이동한다.</span></p><div><hr></div><h1><span>3. Important Registers</span></h1><p><span>이번 코드에서 핵심:</span></p><pre><code><span>DMA2_Stream0-&gt;CR
DMA2_Stream0-&gt;NDTR
DMA2_Stream0-&gt;PAR
DMA2_Stream0-&gt;M0AR
DMA2_Stream0-&gt;FCR

DMA2-&gt;LISR
DMA2-&gt;LIFCR</span></code></pre><p><span>역할:</span></p>
Register | 역할
-- | --
CR | Direction, size, increment, interrupt, enable
NDTR | 전송할 data 개수
PAR | Source address
M0AR | Destination address
FCR | FIFO configuration
LISR | Stream0 interrupt status
LIFCR | Stream0 interrupt flag clear

<div><hr></div><h1><span>4. Practice Code</span></h1><p><span>Project:</span></p><pre><code><span>Inc/
├── dma.h
└── uart.h

Src/
├── dma.c
├── uart.c
└── main.c</span></code></pre><div><hr></div><h1><span>5. </span><code><span>dma.h</span></code></h1><pre><code><span>#ifndef DMA_H__
#define DMA_H__

#include &lt;stdint.h&gt;
#include "stm32f4xx.h"

/*
 * Configure DMA2 Stream0 for:
 *
 *     Memory → Memory
 *
 * transfer.
 *
 * Data width:
 *
 *     16-bit
 *
 * Source / destination address:
 *
 *     automatically incremented.
 */
void dma2_mem2mem_config(void);


/*
 * Start one DMA transfer.
 *
 * src_buff:
 *     source address
 *
 * dest_buff:
 *     destination address
 *
 * len:
 *     number of 16-bit data items
 */
void dma_transfer_start(
    uint32_t src_buff,
    uint32_t dest_buff,
    uint32_t len
);

#endif</span></code></pre><div><hr></div><h1><span>6. </span><code><span>dma.c</span></code></h1><pre><code><span>#include "dma.h"

/*
 * ============================================================
 * DMA Register Definitions
 * ============================================================
 */

/*
 * RCC AHB1ENR:
 *
 * Enable DMA2 peripheral clock.
 */
#define DMA2EN          RCC_AHB1ENR_DMA2EN


/*
 * DMA Stream Control Register EN bit.
 *
 * EN = 1
 * → Stream active
 *
 * EN = 0
 * → Stream disabled
 */
#define DMA_SCR_EN      DMA_SxCR_EN


/*
 * Memory Increment Mode.
 *
 * After each transfer:
 *
 * destination address += data size
 */
#define DMA_SCR_MINC    DMA_SxCR_MINC


/*
 * Peripheral Increment Mode.
 *
 * In memory-to-memory mode,
 * PAR is used as the source address.
 *
 * Therefore PINC causes the source address
 * to increase after every transfer.
 */
#define DMA_SCR_PINC    DMA_SxCR_PINC


/*
 * Transfer Complete Interrupt Enable.
 */
#define DMA_SCR_TCIE    DMA_SxCR_TCIE


/*
 * Transfer Error Interrupt Enable.
 */
#define DMA_SCR_TEIE    DMA_SxCR_TEIE


/*
 * Disable Direct Mode.
 *
 * DMDIS = 1
 *
 * → FIFO mode enabled.
 */
#define DMA_SFCR_DMDIS  DMA_SxFCR_DMDIS


/*
 * Stream0 Transfer Complete flag.
 */
#define LISR_TCIF0      DMA_LISR_TCIF0


/*
 * Stream0 Transfer Error flag.
 */
#define LISR_TEIF0      DMA_LISR_TEIF0


/*
 * Clear Stream0 Transfer Complete flag.
 */
#define LIFCR_CTCIF0    DMA_LIFCR_CTCIF0


/*
 * Clear Stream0 Transfer Error flag.
 */
#define LIFCR_CTEIF0    DMA_LIFCR_CTEIF0


/*
 * ============================================================
 * DMA2 Stream0 Configuration
 * ============================================================
 */

void dma2_mem2mem_config(void)
{
    /*
     * --------------------------------------------------------
     * Step 1. Enable DMA2 Clock
     * --------------------------------------------------------
     *
     * DMA2 registers cannot be used until
     * the AHB1 peripheral clock is enabled.
     */
    RCC-&gt;AHB1ENR |= DMA2EN;


    /*
     * --------------------------------------------------------
     * Step 2. Disable Stream Before Configuration
     * --------------------------------------------------------
     *
     * DMA configuration fields must not be modified
     * while the stream is enabled.
     *
     * Writing CR = 0 requests Stream0 disable.
     */
    DMA2_Stream0-&gt;CR = 0U;


    /*
     * IMPORTANT:
     *
     * Hardware may need a short time to actually
     * complete the disable operation.
     *
     * Therefore wait until EN really becomes 0.
     */
    while ((DMA2_Stream0-&gt;CR &amp; DMA_SCR_EN) != 0U)
    {
    }


    /*
     * --------------------------------------------------------
     * Step 3. Memory Data Size = 16-bit
     * --------------------------------------------------------
     *
     * MSIZE<span>[1:0]</span>:
     *
     *     00 → 8-bit
     *     01 → 16-bit
     *     10 → 32-bit
     *
     * Set:
     *
     *     bit13 = 1
     *     bit14 = 0
     *
     * → 16-bit
     */
    DMA2_Stream0-&gt;CR |=  (1U &lt;&lt; 13);
    DMA2_Stream0-&gt;CR &amp;= ~(1U &lt;&lt; 14);


    /*
     * --------------------------------------------------------
     * Step 4. Source Data Size = 16-bit
     * --------------------------------------------------------
     *
     * PSIZE<span>[1:0]</span>:
     *
     * In memory-to-memory mode PAR is used
     * for the source address.
     *
     *     01 → 16-bit
     */
    DMA2_Stream0-&gt;CR |=  (1U &lt;&lt; 11);
    DMA2_Stream0-&gt;CR &amp;= ~(1U &lt;&lt; 12);


    /*
     * --------------------------------------------------------
     * Step 5. Destination Address Increment
     * --------------------------------------------------------
     *
     * MINC = 1
     *
     * Destination:
     *
     * temp_data_arr<span>[0]</span>
     *        ↓
     * temp_data_arr<span>[1]</span>
     *        ↓
     * temp_data_arr<span>[2]</span>
     *        ↓
     * ...
     */
    DMA2_Stream0-&gt;CR |= DMA_SCR_MINC;


    /*
     * --------------------------------------------------------
     * Step 6. Source Address Increment
     * --------------------------------------------------------
     *
     * PINC = 1
     *
     * Source:
     *
     * sensor_data_arr<span>[0]</span>
     *        ↓
     * sensor_data_arr<span>[1]</span>
     *        ↓
     * sensor_data_arr<span>[2]</span>
     *        ↓
     * ...
     */
    DMA2_Stream0-&gt;CR |= DMA_SCR_PINC;


    /*
     * --------------------------------------------------------
     * Step 7. Select Memory-to-Memory Direction
     * --------------------------------------------------------
     *
     * DIR<span>[1:0]</span>:
     *
     *     00 → Peripheral-to-Memory
     *     01 → Memory-to-Peripheral
     *     10 → Memory-to-Memory
     *
     * Therefore:
     *
     *     bit6 = 0
     *     bit7 = 1
     */
    DMA2_Stream0-&gt;CR &amp;= ~(1U &lt;&lt; 6);
    DMA2_Stream0-&gt;CR |=  (1U &lt;&lt; 7);


    /*
     * --------------------------------------------------------
     * Step 8. Enable Transfer Complete Interrupt
     * --------------------------------------------------------
     *
     * When NDTR reaches zero after successful
     * transfer:
     *
     *     TCIF0 = 1
     *
     * and an interrupt is generated.
     */
    DMA2_Stream0-&gt;CR |= DMA_SCR_TCIE;


    /*
     * --------------------------------------------------------
     * Step 9. Enable Transfer Error Interrupt
     * --------------------------------------------------------
     *
     * If a transfer error occurs:
     *
     *     TEIF0 = 1
     */
    DMA2_Stream0-&gt;CR |= DMA_SCR_TEIE;


    /*
     * --------------------------------------------------------
     * Step 10. Enable FIFO Mode
     * --------------------------------------------------------
     *
     * DMDIS = 1
     *
     * Direct Mode Disabled
     * → FIFO Mode Enabled
     */
    DMA2_Stream0-&gt;FCR |= DMA_SFCR_DMDIS;


    /*
     * --------------------------------------------------------
     * Step 11. FIFO Threshold = Full
     * --------------------------------------------------------
     *
     * FTH<span>[1:0]</span> = 11
     *
     * FIFO threshold:
     *
     *     Full
     */
    DMA2_Stream0-&gt;FCR |= (1U &lt;&lt; 0);
    DMA2_Stream0-&gt;FCR |= (1U &lt;&lt; 1);


    /*
     * --------------------------------------------------------
     * Step 12. Enable Stream0 IRQ in NVIC
     * --------------------------------------------------------
     *
     * DMA transfer completion/error can now
     * generate a Cortex-M interrupt.
     */
    NVIC_EnableIRQ(DMA2_Stream0_IRQn);
}</span></code></pre><div><hr></div><h1><span>7. </span><code><span>dma_transfer_start()</span></code></h1><pre><code><span>void dma_transfer_start(
    uint32_t src_buff,
    uint32_t dest_buff,
    uint32_t len
)
{
    /*
     * --------------------------------------------------------
     * Step 1. Set Source Address
     * --------------------------------------------------------
     *
     * In this Mem-to-Mem configuration:
     *
     * PAR
     *
     * is used as the SOURCE address.
     *
     * Example:
     *
     *     &amp;sensor_data_arr<span>[0]</span>
     */
    DMA2_Stream0-&gt;PAR = src_buff;


    /*
     * --------------------------------------------------------
     * Step 2. Set Destination Address
     * --------------------------------------------------------
     *
     * M0AR:
     *
     *     Memory 0 Address Register
     *
     * points to the destination buffer.
     *
     * Example:
     *
     *     &amp;temp_data_arr<span>[0]</span>
     */
    DMA2_Stream0-&gt;M0AR = dest_buff;


    /*
     * --------------------------------------------------------
     * Step 3. Set Number of Data Items
     * --------------------------------------------------------
     *
     * NDTR:
     *
     *     Number of Data To Transfer
     *
     * BUFFER_SIZE = 5
     *
     * Because data width is 16-bit:
     *
     * this means:
     *
     *     5 × 16-bit values
     */
    DMA2_Stream0-&gt;NDTR = len;


    /*
     * --------------------------------------------------------
     * Step 4. Enable DMA Stream
     * --------------------------------------------------------
     *
     * EN = 1
     *
     * As soon as the stream is enabled,
     * DMA hardware begins the transfer.
     */
    DMA2_Stream0-&gt;CR |= DMA_SCR_EN;
}</span></code></pre><div><hr></div><h1><span>8. Source / Destination Arrays</span></h1><pre><code><span>#define BUFFER_SIZE  5U

/*
 * Source buffer.
 *
 * Stored in initialized data memory.
 */
uint16_t sensor_data_arr<span>[BUFFER_SIZE]</span> =
{
    892,
    731,
    1234,
    90,
    23
};


/*
 * Destination buffer.
 *
 * DMA will fill this array.
 *
 * CPU does NOT execute:
 *
 *     temp_data_arr<span>[i]</span> = sensor_data_arr<span>[i]</span>;
 */
uint16_t temp_data_arr<span>[BUFFER_SIZE]</span>;


/*
 * Set by DMA ISR.
 *
 * main() waits for this flag.
 *
 * volatile is mandatory because:
 *
 *     main() reads it
 *     ISR writes it
 */
volatile uint8_t g_transfer_cmplt = 0U;</span></code></pre><div><hr></div><h1><span>9. </span><code><span>main.c</span></code></h1><pre><code><span>#include &lt;stdint.h&gt;

#include "dma.h"
#include "uart.h"

#define BUFFER_SIZE  5U


/*
 * ============================================================
 * Source Buffer
 * ============================================================
 */
uint16_t sensor_data_arr<span>[BUFFER_SIZE]</span> =
{
    892,
    731,
    1234,
    90,
    23
};


/*
 * ============================================================
 * Destination Buffer
 * ============================================================
 *
 * Before DMA:
 *
 *     not yet copied
 *
 * After DMA:
 *
 *     {892, 731, 1234, 90, 23}
 */
uint16_t temp_data_arr<span>[BUFFER_SIZE]</span>;


/*
 * ============================================================
 * DMA Completion Flag
 * ============================================================
 *
 * ISR:
 *     writes this variable.
 *
 * main:
 *     reads this variable.
 */
volatile uint8_t g_transfer_cmplt = 0U;


/*
 * Existing practice used uart_print_uint16()
 * for decimal output.
 *
 * If this helper is already present in uart.c,
 * use the project version directly.
 */
void uart_print_uint16(uint16_t value);


int main(void)
{
    /*
     * --------------------------------------------------------
     * Step 1. Initialize Completion Flag
     * --------------------------------------------------------
     */
    g_transfer_cmplt = 0U;


    /*
     * --------------------------------------------------------
     * Step 2. Initialize USART3
     * --------------------------------------------------------
     *
     * DMA copy result will be printed through UART.
     */
    uart_init();


    /*
     * --------------------------------------------------------
     * Step 3. Configure DMA2 Stream0
     * --------------------------------------------------------
     *
     * Configuration:
     *
     *     Memory-to-Memory
     *     Source increment
     *     Destination increment
     *     16-bit → 16-bit
     *     TC interrupt
     *     TE interrupt
     */
    dma2_mem2mem_config();


    /*
     * --------------------------------------------------------
     * Step 4. Start DMA Transfer
     * --------------------------------------------------------
     *
     * Source:
     *
     *     sensor_data_arr
     *
     * Destination:
     *
     *     temp_data_arr
     *
     * Length:
     *
     *     5
     */
    dma_transfer_start(
        (uint32_t)sensor_data_arr,
        (uint32_t)temp_data_arr,
        BUFFER_SIZE
    );


    /*
     * --------------------------------------------------------
     * Step 5. Wait for DMA Completion
     * --------------------------------------------------------
     *
     * DMA hardware is transferring the data.
     *
     * When transfer completes:
     *
     *     DMA2_Stream0_IRQHandler()
     *
     * sets:
     *
     *     g_transfer_cmplt = 1
     *
     * NOTE:
     *
     * This busy-wait is used only to make this
     * educational test simple.
     *
     * In a real application the CPU could perform
     * other work while DMA is running.
     */
    while (g_transfer_cmplt == 0U)
    {
    }


    /*
     * --------------------------------------------------------
     * Step 6. Print Destination Buffer
     * --------------------------------------------------------
     *
     * If DMA worked correctly:
     *
     * temp_data_arr[]
     *
     * must exactly match:
     *
     * sensor_data_arr[]
     */
    for (uint32_t i = 0U;
         i &lt; BUFFER_SIZE;
         i++)
    {
        uart_write_string("Temp buffer<span>[");

        uart_print_uint16((uint16_t)i);

        uart_write_string("]</span>: ");

        uart_print_uint16(temp_data_arr<span>[i]</span>);

        uart_write_string("\r\n");
    }


    /*
     * Clear software completion flag after verification.
     */
    g_transfer_cmplt = 0U;


    /*
     * Test complete.
     */
    while (1)
    {
    }
}</span></code></pre><div><hr></div><h1><span>10. DMA Interrupt Handler</span></h1><pre><code><span>void DMA2_Stream0_IRQHandler(void)
{
    /*
     * ========================================================
     * Transfer Complete
     * ========================================================
     */
    if ((DMA2-&gt;LISR &amp; LISR_TCIF0) != 0U)
    {
        /*
         * Tell main():
         *
         *     DMA transfer completed successfully.
         */
        g_transfer_cmplt = 1U;


        /*
         * Clear Transfer Complete Flag.
         *
         * DMA interrupt clear registers use:
         *
         *     Write 1 to Clear
         *
         * Direct assignment is preferable for W1C
         * style registers when clearing a specific flag.
         */
        DMA2-&gt;LIFCR = LIFCR_CTCIF0;
    }


    /*
     * ========================================================
     * Transfer Error
     * ========================================================
     */
    if ((DMA2-&gt;LISR &amp; LISR_TEIF0) != 0U)
    {
        /*
         * Transfer Error occurred.
         *
         * This basic exercise only clears the flag.
         *
         * A real system could additionally:
         *
         *     set error flag
         *     retry transfer
         *     log the failure
         */
        DMA2-&gt;LIFCR = LIFCR_CTEIF0;
    }
}</span></code></pre><div><hr></div><h1><span>11. Why Direct Assignment for </span><code><span>LIFCR</span></code><span>?</span></h1><p><span>원본 실습 기록은:</span></p><pre><code><span>DMA2-&gt;LIFCR |= LIFCR_CTCIF0;
DMA2-&gt;LIFCR |= LIFCR_CTEIF0;</span></code></pre><p><span>형태였다.</span></p><p><span>하지만 interrupt clear register는 특정 bit에 </span><code><span>1</span></code><span>을 써서 flag를 clear하는 구조다.</span></p><p><span>그래서 Wiki 최종본에서는:</span></p><pre><code><span>DMA2-&gt;LIFCR = LIFCR_CTCIF0;</span></code></pre><p><span>처럼 </span><strong><span>clear하려는 bit만 직접 write</span></strong><span>하는 형태로 정리했다.</span></p><p><span>Ch14의:</span></p><pre><code><span>EXTI-&gt;PR = LINE13;</span></code></pre><p><span>과 같은 W1C register handling 원칙이다.</span></p><div><hr></div><h1><span>12. DMA Transfer Flow</span></h1><p><span>초기 상태:</span></p><pre><code><span>sensor_data_arr

<span>[0]</span> 892
<span>[1]</span> 731
<span>[2]</span> 1234
<span>[3]</span> 90
<span>[4]</span> 23</span></code></pre><p><span>DMA registers:</span></p><pre><code><span>PAR
 ↓
sensor_data_arr<span>[0]</span>

M0AR
 ↓
temp_data_arr<span>[0]</span>

NDTR
 ↓
5</span></code></pre><p><span>Transfer 시작:</span></p><pre><code><span>DMA Stream EN = 1
        ↓</span></code></pre><p><span>첫 번째 data:</span></p><pre><code><span>Read 892
from Source

      ↓

Write 892
to Destination

      ↓

PINC
Source Address + 2 bytes

MINC
Destination Address + 2 bytes

NDTR
5 → 4</span></code></pre><p><span>다음:</span></p><pre><code><span>731
 ↓
1234
 ↓
90
 ↓
23</span></code></pre><p><span>마지막:</span></p><pre><code><span>NDTR
1 → 0
 ↓
Transfer Complete
 ↓
TCIF0 = 1</span></code></pre><div><hr></div><h1><span>13. Why </span><code><span>PINC</span></code><span> and </span><code><span>MINC</span></code><span>?</span></h1><p><span>만약 increment를 사용하지 않는다면:</span></p><pre><code><span>Source Address
always same

Destination Address
always same</span></code></pre><p><span>가 된다.</span></p><p><span>그러면 여러 array element를 순서대로 복사할 수 없다.</span></p><p><span>이번 설정:</span></p><pre><code><span>DMA2_Stream0-&gt;CR |= DMA_SCR_PINC;
DMA2_Stream0-&gt;CR |= DMA_SCR_MINC;</span></code></pre><p><span>때문에:</span></p><pre><code><span>16-bit transfer
=
2 bytes</span></code></pre><p><span>씩 address가 이동한다.</span></p><pre><code><span>Source:

&amp;arr<span>[0]</span>
  ↓ +2
&amp;arr<span>[1]</span>
  ↓ +2
&amp;arr<span>[2]</span></span></code></pre><p><span>Destination도 동일하다.</span></p><div><hr></div><h1><span>14. Why 16-bit Size?</span></h1><p><span>배열 type:</span></p><pre><code><span>uint16_t</span></code></pre><p><span>이다.</span></p><p><span>즉 element 하나:</span></p><pre><code><span>16 bits
=
2 bytes</span></code></pre><p><span>따라서 DMA:</span></p><pre><code><span>PSIZE = 16-bit
MSIZE = 16-bit</span></code></pre><p><span>로 맞춘다.</span></p><pre><code><span>Source Element
16-bit

→ DMA

Destination Element
16-bit</span></code></pre><p><span>data width가 source variable type과 맞아야 한다.</span></p><div><hr></div><h1><span>15. What Does </span><code><span>NDTR = 5</span></code><span> Mean?</span></h1><p><span>중요:</span></p><pre><code><span>DMA2_Stream0-&gt;NDTR = 5;</span></code></pre><p><span>는:</span></p><pre><code><span>5 bytes</span></code></pre><p><span>라는 뜻이 아니다.</span></p><p><span>현재 transfer width가:</span></p><pre><code><span>16-bit</span></code></pre><p><span>이므로:</span></p><pre><code><span>5 data items
×
2 bytes
=
10 bytes</span></code></pre><p><span>를 전송한다.</span></p><p><span>즉:</span></p><pre><code><span>NDTR
=
Number of Transfer Items</span></code></pre><p><span>이다.</span></p><div><hr></div><h1><span>16. Why Disable the Stream First?</span></h1><p><span>DMA stream이 active 상태일 때는 여러 configuration field를 수정할 수 없다.</span></p><p><span>그래서:</span></p><pre><code><span>DMA2_Stream0-&gt;CR = 0U;

while (DMA2_Stream0-&gt;CR &amp; DMA_SCR_EN)
{
}</span></code></pre><p><span>을 수행한다.</span></p><p><span>흐름:</span></p><pre><code><span>Request Disable
      ↓
Hardware finishing current operation
      ↓
EN still 1
      ↓
Wait
      ↓
EN = 0
      ↓
Now configuration can change</span></code></pre><p><span>Ch15 RTC의 ready flag, Ch16 IWDG의 PVU/RVU와 같은 pattern이다.</span></p><pre><code><span>Write Hardware Control
        ↓
Wait Until Hardware Confirms
        ↓
Continue</span></code></pre><div><hr></div><h1><span>17. Why </span><code><span>volatile g_transfer_cmplt</span></code><span>?</span></h1><pre><code><span>volatile uint8_t g_transfer_cmplt;</span></code></pre><p><span>main:</span></p><pre><code><span>while (!g_transfer_cmplt)
{
}</span></code></pre><p><span>ISR:</span></p><pre><code><span>g_transfer_cmplt = 1U;</span></code></pre><p><span>즉:</span></p><pre><code><span>main context
↕
shared variable
↕
interrupt context</span></code></pre><p><span>구조다.</span></p><p><code><span>volatile</span></code><span>이 없다면 compiler는 main만 보고:</span></p><pre><code><span>이 loop 안에서
g_transfer_cmplt를 바꾸는 코드가 없는데?</span></code></pre><p><span>라고 판단해 memory를 반복해서 읽지 않는 최적화를 할 가능성이 있다.</span></p><p><code><span>volatile</span></code><span>은:</span></p><pre><code><span>이 변수는 CPU 실행 흐름 밖의 원인에 의해
언제든 변경될 수 있다</span></code></pre><p><span>고 compiler에게 알려준다.</span></p><div><hr></div><h1><span>18. Isn't Waiting for DMA Wasteful?</span></h1><p><span>현재:</span></p><pre><code><span>while (!g_transfer_cmplt)
{
}</span></code></pre><p><span>로 기다린다.</span></p><p><span>그러면:</span></p><blockquote><p><span>DMA를 써놓고 CPU가 기다리는데 무슨 의미가 있지?</span></p></blockquote><p><span>라는 의문이 생길 수 있다.</span></p><p><span>맞다.</span></p><p><span>이 코드는 </span><strong><span>DMA 동작 검증용 단순 실습</span></strong><span>이다.</span></p><p><span>실제 활용:</span></p><pre><code><span>dma_transfer_start(...);

while (1)
{
    /*
     * 다른 sensor 처리
     * communication
     * control algorithm
     * state machine
     */

    if (g_transfer_cmplt)
    {
        /*
         * DMA result processing
         */
    }
}</span></code></pre><p><span>형태가 더 적절하다.</span></p><p><span>핵심은 DMA가:</span></p><pre><code><span>CPU instruction 없이
data transfer 자체를 수행</span></code></pre><p><span>할 수 있다는 것이다.</span></p><div><hr></div><h1><span>19. DMA Interrupt Flow</span></h1><pre><code><span>DMA Transfer
    ↓
NDTR reaches 0
    ↓
TCIF0 = 1
    ↓
DMA2_Stream0_IRQn
    ↓
NVIC
    ↓
DMA2_Stream0_IRQHandler()
    ↓
g_transfer_cmplt = 1
    ↓
TCIF0 Clear
    ↓
Return</span></code></pre><div><hr></div><h1><span>20. TC vs TE</span></h1><p><span>ISR에는 </span><code><span>if</span></code><span>가 두 개 있다.</span></p><pre><code><span>if (TCIF0)
{
}

if (TEIF0)
{
}</span></code></pre><h3><span>TCIF0</span></h3><pre><code><span>Transfer Complete</span></code></pre><p><span>정상 종료.</span></p><h3><span>TEIF0</span></h3><pre><code><span>Transfer Error</span></code></pre><p><span>전송 중 error 발생.</span></p><p><span>둘은 의미가 다르기 때문에 독립적으로 검사한다.</span></p><div><hr></div><h1><span>21. Actual Data Verification</span></h1><p><span>Source:</span></p><pre><code><span>sensor_data_arr

<span>[0]</span> = 892
<span>[1]</span> = 731
<span>[2]</span> = 1234
<span>[3]</span> = 90
<span>[4]</span> = 23</span></code></pre><p><span>실제 UART 출력:</span></p><pre><code><span>Temp buffer<span>[0]</span>: 892
Temp buffer<span>[1]</span>: 731
Temp buffer<span>[2]</span>: 1234
Temp buffer<span>[3]</span>: 90
Temp buffer<span>[4]</span>: 23</span></code></pre><p><span>즉:</span></p><pre><code><span>Source
=
Destination</span></code></pre><p><span>를 실제 board에서 확인했다.</span></p><p><span>따라서:</span></p><pre><code><span>DMA Memory-to-Memory Transfer
PASS</span></code></pre><p><span>이다.</span></p><div><hr></div><h1><span>22. Memory View Verification</span></h1><p><span>Debugger를 사용한다면 DMA 전:</span></p><pre><code><span>sensor_data_arr

892
731
1234
90
23</span></code></pre><pre><code><span>temp_data_arr

0
0
0
0
0</span></code></pre><p><span>를 확인한다.</span></p><p><span>DMA 후:</span></p><pre><code><span>temp_data_arr

892
731
1234
90
23</span></code></pre><p><span>으로 바뀌는 것을 확인할 수 있다.</span></p><p><span>이 경우 CPU code에는:</span></p><pre><code><span>temp_data_arr<span>[i]</span> = sensor_data_arr<span>[i]</span>;</span></code></pre><p><span>가 한 줄도 없다는 것이 핵심이다.</span></p><div><hr></div><h1><span>23. ADC DMA Extension</span></h1><p><span>이번 chapter에서는 구현하지 않았지만 ADC와 DMA를 연결하면:</span></p><pre><code><span>Analog Input
     ↓
ADC
     ↓
ADC-&gt;DR
     ↓
DMA
     ↓
Buffer[]</span></code></pre><p><span>구조가 된다.</span></p><p><span>CPU가 매 conversion마다:</span></p><pre><code><span>adc_read();</span></code></pre><p><span>하지 않아도 된다.</span></p><p><span>보통 continuous ADC acquisition에서는:</span></p><pre><code><span>Peripheral-to-Memory
+
Circular Mode</span></code></pre><p><span>를 많이 사용한다.</span></p><p><span>개념:</span></p><pre><code><span>ADC Sample
 ↓
Buffer<span>[0]</span>

ADC Sample
 ↓
Buffer<span>[1]</span>

...

Buffer End
 ↓
Back to Buffer<span>[0]</span></span></code></pre><div><hr></div><h1><span>24. UART DMA Extension</span></h1><p><span>UART TX:</span></p><pre><code><span>Memory Buffer
     ↓
DMA
     ↓
USART-&gt;DR
     ↓
TX</span></code></pre><p><span>방향:</span></p><pre><code><span>Memory-to-Peripheral</span></code></pre><p><span>UART RX:</span></p><pre><code><span>USART-&gt;DR
     ↓
DMA
     ↓
Memory Buffer</span></code></pre><p><span>방향:</span></p><pre><code><span>Peripheral-to-Memory</span></code></pre><p><span>UART peripheral 자체에서도 DMA request를 enable해야 한다.</span></p><p><span>예:</span></p><pre><code><span>USART CR3
DMAT / DMAR</span></code></pre><p><span>이번 chapter에서는 개념만 다루고 실제 구현은 하지 않았다.</span></p><div><hr></div><h1><span>25. Build Result</span></h1><p><span>실제 실습:</span></p><pre><code><span>Build    : PASS
Download : PASS
Run      : PASS
DMA Copy : PASS</span></code></pre><p><span>Program size:</span></p><pre><code><span>text = 1640 bytes
data = 12 bytes
bss  = 2572 bytes</span></code></pre><div><hr></div><h1><span>26. Why </span><code><span>.data = 12</span></code><span>?</span></h1><p><span>이번에는 초기값이 존재하는 global array:</span></p><pre><code><span>uint16_t sensor_data_arr<span>[5]</span> =
{
    892,
    731,
    1234,
    90,
    23
};</span></code></pre><p><span>가 있다.</span></p><p><span>크기:</span></p><pre><code><span>5
×
2 bytes
=
10 bytes</span></code></pre><p><span>추가 초기화 data 및 alignment의 영향까지 포함되어 실습 build에서는:</span></p><pre><code><span>.data = 12 bytes</span></code></pre><p><span>가 기록됐다.</span></p><p><span>반면:</span></p><pre><code><span>uint16_t temp_data_arr<span>[5]</span>;</span></code></pre><p><span>처럼 초기값이 없는 global variable은 </span><code><span>.bss</span></code><span> 영역에 배치된다.</span></p><div><hr></div><h1><span>27. Verification</span></h1><h2><span>Build</span></h2><pre><code><span>make clean
make</span></code></pre><p><span>Expected:</span></p><pre><code><span>text = 1640
data = 12
bss  = 2572</span></code></pre><div><hr></div><h2><span>DMA Configuration</span></h2><p><span>Debugger:</span></p><pre><code><span>DMA2_Stream0-&gt;CR
DMA2_Stream0-&gt;FCR</span></code></pre><p><span>확인:</span></p><pre><code><span>DIR   = Memory-to-Memory
PINC  = 1
MINC  = 1

PSIZE = 16-bit
MSIZE = 16-bit

TCIE  = 1
TEIE  = 1</span></code></pre><div><hr></div><h2><span>Addresses</span></h2><p><span>확인:</span></p><pre><code><span>DMA2_Stream0-&gt;PAR</span></code></pre><p><span>→ </span><code><span>sensor_data_arr</span></code><span> 주소와 일치.</span></p><pre><code><span>DMA2_Stream0-&gt;M0AR</span></code></pre><p><span>→ </span><code><span>temp_data_arr</span></code><span> 주소와 일치.</span></p><div><hr></div><h2><span>NDTR</span></h2><p><span>전송 전:</span></p><pre><code><span>NDTR = 5</span></code></pre><p><span>전송 중:</span></p><pre><code><span>5
↓
4
↓
3
↓
2
↓
1
↓
0</span></code></pre><p><span>전송 완료:</span></p><pre><code><span>NDTR = 0</span></code></pre><div><hr></div><h2><span>Interrupt</span></h2><p><span>Breakpoint:</span></p><pre><code><span>void DMA2_Stream0_IRQHandler(void)</span></code></pre><p><span>전송 완료 시 ISR에 진입하는지 확인한다.</span></p><p><span>Watch:</span></p><pre><code><span>DMA2-&gt;LISR
g_transfer_cmplt</span></code></pre><p><span>Expected:</span></p><pre><code><span>TCIF0
0 → 1

g_transfer_cmplt
0 → 1</span></code></pre><div><hr></div><h2><span>Destination Buffer</span></h2><p><span>Expected:</span></p><pre><code><span>temp_data_arr<span>[0]</span> = 892
temp_data_arr<span>[1]</span> = 731
temp_data_arr<span>[2]</span> = 1234
temp_data_arr<span>[3]</span> = 90
temp_data_arr<span>[4]</span> = 23</span></code></pre><div><hr></div><h1><span>28. Screenshots to Add</span></h1><pre><code><span>images/ch17_build.png
images/ch17_dma_registers.png
images/ch17_addresses.png
images/ch17_ndtr.png
images/ch17_dma_isr.png
images/ch17_memory_before.png
images/ch17_memory_after.png
images/ch17_uart_result.png</span></code></pre><p><span>가장 좋은 evidence:</span></p><pre><code><span>Source Array
+
PAR / M0AR
+
NDTR = 5 → 0
+
TC Interrupt
+
Destination Array
+
UART Result</span></code></pre><p><span>이다.</span></p><div><hr></div><h1><span>29. Key Points</span></h1><pre><code><span>CPU
 ↓
DMA Configuration
 ↓
Source Address
Destination Address
Length
Direction
Size
 ↓
DMA Enable
 ↓
Hardware Data Transfer
 ↓
TC Interrupt
 ↓
CPU Notification</span></code></pre><ul><li><p><span>DMA는 CPU 대신 data movement를 수행하는 hardware다.</span></p></li><li><p><span>이번 실습은 </span><code><span>DMA2 Stream0</span></code><span>의 Memory-to-Memory transfer를 사용한다.</span></p></li><li><p><span>source와 destination은 모두 </span><code><span>uint16_t</span></code><span>이므로 PSIZE/MSIZE를 16-bit로 설정한다.</span></p></li><li><p><code><span>PINC</span></code><span>와 </span><code><span>MINC</span></code><span>를 enable하여 양쪽 address를 자동 증가시킨다.</span></p></li><li><p><code><span>PAR</span></code><span>는 이번 Mem-to-Mem 설정에서 source address로 사용한다.</span></p></li><li><p><code><span>M0AR</span></code><span>은 destination address다.</span></p></li><li><p><code><span>NDTR=5</span></code><span>는 5byte가 아니라 </span><strong><span>5개의 16-bit transfer item</span></strong><span>을 의미한다.</span></p></li><li><p><span>Stream 설정 전 </span><code><span>EN=0</span></code><span>을 반드시 확인한다.</span></p></li><li><p><span>Transfer Complete와 Transfer Error interrupt를 각각 enable한다.</span></p></li><li><p><code><span>g_transfer_cmplt</span></code><span>는 ISR과 main이 공유하므로 </span><code><span>volatile</span></code><span>이다.</span></p></li><li><p><span>실제 board에서 </span><code><span>{892, 731, 1234, 90, 23}</span></code><span>이 정확히 복사되는 것을 확인했다.</span></p></li><li><p><span>ADC/UART DMA는 이번 chapter에서는 개념만 다루고 실제 구현하지 않았다.</span></p></li></ul></body></html><!--EndFragment-->
</body>
</html>