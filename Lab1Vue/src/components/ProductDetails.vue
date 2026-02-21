<template>
  <div class="details">
    <img :src="product.image" :alt="product.name" class="product-img" />
    <div class="info">
      <h2>{{ product.name }}</h2>
      <span v-if="product.badge" class="badge">{{ product.badge }}</span>
      <p>{{ product.description }}</p>
      <p class="price">
        <span v-if="product.discount">${{ product.price - product.discount }}</span>
        <span v-else>${{ product.price }}</span>
        <span v-if="product.discount" class="discount">(was ${{ product.price }})</span>
      </p>
      <p>Stock: {{ product.stock }}</p>
      <div class="tags">
        <span v-for="tag in product.tags" :key="tag" class="tag">{{ tag }}</span>
      </div>
      <button :disabled="product.stock === 0" @click="$emit('buy', product.id)" class="buy-btn">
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
.details {
  display: flex;
  gap: 2rem;
  margin: 2rem 0;
}
.product-img {
  width: 300px;
  height: 300px;
  object-fit: cover;
  border-radius: 8px;
}
.info {
  flex: 1;
}
.badge {
  background: #ff9800;
  color: #fff;
  padding: 0.2rem 0.5rem;
  border-radius: 4px;
  margin-left: 0.5rem;
}
.price {
  font-size: 1.5rem;
  font-weight: bold;
}
.discount {
  color: #888;
  text-decoration: line-through;
  margin-left: 0.5rem;
}
.tags {
  margin: 1rem 0;
}
.tag {
  background: #e0e0e0;
  border-radius: 4px;
  padding: 0.2rem 0.5rem;
  margin-right: 0.5rem;
}
.buy-btn {
  background: #43a047;
  color: #fff;
  padding: 0.7rem 1.5rem;
  border: none;
  border-radius: 4px;
  font-size: 1rem;
  cursor: pointer;
}
.buy-btn:disabled {
  background: #aaa;
  cursor: not-allowed;
}
</style>
