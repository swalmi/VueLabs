<template>
    <div class="mx-auto text-4xl">Counter</div>
    <button class="btn btn-primary bg-blue-500 hover:bg-blue-700 text-white font-bold py-2 px-4 rounded"  @click="increment">
        +
    </button>
    <span class="mx-4 text-2xl">{{count}}</span>
    <button @click="decrement" class="btn btn-primary bg-blue-500 hover:bg-blue-700 text-white font-bold py-2 px-4 rounded">
        -
    </button>
</template>

<style scoped></style>

<script setup>
import { ref } from "vue";
let count = ref(0);
const increment = () => {
    count.value++;
    console.log(count);
    console.log(count.value);
}

const decrement = () => {
    count.value--;
    console.log(count);
}
</script>

