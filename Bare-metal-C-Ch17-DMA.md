<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Ch17. Direct Memory Access (DMA) ✅</h1>
<blockquote>
<p>[[Bare-metal-C-00-필수개념|00]] 와 [[Bare-metal-C-Ch10-UART|Ch10. UART]](이 챕터가 UART로 결과를 출력)를 먼저 보면 좋다.</p>
<p>✅ <strong>실기 검증 완료</strong>: <code>Temp buffer[0]: 892</code>부터 <code>[4]: 23</code>까지 소스 배열과 정확히 일치하는 값이 UART로 출력돼, DMA가 CPU 개입 없이 정확하게 메모리를 복사했음을 확인.</p>
</blockquote>
<h2>이 챕터가 하는 일 (한 줄 요약)</h2>
<p>DMA2_Stream0으로 <strong>메모리-투-메모리</strong> 전송을 해서, CPU 개입 없이 DMA 하드웨어가 배열 하나를 다른 배열로 그대로 복사하게 만든다. 전송 완료는 인터럽트로 통보받는다.</p>
<h2>1. 이론</h2>
<h3>DMA가 왜 필요한가 — CPU를 거치지 않는 데이터 이동</h3>
<p>지금까지의 챕터(UART, ADC, SPI, I2C)는 전부 CPU가 직접 레지스터를 읽거나 써서 데이터를 옮겼다(<code>while(!TXE){} DR=data</code> 같은 패턴). 이건 CPU가 그 작업이 끝날 때까지 다른 일을 못 한다는 뜻이다. **DMA(Direct Memory Access)**는 이 데이터 이동 자체를 전담하는 별도의 하드웨어다 — CPU는 "어디서 어디로 몇 바이트 옮겨라"만 DMA 컨트롤러에 설정해주고 시작만 시키면, 그다음부터 CPU는 완전히 자유롭고 DMA가 백그라운드에서 실제 복사를 수행한다. 이 챕터의 메모리-투-메모리 예제가 그 원리를 가장 단순하게 보여준다: CPU는 <code>dma_transfer_start()</code>를 부른 뒤 아무것도 안 하고, DMA가 알아서 5개의 값을 복사해온다.</p>
<h3>왜 이 챕터는 Mem-to-Mem만 구현했나</h3>
<p>원서는 ADC DMA/UART DMA/Mem-to-Mem DMA 세 가지를 다루지만, ADC DMA는 포텐셔미터가 없고 UART DMA는 키보드 입력 기반이라 자동 재현이 애매해서, <strong>배선이나 외부 입력 없이 그 자체로 완결되는 Mem-to-Mem</strong>을 대표 예제로 골랐다(개념 요약은 아래 참고).</p>
<h3>스트림/채널과 전송 모드</h3>
<p>DMA1/DMA2 각각 8개의 스트림을 갖고, 각 스트림은 최대 8개 채널 중 하나를 선택한다(<code>CHSEL[2:0]</code>). 전송 모드는 3가지: 페리페럴→메모리(예: ADC 결과→배열), 메모리→페리페럴(예: 배열→UART 송신 레지스터), 메모리→메모리(이번 예제).</p>
<h3>핵심 레지스터</h3>

레지스터 | 역할
-- | --
DMAx_SxCR | 스트림 설정: EN, CHSEL, DIR, CIRC(순환모드), PINC/MINC(주소 자동증가), PSIZE/MSIZE, TCIE/TEIE
DMAx_SxNDTR | 전송할 데이터 개수. 전송마다 1씩 감소, 0이 되면 정지(순환모드 아니면)
DMAx_SxPAR | 페리페럴(또는 Mem-to-Mem의 소스) 주소
DMAx_SxM0AR | 메모리(또는 Mem-to-Mem의 목적지) 주소
DMAx_SxFCR | FIFO 제어
DMAx->LISR/HISR | 인터럽트 상태 (스트림 0~3은 LISR, 4~7은 HISR)
DMAx->LIFCR/HIFCR | 위 플래그를 클리어(1을 써서 클리어)


