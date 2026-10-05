<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>13. I2C + ADXL345</span></h1><blockquote><p><span>⚠️ </span><strong><span>Sensor Data Not Verified</span></strong></p><p><span>STM32CubeIDE에서 </span><strong><span>Build → Download → Run</span></strong><span>까지 실제 NUCLEO-F439ZI에서 수행했다.</span><br><span>다만 ADXL345 I2C module이 없어서 </span><code><span>DEVID</span></code><span>, X/Y/Z acceleration data는 아직 검증하지 않았다.</span></p></blockquote><div><hr></div><h2><span>Goal</span></h2><p><span>Ch12에서 SPI로 연결하려 했던 ADXL345를 이번에는 </span><strong><span>I2C1</span></strong><span>으로 통신한다.</span></p><pre><code><span>STM32F439ZI
     │
     │ I2C1
     │
     ├── PB8 → SCL
     └── PB9 → SDA
             │
             ▼
          ADXL345</span></code></pre><p><span>설정:</span></p><pre><code><span>I2C      : I2C1
SCL      : PB8
SDA      : PB9
AF       : AF4
Clock    : 16 MHz APB1
Bus Speed: 100 kHz
Mode     : Standard Mode</span></code></pre><div><hr></div><h1><span>1. SPI와 I2C 차이</span></h1><p><span>Ch12 SPI:</span></p><pre><code><span>SCK
MOSI
MISO
CS</span></code></pre><p><span>Ch13 I2C:</span></p><pre><code><span>SCL
SDA</span></code></pre><p><span>I2C에서는 여러 slave가 같은 두 선을 공유하고 </span><strong><span>주소</span></strong><span>로 구분된다.</span></p><pre><code><span>Master
  │
  ├──────── SCL ──────┬──── Slave A
  │                   ├──── Slave B
  │                   └──── Slave C
  │
  └──────── SDA ──────┴────</span></code></pre><p><span>ADXL345의 register map 자체는 SPI와 I2C에서 동일하다.</span></p><p><span>달라지는 것은:</span></p><pre><code><span>Sensor Register
    ↓
어떻게 접근하느냐</span></code></pre><p><span>즉 </span><strong><span>transport protocol</span></strong><span>이다.</span></p><div><hr></div><h1><span>2. I2C1 Pin Mapping</span></h1><p><span>이번 실습:</span></p>
Pin | Function | AF
-- | -- | --
PB8 | I2C1_SCL | AF4
PB9 | I2C1_SDA | AF4

<div><hr></div><h1><span>4. 100 kHz Timing</span></h1><p><span>현재 Bare-Metal project:</span></p><pre><code><span>APB1 Clock = 16 MHz</span></code></pre><p><span>Standard Mode:</span></p><pre><code><span>Target SCL = 100 kHz</span></code></pre><p><span>기존 실습 계산:</span></p><pre><code><span>CCR = 80</span></code></pre><p><span>왜냐하면 Standard Mode에서는:</span></p><pre><code><span>fSCL = fPCLK1 / (2 × CCR)</span></code></pre><p><span>따라서:</span></p><pre><code><span>100,000
=
16,000,000 / (2 × CCR)</span></code></pre><p><span>정리:</span></p><pre><code><span>CCR = 80</span></code></pre><div><hr></div><h2><span>TRISE</span></h2><p><span>Standard Mode maximum rise time:</span></p><pre><code><span>1000 ns</span></code></pre><p><span>16 MHz clock period:</span></p><pre><code><span>62.5 ns</span></code></pre><p><span>따라서:</span></p><pre><code><span>TRISE
=
1000 / 62.5 + 1
=
17</span></code></pre><p><span>결과:</span></p><pre><code><span>I2C1-&gt;CCR   = 80;
I2C1-&gt;TRISE = 17;</span></code></pre><div><hr></div><h1><span>5. I2C Transaction Flow</span></h1><p><span>I2C에서 가장 중요한 부분이다.</span></p><h2><span>Write</span></h2><pre><code><span>START
  ↓
Slave Address + W
  ↓
ADDR
  ↓
Register Address
  ↓
Data
  ↓
STOP</span></code></pre><div><hr></div><h2><span>Register Read</span></h2><p><span>특정 register를 읽을 때:</span></p><pre><code><span>START
  ↓
Slave Address + W
  ↓
