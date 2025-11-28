<script setup>
import { RouterLink, RouterView } from 'vue-router'
</script>

<template>
  <header>
      <nav class="navbar">
        <RouterLink to="/">Home</RouterLink>
        <RouterLink to="/about">About</RouterLink>
      </nav>
  </header>
  <RouterView />
</template>

<style scoped>
.navbar {
  display: flex;
  gap: 20px;
  padding: 20px;
  background-color: #eccd03;
}
.navbar a {
  text-decoration: none;
  color: #333;
  font-weight: bold;
}
.navbar a.router-link-active {
  color: #000;
}
</style>
