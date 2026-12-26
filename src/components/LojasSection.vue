<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'

// Todas as unidades funcionam das 08:00 às 23:30
const ABERTURA = 8 * 60
const FECHAMENTO = 23 * 60 + 30

const lojas = [
  { nome: 'Unidade Buriti Sereno',      rua: 'Buriti Sereno',                          cidade: 'Aparecida de Goiânia - GO, 74946-480' },
  { nome: 'Unidade Residencial Itaipú', rua: 'Residencial Itaipú',                     cidade: 'Goiânia - GO, 74355-516' },
  { nome: 'Unidade Village Veneza',     rua: 'Av. Trieste - Village Veneza',           cidade: 'Goiânia - GO, 74366-098' },
  { nome: 'Unidade St. Garavelo',       rua: 'Av. da Igualdade, 208 - St. Garavelo',   cidade: 'Aparecida de Goiânia - GO, 74930-530' },
]

const agora = ref(new Date())
let timer

onMounted(() => { timer = setInterval(() => { agora.value = new Date() }, 60000) })
onUnmounted(() => clearInterval(timer))

const aberto = computed(() => {
  const minutos = agora.value.getHours() * 60 + agora.value.getMinutes()
  return minutos >= ABERTURA && minutos < FECHAMENTO
})
</script>

<template>
  <section class="stores-section container section" id="lojas">
    <div class="section-intro text-center">
      <span class="mini-title">ONDE ESTAMOS</span>
      <h2>Nossas Lojas</h2>
      <span class="green-swoosh mx-auto"></span>
      <p>Venha saborear momentos incríveis em uma de nossas unidades artesanais.</p>
    </div>

    <div class="stores-grid">
      <div v-for="l in lojas" :key="l.nome" class="store-card">
        <h3>{{ l.nome }}</h3>
        <p>📍 {{ l.rua }}<br>{{ l.cidade }}</p>
        <p>🕒 Todos os dias<br>Das 08:00 às 23:30</p>
        <span class="store-status" :class="aberto ? 'is-open' : 'is-closed'">
          {{ aberto ? '● Aberto agora' : '● Fechado agora' }}
        </span>
      </div>
    </div>
  </section>
</template>
