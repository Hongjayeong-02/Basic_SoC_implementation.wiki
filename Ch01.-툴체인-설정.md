<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Ch01. 툴체인 설정</h1>
<blockquote>
<p>([[Bare-metal-C-00-필수개념|00 참고]]) 이 챕터는 코드가 아니라 <strong>어떤 도구로 어떻게 빌드/플래시하는지</strong>를 정리한다. 원서는 Windows + STM32CubeIDE를 쓰지만, 이 저장소는 <strong>Linux CLI</strong>로 진행한다.</p>
</blockquote>
<h2>1. 이론</h2>
<h3>1.1 CubeIDE vs 이 저장소의 차이</h3>
<p>STM32CubeIDE는 에디터+컴파일러+디버거+플래시툴이 하나의 GUI로 묶인 통합 환경이다. 이 저장소는 같은 일을 <strong>여러 개별 CLI 도구를 직접 조합</strong>해서 한다 — 뒤에서 GUI가 대신 누르던 버튼들이 실제로 무슨 명령어를 실행하는지 눈으로 볼 수 있다는 장점이 있다.</p>
<h3>1.2 도구별 역할</h3>

도구 | 역할 | 이 저장소에서의 위치
-- | -- | --
arm-none-eabi-gcc | 크로스 컴파일러. x86 PC에서 ARM Cortex-M용 기계어를 생산 | 모든 챕터의 .c를 .o로, 최종적으로 .elf로
GNU Make | 빌드 자동화 도구 | Ch05에서 직접 공용 Makefile 템플릿 작성
OpenOCD | ST-LINK를 통해 보드에 펌웨어를 굽고 디버깅하는 도구 | make flash 타겟이 내부적으로 호출
gdb-multiarch | 소스 레벨 디버깅 | 선택 사항
picocom/minicom | UART 시리얼 터미널 | Ch10 이후 UART 출력 확인용


<h3>1.3 왜 "arm-none-eabi"라는 이름인가</h3>
<p>크로스 컴파일러 이름은 관례적으로 <code>&lt;아키텍처&gt;-&lt;벤더&gt;-&lt;OS&gt;-&lt;ABI&gt;</code> 형식을 따른다: <code>arm</code>(ARM 아키텍처) - <code>none</code>(특정 벤더 없음) - <code>eabi</code>(Embedded Application Binary Interface, OS가 없는 베어메탈용 ABI). 즉 이름 자체가 "OS 없는 ARM 임베디드용 컴파일러"라는 뜻이다.</p>
<h3>1.4 보드: NUCLEO-F439ZI</h3>
<ul>
<li>MCU: STM32F439ZIT6 (Cortex-M4F, 180MHz, Flash 2MB, SRAM 128KB+CCM 64KB)</li>
<li>폼팩터: Nucleo-144 (원서의 NUCLEO-F411은 Nucleo-64) — 이 폼팩터 차이가 이후 챕터들의 LED/버튼 핀맵 차이의 근본 원인이다</li>
<li>온보드 ST-LINK/V2-1 내장 — 별도 프로그래머 없이 USB 한 개로 플래시+UART(VCP)가 모두 해결된다</li>
</ul>
<h2>2. 빌드/플래시 흐름</h2>
<pre><code class="language-bash"># 1) 크로스 컴파일러로 빌드 (챕터 폴더에서)
make

# 2) 보드가 연결된 로컬 PC에서 OpenOCD로 플래시
openocd -f interface/stlink.cfg -f target/stm32f4x.cfg \
    -c "program chNN.elf verify reset exit"
</code></pre>
<p>각 챕터 Makefile의 <code>make flash</code> 타겟이 2번 명령을 감싸둔 것이다.</p>
<h2>3. 이 저장소(클라우드 세션)의 근본적 제약</h2>
<p>이 저장소는 실제 하드웨어가 없는 <strong>클라우드 샌드박스</strong>에서 작성됐다. 그래서:</p>
<ul>
<li><strong>할 수 있는 것</strong>: <code>arm-none-eabi-gcc</code>로 Ch02부터 모든 챕터를 끝까지 컴파일·링크해서 코드 자체(레지스터 주소, 비트 연산, 링커스크립트 심볼 배치 등)의 정확성 검증</li>
<li><strong>할 수 없는 것</strong>: <code>make flash</code>, 실제 UART 출력 확인, 오실로스코프로 신호 확인 같은 "실물 검증"</li>
</ul>
<p>그래서 이 저장소의 워크플로우는 두 갈래로 나뉜다: ① 클라우드에서 <code>make</code>로 빌드까지 검증 → ② 사용자가 로컬 STM32CubeIDE 프로젝트에 같은 코드를 반영해서 실제 보드로 실기 검증. 각 챕터 README/노션 페이지에 이 두 단계 중 어디까지 확인됐는지가 표시된다.</p>
<h2>4. 참고 문서</h2>
<ul>
<li>RM0090 Reference manual (STM32F42x/43x) — 레지스터 주소/비트의 원본 출처</li>
<li>UM1974 — NUCLEO-144 User manual — 보드 핀맵/회로도</li>
<li>STM32F439ZI Datasheet</li>
</ul>
<h2>5. 핵심 정리</h2>
<ul>
<li><strong>Q. <code>arm-none-eabi-gcc</code>의 <code>eabi</code>는 무슨 뜻?</strong> → Embedded Application Binary Interface, OS 없는 베어메탈용 ABI</li>
<li><strong>Q. 이 저장소가 CubeIDE와 근본적으로 다른 점은?</strong> → 같은 빌드 과정을 GUI 뒤에 숨기지 않고 CLI 도구(gcc/make/openocd)를 직접 조합해서 수행</li>
<li><strong>Q. 클라우드 샌드박스에서 검증 못 하는 건?</strong> → 실제 보드 플래시(<code>make flash</code>)와 실물 동작 확인. 컴파일/링크까지만 가능</li>
<li><strong>Q. 온보드 ST-LINK가 하는 일은?</strong> → 별도 프로그래머 없이 USB로 플래시 + 가상 COM 포트(VCP)로 UART까지 제공</li>
</ul>
<hr>
<p><strong>네비게이션</strong>: 이전: [[Bare-metal-C-00-필수개념|00. 필수 개념]] · [[Bare‐metal-C-Programming|전체 목차]] · 다음: [[Bare-metal-C-Ch02-레지스터-직접정의|Ch02. 레지스터 직접 정의]]</p></body></html><!--EndFragment-->
</body>
</html>