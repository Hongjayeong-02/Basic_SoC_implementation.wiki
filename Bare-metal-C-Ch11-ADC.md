<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Ch11. ADC (Analog-to-Digital Converter)</h1>
<blockquote>
<p>[[Bare-metal-C-00-필수개념|00]] 와 [[Bare-metal-C-Ch07-GPIO|Ch07. GPIO]](이 챕터가 출력에 재사용) 를 먼저 보면 좋다.</p>
</blockquote>
<h2>이 챕터가 하는 일 (한 줄 요약)</h2>
<p>PA1 핀에 걸리는 <strong>아날로그 전압(0~3.3V)</strong> 을 ADC로 <strong>디지털 숫자(0~4095)</strong> 로 바꿔서, 계속 UART로 출력한다. 포텐셔미터(가변저항)를 돌리면 출력되는 숫자가 실시간으로 바뀐다.</p>
<h2>1. 이론</h2>
<h3>ADC가 하는 일 — 아날로그를 어떻게 숫자로 바꾸나</h3>
<p>CPU는 디지털(0 아니면 1)만 이해한다. 근데 센서나 가변저항은 연속적인 전압(예: 1.7V, 2.3V처럼 무한히 세밀한 값)을 낸다. ADC는 이 연속적인 전압을 "몇 단계로 쪼갠 숫자"로 근사해서 바꿔주는 하드웨어다. 이 칩의 ADC는 <strong>12비트</strong>라서 0~4095(2¹²=4096단계) 사이의 정수로 결과가 나온다. 0V면 0, 3.3V(기준전압)면 4095에 가까운 값이다.</p>
<h3>이 챕터는 "보드 차이 없음" 첫 사례</h3>
<p>Ch06~10까지는 매번 "원서(F411) vs 이 보드(F439ZI)" 핀/레지스터 차이표가 있었는데, ADC1 모듈은 STM32F4 시리즈 전체가 공유하는 동일한 IP(내부 회로 설계)라서 <strong>PA1→ADC1_IN1 매핑, 레지스터, 비트 위치가 원서와 완전히 동일</strong>하다. 코드를 그대로 갖다 써도 되고, 배선만 이 보드의 PA1 핀에 하면 된다 — "보드가 달라도 안 바뀌는 부분도 있다"는 걸 확인하는 챕터.</p>
<h3>핵심 레지스터</h3>

레지스터 | 역할
-- | --
ADC1->SQR3 | 변환 순서(시퀀스)의 각 순번에 어떤 채널을 쓸지 지정. 여기선 채널1(PA1) 하나만
ADC1->SQR1 | 시퀀스 길이 L[3:0]. 0=채널 1개만 변환한다는 뜻
ADC1->CR2 | ADON(bit0, 전원 켜기), CONT(bit1, 연속 변환), SWSTART(bit30, 소프트웨어로 변환 시작)
ADC1->SR | EOC(bit1, End Of Conversion — 변환 끝났다는 신호)
ADC1->DR | 변환 결과가 담기는 곳(0~4095)


<h2>2. 코드</h2>
<h3>adc.h</h3>
<pre><code class="language-c">#ifndef ADC_H__
#define ADC_H__
#include &lt;stdint.h&gt;
#include "stm32f4xx.h"

void pa1_adc_init(void);
void start_conversion(void);
uint32_t adc_read(void);

#endif
</code></pre>
<h3>adc.c</h3>
<pre><code class="language-c">#include "adc.h"

#define GPIOAEN         (1U &lt;&lt; 0)
#define ADC1EN          (1U &lt;&lt; 8)   /* RCC_APB2ENR.ADC1EN */

#define ADC_CH1         (1U &lt;&lt; 0)
#define ADC_SEQ_LEN_1   0x00U

#define CR2_ADON        (1U &lt;&lt; 0)
#define CR2_CONT        (1U &lt;&lt; 1)
#define CR2_SWSTART     (1U &lt;&lt; 30)
#define SR_EOC          (1U &lt;&lt; 1)

void pa1_adc_init(void)
{
    RCC-&gt;AHB1ENR |= GPIOAEN;

    /* PA1을 Analog 모드(11)로 */
    GPIOA-&gt;MODER |= (1U &lt;&lt; 2);
    GPIOA-&gt;MODER |= (1U &lt;&lt; 3);

    RCC-&gt;APB2ENR |= ADC1EN;

    ADC1-&gt;SQR3 = ADC_CH1;       /* 시퀀스 1번째 = 채널1 */
    ADC1-&gt;SQR1 = ADC_SEQ_LEN_1; /* 시퀀스 길이 = 1 */

    ADC1-&gt;CR2 |= CR2_ADON;
}

void start_conversion(void)
{
    ADC1-&gt;CR2 |= CR2_CONT;
    ADC1-&gt;CR2 |= CR2_SWSTART;
}

