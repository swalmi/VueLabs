<template>
  <nav class="navbar">
    <RouterLink to="/">Home</RouterLink>
    <RouterLink :to="`/product/1`">Product</RouterLink>
    <RouterLink to="/about">About</RouterLink>
    <span class="stock-counter">Stock: {{ totalStock }}</span>
  </nav>
</template>

<script setup>
import { onMounted, onUnmounted, computed } from 'vue';
import { RouterLink } from 'vue-router';
const props = defineProps({ products: Array });
const totalStock = computed(() => props.products.reduce((sum, p) => sum + p.stock, 0));
onMounted(() => { console.log('NavBar mounted'); });
onUnmounted(() => { console.log('NavBar unmounted'); });
</script>

<style scoped>
.navbar {
  display: flex;
  gap: 1.5rem;
  align-items: center;
  padding: 1rem;
  background: #eee;
}
.stock-counter {
  margin-left: auto;
  font-weight: bold;
}
</style>
