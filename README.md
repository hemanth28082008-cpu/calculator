# Ex.No:06 JavaScript Calculator

## Date:6/12/2026

## reg no:26012149

## AIM



To design and develop a simple calculator using HTML, CSS, and JavaScript to perform basic arithmetic operations such as addition, subtraction, multiplication, and division.



## ALGORITHM



1. Create an HTML page to design the calculator interface.

2. Create a display field to show the numbers and calculation results.

3. Create buttons for digits from 0 to 9 and arithmetic operators.

4. Use CSS to arrange and style the calculator buttons and display.

5. Write JavaScript functions to handle button clicks.

6. Store the entered numbers and operators in the calculator display.

7. Use JavaScript to evaluate the arithmetic expression.

8. Display the calculated result on the calculator screen.

9. Provide a clear button to reset the calculator.

10. Test the calculator with different arithmetic operations.



## PROGRAM



```html

<!DOCTYPE html>

<html lang="en">

<head>

  <meta charset="UTF-8">

  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <title>JavaScript Calculator</title>

  <style>

    body {

      font-family: Arial, sans-serif;

      background: #e8eef5;

      display: flex;

      justify-content: center;

      align-items: center;

      height: 100vh;

      margin: 0;

    }

    .calculator {

      background: #1f2937;

      padding: 20px;

      border-radius: 12px;

      width: 280px;

    }

    #display {

      width: 100%;

      height: 55px;

      font-size: 26px;

      text-align: right;

      padding: 5px 10px;

      margin-bottom: 15px;

      border: none;

      border-radius: 6px;

      box-sizing: border-box;

    }

    .buttons {

      display: grid;

      grid-template-columns: repeat(4, 1fr);

      gap: 10px;

    }

    button {

      height: 52px;

      font-size: 20px;

      border: none;

      border-radius: 6px;

      cursor: pointer;

      background: #e5e7eb;

    }

    button:hover { background: #cbd5e1; }

    .op { background: #f59e0b; color: white; }

    .op:hover { background: #d98a06; }

    .clear { background: #ef4444; color: white; }

    .clear:hover { background: #cc3030; }

    .equal { background: #10b981; color: white; grid-column: span 2; }

    .equal:hover { background: #0c9468; }

  </style>

</head>

<body>



  <div class="calculator">

    <input type="text" id="display" readonly>



    <div class="buttons">

      <button class="clear" onclick="clearDisplay()">C</button>

      <button onclick="deleteLast()">DEL</button>

      <button class="op" onclick="append('%')">%</button>

      <button class="op" onclick="append('/')">/</button>



      <button onclick="append('7')">7</button>

      <button onclick="append('8')">8</button>

      <button onclick="append('9')">9</button>

      <button class="op" onclick="append('*')">*</button>



      <button onclick="append('4')">4</button>

      <button onclick="append('5')">5</button>

      <button onclick="append('6')">6</button>

      <button class="op" onclick="append('-')">-</button>



      <button onclick="append('1')">1</button>

      <button onclick="append('2')">2</button>

      <button onclick="append('3')">3</button>

      <button class="op" onclick="append('+')">+</button>



      <button onclick="append('0')">0</button>

      <button onclick="append('.')">.</button>

      <button class="equal" onclick="calculate()">=</button>

    </div>

  </div>



  <script>

    const display = document.getElementById("display");

    const operators = "+-*/%";



    function append(value) {

      if (display.value === "Error") {

        display.value = "";

      }



      const last = display.value.slice(-1);



      // replace the last operator instead of adding two in a row

      if (operators.includes(value) && operators.includes(last)) {

        display.value = display.value.slice(0, -1) + value;

        return;

      }



      // do not start with an operator, except minus

      if (display.value === "" && operators.includes(value) && value !== "-") {

        return;

      }



      display.value += value;

    }



    function clearDisplay() {

      display.value = "";

    }



    function deleteLast() {

      display.value = display.value.slice(0, -1);

    }



    function calculate() {

      const expression = display.value;



      if (expression === "" || operators.includes(expression.slice(-1))) {

        return;

      }



      try {

        const result = new Function("return " + expression)();



        if (!isFinite(result)) {

          display.value = "Error";

        } else {

          display.value = Math.round(result * 1000000) / 1000000;

        }

      } catch (error) {

        display.value = "Error";

      }

    }

  </script>



</body>

</html>

```



## OUTPUT

<img width="732" height="538" alt="Screenshot 2026-12-07 104939" src="https://github.com/user-attachments/assets/dd3c4def-eeb4-438e-961e-569c6e74c5cb" />



## RESULT


