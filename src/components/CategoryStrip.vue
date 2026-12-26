<script setup>
const categorias = [
  { cor: 'green',  icone: '♧', titulo: 'Sorvetes',    sub: 'Cremosos e irresistíveis' },
  { cor: 'orange', icone: '♨', titulo: 'Picolés',     sub: 'Diversos sabores' },
  { cor: 'purple', icone: '♡', titulo: 'Açaí',        sub: 'Energia e sabor' },
  { cor: 'pink',   icone: '♜', titulo: 'Milk-Shakes', sub: 'Muito mais cremosidade' },
]
</script>

<template>
  <section class="category-strip container" aria-label="Categorias">
    <a v-for="c in categorias" :key="c.titulo" class="category-item" href="#cardapio">
      <span class="category-icon" :class="c.cor">{{ c.icone }}</span>
      <span><strong>{{ c.titulo }}</strong><small>{{ c.sub }}</small></span>
    </a>
  </section>
</template>
