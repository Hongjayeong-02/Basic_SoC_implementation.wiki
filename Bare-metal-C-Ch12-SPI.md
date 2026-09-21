<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Ch12. SPI (Serial Peripheral Interface) + ADXL345 ⚠️ 실기 미검증</h1>
<blockquote>
<p>[[Bare-metal-C-00-필수개념|00]] 를 먼저 읽으면 좋다.</p>
<p>⚠️ <strong>하드웨어 검증 안 됨</strong>: ADXL345 가속도센서 모듈이 없어서 배선/실측은 못 했다. 코드는 원서 그대로(레지스터 레벨) 작성했고, <code>make</code> 빌드로 컴파일·링크까지만 확인했다. 나중에 모듈을 구하면 DEVID가 <code>0xE5</code>로 나오는지부터 확인할 것 — 자세한 재개 절차는 저장소의 <code>docs/PENDING_TESTS.md</code> 참고.</p>
</blockquote>
<h2>이 챕터가 하는 일 (한 줄 요약)</h2>
<p>SPI1을 Master로 설정해서 ADXL345(3축 가속도센서)와 통신 — DEVID를 읽어서 센서가 붙어있는지 확인하고, 이후 X/Y/Z 가속도값을 계속 UART로 출력한다.</p>
<h2>1. 이론</h2>
<h3>SPI가 뭔지 — UART/I2C와 뭐가 다른가</h3>
<p>SPI는 클럭선(SCK)을 마스터가 직접 만들어서 보내는 동기 통신이다(UART는 클럭선이 없다). 선이 보통 4개: SCK(클럭), MOSI(마스터→슬레이브), MISO(슬레이브→마스터), CS/SS(슬레이브 선택). UART보다 빠르고, I2C보다도 보통 더 빠르다 — 대신 선이 더 많이 필요하다.</p>
<h3>이 챕터도 보드 차이가 없다</h3>
<p>SPI1의 GPIO 매핑(PA5=SCK, PA6=MISO, PA7=MOSI, AF5)과 CS로 쓰는 PA9는 STM32F4 시리즈 공통이라 원서(F411)와 이 보드(F439ZI) 사이에 차이가 없다(Ch11 ADC에 이은 두 번째 사례).</p>
<h3>CS는 왜 SPI 하드웨어 NSS가 아니라 그냥 GPIO로 쓰는가</h3>
<p>SPI1에는 전용 CS 핀(NSS)이 있지만, 이 코드는 <code>SSM=1, SSI=1</code>(소프트웨어 슬레이브 관리)로 그 기능을 끄고 PA9를 <strong>그냥 평범한 GPIO 출력</strong>으로 써서 직접 Low/High를 제어한다. 이렇게 하는 이유는 두 가지: ①하드웨어 NSS는 마스터가 한 개의 슬레이브만 상대할 때 쓰기 까다롭고, ②GPIO로 직접 제어하면 슬레이브를 여러 개 붙일 때 CS 핀만 늘리면 되니까 확장이 쉽다. 실무에서도 이 방식이 훨씬 흔하다.</p>
<h3>핵심 레지스터 (SPI1)</h3>

레지스터 | 역할
-- | --
SPI1->CR1 | CPOL/CPHA(클럭 극성/위상), MSTR(마스터모드), BR2:0, SPE(활성화), DFF(8/16비트), SSM/SSI(SW 슬레이브관리)
SPI1->SR | TXE(송신버퍼 비었음), RXNE(수신데이터 있음), BSY(통신중)
SPI1->DR | 송/수신 데이터 레지스터


<h3>ADXL345 프로토콜 (주소 상위 비트로 R/W·멀티바이트 지정)</h3>
<pre><code class="language-text">bit7 (R/W) : 1=Read, 0=Write
bit6 (MB)  : 1=Multi-byte(연속 레지스터 자동증가), 0=단일 바이트
</code></pre>
<h2>2. 코드</h2>
<h3>spi.h</h3>
<pre><code class="language-c">#ifndef SPI_H_
#define SPI_H_
#include &lt;stdint.h&gt;
#include "stm32f4xx.h"

void spi_gpio_init(void);
void spi1_config(void);
void spi1_transmit(uint8_t *data, uint32_t size);
void spi1_receive(uint8_t *data, uint32_t size);
void cs_enable(void);
void cs_disable(void);

