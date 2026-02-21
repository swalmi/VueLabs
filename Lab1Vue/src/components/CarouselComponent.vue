<template>
    <div class="carousel rounded-box ">
  <div v-for="img in carouselImages" class="carousel-item">           
    <img 
      :src="img.src"
      :class="img.class" />
  </div> 

</div>
<button class="btn btn-primary mt-4" @click="addImage">
  Add Image </button>
</template>
 

<style scoped></style>
<script setup>
import { ref } from 'vue';

const carouselImages = ref([
  {
    src: 'https://img.daisyui.com/images/stock/photo-1559703248-dcaaec9fab78.webp',
    class: 'w-full'
  },
  {
    src: 'https://img.daisyui.com/images/stock/photo-1565098772267-60af42b81ef2.webp',
    class: 'w-full'
  },
  {
    src: 'https://img.daisyui.com/images/stock/photo-1572635148818-ef6fd45eb394.webp',
    class: 'w-full'
  },
  {
    src: 'https://img.daisyui.com/images/stock/photo-1494253109108-2e30c049369b.webp',
    class: 'w-full'
  },
  {
    src: 'https://img.daisyui.com/images/stock/photo-1550258987-190a2d41a8ba.webp',
    class: 'w-full'
  },
  {
    src: 'https://img.daisyui.com/images/stock/photo-1559181567-c3190ca9959b.webp',
    class: 'w-full'
  },
  {
    src: 'https://img.daisyui.com/images/stock/photo-1601004890684-d8cbf643f5f2.webp',
    class: 'w-full'
  },
    {
  
    src: 'https://img.daisyui.com/images/stock/photo-1559181567-c3190ca9959b.webp',
    class: 'w-full'
  },
  {
  
    src: 'https://img.daisyui.com/images/stock/photo-1559181567-c3190ca9959b.webp',
    class: 'w-full'
  },
    {
  
    src: 'https://img.daisyui.com/images/stock/photo-1559181567-c3190ca9959b.webp',
    class: 'w-full'
  },
    {
  
    src: 'https://img.daisyui.com/images/stock/photo-1559181567-c3190ca9959b.webp',
    class: 'w-full'
  }
  
]);


const addImage = () => {
  carouselImages.value.push({
    src: 'https://img.daisyui.com/images/stock/photo-1565098772267-60af42b81ef2.webp',
    class: 'w-full'
  });
}
</script>