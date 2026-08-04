<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Modern Web Calculator</title>
  <style>
    :root {
      --bg-color: #0f172a;
      --card-bg: #1e293b;
      --screen-bg: #0f172a;
      --text-main: #f8fafc;
      --text-muted: #94a3b8;
      --btn-bg: #334155;
      --btn-hover: #475569;
      --btn-op: #3b82f6;
      --btn-op-hover: #2563eb;
      --btn-clear: #ef4444;
      --btn-clear-hover: #dc2626;
      --shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.5);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
    }

    body {
      min-height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      background-color: var(--bg-color);
      padding: 1rem;
    }

    .calculator {
      width: 100%;
      max-width: 360px;
      background-color: var(--card-bg);
      border-radius: 1.5rem;
      padding: 1.5rem;
      box-shadow: var(--shadow);
      border: 1px solid rgba(255, 255, 255, 0.1);
    }

    .display {
      background-color: var(--screen-bg);
      padding: 1.25rem;
      border-radius: 1rem;
      text-align: right;
      margin-bottom: 1.25rem;
      word-wrap: break-word;
      word-break: break-all;
      border: 1px solid rgba(255, 255, 255, 0.05);
    }

    .history {
      font-size: 0.875rem;
      color: var(--text-muted);
      min-height: 1.25rem;
    }

    .current {
      font-size: 2.25rem;
      font-weight: 600;
      color: var(--text-main);
      margin-top: 0.25rem;
    }

    .buttons {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 0.75rem;
    }

    button {
      padding: 1rem;
      font-size: 1.25rem;
      font-weight: 600;
      border: none;
      border-radius: 0.75rem;
      background-color: var(--btn-bg);
      color: var(--text-main);
      cursor: pointer;
      transition: all 0.15s ease-in-out;
      user-select: none;
    }

    button:hover {
      background-color: var(--btn-hover);
      transform: translateY(-1px);
    }

    button:active {
      transform: translateY(1px);
    }

    .btn-op {
      background-color: var(--btn-op);
    }

    .btn-op:hover {
      background-color: var(--btn-op-hover);
    }

    .btn-clear {
      background-color: var(--btn-clear);
    }

    .btn-clear:hover {
      background-color: var(--btn-clear-hover);
    }

    .span-two {
      grid-column: span 2;
    }
  </style>
</head>
<body>

  <div class="calculator">
    <div class="display">
      <div class="history" id="history"></div>
      <div class="current" id="current">0</div>
    </div>
    <div class="buttons">
      <button class="btn-clear span-two" onclick="clearAll()">AC</button>
      <button onclick="deleteDigit()">DEL</button>
      <button class="btn-op" onclick="appendOperator('÷')">÷</button>

      <button onclick="appendNumber('7')">7</button>
      <button onclick="appendNumber('8')">8</button>
      <button onclick="appendNumber('9')">9</button>
      <button class="btn-op" onclick="appendOperator('×')">×</button>

      <button onclick="appendNumber('4')">4</button>
      <button onclick="appendNumber('5')">5</button>
      <button onclick="appendNumber('6')">6</button>
      <button class="btn-op" onclick="appendOperator('-')">-</button>

      <button onclick="appendNumber('1')">1</button>
      <button onclick="appendNumber('2')">2</button>
      <button onclick="appendNumber('3')">3</button>
      <button class="btn-op" onclick="appendOperator('+')">+</button>

      <button onclick="appendNumber('0')" class="span-two">0</button>
      <button onclick="appendNumber('.')">.</button>
      <button class="btn-op" onclick="calculate()">=</button>
    </div>
  </div>

  <script>
    let currentInput = '0';
    let previousInput = '';
    let operator = null;
    let shouldResetDisplay = false;

    const currentDisplay = document.getElementById('current');
    const historyDisplay = document.getElementById('history');

    function updateDisplay() {
      currentDisplay.innerText = currentInput;
      if (operator !== null) {
        historyDisplay.innerText = `${previousInput}${operator}`;
      } else {
        historyDisplay.innerText = '';
      }
    }

    function appendNumber(number) {
      if (currentInput === '0' || shouldResetDisplay) {
        currentInput = number;
        shouldResetDisplay = false;
      } else {
        if (number === '.' && currentInput.includes('.')) return;
        currentInput += number;
      }
      updateDisplay();
    }

    function appendOperator(op) {
      if (operator !== null) calculate();
      previousInput = currentInput;
      operator = op;
      shouldResetDisplay = true;
      updateDisplay();
    }

    function clearAll() {
      currentInput = '0';
      previousInput = '';
      operator = null;
      shouldResetDisplay = false;
      updateDisplay();
    }

    function deleteDigit() {
      if (shouldResetDisplay) return;
      if (currentInput.length === 1) {
        currentInput = '0';
      } else {
        currentInput = currentInput.slice(0, -1);
      }
      updateDisplay();
    }

    function calculate() {
      if (operator === null || shouldResetDisplay) return;

      const prev = parseFloat(previousInput);
      const current = parseFloat(currentInput);

      if (isNaN(prev) || isNaN(current)) return;

      let result = 0;
      switch (operator) {
        case '+': result = prev + current; break;
        case '-': result = prev - current; break;
        case '×': result = prev * current; break;
        case '÷':
          if (current === 0) {
            alert("Cannot divide by zero!");
            clearAll();
            return;
          }
          result = prev / current;
          break;
      }

      currentInput = Math.round(result * 1000000) / 1000000 + '';
      operator = null;
      previousInput = '';
      shouldResetDisplay = true;
      updateDisplay();
    }

    // Keyboard support
    window.addEventListener('keydown', (e) => {
      if (e.key >= '0' && e.key <= '9') appendNumber(e.key);
      if (e.key === '.') appendNumber('.');
      if (e.key === '=' || e.key === 'Enter') calculate();
      if (e.key === 'Backspace') deleteDigit();
      if (e.key === 'Escape') clearAll();
      if (e.key === '+') appendOperator('+');
      if (e.key === '-') appendOperator('-');
      if (e.key === '*') appendOperator('×');
      if (e.key === '/') appendOperator('÷');
    });
  </script>
</body>
</html>

