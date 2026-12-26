<script setup>
const fotos = [
  { classe: 'storefront', href: '#lojas',    label: 'Conheça nossa fachada', img: 'body.jpeg',     alt: 'Fachada da sorveteria' },
  { classe: 'pops',       href: '#cardapio', label: 'Veja nossos sorvetes',  img: 'gallery3.jpg',  alt: 'Taça de sorvete' },
  { classe: 'inside',     href: '#lojas',    label: 'Veja nosso açaí',       img: 'gallery4.jpg',  alt: 'Tigela de açaí' },
  { classe: 'logo-tile',  href: '#inicio',   label: 'Interior da loja',      img: 'gallery2.jpg',  alt: 'Interior da sorveteria' },
]
</script>

<template>
  <section class="about-section section" id="sobre">
    <div class="about-photo"><img src="/imagens/body02.jpeg" alt="Interior da sorveteria Melk Milk"></div>

    <div class="about-copy">
      <span class="mini-title">CONHEÇA A</span>
      <h2>Melk Milk</h2>
      <span class="green-swoosh"></span>
      <p>Desde o início, nosso maior objetivo é proporcionar momentos de felicidade através de um bom sorvete. Com muito carinho e dedicação, oferecemos produtos de alta qualidade, um ambiente chique e agradável e um atendimento sempre especial.</p>
      <a class="btn btn-yellow" href="#galeria">Nossa história <span>›</span></a>
    </div>

    <div class="gallery" id="galeria">
      <a v-for="f in fotos" :key="f.img" class="gallery-tile" :class="f.classe" :href="f.href" :aria-label="f.label">
        <img :src="`/imagens/${f.img}`" :alt="f.alt">
      </a>
      <a class="gallery-button" href="#lojas">▣ &nbsp; Ver mais fotos</a>
    </div>
  </section>
</template>
