<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Ch13. I2C + ADXL345</h1><blockquote><p><strong>한 줄 요약</strong>: I2C1을 100 kHz Standard-mode로 구성하고 ADXL345 register를 byte/burst 방식으로 읽고 쓴다.</p></blockquote><h2>1. 핵심 이론</h2><p>I2C는 <code inline="">SCL</code>과 <code inline="">SDA</code> 두 선을 여러 device가 공유하고 7-bit slave address로 장치를 구분하는 synchronous serial bus다.</p><h3>사용 핀</h3>
기능 | Pin
-- | --
I2C1 SCL | PB8 / AF4
I2C1 SDA | PB9 / AF4

<p>I2C line은 open-drain 방식으로 설정되어 있다.</p><h3>100 kHz 설정</h3><p>Notion 기록의 16 MHz APB1 기준:</p><pre><code class="language-text">CCR   = 80
TRISE = 17
</code></pre><h3>기본 transaction</h3><pre><code class="language-text">START
  ↓
Slave Address + W
  ↓
Register Address
  ↓
Repeated START
  ↓
Slave Address + R
  ↓
Data
  ↓
NACK / STOP
</code></pre><h3>ADDR clear sequence</h3><p>STM32 I2C에서는 <code inline="">ADDR</code> flag를 clear하기 위해:</p><pre><code class="language-c">(void)I2C1-&gt;SR1;
(void)I2C1-&gt;SR2;
</code></pre><p>순서로 두 register를 읽는다.</p><h3>마지막 byte 수신</h3><p>마지막 byte를 받기 전에 ACK를 내리고 STOP을 준비한다. 이는 마지막 byte 이후 더 이상 data를 요구하지 않는다는 것을 hardware에 미리 알려주기 위한 sequence다.</p><h2>2. 동작 흐름</h2><pre><code class="language-text">PB8/PB9 → AF4 + Open Drain
             │
             ▼
          I2C1 init
             │
             ▼
         100 kHz 설정
             │
             ▼
       ADXL345 configure
             │
             ▼
       Register Address
             │
       Repeated START
             │
             ▼
          Burst Read
             │
             ▼
       X/Y/Z → printf
</code></pre><h2>3. 실제 프로젝트 구조</h2><pre><code class="language-text">
Ch13_i2c/

├── Inc/i2c.h

├── Src/i2c.c

├── Inc/adxl345.h

├── Src/adxl345.c

├── Inc/uart.h

├── Src/uart.c

├── Inc/systick.h

├── Src/systick.c

├── Src/main.c

</code></pre><blockquote><p><code inline="">syscalls.c</code>, <code inline="">sysmem.c</code>, startup file, linker script, CubeIDE metadata/build output은 Ch04에서 다룬 공통 기반이므로 이 페이지에서는 반복하지 않는다. 아래에는 이 chapter 기능 구현에 직접 사용한 source/header를 전부 기록한다.</p></blockquote><h2>4. 전체 코드</h2><h3><code inline="">Inc/i2c.h</code></h3><pre><code class="language-c">#ifndef I2C_H
#define I2C_H

#include &lt;stdint.h&gt;
#include "stm32f4xx.h"

void i2c1_init(void);
void i2c1_byte_read(uint8_t saddr, uint8_t maddr, uint8_t *data);
void i2c1_burst_read(uint8_t saddr, uint8_t maddr, uint8_t n, uint8_t *data);
void i2c1_burst_write(uint8_t saddr, uint8_t maddr, uint8_t n, uint8_t *data);

#endif
</code></pre><h3><code inline="">Src/i2c.c</code></h3><pre><code class="language-c">#include "i2c.h"

#define GPIOBEN   (1U &lt;&lt; 1)
#define I2C1EN    (1U &lt;&lt; 21)
#define SR1_SB    (1U &lt;&lt; 0)
#define SR1_ADDR  (1U &lt;&lt; 1)
#define SR1_BTF   (1U &lt;&lt; 2)
#define SR1_RXNE  (1U &lt;&lt; 6)
#define SR1_TXE   (1U &lt;&lt; 7)
#define SR2_BUSY  (1U &lt;&lt; 1)
#define CR1_START (1U &lt;&lt; 8)
#define CR1_STOP  (1U &lt;&lt; 9)
#define CR1_ACK   (1U &lt;&lt; 10)
#define CR1_SWRST (1U &lt;&lt; 15)
#define CR1_PE    (1U &lt;&lt; 0)
#define CR2_FREQ_16MHZ (16U &lt;&lt; 0)
#define I2C_100KHZ         80U
#define SD_MODE_MAX_RISE_TIME 17U

