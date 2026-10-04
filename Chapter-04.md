# 04. Linker Script & Startup Code

## Goal

Understand what happens **before `main()`** in a bare-metal Cortex-M system.

In this chapter:

- Define STM32F439ZI Flash and SRAM layout
- Write a linker script
- Understand `.text`, `.data`, `.bss`
- Understand VMA and LMA
- Build the interrupt vector table
- Understand MSP initialization
- Implement `Reset_Handler`
- Copy `.data` from Flash to RAM
- Clear `.bss`
- Enter `main()`
- Verify linker symbols with GNU tools

---

# 1. What Happens Before `main()`?

A bare-metal MCU does **not** start directly from:

```c
int main(void)
{
}
```

After reset, Cortex-M hardware first reads the **Vector Table**.

```text
Reset
  │
  ▼
Vector Table
  │
  ├── Word 0 → Initial MSP
  │
  └── Word 1 → Reset_Handler
                │
                ▼
          Runtime Init
                │
                ├── Copy .data
                ├── Clear .bss
                ├── SystemInit()
                │
                ▼
              main()
```

이 과정이 정상적으로 수행되어야 C 언어가 기대하는 초기 상태가 만들어진다.

---

# 2. STM32F439ZI Memory

This project targets:

```text
MCU  : STM32F439ZI
Core : ARM Cortex-M4
```

Main memories used in this practice:

```text
FLASH
Start : 0x08000000
Size  : 2 MB

SRAM
Start : 0x20000000
Size  : 128 KB
```

The STM32F439ZI also has CCM RAM:

```text
CCM RAM
Start : 0x10000000
Size  : 64 KB
```

but this chapter does not use it.

---

# 3. Memory Layout

Conceptually:

```text
0x08000000
┌─────────────────────────┐
│ Vector Table            │
│ .isr_vector             │
├─────────────────────────┤
│ Program Code            │
│ .text                   │
├─────────────────────────┤
│ Constants               │
│ .rodata                 │
├─────────────────────────┤
│ Initial values of .data │
└─────────────────────────┘
          FLASH


0x20000000
┌─────────────────────────┐
│ .data                   │
├─────────────────────────┤
│ .bss                    │
├─────────────────────────┤
│ Heap                    │
├─────────────────────────┤
│                         │
│ Stack                   │
└─────────────────────────┘
0x20020000
          SRAM
```

---

# 4. What Is a Linker Script?

The linker combines object files:

```text
main.o
startup.o
driver.o
...
```

into one executable.

But it must know:

```text
Where does FLASH begin?
How large is FLASH?

Where does RAM begin?
How large is RAM?

Where should .text go?
Where should .data run?
Where should .bss go?
Where is the stack?
```

이 정보를 linker에게 주는 파일이:

```text
linker.ld
```

이다.

---

# 5. MEMORY Block

A linker script first defines physical memory regions.

Reference implementation matching this project:

```ld
MEMORY
{
    FLASH (rx)  : ORIGIN = 0x08000000, LENGTH = 2048K
    RAM   (rwx) : ORIGIN = 0x20000000, LENGTH = 128K
}
```

Meaning:

```text
FLASH
Origin = 0x08000000
Length = 2048 KB
Permission = Read + Execute

RAM
Origin = 0x20000000
Length = 128 KB
Permission = Read + Write + Execute
```

---

# 6. `_estack`

The initial stack pointer should point near the top of SRAM.

```ld
_estack = ORIGIN(RAM) + LENGTH(RAM);
```

Calculation:

```text
RAM Start
= 0x20000000

RAM Size
= 128 KB
= 0x00020000

_estack
= 0x20000000 + 0x00020000

= 0x20020000
```

This exactly matches the recorded Ch04 verification:

```text
20020000 R _estack
```

---

# 7. Why Does the Stack Start at the Top?

The stack conventionally grows toward lower addresses.

