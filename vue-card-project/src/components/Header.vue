<script setup>
import profileImage from '../assets/IMG-20251102-WA0071.jpg'
</script>

<template>
<header class="bg-blue-100 p-6 flex justify-center">
    <div class="flex flex-col items-center">
    <img :src="profileImage" alt="Picture" 
    class="rounded-full w-40 h-40 object-cover" />
    <h2 class="text-2xl font-bold text-gray-800 mb-1 p-3 ">Ansu Konneh</h2>
    <p class="p--2 text-base italic"> I am learning how to be a web dev</p>
    </div>
</header>
</template>

<style scoped>
</style>