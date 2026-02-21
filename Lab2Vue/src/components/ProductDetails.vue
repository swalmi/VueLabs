

<template>
  <div class="card bg-base-200 shadow-xl mx-auto max-w-2xl">
    <figure><img :src="product.image" :alt="product.name" class="object-cover h-64 w-full rounded-box" /></figure>
    <div class="card-body">
      <h2 class="card-title text-white">{{ product.name }}
        <span v-if="product.badge" class="badge badge-accent ml-2">{{ product.badge }}</span>
      </h2>
      <p class="desc text-gray-300">{{ product.description }}</p>
      <p class="price">
        <span v-if="product.discount" class="discounted text-success">${{ product.price - product.discount }}</span>
        <span v-else>${{ product.price }}</span>
        <span v-if="product.discount" class="discount text-gray-400">(was ${{ product.price }})</span>
      </p>
      <p class="stock">Stock: <span :class="{'text-error': product.stock === 0}">{{ product.stock }}</span></p>
      <div class="tags">
        <span v-for="tag in product.tags" :key="tag" class="badge badge-outline badge-warning mr-2">{{ tag }}</span>
      </div>
      <button :disabled="product.stock === 0" @click="$emit('buy', product.id)" class="btn btn-success mt-4">
        <span v-if="product.stock === 0">Out of Stock</span>
        <span v-else>Buy Now</span>
      </button>
    </div>
  </div>
</template>

<script setup>
import { onMounted, onUnmounted } from 'vue';
const props = defineProps({ product: Object });
onMounted(() => { console.log('ProductDetails mounted'); });
onUnmounted(() => { console.log('ProductDetails unmounted'); });
</script>



<style scoped>
.card {
  margin: 2rem auto;
}
</style>