#endif
</code></pre>
<h3>spi.c</h3>
<pre><code class="language-c">#include "spi.h"

#define GPIOAEN   (1U &lt;&lt; 0)
#define SPI1EN    (1U &lt;&lt; 12)

#define SR_RXNE   (1U &lt;&lt; 0)
#define SR_TXE    (1U &lt;&lt; 1)
#define SR_BSY    (1U &lt;&lt; 7)

void spi_gpio_init(void)
{
    RCC-&gt;AHB1ENR |= GPIOAEN;

    /* PA5(SCK), PA6(MISO), PA7(MOSI) -&gt; AF 모드 */
    GPIOA-&gt;MODER &amp;= ~(0x3UL &lt;&lt; (5 * 2)); GPIOA-&gt;MODER |= (0x2UL &lt;&lt; (5 * 2));
    GPIOA-&gt;MODER &amp;= ~(0x3UL &lt;&lt; (6 * 2)); GPIOA-&gt;MODER |= (0x2UL &lt;&lt; (6 * 2));
    GPIOA-&gt;MODER &amp;= ~(0x3UL &lt;&lt; (7 * 2)); GPIOA-&gt;MODER |= (0x2UL &lt;&lt; (7 * 2));

    /* PA9 -&gt; 범용 출력 (CS) */
    GPIOA-&gt;MODER &amp;= ~(0x3UL &lt;&lt; (9 * 2));
    GPIOA-&gt;MODER |=  (0x1UL &lt;&lt; (9 * 2));

    /* PA5/6/7 -&gt; AF5 (SPI1), AFRL 범위 */
    GPIOA-&gt;AFR[0] &amp;= ~(0xFUL &lt;&lt; (5 * 4)); GPIOA-&gt;AFR[0] |= (0x5UL &lt;&lt; (5 * 4));
    GPIOA-&gt;AFR[0] &amp;= ~(0xFUL &lt;&lt; (6 * 4)); GPIOA-&gt;AFR[0] |= (0x5UL &lt;&lt; (6 * 4));
    GPIOA-&gt;AFR[0] &amp;= ~(0xFUL &lt;&lt; (7 * 4)); GPIOA-&gt;AFR[0] |= (0x5UL &lt;&lt; (7 * 4));
}

void spi1_config(void)
{
    RCC-&gt;APB2ENR |= SPI1EN;

    SPI1-&gt;CR1 |=  (1U &lt;&lt; 3);  /* BR = fPCLK2/4 */
    SPI1-&gt;CR1 &amp;= ~(1U &lt;&lt; 4);
    SPI1-&gt;CR1 &amp;= ~(1U &lt;&lt; 5);

    SPI1-&gt;CR1 |= (1U &lt;&lt; 0);  /* CPHA=1 */
    SPI1-&gt;CR1 |= (1U &lt;&lt; 1);  /* CPOL=1  (ADXL345 = SPI 모드3) */

    SPI1-&gt;CR1 &amp;= ~(1U &lt;&lt; 10); /* Full-duplex */
    SPI1-&gt;CR1 &amp;= ~(1U &lt;&lt; 7);  /* MSB first */
    SPI1-&gt;CR1 |=  (1U &lt;&lt; 2);  /* Master */
    SPI1-&gt;CR1 &amp;= ~(1U &lt;&lt; 11); /* 8bit */
    SPI1-&gt;CR1 |=  (1U &lt;&lt; 8);  /* SSM=1 */
    SPI1-&gt;CR1 |=  (1U &lt;&lt; 9);  /* SSI=1 */

    SPI1-&gt;CR1 |= (1U &lt;&lt; 6);   /* SPE: SPI 활성화 */
}

void spi1_transmit(uint8_t *data, uint32_t size)
{
    uint32_t i = 0; uint8_t temp;
    while (i &lt; size)
    {
        while (!(SPI1-&gt;SR &amp; SR_TXE)) { }
        SPI1-&gt;DR = data[i];
        i++;
    }
    while (!(SPI1-&gt;SR &amp; SR_TXE)) { }
    while ((SPI1-&gt;SR &amp; SR_BSY)) { }
    temp = SPI1-&gt;DR; temp = SPI1-&gt;SR; (void)temp;  /* OVR 플래그 클리어 */
}

