

<template>
  <div class="carousel w-full rounded-box">
    <div v-for="(product, idx) in products" :key="product.id" :id="`slide${idx+1}`" class="carousel-item w-full">
      <img :src="product.image" class="w-full rounded-box object-cover h-56" :alt="product.name" />
      <div class="absolute bottom-4 left-4 bg-base-200 bg-opacity-80 rounded px-4 py-2">
        <span class="text-lg font-bold">{{ product.name }}</span>
      </div>
    </div>
  </div>
</template>

onMounted(() => { console.log('CarouselBanner mounted'); });
onUnmounted(() => { console.log('CarouselBanner unmounted'); });

<script setup>
import { onMounted, onUnmounted } from 'vue';
const props = defineProps({ products: Array });
onMounted(() => { console.log('CarouselBanner mounted'); });
onUnmounted(() => { console.log('CarouselBanner unmounted'); });
</script>


<style scoped>
.carousel {
  margin-bottom: 2rem;
}
</style>
