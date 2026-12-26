<script setup>
import HeaderMenu from './components/HeaderMenu.vue'
import HeroSection from './components/HeroSection.vue'
import CategoryStrip from './components/CategoryStrip.vue'
import CardapioSection from './components/CardapioSection.vue'
import SobreGaleria from './components/SobreGaleria.vue'
import LojasSection from './components/LojasSection.vue'
import AvaliacoesSection from './components/AvaliacoesSection.vue'
import MontePedido from './components/MontePedido.vue'
import FooterSite from './components/FooterSite.vue'
import FloatingWhatsapp from './components/FloatingWhatsapp.vue'
</script>

<template>
  <HeaderMenu />
  <main>
    <HeroSection />
    <CategoryStrip />
    <CardapioSection />
    <SobreGaleria />
    <LojasSection />
    <AvaliacoesSection />
    <MontePedido />
  </main>
  <FooterSite />
  <FloatingWhatsapp />
</template>
