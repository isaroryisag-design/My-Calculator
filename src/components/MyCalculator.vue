<template>
  <div class="calculator">
    <div class="display">{{ display }}</div>

    <div class="buttons">
      <button @click="clear">C</button>
      <button @click="toggleSign">+/-</button>
      <button @click="percent">%</button>
      <button class="operator" @click="setOperator('/')">÷</button>

      <button v-for="n in [7,8,9]" :key="n" @click="appendNumber(n)">
        {{ n }}
      </button>
      <button class="operator" @click="setOperator('*')">×</button>
      
      <button v-for="n in [4,5,6]" :key="n" @click="appendNumber(n)">
        {{ n }}
      </button>
      <button class="operator" @click="setOperator('-')">−</button>

      <button v-for="n in [1,2,3]" :key="n" @click="appendNumber(n)">
        {{ n }}
      </button>
      <button class="operator" @click="setOperator('+')">+</button>

      <button class="zero" @click="appendNumber(0)">0</button>
      <button @click="appendDot">.</button>
      <button class="operator" @click="calculate">=</button>
    </div>
  </div>
</template>

<script setup>
import { ref } from "vue";

const display = ref("0");
const firstValue = ref(null);
const operator = ref(null);
const waitingForSecond = ref(false);

const appendNumber = (num) => {
  if (waitingForSecond.value) {
    display.value = String(num);
    waitingForSecond.value = false;
  } else {
    display.value = display.value === "0"
      ? String(num)
      : display.value + num;
  }
};

const appendDot = () => {
  if (!display.value.includes(".")) {
    display.value += ".";
  }
};

const clear = () => {
  display.value = "0";
  firstValue.value = null;
  operator.value = null;
  waitingForSecond.value = false;
};

const toggleSign = () => {
  display.value = String(parseFloat(display.value) * -1);
};

const percent = () => {
  display.value = String(parseFloat(display.value) / 100);
};

const setOperator = (op) => {
  if (operator.value && !waitingForSecond.value) {
    calculate();
  }
  firstValue.value = parseFloat(display.value);
  operator.value = op;
  waitingForSecond.value = true;
};

const calculate = () => {
  if (operator.value === null || waitingForSecond.value) return;

  const secondValue = parseFloat(display.value);
  let result = 0;

  switch (operator.value) {
    case "+":
      result = firstValue.value + secondValue;
      break;
    case "-":
      result = firstValue.value - secondValue;
      break;
    case "*":
      result = firstValue.value * secondValue;
      break;
    case "/":
      result = secondValue === 0 ? "Error" : firstValue.value / secondValue;
      break;
  }

  display.value = String(result);
  firstValue.value = result;
  operator.value = null;
};
</script>

<style scoped>
.calculator {
  width: 280px;
  margin: auto;
  background: black;
  border-radius: 20px;
  padding: 16px;
}

.display {
  color: white;
  font-size: 48px;
  text-align: right;
  margin-bottom: 16px;
}

.buttons {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 10px;
}

button {
  height: 60px;
  border-radius: 50%;
  border: none;
  font-size: 20px;
  background: #333;
  color: white;
  cursor: pointer;
}

button.operator {
  background: orange;
  color: white;
}

button.zero {
  grid-column: span 2;
  border-radius: 30px;
}
</style>