Register Address
  ↓
Repeated START
  ↓
Slave Address + R
  ↓
Read Data
  ↓
NACK
  ↓
STOP</span></code></pre><p><span>즉 </span><strong><span>register address를 먼저 Write 방향으로 알려준 뒤 Read 방향으로 다시 전환</span></strong><span>한다.</span></p><div><hr></div><h1><span>6. Practice Code Status</span></h1><p><span>현재 보존된 원본에서 확실히 확인되는 핵심 함수:</span></p><pre><code><span>i2c1_init()
i2c1_start()
i2c1_byte_read()</span></code></pre><p><span>현재 Notion에 함수 호출만 남아 있고 본문이 없는 함수:</span></p><pre><code><span>i2c1_gpio_init()
i2c1_write_byte()
i2c1_stop()</span></code></pre><p><span>따라서 아래에서는 </span><strong><span>확인된 코드만 원본 코드로 기록</span></strong><span>한다.</span></p><div><hr></div><h1><span>7. </span><code><span>i2c.h</span></code></h1><p><span>Wiki에서는 확인된 함수 interface를 기준으로 정리한다.</span></p><pre><code><span>#ifndef I2C_H__
#define I2C_H__

#include &lt;stdint.h&gt;
#include "stm32f4xx.h"

/*
 * Initialize I2C1.
 *
 * PB8 → SCL
 * PB9 → SDA
 * AF4
 * 100 kHz Standard Mode
 */
void i2c1_init(void);


/*
 * Read one register byte from an I2C slave.
 *
 * saddr:
 *     7-bit slave address
 *
 * maddr:
 *     internal register/sub-address
 *
 * data:
 *     destination for received byte
 */
void i2c1_byte_read(uint8_t saddr,
                    uint8_t maddr,
                    uint8_t *data);

#endif</span></code></pre><div><hr></div><h1><span>8. </span><code><span>i2c.c</span></code><span> — Definitions</span></h1><pre><code><span>#include "i2c.h"

/*
 * ============================================================
 * Timing Configuration
 * ============================================================
 */

/*
 * APB1 clock:
 *
 *     16 MHz
 *
 * Standard Mode target:
 *
 *     100 kHz
 *
 * fSCL = fPCLK1 / (2 × CCR)
 *
 * 100 kHz
 * =
 * 16 MHz / (2 × 80)
 */
#define I2C_100KHZ            80U


/*
 * Standard Mode maximum rise time:
 *
 *     1000 ns
 *
 * APB1 clock:
 *
 *     16 MHz
 *     = 62.5 ns / cycle
 *
 * TRISE:
 *
 *     1000 / 62.5 + 1
 *     = 17
 */
#define SD_MODE_MAX_RISE_TIME 17U


/*
 * ============================================================
 * Register Bit Definitions
 * ============================================================
 */

/*
 * RCC APB1ENR bit21:
 *
 * I2C1 clock enable.
 */
#define I2C1EN         (1U &lt;&lt; 21)


/*
 * CR1 bit0:
 *
 * PE = Peripheral Enable
 */
#define CR1_PE         (1U &lt;&lt; 0)


/*
 * CR1 bit8:
 *
 * START generation.
 */
#define CR1_START      (1U &lt;&lt; 8)


/*
 * CR1 bit9:
 *
 * STOP generation.
 */
#define CR1_STOP       (1U &lt;&lt; 9)


/*
 * CR1 bit10:
 *
 * ACK control.
 */
#define CR1_ACK        (1U &lt;&lt; 10)


/*
 * CR1 bit15:
 *
 * Software Reset.
 */
#define CR1_SWRST      (1U &lt;&lt; 15)


/*
 * CR2 FREQ field:
 *
 * APB1 clock = 16 MHz
 */
#define CR2_FREQ_16MHZ 16U


/*
 * SR1 bit0:
 *
 * SB = Start Bit generated.
 */
#define SR1_SB         (1U &lt;&lt; 0)


/*
 * SR1 bit1:
 *
 * ADDR = Address sent/matched.
 */
#define SR1_ADDR       (1U &lt;&lt; 1)


/*
 * SR1 bit6:
 *
 * RXNE = Receive Data Register Not Empty.
 */
#define SR1_RXNE       (1U &lt;&lt; 6)


