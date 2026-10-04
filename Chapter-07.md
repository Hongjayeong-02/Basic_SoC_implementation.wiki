# 07. GPIO

## Goal

GPIO input/output 동작을 register level에서 이해하고, LED 출력과 push button 입력을 직접 제어한다.

이 장의 핵심은 다음과 같다.

```text
GPIO Clock Enable
        ↓
MODER
        ↓
Input / Output
        ↓
IDR / ODR / BSRR
        ↓
Board Pin Behavior
```

또한 Ch02의 직접 주소 접근에서 한 단계 발전해:

```text
CMSIS Register Access
+
Driver Module
```

형태로 코드를 분리한다.

---

# 1. What is GPIO?

GPIO:

```text
General Purpose Input / Output
```

MCU pin을 software에서 일반적인 digital input 또는 output으로 사용할 수 있게 하는 peripheral이다.

대표적인 용도:

```text
LED
Button
Relay
Chip Select
Digital Sensor Input
Control Signal
```

GPIO pin 하나는 여러 mode를 가질 수 있다.

```text
Input
Output
Alternate Function
Analog
```

---

# 2. GPIO Block Concept

GPIO pin 하나를 단순화하면:

```text
                ┌──────────────┐
External Pin ──→│ Input Buffer │──→ IDR
                └──────────────┘

ODR / BSRR ───→ Output Driver ───→ External Pin
```

즉:

```text
IDR
→ 실제 pin의 입력 상태를 읽음

ODR / BSRR
→ pin에 출력할 값을 제어
```

한다.

---

# 3. Main GPIO Registers

주요 register:

```text
MODER   Mode Register
OTYPER  Output Type Register
OSPEEDR Output Speed Register
PUPDR   Pull-up / Pull-down Register
IDR     Input Data Register
ODR     Output Data Register
BSRR    Bit Set / Reset Register
AFR     Alternate Function Register
```

이번 장에서 가장 중요한 것은:

```text
MODER
IDR
ODR
BSRR
PUPDR
```

이다.

---

# 4. GPIO Clock Enable

GPIO peripheral도 clock이 있어야 동작한다.

GPIOB:

```c
RCC->AHB1ENR |= RCC_AHB1ENR_GPIOBEN;
```

GPIOC:

```c
RCC->AHB1ENR |= RCC_AHB1ENR_GPIOCEN;
```

즉:

```text
RCC
 ↓
AHB1ENR
 ↓
GPIO Clock Enable
 ↓
GPIO Register Works
```

---

# 5. Why Clock Enable Comes First

GPIO register를 설정하기 전에 peripheral clock을 먼저 켜야 한다.

Wrong order:

```text
Write GPIO registers
        ↓
GPIO clock OFF
        ↓
Peripheral may not respond correctly
```

Correct:

```text
Enable GPIO Clock
        ↓
Configure MODER
        ↓
Read / Write GPIO
```

이 pattern은 거의 모든 STM32 peripheral에서 반복된다.

```text
Clock
→ Configuration
→ Enable / Operation
```

---

# 6. MODER

`GPIOx_MODER`는 pin mode를 결정한다.

각 pin마다 **2 bits**를 사용한다.

```text
00 = Input
01 = General Purpose Output
10 = Alternate Function
11 = Analog
```

Pin `n`의 bit 위치:

```text
[(2n + 1):(2n)]
```

---

# 7. PB0 MODER Mapping

PB0:

```text
n = 0
```

따라서:

```text
MODER[1:0]
```

이다.

Output mode:

```text
01
```

설정:

```c
GPIOB->MODER &= ~(0x3UL << (0 * 2));
GPIOB->MODER |=  (0x1UL << (0 * 2));
```

---

# 8. Why Clear Before Set?

단순히:

```c
GPIOB->MODER |= 1U;
```

라고 쓰면 기존 값에 따라 문제가 생길 수 있다.

예:

```text
현재 MODER[1:0] = 11
```

여기에:

```text
01
```

을 OR하면:

```text
11 OR 01 = 11
```

이므로 output mode가 되지 않는다.

따라서:

```text
Clear Field
   ↓
Set New Value
```

순서가 안전하다.

---

# 9. PC13 MODER Mapping

Button pin:

```text
PC13
```

Pin number:

```text
13
```

bit position:

```text
13 × 2 = 26
```

따라서:

```text
MODER[27:26]
```

이다.

Input mode:

