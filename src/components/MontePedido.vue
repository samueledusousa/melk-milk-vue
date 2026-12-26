<script setup>
import { ref, computed, watch } from 'vue'
import WhatsAppIcon from './WhatsAppIcon.vue'
import { WHATSAPP } from '../config.js'

const produtos = [
  { nome: 'Sorvete',    icone: '🍦' },
  { nome: 'Picolé',     icone: '🍭' },
  { nome: 'Açaí',       icone: '🥣' },
  { nome: 'Milk-shake', icone: '🥤' },
]

// Sorvete usa os sabores do seu HTML; os outros são exemplos: troque pelos reais
const catalogo = {
  'Sorvete':    { sabores: ['Chocolate Belga', 'Morango Silvestre', 'Creme de Baunilha', 'Pistache', 'Limão Siciliano'],
                  adicionais: ['Granola Premium', 'Calda Trufada', 'Leite Condensado'] },
  'Picolé':     { sabores: ['Limão', 'Uva', 'Coco'],
                  adicionais: [] },
  'Açaí':       { sabores: ['Tradicional', 'Com banana', 'Com morango'],
                  adicionais: ['Granola Premium', 'Leite Condensado', 'Paçoca'] },
  'Milk-shake': { sabores: ['Chocolate', 'Morango', 'Ovomaltine'],
                  adicionais: ['Chantilly', 'Calda Trufada'] },
}

const produto = ref(null)      // nenhum produto vem selecionado
const sabor = ref('')
const adicional = ref('')
const quantidade = ref(1)

const aviso = ref('')          // texto do aviso (vazio = escondido)

const sabores = computed(() => (produto.value ? catalogo[produto.value].sabores : []))
const adicionais = computed(() => (produto.value ? catalogo[produto.value].adicionais : []))

// ao trocar de produto, limpa as escolhas anteriores
watch(produto, () => {
  sabor.value = ''
  adicional.value = ''
})

// quando a pessoa escolhe algo, o aviso some
watch([produto, sabor], () => { aviso.value = '' })

const mais = () => { quantidade.value++ }
const menos = () => { if (quantidade.value > 1) quantidade.value-- }

const enviar = () => {
  if (!produto.value || !sabor.value) {
    aviso.value = produto.value ? 'Falta só escolher o sabor 😋' : 'Primeiro escolha um produto 🍦'
    return
  }
  const msg =
    `Olá! Gostaria de fazer um pedido:\n` +
    `Produto: ${produto.value}\n` +
    `Sabor: ${sabor.value}\n` +
    `Adicionais: ${adicional.value || 'Sem adicionais'}\n` +
    `Quantidade: ${quantidade.value}`
  window.open(`https://wa.me/${WHATSAPP}?text=${encodeURIComponent(msg)}`, '_blank', 'noopener')
}
</script>

<template>
  <section class="order-section section" id="pedido">
    <div class="container order-box">
      <div class="order-intro">
        <span class="order-ice">🍦</span>
        <div>
          <h2>MONTE SEU PEDIDO</h2>
          <p>Escolha o produto, sabor e adicionais. Em poucos cliques, seu pedido já vai direto para o WhatsApp da nossa gelateria!</p>
        </div>
      </div>

      <div class="order-options">
        <div class="quick-products">
          <button v-for="p in produtos" :key="p.nome" type="button" class="quick-product"
                  :class="{ selected: produto === p.nome }" :aria-pressed="produto === p.nome"
                  @click="produto = p.nome">
            <span>{{ p.icone }}</span><small>{{ p.nome }}</small>
          </button>
        </div>

        <form class="order-form" @submit.prevent="enviar">
          <label><span class="step">1</span> Escolha o sabor
            <select v-model="sabor" :disabled="!produto">
              <option value="" disabled>{{ produto ? 'Selecione o sabor' : 'Escolha um produto primeiro' }}</option>
              <option v-for="s in sabores" :key="s" :value="s">{{ s }}</option>
            </select>
          </label>

          <label><span class="step">2</span> Adicionais
            <select v-model="adicional" :disabled="!produto || !adicionais.length">
              <option value="">Sem adicionais</option>
              <option v-for="a in adicionais" :key="a" :value="a">{{ a }}</option>
            </select>
          </label>

          <label><span class="step">3</span> Quantidade
            <span class="quantity">
              <button type="button" aria-label="Diminuir quantidade" @click="menos">−</button>
              <output>{{ quantidade }}</output>
              <button type="button" aria-label="Aumentar quantidade" @click="mais">+</button>
            </span>
          </label>

          <button class="btn btn-green send-order" type="submit">
            <span class="whatsapp-icon"><WhatsAppIcon /></span> Enviar pedido pelo WhatsApp
          </button>
          <p v-if="aviso" class="order-warning" role="alert">{{ aviso }}</p>
          <small class="order-note">Sabores ilustrativos: confirme a disponibilidade pelo WhatsApp.</small>
        </form>
      </div>
    </div>
  </section>
</template>

<style scoped>
.order-warning { grid-column: 1 / -1; padding: 12px 16px; border-radius: 12px; border-left: 6px solid var(--yellow); background: #fff6d6; color: var(--navy); font-weight: 800; animation: aparecer .25s ease; }
.order-note { grid-column: 1 / -1; color: var(--muted); }
@keyframes aparecer { from { opacity: 0; transform: translateY(-6px); } }
@media (prefers-reduced-motion: reduce) { .order-warning { animation: none; } }
</style>