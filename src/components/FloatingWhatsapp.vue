<script setup>
import WhatsAppIcon from './WhatsAppIcon.vue'
import { WHATSAPP } from '../config.js'
</script>

<template>
  <a class="floating-whatsapp" :href="`https://wa.me/${WHATSAPP}`" target="_blank" rel="noopener noreferrer" aria-label="Pedir pelo WhatsApp">
    <WhatsAppIcon /><small>Pedir pelo<br>WhatsApp</small>
  </a>
</template>
