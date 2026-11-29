
<script setup>
  import {useAuthStore} from "../store/AuthStore.js";
  import {useRouter} from "vue-router";

  const authStore = useAuthStore();
  const router = useRouter();

  async function logout() {
    await authStore.logout();
    router.push('/');
  }
</script>

<template>
  <div v-if="!authStore.isAuthenticated" class="btn-container">
    <RouterLink class="btn btn-green" to="/login">Войти</RouterLink>
    <RouterLink class="btn btn-blue" to="/register">Регистрация</RouterLink>
  </div>
  <div v-else class="btn-container">
    <button @click="logout" class="btn btn-red" >Выйти</button>
  </div>
</template>
<style scoped>

</style>