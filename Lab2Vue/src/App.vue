

<script setup lang="ts">
import { ref } from 'vue';
import { RouterView } from 'vue-router';

// @ts-ignore
import NavBar from './components/NavBar.vue';



const products = ref([
  {
    id: 1,
    name: 'Cozy Sneakers',
    description: 'High-quality sneakers that go with everything you wear.',
    image: 'https://as1.ftcdn.net/v2/jpg/06/10/27/02/1000_F_610270204_4caPs2ahuPak18PVqDgXU38eb4Wz8Nnu.jpg',
    badge: 'NEW',
    price: 120,
    discount: 20,
    stock: 10,
    tags: ['Fashion', 'Casual', 'Sport']
  },
  {
    id: 2,
    name: 'Running Shoes',
    description: 'Built for speed and comfort on any terrain.',
    image: 'https://images.unsplash.com/photo-1542291026-7eec264c27ff?fm=jpg&q=60&w=3000&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxzZWFyY2h8Mnx8c2hvZXN8ZW58MHx8MHx8fDA%3D',
    badge: '',
    price: 90,
    discount: 10,
    stock: 5,
    tags: ['Sport', 'Running']
  },
  {
    id: 3,
    name: 'Casual Boots',
    description: 'Rugged boots for everyday adventures.',
    image: 'https://as1.ftcdn.net/v2/jpg/06/10/27/02/1000_F_610270204_4caPs2ahuPak18PVqDgXU38eb4Wz8Nnu.jpg',
    badge: 'SALE',
    price: 150,
    discount: 0,
    stock: 8,
    tags: ['Casual', 'Winter']
  },
  {
    id: 4,
    name: 'Flip Flops',
    description: 'Light and breezy for sunny days.',
    image: 'https://images.unsplash.com/photo-1542291026-7eec264c27ff?fm=jpg&q=60&w=3000&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxzZWFyY2h8Mnx8c2hvZXN8ZW58MHx8MHx8fDA%3D',
    badge: '',
    price: 30,
    discount: 50,
    stock: 20,
    tags: ['Summer', 'Casual']
  },
  {
    id: 5,
    name: 'Classic Loafers',
    description: 'Timeless loafers for work and play.',
    image: 'https://as1.ftcdn.net/v2/jpg/06/10/27/02/1000_F_610270204_4caPs2ahuPak18PVqDgXU38eb4Wz8Nnu.jpg',
    badge: '',
    price: 80,
    discount: 0,
    stock: 12,
    tags: ['Classic', 'Work']
  },
  {
    id: 6,
    name: 'Sport Trainers',
    description: 'Perfect for gym and outdoor activities.',
    image: 'https://images.unsplash.com/photo-1542291026-7eec264c27ff?fm=jpg&q=60&w=3000&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxzZWFyY2h8Mnx8c2hvZXN8ZW58MHx8MHx8fDA%3D',
    badge: '',
    price: 110,
    discount: 15,
    stock: 7,
    tags: ['Sport', 'Gym']
  },
  {
    id: 7,
    name: 'Winter Boots',
    description: 'Stay warm and stylish in winter.',
    image: 'https://as1.ftcdn.net/v2/jpg/06/10/27/02/1000_F_610270204_4caPs2ahuPak18PVqDgXU38eb4Wz8Nnu.jpg',
    badge: 'SALE',
    price: 140,
    discount: 30,
    stock: 6,
    tags: ['Winter', 'Boots']
  },
  {
    id: 8,
    name: 'Sandals',
    description: 'Comfortable sandals for summer.',
    image: 'https://images.unsplash.com/photo-1542291026-7eec264c27ff?fm=jpg&q=60&w=3000&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxzZWFyY2h8Mnx8c2hvZXN8ZW58MHx8MHx8fDA%3D',
    badge: '',
    price: 40,
    discount: 5,
    stock: 18,
    tags: ['Summer', 'Sandals']
  },
  {
    id: 9,
    name: 'Slip-ons',
    description: 'Easy to wear slip-ons for daily use.',
    image: 'https://as1.ftcdn.net/v2/jpg/06/10/27/02/1000_F_610270204_4caPs2ahuPak18PVqDgXU38eb4Wz8Nnu.jpg',
    badge: '',
    price: 60,
    discount: 0,
    stock: 14,
    tags: ['Casual', 'Slip-on']
  }
]);

function handleBuy(productId: number) {
  const product = products.value.find(p => p.id === productId);
  if (product && product.stock > 0) {
    product.stock--;
  }
}
</script>


<template>
  <div class="min-h-screen bg-base-300 flex flex-col">
    <NavBar :products="products" />
    <div class="flex-1">
      <RouterView :products="products" @buy="handleBuy" />
    </div>
    <footer class="footer bg-base-200 text-base-content p-10 mt-8">
      <nav>
        <h6 class="footer-title">Services</h6>
        <a class="link link-hover">Branding</a>
        <a class="link link-hover">Design</a>
        <a class="link link-hover">Marketing</a>
        <a class="link link-hover">Advertisement</a>
      </nav>
      <nav>
        <h6 class="footer-title">Company</h6>
        <a class="link link-hover">About us</a>
        <a class="link link-hover">Contact</a>
        <a class="link link-hover">Jobs</a>
        <a class="link link-hover">Press kit</a>
      </nav>
      <nav>
        <h6 class="footer-title">Legal</h6>
        <a class="link link-hover">Terms of use</a>
        <a class="link link-hover">Privacy policy</a>
        <a class="link link-hover">Cookie policy</a>
      </nav>
    </footer>
  </div>
</template>

<style scoped></style>