/*
 * SR2 bit1:
 *
 * BUSY = Communication ongoing on the bus.
 */
#define SR2_BUSY       (1U &lt;&lt; 1)


/*
 * ============================================================
 * Private Functions
 * ============================================================
 *
 * Their complete archived source body is not present
 * in the current Notion record.
 */
static void i2c1_gpio_init(void);
static void i2c1_start(uint8_t saddr, uint8_t rw);
static void i2c1_write_byte(uint8_t data);
static void i2c1_stop(void);</span></code></pre><div><hr></div><h1><span>9. </span><code><span>i2c1_init()</span></code></h1><pre><code><span>void i2c1_init(void)
{
    /*
     * --------------------------------------------------------
     * Step 1. Configure PB8 / PB9
     * --------------------------------------------------------
     *
     * Expected configuration:
     *
     * PB8 → I2C1_SCL
     * PB9 → I2C1_SDA
     * AF4
     *
     * The complete body of i2c1_gpio_init()
     * was not preserved in the current Notion source.
     */
    i2c1_gpio_init();


    /*
     * --------------------------------------------------------
     * Step 2. Enable I2C1 Clock
     * --------------------------------------------------------
     *
     * I2C1 is connected to APB1.
     */
    RCC-&gt;APB1ENR |= I2C1EN;


    /*
     * --------------------------------------------------------
     * Step 3. Reset I2C Peripheral
     * --------------------------------------------------------
     *
     * SWRST = 1
     *
     * Software-reset the internal I2C logic.
     */
    I2C1-&gt;CR1 |= CR1_SWRST;


    /*
     * Release software reset.
     */
    I2C1-&gt;CR1 &amp;= ~CR1_SWRST;


    /*
     * --------------------------------------------------------
     * Step 4. Tell I2C Hardware the APB1 Frequency
     * --------------------------------------------------------
     *
     * CR2 FREQ field:
     *
     *     16
     *
     * means:
     *
     *     APB1 = 16 MHz
     *
     * This value is used internally by I2C timing logic.
     */
    I2C1-&gt;CR2 = CR2_FREQ_16MHZ;


    /*
     * --------------------------------------------------------
     * Step 5. Configure 100 kHz SCL
     * --------------------------------------------------------
     *
     * Standard Mode:
     *
     *     CCR = 80
     */
    I2C1-&gt;CCR = I2C_100KHZ;


    /*
     * --------------------------------------------------------
     * Step 6. Configure Maximum Rise Time
     * --------------------------------------------------------
     *
     * Standard Mode:
     *
     *     TRISE = 17
     */
    I2C1-&gt;TRISE = SD_MODE_MAX_RISE_TIME;


    /*
     * --------------------------------------------------------
     * Step 7. Enable I2C1
     * --------------------------------------------------------
     *
     * PE = 1
     */
    I2C1-&gt;CR1 |= CR1_PE;
}</span></code></pre><div><hr></div><h1><span>10. </span><code><span>i2c1_start()</span></code></h1><pre><code><span>static void i2c1_start(uint8_t saddr, uint8_t rw)
{
    /*
     * --------------------------------------------------------
     * Step 1. Wait Until Bus Is Free
     * --------------------------------------------------------
     *
     * SR2.BUSY:
     *
     *     1 → bus currently in use
     *     0 → bus free
     */
    while (I2C1-&gt;SR2 &amp; SR2_BUSY)
    {
    }


    /*
     * --------------------------------------------------------
     * Step 2. Enable ACK
     * --------------------------------------------------------
     *
     * ACK is enabled by default before
     * beginning the transaction.
     */
    I2C1-&gt;CR1 |= CR1_ACK;


    /*
     * --------------------------------------------------------
     * Step 3. Generate START
     * --------------------------------------------------------
     *
     * Hardware generates the I2C START condition.
     */
    I2C1-&gt;CR1 |= CR1_START;


    /*
     * --------------------------------------------------------
     * Step 4. Wait for Start Bit
     * --------------------------------------------------------
     *
     * SR1.SB = 1
     *
     * confirms START has been generated.
     */
    while (!(I2C1-&gt;SR1 &amp; SR1_SB))
    {
    }


    /*
     * --------------------------------------------------------
     * Step 5. Send Slave Address + R/W Bit
     * --------------------------------------------------------
     *
     * I2C uses a 7-bit slave address.
     *
     * Transmission byte:
     *
     * <span>[A6 A5 A4 A3 A2 A1 A0 R/W]</span>
     *
     * Therefore:
     *
     *     saddr &lt;&lt; 1
     *
     * creates space for R/W in bit0.
     */
    I2C1-&gt;DR =
        rw
        ? (uint8_t)((saddr &lt;&lt; 1) | 1U)
        : (uint8_t)(saddr &lt;&lt; 1);


    /*
     * --------------------------------------------------------
     * Step 6. Wait for Address Phase Complete
     * --------------------------------------------------------
     */
    while (!(I2C1-&gt;SR1 &amp; SR1_ADDR))
    {
    }


    /*
     * --------------------------------------------------------
     * Step 7. Clear ADDR Flag
     * --------------------------------------------------------
     *
     * STM32 I2C has a special hardware-defined sequence:
     *
     *     Read SR1
     *        ↓
     *     Read SR2
     *        ↓
     *     ADDR cleared
     *
     * The returned values themselves are not needed.
     *
     * The READ operation is required for its
     * hardware side effect.
     */
    (void)I2C1-&gt;SR1;
    (void)I2C1-&gt;SR2;
}</span></code></pre><div><hr></div><h1><span>11. Why </span><code><span>saddr &lt;&lt; 1</span></code><span>?</span></h1><p><span>예를 들어 ADXL345의 7-bit slave address가:</span></p><pre><code><span>0x53</span></code></pre><p><span>이라면 binary:</span></p><pre><code><span>1010011</span></code></pre><p><span>I2C address phase에서는 마지막 bit가 R/W다.</span></p><p><span>그래서:</span></p><pre><code><span>7-bit address
1010011
   ↓ &lt;&lt; 1
