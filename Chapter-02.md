# 02. Peripheral Registers

## Goal

Understand how the CPU accesses peripheral hardware through memory-mapped registers.

---

## Memory-Mapped I/O

In STM32, peripheral registers are mapped into the processor address space.

```text id="yp6r9u"
CPU
 ↓
Address Bus
 ↓
Peripheral Register
 ↓
GPIO / UART / Timer / ADC
```

**핵심 개념**

MCU의 GPIO, UART, Timer 같은 주변장치는 별도의 명령어로 접근하는 것이 아니라,  
특정 메모리 주소에 배치된 **Register**를 읽고 쓰는 방식으로 제어한다.

즉 CPU 입장에서는 Peripheral Register도 하나의 memory address처럼 보인다.

---

## Register Access

A peripheral register can be accessed using a pointer.

```c id="sq7jzf"
#define REG_ADDR 0x40020000U

volatile unsigned int *reg =
    (volatile unsigned int *)REG_ADDR;
```

Write:

```c id="3m1k60"
*reg = 0x01;
```

Read:

```c id="gac6qc"
unsigned int value = *reg;
```

### Why `volatile`?

`volatile` tells the compiler that the value can change outside normal program flow.

**왜 필요한가?**

Peripheral Register의 값은 CPU 코드 외부의 하드웨어에 의해 변경될 수 있다.

예:

```text id="7f80t2"
UART receives data
        ↓
Status Register changes
```

컴파일러가 일반 변수처럼 최적화하면 register를 다시 읽지 않을 수 있기 때문에,  
hardware register 접근에는 보통 `volatile`이 필요하다.

---

## Bit Operations

Peripheral registers are commonly controlled bit by bit.

Set bit:

```c id="g86ce1"
REG |= (1U << 5);
```

Clear bit:

```c id="v81qze"
REG &= ~(1U << 5);
```

Toggle bit:

```c id="dd13qf"
REG ^= (1U << 5);
```

Read bit:

```c id="9oknma"
if (REG & (1U << 5))
{
}
```

**핵심**

하나의 register 안에는 여러 hardware control field가 들어 있기 때문에  
전체 값을 덮어쓰기보다 필요한 bit만 수정하는 방식이 중요하다.

---

## Read-Modify-Write

Typical register control:

```c id="d5zlsb"
REG &= ~(3U << 4);
REG |=  (1U << 4);
```

Flow:

```text id="8q1d0j"
Read Register
     ↓
Modify Target Bits
     ↓
Write Register
```

이 패턴을 **Read-Modify-Write**라고 한다.

Register의 다른 bit 값을 유지하면서 특정 field만 수정할 때 사용한다.

---

## Register Structure

A register may contain multiple fields.

```text id="9c9d3r"
31                         8 7       4 3       0
+---------------------------+---------+---------+
|         Reserved          | MODE    | ENABLE  |
+---------------------------+---------+---------+
```

Each field controls a different hardware function.

---

## Example

```c id="chpzst"
#define GPIOA_MODER (*(volatile unsigned int *)0x40020000U)

GPIOA_MODER &= ~(3U << 10);
GPIOA_MODER |=  (1U << 10);
```

This changes only the target GPIO mode bits.

---

## Key Points

- Peripheral registers are mapped into memory space.
- Registers are accessed through addresses.
- `volatile` is required for hardware-controlled values.
- Bit masking is used to modify individual fields.
- Read-Modify-Write preserves unrelated register bits.

**정리**

Bare-metal programming의 핵심은 결국:

```text id="i5nayf"
Address
  ↓
Register
  ↓
Bit Field
  ↓
Hardware Behavior
```

를 이해하는 것이다.