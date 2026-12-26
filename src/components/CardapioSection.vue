<script setup>
import { WHATSAPP } from '../config.js'

const produtos = [
  { nome: 'Sorvete (bola)',   desc: 'Diversos sabores',        preco: 'R$ 6,00',  img: 'gallery3.jpg',  alt: 'Sorvete (bola)' },
  { nome: 'Picolé',           desc: 'Diversos sabores',        preco: 'R$ 5,00',  img: 'picole.jpg',    alt: 'Picolés de vários sabores' },
  { nome: 'Açaí 300ml',       desc: 'Com frutas e granola',    preco: 'R$ 14,00', img: 'acai.jpg',      alt: 'Açaí com frutas' },
  { nome: 'Milk-shake 400ml', desc: 'Muito mais cremosidade',  preco: 'R$ 16,00', img: 'milkshake.jpg', alt: 'Milk-shake 400ml' },
]
</script>

<template>
  <section class="menu-section container section" id="cardapio">
    <div class="section-intro">
      <span class="mini-title">NOSSO</span>
      <h2>Cardápio</h2>
      <span class="green-swoosh"></span>
      <p>Aqui você encontra os melhores sabores de sorvetes, picolés, açaí, milk-shakes e muito mais!</p>
      <a class="btn btn-green" :href="`https://wa.me/${WHATSAPP}`" target="_blank" rel="noopener noreferrer">Ver cardápio completo <span>›</span></a>
      <p><small>Preços ilustrativos. Confirme pelo WhatsApp.</small></p>    </div>

    <div class="product-grid">
      <article v-for="p in produtos" :key="p.nome" class="product-card">
        <div class="product-photo"><img :src="`/imagens/${p.img}`" :alt="p.alt"></div>
        <div class="product-info"><h3>{{ p.nome }}</h3><p>{{ p.desc }}</p><strong>{{ p.preco }}</strong></div>
      </article>
    </div>
  </section>
</template>