static void i2c1_gpio_init(void)
{
    RCC-&gt;AHB1ENR |= GPIOBEN;

    GPIOB-&gt;MODER &amp;= ~(0x3UL &lt;&lt; (8 * 2));
    GPIOB-&gt;MODER |=  (0x2UL &lt;&lt; (8 * 2));
    GPIOB-&gt;MODER &amp;= ~(0x3UL &lt;&lt; (9 * 2));
    GPIOB-&gt;MODER |=  (0x2UL &lt;&lt; (9 * 2));

    GPIOB-&gt;OTYPER |= (1UL &lt;&lt; 8);
    GPIOB-&gt;OTYPER |= (1UL &lt;&lt; 9);

    GPIOB-&gt;PUPDR &amp;= ~(0x3UL &lt;&lt; (8 * 2));
    GPIOB-&gt;PUPDR |=  (0x1UL &lt;&lt; (8 * 2));
    GPIOB-&gt;PUPDR &amp;= ~(0x3UL &lt;&lt; (9 * 2));
    GPIOB-&gt;PUPDR |=  (0x1UL &lt;&lt; (9 * 2));

    GPIOB-&gt;AFR[1] &amp;= ~(0xFUL &lt;&lt; 0);
    GPIOB-&gt;AFR[1] |=  (0x4UL &lt;&lt; 0);
    GPIOB-&gt;AFR[1] &amp;= ~(0xFUL &lt;&lt; 4);
    GPIOB-&gt;AFR[1] |=  (0x4UL &lt;&lt; 4);
}

void i2c1_init(void)
{
    i2c1_gpio_init();
    RCC-&gt;APB1ENR |= I2C1EN;

    I2C1-&gt;CR1 |= CR1_SWRST;
    I2C1-&gt;CR1 &amp;= ~CR1_SWRST;

    I2C1-&gt;CR2 = CR2_FREQ_16MHZ;
    I2C1-&gt;CCR = I2C_100KHZ;
    I2C1-&gt;TRISE = SD_MODE_MAX_RISE_TIME;

    I2C1-&gt;CR1 |= CR1_PE;
}

static void i2c1_start(uint8_t saddr, uint8_t rw)
{
    while (I2C1-&gt;SR2 &amp; SR2_BUSY) {}

    I2C1-&gt;CR1 |= CR1_ACK;
    I2C1-&gt;CR1 |= CR1_START;
    while (!(I2C1-&gt;SR1 &amp; SR1_SB)) {}

    if (rw == 1U) I2C1-&gt;DR = (uint8_t)((saddr &lt;&lt; 1) | 1U);
    else          I2C1-&gt;DR = (uint8_t)(saddr &lt;&lt; 1);

    while (!(I2C1-&gt;SR1 &amp; SR1_ADDR)) {}
    (void)I2C1-&gt;SR1;
    (void)I2C1-&gt;SR2;
}

static void i2c1_write_byte(uint8_t data)
{
    while (!(I2C1-&gt;SR1 &amp; SR1_TXE)) {}
    I2C1-&gt;DR = data;
    while (!(I2C1-&gt;SR1 &amp; SR1_BTF)) {}
}

static void i2c1_stop(void)
{
    I2C1-&gt;CR1 |= CR1_STOP;
}

void i2c1_byte_read(uint8_t saddr, uint8_t maddr, uint8_t *data)
{
    i2c1_start(saddr, 0U);
    i2c1_write_byte(maddr);

    I2C1-&gt;CR1 |= CR1_START;
    while (!(I2C1-&gt;SR1 &amp; SR1_SB)) {}
    I2C1-&gt;DR = (uint8_t)((saddr &lt;&lt; 1) | 1U);
    while (!(I2C1-&gt;SR1 &amp; SR1_ADDR)) {}

    I2C1-&gt;CR1 &amp;= ~CR1_ACK;
    (void)I2C1-&gt;SR1;
    (void)I2C1-&gt;SR2;
    i2c1_stop();

    while (!(I2C1-&gt;SR1 &amp; SR1_RXNE)) {}
    *data = (uint8_t)I2C1-&gt;DR;
}

void i2c1_burst_read(uint8_t saddr, uint8_t maddr, uint8_t n, uint8_t *data)
{
    uint8_t i;

    i2c1_start(saddr, 0U);
    i2c1_write_byte(maddr);

    I2C1-&gt;CR1 |= CR1_START;
    while (!(I2C1-&gt;SR1 &amp; SR1_SB)) {}
    I2C1-&gt;DR = (uint8_t)((saddr &lt;&lt; 1) | 1U);
    while (!(I2C1-&gt;SR1 &amp; SR1_ADDR)) {}

    I2C1-&gt;CR1 |= CR1_ACK;
    (void)I2C1-&gt;SR1;
    (void)I2C1-&gt;SR2;

    for (i = 0; i &lt; n; i++)
    {
        if (i == (n - 1U))
        {
            I2C1-&gt;CR1 &amp;= ~CR1_ACK;
            i2c1_stop();
        }
        while (!(I2C1-&gt;SR1 &amp; SR1_RXNE)) {}
        data[i] = (uint8_t)I2C1-&gt;DR;
    }
}