```text
High Address
0x20020000
     │
     │ Initial MSP
     ▼
┌───────────────┐
│ Stack         │
│      ↓        │
│      ↓        │
│      ↓        │
├───────────────┤
│ Free RAM      │
├───────────────┤
│ Heap          │
├───────────────┤
│ .bss          │
├───────────────┤
│ .data         │
└───────────────┘
0x20000000
Low Address
```

따라서 SRAM 끝 주소를 초기 MSP로 사용하는 구조가 자연스럽다.

---

# 8. SECTIONS

The next major part of a linker script is:

```ld
SECTIONS
{
    ...
}
```

This determines where each section is placed.

Typical sections:

```text
.isr_vector
.text
.rodata
.data
.bss
heap / stack reservation
```

---

# 9. Vector Table Section

```ld
.isr_vector :
{
    . = ALIGN(4);
    KEEP(*(.isr_vector))
    . = ALIGN(4);
} > FLASH
```

Vector Table은 Flash의 시작 부분에 위치해야 한다.

Important:

```ld
KEEP(*(.isr_vector))
```

Without `KEEP`, linker garbage collection could remove the section if it appears unreferenced from ordinary C code.

하지만 Vector Table은 CPU가 **하드웨어적으로 읽는 데이터**이므로 반드시 유지해야 한다.

---

# 10. `.text`

Program instructions normally go to Flash.

```ld
.text :
{
    . = ALIGN(4);

    *(.text)
    *(.text*)
    *(.rodata)
    *(.rodata*)

    . = ALIGN(4);
} > FLASH
```

Includes:

```text
Functions
Machine Instructions
Read-only constants
```

---

# 11. `.data`

Example:

```c
unsigned int g_blink_count = 5;
```

This variable has an initial value.

Therefore:

```text
Section = .data
```

At runtime the CPU expects:

```text
g_blink_count
→ RAM
→ value = 5
```

But RAM loses its content when power is removed.

So where does `5` come from?

```text
FLASH
```

---

# 12. `.data` Has Two Addresses

This is one of the most important linker concepts.

`.data` has:

### Load Memory Address — LMA

Where its initial contents are stored in the firmware image.

```text
FLASH
```

### Virtual / Run Memory Address — VMA

Where the variable actually exists while the program runs.

```text
RAM
```

Concept:

```text
FLASH
┌──────────────┐
│ Initial 5    │
└──────────────┘
       │
       │ Reset_Handler copies
       ▼
RAM
┌──────────────┐
│ g_blink_count│
│ value = 5    │
└──────────────┘
```

---

# 13. `.data` in Linker Script

Reference structure:

```ld
_sidata = LOADADDR(.data);

.data :
{
    . = ALIGN(4);

    _sdata = .;

    *(.data)
    *(.data*)

    . = ALIGN(4);

    _edata = .;
} > RAM AT> FLASH
```

Key line:

```ld
> RAM AT> FLASH
```

means:

```text
VMA = RAM
LMA = FLASH
```

---

# 14. `_sidata`, `_sdata`, `_edata`

These symbols communicate memory addresses to startup code.

```text
_sidata
│
└── Source of .data initial values in FLASH

_sdata
│
└── Start of .data runtime region in RAM

_edata
│
└── End of .data runtime region in RAM
```

Startup code performs:

```text
src = _sidata
dst = _sdata

while (dst < _edata)
{
    *dst++ = *src++;
}
```

---

# 15. `.bss`

Example:

```c
unsigned int g_toggle_flag;
```

There is no explicit initializer.

C language guarantees static-storage variables are initialized to zero.

Therefore before `main()`:

```text
g_toggle_flag = 0
```

must already be true.

---

# 16. Why Doesn't `.bss` Need Flash Data?

Suppose `.bss` contains 20 KB of zero-initialized data.

It would be wasteful to store:

```text
20 KB of zeros
```

inside Flash.

Instead firmware stores only:

```text
Start address
End address
```

and startup code fills the region with zero.

