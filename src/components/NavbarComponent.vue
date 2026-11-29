<script setup>
import { ref, onMounted } from 'vue'

const isMobileMenuOpen = ref(false)
const isDark = ref(false)

// Логика переключения темы
const toggleTheme = () => {
  isDark.value = !isDark.value
  updateThemeClass()
}

const updateThemeClass = () => {
  if (isDark.value) {
    document.documentElement.classList.add('dark')
    localStorage.setItem('theme', 'dark')
  } else {
    document.documentElement.classList.remove('dark')
    localStorage.setItem('theme', 'light')
  }
}

// Проверяем тему при загрузке страницы
onMounted(() => {
  const savedTheme = localStorage.getItem('theme')
  const prefersDark = window.matchMedia('(prefers-color-scheme: dark)').matches

  if (savedTheme === 'dark' || (!savedTheme && prefersDark)) {
    isDark.value = true
  }
  updateThemeClass()
})
</script>

<template>
  <header class="sticky top-0 z-50 w-full border-b border-gray-200 bg-white/80 backdrop-blur-md transition-colors duration-300 dark:border-gray-800 dark:bg-gray-900/80">
    <div class="mx-auto flex h-16 max-w-7xl items-center justify-between px-4 sm:px-6 lg:px-8">

      <!-- Логотип / Название проекта -->
      <RouterLink
          to="/"
          class="text-xl font-bold tracking-tight text-gray-900 dark:text-white"
      >
        Adverts<span class="text-indigo-600 dark:text-indigo-400">App</span>
      </RouterLink>

      <!-- Десктопное меню -->
      <nav class="hidden md:flex md:items-center md:gap-8">
        <RouterLink
            to="/"
            class="text-sm font-medium text-gray-600 transition hover:text-indigo-600 dark:text-gray-300 dark:hover:text-indigo-400"
            exact-active-class="!text-indigo-600 dark:!text-indigo-400 font-semibold"
        >
          Home
        </RouterLink>

        <RouterLink
            to="/user/adverts"
            class="text-sm font-medium text-gray-600 transition hover:text-indigo-600 dark:text-gray-300 dark:hover:text-indigo-400"
            active-class="!text-indigo-600 dark:!text-indigo-400 font-semibold"
        >
          My Adverts
        </RouterLink>

        <RouterLink
            to="/profile"
            class="text-sm font-medium text-gray-600 transition hover:text-indigo-600 dark:text-gray-300 dark:hover:text-indigo-400"
            active-class="!text-indigo-600 dark:!text-indigo-400 font-semibold"
        >
          My Profile
        </RouterLink>
      </nav>

      <!-- Правая часть: Кнопка создания + Тема + Бургер -->
      <div class="flex items-center gap-3">
        <!-- Выделил Create Advert как главную кнопку (CTA) -->
        <RouterLink
            to="/adverts/create"
            class="hidden sm:inline-flex items-center justify-center rounded-lg bg-indigo-600 px-4 py-2 text-sm font-medium text-white shadow-sm transition hover:bg-indigo-500 focus:outline-none focus:ring-2 focus:ring-indigo-500 focus:ring-offset-2 dark:bg-indigo-500 dark:hover:bg-indigo-400 dark:focus:ring-offset-gray-900"
        >
          + Create Advert
        </RouterLink>

        <!-- Кнопка переключения темы -->
        <button
            @click="toggleTheme"
            type="button"
            class="rounded-lg p-2 text-gray-500 transition hover:bg-gray-100 focus:outline-none dark:text-gray-400 dark:hover:bg-gray-800"
            aria-label="Toggle Dark Mode"
        >
          <!-- Иконка Солнца (показываем в темной теме) -->
          <svg v-if="isDark" class="h-5 w-5 text-amber-400" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
            <path stroke-linecap="round" stroke-linejoin="round" d="M12 3v1m0 16v1m9-9h-1M4 12H3m15.364 6.364l-.707-.707M6.343 6.343l-.707-.707m12.728 0l-.707.707M6.343 17.657l-.707.707M16 12a4 4 0 11-8 0 4 4 0 018 0z" />
          </svg>
          <!-- Иконка Луны (показываем в светлой теме) -->
          <svg v-else class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
            <path stroke-linecap="round" stroke-linejoin="round" d="M20.354 15.354A9 9 0 018.646 3.646 9.003 9.003 0 0012 21a9.003 9.003 0 008.354-5.646z" />
          </svg>
        </button>

        <!-- Кнопка мобильного меню (Бургер) -->
        <button
            @click="isMobileMenuOpen = !isMobileMenuOpen"
            type="button"
            class="inline-flex items-center justify-center rounded-lg p-2 text-gray-500 hover:bg-gray-100 focus:outline-none md:hidden dark:text-gray-400 dark:hover:bg-gray-800"
        >
          <svg v-if="!isMobileMenuOpen" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
            <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16" />
          </svg>
          <svg v-else class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
            <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>
      </div>
    </div>

    <!-- Выпадающее мобильное меню -->
    <div v-show="isMobileMenuOpen" class="border-t border-gray-200 bg-white px-4 pb-4 pt-2 md:hidden dark:border-gray-800 dark:bg-gray-900">
      <nav class="flex flex-col space-y-2">
        <RouterLink
            @click="isMobileMenuOpen = false"
            to="/"
            class="rounded-lg px-3 py-2 text-base font-medium text-gray-700 hover:bg-gray-100 dark:text-gray-200 dark:hover:bg-gray-800"
            exact-active-class="bg-indigo-50 text-indigo-600 dark:bg-gray-800 dark:text-indigo-400"
        >
          Home
        </RouterLink>

        <RouterLink
            @click="isMobileMenuOpen = false"
            to="/user/adverts"
            class="rounded-lg px-3 py-2 text-base font-medium text-gray-700 hover:bg-gray-100 dark:text-gray-200 dark:hover:bg-gray-800"
            active-class="bg-indigo-50 text-indigo-600 dark:bg-gray-800 dark:text-indigo-400"
        >
          My Adverts
        </RouterLink>

        <RouterLink
            @click="isMobileMenuOpen = false"
            to="/profile"
            class="rounded-lg px-3 py-2 text-base font-medium text-gray-700 hover:bg-gray-100 dark:text-gray-200 dark:hover:bg-gray-800"
            active-class="bg-indigo-50 text-indigo-600 dark:bg-gray-800 dark:text-indigo-400"
        >
          My Profile
        </RouterLink>

        <RouterLink
            @click="isMobileMenuOpen = false"
            to="/adverts/create"
            class="mt-2 block w-full rounded-lg bg-indigo-600 px-3 py-2 text-center text-base font-medium text-white hover:bg-indigo-500 dark:bg-indigo-500"
        >
          + Create Advert
        </RouterLink>
      </nav>
    </div>
  </header>
</template>