void spi1_receive(uint8_t *data, uint32_t size)
{
    while (size)
    {
        SPI1-&gt;DR = 0;  /* 더미 송신으로 클럭 펄스 생성 */
        while (!(SPI1-&gt;SR &amp; SR_RXNE)) { }
        *data++ = (uint8_t)SPI1-&gt;DR;
        size--;
    }
}

void cs_enable(void)  { GPIOA-&gt;ODR &amp;= ~(1U &lt;&lt; 9); }
void cs_disable(void) { GPIOA-&gt;ODR |=  (1U &lt;&lt; 9); }
</code></pre>
<h2>3. 코드 설명 — "왜 이렇게 쓰는가"</h2>
<p><strong>왜 데이터를 받기만 할 때도 <code>SPI1-&gt;DR = 0</code>을 써서 더미 데이터를 보내는가?</strong> SPI는 클럭을 항상 마스터가 만든다. 슬레이브는 클럭 없이는 아무것도 내보낼 수 없다(수동적으로 응답만 함). 그래서 마스터가 "받기만" 하고 싶어도, 클럭 펄스를 만들려면 뭔가를 보내는 동작을 해야 한다 — 그 내용이 의미 없어도(0이어도) 상관없다. 이게 SPI가 항상 "전이중(full-duplex)"처럼 동작하는 이유다: 받으려면 보내야 한다.</p>
<p><strong>왜 <code>spi1_transmit()</code> 끝에서 <code>DR</code>과 <code>SR</code>을 한 번씩 읽는가?</strong> 이건 OVR(Overrun, 수신 오버런) 에러 플래그를 클리어하는 관용적인 절차다. SPI 하드웨어는 "이전 수신 데이터를 안 읽었는데 새 데이터가 들어오면" OVR 플래그를 세우는데, 이 플래그가 세팅된 채로 남아있으면 다음 통신이 꼬일 수 있다. 데이터시트가 정해준 순서(DR 읽고 → SR 읽기)대로 읽으면 이 플래그가 지워진다 — 코드만 보면 "왜 값을 쓰지도 않고 그냥 읽기만 하지?"처럼 보이지만, 읽는 행위 자체가 하드웨어 플래그를 리셋시키는 부작용(side effect)이 있는 것이다.</p>
<p><strong>왜 CS를 GPIO로 직접 Low/High 하는 함수(<code>cs_enable</code>/<code>cs_disable</code>)를 따로 뒀는가?</strong> SPI 트랜잭션은 "CS를 Low로 내려서 슬레이브를 선택 → 데이터 주고받기 → CS를 다시 High로 올려서 트랜잭션 종료"의 정확한 순서를 지켜야 한다. 이 시작/끝 신호를 함수로 분리해두면, <code>main.c</code>나 <code>adxl345.c</code>에서 여러 바이트를 주고받는 동안 실수로 CS를 빼먹거나 순서를 틀리는 걸 방지할 수 있다 — 하드웨어 프로토콜의 "경계"를 코드 구조로 명시하는 패턴이다.</p>
<p><strong>왜 <code>CPOL=1, CPHA=1</code>(SPI 모드3)을 쓰는가?</strong> 이건 이 코드가 선택한 값이 아니라, <strong>ADXL345 센서의 데이터시트가 요구하는 값</strong>이다. SPI에는 클럭 극성(쉴 때 High/Low)과 위상(어느 에지에서 데이터를 샘플링할지) 조합으로 4가지 모드가 있는데, 마스터와 슬레이브가 반드시 같은 모드를 써야 통신이 된다. 그래서 이런 설정값은 "왜 이 숫자인가"를 이해하려면 항상 상대편 칩(여기선 ADXL345)의 데이터시트를 봐야 한다 — STM32 레지스터만 봐서는 답이 안 나온다.</p>
<h2>4. 실습 결과</h2>
<p>⚠️ <strong>미검증</strong>. <code>make</code> 빌드로 컴파일·링크만 확인. (<code>arm-none-eabi-size</code>): text=2328, data=0, bss=2560, 경고 없음. ADXL345 모듈 확보 후 실기 검증 예정 — 절차는 <code>docs/PENDING_TESTS.md</code> 참고.</p>
<h2>5. 시험 대비 핵심 정리</h2>
<ul>
<li>Q. SPI가 UART와 다른 점은? → 클럭선(SCK)을 마스터가 직접 만드는 동기 통신</li>
<li>Q. SPI로 받기만 할 때도 뭔가를 보내야 하는 이유는? → 클럭 펄스는 마스터가 데이터를 보내는 동작을 통해서만 생기기 때문</li>
<li>Q. CS를 하드웨어 NSS 대신 GPIO로 쓰는 이유는? → 멀티 슬레이브 확장이 쉽고 제어가 더 직관적이라 실무에서도 흔한 방식</li>
<li>Q. SPI 모드(CPOL/CPHA)는 누가 정하는가? → 마스터가 임의로 정하는 게 아니라 슬레이브(센서) 데이터시트가 요구하는 값을 맞춰야 함</li>
</ul>
<hr>
<p><strong>네비게이션</strong>: 이전: [[Bare-metal-C-Ch11-ADC|Ch11. ADC]] · [[Bare‐metal-C-Programming|전체 목차]] · 다음: [[Bare-metal-C-Ch13-I2C|Ch13. I2C]]</p></body></html><!--EndFragment-->
</body>
</html># Ch12. SPI (Serial Peripheral Interface) + ADXL345 ⚠️ 실기 미검증