10100110</span></code></pre><p><span>Write:</span></p><pre><code><span>10100110</span></code></pre><p><span>Read:</span></p><pre><code><span>10100111</span></code></pre><p><span>즉:</span></p><pre><code><span>(saddr &lt;&lt; 1)</span></code></pre><p><span>과:</span></p><pre><code><span>(saddr &lt;&lt; 1) | 1U</span></code></pre><p><span>로 구분한다.</span></p><div><hr></div><h1><span>12. </span><code><span>i2c1_byte_read()</span></code></h1><p><span>특정 sensor register를 한 byte 읽는 핵심 코드다.</span></p><pre><code><span>void i2c1_byte_read(uint8_t saddr,
                    uint8_t maddr,
                    uint8_t *data)
{
    /*
     * ========================================================
     * Phase 1
     * Tell the slave WHICH register we want to read
     * ========================================================
     */


    /*
     * --------------------------------------------------------
     * Step 1. START + Slave Address in WRITE Mode
     * --------------------------------------------------------
     *
     * rw = 0
     *
     * because the first phase sends the sensor's
     * internal register address.
     */
    i2c1_start(saddr, 0U);


    /*
     * --------------------------------------------------------
     * Step 2. Send Sensor Register Address
     * --------------------------------------------------------
     *
     * Example:
     *
     *     maddr = DEVID register address
     *
     * This tells ADXL345 which internal register
     * will be accessed next.
     *
     * The complete archived implementation of
     * i2c1_write_byte() is currently unavailable.
     */
    i2c1_write_byte(maddr);


    /*
     * ========================================================
     * Phase 2
     * Change Direction: WRITE → READ
     * ========================================================
     */


    /*
     * --------------------------------------------------------
     * Step 3. Generate Repeated START
     * --------------------------------------------------------
     *
     * Important:
     *
     * No STOP is generated between register-address
     * write and data read.
     *
     * This keeps ownership of the bus.
     */
    I2C1-&gt;CR1 |= CR1_START;


    /*
     * Wait until Repeated START is generated.
     */
    while (!(I2C1-&gt;SR1 &amp; SR1_SB))
    {
    }


    /*
     * --------------------------------------------------------
     * Step 4. Send Slave Address in READ Mode
     * --------------------------------------------------------
     *
     * Address format:
     *
     *     (saddr &lt;&lt; 1) | 1
     *
     * LSB = 1
     *
     * means READ.
     */
    I2C1-&gt;DR =
        (uint8_t)((saddr &lt;&lt; 1) | 1U);


    /*
     * Wait until address phase completes.
     */
    while (!(I2C1-&gt;SR1 &amp; SR1_ADDR))
    {
    }


    /*
     * ========================================================
     * Phase 3
     * Receive One Byte
     * ========================================================
     */


    /*
     * --------------------------------------------------------
     * Step 5. Disable ACK Before Receiving Last Byte
     * --------------------------------------------------------
     *
     * This read operation receives exactly ONE byte.
     *
     * Therefore the first byte is also the last byte.
     *
     * ACK = 0 means:
     *
     *     Do not request another byte.
     *
     * The NACK behavior must be prepared BEFORE
     * the final byte is completely received.
     */
    I2C1-&gt;CR1 &amp;= ~CR1_ACK;


    /*
     * --------------------------------------------------------
     * Step 6. Clear ADDR
     * --------------------------------------------------------
     *
     * Again:
     *
     * SR1 read
     *   ↓
     * SR2 read
     *   ↓
     * ADDR clear
     */
    (void)I2C1-&gt;SR1;
    (void)I2C1-&gt;SR2;


    /*
     * --------------------------------------------------------
     * Step 7. Generate STOP
     * --------------------------------------------------------
     *
     * Because this is the last receive byte,
     * STOP is prepared before reading DR.
     *
     * The complete archived body of i2c1_stop()
     * is not present in the current source record.
     */
    i2c1_stop();


    /*
     * --------------------------------------------------------
     * Step 8. Wait for Received Data
     * --------------------------------------------------------
     *
     * RXNE = 1
     *
     * means one byte is available in DR.
     */
    while (!(I2C1-&gt;SR1 &amp; SR1_RXNE))
    {
    }


    /*
     * --------------------------------------------------------
     * Step 9. Read Data
     * --------------------------------------------------------
     *
     * Store the received sensor register value
     * into the caller's variable.
     */
    *data = (uint8_t)I2C1-&gt;DR;
}</span></code></pre><div><hr></div><h1><span>13. Repeated START</span></h1><p><span>왜 START를 두 번 쓰는가?</span></p><p><span>특정 register를 읽으려면 먼저:</span></p><pre><code><span>어느 register?</span></code></pre><p><span>를 slave에게 알려줘야 한다.</span></p><p><span>그래서 첫 transaction은 Write다.</span></p><pre><code><span>START
  ↓