```text
.bss RAM
┌────────────┐
│ ?????????? │
└────────────┘
      │
      │ startup
      ▼
┌────────────┐
│ 0000000000 │
└────────────┘
```

---

# 17. `.bss` Linker Section

```ld
.bss :
{
    . = ALIGN(4);

    _sbss = .;

    *(.bss)
    *(.bss*)
    *(COMMON)

    . = ALIGN(4);

    _ebss = .;
} > RAM
```

Symbols:

```text
_sbss = start of .bss
_ebss = end of .bss
```

Startup code loops from `_sbss` to `_ebss` and stores zero.

---

# 18. Heap & Stack Reservation

The Notion record states that this project reserves:

```text
Heap + Stack = 2560 bytes
```

A typical linker section is:

```ld
._user_heap_stack :
{
    . = ALIGN(8);

    PROVIDE(end = .);
    PROVIDE(_end = .);

    . = . + _Min_Heap_Size;
    . = . + _Min_Stack_Size;

    . = ALIGN(8);
} > RAM
```

One possible matching reservation is:

```ld
_Min_Heap_Size  = 0x200;
_Min_Stack_Size = 0x800;
```

which gives:

```text
512 + 2048 = 2560 bytes
```

This section is useful because RAM shortage can be detected at **link time** rather than as a random runtime crash.

---

# 19. Linker Script Reference

The following is a reference implementation consistent with the recorded Ch04 memory map and symbols.

```ld
ENTRY(Reset_Handler)

_estack = ORIGIN(RAM) + LENGTH(RAM);

_Min_Heap_Size  = 0x200;
_Min_Stack_Size = 0x800;

MEMORY
{
    FLASH (rx)  : ORIGIN = 0x08000000, LENGTH = 2048K
    RAM   (rwx) : ORIGIN = 0x20000000, LENGTH = 128K
}

SECTIONS
{
    .isr_vector :
    {
        . = ALIGN(4);
        KEEP(*(.isr_vector))
        . = ALIGN(4);
    } > FLASH

    .text :
    {
        . = ALIGN(4);

        *(.text)
        *(.text*)
        *(.rodata)
        *(.rodata*)

        . = ALIGN(4);
    } > FLASH

    _sidata = LOADADDR(.data);

    .data :
    {
        . = ALIGN(4);

        _sdata = .;

        *(.data)
        *(.data*)

        . = ALIGN(4);

        _edata = .;
    } > RAM AT> FLASH

    .bss :
    {
        . = ALIGN(4);

        _sbss = .;

        *(.bss)
        *(.bss*)
        *(COMMON)

        . = ALIGN(4);

        _ebss = .;
    } > RAM

    ._user_heap_stack :
    {
        . = ALIGN(8);

        PROVIDE(end = .);
        PROVIDE(_end = .);

        . = . + _Min_Heap_Size;
        . = . + _Min_Stack_Size;

        . = ALIGN(8);
    } > RAM
}
```

> This is a reference reconstruction matching the verified symbols and memory layout. Compare it with the exact practice `stm32f439zi.ld` when rerunning the archived project.

---

# 20. Startup Code

A linker script defines memory layout.

Startup code performs runtime initialization.

Its main jobs are:

```text
Vector Table
    ↓
Initial Stack Pointer
    ↓
Reset_Handler
    ↓
Copy .data
    ↓
Clear .bss
    ↓
SystemInit()
    ↓
main()
```

---

# 21. Vector Table

Cortex-M expects the vector table to begin with:

```text
Vector 0 → Initial MSP
Vector 1 → Reset_Handler
Vector 2 → NMI_Handler
Vector 3 → HardFault_Handler
...
```

Assembly concept:

```asm
.section .isr_vector,"a",%progbits

.word _estack
.word Reset_Handler
.word NMI_Handler
.word HardFault_Handler
```

Then other Cortex exception handlers and peripheral IRQ handlers follow.

The recorded F439ZI startup implementation includes the full IRQ table for the target device.

