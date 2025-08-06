<template>
    <div class="info-box" v-if="dados && localizacao">
        <h3 class="titulo">
            🌤️ Tempo agora em {{ localizacao.localidade }}, {{ localizacao.uf }} <span>📍</span>
        </h3>

        <div class="temperatura">
            <div class="icone">
                {{ dados.is_day === 1 ? '☀️' : '🌙' }}
            </div>
            <div class="valor">{{ Math.round(dados.temperature) }}<sup>º</sup></div>
        </div>

        <p class="sensacao">
            🌡️<strong> Sensação:</strong> {{ Math.round(dados.temperature) }}º
        </p>

        <ul class="detalhes">
            <li>
                <span class="label">🌬️ <strong>Vento:</strong></span>
                <span>{{ dados.windspeed }} km/h</span>
            </li>
            <li>
                <span class="label">🧭 <strong> Direção do Vento:</strong></span>
                <span>{{ dados.winddirection }}°</span>
            </li>
            <li>
                <span class="label">📊<strong> Intervalo de Atualização:</strong></span>
                <span>{{ dados.interval / 60 }} min</span>
            </li>
            <li>
                <span class="label">☁️ <strong>Condição (weather code):</strong></span>
                <span>{{ dados.weathercode }}</span>
            </li>

            <li>
                <span class="label">🌈 <strong>Previsão de Arco-Íris:</strong></span>
                <span class="apagado">Sem dados de formação de arco-íris!</span>
            </li>
        </ul>

    </div>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
  dados: Object,
  localizacao: Object
})

</script>

<style scoped>
.clima-box {

    padding: 20px;
    border-radius: 10px;
    width: 320px;
    box-shadow: 0 2px 6px rgba(0, 0, 0, 0.1);
    font-family: sans-serif;
    color: #222;
}
.temperatura {
    display: flex;
    align-items: center;
    font-size: 48px;
    font-weight: bold;
    color: #444;
}
.temperatura .icone {
    font-size: 32px;
    margin-right: 10px;
}
.detalhes {
    list-style: none;
    padding: 0;
    margin: 15px 0;
    font-size: 14px;
}

.detalhes li {
    display: flex;
    justify-content: space-between;
    margin: 6px 0;
    border-left: 4px solid #e1e1e1;
    padding-left: 10px;
}
.apagado {
    color: #9b9797;
    font-style: italic;
}



</style>