Slave + W
  ↓
Register Address</span></code></pre><p><span>그다음 실제 data를 읽기 위해 direction을 바꾼다.</span></p><pre><code><span>Repeated START
      ↓
Slave + R
      ↓
Data</span></code></pre><p><span>전체:</span></p><pre><code><span>START
  ↓
Address + W
  ↓
Register Address
  ↓
Repeated START
  ↓
Address + R
  ↓
Data
  ↓
STOP</span></code></pre><p><span>STOP을 중간에 보내지 않기 때문에 하나의 연결된 register-read transaction으로 유지할 수 있다.</span></p><div><hr></div><h1><span>14. Why Read SR1 Then SR2?</span></h1><p><span>이 부분:</span></p><pre><code><span>(void)I2C1-&gt;SR1;
(void)I2C1-&gt;SR2;</span></code></pre><p><span>은 값을 얻기 위해 읽는 것이 아니다.</span></p><p><span>STM32 I2C hardware에서 </span><code><span>ADDR</span></code><span> flag clear 조건이:</span></p><pre><code><span>Read SR1
   ↓
Read SR2</span></code></pre><p><span>이기 때문이다.</span></p><p><span>즉:</span></p><pre><code><span>register read
=
hardware command 역할</span></code></pre><p><span>도 할 수 있다.</span></p><p><span>SR2를 읽지 않으면 </span><code><span>ADDR</span></code><span>가 계속 set되어 이후 state가 진행되지 않는 문제가 생길 수 있다.</span></p><div><hr></div><h1><span>15. ACK / NACK</span></h1><p><span>Slave가 byte 하나를 보내고 나면 master는:</span></p><pre><code><span>ACK
→ 다음 byte 더 보내

