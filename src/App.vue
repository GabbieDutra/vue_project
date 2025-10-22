<template>
  <div class="container">
    <h1>🧮 Calculadora Aritmética</h1>

    <div class="inputs">
      <input
        type="number"
        v-model.number="numero1"
        placeholder="Digite o primeiro número"
      />
      <select v-model="operacao">
        <option value="+">Soma (+)</option>
        <option value="-">Subtração (-)</option>
        <option value="*">Multiplicação (×)</option>
        <option value="/">Divisão (÷)</option>
      </select>
      <input
        type="number"
        v-model.number="numero2"
        placeholder="Digite o segundo número"
      />
    </div>

    <h2>= {{ resultado }}</h2>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const numero1 = ref(0)
const numero2 = ref(0)
const operacao = ref('+')

const resultado = computed(() => {
  switch (operacao.value) {
    case '+':
      return numero1.value + numero2.value
    case '-':
      return numero1.value - numero2.value
    case '*':
      return numero1.value * numero2.value
    case '/':
      return numero2.value !== 0 ? numero1.value / numero2.value : 'Erro (divisão por zero)'
    default:
      return 0
  }
})
</script>

<style scoped>
.container {
  max-width: 400px;
  margin: 5rem auto;
  text-align: center;
  font-family: Arial, sans-serif;
}

.inputs {
  display: flex;
  justify-content: center;
  gap: 10px;
  margin: 20px 0;
}

input,
select {
  padding: 8px;
  font-size: 1rem;
  border-radius: 6px;
  border: 1px solid #000000;
}

h2 {
  color: #7a1515;
}
</style>
