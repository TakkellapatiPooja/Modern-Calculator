# Modern-Calculator
A sleek and responsive modern calculator built using HTML, CSS, and JavaScript, designed to perform basic arithmetic operations with a clean user interface and smooth interactions. The project focuses on accurate calculations, intuitive design, and efficient JavaScript logic without using external libraries.
code:
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Smart Royal Calculator</title>

<style>
body {
  background: #f3f1f8; /* always light background */
  height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  font-family: Arial, sans-serif;
}

/* LIGHT MODE (default) */
.calculator {
  --calc-bg: #ffffff;
  --digit: #e6d9ff;
  --operator: #b5b5b5;
  --equal: linear-gradient(135deg, #7f00ff, #e100ff);
  --text: #000;

  background: var(--calc-bg);
  width: 330px;
  padding: 20px;
  border-radius: 22px;
  box-shadow: 0 15px 35px rgba(0,0,0,0.25);
  transition: 0.3s;
}

/* DARK MODE (only calculator) */
.calculator.dark {
  --calc-bg: #1e1e1e;
  --digit: #6a5acd;
  --operator: #555;
  --equal: linear-gradient(135deg, #4b0082, #8a2be2);
  --text: #fff;
}

.toggle {
  text-align: right;
  margin-bottom: 8px;
}

.toggle button {
  background: none;
  border: none;
  font-size: 16px;
  cursor: pointer;
  color: var(--text);
}

.display {
  width: 100%;
  height: 60px;
  font-size: 26px;
  text-align: right;
  padding: 10px;
  border-radius: 12px;
  border: none;
  background: #eae7f3;
  color: var(--text);
  margin-bottom: 15px;
}

.calculator.dark .display {
  background: #2a2a2a;
}

.buttons {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 10px;
}

button {
  height: 55px;
  border: none;
  border-radius: 14px;
  font-size: 18px;
  cursor: pointer;
  transition: 0.2s;
}

button:hover {
  transform: scale(1.05);
}

/* Digit buttons */
.digit {
  background: var(--digit);
  color: #000;
}

/* Operator buttons */
.operator {
  background: var(--operator);
  color: #000;
}

/* Equal button */
.equal {
  grid-column: span 4;
  height: 62px;
  font-size: 22px;
  font-weight: bold;
  background: var(--equal);
  color: #fff;
  letter-spacing: 1px;
  box-shadow: 0 6px 15px rgba(127,0,255,0.4);
}
</style>
</head>

<body>

<div class="calculator" id="calculator">
  <div class="toggle">
    <button onclick="toggleMode()">🌙 / ☀️</button>
  </div>

  <input type="text" id="display" class="display" disabled>

  <div class="buttons">
    <button class="operator" onclick="clearDisplay()">C</button>
    <button class="operator" onclick="backspace()">⌫</button>
    <button class="operator" onclick="square()">x²</button>
    <button class="operator" onclick="append('+')">+</button>

    <button class="digit" onclick="append('7')">7</button>
    <button class="digit" onclick="append('8')">8</button>
    <button class="digit" onclick="append('9')">9</button>
    <button class="operator" onclick="append('-')">−</button>

    <button class="digit" onclick="append('4')">4</button>
    <button class="digit" onclick="append('5')">5</button>
    <button class="digit" onclick="append('6')">6</button>
    <button class="operator" onclick="append('*')">×</button>

    <button class="digit" onclick="append('1')">1</button>
    <button class="digit" onclick="append('2')">2</button>
    <button class="digit" onclick="append('3')">3</button>
    <button class="operator" onclick="append('/')">÷</button>

    <button class="digit" onclick="append('0')">0</button>
    <button class="digit" onclick="append('.')">.</button>
    <button class="operator" onclick="sqrt()">√</button>
    <button class="operator" onclick="log()">log</button>

    <button class="equal" onclick="calculate()">=</button>
  </div>
</div>

<script>
let display = document.getElementById("display");
let calculator = document.getElementById("calculator");

/* 🎵 Result sound */
const resultSound = new Audio(
  "https://assets.mixkit.co/sfx/preview/mixkit-achievement-bell-600.mp3"
);

function append(value) {
  display.value += value;
}

function clearDisplay() {
  display.value = "";
}

function backspace() {
  display.value = display.value.slice(0, -1);
}

function calculate() {
  try {
    display.value = eval(display.value);
    resultSound.play();
  } catch {
    display.value = "Error";
  }
}

function square() {
  display.value = Math.pow(display.value, 2);
}

function sqrt() {
  display.value = Math.sqrt(display.value);
}

function log() {
  display.value = Math.log10(display.value);
}

function toggleMode() {
  calculator.classList.toggle("dark");
}
</script>

</body>
</html>
Pictures:
<img width="1527" height="833" alt="image" src="https://github.com/user-attachments/assets/01cc079c-01fe-4e48-b1e2-8699ab2e4f94" />
<img width="1345" height="828" alt="image" src="https://github.com/user-attachments/assets/5eafd307-da1d-432f-8f2d-511f3d38bf34" />
<img width="1392" height="852" alt="image" src="https://github.com/user-attachments/assets/18c71d5b-3a0d-41bf-b47f-4bf8bac64c8d" />


