<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Ch13. I2C (Inter-Integrated Circuit) + ADXL345 ⚠️ 센서값 미검증</h1>
<blockquote>
<p>[[Bare-metal-C-00-필수개념|00]] 와 [[Bare-metal-C-Ch12-SPI|Ch12. SPI]](같은 센서를 다른 프로토콜로 다시 붙이는 챕터라 비교하면서 보면 좋다)를 먼저 보면 좋다.</p>
<p>⚠️ STM32CubeIDE로 빌드+다운로드+런까지는 실제 보드에서 확인했지만, ADXL345 I2C 센서 모듈이 없어서 <strong>DEVID/가속도 값 자체는 미검증</strong>이다. 자세한 재개 절차는 <code>docs/PENDING_TESTS.md</code> 참고.</p>
</blockquote>
<h2>이 챕터가 하는 일 (한 줄 요약)</h2>
<p>Ch12와 똑같은 ADXL345 센서를, 이번엔 SPI 대신 <strong>I2C</strong>로 다시 붙인다 — 센서의 레지스터 맵은 동일하고 "통신 방식"만 바뀐다.</p>
<h2>1. 이론</h2>
<h3>I2C가 뭔지 — SPI와 뭐가 다른가</h3>
<p>I2C는 선이 딱 2개(SCL=클럭, SDA=데이터)만 필요하고, 여러 장치를 한 버스에 동시에 매달 수 있다(각자 다른 7비트 주소로 구분). SPI보다 선이 적고 확장이 쉽지만, 그만큼 프로토콜(START/STOP/ACK 시퀀스)이 더 복잡하고 속도는 보통 더 느리다(여기선 100kHz Standard-mode).</p>
<h3>이 챕터도 보드 차이가 없다</h3>
<p>I2C1의 GPIO 매핑(PB8=SCL, PB9=SDA, AF4)과 레지스터 구성은 STM32F4 시리즈 공통이라 원서(F411)와 이 보드 사이에 차이가 없다(Ch09 TIM, Ch11 ADC, Ch12 SPI에 이은 네 번째 "차이 없음" 사례).</p>
<h3>핵심 레지스터 (I2C1)</h3>

레지스터 | 역할
-- | --
I2C1->CR1 | PE(활성화), START/STOP, ACK(수신 ACK 여부), SWRST
I2C1->CR2 | FREQ[5:0]: APB1 클럭 주파수를 MHz로 알려줌(16 고정)
I2C1->CCR | SCL 주기를 결정하는 클럭 분주비
I2C1->TRISE | 최대 rise time 제한값
I2C1->SR1 | SB(START 생성됨), ADDR(주소 전송 완료), BTF, RXNE/TXE
I2C1->SR2 | BUSY. ADDR 클리어는 SR1을 읽은 뒤 SR2까지 읽어야 함
I2C1->DR | 송/수신 데이터 레지스터


<h3>100kHz 계산 (HSI 16MHz 기준)</h3>
<pre><code class="language-text">CCR   = (1/100kHz) / 2 / (1/16MHz) = 80
TRISE = 1000ns / (1/16MHz) + 1 = 17
</code></pre>
<h3>I2C 트랜잭션 흐름 (필수 암기)</h3>
<ol>
<li><strong>START</strong>: <code>CR1|=START</code> → <code>SB</code> 대기</li>
<li><strong>주소 전송</strong>: <code>DR</code>에 <code>(7비트주소&lt;&lt;1)|R/W</code> 씀 → <code>ADDR</code> 대기 → <strong>SR1 읽고 SR2도 읽어야</strong> ADDR 클리어됨(순서 중요!)</li>
<li><strong>송신</strong>: <code>TXE</code> 대기 후 <code>DR</code>에 씀, 마지막 바이트는 <code>BTF</code>까지 대기</li>
<li><strong>수신</strong>: <code>RXNE</code> 대기 후 <code>DR</code> 읽기. 마지막 바이트 받기 <em>전에</em> <code>ACK</code>를 0으로 내려서 NACK 예약 + <code>STOP</code> 예약</li>
<li><strong>레지스터 읽기</strong>: Write로 서브주소 전송 → Repeated START로 Read 전환 → 데이터 수신 → STOP</li>
</ol>
<h2>2. 코드</h2>
<h3>i2c.c (핵심 함수들)</h3>
<pre><code class="language-c">#define I2C_100KHZ            80U
#define SD_MODE_MAX_RISE_TIME 17U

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

    I2C1-&gt;DR = rw ? (uint8_t)((saddr &lt;&lt; 1) | 1U)
                  : (uint8_t)(saddr &lt;&lt; 1);
    while (!(I2C1-&gt;SR1 &amp; SR1_ADDR)) {}
    (void)I2C1-&gt;SR1;
    (void)I2C1-&gt;SR2;  /* ADDR 클리어: 반드시 SR1 -&gt; SR2 순서 */
}