<h2>2. 코드</h2>
<h3>dma.c (설정)</h3>
<pre><code class="language-c">void dma2_mem2mem_config(void)
{
    RCC-&gt;AHB1ENR |= DMA2EN;

    /* 설정 변경 전 스트림 비활성화 (EN=0 될 때까지 대기) */
    DMA2_Stream0-&gt;CR = 0;
    while ((DMA2_Stream0-&gt;CR &amp; DMA_SCR_EN)) {}

    /* 메모리/페리페럴 데이터 크기 = half-word(16bit) */
    DMA2_Stream0-&gt;CR |= (1U &lt;&lt; 13); DMA2_Stream0-&gt;CR &amp;= ~(1U &lt;&lt; 14);
    DMA2_Stream0-&gt;CR |= (1U &lt;&lt; 11); DMA2_Stream0-&gt;CR &amp;= ~(1U &lt;&lt; 12);

    /* 양쪽 주소 자동 증가 */
    DMA2_Stream0-&gt;CR |= DMA_SCR_MINC;
    DMA2_Stream0-&gt;CR |= DMA_SCR_PINC;

    /* DIR[1:0] = 10 : Memory-to-Memory */
    DMA2_Stream0-&gt;CR &amp;= ~(1U &lt;&lt; 6);
    DMA2_Stream0-&gt;CR |= (1U &lt;&lt; 7);

    DMA2_Stream0-&gt;CR |= DMA_SCR_TCIE;   /* 전송완료 인터럽트 */
    DMA2_Stream0-&gt;CR |= DMA_SCR_TEIE;   /* 전송에러 인터럽트 */

    DMA2_Stream0-&gt;FCR |= DMA_SFCR_DMDIS; /* FIFO 모드 */
    DMA2_Stream0-&gt;FCR |= (1U &lt;&lt; 0);
    DMA2_Stream0-&gt;FCR |= (1U &lt;&lt; 1);      /* threshold = Full */

    NVIC_EnableIRQ(DMA2_Stream0_IRQn);
}

void dma_transfer_start(uint32_t src_buff, uint32_t dest_buff, uint32_t len)
{
    DMA2_Stream0-&gt;PAR = src_buff;
    DMA2_Stream0-&gt;M0AR = dest_buff;
    DMA2_Stream0-&gt;NDTR = len;

    DMA2_Stream0-&gt;CR |= DMA_SCR_EN;   /* 활성화 -&gt; 전송 시작 */
}
</code></pre>
<h3>main.c</h3>
<pre><code class="language-c">uint16_t sensor_data_arr[BUFFER_SIZE] = { 892, 731, 1234, 90, 23 };
uint16_t temp_data_arr[BUFFER_SIZE];
volatile uint8_t g_transfer_cmplt;

int main(void)
{
    g_transfer_cmplt = 0;
    uart_init();
    dma2_mem2mem_config();

    dma_transfer_start((uint32_t)sensor_data_arr, (uint32_t)temp_data_arr, BUFFER_SIZE);

    while (!g_transfer_cmplt) {}   /* DMA가 끝낼 때까지 대기 */

    for (int i = 0; i &lt; BUFFER_SIZE; i++)
    {
        uart_write_string("Temp buffer[");
        uart_print_uint16((uint16_t)i);
        uart_write_string("]: ");
        uart_print_uint16(temp_data_arr[i]);
        uart_write_string("\r\n");
    }

    g_transfer_cmplt = 0;
    while (1) {}
}

