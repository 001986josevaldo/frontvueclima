<template>
  <header class="header">
    <div class="menu-icon">☰</div>

    <div class="logo">
      <strong>CLIMAJÁ</strong>
      <p class="subtitle">A Company</p>
    </div>

    <div class="search-box">
      <input 
      v-model="cep" 
      @keyup.enter="buscarClima" 
      type="text" 
      placeholder="Busque por uma cep..." />
      
      <span class="search-icon">🔍</span>
    </div>

    <button class="login-button">
      <span class="login-icon">👤</span>
      Faça seu login
    </button>
  </header>
</template>

<script setup>
import { ref } from 'vue'
const cep = ref('')
const emit = defineEmits(['dadosClima'])

const buscarClima = async () => {
  if (!cep.value) return

  try {
    // local
    //const response = await fetch(`http://127.0.0.1:5000/clima?cep=${cep.value}`)
    const response = await fetch(`${import.meta.env.VITE_API_URL}/clima?cep=${cep.value}`)
    const dados = await response.json()
    console.log('📦 Resultado da API:', dados)
    emit('dadosClima', dados)
  } catch (error) {
    console.error('❌ Erro ao buscar clima:', error)
  }
}
</script>


<style scoped>
.login-icon {
  display: inline-block;
  filter: brightness(0) invert(1);
}

.header {
  display: flex;
  align-items: center;
  background-color: #007ac2;
  padding: 10px 20px;
  color: white;
  gap: 15px;
}

.menu-icon {
  font-size: 24px;
  cursor: pointer;
}

.logo {
  display: flex;
  flex-direction: column;
  font-size: 18px;
  line-height: 1;
}

.subtitle {
  font-size: 10px;
  margin: 0;
}

.search-box {
  flex: 1;
  display: flex;
  align-items: center;
  background-color: #0066a3;
  padding: 8px 12px;
  border-radius: 5px;
  margin: 0 20px;
}

.search-box input {
  flex: 1;
  border: none;
  background: transparent;
  color: white;
  outline: none;
  font-size: 14px;
}

.search-icon {
  margin-left: 8px;
  color: #f6f2f2;
}

.login-button {
  background: transparent;
  color: white;
  border: 1px solid white;
  border-radius: 4px;
  padding: 6px 12px;
  font-size: 14px;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 5px;
}

.login-icon {
  font-size: 16px;
  color: white;
}
</style>
