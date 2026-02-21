

<template>
  <div class="container mx-auto mt-8">
    <div class="flex flex-col md:flex-row gap-8 mb-8">
      <div class="flex-1">
        <CarouselComponent />
      </div>
      <div class="flex-1">
        <div class="card bg-base-100 w-full shadow-lg p-6 flex flex-col justify-center">
          <h2 class="card-title text-2xl mb-2">Welcome to ShoeStore!</h2>
          <p class="mb-4">Browse our curated collection of stylish and comfortable footwear. Find your perfect pair for any occasion!</p>
          <ul class="list-disc pl-6 mb-4">
            <li>Quality shoes for all seasons</li>
            <li>Live stock updates</li>
            <li>Easy navigation and checkout</li>
          </ul>
        </div>
      </div>
    </div>
    <div class="grid grid-cols-1 md:grid-cols-3 lg:grid-cols-3 gap-6 mt-8">
      <CardComponent v-for="product in products" :key="product.id" :product="product" />
    </div>
  </div>
</template>

defineProps({ products: Array });
onMounted(() => {
  console.log(`HomeView mounted — ${products.length} products loaded`);
});
onUnmounted(() => {
  console.log('HomeView unmounted');
});

<script setup>
import { onMounted, onUnmounted } from 'vue';
import CarouselComponent from '../components/CarouselComponent.vue';
import CardComponent from '../components/CardComponent.vue';
defineProps({ products: Array });
onMounted(() => {
  console.log(`HomeView mounted — ${products.length} products loaded`);
});
onUnmounted(() => {
  console.log('HomeView unmounted');
});
</script>


<style scoped>
.container {
  padding: 0 1rem;
}
</style>
