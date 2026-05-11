<template>
  <li class="book-item">
    <router-link :to="'/books/' + book.id">{{ book.title }}</router-link>
    <span> — {{ book.author }} ({{ book.category }})</span>
  </li>
</template>

<script>
export default {
  props: ['book']
}
</script>

<style scoped>
.book-item {
  padding: 10px 0;
  border-bottom: 1px solid #eee;
}

.book-item a {
  color: #4a90d9;
  text-decoration: none;
  font-weight: bold;
}

.book-item a:hover {
  text-decoration: underline;
}
</style>