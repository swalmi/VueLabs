
<template>
  <div class="about bg-gray-900 text-white rounded-lg p-8 max-w-xl mx-auto mt-12 shadow-lg">
    <h1 class="text-3xl font-bold mb-4">About ShoeStore</h1>
    <p class="mb-2">Created by [Your Name], for the ITI VueJS Course.</p>
    <p class="mb-4">ShoeStore is your destination for stylish, comfortable, and affordable footwear. Our curated collection features sneakers, boots, running shoes, and flip flops for every occasion. We believe in quality, value, and a seamless shopping experience. Browse our products, check out the latest deals, and enjoy fast delivery and excellent customer service!</p>
    <ul class="list-disc pl-6 mb-4">
      <li>Wide range of products</li>
      <li>Easy navigation and product details</li>
      <li>Live stock updates</li>
      <li>Secure checkout</li>
    </ul>
    <p>Thank you for visiting ShoeStore!</p>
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
  background: #1a202c;
  color: #fff;
}
</style>
