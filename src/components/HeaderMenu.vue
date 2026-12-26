<script setup>
import { ref } from 'vue'
import WhatsAppIcon from './WhatsAppIcon.vue'
import { WHATSAPP } from '../config.js'

const links = [
  { id: 'inicio', texto: 'Início' },
  { id: 'cardapio', texto: 'Cardápio' },
  { id: 'sobre', texto: 'Sobre nós' },
  { id: 'galeria', texto: 'Galeria' },
  { id: 'lojas', texto: 'Nossas lojas' },
]

const ativo = ref(null)    // nenhum item começa marcado
const aberto = ref(false)  // menu mobile

const selecionar = (id) => {
  ativo.value = id
  aberto.value = false
}
</script>

<template>
  <header class="site-header">
    <div class="container nav">
      <a class="brand" href="#inicio" aria-label="Melk Milk - início">
        <img src="/imagens/logo.jpeg" alt="Logo Sorveteria Melk Milk">
      </a>

      <button class="menu-toggle" type="button" aria-label="Abrir menu"
              :aria-expanded="aberto" @click="aberto = !aberto">☰</button>

      <nav class="menu" :class="{ open: aberto }" aria-label="Navegação principal">
        <a v-for="l in links" :key="l.id" :href="`#${l.id}`"
           :class="{ active: ativo === l.id }" @click="selecionar(l.id)">{{ l.texto }}</a>
      </nav>

      <a class="btn btn-yellow header-cta" :href="`https://wa.me/${WHATSAPP}`"
         target="_blank" rel="noopener noreferrer">
        <span class="whatsapp-icon"><WhatsAppIcon /></span> Pedir pelo WhatsApp
      </a>
    </div>
  </header>
</template>
