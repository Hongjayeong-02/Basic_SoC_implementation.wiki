<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Ch00. Bare-Metal C 필수 개념</h1><blockquote><p><strong>목표</strong><br>이후 모든 Chapter에서 반복해서 등장하는 Bare-Metal C의 공통 개념을 먼저 정리한다.<br>Memory-Mapped I/O, <code inline="">volatile</code>, pointer, bit manipulation, build flow, startup/vector table을 이해하는 것이 핵심이다.</p></blockquote><hr><h2>1. Bare-Metal이란?</h2><p>Bare-Metal programming은 운영체제나 HAL 같은 고수준 추상화 계층에 의존하지 않고, <strong>CPU가 MCU의 peripheral register를 직접 제어하는 방식</strong>이다.</p><pre><code class="language-text">Application
    │
    ▼
C code
    │
    ▼
Memory-Mapped Register
    │
    ▼
Peripheral Hardware
</code></pre><p>HAL 방식:</p><pre><code class="language-c">HAL_GPIO_WritePin(...);
</code></pre><p>Bare-Metal 방식:</p><pre><code class="language-c">GPIOB-&gt;ODR |= (1UL &lt;&lt; 0);
</code></pre><p>둘 다 결국 hardware register를 제어하지만, Bare-Metal에서는 register와 bit를 직접 다룬다.</p><hr><h2>2. Memory-Mapped I/O</h2><p>MCU 내부의 GPIO, UART, Timer, ADC 같은 peripheral은 CPU 관점에서 <strong>memory address를 가진 register 집합</strong>으로 보인다.</p><p>예를 들어 NUCLEO-F439ZI의 GPIOB:</p><pre><code class="language-text">GPIOB Base Address : 0x4002_0400
ODR Offset         : 0x14

GPIOB_ODR
= 0x4002_0400 + 0x14
= 0x4002_0414
</code></pre><p>CPU가 이 주소를 읽거나 쓰는 것이 곧 GPIO hardware를 제어하는 것이다.</p><pre><code class="language-text">CPU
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
Hardware
</code></pre><hr><h2>3. C에서 Register Address를 표현하는 방법</h2><p>직접 주소 방식의 대표적인 표현:</p><pre><code class="language-c">#define GPIOB_ODR (*(volatile unsigned int *)0x40020414UL)
</code></pre><p>이를 순서대로 해석하면:</p><pre><code class="language-text">0x40020414UL
    │
    └─ 주소값

(volatile unsigned int *)0x40020414UL
    │
    └─ 이 숫자를 32-bit register pointer로 취급

*(...)
    │
    └─ pointer가 가리키는 실제 memory location 접근
