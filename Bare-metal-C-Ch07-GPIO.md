<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Ch07. GPIO</h1>
<blockquote>
<p>([[Bare-metal-C-00-필수개념|00 참고]]) Ch02~06까지는 <code>main.c</code> 안에서 레지스터를 직접 조작했다면, 이 챕터부터는 GPIO 초기화/제어 코드를 <code>gpio.c</code>/<code>gpio.h</code>로 <strong>모듈화</strong>한다. 이후 모든 챕터가 이 패턴(초기화함수 + 제어함수를 별도 파일로 분리)을 따른다.</p>
</blockquote>
<h2>1. 이론</h2>
<h3>1.1 이번에 새로 쓰는 GPIO 레지스터</h3>

레지스터 | 역할
-- | --
GPIOx_MODER | 핀 모드 설정 (00=Input, 01=Output, 10=AF, 11=Analog)
GPIOx_PUPDR | 내부 pull-up/pull-down 설정 (00=없음, 01=pull-up, 10=pull-down)
GPIOx_IDR | 입력 데이터 읽기 (read-only)
GPIOx_ODR | 출력 데이터 (Ch02~06에서 사용)
GPIOx_BSRR | Bit Set/Reset Register — 출력을 원자적으로 set/reset


<p><code>button_init()</code>에서 <code>PUPDR</code>을 굳이 pull-up으로 설정하지 않고 <code>00</code>(No pull)로 두는 이유가 이것 — 이 보드의 B1은 눌렀을 때 3.3V, 안 눌렀을 때 GND로 보드 자체 회로가 확실하게 끌어준다.</p>
<h2>2. 코드</h2>
<pre><code class="language-c">#include "gpio.h"

int main(void)
{
    bool btn_state;

    led_init();
    button_init();

    while (1)
    {
        btn_state = get_btn_state();

        if (btn_state) { led_on(); }
        else            { led_off(); }
    }
}
</code></pre>
<p><code>gpio.c</code>의 핵심부분(led_init/led_on/led_off/button_init/get_btn_state)은 00번 primer의 "비트 조작 관용구"를 그대로 쓴다 — <code>led_on()</code>은 <code>GPIOB-&gt;BSRR = (1UL&lt;&lt;0)</code>, <code>led_off()</code>는 <code>GPIOB-&gt;BSRR = (1UL&lt;&lt;16)</code>.</p>
<h2>3. 코드 설명</h2>
<h3>3.1 왜 코드를 모듈로 분리했는가</h3>
<p>지금까지는 <code>main.c</code> 하나에 모든 레지스터 조작이 몰려있었다. 챕터가 늘어날수록 이런 구조는 유지보수가 안 된다. <code>gpio.c/gpio.h</code>로 "GPIO 관련 기능"을 따로 묶으면 <code>main.c</code>는 "무엇을 할지"만 담고, "어떻게"는 <code>gpio.c</code>가 담당하는 구조가 된다 — 이후 모든 챕터(<code>iwdg.c</code>, <code>dma.c</code>, <code>standby_mode.c</code> 등)가 이 패턴을 따른다.</p>
<h3>3.2 <code>bool</code> 타입 사용</h3>
<p><code>get_btn_state()</code>가 <code>bool</code>을 리턴하는데, C에는 원래 불리언 타입이 없어서 <code>&lt;stdbool.h&gt;</code>를 포함해야 쓸 수 있다(이 헤더가 <code>true</code>/<code>false</code>를 <code>1</code>/<code>0</code>으로 정의해준다). 단순히 <code>uint32_t</code>로 0/1을 리턴해도 되지만, <code>bool</code>이 "이 값은 참/거짓뿐"이라는 의도를 더 명확히 드러낸다.</p>
<h2>4. 실습 결과</h2>
<p>검증 결과 (<code>arm-none-eabi-size</code>): text=800, data=0, bss=2560.</p>
<h2>5. STM32CubeIDE에서 흔한 실수 (실제로 겪은 것들)</h2>
<ol>
<li><strong>폴더 복사 시 중첩</strong>: <code>chip_headers</code> 폴더를 이미 있는 <code>chip_headers</code> "안"에 붙여넣으면 경로가 한 단계 더 깊어지면서 헤더를 못 찾는다 — 반드시 프로젝트 루트에 붙여넣을 것</li>
<li><strong>Preprocessor Defined symbols 누락</strong>: <code>STM32F439xx</code> define이 새 프로젝트에 안 따라오면 <code>stm32f4xx.h</code>가 <code>#error</code>를 낸다</li>
<li><strong><code>main.c</code>를 실제로 안 바꿈</strong>: 프로젝트만 복사하고 <code>main.c</code> 내용 교체를 깜박하면, 빌드는 성공하지만 이전 챕터 동작이 그대로 나온다 — "빌드 성공 = 새 코드 반영"이 아니니 주의</li>
<li><strong>Debug가 옛 바이너리를 실행</strong>: launch configuration이 이전 프로젝트로 남아있으면 다른 프로젝트가 실행될 수 있다 — Debug 드롭다운에서 현재 프로젝트 확인</li>
</ol>
<h2>6. 시험 대비 핵심 정리</h2>
<ul>
<li><strong>Q. <code>ODR</code> 대신 <code>BSRR</code>을 쓰는 이유는?</strong> → 읽기 없이 쓰기만 하므로 인터럽트에 끼어들어도 다른 비트를 손상시키지 않는 원자적 쓰기가 가능</li>
<li><strong>Q. <code>BSRR</code>의 상위/하위 16비트는 각각?</strong> → 하위[15:0]=Set, 상위[31:16]=Reset</li>
<li><strong>Q. 이 보드의 B1이 내부 pull을 안 쓰는 이유는?</strong> → Nucleo-144 보드 자체 외부회로가 눌렀을/안눌렀을 3.3V/GND로 확실히 고정해줌</li>
</ul>
<hr>
<p><strong>네비게이션</strong>: 이전: [[Bare-metal-C-Ch06-CMSIS|Ch06. CMSIS]] · [[Bare‐metal-C-Programming|전체 목차]] · 다음: [[Bare-metal-C-Ch08-SysTick|Ch08. SysTick]]</p></body></html><!--EndFragment-->
</body>
</html>