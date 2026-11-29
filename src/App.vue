<script setup>
import NavbarComponent from './components/NavbarComponent.vue'
</script>

<template>
  <div class="min-h-screen w-full bg-gray-50 text-gray-900
   transition-colors duration-300 dark:bg-gray-950 dark:text-gray-100">
    <NavbarComponent />
    <main class="mx-auto w-full max-w-7xl px-4 py-6 sm:px-6 lg:px-8">
      <RouterView />
    </main>
  </div>
</template>