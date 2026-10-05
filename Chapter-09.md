<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>09. General-Purpose Timer (TIM2)</span></h1><h2><span>Goal</span></h2><p><span>STM32F439ZI의 </span><strong><span>TIM2 General-Purpose Timer</span></strong><span>를 이용해 </span><strong><span>1초 주기(1 Hz)</span></strong><span> 를 만들고, 1초마다 LD1(PB0)을 toggle한다.</span></p><p><span>이번 장의 핵심 흐름:</span></p><pre><code><span>16 MHz Timer Clock
        ↓
PSC = 1599
        ↓
10 kHz
        ↓
ARR = 9999
        ↓
1 Hz Update Event
        ↓
UIF = 1
        ↓
LED Toggle</span></code></pre><p><span>사용 register:</span></p><pre><code><span>RCC-&gt;APB1ENR
TIM2-&gt;PSC
TIM2-&gt;ARR
TIM2-&gt;CNT
TIM2-&gt;CR1
TIM2-&gt;SR</span></code></pre><div><hr></div><h1><span>1. TIM2 핵심</span></h1><p><span>Ch08의 SysTick은 Cortex-M core 내부 timer였다.</span></p><p><span>TIM2는 STM32가 제공하는 </span><strong><span>peripheral timer</span></strong><span>다.</span></p><pre><code><span>SysTick
→ Cortex-M Core

TIM2
→ STM32 Peripheral</span></code></pre><p><span>TIM2의 주요 register:</span></p>
Register | 역할
-- | --
PSC | 입력 clock 분주
ARR | Counter 최대값
CNT | 현재 counter value
CR1 | Timer control
SR | Status flag

<p><span>가장 중요한 차이:</span></p><pre><code><span>SysTick
COUNTFLAG

vs

TIM2
UIF</span></code></pre><p><span>이다.</span></p><div><hr></div><h1><span>15. Why TIM2?</span></h1><p><span>SysTick은 단순 timing을 만들기에는 편하지만 general-purpose timer는 이후 더 다양한 hardware 기능으로 확장할 수 있다.</span></p><pre><code><span>TIM
├── Periodic Timing
├── PWM
├── Output Compare
├── Input Capture
└── Event Generation</span></code></pre><p><span>따라서 이번 1Hz 실습은 이후 Timer peripheral 활용의 가장 기본적인 단계다.</span></p><div><hr></div><h1><span>16. Build Result</span></h1><p><span>기존 실습 결과:</span></p><pre><code><span>text = 764 bytes
data = 0 bytes
bss  = 2560 bytes</span></code></pre><p><span>Warning 없이 build 완료.</span></p><div><hr></div><h1><span>17. Verification</span></h1><h2><span>1. Build</span></h2><pre><code><span>make clean
make</span></code></pre><p><span>Expected:</span></p><pre><code><span>Build PASS

text = 764
data = 0
bss  = 2560</span></code></pre><div><hr></div><h2><span>2. Check PSC</span></h2><p><span>Debugger:</span></p><pre><code><span>TIM2-&gt;PSC</span></code></pre><p><span>Expected:</span></p><pre><code><span>1599</span></code></pre><p><span>계산:</span></p><pre><code><span>16 MHz / 1600
=
10 kHz</span></code></pre><div><hr></div><h2><span>3. Check ARR</span></h2><p><span>Debugger:</span></p><pre><code><span>TIM2-&gt;ARR</span></code></pre><p><span>Expected:</span></p><pre><code><span>9999</span></code></pre><p><span>계산:</span></p><pre><code><span>10 kHz / 10000
=
1 Hz</span></code></pre><div><hr></div><h2><span>4. Check CNT</span></h2><p><span>Watch:</span></p><pre><code><span>TIM2-&gt;CNT</span></code></pre><p><span>실행 중 값이 증가하는 것을 확인한다.</span></p><pre><code><span>0
→
1
→
2
→
...</span></code></pre><div><hr></div><h2><span>5. Check UIF</span></h2><p><span>Breakpoint를 다음 줄에 걸 수 있다.</span></p><pre><code><span>TIM2-&gt;SR &amp;= ~SR_UIF;</span></code></pre><p><span>1초가 지나 breakpoint에 도달하면:</span></p><pre><code><span>TIM2-&gt;SR bit0
=
1</span></code></pre><p><span>인지 확인한다.</span></p><p><span>그다음 clear 이후:</span></p><pre><code><span>UIF
=
0</span></code></pre><p><span>으로 돌아가는지 확인한다.</span></p><div><hr></div><h2><span>6. Board</span></h2><p><span>Expected:</span></p><pre><code><span>LD1 Toggle
every 1 second</span></code></pre><p><span>즉:</span></p><pre><code><span>LED ON  → 약 1초
LED OFF → 약 1초</span></code></pre><p><span>이므로 완전한 ON/OFF cycle은 약:</span></p><pre><code><span>2 seconds</span></code></pre><p><span>이다.</span></p><div><hr></div><h1><span>18. Recommended Debug Evidence</span></h1><p><span>이 장에서는 board 사진보다 debugger에서 timer register가 실제 계산값과 일치하는 것을 보여주는 것이 중요하다.</span></p><pre><code><span>PSC = 1599
ARR = 9999
CNT = increasing
UIF = 0 → 1</span></code></pre><p><span>이 네 가지를 한 화면에서 확인하면 좋다.</span></p><div><hr></div><h1><span>19. Screenshots to Add</span></h1><pre><code><span>images/ch09_build.png
images/ch09_psc_arr.png
images/ch09_cnt.png
images/ch09_uif.png
images/ch09_led.gif</span></code></pre><p><span>가장 중요한 증거:</span></p><pre><code><span>PSC / ARR Register
+
CNT Counting
+
UIF Assert
+
1-second LED Toggle</span></code></pre><div><hr></div><h1><span>20. Key Points</span></h1><pre><code><span>16 MHz
   ↓
PSC + 1 = 1600
   ↓
10 kHz
   ↓
ARR + 1 = 10000
   ↓
1 Hz
   ↓
Update Event
   ↓
UIF</span></code></pre><ul><li><p><span>TIM2는 STM32의 General-Purpose Timer다.</span></p></li><li><p><span>TIM2를 사용하기 전에 APB1 clock을 enable한다.</span></p></li><li><p><code><span>PSC</span></code><span>는 timer input clock을 분주한다.</span></p></li><li><p><code><span>ARR</span></code><span>은 timer period를 결정한다.</span></p></li><li><p><code><span>CNT</span></code><span>는 현재 counter value를 나타낸다.</span></p></li><li><p><span>Update Event 주파수는 </span><code><span>f_timer / ((PSC+1) × (ARR+1))</span></code><span>이다.</span></p></li><li><p><span>16MHz에서 </span><code><span>PSC=1599</span></code><span>, </span><code><span>ARR=9999</span></code><span>로 1Hz를 만든다.</span></p></li><li><p><code><span>CR1.CEN</span></code><span>을 set하면 counter가 동작한다.</span></p></li><li><p><span>Update Event가 발생하면 </span><code><span>SR.UIF</span></code><span>를 확인할 수 있다.</span></p></li><li><p><span>이번 실습은 UIF polling 방식이다.</span></p></li><li><p><span>이벤트 처리 후 UIF를 clear하고 다음 주기를 기다린다.</span></p></li></ul></body></html><!--EndFragment-->
</body>
</html>