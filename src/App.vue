<template>
  <div class="container">
    <nav>
      <RouterLink to="/">Главная</RouterLink>
      <RouterLink to="/about">О нас</RouterLink>
      <RouterLink to="/contacts">Контакты</RouterLink>
    </nav>

    
    <main class="main-content">
      <RouterView />
    </main>
  </div>
</template>

<script setup>
import { RouterLink, RouterView } from 'vue-router'
</script>

<style>
body {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  background-color: #f5f5f5;
  color: #333;
}

nav {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  display: flex;
  gap: 20px;
  padding: 15px 20px;
  background: #42b883;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
  z-index: 1000;
}

nav a {
  text-decoration: none;
  color: white;
  padding: 8px 16px;
  border-radius: 4px;
  transition: background 0.3s;
}

nav a:hover {
  background: #359268;
}

nav a.router-link-active {
  background: white;
  color: #42b883;
  font-weight: bold;
}

.main-content {
  margin-top: 30px;
  padding: 20px;
}

h1 {
  color: #42b883;
  margin-bottom: 20px;
  font-size: 28px;
}

h2 {
  color: #333;
  margin: 20px 0 15px 0;
  font-size: 22px;
}

h3 {
  color: #555;
  margin: 15px 0 10px 0;
}

p {
  line-height: 1.6;
  margin-bottom: 10px;
}

button {
  background: #42b883;
  color: white;
  border: none;
  padding: 10px 20px;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
  transition: background 0.3s;
}

button:hover {
  background: #359268;
}

input {
  padding: 10px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 14px;
  margin-right: 10px;
}

input:focus {
  outline: none;
  border-color: #42b883;
}

a {
  color: #42b883;
  text-decoration: none;
}

a:hover {
  text-decoration: underline;
}
</style>
