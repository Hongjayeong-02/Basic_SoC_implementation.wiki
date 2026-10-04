06. CMSIS
> **Source status:** Notion Ch06 기반. NUCLEO-F439ZI에서 CMSIS register mapping으로 LD1(PB0)을 제어한 실습 코드가 기록되어 있다.
Goal
Ch02에서 직접 만들었던:
```c
(*(volatile unsigned int *)0x40020400)
```

형태의 register access를 CMSIS 구조체 기반 표현으로 바꾼다.
핵심은 CMSIS가 하드웨어를 추상화해서 "다른 동작"을 만드는 것이 아니라, 같은 주소와 같은 bit field를 사람이 읽기 쉬운 이름으로 표현한다는 점이다.
---
1. What is CMSIS?
CMSIS는 Cortex Microcontroller Software Interface Standard다.
ARM Cortex-M core를 사용하는 MCU에서:
Core register
NVIC
SysTick
device header
peripheral register structure
를 표준적인 C 표현으로 사용할 수 있게 한다.
STM32에서는 ARM의 CMSIS core header와 ST의 STM32 device header가 같이 사용된다.
---
2. From Address to Structure
Ch02 방식:
```c
#define GPIOB_MODER \
    (*(volatile unsigned int *)0x40020400UL)
```
CMSIS 방식:
```c
GPIOB->MODER
```
겉보기에는 완전히 다르지만 실제 의미는 같다.
대표적인 구조:
```c
typedef struct
{
    __IO uint32_t MODER;    /* 0x00 */
    __IO uint32_t OTYPER;   /* 0x04 */
    __IO uint32_t OSPEEDR;  /* 0x08 */
    __IO uint32_t PUPDR;    /* 0x0C */
    __IO uint32_t IDR;      /* 0x10 */
    __IO uint32_t ODR;      /* 0x14 */
    /* ... */
} GPIO_TypeDef;
```
그리고 GPIOB base address를 구조체 pointer로 매핑한다.
```c
#define GPIOB ((GPIO_TypeDef *)0x40020400UL)
```
---
3. Why Does `GPIOB->ODR` Reach `0x40020414`?
구조체 base:
```text
GPIOB = 0x40020400
```
`ODR`은 구조체에서 offset `0x14`.
따라서:
```text
GPIOB->ODR
=
*(0x40020400 + 0x14)

=
*(0x40020414)
```
결국 Ch02에서 직접 계산한 주소와 동일하다.
```text
Raw Address Method
        │
        ├── GPIOB_BASE + 0x14
        │
        ▼
      ODR
        ▲
        │
CMSIS Structure Method
```
---
4. `__IO`
CMSIS에서 register member는 자주:
```c
__IO uint32_t
```
로 선언된다.
보통 `__IO`는 volatile 의미를 포함한다.
즉:
```text
__IO
≈ volatile
```
로 이해할 수 있다.
하드웨어 register는 CPU 외부 요인에 의해 값이 바뀔 수 있으므로 compiler가 access를 제거하거나 재사용하지 않게 해야 한다.
---
5. Device Selection
실습에서는 compiler에:
```text
STM32F439xx
```
를 define한다.
예:
```make
-DSTM32F439xx
```
그러면:
```c
#include "stm32f4xx.h"
```
에서 target MCU에 맞는 device header가 선택된다.
이 define이 빠지면 device-specific register definition을 정상적으로 가져오지 못할 수 있다.
---
6. Practice Code
```c
#include "stm32f4xx.h"

#define LD1_PIN (1UL << 0)

static void delay(volatile unsigned int count)
{
    while (count--)
    {
        __NOP();
    }
}

int main(void)
{
    /* GPIOB clock enable */
    RCC->AHB1ENR |= RCC_AHB1ENR_GPIOBEN;

    /* PB0 -> output */
    GPIOB->MODER &= ~(0x3UL << (0 * 2));
    GPIOB->MODER |=  (0x1UL << (0 * 2));

    while (1)
    {
        GPIOB->ODR ^= LD1_PIN;
        delay(800000);
    }
}
```
---
7. Raw Register vs CMSIS
Ch02:
```c
RCC_AHB1ENR |= GPIOBEN;
```
Ch06:
```c
RCC->AHB1ENR |= RCC_AHB1ENR_GPIOBEN;
```
하드웨어가 받는 결과는 동일하다.
차이는 사람이 코드를 읽을 때:
```text
0x40023830 bit1
```
보다:
```text
RCC AHB1 Enable Register
GPIOB Enable
```
라고 의미를 바로 읽을 수 있다는 점이다.
---
8. Why Binary Size Increased
Ch02와 Ch06의 binary 크기는 단순 비교하면 안 된다.
Ch06부터 함께 바뀐 요소가 있다.
```text
Hardware FPU ABI
Full Startup Vector Table
SystemInit()
CMSIS Device Support
```
Notion 기록:
```text
Ch02 .text = 252 bytes
Ch06 .text = 664 bytes
```
이 차이를 **"CMSIS 구조체 문법이 무거워서"**라고 해석하면 안 된다.
`GPIOB->MODER` 자체는 raw pointer access와 같은 register access로 compile될 수 있다.
---
9. CMSIS and HAL Are Different
CMSIS:
```c
GPIOB->ODR |= ...
```
HAL:
```c
HAL_GPIO_WritePin(...)
```
CMSIS는 register definition과 core interface에 가깝다.
HAL은 그 위에서 function API를 제공하는 더 높은 abstraction layer다.
```text
Application
    ↓
HAL
    ↓
CMSIS / Device Header
    ↓
Registers
    ↓
Hardware
```
이 프로젝트에서는 register-level 이해를 위해 HAL 대신 CMSIS register access를 중심으로 사용한다.
---
Verification
Build
```bash
make
```
Board
확인:
```text
LD1(PB0) blink
```
Debugger
Watch 창에서:
```text
RCC->AHB1ENR
GPIOB->MODER
GPIOB->ODR
```
값 변화를 확인하면 좋다.
Screenshot to Add
```text
images/ch06_build.png
images/ch06_gpio_registers.png
images/ch06_led.gif
```
---
Key Points
CMSIS는 주소를 없애는 것이 아니라 주소를 구조체와 이름으로 표현한다.
구조체 member offset이 실제 register offset과 일치한다.
`GPIOB->ODR`은 결국 `GPIOB_BASE + 0x14` 접근이다.
CMSIS와 HAL은 같은 개념이 아니다.
Register-level 사고방식은 그대로 유지된다.