
<template>
  <div class="navbar bg-base-200 shadow-lg">
    <div class="flex-1">
      <RouterLink to="/" class="btn btn-ghost text-xl">ShoeStore</RouterLink>
    </div>
    <div class="flex-none gap-2">
      <RouterLink to="/" class="btn btn-ghost">Home</RouterLink>
      <RouterLink :to="`/product/1`" class="btn btn-ghost">Product</RouterLink>
      <RouterLink to="/about" class="btn btn-ghost">About</RouterLink>
      <div class="indicator">
        <span class="indicator-item badge badge-primary">{{ totalStock }}</span>
        <span class="btn btn-outline">Stock</span>
      </div>
    </div>
  </div>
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
  padding: 0.5rem 2rem;
}
</style>
