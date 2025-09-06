
CALCULATOR

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Simple Calculator</title>
  <style>
    :root{
      --bg:#0f1724;
      --panel:#0b1220;
      --accent:#10b981;
      --muted:#94a3b8;
      --glass: rgba(255,255,255,0.04);
      font-family: Inter, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
    }
    html,body{height:100%; margin:0; background:linear-gradient(180deg,#071029 0%, #0f1724 100%); color:#e6eef6}
    .wrap{
      min-height:100%;
      display:flex;
      align-items:center;
      justify-content:center;
      padding:20px;
      box-sizing:border-box;
    }
    .calc {
      width: 340px;
      max-width:100%;
      background: linear-gradient(180deg, rgba(255,255,255,0.02), rgba(0,0,0,0.02));
      border-radius:14px;
      box-shadow: 0 8px 30px rgba(2,6,23,0.7);
      padding:18px;
    }

    .screen {
      background: var(--panel);
      border-radius:10px;
      padding:14px;
      color:var(--muted);
      min-height:70px;
      display:flex;
      flex-direction:column;
      justify-content:center;
      gap:6px;
      box-shadow: inset 0 -6px 18px rgba(0,0,0,0.35);
    }

    .expr {
      font-size:0.95rem;
      color:var(--muted);
      overflow:hidden;
      text-overflow:ellipsis;
      white-space:nowrap;
    }
    .result {
      font-size:1.5rem;
      font-weight:600;
      color:#e6eef6;
      overflow:hidden;
      text-overflow:ellipsis;
      white-space:nowrap;
    }

    .grid {
      display:grid;
      grid-template-columns: repeat(4,1fr);
      gap:10px;
      margin-top:14px;
    }

    button.key {
      padding:14px;
      font-size:1.05rem;
      border-radius:10px;
      border:0;
      background:var(--glass);
      color: #e6eef6;
      cursor:pointer;
      box-shadow: 0 4px 10px rgba(2,6,23,0.6);
      transition: transform .06s ease, box-shadow .06s ease, background .08s;
      user-select:none;
    }
    button.key:active{ transform: translateY(1px) scale(.999) }
    button.key:hover{ box-shadow: 0 8px 18px rgba(2,6,23,0.75) }

    button.op { background: linear-gradient(180deg, rgba(16,185,129,0.14), rgba(16,185,129,0.08)); color:var(--accent); font-weight:600; }
    button.eq { background: linear-gradient(180deg, var(--accent), #059669); color:white; grid-column: span 2; font-weight:700; }
    button.wide { grid-column: span 2; }
    .muted { background: rgba(255,255,255,0.02); color:var(--muted) }

    /* responsive smaller */
    @media (max-width:360px){
      .calc{ padding:12px }
      button.key{ padding:12px; font-size:1rem }
      .result{ font-size:1.25rem }
    }
  </style>
</head>
<body>
  <div class="wrap">
    <div class="calc" role="application" aria-label="Simple calculator">
      <div class="screen" aria-live="polite">
        <div id="expression" class="expr" aria-hidden="false">0</div>
        <div id="result" class="result" aria-atomic="true">0</div>
      </div>

      <div class="grid" role="group" aria-label="calculator keys">
        <button class="key muted" data-action="clear" aria-label="clear (C)">C</button>
        <button class="key muted" data-action="back" aria-label="backspace">⌫</button>
        <button class="key muted" data-value="(" aria-label="left parenthesis">(</button>
        <button class="key muted" data-value=")" aria-label="right parenthesis">)</button>

        <button class="key" data-value="7">7</button>
        <button class="key" data-value="8">8</button>
        <button class="key" data-value="9">9</button>
        <button class="key op" data-value="/">÷</button>

        <button class="key" data-value="4">4</button>
        <button class="key" data-value="5">5</button>
        <button class="key" data-value="6">6</button>
        <button class="key op" data-value="*">×</button>

        <button class="key" data-value="1">1</button>
        <button class="key" data-value="2">2</button>
        <button class="key" data-value="3">3</button>
        <button class="key op" data-value="-">−</button>

        <button class="key wide" data-value="0">0</button>
        <button class="key" data-value=".">.</button>
        <button class="key op" data-value="+">+</button>

        <button class="key eq" data-action="equals" aria-label="equals">=</button>
      </div>
    </div>
  </div>

  <script>
    // ---------- Safe expression evaluator using shunting-yard + RPN ----------
    (function(){
      const expressionEl = document.getElementById('expression');
      const resultEl = document.getElementById('result');
      let expr = ''; // text expression shown/edited

      function updateDisplay(){
        expressionEl.textContent = expr === '' ? '0' : expr;
      }

      // Operators and precedence
      const ops = {
        '+': {prec:1, assoc:'L'},
        '-': {prec:1, assoc:'L'},
        '*': {prec:2, assoc:'L'},
        '/': {prec:2, assoc:'L'}
      };

      function isDigit(ch){ return /\d/.test(ch); }
      function isOperator(ch){ return Object.prototype.hasOwnProperty.call(ops, ch); }

      // Convert infix string to Reverse Polish Notation (array) - shunting-yard
      function toRPN(input){
        const output = [];
        const stack = [];
        // Tokenize: numbers (with decimals), operators, parentheses
        const tokens = [];
        let i = 0;
        while(i < input.length){
          const ch = input[i];
          if(ch === ' ') { i++; continue; }
          if(isDigit(ch) || ch === '.'){
            let num = ch; i++;
            while(i < input.length && (isDigit(input[i]) || input[i] === '.')){ num += input[i++]; }
            tokens.push(num);
            continue;
          }
          if(isOperator(ch) || ch === '(' || ch === ')'){
            tokens.push(ch);
            i++;
            continue;
          }
          // invalid char
          throw new Error('Invalid character in expression: ' + ch);
        }

        for(const token of tokens){
          if (!isNaN(token)) {
            output.push(token);
          } else if (isOperator(token)) {
            while(stack.length){
              const top = stack[stack.length-1];
              if(isOperator(top) &&
                 ((ops[token].assoc === 'L' && ops[token].prec <= ops[top].prec) ||
                  (ops[token].assoc === 'R' && ops[token].prec < ops[top].prec))){
                output.push(stack.pop());
              } else break;
            }
            stack.push(token);
          } else if (token === '(') {
            stack.push(token);
          } else if (token === ')') {
            let found = false;
            while(stack.length){
              const t = stack.pop();
              if(t === '('){ found = true; break; }
              output.push(t);
            }
            if(!found) throw new Error('Mismatched parentheses');
          } else {
            throw new Error('Unknown token: ' + token);
          }
        }

        while(stack.length){
          const t = stack.pop();
          if(t === '(' || t === ')') throw new Error('Mismatched parentheses');
          output.push(t);
        }
        return output;
      }

      // Evaluate RPN array
      function evalRPN(rpn){
        const s = [];
        for(const tok of rpn){
          if(!isNaN(tok)){
            s.push(parseFloat(tok));
            continue;
          }
          if(isOperator(tok)){
            if(s.length < 2) throw new Error('Invalid expression');
            const b = s.pop(), a = s.pop();
            let r = 0;
            switch(tok){
              case '+': r = a + b; break;
              case '-': r = a - b; break;
              case '*': r = a * b; break;
              case '/':
                if (b === 0) throw new Error('Division by zero');
                r = a / b; break;
            }
            s.push(r);
            continue;
          }
          throw new Error('Invalid token in RPN: ' + tok);
        }
        if(s.length !== 1) throw new Error('Invalid expression');
        return s[0];
      }

      // Public evaluate: catches errors and formats result
      function evaluateExpression(str){
        if(str.trim() === '') return 0;
        // Safety: only allow digits, operators, decimal point and parentheses + spaces
        if(!/^[0-9+\-*/().\s]+$/.test(str)) throw new Error('Expression contains illegal characters');
        const rpn = toRPN(str);
        const val = evalRPN(rpn);
        // Round to reasonable precision
        const rounded = Math.round((val + Number.EPSILON) * 1e12) / 1e12;
        return rounded;
      }

      // ---------- UI & interactions ----------
      function appendToExpr(token){
        // basic validation rules:
        // avoid multiple operators in a row (except minus as unary at start or after '(')
        const last = expr.slice(-1);
        if (isOperator(token)) {
          if (expr === '' && token !== '-') return; // don't start with +*/ — allow unary minus later
          if (isOperator(last) && !(token === '-' && last === '(')) {
            // replace last operator with new one (user changed operator)
            expr = expr.slice(0, -1) + token;
            updateDisplay();
            updateResultPreview();
            return;
          }
        }
        // avoid multiple decimals in a number
        if (token === '.') {
          // find last operator or parenthesis to isolate current number
          let j = expr.length - 1;
          while (j >= 0 && !isOperator(expr[j]) && expr[j] !== '(' && expr[j] !== ')') j--;
          const current = expr.slice(j + 1);
          if (current.includes('.')) return; // ignore extra dot
          if (current === '') token = '0.'; // ".5" -> "0.5"
        }
        expr += token;
        updateDisplay();
        updateResultPreview();
      }

      function doBackspace(){
        if(expr.length === 0) return;
        expr = expr.slice(0,-1);
        updateDisplay();
        updateResultPreview();
      }

      function doClear(){
        expr = '';
        resultEl.textContent = '0';
        updateDisplay();
      }

      function doEquals(){
        try {
          const value = evaluateExpression(expr);
          resultEl.textContent = String(value);
          expr = String(value); // allow chaining calculations
          updateDisplay();
        } catch(err){
          resultEl.textContent = err.message;
        }
      }

      function updateResultPreview(){
        try {
          if(expr === '') { resultEl.textContent = '0'; return; }
          const value = evaluateExpression(expr);
          resultEl.textContent = String(value);
        } catch(err){
          // show nothing or the error peek
          resultEl.textContent = '';
        }
      }

      // Hook up buttons
      document.querySelectorAll('button.key').forEach(btn=>{
        btn.addEventListener('click', (e)=>{
          const v = btn.dataset.value;
          const action = btn.dataset.action;
          if(action === 'clear') return doClear();
          if(action === 'back') return doBackspace();
          if(action === 'equals') return doEquals();
          if(v !== undefined) return appendToExpr(v);
        });
      });

      // Keyboard support
      window.addEventListener('keydown', (e)=>{
        // digits and operators, parentheses, Enter, Backspace, Escape, Period
        const key = e.key;
        if(/\d/.test(key)) { appendToExpr(key); e.preventDefault(); return; }
        if(key === '.') { appendToExpr('.'); e.preventDefault(); return; }
        if(key === '+' || key === '-' || key === '*' || key === '/') { appendToExpr(key); e.preventDefault(); return; }
        if(key === '(' || key === ')') { appendToExpr(key); e.preventDefault(); return; }
        if(key === 'Enter' || key === '=') { doEquals(); e.preventDefault(); return; }
        if(key === 'Backspace') { doBackspace(); e.preventDefault(); return; }
        if(key === 'Escape' || key === 'c' || key === 'C') { doClear(); e.preventDefault(); return; }
      });

      // init
      updateDisplay();
      resultEl.textContent = '0';
    })();
  </script>
</body>
</html>