> [[Bare-metal-C-00-필수개념|00]] 를 먼저 읽으면 좋다.
>
> ⚠️ **하드웨어 검증 안 됨**: ADXL345 가속도센서 모듈이 없어서 배선/실측은 못 했다. 코드는 원서 그대로(레지스터 레벨) 작성했고, `make` 빌드로 컴파일·링크까지만 확인했다. 나중에 모듈을 구하면 DEVID가 `0xE5`로 나오는지부터 확인할 것 — 자세한 재개 절차는 저장소의 `docs/PENDING_TESTS.md` 참고.

## 이 챕터가 하는 일 (한 줄 요약)

SPI1을 Master로 설정해서 ADXL345(3축 가속도센서)와 통신 — DEVID를 읽어서 센서가 붙어있는지 확인하고, 이후 X/Y/Z 가속도값을 계속 UART로 출력한다.

## 1. 이론

### SPI가 뭔지 — UART/I2C와 뭐가 다른가

SPI는 클럭선(SCK)을 마스터가 직접 만들어서 보내는 동기 통신이다(UART는 클럭선이 없다). 선이 보통 4개: SCK(클럭), MOSI(마스터→슬레이브), MISO(슬레이브→마스터), CS/SS(슬레이브 선택). UART보다 빠르고, I2C보다도 보통 더 빠르다 — 대신 선이 더 많이 필요하다.

### 이 챕터도 보드 차이가 없다

SPI1의 GPIO 매핑(PA5=SCK, PA6=MISO, PA7=MOSI, AF5)과 CS로 쓰는 PA9는 STM32F4 시리즈 공통이라 원서(F411)와 이 보드(F439ZI) 사이에 차이가 없다(Ch11 ADC에 이은 두 번째 사례).

### CS는 왜 SPI 하드웨어 NSS가 아니라 그냥 GPIO로 쓰는가

SPI1에는 전용 CS 핀(NSS)이 있지만, 이 코드는 `SSM=1, SSI=1`(소프트웨어 슬레이브 관리)로 그 기능을 끄고 PA9를 **그냥 평범한 GPIO 출력**으로 써서 직접 Low/High를 제어한다. 이렇게 하는 이유는 두 가지: ①하드웨어 NSS는 마스터가 한 개의 슬레이브만 상대할 때 쓰기 까다롭고, ②GPIO로 직접 제어하면 슬레이브를 여러 개 붙일 때 CS 핀만 늘리면 되니까 확장이 쉽다. 실무에서도 이 방식이 훨씬 흔하다.

### 핵심 레지스터 (SPI1)