```text
00
```

설정:

```c
GPIOC->MODER &= ~(0x3UL << (13 * 2));
```

---

# 10. PUPDR

Input pin은 floating 상태가 되면 외부 noise 때문에 값이 불안정해질 수 있다.

`PUPDR`은 내부 pull resistor를 설정한다.

각 pin마다 2bit:

```text
00 = No Pull
01 = Pull-up
10 = Pull-down
11 = Reserved
```

Example:

```c
GPIOC->PUPDR &= ~(0x3UL << (13 * 2));
```

는:

```text
PC13 = No Pull
```

이다.

---

# 11. Why No Internal Pull for B1?

NUCLEO-F439ZI의 B1은 board 회로에서 이미 electrical level이 결정되는 구조다.

따라서 실습에서는:

```text
No Pull
```

을 사용한다.

중요:

> 버튼의 active level은 MCU datasheet가 아니라 **board schematic**을 확인해야 한다.

이 보드에서 B1은:

```text
Not Pressed = LOW
Pressed     = HIGH
```

로 사용했다.

즉:

```text
Active-HIGH
```

이다.

---

# 12. IDR

Input Data Register:

```c
GPIOC->IDR
```

실제 external pin 상태를 읽는다.

PC13:

```c
GPIOC->IDR & (1U << 13)
```

---

# 13. Bit Masking Input

Button mask:

```c
#define BTN_PIN (1U << 13)
```

Read:

```c
GPIOC->IDR & BTN_PIN
```

Case 1:

```text
IDR bit13 = 0
```

↓

```text
0 & 1 = 0
```

Case 2:

```text
IDR bit13 = 1
```

↓

```text
1 & 1 = 1
```

---

# 14. Button Function

```c
bool get_btn_state(void)
{
    return ((GPIOC->IDR & BTN_PIN) != 0U);
}
```

의미:

```text
Read IDR bit13
     ↓
0?
→ false

1?
→ true
```

---

# 15. Why Use `bool`?

Button state는 본질적으로 두 상태다.

```text
Pressed
Not Pressed
```

따라서:

```c
bool
```

이 의미상 적절하다.

`uint32_t`로도 구현 가능하지만:

```c
bool btn_state;
```

가 코드 의도를 더 명확하게 표현한다.

---

# 16. ODR

Output Data Register:

```c
GPIOB->ODR
```

각 bit가 해당 output pin과 대응된다.

```text
ODR[0]  → PB0
ODR[1]  → PB1
...
ODR[15] → PB15
```

PB0 High:

```c
GPIOB->ODR |= (1U << 0);
```

PB0 Low:

```c
GPIOB->ODR &= ~(1U << 0);
```

Toggle:

```c
GPIOB->ODR ^= (1U << 0);
```

---

# 17. Read-Modify-Write Problem

다음 코드:

```c
GPIOB->ODR |= (1U << 0);
```

는 실제 CPU 관점에서:

```text
1. Read ODR
2. OR bit0
3. Write ODR
```

이다.

즉:

```text
Read-Modify-Write
```

이다.

---

# 18. Why Can RMW Be Dangerous?

예를 들어:

```text
Main code
→ ODR bit0 변경

Interrupt
→ ODR bit1 변경
```

한다고 하자.

CPU가 ODR을 읽은 뒤 interrupt가 발생하면:

```text
Main reads old ODR
       ↓
Interrupt changes bit1
       ↓
Main resumes
       ↓
Main writes old value + bit0
       ↓
Interrupt change can be lost
```

즉 race condition이 발생할 수 있다.

---

# 19. BSRR

STM32 GPIO에는 이런 문제를 줄이기 위한:

```text
BSRR
Bit Set / Reset Register
```

가 있다.

32-bit register 구조:

```text
31               16 15                0
+------------------+-------------------+
| Reset Bits       | Set Bits          |
+------------------+-------------------+
```

---

# 20. BSRR Set

PB0 set:

```c
GPIOB->BSRR = (1U << 0);
```

Lower 16 bits:

```text
bit0 = 1
```

을 write하면:

```text
PB0 = HIGH
```

가 된다.

---

# 21. BSRR Reset

PB0 reset은 upper 16 bits를 사용한다.

PB0 reset bit:

```text
0 + 16 = bit16
```

따라서:

```c
GPIOB->BSRR = (1U << 16);
```

↓

```text
PB0 = LOW
```

---

