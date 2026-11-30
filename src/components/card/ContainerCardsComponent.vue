<script setup>
  import ListArdComponent from "./ListСardComponent.vue"
  import {ref} from "vue";
  defineProps({
    adverts: {type:Array, required: true},
  })
</script>
<template>
  <div class="grid grid-cols-1 gap-6 md:grid-cols-2 lg:grid-cols-3">
      <ListArdComponent v-for="advert in adverts"
      :key="advert.id" :id="advert.id" :title="advert.title" :price="advert.price"
      :created_at="advert.created_at" :category_id="advert.category_id"
      :user_id="advert.user_id" :text="advert.text"
      ></ListArdComponent>
  </div>
</template>
<style scoped>

</style>