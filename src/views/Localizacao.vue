<template>
  <div class="info-box" v-if="dados">
    <h3 class="titulo">📍 Endereço</h3>
    <li><strong>Logradouro:</strong> {{ dados.logradouro }}</li>
    <li><strong>Bairro:</strong> {{ dados.bairro }}</li>
    <li><strong>Cidade:</strong> {{ dados.localidade }} - {{ dados.uf }}</li>
    <li><strong>CEP:</strong> {{ dados.cep }}</li>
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