---

# 22. Reset Behavior in Cortex-M

The important point is that the CPU does not execute code first to initialize the stack.

The Cortex-M hardware reads the vector table.

```text
Address 0x08000000
        │
        ├── [0] → initial MSP
        │
        └── [1] → Reset_Handler address
```

Conceptually:

```text
MSP ← *(VectorTable + 0)
PC  ← *(VectorTable + 4)
```

Then execution begins from `Reset_Handler`.

---

# 23. Reset_Handler

The logical sequence is:

```text
Reset_Handler
      │
      ├── Initialize runtime
      │
      ├── Copy .data
      │
      ├── Clear .bss
      │
      ├── SystemInit()
      │
      └── main()
```

A minimal conceptual startup implementation:

```asm
Reset_Handler:

    /* Copy .data from FLASH to RAM */

    ldr r0, =_sdata
    ldr r1, =_edata
    ldr r2, =_sidata

CopyDataLoop:
    cmp r0, r1
    bcs ClearBss

    ldr r3, [r2], #4
    str r3, [r0], #4

    b CopyDataLoop


ClearBss:

    /* Clear .bss */

    ldr r0, =_sbss
    ldr r1, =_ebss

    movs r2, #0

ClearBssLoop:
    cmp r0, r1
    bcs CallMain

    str r2, [r0], #4

    b ClearBssLoop


CallMain:

    bl SystemInit
    bl main

InfiniteLoop:
    b InfiniteLoop
```

Again, this is the logical startup structure. During the rerun, use the exact archived `startup_stm32f439zi.s`.

---

# 24. `.data` Copy in Detail

Suppose:

```c
unsigned int g_blink_count = 5;
```

At link time:

```text
FLASH
_sidata
   │
   ▼
┌───────────┐
│ 0x00000005│
└───────────┘
```

RAM runtime location:

```text
_sdata
   │
   ▼
┌───────────┐
│ undefined │
└───────────┘
```

Startup performs:

```text
FLASH → RAM

0x00000005
     │
     ▼
g_blink_count
```

After initialization:

```text
g_blink_count = 5
```

---

# 25. `.bss` Clear in Detail

Before startup initialization:

```text
g_toggle_flag

RAM:
???????? ????????
```

Startup writes:

```text
00000000
```

After startup:

```c
g_toggle_flag == 0
```

is guaranteed.

---

# 26. Why This Matters

Consider:

```c
unsigned int g_toggle_flag;

int main(void)
{
    if (g_toggle_flag != 0)
    {
        /* error */
    }
}
```

The programmer expects:

```text
g_toggle_flag = 0
```

without explicitly writing:

```c
g_toggle_flag = 0;
```

This guarantee is provided by:

```text
Startup Code
```

not by magic.

---

# 27. Weak Interrupt Handlers

Startup files commonly define default interrupt handlers as weak symbols.

Concept:

```asm
.weak EXTI0_IRQHandler
.thumb_set EXTI0_IRQHandler, Default_Handler
```

Meaning:

```text
EXTI0_IRQHandler
       │
       └── Default_Handler
           unless application overrides it
```

Later, application code can simply define:

```c
void EXTI0_IRQHandler(void)
{
    /* user ISR */
}
```

The linker selects the strong application definition instead of the weak default.

---

# 28. Why `.weak` Is Useful

Without weak handlers, every IRQ would need an actual function immediately.

With weak aliases:

```text
Unused IRQ
   ↓
Default_Handler

Used IRQ
   ↓
User Handler
```

This makes one startup file reusable throughout the project.

This becomes important in later chapters:

```text
EXTI
Timers
UART
DMA
RTC
```

---

# 29. Default Handler

Typical concept:

```asm
Default_Handler:
    b Default_Handler
```

If an unexpected interrupt occurs:

```text
CPU enters Default_Handler
          ↓
Infinite loop
```

This makes unexpected interrupt entry observable during debugging.

