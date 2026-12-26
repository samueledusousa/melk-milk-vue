<script setup>
const avaliacoes = [
  { texto: 'Sorvetes artesanais maravilhosos e atendimento excelente! Com ambientes incríveis.', autor: 'Samuel Sousa' },
  { texto: 'Ambiente elegante e agradável para ir com a família',                       autor: 'Emely' },
  { texto: 'O melhor açaí da região! Ingredientes premium e sempre fresquinho - Excelente qualidade!',                    autor: 'Déborah' },
]
</script>

<template>
  <section class="reviews-section container section">
    <div class="reviews-content">
      <h2>O que nossos clientes dizem</h2><span class="green-swoosh"></span>
      <div class="review-grid">
        <article v-for="a in avaliacoes" :key="a.autor" class="review-card">
          <div class="google-mark">G <span>★★★★★</span></div>
          <p>“{{ a.texto }}”</p>
          <strong>{{ a.autor }}</strong><small>Google</small>
        </article>
      </div>
    </div>
    <aside class="review-slogan"><span>Mais que<br>sorvetes,<br>criamos<br>momentos!</span><b>♡</b></aside>
  </section>
</template>