uint32_t adc_read(void)
{
    while (!(ADC1-&gt;SR &amp; SR_EOC)) { }
    return ADC1-&gt;DR;
}
</code></pre>
<h3>main.c (핵심 부분)</h3>
<pre><code class="language-c">int main(void)
{
    uint32_t sensor_value;

    uart_init();
    pa1_adc_init();
    start_conversion();

    while (1)
    {
        sensor_value = adc_read();
        uart_print_value(sensor_value);   /* "Sensor Value: NNNN\r\n" 출력 */
        systick_msec_delay(200);
    }
}
</code></pre>
<h2>3. 코드 설명 — "왜 이렇게 쓰는가"</h2>
<p><strong>왜 <code>CONT</code>(연속 변환)를 켜두고 <code>start_conversion()</code>은 딱 한 번만 부르는가?</strong> ADC에는 두 가지 사용 방식이 있다: ①한 번 변환하고 멈추는 단발(single) 모드, ②<code>CONT=1</code>로 켜두면 변환이 끝나자마자 자동으로 다음 변환을 계속 시작하는 연속(continuous) 모드. 이 코드는 연속 모드를 쓰기 때문에 <code>while(1)</code> 루프 안에서 <code>adc_read()</code>를 부를 때마다 ADC가 "이미 백그라운드에서 계속 돌고 있는 최신 변환값"을 EOC 대기 후 가져오는 구조다 — 매번 <code>SWSTART</code>를 다시 켤 필요가 없다. 만약 단발 모드였다면 <code>adc_read()</code> 안에서 매번 <code>SWSTART</code>를 다시 세팅해야 한다.</p>
<p><strong>왜 <code>MODER</code>를 두 비트 다 <code>|=</code>로만 세팅하는가 (clear 없이)?</strong> 다른 챕터(GPIO 출력 등)에서는 항상 <code>&amp;= ~(...)</code> 로 지우고 <code>|=</code>로 세팅하는 clear-then-set 패턴을 쓰는데, 여기서는 OR만 했다. 이유는 GPIO의 <code>MODER</code> 리셋(전원 켤 때) 기본값이 대부분 <code>11</code>(Analog 모드)이기 때문이다 — 이미 0이 아니라 1로 채워져 있는 상태라, 지울 필요 없이 두 비트를 1로 만들면(OR) 결과적으로 <code>11</code>이 된다. 다만 이건 "리셋값을 안다"는 전제가 있어야 안전한 축약이라, 값을 안다고 clear를 생략하는 게 항상 안전하진 않으므로, 헷갈리면 항상 clear-then-set을 쓰는 게 안전하다.</p>
<p><strong>왜 <code>adc_read()</code>는 <code>EOC</code>를 기다린 다음에 <code>DR</code>을 읽는가?</strong> ADC가 전압을 숫자로 바꾸는 데는 물리적으로 시간이 걸린다(샘플링 + 변환 시간). 그 작업이 끝나기 전에 <code>DR</code>을 읽으면 이전 변환값이거나 쓰레기값이 나올 수 있다. <code>EOC</code> 플래그는 "지금 DR에 있는 값이 방금 끝난 유효한 변환 결과"라는 걸 보장해주는 신호라서, UART의 <code>TXE</code> 폴링과 똑같은 논리로 "준비될 때까지 기다렸다가 읽는다"는 패턴이 반복된다 — 이게 베어메탈에서 가장 흔한 관용구다: <strong>상태 레지스터의 플래그를 폴링 → 준비되면 데이터 레지스터를 읽거나 쓴다.</strong></p>
<h2>4. 실습 결과</h2>
<p>CubeIDE 빌드+다운로드+런까지 실제 보드에서 확인 완료. 포텐셔미터 배선 시 노브를 돌리면 출력값이 대략 0~4095 사이에서 따라 움직이는 것을 확인.</p>
<p>검증 결과 (<code>arm-none-eabi-size</code>): text=1420, data=0, bss=2560, 경고 없음.</p>
<h2>5. 시험 대비 핵심 정리</h2>
<ul>
<li>Q. 12비트 ADC의 출력 범위는? → 0~4095 (2¹²단계)</li>
<li>Q. <code>CONT</code> 비트를 켜는 이유는? → 매번 <code>SWSTART</code>를 다시 안 켜도 ADC가 계속 자동으로 재변환하게 하려고</li>
<li>Q. <code>EOC</code> 플래그를 기다리는 이유는? → 변환이 실제로 끝난 뒤의 유효한 값만 <code>DR</code>에서 읽기 위해(폴링 동기화)</li>
<li>Q. 이 챕터에서 보드 차이가 없는 이유는? → ADC1은 STM32F4 시리즈 전체가 공유하는 공통 IP라서 PA1 핀 매핑과 레지스터가 F411/F439 동일</li>
</ul>
<hr>
<p><strong>네비게이션</strong>: 이전: [[Bare-metal-C-Ch10-UART|Ch10. UART]] · [[Bare‐metal-C-Programming|전체 목차]] · 다음: [[Bare-metal-C-Ch12-SPI|Ch12. SPI]]</p></body></html><!--EndFragment-->
</body>
</html>