---

# 30. Practice Code

The actual Ch04 application intentionally uses one `.data` variable and one `.bss` variable.

```c
#define PERIPH_BASE        (0x40000000UL)
#define AHB1PERIPH_BASE    (PERIPH_BASE + 0x00020000UL)

#define RCC_BASE           (AHB1PERIPH_BASE + 0x3800UL)
#define GPIOB_BASE         (AHB1PERIPH_BASE + 0x0400UL)

#define RCC_AHB1ENR \
    (*(volatile unsigned int *)(RCC_BASE + 0x30UL))

#define GPIOB_MODER \
    (*(volatile unsigned int *)(GPIOB_BASE + 0x00UL))

#define GPIOB_ODR \
    (*(volatile unsigned int *)(GPIOB_BASE + 0x14UL))

#define GPIOBEN (1UL << 1)
#define LD1_PIN (1UL << 0)

/* .data verification */
unsigned int g_blink_count = 5;

/* .bss verification */
unsigned int g_toggle_flag;

static void delay(volatile unsigned int count)
{
    while (count--)
    {
        __asm__("nop");
    }
}

int main(void)
{
    RCC_AHB1ENR |= GPIOBEN;

    GPIOB_MODER &= ~(0x3UL << (0 * 2));
    GPIOB_MODER |=  (0x1UL << (0 * 2));

    /*
     * If .bss initialization failed,
     * g_toggle_flag may contain garbage.
     */
    if (g_toggle_flag != 0)
    {
        while (1)
        {
            GPIOB_ODR ^= LD1_PIN;
            delay(50000);
        }
    }

    while (1)
    {
        for (unsigned int i = 0;
             i < g_blink_count;
             i++)
        {
            GPIOB_ODR ^= LD1_PIN;
            delay(800000);
        }

        delay(3200000);

        g_toggle_flag++;
    }
}
```

---

# 31. Why `g_blink_count = 5`?

```c
unsigned int g_blink_count = 5;
```

This variable intentionally tests:

```text
.data initialization
```

Expected:

```text
FLASH contains initial value 5
          ↓
Reset_Handler
          ↓
RAM g_blink_count = 5
```

If `.data` copying fails:

```text
g_blink_count != 5
```

and LED behavior changes.

---

# 32. Why `g_toggle_flag`?

```c
unsigned int g_toggle_flag;
```

This intentionally tests:

```text
.bss initialization
```

Expected at entry to `main()`:

```text
g_toggle_flag = 0
```

The code checks:

```c
if (g_toggle_flag != 0)
```

If startup initialization fails, the program enters a rapid-blink error loop.

```text
.bss Correct
    ↓
normal LED pattern

.bss Wrong
    ↓
fast LED blink
```

This makes startup errors visible without needing a debugger.

---

# 33. Symbol Verification

The original experiment used:

```bash
make
```

then:

```bash
arm-none-eabi-nm \
    ch04_linker_startup.elf \
    | grep -E "_estack|_sdata|_sbss"
```

Recorded output included:

```text
20000008 B _ebss
20000004 D _edata
20020000 R _estack
20000004 B _sbss
20000000 D _sdata
```

---

# 34. Reading the Symbol Output

## `_sdata`

```text
_sdata = 0x20000000
```

First `.data` object starts at the beginning of SRAM.

---

## `_edata`

```text
_edata = 0x20000004
```

Therefore:

```text
.data size
=
0x20000004 - 0x20000000
=
4 bytes
```

Exactly one:

```c
unsigned int g_blink_count
```

---

## `_sbss`

```text
_sbss = 0x20000004
```

`.bss` begins immediately after `.data`.

---

## `_ebss`

```text
_ebss = 0x20000008
```

Therefore:

```text
.bss variable area
=
0x20000008 - 0x20000004
=
4 bytes
```

Exactly one:

```c
unsigned int g_toggle_flag
```

---

# 35. `_estack`

Recorded:

