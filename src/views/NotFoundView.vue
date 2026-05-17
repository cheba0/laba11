<template>
  <div>
    <h1>404 — Страница не найдена</h1>
    <p>Извините, такой страницы не существует.</p>
    <RouterLink to="/">Вернуться на главную</RouterLink>
  </div>
</template>

<script setup>
import { RouterLink } from 'vue-router'
</script>

<style scoped>
h1 {
  color: red;
}
</style>