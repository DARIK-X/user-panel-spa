<script setup>
import { onMounted, ref } from "vue"
import { advertsApi } from "../api/advertsApi.js"
import ContainerCardsComponent from "../components/card/ContainerCardsComponent.vue";
import NoCardComponent from "../components/card/NoCardComponent.vue";
import LoadingCardComponent from "../components/card/LoadingCardComponent.vue";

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
<!--  Загрузка карт-->
  <LoadingCardComponent v-if="isLoading"/>
<!-- когда карта нету или сервер не работает-->
  <NoCardComponent v-else-if="adverts.length === 0" />
<!-- Список карт если все успешно-->
  <ContainerCardsComponent v-else :adverts="adverts" />

</template>