void i2c1_burst_write(uint8_t saddr, uint8_t maddr, uint8_t n, uint8_t *data)
{
    uint8_t i;

    i2c1_start(saddr, 0U);
    i2c1_write_byte(maddr);

    for (i = 0; i &lt; n; i++) i2c1_write_byte(data[i]);

    i2c1_stop();
}
</code></pre><h3><code inline="">Inc/adxl345.h</code></h3><pre><code class="language-c">#ifndef ADXL345_H_
#define ADXL345_H_

#include &lt;stdint.h&gt;
#include "i2c.h"

#define ADXL345_DEVICE_ADDR       0x53U

#define ADXL345_REG_DEVID         0x00U
#define ADXL345_REG_DATA_FORMAT   0x31U
#define ADXL345_REG_POWER_CTL     0x2DU
#define ADXL345_REG_DATA_START    0x32U

#define ADXL345_RANGE_4G          0x01U
#define ADXL345_RESET             0x00U
#define ADXL345_MEASURE_BIT       0x08U

void adxl_init(void);
void adxl_read(uint8_t address, uint8_t *rxdata);
void adxl_read_values(uint8_t *rxdata6);
void adxl_write(uint8_t address, uint8_t value);

#endif
</code></pre><h3><code inline="">Src/adxl345.c</code></h3><pre><code class="language-c">#include "adxl345.h"

void adxl_init(void)
{
    i2c1_init();
    adxl_write(ADXL345_REG_DATA_FORMAT, ADXL345_RANGE_4G);
    adxl_write(ADXL345_REG_POWER_CTL, ADXL345_RESET);
    adxl_write(ADXL345_REG_POWER_CTL, ADXL345_MEASURE_BIT);
}

void adxl_read(uint8_t address, uint8_t *rxdata)
{
    i2c1_byte_read(ADXL345_DEVICE_ADDR, address, rxdata);
}

void adxl_read_values(uint8_t *rxdata6)
{
    i2c1_burst_read(ADXL345_DEVICE_ADDR, ADXL345_REG_DATA_START, 6U, rxdata6);
}

void adxl_write(uint8_t address, uint8_t value)
{
    i2c1_burst_write(ADXL345_DEVICE_ADDR, address, 1U, &amp;value);
}
</code></pre><h3><code inline="">Inc/uart.h</code></h3><pre><code class="language-c">#ifndef __UART_H__
#define __UART_H__

#include "stm32f4xx.h"

void uart_init(void);
void uart_write_string(const char *s);
int __io_putchar(int ch);

#endif
</code></pre><h3><code inline="">Src/uart.c</code></h3><pre><code class="language-c">#include &lt;stdint.h&gt;
#include "uart.h"

#define GPIODEN    (1U &lt;&lt; 3)
#define USART3EN   (1U &lt;&lt; 18)

#define DBG_UART_BAUDRATE 115200U
#define SYS_FREQ           16000000U
#define APB1_CLK           SYS_FREQ

#define CR1_TE   (1U &lt;&lt; 3)
#define CR1_UE   (1U &lt;&lt; 13)
#define SR_TXE   (1U &lt;&lt; 7)

static void uart_write(int ch);
static uint16_t compute_uart_bd(uint32_t periph_clk, uint32_t baudrate);
static void uart_set_baudrate(uint32_t periph_clk, uint32_t baudrate);

int __io_putchar(int ch)
{
    uart_write(ch);
    return ch;
}

void uart_init(void)
{
    RCC-&gt;AHB1ENR |= GPIODEN;

    GPIOD-&gt;MODER &amp;= ~(0x3UL &lt;&lt; (8 * 2));
    GPIOD-&gt;MODER |=  (0x2UL &lt;&lt; (8 * 2));
    GPIOD-&gt;MODER &amp;= ~(0x3UL &lt;&lt; (9 * 2));
    GPIOD-&gt;MODER |=  (0x2UL &lt;&lt; (9 * 2));

    GPIOD-&gt;AFR[1] &amp;= ~(0xFUL &lt;&lt; 0);
    GPIOD-&gt;AFR[1] |=  (0x7UL &lt;&lt; 0);   /* PD8 -&gt; AF7 (USART3_TX) */
    GPIOD-&gt;AFR[1] &amp;= ~(0xFUL &lt;&lt; 4);
    GPIOD-&gt;AFR[1] |=  (0x7UL &lt;&lt; 4);   /* PD9 -&gt; AF7 (USART3_RX) */

    RCC-&gt;APB1ENR |= USART3EN;

    uart_set_baudrate(APB1_CLK, DBG_UART_BAUDRATE);

    USART3-&gt;CR1 = CR1_TE;
    USART3-&gt;CR1 |= CR1_UE;
}

