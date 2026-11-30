<script setup>

</script>

<template>
  <div
      class="grid grid-cols-1 gap-6 md:grid-cols-2 lg:grid-cols-3"
  >
    <div
        v-for="n in 6"
        :key="n"
        class="h-52 animate-pulse rounded-xl border border-gray-200 bg-white p-6 dark:border-gray-800 dark:bg-gray-900"
    >
      <div class="mb-4 h-5 w-2/3 rounded bg-gray-200 dark:bg-gray-800"></div>
      <div class="mb-2 h-4 w-full rounded bg-gray-200 dark:bg-gray-800"></div>
      <div class="mb-6 h-4 w-4/5 rounded bg-gray-200 dark:bg-gray-800"></div>
      <div class="mt-auto flex justify-between">
        <div class="h-5 w-20 rounded bg-gray-200 dark:bg-gray-800"></div>
        <div class="h-5 w-24 rounded bg-gray-200 dark:bg-gray-800"></div>
      </div>
    </div>
  </div>
</template>

<style scoped>

</style>