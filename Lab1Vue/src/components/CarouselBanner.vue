<template>
  <div class="carousel">
    <div class="slide"><img src="https://via.placeholder.com/800x200?text=Banner+1" alt="Banner 1" /></div>
    <div class="slide"><img src="https://via.placeholder.com/800x200?text=Banner+2" alt="Banner 2" /></div>
    <div class="slide"><img src="https://via.placeholder.com/800x200?text=Banner+3" alt="Banner 3" /></div>
  </div>
</template>

<script setup>
import { onMounted, onUnmounted } from 'vue';
onMounted(() => { console.log('CarouselBanner mounted'); });
onUnmounted(() => { console.log('CarouselBanner unmounted'); });
</script>

<style scoped>
.carousel {
  display: flex;
  overflow-x: auto;
  gap: 1rem;
  margin-bottom: 2rem;
}
.slide img {
  width: 800px;
  height: 200px;
  object-fit: cover;
  border-radius: 8px;
}
</style>
