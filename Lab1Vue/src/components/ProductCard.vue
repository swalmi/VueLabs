<template>
  <div class="card">
    <img :src="product.image" :alt="product.name" class="product-img" />
    <div class="card-content">
      <h3>{{ product.name }}</h3>
      <span v-if="product.badge" class="badge">{{ product.badge }}</span>
      <p class="price">${{ product.price }}</p>
      <RouterLink :to="`/product/${product.id}`" class="view-btn">View Product</RouterLink>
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
  border: 1px solid #ddd;
  border-radius: 8px;
  padding: 1rem;
  background: #fff;
  display: flex;
  flex-direction: column;
  align-items: center;
}
.product-img {
  width: 200px;
  height: 200px;
  object-fit: cover;
  border-radius: 8px;
}
.badge {
  background: #ff9800;
  color: #fff;
  padding: 0.2rem 0.5rem;
  border-radius: 4px;
  margin-left: 0.5rem;
}
.price {
  font-size: 1.2rem;
  font-weight: bold;
}
.view-btn {
  margin-top: 1rem;
  background: #1976d2;
  color: #fff;
  padding: 0.5rem 1rem;
  border-radius: 4px;
  text-decoration: none;
}
</style>
