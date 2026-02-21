<template>
  <div>
    <CarouselBanner />
    <div class="product-grid">
      <ProductCard v-for="product in products" :key="product.id" :product="product" />
    </div>
  </div>
</template>

<script setup>
import { onMounted, onUnmounted } from 'vue';
import CarouselBanner from '../components/CarouselBanner.vue';
import ProductCard from '../components/ProductCard.vue';

defineProps({ products: Array });

onMounted(() => {
  console.log(`HomeView mounted — ${products.length} products loaded`);
});
onUnmounted(() => {
  console.log('HomeView unmounted');
});
</script>

<style scoped>
.product-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 1rem;
  margin-top: 2rem;
}
</style>
