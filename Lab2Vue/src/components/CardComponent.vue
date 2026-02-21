
<template>
<div class="card bg-base-100 w-96 shadow-sm">
  <figure>
    <img :src="product.image" :alt="product.name" />
  </figure>
  <div class="card-body">
    <h2 class="card-title">
      {{ product.name }}
      <div v-if="product.badge" class="badge badge-secondary">{{ product.badge }}</div>
    </h2>
    <p>{{ product.description }}</p>
    <div class="card-actions justify-end">
      <div v-for="tag in product.tags" :key="tag" class="badge badge-outline">{{ tag }}</div>
      <RouterLink :to="`/product/${product.id}`" class="btn btn-primary ml-2">View Product</RouterLink>
    </div>
  </div>
</div>
</template>

<style scoped></style>


<script setup>
import { RouterLink } from 'vue-router';
const props = defineProps({ product: Object });
</script>