# 22. Why BSRR Is Atomic

ODR:

```text
READ
 ↓
MODIFY
 ↓
WRITE
```

BSRR:

```text
WRITE
```

한 번으로 끝난다.

따라서 특정 pin set/reset 시 다른 pin state를 읽고 다시 쓰지 않는다.

그래서:

```text
Atomic Bit Set / Reset
```

이라고 표현한다.

---

# 23. Important Coding Style

BSRR은 write operation이므로:

```c
GPIOB->BSRR = LED_SET;
```

처럼 direct assignment가 자연스럽다.

굳이:

```c
GPIOB->BSRR |= LED_SET;
```

처럼 Read-Modify-Write 형태로 만들 필요가 없다.

특히 hardware register는 register 특성에 따라 read value나 side effect가 다를 수 있으므로:

> Write-only 또는 command-style register는 가능한 direct write를 사용하는 것이 안전하다.

---

# 24. LED Definitions

NUCLEO-F439ZI:

```text
LD1 → PB0
```

Set:

```c
#define LED_SET (1U << 0)
```

Reset:

```c
#define LED_RESET (1U << 16)
```

Toggle mask:

```c
#define LED_PIN (1U << 0)
```

---

# 25. GPIO Driver

## `gpio.h`

```c
#ifndef GPIO_H__
#define GPIO_H__

#include <stdbool.h>
#include "stm32f4xx.h"

void led_init(void);
void led_on(void);
void led_off(void);
void led_toggle(void);

void button_init(void);
bool get_btn_state(void);

#endif
```

---

# 26. `gpio.c`

```c
#include "gpio.h"

#define LED_SET      (1U << 0)
#define LED_RESET    (1U << 16)
#define LED_PIN      (1U << 0)

#define BTN_PIN      (1U << 13)

void led_init(void)
{
    /* Enable GPIOB clock */
    RCC->AHB1ENR |= RCC_AHB1ENR_GPIOBEN;

    /* PB0 -> General Purpose Output */
    GPIOB->MODER &= ~(0x3UL << (0 * 2));
    GPIOB->MODER |=  (0x1UL << (0 * 2));
}

void led_on(void)
{
    GPIOB->BSRR = LED_SET;
}

void led_off(void)
{
    GPIOB->BSRR = LED_RESET;
}

void led_toggle(void)
{
    GPIOB->ODR ^= LED_PIN;
}

void button_init(void)
{
    /* Enable GPIOC clock */
    RCC->AHB1ENR |= RCC_AHB1ENR_GPIOCEN;

    /* PC13 -> Input */
    GPIOC->MODER &= ~(0x3UL << (13 * 2));

    /* No Pull */
    GPIOC->PUPDR &= ~(0x3UL << (13 * 2));
}

bool get_btn_state(void)
{
    return ((GPIOC->IDR & BTN_PIN) != 0U);
}
```

---

# 27. Why `led_toggle()` Still Uses ODR

`BSRR`은:

```text
Set
Reset
```

을 직접 수행하는 register다.

하지만 hardware에:

```text
Toggle this bit
```

명령이 따로 있는 것은 아니다.

현재 state를 반전하려면:

```text
Current State
    ↓
Invert
```

가 필요하다.

그래서 간단한 실습에서는:

```c
GPIOB->ODR ^= LED_PIN;
```

를 사용한다.

---

# 28. Main Practice Code

```c
#include <stdbool.h>
#include "gpio.h"

int main(void)
{
    bool btn_state;

    led_init();
    button_init();

    while (1)
    {
        btn_state = get_btn_state();

        if (btn_state)
        {
            led_on();
        }
        else
        {
            led_off();
        }
    }
}
```

---

# 29. Code Flow

```text
Reset
  ↓
led_init()
  ↓
button_init()
  ↓
while(1)
  ↓
Read PC13 IDR
  ↓
Pressed?
 ┌───────┴────────┐
Yes               No
 ↓                 ↓
BSRR Set        BSRR Reset
 ↓                 ↓
LED ON           LED OFF
```

---

# 30. Polling

현재 코드는:

```c
while (1)
{
    btn_state = get_btn_state();
}
```

형태로 계속 button register를 읽는다.

이를:

```text
Polling
```

이라고 한다.

CPU 동작:

```text
Read IDR
 ↓
Read IDR
 ↓
Read IDR
 ↓
Read IDR
 ↓
...
```

버튼이 눌리지 않아도 계속 확인한다.

