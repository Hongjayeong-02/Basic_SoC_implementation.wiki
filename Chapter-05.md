05. Make Build System
> **Source status:** Notion Ch05 기반. 공용 `common.mk`의 핵심 구조와 실제 DEBUG/Release 빌드 결과가 기록되어 있다.
Goal
Ch03에서 손으로 실행했던 GNU ARM Toolchain 명령을 Makefile로 자동화한다.
이 장의 핵심은 단순히 `make` 명령을 외우는 것이 아니라, 빌드 시스템이 파일 간 의존성(dependency) 을 어떻게 보고 필요한 파일만 다시 컴파일하는지 이해하는 것이다.
---
1. Why Make?
Ch03에서는 다음과 같은 명령을 직접 실행했다.
```text
main.c
  ↓ gcc
main.o
  ↓ linker
firmware.elf
  ↓ objcopy
firmware.hex
```
프로젝트가 `main.c` 하나일 때는 손으로 빌드해도 된다. 하지만 실제 펌웨어는:
```text
main.c
gpio.c
uart.c
adc.c
systick.c
...
```
처럼 파일이 많아진다.
매번 모든 파일을 다시 컴파일하면 비효율적이다. Make는 다음 관계를 관리한다.
```text
Source File
    ↓ depends on
Object File
    ↓ depends on
ELF
    ↓ depends on
HEX
```
즉 "무엇이 바뀌었는가?" 를 보고 필요한 단계만 다시 실행한다.
---
2. Dependency Graph
예를 들어:
```text
main.c ─────→ main.o ─┐
gpio.c ─────→ gpio.o ─┼→ firmware.elf → firmware.hex
uart.c ─────→ uart.o ─┘
```
`gpio.c`만 수정했다면:
```text
gpio.c → gpio.o → firmware.elf → firmware.hex
```
만 다시 만들면 된다.
`main.o`, `uart.o`는 수정되지 않았으므로 재사용한다.
이것이 incremental build의 핵심이다.
---
3. Makefile Rule
Make의 기본 문법:
```make
target: dependency
	command
```
의미:
> dependency가 target보다 새롭거나 target이 없으면 command를 실행한다.
예:
```make
main.o: main.c
	arm-none-eabi-gcc -c main.c -o main.o
```
---
4. Variables
실습에서는 다음처럼 compiler 명령을 변수로 정의한다.
```make
CC      := arm-none-eabi-gcc
OBJCOPY := arm-none-eabi-objcopy
SIZE    := arm-none-eabi-size
```
이후:
```make
$(CC)
```
는:
```text
arm-none-eabi-gcc
```
로 치환된다.
Why `:=`?
`:=`는 immediate expansion이다.
변수를 정의하는 순간 오른쪽 표현을 평가한다.
학습 단계에서는 복잡한 lazy expansion보다 동작을 예측하기 쉬워 공용 build option에 잘 맞는다.
---
5. Pattern Rule
```make
%.o: %.c
	$(CC) $(CFLAGS) -c $< -o $@
```
`%`는 파일 이름의 공통 부분을 뜻한다.
따라서 하나의 규칙으로:
```text
main.c → main.o
gpio.c → gpio.o
uart.c → uart.o
```
모두 처리할 수 있다.
---
6. Automatic Variables
Make의 대표적인 자동 변수:
```text
$@  = target
$<  = first dependency
$^  = all dependencies
```
예:
```make
%.o: %.c
	$(CC) $(CFLAGS) -c $< -o $@
```
`gpio.o: gpio.c`에 적용되면 실제 의미는:
```bash
arm-none-eabi-gcc $(CFLAGS) -c gpio.c -o gpio.o
```
가 된다.
링크 rule에서:
```make
$(TARGET).elf: $(OBJS)
	$(CC) $(CFLAGS) -T$(LDSCRIPT) $^ -o $@
```
`$^`는 모든 `.o` 파일을 의미한다.
---
7. Shared `common.mk`
Notion에 기록된 공용 build 구조의 핵심은 다음과 같다.
```make
CC      := arm-none-eabi-gcc
OBJCOPY := arm-none-eabi-objcopy
SIZE    := arm-none-eabi-size

CFLAGS  := -mcpu=cortex-m4 -mthumb -O0 -g3 -Wall

ifeq ($(USE_CMSIS),1)
  CFLAGS += -mfloat-abi=hard \
            -mfpu=fpv4-sp-d16 \
            -I$(CMSIS_INC) \
            -DSTM32F439xx
endif

%.o: %.c
	$(CC) $(CFLAGS) -c $< -o $@

$(TARGET).elf: $(OBJS)
	$(CC) $(CFLAGS) -T$(LDSCRIPT) $^ -o $@
	$(SIZE) $@

$(TARGET).hex: $(TARGET).elf
	$(OBJCOPY) -O ihex $< $@
```
이 구조에서 실제 chapter Makefile은 매우 짧아진다.
```make
TARGET    := ch06_demo
CH_SRCS   := Src/main.c
USE_CMSIS := 1

include ../common/mk/common.mk
```
즉 각 챕터는 무엇을 빌드할지만 정의하고, 실제 빌드 방법은 `common.mk`에 맡긴다.
---
8. `include`
```make
include ../common/mk/common.mk
```
의미:
```text
Chapter Makefile
      +
common.mk
      ↓
Final Build Rules
```
이 방식의 장점은 compiler option이나 linker option을 한 곳에서 관리할 수 있다는 점이다.
18개 chapter마다 동일한 flag를 복사하면 수정할 때 18개 파일을 바꿔야 하지만, 공용 파일이면 한 곳만 수정하면 된다.
---
9. Debug vs Optimized Build
실습에서는:
```bash
make
```
과:
```bash
make DEBUG=0
```
을 비교했다.
Debug
```text
-O0
-g3
```
Optimization 최소화
source와 assembly 대응이 비교적 직관적
debug symbol 풍부
Optimized
```text
-O2
```
불필요한 instruction 제거
loop 및 expression 최적화
code size / performance 개선 가능
기록된 결과:
```text
DEBUG=1
text = 704
data = 4
bss  = 2564

DEBUG=0
text = 668
data = 4
bss  = 2564
```
`.text`가 36 bytes 감소했다.
중요한 점은 소스가 같아도 compiler optimization option에 따라 최종 machine code가 달라진다는 것이다.
---
10. Known Simplification
현재 학습용 build 구조에서는 startup object가 공용 directory에 생성된다.
따라서 여러 chapter를 동시에:
```bash
make -j
```
하면 동일한 공용 object를 동시에 건드릴 가능성이 있다.
실무 구조라면 보통:
```text
build/ch05/
build/ch06/
build/ch07/
```
처럼 target별 build directory를 분리한다.
---
Verification
Build
```bash
make clean
make
```
확인할 것:
```text
Compile
Link
objcopy
size
```
Optimization Comparison
```bash
make clean
make DEBUG=0
```
Screenshot to Add
```text
images/ch05_make_debug.png
images/ch05_make_release.png
```
두 화면에서 `text` 크기 차이가 보이도록 캡처한다.
---
Key Points
Make는 단순 명령어 모음이 아니라 dependency graph 기반 build system이다.
`%.o: %.c`는 pattern rule이다.
`$@`, `$<`, `$^`는 target/dependency를 자동으로 가리킨다.
`include`를 이용하면 공용 build logic을 재사용할 수 있다.
Compiler optimization 수준에 따라 같은 C 코드도 다른 binary가 된다.