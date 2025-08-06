<template>
  <div class="info-box" v-if="dados">
    <h3 class="titulo">🧭 Coordenadas Geográficas</h3>
    <li><strong>Latitude:</strong> {{ dados.latitude }}</li>
    <li><strong>Longitude:</strong> {{ dados.longitude }}</li>
    <li><strong>Elevação:</strong> {{ dados.elevation }} m</li>
  </div>
</template>

<script setup>
defineProps({ dados: Object })
</script>

<style scoped>
.info-box li {
    display: flex;
    justify-content: space-between;
    margin: 6px 0;
    border-left: 4px solid #e1e1e1;
    padding-left: 10px;
}
</style>
