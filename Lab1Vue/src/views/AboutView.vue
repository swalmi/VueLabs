<template>
  <div class="about">
    <h1>About This Store</h1>
    <p>Created by [Your Name], VueJS Course, ITI.</p>
    <p>This store offers a curated selection of stylish and comfortable footwear for every occasion. Explore our products and enjoy a seamless shopping experience!</p>
  </div>
</template>

<script setup>
import { onMounted, onUnmounted } from 'vue';
onMounted(() => {
  console.log('AboutView mounted');
});
onUnmounted(() => {
  console.log('AboutView unmounted');
});
</script>

<style scoped>
.about {
  max-width: 600px;
  margin: 2rem auto;
  padding: 2rem;
  background: #f9f9f9;
  border-radius: 8px;
}
</style>