---

# 31. Polling Advantage

장점:

```text
Simple
Easy to understand
Easy to debug
```

작은 프로그램이나 초기 bring-up에 적합하다.

---

# 32. Polling Disadvantage

단점:

```text
CPU keeps checking
```

이므로 CPU time을 계속 소비한다.

예를 들어 버튼이 10초 동안 한 번도 눌리지 않아도 CPU는 수백만 번 IDR을 읽을 수 있다.

---

# 33. Interrupt Alternative

Ch14에서는 같은 PC13 button을:

```text
Polling
```

이 아니라:

```text
EXTI Interrupt
```

로 처리한다.

구조:

```text
CPU doing other work
       ↓
Button Edge
       ↓
EXTI
       ↓
NVIC
       ↓
ISR
```

따라서 Ch07과 Ch14를 비교하면:

```text
Polling vs Interrupt
```

차이를 명확히 이해할 수 있다.

---

# 34. Input Debouncing

Mechanical button은 한 번 눌러도 실제 electrical waveform이 완벽하게 한 번만 변하지 않을 수 있다.

Concept:

```text
Ideal

0 ────────┐
          └──────── 1
```

실제 mechanical contact:

```text
0 ───┐ ┌─┐ ┌──────
     └─┘ └─┘
```

짧은 시간 동안 여러 번 HIGH/LOW가 반복될 수 있다.

이를:

```text
Switch Bounce
```

라고 한다.

---

# 35. Does Ch07 Need Debouncing?

현재 polling example은:

```text
Pressed while HIGH
→ LED ON
```

이므로 bounce가 있어도 단순 LED level 표시에서는 큰 문제가 없을 수 있다.

하지만:

```text
Button press count
Toggle once per press
Interrupt event
```

같은 동작에서는 debounce가 중요해진다.

Software debounce:

```text
Detect edge
 ↓
Wait small interval
 ↓
Read again
 ↓
Confirm
```

또는 hardware debounce를 사용할 수 있다.

---

# 36. Board Porting

원서의 NUCLEO-F411과 NUCLEO-F439ZI는 board connection이 다르다.

대표적으로 LED:

```text
Book board
PA5

NUCLEO-F439ZI
PB0
```

따라서 원서에서:

```c
GPIOA
bit5
```

를 사용하는 코드를 그대로 복사하면 LD1이 동작하지 않는다.

---

# 37. What Must Change?

LED porting:

```text
GPIOA → GPIOB
GPIOA clock bit → GPIOB clock bit
Pin 5 → Pin 0
MODER[11:10] → MODER[1:0]
ODR[5] → ODR[0]
```

즉 단순 pin number 하나만 바꾸는 문제가 아니다.

관련된 모든 register field가 같이 바뀐다.

---

# 38. Button Polarity Difference

원서 board와 F439ZI board는 B1 electrical behavior도 다를 수 있다.

F439ZI 실습:

```text
B1 = active-HIGH
```

따라서:

```c
if (get_btn_state())
{
    led_on();
}
```

가 자연스럽다.

나중에 EXTI에서도:

```text
Rising Edge
```

를 사용한다.

---

# 39. GPIO as Peripheral Multiplexer

GPIO는 단순 input/output만 하는 peripheral이 아니다.

Pin 하나가:

```text
GPIO
UART
SPI
I2C
Timer
ADC
```

등 여러 기능을 가질 수 있다.

`MODER = 10`:

```text
Alternate Function
```

으로 바꾸고 AFR에서 기능을 선택한다.

Example:

```text
PD8
GPIO
or
USART3_TX
```

Ch10 UART에서 이 기능을 사용한다.

---

# 40. GPIO Register Mapping Summary

```text
GPIO Base
   │
   ├── +0x00 MODER
   ├── +0x04 OTYPER
   ├── +0x08 OSPEEDR
   ├── +0x0C PUPDR
   ├── +0x10 IDR
   ├── +0x14 ODR
   ├── +0x18 BSRR
   └── ... AFR
```

Ch02에서 배운:

```text
Base Address + Offset
```

개념이 그대로 사용된다.

---

# 41. Software Driver Abstraction

Main에서는 이제:

```c
led_on();
```

이라고만 쓴다.

Main은:

```text
Which register?
Which bit?
```

를 신경 쓰지 않는다.

`gpio.c`가 hardware detail을 담당한다.

