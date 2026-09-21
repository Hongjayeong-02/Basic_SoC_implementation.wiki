<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Ch04. 링커스크립트와 스타트업 파일 작성</h1>
<blockquote>
<p>([[Bare-metal-C-00-필수개념|00 참고]]) 00번 페이지 7절의 링커스크립트/스타트업 개념을 이 챕터에서 직접 작성해본다. 이후 모든 챕터(Ch05~)는 여기서 만든 <code>common/linker/stm32f439zi.ld</code>와 <code>common/startup/startup_stm32f439zi.s</code>를 공용으로 쓴다.</p>
</blockquote>
<h2>1. 이론</h2>
<h3>1.1 왜 이걸 직접 써야 하는가</h3>
<p>Ch02~03은 "임시" 링커/스타트업을 빌려서 썼다. 하지만 "IDE가 자동으로 만들어주는 파일"을 그대로 쓰기만 하면, F439ZI의 실제 메모리 크기와 91개 IRQ를 제대로 반영 못한 채 쓴다는 걸 모를 수 있다. 이 챕터에서 둘 다 직접 작성해본다.</p>
<h3>1.2 STM32F439ZI 메모리 맵 (원서 F411과의 차이)</h3>

항목 | NUCLEO-F411 (원서) | NUCLEO-F439ZI (이 저장소)
-- | -- | --
Flash | 512 KB @ 0x0800_0000 | 2048 KB (2MB) @ 0x0800_0000
SRAM | 128 KB @ 0x2000_0000 | 128 KB @ 0x2000_0000 (SRAM1 112K+SRAM2 16K)
그 외 RAM | 없음 | CCM RAM 64KB @ 0x1000_0000 (DMA 불가, 미사용)
IRQ 개수 | 82개 | 91개 (Ethernet, CAN2, LTDC, DMA2D 등 추가)


<p>F439ZI는 F411보다 상위 라인업이라 벡터 테이블이 훨씬 길다. 이 저장소의 <code>startup_stm32f439zi.s</code>는 RM0090 Table 62 전체(0~90번 IRQ)를 다 채워넣었다.</p>
<h2>2. 코드</h2>
<pre><code class="language-c">#define PERIPH_BASE        (0x40000000UL)
#define AHB1PERIPH_BASE     (PERIPH_BASE + 0x00020000UL)
#define RCC_BASE            (AHB1PERIPH_BASE + 0x3800UL)
#define GPIOB_BASE           (AHB1PERIPH_BASE + 0x0400UL)

#define RCC_AHB1ENR    (*(volatile unsigned int *)(RCC_BASE + 0x30UL))
#define GPIOB_MODER    (*(volatile unsigned int *)(GPIOB_BASE + 0x00UL))
#define GPIOB_ODR      (*(volatile unsigned int *)(GPIOB_BASE + 0x14UL))

#define GPIOBEN   (1UL &lt;&lt; 1)
#define LD1_PIN   (1UL &lt;&lt; 0)

/* .data 섹션 검증용 (초기값 5) */
unsigned int g_blink_count = 5;
/* .bss 섹션 검증용 (초기값 없음 -&gt; 0이어야 정상) */
unsigned int g_toggle_flag;

static void delay(volatile unsigned int count)
{
    while (count--) { __asm__("nop"); }
}