```text
_estack = 0x20020000
```

Calculation:

```text
0x20000000
+
128 KB
=
0x20020000
```

Therefore linker memory configuration matches the target SRAM size.

---

# 36. Program Size

The recorded Ch04 build reported:

```text
.data = 4 bytes
```

and the project additionally reserved heap/stack space.

The important verification is that:

```text
g_blink_count
→ .data

g_toggle_flag
→ .bss
```

are placed in the expected sections.

---

# 37. Useful Verification Commands

## Build

```bash
make
```

---

## Program size

```bash
arm-none-eabi-size ch04_linker_startup.elf
```

---

## Symbols

```bash
arm-none-eabi-nm ch04_linker_startup.elf
```

Filter:

```bash
arm-none-eabi-nm \
    ch04_linker_startup.elf \
    | grep -E "_sidata|_sdata|_edata|_sbss|_ebss|_estack"
```

---

## Section layout

```bash
arm-none-eabi-objdump \
    -h ch04_linker_startup.elf
```

Useful sections:

```text
.isr_vector
.text
.data
.bss
```

---

## ELF section details

```bash
arm-none-eabi-readelf \
    -S ch04_linker_startup.elf
```

---

## Symbol table

```bash
arm-none-eabi-readelf \
    -s ch04_linker_startup.elf
```

---

## Disassembly

```bash
arm-none-eabi-objdump \
    -d ch04_linker_startup.elf
```

Look for:

```text
Reset_Handler
main
```

---

# 38. Complete Reset Flow

The complete startup path is:

```text
Power On / Reset
       │
       ▼
CPU reads Vector[0]
       │
       ▼
MSP = _estack
       │
       ▼
CPU reads Vector[1]
       │
       ▼
PC = Reset_Handler
       │
       ▼
Copy .data
FLASH → RAM
       │
       ▼
Clear .bss
RAM → 0
       │
       ▼
SystemInit()
       │
       ▼
main()
```

---

# 39. Linker vs Startup Responsibilities

## Linker Script

Defines:

```text
WHERE
```

Examples:

```text
Where is FLASH?
Where is RAM?
Where is .data?
Where is .bss?
Where is the stack?
```

---

## Startup Code

Defines:

```text
WHAT TO DO AFTER RESET
```

Examples:

```text
Set runtime state
Copy .data
Clear .bss
Call initialization
Call main
```

Therefore:

```text
Linker Script = Memory Map

Startup Code  = Reset Procedure
```

---

# 40. VMA vs LMA

This concept is especially important.

For `.text`:

```text
LMA = FLASH
VMA = FLASH
```

Code stays in Flash and executes from Flash.

For `.data`:

```text
LMA = FLASH
VMA = RAM
```

Initial value is stored in Flash but runtime variable exists in RAM.

For `.bss`:

```text
LMA = none
VMA = RAM
```

Only RAM space is required.

---

# 41. Section Summary

```text
.isr_vector
Store : FLASH
Run   : FLASH

.text
Store : FLASH
Run   : FLASH

.rodata
Store : FLASH
Run   : FLASH

.data
Store : FLASH
Run   : RAM

.bss
Store : -
Run   : RAM
```

---

# 42. Why This Matters for RTL / SoC Design

This concept directly connects software with hardware.

Software sees:

```c
int g_value;
```

But hardware/system designers must think about:

```text
Where is it physically stored?

FLASH?
SRAM?
Peripheral Register?

Which bus reaches it?

What address decodes it?

Who initializes it?
```

This becomes important in SoC design when working with:

```text
Memory Map
AHB/APB
Boot ROM
SRAM
Peripheral IP
Interrupt Vector
Firmware
```

---

# 43. Verification Plan

When rerunning this chapter, capture the following evidence.

## 1. Build Result

Run:

```bash
make
```

Capture terminal output showing successful build.

Suggested file:

```text
images/ch04_build.png
```

---

## 2. Linker Symbols

Run:

