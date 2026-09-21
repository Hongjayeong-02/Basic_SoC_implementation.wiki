<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Ch03. 빌드 과정과 GNU ARM Toolchain</h1><blockquote><p><strong>목표</strong><br>STM32CubeIDE의 <code inline="">Build</code> 버튼 뒤에서 실제로 일어나는 과정을<br><strong>전처리 → 컴파일 → 어셈블 → 링킹 → 이미지 생성</strong> 순서로 직접 이해한다.</p></blockquote><blockquote><p><strong>현재 자료 기준 안내</strong><br>Notion에는 Ch03을 <code inline="">build.sh</code>로 단계별 실행한 학습 기록이 정리되어 있다.<br>다만 현재 첨부한 <code inline="">bare-metal 실습코드.zip</code>에는 별도의 <code inline="">Ch03</code> 폴더나 <code inline="">build.sh</code> 파일은 포함되어 있지 않다.<br>따라서 이 페이지의 명령어와 결과는 <strong>Notion 학습 기록을 기준</strong>으로 정리하고, 실습 소스는 Ch02의 실제 <code inline="">main.c</code>를 사용한다.</p></blockquote><hr><h2>1. 왜 Build 과정을 나눠서 봐야 하는가</h2><p>IDE에서 <code inline="">Build</code> 버튼을 누르면 한 번에 끝나는 것처럼 보이지만, 실제 내부 과정은 여러 단계로 나뉜다.</p><pre><code class="language-text">main.c
  │
  ├─ 1. Preprocessing
  ▼
main.i
  │
  ├─ 2. Compilation
  ▼
main.s
  │
  ├─ 3. Assembly
  ▼
main.o
  │
  ├─ 4. Linking
  ▼
firmware.elf
  │
  ├─ 5. Image conversion
  ▼
firmware.hex / firmware.bin
</code></pre><p>이 흐름을 알면 다음과 같은 오류가 어느 단계의 문제인지 구분하기 쉬워진다.</p><ul><li><p><code inline="">#define</code>, <code inline="">#include</code> 관련 문제 → 전처리 단계</p></li><li><p>C 문법/타입 오류 → 컴파일 단계</p></li><li><p>어셈블리 문법 오류 → 어셈블 단계</p></li><li><p><code inline="">undefined reference</code> → 링킹 단계</p></li><li><p><code inline="">region ... overflowed</code> → 메모리 배치/링커스크립트 문제</p></li></ul><hr><h2>2. 단계별 정리</h2>
단계 | 입력 | 출력 | 대표 명령 | 역할
-- | -- | -- | -- | --
Preprocessing | .c | .i | gcc -E | #include, #define 전개
Compilation | .i | .s | gcc -S | C → ARM Assembly
Assembly | .s | .o | gcc -c | Assembly → Object code
Linking | .o | .elf | gcc -T linker.ld | Object 파일 결합 + 주소 배치
Image conversion | .elf | .hex, .bin | objcopy | Flash에 쓸 이미지 추출

<h3>한 줄 요약</h3><blockquote><p><strong>IDE의 Build 버튼은 하나의 마법 버튼이 아니라 GNU Toolchain의 여러 단계를 연속으로 실행한 결과다.</strong></p></blockquote><hr><h2>14. 이 챕터에서 배운 점</h2><ul><li><p>Build 과정이 단계별로 어떤 파일을 만드는지 이해했다.</p></li><li><p>C 코드가 Assembly와 machine code로 변환되는 흐름을 확인했다.</p></li><li><p><code inline="">.o</code>, <code inline="">.elf</code>, <code inline="">.hex</code>의 역할 차이를 구분했다.</p></li><li><p>Linker가 단순 파일 결합이 아니라 <strong>실제 메모리 주소 배치</strong>까지 담당한다는 것을 확인했다.</p></li><li><p>다음 Ch04에서 Linker Script와 Startup code를 직접 작성하기 위한 기반을 만들었다.</p></li></ul></body></html><!--EndFragment-->
</body>
</html>