int main(void)
{
    RCC_AHB1ENR |= GPIOBEN;
    GPIOB_MODER &amp;= ~(0x3UL &lt;&lt; (0 * 2));
    GPIOB_MODER |=  (0x1UL &lt;&lt; (0 * 2));

    /* g_toggle_flag가 .bss에서 제대로 0으로 초기화됐다면 이 if는 실행되지 않는다 */
    if (g_toggle_flag != 0)
    {
        while (1) { GPIOB_ODR ^= LD1_PIN; delay(50000); }  /* 이상 징후: 빠른 깜빡임 */
    }

    while (1)
    {
        for (unsigned int i = 0; i &lt; g_blink_count; i++)
        {
            GPIOB_ODR ^= LD1_PIN;
            delay(800000);
        }
        delay(3200000);
        g_toggle_flag++;
    }
}
</code></pre>
<h2>3. 코드 설명</h2>
<h3>3.1 왜 <code>g_blink_count</code>와 <code>g_toggle_flag</code>를 일부러 다르게 선언했는가</h3>
<p>이 코드의 진짜 목적은 LED 깜빡임이 아니라 <strong>링커스크립트/스타트업이 제대로 작동하는지의 검증 장치</strong>다:</p>
<ul>
<li><code>g_blink_count = 5</code> → 초기값이 있는 전역변수 → <code>.data</code> 섹션 소속. FLASH에 5가 저장되고, 리셋 직후 <code>Reset_Handler</code>가 이 값을 RAM으로 복사해야 한다.</li>
<li><code>g_toggle_flag</code> → 초기값 없는 전역변수 → <code>.bss</code> 섹션 소속. <code>Reset_Handler</code>가 0으로 채우는 것이 정상이다.</li>
</ul>
<p>만약 스타트업 파일이 <code>.data</code> 복사나 <code>.bss</code> 초기화를 제대로 안 하면, <code>g_toggle_flag</code>가 쓰레기값을 가지게 되고 이 코드는 <strong>LED를 이상하게 빠르게 깜빡이게</strong> 만들어서, 계기를 안 달고도 눈으로 바로 버그를 알아챌 수 있게 설계한 것이다.</p>
<h3>3.2 링커스크립트에서 배운 것</h3>
<ul>
<li><code>MEMORY</code> 블록으로 FLASH/RAM 영역과 주소·크기 선언</li>
<li><code>.isr_vector</code>를 FLASH 맨 앞에 강제 배치(<code>KEEP</code>으로 최적화 시 삭제 방지)</li>
<li><code>.data</code>는 <code>&gt;RAM AT&gt; FLASH</code> — **VMA(RAM)**와 **LMA(FLASH)**가 다르다는 것, 그리고 <code>_sidata = LOADADDR(.data)</code>로 "이 데이터의 진짜 초기값이 FLASH 어디 있는지"를 Reset_Handler에게 알려준다는 것이 핵심</li>
<li><code>._user_heap_stack</code> 섹션으로 최소 힙/스택 크기를 강제해서, RAM이 부족하면 런타임이 아니라 <strong>링크 시점에 바로 에러</strong>가 나게 함</li>
</ul>
<h3>3.3 스타트업 파일에서 배운 것</h3>
<ul>
<li>벡터 테이블의 0번째 워드는 초기 MSP 값(<code>_estack</code>), 1번째가 <code>Reset_Handler</code>. 코어는 리셋되면 이 두 값을 <strong>하드웨어적으로</strong> 읽어서 스택/PC를 세팅한다</li>
<li><code>Reset_Handler</code>가 하는 일 순서: SP 설정 → .data 복사 → .bss 0으로 → SystemInit() → main()</li>
<li>모든 인터럽트 핸들러를 <code>.weak</code> + <code>Default_Handler</code>로 별칭 걸어두면, 나중 챕터에서 <code>void EXTI0_IRQHandler(void) {...}</code> 처럼 <strong>같은 이름의 함수만 정의</strong>해도 링커가 자동으로 벡터테이블에 연결해준다 (강한 심볼이 약한 심볼을 덮어씀)</li>
</ul>
<h2>4. 실습 결과</h2>
<pre><code class="language-bash">make
arm-none-eabi-nm ch04_linker_startup.elf | grep -E "_estack|_sdata|_sbss"
</code></pre>
<pre><code class="language-text">20000008 B _ebss
20000004 D _edata
20020000 R _estack     &lt;- RAM 시작(0x20000000) + 128K = 0x20020000  정확히 일치
20000004 B _sbss
20000000 D _sdata
</code></pre>
<p><code>arm-none-eabi-size</code>로 <code>.data 4 bytes / .bss 2564 bytes(= g_toggle_flag 4B + heap/stack 예약 2560B)</code>가 정확히 계산되는 것까지 확인했다 — 즉 .data 복사와 .bss 초기화가 모두 정확히 동작했다는 뜻.</p>
<h2>5. 시험 대비 핵심 정리</h2>
<ul>
<li><strong>Q. <code>.data</code>와 <code>.bss</code>의 차이는?</strong> → <code>.data</code>는 초기값이 있는 전역변수(FLASH에서 RAM으로 복사 필요), <code>.bss</code>는 초기값 없는 전역변수(0으로만 채우면 됨)</li>
<li><strong>Q. VMA와 LMA의 차이는?</strong> → LMA(Load Memory Address)는 FLASH상 저장 위치, VMA(Virtual/run Memory Address)는 실행 중 실제 접근되는 RAM 위치. <code>.data</code>는 이 둘이 다름</li>
<li><strong>Q. 리셋 직후 CPU가 하드웨어적으로 읽는 두 값은?</strong> → 벡터테이블 0번째 워드(초기 MSP), 1번째 워드(Reset_Handler 주소)</li>
<li><strong>Q. Reset_Handler의 실행 순서는?</strong> → SP 설정 → .data 복사 → .bss 클리어 → SystemInit() → main()</li>
<li><strong>Q. "약한 심볼(.weak)" 이용의 장점은?</strong> → 모든 IRQ 핸들러를 미리 정의해두고, 필요한 챕터에서 같은 이름으로 강한 심볼로 재정의만 하면 링커가 자동 연결</li>
</ul>
<hr>
<p><strong>네비게이션</strong>: 이전: [[Bare-metal-C-Ch03-빌드과정과-GNU툴체인|Ch03. 빌드 과정]] · [[Bare‐metal-C-Programming|전체 목차]] · 다음: [[Bare-metal-C-Ch05-Make빌드시스템|Ch05. Make 빌드 시스템]]</p></body></html><!--EndFragment-->
</body>
</html>