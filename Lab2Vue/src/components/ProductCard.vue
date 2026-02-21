
<template>
  <div class="card w-96 bg-base-200 shadow-xl">
    <figure><img :src="product.image" :alt="product.name" class="object-cover h-48 w-full" /></figure>
    <div class="card-body">
      <h3 class="card-title">{{ product.name }}
        <span v-if="product.badge" class="badge badge-accent ml-2">{{ product.badge }}</span>
      </h3>
      <p class="text-lg font-bold">${{ product.price }}</p>
      <div class="card-actions justify-end">
        <RouterLink :to="`/product/${product.id}`" class="btn btn-primary">View Product</RouterLink>
      </div>
    </div>
  </div>
</template>

<script setup>
import { onMounted, onUnmounted } from 'vue';
import { RouterLink } from 'vue-router';
const props = defineProps({ product: Object });
onMounted(() => { console.log('ProductCard mounted'); });
onUnmounted(() => { console.log('ProductCard unmounted'); });
</script>


<style scoped>
.card {
  margin: 0 auto 1rem auto;
}
</style>
