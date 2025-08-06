<script setup>
import Localizacao from './Localizacao.vue'
import Coordenadas from './Coordenadas.vue'
import Clima from './Clima.vue'

defineProps({
  dados: Object
})
</script>

<template>
  <div class="info-container">
    <Localizacao :dados="dados.dadosCep" :key="dados.dadosCep?.cep" />
    <Coordenadas :dados="dados.coordenadas" :key="dados.coordenadas?.latitude" />
    <Clima
      :dados="dados.clima"
      :localizacao="dados.dadosCep"
      :key="dados.clima"
    />
  </div>
</template>

<style scoped>
.info-container {
  display: flex;
  flex-wrap: wrap;
  gap: 20px;
  padding: 20px;

  justify-content: space-between;
}

.info-box {
  background: #c3d0ed;
  border-radius: 12px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.05);
  padding: 20px;
  width: 300px;
  font-family: sans-serif;
  justify-content: space-between;
}

.info-box h3 {
  margin-top: 0;
  font-size: 16px;
  font-weight: bold;
  color: #007ac2;
  margin-bottom: 10px;
  display: flex;
  align-items: center;
  gap: 5px;
}

.info-box strong {
  font-weight: bold;
}


</style>

