<template>
  <div>
    <input 
      v-model="inputText" 
      type="text" 
      placeholder="Введите текст"
    />
    <button @click="sendText">Отправить текст родителю</button>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const inputText = ref('')

const emit = defineEmits(['sendText'])

const sendText = () => {
  if (inputText.value.trim()) {
    emit('sendText', inputText.value)
    inputText.value = ''
  }
}
</script>

<style scoped>
input {
  padding: 8px;
  margin-right: 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
}
button {
  padding: 8px 16px;
  background: #42b883;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}
button:hover {
  background: #359268;
}
</style>