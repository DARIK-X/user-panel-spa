<script setup>
import { onMounted, ref } from "vue"
import { advertsApi } from "../api/advertsApi.js"

const adverts = ref([])
const isLoading = ref(true)

async function loadAdverts() {
  try {
    adverts.value = await advertsApi.getList()
  } catch (err) {
    console.error(err)
  } finally {
    isLoading.value = false
  }
}

onMounted(() => {
  loadAdverts()
})
</script>

<template>
  <!-- Состояние загрузки (скелетоны) -->
  <div
      v-if="isLoading"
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

  <!-- Пустой список -->
  <div
      v-else-if="adverts.length === 0"
      class="rounded-xl border border-dashed border-gray-300 p-12 text-center text-gray-500 dark:border-gray-700 dark:text-gray-400"
  >
    Объявлений пока нет
  </div>

  <!-- Список карточек -->
  <div
      v-else
      class="grid grid-cols-1 gap-6 md:grid-cols-2 lg:grid-cols-3"
  >
    <RouterLink
        v-for="value in adverts"
        :key="value.id"
        :to="'/adverts/' + value.id"
        class="group flex flex-col justify-between rounded-xl border border-gray-200 bg-white p-6 shadow-sm transition duration-200 hover:-translate-y-1 hover:border-indigo-500 hover:shadow-md dark:border-gray-800 dark:bg-gray-900 dark:hover:border-indigo-400"
    >
      <div>
        <div class="mb-2 flex items-start justify-between gap-3">
          <h2 class="line-clamp-1 text-lg font-bold text-gray-900 transition group-hover:text-indigo-600 dark:text-white dark:group-hover:text-indigo-400">
            {{ value.title }}
          </h2>
          <span class="shrink-0 rounded-full bg-indigo-50 px-2.5 py-1 text-xs font-medium text-indigo-600 dark:bg-indigo-950 dark:text-indigo-300">
            {{ value.category_id?.name ?? 'Без категории' }}
          </span>
        </div>

        <p class="mb-4 line-clamp-3 text-sm leading-relaxed text-gray-600 dark:text-gray-400">
          {{ value.text }}
        </p>
      </div>

      <div class="border-t border-gray-100 pt-4 dark:border-gray-800">
        <div class="flex items-center justify-between">
          <span class="text-base font-semibold text-gray-900 dark:text-gray-100">
            {{ value.price }}$
          </span>
          <span class="text-xs text-gray-400 dark:text-gray-500">
            {{ value.created_at }}
          </span>
        </div>
      </div>
    </RouterLink>
  </div>
</template>