</code></pre><p>따라서:</p><pre><code class="language-c">GPIOB_ODR |= (1UL &lt;&lt; 0);
</code></pre><p>은 실제로 <code inline="">0x40020414</code> 주소의 bit0을 set하는 것이다.</p><hr><h2>4. <code inline="">volatile</code></h2><p>Hardware register는 CPU code 외부의 hardware에 의해 값이 바뀔 수 있다.</p><p>예:</p><ul><li><p>GPIO input</p></li><li><p>UART RX data</p></li><li><p>ADC conversion complete flag</p></li><li><p>Timer counter</p></li><li><p>Interrupt status flag</p></li></ul><p>따라서 compiler가 값을 register/cache에 보관하고 memory read를 생략하면 안 된다.</p><pre><code class="language-c">volatile unsigned int *reg;
</code></pre><p><code inline="">volatile</code>은 compiler에게:</p><blockquote><p>이 값은 예측할 수 없는 시점에 바뀔 수 있으므로 실제 memory access를 생략하지 마라.</p></blockquote><p>라는 의미를 전달한다.</p><hr><h2>5. Bit Manipulation 기본 패턴</h2><h3>Bit Set</h3><pre><code class="language-c">REG |= (1UL &lt;&lt; n);
</code></pre><p>특정 bit를 <code inline="">1</code>로 만든다.</p><h3>Bit Clear</h3><pre><code class="language-c">REG &amp;= ~(1UL &lt;&lt; n);
</code></pre><p>특정 bit만 <code inline="">0</code>으로 만든다.</p><h3>Bit Toggle</h3><pre><code class="language-c">REG ^= (1UL &lt;&lt; n);
</code></pre><p>해당 bit를 <code inline="">0 ↔ 1</code>로 반전한다.</p><h3>Bit Test</h3><pre><code class="language-c">if ((REG &amp; (1UL &lt;&lt; n)) != 0U)
{
    ...
}
</code></pre><p>특정 bit가 1인지 확인한다.</p><h3>여러 bit field 설정</h3><pre><code class="language-c">REG &amp;= ~(0x3UL &lt;&lt; shift);
REG |=  (value &lt;&lt; shift);
</code></pre><p>먼저 field를 clear한 뒤 원하는 값을 넣는다.</p><hr><h2>6. GPIO 예시</h2><p>PB0을 output으로 설정:</p><pre><code class="language-c">GPIOB-&gt;MODER &amp;= ~(0x3UL &lt;&lt; (0 * 2));
GPIOB-&gt;MODER |=  (0x1UL &lt;&lt; (0 * 2));
</code></pre><p><code inline="">MODER[1:0]</code>:</p><pre><code class="language-text">00 = Input
01 = Output
10 = Alternate Function
11 = Analog
</code></pre><hr><h2>7. Build Flow</h2><pre><code class="language-text">main.c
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
firmware.hex / firmware.bin
</code></pre><p>대표 도구:</p><pre><code class="language-bash">arm-none-eabi-gcc
arm-none-eabi-objdump
arm-none-eabi-objcopy
arm-none-eabi-size
arm-none-eabi-nm
</code></pre><hr><h2>8. Linker Script와 Startup File</h2><h3>Linker Script</h3><pre><code class="language-text">FLASH
 ├─ Vector Table
 ├─ .text
 └─ .data 초기값

RAM
 ├─ .data
 ├─ .bss
 ├─ Heap
 └─ Stack
</code></pre><h3>Startup File</h3><pre><code class="language-text">Reset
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
main()
</code></pre><hr><h2>9. Interrupt 기본 개념</h2><h3>ISR</h3><pre><code class="language-c">void EXTI15_10_IRQHandler(void)
{
    ...
}
</code></pre><h3>Vector Table</h3><p>각 exception/interrupt의 handler 주소를 저장한다.</p><h3>NVIC</h3><pre><code class="language-c">NVIC_EnableIRQ(EXTI15_10_IRQn);
</code></pre><p>으로 특정 IRQ를 활성화할 수 있다.</p><hr><h2>10. 이 프로젝트의 보드 기준</h2>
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

<hr><h2>11. 이후 Chapter에서 반복되는 공통 패턴</h2><pre><code class="language-text">1. RCC에서 peripheral clock enable
2. GPIO mode / Alternate Function 설정
3. Peripheral configuration register 설정
4. Peripheral enable
5. Status flag polling 또는 interrupt
6. Data register read/write
</code></pre><hr><h2>12. 핵심 정리</h2><ul><li><p>Peripheral register는 memory address에 존재한다.</p></li><li><p>Bare-Metal C는 그 주소를 C pointer/구조체로 직접 접근한다.</p></li><li><p><code inline="">volatile</code>은 hardware register 접근에서 중요하다.</p></li><li><p>Bit set/clear/toggle/test 패턴을 반복적으로 사용한다.</p></li><li><p>Firmware build는 preprocessing → compilation → assembly → linking 순서로 진행된다.</p></li><li><p><code inline="">main()</code> 전에 startup code가 실행된다.</p></li><li><p>Interrupt는 Vector Table + NVIC + ISR 구조로 동작한다.</p></li></ul></body></html><!--EndFragment-->
</body>
</html>