NACK
→ 이제 그만</span></code></pre><p><span>을 알려준다.</span></p><p><span>한 byte만 읽는 이번 함수에서는:</span></p><pre><code><span>I2C1-&gt;CR1 &amp;= ~CR1_ACK;</span></code></pre><p><span>를 </span><strong><span>data를 읽기 전에</span></strong><span> 수행한다.</span></p><p><span>왜냐하면 마지막 byte에 대한 NACK timing을 hardware에 미리 알려줘야 하기 때문이다.</span></p><div><hr></div><h1><span>16. STOP Timing</span></h1><p><span>단일 byte receive 흐름:</span></p><pre><code><span>ADDR complete
   ↓
ACK = 0
   ↓
ADDR clear
   ↓
STOP request
   ↓
RXNE
   ↓
Read DR</span></code></pre><p><span>처음 보면:</span></p><blockquote><p><span>아직 data도 안 읽었는데 STOP을 왜 벌써 보내지?</span></p></blockquote><p><span>라고 생각하기 쉽다.</span></p><p><span>하지만 I2C receive에서는 ACK/NACK 및 STOP의 timing이 실제 bus protocol과 맞아야 해서 </span><strong><span>마지막 byte 전에 종료 조건을 준비</span></strong><span>한다.</span></p><div><hr></div><h1><span>17. I2C vs SPI — ADXL345</span></h1><p><span>센서 register:</span></p><pre><code><span>DEVID
POWER_CTL
DATA_FORMAT
DATAX
DATAY
DATAZ</span></code></pre><p><span>등은 그대로다.</span></p><h3><span>SPI</span></h3><pre><code><span>CS LOW
 ↓
Command Address
 ↓
MOSI / MISO
 ↓
CS HIGH</span></code></pre><h3><span>I2C</span></h3><pre><code><span>START
 ↓
Slave Address
 ↓
Register Address
 ↓
Repeated START
 ↓
Read
 ↓
STOP</span></code></pre><p><span>즉:</span></p><pre><code><span>ADXL345 Driver Logic</span></code></pre><p><span>과:</span></p><pre><code><span>Communication Transport</span></code></pre><p><span>를 분리해서 생각하는 것이 중요하다.</span></p><div><hr></div><h1><span>18. Application Layer Status</span></h1><p><span>이번 chapter 목표:</span></p><pre><code><span>ADXL345
   ↓
I2C Register Access
   ↓
DEVID
   ↓
X/Y/Z
   ↓
UART</span></code></pre><p><span>하지만 현재 보존된 기록에는 I2C low-level 핵심 함수만 있고 application 전체 source는 남아 있지 않다.</span></p><p><span>따라서:</span></p><pre><code><span>DEVID Read
X/Y/Z Read
UART Print</span></code></pre><p><span>코드는 재실습 시 실제 source 기준으로 추가한다.</span></p><div><hr></div><h1><span>19. Build / Run Result</span></h1><p><span>기존 실습 결과:</span></p><pre><code><span>Build    : PASS
Download : PASS
Run      : PASS

Sensor Data Verification:
NOT COMPLETE</span></code></pre><p><code><span>arm-none-eabi-size</span></code><span>:</span></p><pre><code><span>text = 2632 bytes
data = 0 bytes
bss  = 2560 bytes</span></code></pre><p><span>경고 없이 build되었다. 센서가 연결되지 않았기 때문에 DEVID와 acceleration 값 자체는 확인하지 못했다.</span></p><div><hr></div><h1><span>20. Hardware Re-Test Plan</span></h1><h2><span>Step 1 — Wiring</span></h2><pre><code><span>NUCLEO-F439ZI      ADXL345

PB8  SCL    →      SCL
PB9  SDA    ↔      SDA

3.3V        →      VCC
GND         →      GND</span></code></pre><p><span>실제 module의 address pin configuration도 확인한다.</span></p><div><hr></div><h2><span>Step 2 — GPIO</span></h2><p><span>Debugger:</span></p><pre><code><span>PB8 MODER → AF
PB9 MODER → AF

