<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Ch05. Make Build System</h1><blockquote><p><strong>목표</strong><br>Ch03에서 직접 입력했던 <code inline="">arm-none-eabi-gcc</code> 명령을 Makefile로 자동화하고,<br>반복 가능한 build workflow를 만든다.</p></blockquote><blockquote><p><strong>현재 자료 기준 안내</strong><br>Notion에는 이후 모든 챕터가 <code inline="">common/mk/common.mk</code>를 공유하는 구조로 정리되어 있다.<br>그러나 현재 첨부한 <code inline="">bare-metal 실습코드.zip</code>에는 <code inline="">common/mk/common.mk</code>가 포함되어 있지 않고,<br>실제 확인 가능한 Makefile은 <code inline="">Ch04_linker_startup/manual_build/Makefile</code>이다.<br>따라서 아래에서는 <strong>Notion의 설계 개념과 첨부 ZIP의 실제 Makefile을 구분해서</strong> 기록한다.</p></blockquote><hr><h2>1. 왜 Make가 필요한가</h2><p>Ch03에서는 다음과 같은 명령을 직접 실행했다.</p><pre><code class="language-text">gcc -E
gcc -S
gcc -c
gcc -T ...
objcopy
size
</code></pre><p>파일이 늘어나면 매번 모든 명령을 직접 입력하는 것은 비효율적이다.</p><p>Make는:</p><pre><code class="language-text">Target
  ↑
Dependency
  ↑
Source
</code></pre><p>관계를 정의하고 필요한 명령을 자동 실행한다.</p><p>핵심 목적:</p><ul><li><p>Build command 자동화</p></li><li><p>동일 build option 반복 사용</p></li><li><p>변경된 파일 중심 재빌드</p></li><li><p>실수 감소</p></li><li><p>재현 가능한 build 환경 구성</p></li></ul><hr><h1>2. Makefile 기본 구조</h1><p>가장 기본적인 규칙:</p><pre><code class="language-make">target: dependencies
	command
</code></pre><p>예:</p><pre><code class="language-make">main.o: main.c
	arm-none-eabi-gcc -c main.c -o main.o
</code></pre><p>뜻:</p><blockquote><p><code inline="">main.o</code>를 만들기 위해 <code inline="">main.c</code>가 필요하고, 필요할 때 아래 명령을 실행한다.</p></blockquote><hr><h2>3. 변수</h2><pre><code class="language-make">CC := arm-none-eabi-gcc
</code></pre><p>이후:</p><pre><code class="language-make">$(CC)
</code></pre><p>로 사용할 수 있다.</p><p>반복되는 compiler path나 option을 한 곳에서 관리할 수 있다.</p><hr><h2>4. 자동 변수</h2><p>Notion에서 정리한 핵심 자동 변수:</p>
변수 | 의미
-- | --
$@ | 현재 target
$< | 첫 번째 dependency
$^ | 전체 dependency

<p>즉:</p><pre><code class="language-text">.text : 704 → 668
</code></pre><p>으로 36 byte 감소했다고 기록되어 있다.</p><p>이 결과는 Notion의 당시 공용 Makefile 구성에서 측정한 기록이며, 현재 ZIP의 manual Makefile과 정확히 같은 build configuration이라고 단정하지 않는다.</p><hr><h1>14. Make를 쓰는 핵심 이유</h1><p>Ch03:</p><pre><code class="language-text">명령을 직접 하나씩 실행
</code></pre><p>Ch05:</p><pre><code class="language-text">Build rule을 Makefile에 기록
↓
make 한 번으로 재현
</code></pre><p>즉 Makefile은 단순히 명령어를 줄이는 파일이 아니다.</p><pre><code class="language-text">Compiler option
Source list
Linker script
Build dependency
Output naming
Optimization setting
</code></pre><p>을 모두 <strong>build specification</strong>으로 기록한다.</p><hr><h1>15. 프로젝트에서의 역할</h1><p>Notion의 최종 설계 의도:</p><pre><code class="language-text">각 Chapter
    │
    ├─ Source file만 정의
    ├─ TARGET 정의
    └─ CMSIS 사용 여부 정의
          │
          ▼
     common.mk include
          │
          ▼
     공통 build flow
</code></pre><p>이 방식은 chapter 수가 늘어날수록 중복을 크게 줄인다.</p><hr><h1>16. 알려진 단순화</h1><p>Notion에는 공용 startup object를 여러 chapter가 동시에 사용할 때 병렬 build에서 충돌 가능성이 있다고 기록되어 있다.</p><p>학습용 구조에서는 큰 문제가 없지만 더 견고한 구조라면:</p><pre><code class="language-text">Chapter07/build/
Chapter08/build/
Chapter09/build/
...
</code></pre><p>처럼 chapter별 output directory를 따로 두는 편이 안전하다.</p><hr><h1>17. Ch03 → Ch04 → Ch05 연결</h1><pre><code class="language-text">Ch03
GNU ARM 명령을 직접 실행
        │
        ▼
Ch04
Linker Script / Startup File 직접 작성
        │
        ▼
Ch05
그 build 과정을 Makefile로 자동화
</code></pre><p>세 챕터는 따로 떨어진 내용이 아니라 하나의 흐름이다.</p><pre><code class="language-text">Source Code
+
Startup
+
Linker Script
+
Compiler Options
        │
        ▼
      Make
        │
        ▼
       ELF
</code></pre><hr><h1>18. 핵심 정리</h1><h3>Makefile</h3><blockquote><p>Build 과정을 반복 가능하게 기술한 규칙 파일.</p></blockquote><h3>Pattern rule</h3><pre><code class="language-make">%.o: %.c
</code></pre><p>같은 형태의 여러 파일에 공통 build 규칙 적용.</p><h3>자동 변수</h3><pre><code class="language-text">$@ : target
$&lt; : first prerequisite
$^ : all prerequisites
</code></pre><h3>현재 ZIP에서 Optimization 변경</h3><pre><code class="language-bash">make
make OPT=-O2
</code></pre><hr><h2>19. 이 챕터에서 배운 점</h2><ul><li><p>직접 치던 compiler/linker 명령을 Makefile로 자동화했다.</p></li><li><p>compiler option을 변수화해 build configuration을 관리했다.</p></li><li><p><code inline="">$@</code>, <code inline="">$&lt;</code>, <code inline="">$^</code> 자동 변수의 역할을 이해했다.</p></li><li><p><code inline="">-O0</code>과 <code inline="">-O2</code>가 결과 binary size에 영향을 줄 수 있음을 확인했다.</p></li><li><p>Linker Script와 Startup File을 build system 안에 통합하는 방법을 이해했다.</p></li><li><p>이후 peripheral chapter들이 동일한 build 기반을 재사용할 수 있는 구조를 학습했다.</p></li></ul></body></html><!--EndFragment-->
</body>
</html>