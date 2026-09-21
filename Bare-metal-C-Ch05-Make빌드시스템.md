<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Ch05. Make 빌드 시스템</h1>
<blockquote>
<p>([[Bare-metal-C-00-필수개념|00 참고]]) Ch03에서 손으로 쳤던 <code>arm-none-eabi-gcc ... -c ...</code> 명령들을 Makefile로 자동화한다. 이 챕터에서 만든 <code>common/mk/common.mk</code>가 이후 모든 챕터의 공용 빌드 템플릿이 된다.</p>
</blockquote>
<h2>1. 이론</h2>
<h3>1.1 Make 기초</h3>
<ul>
<li><strong>변수</strong>: <code>CC := arm-none-eabi-gcc</code> 처럼 <code>:=</code>(즉시 확장) 사용</li>
<li><strong>패턴 규칙</strong>: <code>%.o: %.c</code> 하나로 모든 <code>.c</code> 파일의 컴파일 규칙을 커버</li>
<li><strong>자동 변수</strong>: <code>$@</code>(타겟), <code>$&lt;</code>(첫 의존파일), <code>$^</code>(전체 의존파일)</li>
<li><strong><code>include</code></strong>: 챕터 Makefile은 3줄만 쓰고 나머지는 <code>common.mk</code>에 위임</li>
</ul>
<h3>1.2 왜 Makefile이 필요한가</h3>
<p>Ch03의 <code>arm-none-eabi-gcc -E ...</code>, <code>-S ...</code>, <code>-c ...</code> 명령을 매번 손으로 치는 건 비현실적이다. Make는 "이 파일이 저 파일보다 새로워지면 이 규칙을 실행해라"는 <strong>의존성 그래프</strong>를 자동으로 관리해서, 바뀌지 않은 파일은 재컴파일하지 않고 바뀐 파일만 다시 빌드해서 빌드 속도도 빨라진다.</p>
<h2>2. 코드 (common.mk 핵심 구조)</h2>
<pre><code class="language-makefile"># common/mk/common.mk (요약)
CC      := arm-none-eabi-gcc
OBJCOPY := arm-none-eabi-objcopy
SIZE    := arm-none-eabi-size

CFLAGS  := -mcpu=cortex-m4 -mthumb -O0 -g3 -Wall
ifeq ($(USE_CMSIS),1)
  CFLAGS += -mfloat-abi=hard -mfpu=fpv4-sp-d16 -I$(CMSIS_INC) -DSTM32F439xx
endif

%.o: %.c
	$(CC) $(CFLAGS) -c $&lt; -o $@

$(TARGET).elf: $(OBJS)
	$(CC) $(CFLAGS) -T$(LDSCRIPT) $^ -o $@
	$(SIZE) $@

$(TARGET).hex: $(TARGET).elf
	$(OBJCOPY) -O ihex $&lt; $@
</code></pre>
<p>각 챕터의 <code>Makefile</code>은 이것만 쓴다:</p>
<pre><code class="language-makefile">TARGET    := ch06_demo
CH_SRCS   := Src/main.c
USE_CMSIS := 1        # CMSIS/디바이스헤더 필요하면 1, 아니면 0

include ../common/mk/common.mk
</code></pre>
<h2>3. 코드 설명</h2>
<h3>3.1 패턴 규칙이 무슨 일을 하는가</h3>
<p><code>%.o: %.c</code>는 "이름이 같고 확장자만 <code>.c</code>에서 <code>.o</code>로 바뀐 파일 생성 규칙"을 <strong>파일 개수와 상관없이 하나로</strong> 정의한다. <code>Src/main.c</code>, <code>Src/gpio.c</code> 등 여러 파일이 있어도 이 규칙 하나가 각각에 적용된다.</p>
<h3>3.2 <code>USE_CMSIS=1</code>이 바꾸는 것</h3>
<p>Ch06부터 <code>USE_CMSIS := 1</code>로 켜면 자동으로 <code>-mfloat-abi=hard -mfpu=fpv4-sp-d16</code>로 전환되고, CMSIS include 경로와 <code>system_stm32f4xx.c</code>가 빌드에 추가된다 — 챕터마다 "CMSIS를 쓰느냐 마느냐"만 지정하면 나머지는 공통 로직이 알아서 처리해준다.</p>
<h3>3.3 <code>DEBUG</code> 사용자 정의 변수</h3>
<pre><code class="language-bash">make            # 기본값 DEBUG=1 : -O0 -g3 (디버그용, 심볼 풍부)
make DEBUG=0    # 최적화 빌드 : -O2
</code></pre>
<h2>4. 실습 결과</h2>

빌드 | .text | .data | .bss
-- | -- | -- | --
make (DEBUG=1, 기본) | 704 | 4 | 2564
make DEBUG=0 | 668 | 4 | 2564


<p><code>-O2</code> 최적화로 코드 크기가 36바이트 줄어드는 것을 직접 확인했다 — 같은 소스라도 최적화 수준에 따라 결과물이 달라진다는 좋은 예.</p>
<h2>5. 알려진 단순화</h2>
<p><code>common/startup/startup_stm32f439zi.s</code>의 <code>.o</code> 산출물이 <code>common/startup/</code> 안에 생기는데, 여러 챕터를 동시에 병렬 빌드(<code>make -j</code>)하면 이 파일을 두 빌드가 동시에 쓸 수 있다. 학습용 저장소라 문제될 정도는 아니지만, 실무라면 챕터별 <code>build/</code> 하위 디렉토리로 목적파일을 분리하는 게 맞다.</p>
<h2>6. 시험 대비 핵심 정리</h2>
<ul>
<li><strong>Q. <code>%.o: %.c</code>는 무슨 규칙?</strong> → 패턴 규칙. 모든 <code>.c</code> 파일을 같은 이름의 <code>.o</code>로 컴파일하는 규칙을 하나로 커버</li>
<li><strong>Q. <code>$@</code>, <code>$&lt;</code>, <code>$^</code>는 각각?</strong> → <code>$@</code>=타겟 이름, <code>$&lt;</code>=첫 번째 의존파일, <code>$^</code>=전체 의존파일 목록</li>
<li><strong>Q. Make가 손 명령보다 나은 이유는?</strong> → 의존성 그래프로 바뀌지 않은 파일을 자동으로 건너뛰어 빌드 속도 향상, 재현성 확보</li>
<li><strong>Q. <code>USE_CMSIS=1</code>이 바꾸는 것 세 가지는?</strong> → FPU 컴파일 옵션, CMSIS include 경로, <code>system_stm32f4xx.c</code> 빌드 포함 여부</li>
</ul>
<hr>
<p><strong>네비게이션</strong>: 이전: [[Bare-metal-C-Ch04-링커스크립트와-스타트업|Ch04. 링커스크립트와 스타트업]] · [[Bare‐metal-C-Programming|전체 목차]] · 다음: [[Bare-metal-C-Ch06-CMSIS|Ch06. CMSIS]]</p></body></html><!--EndFragment-->
</body>
</html>