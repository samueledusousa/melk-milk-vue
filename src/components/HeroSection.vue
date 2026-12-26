<script setup>
import WhatsAppIcon from './WhatsAppIcon.vue'
import { WHATSAPP } from '../config.js'
</script>

<template>
  <section class="hero" id="inicio">
    <div class="hero-shade"></div>
    <div class="container hero-inner">
      <div class="hero-copy">
        <p class="eyebrow">SEU MOMENTO MAIS <span class="spark">✦</span></p>
        <h1>DOCE COMEÇA AQUI!</h1>
        <span class="yellow-swoosh"></span>
        <p class="hero-description">Sorvetes, picolés, açaí e milk-shakes<br class="desktop-only"> para deixar seu dia ainda melhor!</p>
        <div class="hero-actions">
          <a class="btn btn-yellow" href="#cardapio">♧ &nbsp; Ver cardápio</a>
          <a class="btn btn-outline" :href="`https://wa.me/${WHATSAPP}`" target="_blank" rel="noopener noreferrer">
            <span class="whatsapp-icon"><WhatsAppIcon /></span> &nbsp; Pedir pelo WhatsApp
          </a>
        </div>
      </div>
    </div>
    <div class="hero-badge"><span>🍨</span><small>Um momento<br>mais doce!</small></div>
  </section>
</template>
