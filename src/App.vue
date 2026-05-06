<template>
  <div id="app">
    <Calculator />
  </div>
</template>

<script setup>
import Calculator from "./components/Calculator.vue";
</script>

<style>
#app {
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  background: #111;
}
</style>