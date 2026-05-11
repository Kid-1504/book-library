<template>
  <nav>
    | <router-link to="/">Главная</router-link> |
    <router-link to="/books">Книги</router-link> |
  </nav>
  <div class="container">
    <router-view />
  </div>
</template>

<style>
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: Arial, sans-serif;
  background: #f5f5f5;
  color: #333;
}

nav {
  background: #4a90d9;
  padding: 12px 20px;
}

nav a {
  color: white;
  text-decoration: none;
  margin: 10px;
  font-size: 16px;
}

nav a:hover {
  text-decoration: underline;
}

.container {
  max-width: 800px;
  margin: 30px auto;
  background: white;
  padding: 24px;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}
</style>