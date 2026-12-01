<script setup lang="ts">
import { ref, onMounted, onBeforeUnmount } from 'vue';

const isMobile = ref(false);

const checkMobile = () => {
  isMobile.value = window.innerWidth <= 767;
};

onMounted(() => {
  checkMobile();
  window.addEventListener('resize', checkMobile);
});

onBeforeUnmount(() => {
  window.removeEventListener('resize', checkMobile);
});
</script>

<template>
  <div class="row mb-4">
    <div class="col">
      <div class="position-relative text-center">
        <img src="https://media.githubusercontent.com/media/esf-rio/esf-rio.github.io/main/website/src/assets/prover/Logo-PROVER.png" class="img-fluid w-100 rounded" id="cropped-image" alt="Imagem Grupo de voluntários">
        <div class="overlay rounded"></div>
        <div class="position-absolute top-50 start-50 translate-middle text-center text-white">
          <h1 class="text-light">Edição 2</h1>
        </div>
      </div>
    </div>
  </div>

  <!-- ======= 'Quem Somos' desktop (init) ======= -->
  <!-- <div v-if="!isMobile" class="row mb-4"> -->


  <div class="row mb-4">
    <div class="col">
      <div class="card" style="">
        <div class="card-body">
          <h5 class="text-esf">Artigos Aprovados <i class="bi bi-file-earmark-check"></i> </h5>

          <ul class="list-group list-group-flush">
            <li class="list-group-item"><a href="" class="card-link">Inteligência Artificial para análise de imagem dental (PDF)</a></li>
            <li class="list-group-item"><a href="" class="card-link">Digitalização de conteúdos culturais, indústria fonográfica e audiovisual (PDF)</a></li>
            <li class="list-group-item"><a href="" class="card-link">Análise da Vulnerabilidade Socioespacial do Município de Nova Friburgo (PDF)</a></li>
            <li class="list-group-item"><a href="" class="card-link">Análise Bibliométrica: O uso da palavra-chave “vulnerabilidade” (PDF)</a></li>
            <li class="list-group-item"><a href="" class="card-link">Uma Análise do perfil demográfico dos Engenheiros de Produção no Brasil (PDF)</a></li>
          </ul>

        </div>
      </div>
    </div>
  </div>
  
</template>

<style scoped>
#cropped-image {
  object-fit: cover;
  object-position: center center;
  height: 400px
}


.overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(29, 169, 122, 0.8);
}


</style>