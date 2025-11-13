<script setup>
import SideBar from '@/components/SideBar.vue'
import SearchBar from '@/components/SearchBar.vue'
import MainBar from '@/components/MainBar.vue'
</script>

<template>
  <main>
    <div id="parent-container" class="md:flex w-screen h-screen">
      <SideBar />
      <div id="right-container" class="flex-1 flex flex-col">
        <SearchBar />

        <div id="main-content" class="md:grid md:grid-cols-3 lg:grid-cols-4 gap-4 p-4 bg-gray-200 w-full h-full overflow-y-auto">
          <MainBar />
        </div>

      </div>

    </div>
  </main>
</template>