void DMA2_Stream0_IRQHandler(void)
{
    if ((DMA2-&gt;LISR) &amp; LISR_TCIF0)
    {
        g_transfer_cmplt = 1;
        DMA2-&gt;LIFCR |= LIFCR_CTCIF0;
    }
    if ((DMA2-&gt;LISR) &amp; LISR_TEIF0)
    {
        DMA2-&gt;LIFCR |= LIFCR_CTEIF0;
    }
}
</code></pre>
<h2>3. 코드 설명 — "왜 이렇게 쓰는가"</h2>
<p><strong>왜 <code>g_transfer_cmplt</code>은 <code>volatile</code>로 선언했는가?</strong> 이 변수는 <code>main()</code>의 <code>while(!g_transfer_cmplt){}</code> 루프와 <code>DMA2_Stream0_IRQHandler()</code> ISR 양쪽에서 접근된다. 컴파일러 입장에서 <code>main()</code>만 보면 이 루프 안에서 <code>g_transfer_cmplt</code>을 아무도 안 바꾸니까 "어차피 항상 false"라고 최적화해서 무한루프로 만들어버릴 수 있다(00번 페이지에서 다룬 volatile의 핵심 이유). <code>volatile</code>을 붙이면 컴파일러는 "이 값은 내가 모르는 사이(=인터럽트)에 바뀔 수 있다"고 인식해서 매번 실제 메모리를 다시 읽는다.</p>
<p><strong>왜 <code>main()</code>이 <code>dma_transfer_start()</code>를 부른 뒤 <code>while(!g_transfer_cmplt){}</code>로 폴링하는가 — DMA를 쓰는 의미가 없어 보이는데?</strong> 맞는 지적이다. 이 예제는 "DMA가 실제로 정확하게 복사하는지" 검증이 목적이라 단순하게 폴링으로 기다리지만, 실제로 DMA의 이점을 살리려면 이 대기 시간 동안 <code>main()</code>이 다른 작업(다른 센서 읽기, UART 송신 등)을 하다가 인터럽트가 오면 그때 결과를 처리하는 식으로 짜는 게 정석이다. 즉 이 코드의 핵심은 "DMA가 도는 동안 CPU가 놀아도 된다"는 구조 자체지, 이 예제가 그 이점을 최대로 활용하진 않는다.</p>
<p><strong>왜 <code>DMA2_Stream0-&gt;CR = 0</code> 다음에 <code>EN</code> 비트가 0이 될 때까지 또 기다리는가?</strong> DMA 스트림은 활성화(<code>EN=1</code>) 상태에서는 대부분의 설정 필드를 바꿀 수 없다(하드웨어가 그렇게 막아둠). <code>CR=0</code>으로 쓰는 순간 곧바로 <code>EN</code>이 0이 되는 게 아니라, 진행 중이던 전송이 실제로 멈추기까지 약간의 지연이 있을 수 있어서, "진짜로 멈췄다"를 <code>EN</code> 비트를 다시 읽어서 확인하는 것 — [[Bare-metal-C-Ch16-IWDG|Ch16 IWDG]]의 <code>PVU</code>/<code>RVU</code> 대기, [[Bare-metal-C-Ch15-RTC|Ch15 RTC]]의 <code>RSF</code> 대기와 같은 계열의 "하드웨어가 실제로 반영했는지 확인 후 다음 단계로" 패턴이다.</p>
<p><strong>전송완료(<code>TCIF0</code>)와 전송에러(<code>TEIF0</code>)를 왜 따로 확인하고 따로 클리어하는가?</strong> 두 플래그는 각각 별도의 상황(정상 종료 vs 버스 에러 등)을 나타내는 독립적인 비트다. 하나의 ISR 안에서 <code>if</code>를 두 번 쓰는 이유는 이 두 이벤트가 동시에 발생할 수도 있고(드물지만), 각각 다른 후속 처리(성공 시 결과 사용, 에러 시 재시도/로깅)가 필요하기 때문에 처음부터 분리해서 확인하는 게 안전하다.</p>
<h2>4. 실습 결과</h2>
<p>STM32CubeIDE 빌드+다운로드+런까지 실제 보드에서 확인. <code>Temp buffer[0]: 892</code>부터 <code>[4]: 23</code>까지 소스 배열과 정확히 일치. 실기 테스트 중 관찰한 두 현상(Ch16 프로젝트를 복사한 경우 IWDG가 살아있어 무한 리셋되는 것, ST-LINK reset&amp;run으로 인한 플래시 시점 이중 출력)은 이 챕터 코드의 문제가 아님을 확인.</p>
<p>검증 결과 (<code>arm-none-eabi-size</code>): text=1640, data=12, bss=2572, 경고 없음.</p>
<h2>ADC DMA / UART DMA (개념만 요약, 미구현)</h2>
<ul>
<li><strong>ADC DMA</strong>: <code>ADC-&gt;DR</code>을 매번 CPU가 읽는 대신 DMA가 자동으로 배열에 채워 넣음. <code>DIR=00</code>(Peripheral-to-Memory), <code>CIRC=1</code>(순환모드)로 연속 샘플링에 흔히 씀.</li>
<li><strong>UART DMA</strong>: 송신은 <code>DIR=01</code>(Memory-to-Peripheral)로 배열→<code>USART-&gt;DR</code>, 수신은 <code>DIR=00</code>으로 <code>USART-&gt;DR</code>→배열. <code>USART-&gt;CR3</code>의 <code>DMAT</code>/<code>DMAR</code> 비트로 UART 쪽 DMA 요청을 켜야 함.</li>
</ul>
<h2>5. 시험 대비 핵심 정리</h2>
<ul>
<li>Q. DMA를 쓰는 핵심 이유는? → 데이터 이동 작업을 CPU 대신 전담 하드웨어가 처리해서 CPU가 자유로워짐</li>
<li>Q. ISR과 공유되는 변수는 왜 volatile로 선언하는가? → 컴파일러가 "이 값은 내가 모르는 사이 바뀔 수 있다"고 인식하게 해서 최적화로 인한 오동작을 막기 위해</li>
<li>Q. 전송 방향(DIR)의 3가지는? → Peripheral-to-Memory, Memory-to-Peripheral, Memory-to-Memory</li>
<li>Q. TCIF0/TEIF0을 왜 각각 클리어하는가? → 서로 다른 독립적 이벤트라 각각 다른 후속 처리가 필요하기 때문</li>
</ul>
<hr>
<p><strong>네비게이션</strong>: 이전: [[Bare-metal-C-Ch16-IWDG|Ch16. IWDG]] · [[Bare‐metal-C-Programming|전체 목차]] · 다음: [[Bare-metal-C-Ch18-StandbyMode|Ch18. Standby 모드]]</p></body></html><!--EndFragment-->
</body>
</html>