void i2c1_byte_read(uint8_t saddr, uint8_t maddr, uint8_t *data)
{
    i2c1_start(saddr, 0U);
    i2c1_write_byte(maddr);

    I2C1-&gt;CR1 |= CR1_START;           /* Repeated START */
    while (!(I2C1-&gt;SR1 &amp; SR1_SB)) {}
    I2C1-&gt;DR = (uint8_t)((saddr &lt;&lt; 1) | 1U);
    while (!(I2C1-&gt;SR1 &amp; SR1_ADDR)) {}

    I2C1-&gt;CR1 &amp;= ~CR1_ACK;   /* 유일한(=마지막) 바이트라 NACK 예약 */
    (void)I2C1-&gt;SR1;
    (void)I2C1-&gt;SR2;
    i2c1_stop();

    while (!(I2C1-&gt;SR1 &amp; SR1_RXNE)) {}
    *data = (uint8_t)I2C1-&gt;DR;
}
</code></pre>
<h2>3. 코드 설명 — "왜 이렇게 쓰는가"</h2>
<p><strong>왜 <code>ADDR</code> 플래그를 클리어하려면 SR1만이 아니라 SR2까지 읽어야 하는가?</strong> 이건 STM32 I2C 하드웨어의 정해진 규칙이다. <code>ADDR</code> 비트는 "SR1을 읽은 다음 SR2를 읽는" 두 단계 시퀀스가 완료돼야 자동으로 0으로 내려간다(하드웨어가 그렇게 설계됨). 이 순서를 안 지키면(SR2를 안 읽으면) <code>ADDR</code>이 계속 1로 남아서 다음 단계로 못 넘어가고 코드가 멈춘 것처럼 보인다 — I2C 디버깅에서 가장 흔한 함정 중 하나다. 코드에서 <code>(void)I2C1-&gt;SR2;</code>처럼 값을 버리면서까지 읽는 이유가 바로 이 부작용(플래그 클리어) 때문이다.</p>
<p><strong>왜 마지막 바이트를 받기 <em>전에</em> <code>ACK</code>를 내리고 <code>STOP</code>을 미리 예약하는가?</strong> I2C 프로토콜에서 마스터는 슬레이브에게서 바이트를 받을 때마다 "ACK(더 줘)" 또는 "NACK(그만 줘)"로 응답한다. <strong>문제는 타이밍이다</strong> — 이미 받은 바이트를 CPU가 처리하는 동안 다음 바이트가 이미 들어오고 있을 수 있어서, "이 바이트가 마지막이다"라는 걸 미리(한 바이트 앞서서) 하드웨어에 알려줘야 한다. 그래서 마지막 바이트를 실제로 읽기 전에 <code>ACK=0</code>(다음엔 NACK 보내라)과 <code>STOP</code>(통신 끝내라)을 미리 세팅해두는 것 — 이 "한 박자 미리 예약"이 I2C 코드에서 제일 헷갈리는 부분이다.</p>
<p><strong>왜 <code>i2c1_byte_read()</code>는 START를 두 번 하는가(START → 주소 write → 다시 START)?</strong> 이걸 "Repeated START"라고 한다. I2C로 특정 레지스터 값을 읽으려면 ①먼저 "어느 레지스터를 읽을지"(서브주소, maddr)를 슬레이브에게 Write 모드로 알려주고, ②그다음 Read 모드로 전환해서 실제 값을 받아야 한다. 이 두 단계 사이에 STOP을 하지 않고 바로 START를 다시 보내는 이유는, STOP을 하면 버스를 놓아버려서 다른 마스터가 끼어들 수 있는데 Repeated START는 "이 트랜잭션은 아직 안 끝났다"는 걸 유지한 채로 방향만 바꾸는 방법이기 때문이다 — 원자적인(atomic) "레지스터 지정+읽기" 동작을 보장한다.</p>
<p><strong>Ch12(SPI)와 비교하면 뭐가 근본적으로 다른가?</strong> ADXL345 센서 자체의 레지스터 맵(<code>DEVID</code>, <code>DATA_FORMAT</code>, <code>POWER_CTL</code>, <code>DATA_START</code> 등)은 SPI든 I2C든 완전히 동일하다 — 바뀐 건 오직 "그 레지스터에 어떻게 접근하는가"라는 통신 계층뿐이다. SPI는 CS로 슬레이브를 고르고 주소 상위 비트로 R/W를 표시하는 반면, I2C는 7비트 주소(<code>0x53</code>)와 START/STOP 시퀀스로 슬레이브를 고른다. 이 구분(센서의 논리적 레지스터 맵 vs 통신 프로토콜)을 이해하면 같은 센서를 다른 버스로 옮길 때 뭘 바꿔야 하는지가 명확해진다.</p>
<h2>4. 실습 결과</h2>
<p>STM32CubeIDE 빌드+다운로드+런까지 실제 보드에서 확인 완료. 센서 미연결 상태라 DEVID/가속도 값 자체는 미검증 (ACK 대기 루프에서 실제로는 NACK/무응답 상황이지만 실행 자체는 확인됨).</p>
<p>검증 결과 (<code>arm-none-eabi-size</code>): text=2632, data=0, bss=2560, 경고 없음.</p>
<h2>5. 시험 대비 핵심 정리</h2>
<ul>
<li>Q. I2C가 SPI보다 선이 적은 이유는? → SCL/SDA 2선으로 여러 슬레이브를 주소로 구분해서 공유하기 때문(SPI는 슬레이브마다 CS선 추가 필요)</li>
<li>Q. ADDR 플래그 클리어에 SR1과 SR2를 둘 다 읽어야 하는 이유는? → STM32 I2C 하드웨어가 정한 규칙(두 레지스터를 순서대로 읽어야 자동 클리어됨)</li>
<li>Q. 마지막 수신 바이트 전에 ACK를 내리는 이유는? → ACK/NACK 응답은 다음 바이트가 오기 전에 미리 예약해야 하는 타이밍 제약 때문</li>
<li>Q. Repeated START를 쓰는 이유는? → STOP으로 버스를 놓지 않고 방향(Write→Read)만 바꿔서 레지스터 지정+읽기를 원자적으로 수행하기 위해</li>
<li>Q. Ch12(SPI)와 이 챕터에서 안 바뀐 것은? → ADXL345 센서 자체의 레지스터 맵(DEVID, DATA_FORMAT 등)</li>
</ul>
<hr>
<p><strong>네비게이션</strong>: 이전: [[Bare-metal-C-Ch12-SPI|Ch12. SPI]] · [[Bare‐metal-C-Programming|전체 목차]] · 다음: [[Bare-metal-C-Ch14-EXTI|Ch14. EXTI]]</p></body></html><!--EndFragment-->
</body>
</html>