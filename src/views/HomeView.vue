<template>
  <div>
    <h1>Главная страница</h1>
    
    <div class="example-block">
      <h2>Пример отправки текста через emit</h2>
      <ChildComponent @send-text="Text" />
      <p v-if="receivedText">Полученный текст: {{ receivedText }}</p>
    </div>

  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import ChildComponent from '../components/ChildComponent.vue'

const receivedText = ref('')
const dataFetch = ref([])
const num = ref(3) // лимит записей

// Обработчик emit
const Text = (text) => {
  receivedText.value = text
}

</script>

<style scoped>
.example-block {
  margin: 10px 0;
  padding: 20px;
  border: 1px solid #ddd;
  border-radius: 8px;
}
</style>