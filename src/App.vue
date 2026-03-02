<script setup>
import { reactive, computed } from 'vue';

const estado = reactive({
  valor1: 0,
  valor2: 0,
  operacao: '+'
})

const resultado = computed(() =>{
  const {valor1, valor2, operacao} = estado;

  const n1 = Number(valor1);
  const n2 = Number(valor2);

  switch (operacao) {
    case '+':
      return n1 + n2;
    case '-':
      return n1 - n2;
    case '*':
      return n1 * n2;
    case '/':
      return n2 !== 0 ? n1 / n2 : 'Erro'
      default:
        return 0;
  }
})
</script>

<template>
<div class="container">
<h1>Calculadora Reativa</h1>

<input type="number" v-model="estado.valor1" />

<select v-model="estado.operacao">
  <option value="+">+</option>
  <option value="-">-</option>
  <option value="*">*</option>
  <option value="/">/</option>
</select>

<input type="number" v-model="estado.valor2" />

<h2>Resultado: {{ resultado }}</h2>

</div>
</template>

<style scoped>
.container {
  display: flex;
  gap: 12px;
  align-items: center;
  padding: 20px;
  font-family: Arial;
}

input, select {
  padding: 6px;
  font-size: 16px;
}
</style>