```bash
arm-none-eabi-nm \
    ch04_linker_startup.elf \
    | grep -E "_sidata|_sdata|_edata|_sbss|_ebss|_estack"
```

Capture:

```text
images/ch04_symbols.png
```

Expected key value:

```text
_estack = 0x20020000
```

---

## 3. Section Layout

Run:

```bash
arm-none-eabi-objdump \
    -h ch04_linker_startup.elf
```

Capture `.text`, `.data`, and `.bss`.

```text
images/ch04_sections.png
```

---

## 4. Program Size

```bash
arm-none-eabi-size \
    ch04_linker_startup.elf
```

Capture:

```text
images/ch04_size.png
```

---

## 5. Debugger Variables

At entry to `main()`, inspect:

```text
g_blink_count = 5
g_toggle_flag = 0
```

This is the strongest runtime proof that:

```text
.data copy PASS
.bss clear PASS
```

Capture:

```text
images/ch04_debug_variables.png
```

---

## 6. Board Behavior

Capture the LED operation.

Normal:

```text
5 toggles
   ↓
long pause
   ↓
repeat
```

Abnormal `.bss` startup:

```text
fast continuous blink
```

A short GIF is better than a static photo for this chapter.

---

# 44. Screenshot Section

After rerunning the experiment, add:

```md
## Verification

### Build

![Build Result](images/ch04_build.png)

### Linker Symbols

![Linker Symbols](images/ch04_symbols.png)

### ELF Sections

![ELF Sections](images/ch04_sections.png)

### Runtime Variables

![Runtime Variables](images/ch04_debug_variables.png)

### Board Test

![Board Test](images/ch04_led.gif)
```

---

# 45. Key Questions

### Q1. What are the first two values read after reset?

```text
Vector[0] → Initial MSP
Vector[1] → Reset_Handler
```

---

### Q2. What is the purpose of the linker script?

Define memory regions and place program sections at specific addresses.

---

### Q3. What is `.data`?

Initialized global/static variables.

Example:

```c
unsigned int x = 5;
```

Stored initially in Flash and copied to RAM.

---

### Q4. What is `.bss`?

Uninitialized or zero-initialized global/static variables.

Example:

```c
unsigned int x;
```

Allocated in RAM and zeroed by startup code.

---

### Q5. What is LMA?

Load Memory Address.

Where section contents are stored in the program image.

---

### Q6. What is VMA?

Runtime address where CPU accesses the section.

---

### Q7. Why does `.data` have different LMA and VMA?

Because its initial value must survive power-off in Flash, while runtime variables must be writable in RAM.

---

### Q8. Why doesn't `.bss` consume initialized Flash data?

Because every byte begins as zero.

The startup code can generate the zeros at runtime.

---

### Q9. Why use `KEEP()` for the vector table?

Because the vector table may appear unused to the linker even though Cortex-M hardware accesses it directly.

---

### Q10. Why use weak IRQ handlers?

They provide default handlers while allowing application code to override only the interrupts it actually uses.

---

# 46. Key Takeaways

```text
Linker Script
      ↓
Defines Memory Layout

Startup File
      ↓
Defines Reset Behavior

Vector Table
      ↓
MSP + Reset_Handler

Reset_Handler
      ↓
.data FLASH → RAM
      ↓
.bss → Zero
      ↓
SystemInit()
      ↓
main()
```

The core concepts are:

1. `main()` is not the first code involved in MCU startup.
2. The vector table provides the initial MSP and reset entry point.
3. The linker script assigns physical addresses.
4. `.text` normally stays in Flash.
5. `.data` is stored in Flash but runs from RAM.
6. `.bss` exists only in RAM and must be zeroed.
7. `Reset_Handler` establishes the C runtime environment.
8. Linker symbols connect linker-script addresses with startup assembly.
9. Weak symbols make interrupt handlers overridable.
10. `nm`, `objdump`, `readelf`, and `size` can verify the generated memory layout.