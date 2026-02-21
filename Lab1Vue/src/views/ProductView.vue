<template>
  <div v-if="product">
    <ProductDetails :product="product" @buy="handleBuy" />
    <h2>Related Products</h2>
    <div class="product-grid">
      <ProductCard v-for="p in relatedProducts" :key="p.id" :product="p" />
    </div>
  </div>
  <div v-else>
    <p>Product not found.</p>
  </div>
</template>

<script setup>
import { onMounted, onUnmounted, computed } from 'vue';
import { useRoute } from 'vue-router';
import ProductDetails from '../components/ProductDetails.vue';
import ProductCard from '../components/ProductCard.vue';

const props = defineProps({
  products: Array
});
const emit = defineEmits(['buy']);
const route = useRoute();

const productId = computed(() => Number(route.params.id));
const product = computed(() => props.products.find(p => p.id === productId.value));
const relatedProducts = computed(() => props.products.filter(p => p.id !== productId.value));

function handleBuy(id) {
  emit('buy', id);
}

onMounted(() => {
  console.log(`ProductView mounted for ID: ${productId.value}`);
});
onUnmounted(() => {
  console.log('ProductView unmounted');
});
</script>

<style scoped>
.product-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 1rem;
  margin-top: 2rem;
}
</style>
