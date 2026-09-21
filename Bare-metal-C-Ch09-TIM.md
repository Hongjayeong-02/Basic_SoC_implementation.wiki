<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Ch09. 범용 타이머 (TIM)</h1>
<blockquote>
<p>([[Bare-metal-C-00-필수개념|00 참고]]) Ch08의 SysTick은 Cortex-M 코어 공통 기능이지만, TIM은 <strong>STM32 전용 벤더 주변장치</strong>다. 여러 개(TIM2~5, TIM9~11)를 독립적으로 쓸 수 있고, PWM/입력캡처/출력비교/인코더 등 SysTick에 없는 기능도 있다. 이 챕터에서는 TIM2를 이용해 1Hz(1초) 타임아웃을 만든다.</p>
</blockquote>
<h2>1. 이론</h2>
<h3>1.1 STM32F439의 타이머 분류</h3>

종류 | 예시 | 카운터 크기
-- | -- | --
범용 타이머 | TIM2~5, TIM9~11 | TIM2/TIM5=32비트, 나머지=16비트
고급 타이머 | TIM1, TIM8 | 16비트, 상보출력/데드타임/브레이크입력 등 추가


<h2>4. 실습 결과</h2>
<p>검증 결과 (<code>arm-none-eabi-size</code>): text=764, data=0, bss=2560, 경고 없음.</p>
<h2>5. 시험 대비 핵심 정리</h2>
<ul>
<li><strong>Q. UEV 주파수 공식은?</strong> → 타이머클럭 / ((PSC+1) × (ARR+1))</li>
<li><strong>Q. PSC/ARR을 "설정값+1"로 계산하는 이유는?</strong> → 카운터가 0부터 세기 시작하기 때문</li>
<li><strong>Q. SysTick과 TIM 중 "COUNTFLAG/UIF"가 자동으로 지워지는 건?</strong> → SysTick의 COUNTFLAG만 읽기만 해도 자동 clear, TIM의 UIF는 수동으로 직접 클리어해야 함</li>
<li><strong>Q. 이 챕터에서 1초를 만드는 PSC/ARR 값은?</strong> → PSC=1599, ARR=9999 (16MHz→10kHz→1Hz)</li>
</ul>
<hr>
<p><strong>네비게이션</strong>: 이전: [[Bare-metal-C-Ch08-SysTick|Ch08. SysTick]] · [[Bare‐metal-C-Programming|전체 목차]] · 다음: [[Bare-metal-C-Ch10-UART|Ch10. UART]]</p></body></html><!--EndFragment-->
</body>
</html>