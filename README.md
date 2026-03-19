# 🧩 Sudoku Auto-Solver & Visualizer with Mega Fireworks

A web-based interactive Sudoku game built entirely with Vanilla JavaScript and HTML5 Canvas. This project goes beyond a simple puzzle game by featuring a visual step-by-step beginner tutorial and an entertaining "Auto-Solver" that attempts to solve the board using a visual brute-force method, rewarding correct guesses with a spectacular custom particle physics system.

## ✨ Key Features

* **🎲 Dynamic Puzzle Generation:** Generates a valid, completely new Sudoku board on every game start using a seed-shuffling algorithm.
* **🎮 Interactive Gameplay & Real-time Validation:** Click on cells and use your keyboard (1-9) to input numbers. Instantly validates input (Mint for correct, Red for incorrect).
* **📖 Beginner Simulator:** A step-by-step visual tutorial that demonstrates how to solve a cell by scanning rows and columns to find the unique missing number.
* **⏳ Visual Auto-Solver:** An entertaining brute-force solver that automatically plugs in random numbers every second. It prioritizes empty cells first, then loops through incorrect cells until the puzzle is solved.
* **🎇 Custom Physics Particle System (Slow-Motion Fireworks):** * **Crosshair Explosion:** When the auto-solver guesses a correct number, it triggers a glowing, slow-motion fireworks explosion across the entire row and column.
    * **Friction & Low Gravity:** Features a custom-built physics engine with air resistance (friction) and low gravity for elegant, floating particle effects.
    * **Finale Celebration:** A 3-second continuous massive fireworks show upon completing the puzzle.
* **📱 Fully Responsive Canvas:** Utilizes `window.devicePixelRatio` to ensure sharp rendering on high-DPI displays and seamlessly resizes to fit mobile and desktop screens.

## 🛠 Tech Stack

* **HTML5 Canvas API:** Used for all rendering (grid, numbers, highlights, and particle effects).
* **Vanilla JavaScript (ES6+):** Game logic, asynchronous animations (`async/await`), and custom physics engine.
* **CSS3 (CSS Variables & Flexbox):** Sleek, modern Dark Mode UI design.

## 🚀 How to Run

No build tools or external libraries are required. Simply download the `index.html` file and open it in any modern web browser.

# 🧩 스도쿠 자동 풀이기 & 시각화 도구 (feat. 메가 폭죽)

순수 자바스크립트(Vanilla JS)와 HTML5 Canvas만을 사용하여 제작된 웹 기반 인터랙티브 스도쿠 게임입니다. 단순한 퍼즐 풀이를 넘어, 스도쿠의 규칙을 시각적으로 알려주는 초보자용 튜토리얼과 무작위 대입 방식을 보여주는 자동 풀이 기능을 제공합니다. 특히 정답을 맞혔을 때 터지는 화려한 커스텀 물리 엔진 기반의 폭죽 이펙트가 이 프로젝트의 핵심입니다.

## ✨ 주요 기능

* **🎲 동적 퍼즐 생성:** 기본 정답 시드(Seed)를 바탕으로 숫자와 블록을 섞어 매 게임마다 유효하고 새로운 스도쿠 보드를 무작위로 생성합니다.
* **🎮 실시간 검증 플레이:** 키보드(1~9)를 이용해 숫자를 입력할 수 있으며, 정답 여부에 따라 실시간으로 색상(정답: 민트, 오답: 빨강)이 변해 직관적인 플레이가 가능합니다.
* **📖 초보자 설명서 (시뮬레이터):** 빈칸에 들어갈 숫자를 찾기 위해 가로줄(행)과 세로줄(열)의 중복을 확인하는 논리적 과정을 시각적 애니메이션으로 설명합니다.
* **⏳ 무작위 대입 자동 풀이기:** 1초마다 무작위 칸에 무작위 숫자를 대입하는 시각적 자동 풀이 기능입니다. 빈칸을 먼저 채운 후 오답을 무한 수정하며 정답을 찾아가는 과정을 재미있게 관전할 수 있습니다.
* **🎇 커스텀 물리 엔진 기반 폭죽 이펙트:**
    * **십자가 연쇄 폭발:** 자동 풀이 중 정답을 적중시키면, 해당 칸을 중심으로 가로/세로 전체에 화려한 발광(Glow) 폭죽이 터집니다.
    * **슬로우 모션 물리 엔진:** 공기 저항(마찰력)과 낮은 중력을 적용하여, 폭죽이 순식간에 사라지지 않고 우아하게 공중에 머무는 시각적 '손맛'을 구현했습니다.
    * **피날레 축제:** 퍼즐이 모두 완성되면 3초간 화면 전체에서 거대한 폭죽이 터집니다.
* **📱 반응형 캔버스:** `window.devicePixelRatio`를 활용하여 모바일 및 고해상도(Retina) 디스플레이에서도 선명한 화질을 유지하며, 화면 크기에 맞춰 자동으로 크기가 조절됩니다.

## 🛠 기술 스택

* **HTML5 Canvas API:** 격자, 숫자, 하이라이트 및 파티클 애니메이션 렌더링.
* **Vanilla JavaScript (ES6+):** 스도쿠 생성 알고리즘, 비동기(`async/await`) 애니메이션 제어, 입자 물리 엔진 구현.
* **CSS3:** 다크 모드 기반의 모던 UI 및 Flexbox 레이아웃.

## 🚀 실행 방법

별도의 라이브러리나 빌드 도구가 필요하지 않습니다. 제공되는 `html` 파일을 다운로드하여 최신 웹 브라우저에서 더블 클릭하여 열기만 하면 즉시 실행됩니다.