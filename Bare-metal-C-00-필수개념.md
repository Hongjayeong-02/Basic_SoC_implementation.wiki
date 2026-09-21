<html>
<body>
<!--StartFragment--><h1 data-pm-slice="1 3 []"><span>Ch00. Bare-Metal C 필수 개념</span></h1><blockquote><p><strong><span>목표</span></strong><br><span>이후 모든 Chapter에서 반복해서 등장하는 Bare-Metal C의 공통 개념을 먼저 정리한다.</span><br><span>Memory-Mapped I/O, </span><code dir="ltr"><span>volatile</span></code><span>, pointer, bit manipulation, build flow, startup/vector table을 이해하는 것이 핵심이다.</span></p></blockquote><div><hr></div><h2><span>1. Bare-Metal이란?</span></h2><p><span>Bare-Metal programming은 운영체제나 HAL 같은 고수준 추상화 계층에 의존하지 않고, </span><strong><span>CPU가 MCU의 peripheral register를 직접 제어하는 방식</span></strong><span>이다.</span></p><pre dir="ltr"><code dir="ltr"><span>Application
    │
    ▼
C code
    │
    ▼
Memory-Mapped Register
    │
    ▼
Peripheral Hardware</span></code></pre><p><span>HAL 방식:</span></p><pre dir="ltr"><code dir="ltr"><span>HAL_GPIO_WritePin(...);</span></code></pre><p><span>Bare-Metal 방식:</span></p><pre dir="ltr"><code dir="ltr"><span>GPIOB-&gt;ODR |= (1UL &lt;&lt; 0);</span></code></pre><p><span>둘 다 결국 hardware register를 제어하지만, Bare-Metal에서는 register와 bit를 직접 다룬다.</span></p><div><hr></div><h2><span>2. Memory-Mapped I/O</span></h2><p><span>MCU 내부의 GPIO, UART, Timer, ADC 같은 peripheral은 CPU 관점에서 </span><strong><span>memory address를 가진 register 집합</span></strong><span>으로 보인다.</span></p><p><span>예를 들어 NUCLEO-F439ZI의 GPIOB:</span></p><pre dir="ltr"><code dir="ltr"><span>GPIOB Base Address : 0x4002_0400
ODR Offset         : 0x14

GPIOB_ODR
= 0x4002_0400 + 0x14
= 0x4002_0414</span></code></pre><p><span>CPU가 이 주소를 읽거나 쓰는 것이 곧 GPIO hardware를 제어하는 것이다.</span></p><pre dir="ltr"><code dir="ltr"><span>CPU
 │
 │ Load / Store
 ▼
AHB/APB Bus
 │
 ▼
Address Decoder
 │
 ▼
Peripheral Register
 │
 ▼
Hardware</span></code></pre><div><hr></div><h2><span>3. C에서 Register Address를 표현하는 방법</span></h2><p><span>직접 주소 방식의 대표적인 표현:</span></p><pre dir="ltr"><code dir="ltr"><span>#define GPIOB_ODR (*(volatile unsigned int *)0x40020414UL)</span></code></pre><p><span>이를 순서대로 해석하면:</span></p><pre dir="ltr"><code dir="ltr"><span>0x40020414UL
    │
    └─ 주소값

(volatile unsigned int *)0x40020414UL
    │
    └─ 이 숫자를 32-bit register pointer로 취급

*(...)
    │
    └─ pointer가 가리키는 실제 memory location 접근</span></code></pre><p><span>따라서:</span></p><pre dir="ltr"><code dir="ltr"><span>GPIOB_ODR |= (1UL &lt;&lt; 0);</span></code></pre><p><span>은 실제로 </span><code dir="ltr"><span>0x40020414</span></code><span> 주소의 bit0을 set하는 것이다.</span></p><div><hr></div><h2><span>4. </span><code dir="ltr"><span>volatile</span></code></h2><p><span>Hardware register는 CPU code 외부의 hardware에 의해 값이 바뀔 수 있다.</span></p><p><span>예:</span></p><ul data-spread="false"><li><p><span>GPIO input</span></p></li><li><p><span>UART RX data</span></p></li><li><p><span>ADC conversion complete flag</span></p></li><li><p><span>Timer counter</span></p></li><li><p><span>Interrupt status flag</span></p></li></ul><p><span>따라서 compiler가 값을 register/cache에 보관하고 memory read를 생략하면 안 된다.</span></p><pre dir="ltr"><code dir="ltr"><span>volatile unsigned int *reg;</span></code></pre><p><code dir="ltr"><span>volatile</span></code><span>은 compiler에게:</span></p><blockquote><p><span>이 값은 예측할 수 없는 시점에 바뀔 수 있으므로 실제 memory access를 생략하지 마라.</span></p></blockquote><p><span>라는 의미를 전달한다.</span></p><div><hr></div><h2><span>5. Bit Manipulation 기본 패턴</span></h2><h3><span>Bit Set</span></h3><pre dir="ltr"><code dir="ltr"><span>REG |= (1UL &lt;&lt; n);</span></code></pre><p><span>특정 bit를 </span><code dir="ltr"><span>1</span></code><span>로 만든다.</span></p><h3><span>Bit Clear</span></h3><pre dir="ltr"><code dir="ltr"><span>REG &amp;= ~(1UL &lt;&lt; n);</span></code></pre><p><span>특정 bit만 </span><code dir="ltr"><span>0</span></code><span>으로 만든다.</span></p><h3><span>Bit Toggle</span></h3><pre dir="ltr"><code dir="ltr"><span>REG ^= (1UL &lt;&lt; n);</span></code></pre><p><span>해당 bit를 </span><code dir="ltr"><span>0 ↔ 1</span></code><span>로 반전한다.</span></p><h3><span>Bit Test</span></h3><pre dir="ltr"><code dir="ltr"><span>if ((REG &amp; (1UL &lt;&lt; n)) != 0U)
{
    ...
}</span></code></pre><p><span>특정 bit가 1인지 확인한다.</span></p><h3><span>여러 bit field 설정</span></h3><pre dir="ltr"><code dir="ltr"><span>REG &amp;= ~(0x3UL &lt;&lt; shift);
REG |=  (value &lt;&lt; shift);</span></code></pre><p><span>먼저 field를 clear한 뒤 원하는 값을 넣는다.</span></p><div><hr></div><h2><span>6. GPIO 예시</span></h2><p><span>PB0을 output으로 설정:</span></p><pre dir="ltr"><code dir="ltr"><span>GPIOB-&gt;MODER &amp;= ~(0x3UL &lt;&lt; (0 * 2));
GPIOB-&gt;MODER |=  (0x1UL &lt;&lt; (0 * 2));</span></code></pre><p><code dir="ltr"><span>MODER[1:0]</span></code><span>:</span></p><pre dir="ltr"><code dir="ltr"><span>00 = Input
01 = Output
10 = Alternate Function
11 = Analog</span></code></pre><div><hr></div><h2><span>7. Build Flow</span></h2><pre dir="ltr"><code dir="ltr"><span>main.c
  │
  ▼