PB8 AF → 4
PB9 AF → 4</span></code></pre><div><hr></div><h2><span>Step 3 — I2C Timing</span></h2><p><span>확인:</span></p><pre><code><span>I2C1-&gt;CR2   = 16
I2C1-&gt;CCR   = 80
I2C1-&gt;TRISE = 17</span></code></pre><div><hr></div><h2><span>Step 4 — I2C Enable</span></h2><p><span>확인:</span></p><pre><code><span>CR1.PE = 1</span></code></pre><div><hr></div><h2><span>Step 5 — First Sensor Test</span></h2><p><span>가장 먼저:</span></p><pre><code><span>ADXL345 DEVID</span></code></pre><p><span>를 읽는다.</span></p><p><span>Expected:</span></p><pre><code><span>0xE5</span></code></pre><p><span>DEVID가 맞으면:</span></p><pre><code><span>GPIO configuration
I2C timing
Slave address
START
Address phase
Repeated START
ACK/NACK
Receive</span></code></pre><p><span>가 대부분 정상이라고 판단할 수 있다.</span></p><div><hr></div><h2><span>Step 6 — X/Y/Z</span></h2><p><span>그다음:</span></p><pre><code><span>DATAX
DATAY
DATAZ</span></code></pre><p><span>를 읽고 UART로 출력한다.</span></p><div><hr></div><h1><span>21. Debugging Checklist</span></h1><p><code><span>while()</span></code><span>에서 멈춘다면 어느 flag에서 멈췄는지 먼저 확인한다.</span></p><pre><code><span>BUSY stuck?
→ Bus / wiring 문제

SB not set?
→ START generation 문제

ADDR not set?
→ Slave address / ACK / wiring 문제

ADDR never clears?
→ SR1 → SR2 read sequence 확인

RXNE not set?
→ Slave response / receive sequence 확인</span></code></pre><p><span>I2C는 polling loop가 많기 때문에:</span></p><pre><code><span>어느 while에서 멈췄는가?</span></code></pre><p><span>가 매우 중요한 debugging information이다.</span></p><div><hr></div><h1><span>22. Screenshots to Add</span></h1><p><span>현재:</span></p><pre><code><span>images/ch13_build.png
images/ch13_download.png</span></code></pre><p><span>실기 검증 후:</span></p><pre><code><span>images/ch13_wiring.jpg
images/ch13_gpio_af.png
images/ch13_i2c_timing.png
images/ch13_devid.png
images/ch13_xyz_uart.png
images/ch13_logic_analyzer.png</span></code></pre><p><span>가장 중요한 실기 증거:</span></p><pre><code><span>DEVID = 0xE5</span></code></pre><p><span>그리고 가능하면 logic analyzer의:</span></p><pre><code><span>START
Address
ACK
Register Address
Repeated START
Data
NACK
STOP</span></code></pre><p><span>waveform이다.</span></p><div><hr></div><h1><span>23. Key Points</span></h1><pre><code><span>16 MHz APB1
     ↓
CR2 = 16
     ↓
CCR = 80
     ↓
TRISE = 17
     ↓
100 kHz I2C</span></code></pre><p><span>그리고 register read:</span></p><pre><code><span>START
 ↓
Slave + W
 ↓
Register Address
 ↓
Repeated START
 ↓
Slave + R
 ↓
NACK
 ↓
Data
 ↓
STOP</span></code></pre><ul><li><p><span>I2C1은 PB8=SCL, PB9=SDA, AF4를 사용한다.</span></p></li><li><p><span>이번 project는 APB1 16MHz 기준이다.</span></p></li><li><p><span>Standard Mode 100kHz에서 </span><code><span>CCR=80</span></code><span>, </span><code><span>TRISE=17</span></code><span>을 사용한다.</span></p></li><li><p><span>I2C slave address는 7-bit이고 전송 시 </span><code><span>&lt;&lt;1</span></code><span> 후 LSB에 R/W를 붙인다.</span></p></li><li><p><code><span>SB</span></code><span>는 START condition 생성 완료를 나타낸다.</span></p></li><li><p><code><span>ADDR</span></code><span>는 address phase 완료를 나타낸다.</span></p></li><li><p><code><span>ADDR</span></code><span> clear에는 </span><strong><span>SR1 read → SR2 read</span></strong><span> 순서가 필요하다.</span></p></li><li><p><span>register read는 </span><strong><span>Write sub-address → Repeated START → Read</span></strong><span> 구조다.</span></p></li><li><p><span>single-byte receive에서는 마지막 byte 전에 ACK를 끄고 STOP을 준비한다.</span></p></li><li><p><span>현재 상태는 </span><strong><span>build/download/run PASS, sensor data 미검증</span></strong><span>이다.</span></p></li></ul></body></html><!--EndFragment-->
</body>
</html>