```text
Application
    ↓
GPIO Driver
    ↓
CMSIS Register
    ↓
Hardware
```

---

# 42. Why Separate `.c` and `.h`?

Header:

```text
What can other files call?
```

Implementation:

```text
How does it work?
```

예:

`gpio.h`:

```c
void led_on(void);
```

`gpio.c`:

```c
void led_on(void)
{
    GPIOB->BSRR = LED_SET;
}
```

이렇게 interface와 implementation을 분리한다.

---

# 43. Verification

## Build

```bash
make clean
make
```

기록된 build result:

```text
text = 800 bytes
data = 0
bss  = 2560
```

---

# 44. Board Test

Expected:

```text
B1 Released
→ PC13 LOW
→ LED OFF

B1 Pressed
→ PC13 HIGH
→ LED ON
```

---

# 45. Debugger Register Test

Watch:

```text
GPIOC->IDR
GPIOB->ODR
GPIOB->MODER
GPIOC->MODER
```

Button을 누르면서:

```text
GPIOC->IDR bit13
0 → 1
```

변화를 확인한다.

---

# 46. BSRR Verification

Debugger에서:

```c
led_on();
```

실행 후:

```text
ODR[0] = 1
```

확인.

```c
led_off();
```

실행 후:

```text
ODR[0] = 0
```

확인.

BSRR는 write register이므로 debugger에서 BSRR 자체 값이 기대와 다르게 보일 수 있다.

중요한 것은 실제 결과 register인:

```text
ODR
```

와 pin state다.

---

# 47. Screenshot to Add

재실습 후:

```text
images/ch07_build.png
images/ch07_button_off.jpg
images/ch07_button_on.jpg
images/ch07_idr_debug.png
images/ch07_odr_debug.png
```

특히:

```text
B1 Released / Pressed
```

두 장을 비교해서 넣으면 좋다.

---

# 48. Good Verification Layout

Wiki에서는:

```text
Board
 │
 ├── Button Released → LED OFF
 │
 └── Button Pressed  → LED ON

Debugger
 │
 ├── IDR[13] 0 → 1
 │
 └── ODR[0]  0 → 1
```

를 같이 보여주면 software register와 실제 board behavior가 연결된다.

---

# 49. Key Questions

### Q1. How many MODER bits does one GPIO pin use?

2 bits.

---

### Q2. What does `MODER = 01` mean?

General Purpose Output.

---

### Q3. What is IDR?

Input Data Register.

External pin의 digital level을 읽는다.

---

### Q4. What is ODR?

Output Data Register.

GPIO output state를 저장한다.

---

### Q5. Why use BSRR?

특정 pin을 Read-Modify-Write 없이 atomic하게 set/reset하기 위해.

---

### Q6. What do BSRR lower 16 bits do?

GPIO output bit set.

---

### Q7. What do BSRR upper 16 bits do?

GPIO output bit reset.

---

### Q8. Why is PB0 reset using bit16?

BSRR reset field가 bit16부터 시작하기 때문이다.

```text
PB0 reset
→ bit 0 + 16
→ bit16
```

---

### Q9. What is polling?

CPU가 peripheral status/input을 반복적으로 읽으며 event를 확인하는 방식.

---

### Q10. Why must the board schematic be checked?

LED/button의 실제 MCU pin과 electrical polarity는 board마다 다를 수 있기 때문이다.

---

# 50. Key Takeaways

```text
GPIO
 │
 ├── MODER
 │    └── Input / Output / AF / Analog
 │
 ├── IDR
 │    └── Read pin
 │
 ├── ODR
 │    └── Output state / toggle
 │
 ├── BSRR
 │    └── Atomic set/reset
 │
 └── PUPDR
      └── Input bias
```

핵심은 다음과 같다.

1. GPIO peripheral도 먼저 clock을 enable해야 한다.
2. Pin 하나당 MODER 2bit를 사용한다.
3. Input은 IDR에서 읽는다.
4. Output state는 ODR로 제어할 수 있다.
5. 단순 set/reset에는 BSRR이 RMW보다 안전하다.
6. BSRR lower 16bit는 set, upper 16bit는 reset이다.
7. Button polarity와 LED pin은 board schematic을 확인해야 한다.
8. 현재 실습은 polling 방식이며 Ch14에서 interrupt 방식으로 확장된다.
9. Driver를 `.c/.h`로 분리하면 application과 hardware implementation을 분리할 수 있다.