Preprocessing
  │
  ▼
main.i
  │
  ▼
Compilation
  │
  ▼
main.s
  │
  ▼
Assembly
  │
  ▼
main.o
  │
  ▼
Linking
  │
  ▼
firmware.elf
  │
  ▼
objcopy
  │
  ▼
firmware.hex / firmware.bin</span></code></pre><p><span>대표 도구:</span></p><pre dir="ltr"><code dir="ltr"><span>arm-none-eabi-gcc
arm-none-eabi-objdump
arm-none-eabi-objcopy
arm-none-eabi-size
arm-none-eabi-nm</span></code></pre><div><hr></div><h2><span>8. Linker Script와 Startup File</span></h2><h3><span>Linker Script</span></h3><pre dir="ltr"><code dir="ltr"><span>FLASH
 ├─ Vector Table
 ├─ .text
 └─ .data 초기값

RAM
 ├─ .data
 ├─ .bss
 ├─ Heap
 └─ Stack</span></code></pre><h3><span>Startup File</span></h3><pre dir="ltr"><code dir="ltr"><span>Reset
  │
  ▼
Initial MSP 설정
  │
  ▼
.data : Flash → RAM
  │
  ▼
.bss : 0으로 초기화
  │
  ▼
SystemInit()
  │
  ▼
main()</span></code></pre><div><hr></div><h2><span>9. Interrupt 기본 개념</span></h2><h3><span>ISR</span></h3><pre dir="ltr"><code dir="ltr"><span>void EXTI15_10_IRQHandler(void)
{
    ...
}</span></code></pre><h3><span>Vector Table</span></h3><p><span>각 exception/interrupt의 handler 주소를 저장한다.</span></p><h3><span>NVIC</span></h3><pre dir="ltr"><code dir="ltr"><span>NVIC_EnableIRQ(EXTI15_10_IRQn);</span></code></pre><p><span>으로 특정 IRQ를 활성화할 수 있다.</span></p><div><hr></div><h2><span>10. 이 프로젝트의 보드 기준</span></h2>
항목 | NUCLEO-F439ZI
-- | --
MCU | STM32F439ZIT6
CPU Core | ARM Cortex-M4F
User LED | LD1 = PB0
User Button | B1 = PC13
VCP UART | USART3
UART TX/RX | PD8 / PD9
Flash | 2 MB
SRAM | 128 KB + CCM 64 KB

<div><hr></div><h2><span>11. 이후 Chapter에서 반복되는 공통 패턴</span></h2><pre dir="ltr"><code dir="ltr"><span>1. RCC에서 peripheral clock enable
2. GPIO mode / Alternate Function 설정
3. Peripheral configuration register 설정
4. Peripheral enable
5. Status flag polling 또는 interrupt
6. Data register read/write</span></code></pre><div><hr></div><h2><span>12. 핵심 정리</span></h2><ul data-spread="false"><li><p><span>Peripheral register는 memory address에 존재한다.</span></p></li><li><p><span>Bare-Metal C는 그 주소를 C pointer/구조체로 직접 접근한다.</span></p></li><li><p><code dir="ltr"><span>volatile</span></code><span>은 hardware register 접근에서 중요하다.</span></p></li><li><p><span>Bit set/clear/toggle/test 패턴을 반복적으로 사용한다.</span></p></li><li><p><span>Firmware build는 preprocessing → compilation → assembly → linking 순서로 진행된다.</span></p></li><li><p><code dir="ltr"><span>main()</span></code><span> 전에 startup code가 실행된다.</span></p></li><li><p><span>Interrupt는 Vector Table + NVIC + ISR 구조로 동작한다.</span></p></li></ul><!--EndFragment-->
</body>
</html>