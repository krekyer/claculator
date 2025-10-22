<template>
  <div class="calculator">
    <div class="display">
      <div class="display-value">{{ displayValue }}</div>
    </div>
    
    <div class="keyboard">
      <button class="btn btn-clear" @click="clear">C</button>
      <button class="btn btn-operator" @click="setOperator('/')">/</button>
      <button class="btn btn-operator" @click="setOperator('*')">×</button>
      <button class="btn btn-operator" @click="setOperator('-')">-</button>
      
      <button class="btn btn-number" @click="appendNumber('7')">7</button>
      <button class="btn btn-number" @click="appendNumber('8')">8</button>
      <button class="btn btn-number" @click="appendNumber('9')">9</button>
      <button class="btn btn-operator plus" @click="setOperator('+')" rowspan="2">+</button>
      
      <button class="btn btn-number" @click="appendNumber('4')">4</button>
      <button class="btn btn-number" @click="appendNumber('5')">5</button>
      <button class="btn btn-number" @click="appendNumber('6')">6</button>
      
      <button class="btn btn-number" @click="appendNumber('1')">1</button>
      <button class="btn btn-number" @click="appendNumber('2')">2</button>
      <button class="btn btn-number" @click="appendNumber('3')">3</button>
      <button class="btn btn-equals" @click="calculate" rowspan="2">=</button>
      
      <button class="btn btn-number zero" @click="appendNumber('0')">0</button>
      <button class="btn btn-number" @click="appendNumber('.')">.</button>
    </div>
  </div>
</template>

<script>
export default {
  name: 'Calculator',
  data() {
    return {
      displayValue: '0',
      firstOperand: null,
      operator: null,
      waitingForSecondOperand: false
    }
  },
  methods: {
    appendNumber(number) {
      if (this.waitingForSecondOperand) {
        this.displayValue = number
        this.waitingForSecondOperand = false
      } else {
        this.displayValue = this.displayValue === '0' ? number : this.displayValue + number
      }
    },
    
    setOperator(nextOperator) {
      const inputValue = parseFloat(this.displayValue)
      
      if (this.firstOperand === null) {
        this.firstOperand = inputValue
      } else if (this.operator) {
        const result = this.calculateResult()
        this.displayValue = `${result}`
        this.firstOperand = result
      }
      
      this.waitingForSecondOperand = true
      this.operator = nextOperator
    },
    
    calculate() {
      const inputValue = parseFloat(this.displayValue)
      
      if (this.firstOperand !== null && this.operator) {
        const result = this.calculateResult()
        this.displayValue = `${result}`
        this.firstOperand = null
        this.operator = null
        this.waitingForSecondOperand = false
      }
    },
    
    calculateResult() {
      const first = this.firstOperand
      const second = parseFloat(this.displayValue)
      
      switch (this.operator) {
        case '+':
          return first + second
        case '-':
          return first - second
        case '*':
          return first * second
        case '/':
          return second !== 0 ? first / second : 'Error'
        default:
          return second
      }
    },
    
    clear() {
      this.displayValue = '0'
      this.firstOperand = null
      this.operator = null
      this.waitingForSecondOperand = false
    }
  }
}
</script>

<style scoped>
.calculator {
  background-color: #c0c0c0;
  border: 2px solid;
  border-top-color: #ffffff;
  border-left-color: #ffffff;
  border-right-color: #808080;
  border-bottom-color: #808080;
  padding: 8px;
  width: 100%;
  max-width: 300px;
  margin: 0 auto;
}

.display {
  background-color: #000000;
  color: #ffffff;
  padding: 10px 15px;
  margin-bottom: 8px;
  border: 2px inset;
  text-align: right;
  font-family: 'Digital-7', 'Courier New', monospace;
  min-height: 50px;
  display: flex;
  align-items: center;
  justify-content: flex-end;
}

.display-value {
  font-size: 24px;
  font-weight: bold;
  overflow: hidden;
  text-overflow: ellipsis;
}

.keyboard {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  grid-template-rows: repeat(5, 1fr);
  gap: 4px;
  grid-template-areas: 
    "clear divide multiply subtract"
    "seven eight nine plus"
    "four five six plus"
    "one two three equals"
    "zero decimal decimal equals";
}

.btn {
  background-color: #c0c0c0;
  border: 2px solid;
  border-top-color: #ffffff;
  border-left-color: #ffffff;
  border-right-color: #808080;
  border-bottom-color: #808080;
  padding: 15px 10px;
  font-size: 16px;
  font-weight: bold;
  font-family: 'MS Sans Serif', Arial, sans-serif;
  cursor: pointer;
  min-height: 50px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.btn:active {
  border: 2px inset;
  border-top-color: #808080;
  border-left-color: #808080;
  border-right-color: #ffffff;
  border-bottom-color: #ffffff;
}

.btn-clear {
  grid-area: clear;
  background-color: #ff6b6b;
}

.btn-operator {
  background-color: #d4d4d4;
}

.btn-equals {
  grid-area: equals;
  background-color: #6b8cff;
}

.btn-number {
  background-color: #f0f0f0;
}

.zero {
  grid-area: zero;
}

.plus {
  grid-area: plus;
}

.equals {
  grid-area: equals;
}

.btn:nth-child(1) { grid-area: clear; }
.btn:nth-child(2) { grid-area: divide; }
.btn:nth-child(3) { grid-area: multiply; }
.btn:nth-child(4) { grid-area: subtract; }
.btn:nth-child(5) { grid-area: seven; }
.btn:nth-child(6) { grid-area: eight; }
.btn:nth-child(7) { grid-area: nine; }
.btn:nth-child(8) { grid-area: plus; }
.btn:nth-child(9) { grid-area: four; }
.btn:nth-child(10) { grid-area: five; }
.btn:nth-child(11) { grid-area: six; }
.btn:nth-child(12) { grid-area: one; }
.btn:nth-child(13) { grid-area: two; }
.btn:nth-child(14) { grid-area: three; }
.btn:nth-child(15) { grid-area: equals; }
.btn:nth-child(16) { grid-area: zero; }
.btn:nth-child(17) { grid-area: decimal; }
</style>