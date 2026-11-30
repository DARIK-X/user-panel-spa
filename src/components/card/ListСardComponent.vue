<script setup>

 defineProps({
   id: {type: Number, required: true},
   title: {type: String, required: true},
   price: {type: Number, required: true},
   created_at: {type: Date, required: true},
   user_id: {type: Object, required: true},
   category_id: {type: Object, required: false, default: null},
   text: {type: String, required: true},
  })

</script>

<template>
  <RouterLink
      :to="'/adverts/' + id"
      class="group flex flex-col justify-between rounded-xl border border-gray-200 bg-white p-6 shadow-sm transition duration-200 hover:-translate-y-1 hover:border-indigo-500 hover:shadow-md dark:border-gray-800 dark:bg-gray-900 dark:hover:border-indigo-400"
  >
    <div>
      <div class="mb-2 flex items-start justify-between gap-3">
        <h2 class="line-clamp-1 text-lg font-bold text-gray-900 transition group-hover:text-indigo-600 dark:text-white dark:group-hover:text-indigo-400">
          {{ title }}
        </h2>
        <span class="shrink-0 rounded-full bg-indigo-50 px-2.5 py-1 text-xs font-medium text-indigo-600 dark:bg-indigo-950 dark:text-indigo-300">
            {{ category_id?.name ?? 'Без категории' }}
          </span>
      </div>

      <p class="mb-4 line-clamp-3 text-sm leading-relaxed text-gray-600 dark:text-gray-400">
        {{ text }}
      </p>
    </div>

    <div class="border-t border-gray-100 pt-4 dark:border-gray-800">
      <div class="flex items-center justify-between">
          <span class="text-base font-semibold text-gray-900 dark:text-gray-100">
            {{ price }}$
          </span>
        <span class="text-xs text-gray-400 dark:text-gray-500">
            {{ created_at }}
          </span>
      </div>
    </div>
  </RouterLink>
</template>

<style scoped>

</style>