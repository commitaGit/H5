<template>
  <section class="calculator">
    <h2>计算器</h2>
    <el-card shadow="never" class="calculator-card">
      <el-input
        :value="displayValue"
        class="calculator-display"
        readonly
        aria-label="计算结果"
      />
      <div class="calculator-keypad">
        <el-button class="key key-wide" @click="clear">清除</el-button>
        <el-button class="key" @click="backspace">退格</el-button>
        <el-button class="key operator" @click="chooseOperator('/')">÷</el-button>

        <el-button class="key" @click="inputDigit('7')">7</el-button>
        <el-button class="key" @click="inputDigit('8')">8</el-button>
        <el-button class="key" @click="inputDigit('9')">9</el-button>
        <el-button class="key operator" @click="chooseOperator('*')">×</el-button>

        <el-button class="key" @click="inputDigit('4')">4</el-button>
        <el-button class="key" @click="inputDigit('5')">5</el-button>
        <el-button class="key" @click="inputDigit('6')">6</el-button>
        <el-button class="key operator" @click="chooseOperator('-')">−</el-button>

        <el-button class="key" @click="inputDigit('1')">1</el-button>
        <el-button class="key" @click="inputDigit('2')">2</el-button>
        <el-button class="key" @click="inputDigit('3')">3</el-button>
        <el-button class="key operator" @click="chooseOperator('+')">＋</el-button>

        <el-button class="key" @click="toggleSign">±</el-button>
        <el-button class="key" @click="inputDigit('0')">0</el-button>
        <el-button class="key" @click="inputDecimal">.</el-button>
        <el-button class="key equals" @click="calculate">=</el-button>
      </div>
    </el-card>
  </section>
</template>

<script>
export default {
  name: 'Calculator',
  data () {
    return {
      current: '0',
      stored: null,
      operator: null,
      waitingForOperand: false
    }
  },
  computed: {
    displayValue () {
      return this.current
    }
  },
  methods: {
    inputDigit (digit) {
      if (this.waitingForOperand) {
        this.current = digit
        this.waitingForOperand = false
      } else {
        this.current = this.current === '0' ? digit : this.current + digit
      }
    },
    inputDecimal () {
      if (this.waitingForOperand) {
        this.current = '0.'
        this.waitingForOperand = false
      } else if (!this.current.includes('.')) {
        this.current += '.'
      }
    },
    toggleSign () {
      if (this.current !== '0') {
        this.current = this.current.charAt(0) === '-' ? this.current.slice(1) : '-' + this.current
      }
    },
    clear () {
      this.current = '0'
      this.stored = null
      this.operator = null
      this.waitingForOperand = false
    },
    backspace () {
      if (this.waitingForOperand) return
      this.current = this.current.length > 1 ? this.current.slice(0, -1) : '0'
      if (this.current === '-') this.current = '0'
    },
    chooseOperator (nextOperator) {
      const inputValue = Number(this.current)
      if (this.operator && this.waitingForOperand) {
        this.operator = nextOperator
        return
      }
      if (this.stored === null) {
        this.stored = inputValue
      } else if (this.operator) {
        const result = this.applyOperation(this.stored, inputValue, this.operator)
        this.current = String(result)
        this.stored = result
      }
      this.operator = nextOperator
      this.waitingForOperand = true
    },
    calculate () {
      if (!this.operator || this.stored === null) return
      const result = this.applyOperation(this.stored, Number(this.current), this.operator)
      this.current = String(result)
      this.stored = null
      this.operator = null
      this.waitingForOperand = true
    },
    applyOperation (left, right, operator) {
      if (operator === '+') return left + right
      if (operator === '-') return left - right
      if (operator === '*') return left * right
      if (operator === '/') return right === 0 ? 0 : left / right
      return right
    }
  }
}
</script>

<style scoped>
.calculator {
  max-width: 460px;
  margin: 0 auto;
  text-align: left;
}
.calculator h2 {
  margin-top: 0;
  color: #303133;
}
.calculator-card {
  padding: 8px;
}
.calculator-display >>> input {
  height: 58px;
  padding: 0 16px;
  color: #303133;
  font-size: 28px;
  text-align: right;
}
.calculator-keypad {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 10px;
  margin-top: 16px;
}
.key {
  width: 100%;
  height: 48px;
  margin: 0;
  font-size: 18px;
}
.key-wide {
  grid-column: span 2;
}
.operator {
  color: #409eff;
}
.equals {
  color: #fff;
  background: #409eff;
  border-color: #409eff;
}
</style>