static void uart_write(int ch)
{
    while (!(USART3-&gt;SR &amp; SR_TXE)) { }
    USART3-&gt;DR = (ch &amp; 0xFF);
}

void uart_write_string(const char *s)
{
    while (*s) uart_write((int)*s++);
}

static uint16_t compute_uart_bd(uint32_t periph_clk, uint32_t baudrate)
{
    return (uint16_t)((periph_clk + (baudrate / 2U)) / baudrate);
}

static void uart_set_baudrate(uint32_t periph_clk, uint32_t baudrate)
{
    USART3-&gt;BRR = compute_uart_bd(periph_clk, baudrate);
}
</code></pre><h3><code inline="">Inc/systick.h</code></h3><pre><code class="language-c">#ifndef SYSTICK_H_
#define SYSTICK_H_

#include &lt;stdint.h&gt;
#include "stm32f4xx.h"

void systick_msec_delay(uint32_t delay);

#endif /* SYSTICK_H_ */
</code></pre><h3><code inline="">Src/systick.c</code></h3><pre><code class="language-c">#include "systick.h"

#define CTRL_ENABLE     (1UL &lt;&lt; 0)
#define CTRL_CLKSRC     (1UL &lt;&lt; 2)
#define CTRL_COUNTFLAG  (1UL &lt;&lt; 16)

/* 코어클럭 16MHz(기본 HSI) 기준 1ms당 클럭 사이클 수 */
#define ONE_MSEC_LOAD   16000UL

void systick_msec_delay(uint32_t delay)
{
    SysTick-&gt;LOAD = ONE_MSEC_LOAD - 1UL;
    SysTick-&gt;VAL  = 0UL;
    SysTick-&gt;CTRL = CTRL_CLKSRC;
    SysTick-&gt;CTRL |= CTRL_ENABLE;

    for (uint32_t i = 0; i &lt; delay; i++)
    {
        while ((SysTick-&gt;CTRL &amp; CTRL_COUNTFLAG) == 0UL) { }
    }

    SysTick-&gt;CTRL = 0UL;
}
</code></pre><h3><code inline="">Src/main.c</code></h3><pre><code class="language-c">#include &lt;stdio.h&gt;
#include "adxl345.h"

/* Ch10에서 만든 uart_init()/uart.c의 __io_putchar()가 이미 있다고 가정 */
extern void uart_init(void);
void systick_msec_delay(uint32_t delay); /* Ch08 systick.c */

int main(void)
{
    uint8_t devid = 0;
    uint8_t rxdata[6];
    int16_t x, y, z;

    uart_init();
    adxl_init();

    adxl_read(ADXL345_REG_DEVID, &amp;devid);
    printf("ADXL345(I2C) DEVID (expect 0xE5): 0x%02X\r\n", devid);

    while (1)
    {
        adxl_read_values(rxdata);

        x = (int16_t)((rxdata[1] &lt;&lt; 8) | rxdata[0]);
        y = (int16_t)((rxdata[3] &lt;&lt; 8) | rxdata[2]);
        z = (int16_t)((rxdata[5] &lt;&lt; 8) | rxdata[4]);

        printf("X=%d Y=%d Z=%d\r\n", x, y, z);

        systick_msec_delay(200);
    }
}
</code></pre><h2>5. 검증 상태</h2><p>Notion 기록:</p><ul><li><p>STM32CubeIDE build/download/run 확인</p></li><li><p>ADXL345 I2C sensor module이 없어 실제 <code inline="">DEVID</code>와 acceleration 값은 <strong>미검증</strong></p></li></ul><pre><code class="language-text">text = 2632 bytes
data = 0 bytes
bss  = 2560 bytes
warning 없음
</code></pre><p>센서가 연결되지 않은 조건에서는 ACK/ADDR 관련 polling 구간에서 실제 통신 완료 여부를 검증할 수 없으므로, sensor value 검증은 별도로 남겨둔 상태다.</p><h2>6. 핵심 정리</h2><ul><li><p>I2C는 START/Address/ACK/STOP sequence가 중요하다.</p></li><li><p>STM32의 ADDR clear에는 SR1→SR2 read 순서가 필요하다.</p></li><li><p>특정 register read에는 Repeated START를 사용한다.</p></li></ul></body></html><!--EndFragment-->
</body>
</html>