| 레지스터 | 역할 |
|---|---|
| `SPI1->CR1` | CPOL/CPHA(클럭 극성/위상), MSTR(마스터모드), BR[[2:0](https://claude.ai/cowork/%EB%B6%84%EC%A3%BC%EB%B9%84)](분주비), SPE(활성화), DFF(8/16비트), SSM/SSI(SW 슬레이브관리) |
| `SPI1->SR` | `TXE`(송신버퍼 비었음), `RXNE`(수신데이터 있음), `BSY`(통신중) |
| `SPI1->DR` | 송/수신 데이터 레지스터 |

### ADXL345 프로토콜 (주소 상위 비트로 R/W·멀티바이트 지정)

```text
bit7 (R/W) : 1=Read, 0=Write
bit6 (MB)  : 1=Multi-byte(연속 레지스터 자동증가), 0=단일 바이트
```

## 2. 코드

### spi.h

```c
#ifndef SPI_H_
#define SPI_H_
#include <stdint.h>
#include "stm32f4xx.h"

void spi_gpio_init(void);
void spi1_config(void);
void spi1_transmit(uint8_t *data, uint32_t size);
void spi1_receive(uint8_t *data, uint32_t size);
void cs_enable(void);
void cs_disable(void);

#endif
```

### spi.c

```c
#include "spi.h"

#define GPIOAEN   (1U << 0)
#define SPI1EN    (1U << 12)

#define SR_RXNE   (1U << 0)
#define SR_TXE    (1U << 1)
#define SR_BSY    (1U << 7)

void spi_gpio_init(void)
{
    RCC->AHB1ENR |= GPIOAEN;

    /* PA5(SCK), PA6(MISO), PA7(MOSI) -> AF 모드 */
    GPIOA->MODER &= ~(0x3UL << (5 * 2)); GPIOA->MODER |= (0x2UL << (5 * 2));
    GPIOA->MODER &= ~(0x3UL << (6 * 2)); GPIOA->MODER |= (0x2UL << (6 * 2));
    GPIOA->MODER &= ~(0x3UL << (7 * 2)); GPIOA->MODER |= (0x2UL << (7 * 2));

    /* PA9 -> 범용 출력 (CS) */
    GPIOA->MODER &= ~(0x3UL << (9 * 2));
    GPIOA->MODER |=  (0x1UL << (9 * 2));

    /* PA5/6/7 -> AF5 (SPI1), AFRL 범위 */
    GPIOA->AFR[0] &= ~(0xFUL << (5 * 4)); GPIOA->AFR[0] |= (0x5UL << (5 * 4));
    GPIOA->AFR[0] &= ~(0xFUL << (6 * 4)); GPIOA->AFR[0] |= (0x5UL << (6 * 4));
    GPIOA->AFR[0] &= ~(0xFUL << (7 * 4)); GPIOA->AFR[0] |= (0x5UL << (7 * 4));
}

void spi1_config(void)
{
    RCC->APB2ENR |= SPI1EN;

    SPI1->CR1 |=  (1U << 3);  /* BR = fPCLK2/4 */
    SPI1->CR1 &= ~(1U << 4);
    SPI1->CR1 &= ~(1U << 5);

    SPI1->CR1 |= (1U << 0);  /* CPHA=1 */
    SPI1->CR1 |= (1U << 1);  /* CPOL=1  (ADXL345 = SPI 모드3) */

    SPI1->CR1 &= ~(1U << 10); /* Full-duplex */
    SPI1->CR1 &= ~(1U << 7);  /* MSB first */
    SPI1->CR1 |=  (1U << 2);  /* Master */
    SPI1->CR1 &= ~(1U << 11); /* 8bit */
    SPI1->CR1 |=  (1U << 8);  /* SSM=1 */
    SPI1->CR1 |=  (1U << 9);  /* SSI=1 */

    SPI1->CR1 |= (1U << 6);   /* SPE: SPI 활성화 */
}

void spi1_transmit(uint8_t *data, uint32_t size)
{
    uint32_t i = 0; uint8_t temp;
    while (i < size)
    {
        while (!(SPI1->SR & SR_TXE)) { }
        SPI1->DR = data[i];
        i++;
    }
    while (!(SPI1->SR & SR_TXE)) { }
    while ((SPI1->SR & SR_BSY)) { }
    temp = SPI1->DR; temp = SPI1->SR; (void)temp;  /* OVR 플래그 클리어 */
}

void spi1_receive(uint8_t *data, uint32_t size)
{
    while (size)
    {
        SPI1->DR = 0;  /* 더미 송신으로 클럭 펄스 생성 */
        while (!(SPI1->SR & SR_RXNE)) { }
        *data++ = (uint8_t)SPI1->DR;
        size--;
    }
}

void cs_enable(void)  { GPIOA->ODR &= ~(1U << 9); }
void cs_disable(void) { GPIOA->ODR |=  (1U << 9); }
```

## 3. 코드 설명 — "왜 이렇게 쓰는가"

**왜 데이터를 받기만 할 때도 `SPI1->DR = 0`을 써서 더미 데이터를 보내는가?** SPI는 클럭을 항상 마스터가 만든다. 슬레이브는 클럭 없이는 아무것도 내보낼 수 없다(수동적으로 응답만 함). 그래서 마스터가 "받기만" 하고 싶어도, 클럭 펄스를 만들려면 뭔가를 보내는 동작을 해야 한다 — 그 내용이 의미 없어도(0이어도) 상관없다. 이게 SPI가 항상 "전이중(full-duplex)"처럼 동작하는 이유다: 받으려면 보내야 한다.

**왜 `spi1_transmit()` 끝에서 `DR`과 `SR`을 한 번씩 읽는가?** 이건 OVR(Overrun, 수신 오버런) 에러 플래그를 클리어하는 관용적인 절차다. SPI 하드웨어는 "이전 수신 데이터를 안 읽었는데 새 데이터가 들어오면" OVR 플래그를 세우는데, 이 플래그가 세팅된 채로 남아있으면 다음 통신이 꼬일 수 있다. 데이터시트가 정해준 순서(DR 읽고 → SR 읽기)대로 읽으면 이 플래그가 지워진다 — 코드만 보면 "왜 값을 쓰지도 않고 그냥 읽기만 하지?"처럼 보이지만, 읽는 행위 자체가 하드웨어 플래그를 리셋시키는 부작용(side effect)이 있는 것이다.

**왜 CS를 GPIO로 직접 Low/High 하는 함수(`cs_enable`/`cs_disable`)를 따로 뒀는가?** SPI 트랜잭션은 "CS를 Low로 내려서 슬레이브를 선택 → 데이터 주고받기 → CS를 다시 High로 올려서 트랜잭션 종료"의 정확한 순서를 지켜야 한다. 이 시작/끝 신호를 함수로 분리해두면, `main.c`나 `adxl345.c`에서 여러 바이트를 주고받는 동안 실수로 CS를 빼먹거나 순서를 틀리는 걸 방지할 수 있다 — 하드웨어 프로토콜의 "경계"를 코드 구조로 명시하는 패턴이다.

**왜 `CPOL=1, CPHA=1`(SPI 모드3)을 쓰는가?** 이건 이 코드가 선택한 값이 아니라, **ADXL345 센서의 데이터시트가 요구하는 값**이다. SPI에는 클럭 극성(쉴 때 High/Low)과 위상(어느 에지에서 데이터를 샘플링할지) 조합으로 4가지 모드가 있는데, 마스터와 슬레이브가 반드시 같은 모드를 써야 통신이 된다. 그래서 이런 설정값은 "왜 이 숫자인가"를 이해하려면 항상 상대편 칩(여기선 ADXL345)의 데이터시트를 봐야 한다 — STM32 레지스터만 봐서는 답이 안 나온다.

## 4. 실습 결과

⚠️ **미검증**. `make` 빌드로 컴파일·링크만 확인. (`arm-none-eabi-size`): text=2328, data=0, bss=2560, 경고 없음. ADXL345 모듈 확보 후 실기 검증 예정 — 절차는 `docs/PENDING_TESTS.md` 참고.

## 5. 시험 대비 핵심 정리

- Q. SPI가 UART와 다른 점은? → 클럭선(SCK)을 마스터가 직접 만드는 동기 통신
- Q. SPI로 받기만 할 때도 뭔가를 보내야 하는 이유는? → 클럭 펄스는 마스터가 데이터를 보내는 동작을 통해서만 생기기 때문
- Q. CS를 하드웨어 NSS 대신 GPIO로 쓰는 이유는? → 멀티 슬레이브 확장이 쉽고 제어가 더 직관적이라 실무에서도 흔한 방식
- Q. SPI 모드(CPOL/CPHA)는 누가 정하는가? → 마스터가 임의로 정하는 게 아니라 슬레이브(센서) 데이터시트가 요구하는 값을 맞춰야 함

---
**네비게이션**: 이전: [[Bare-metal-C-Ch11-ADC|Ch11. ADC]] · [[Bare‐metal-C-Programming|전체 목차]] · 다음: [[Bare-metal-C-Ch13-I2C|Ch13. I2C]]