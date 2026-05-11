<template>
  <div class="book-detail">
    <h2>{{ book.title }}</h2>
    <p><strong>Автор:</strong> {{ book.author }}</p>
    <p><strong>Категория:</strong> {{ book.category }}</p>
  </div>
</template>

<script>
export default {
  props: ['book']
}
</script>

<style scoped>
.book-detail h2 {
  margin-bottom: 12px;
}

.book-detail p {
  margin-bottom: 8px;
  font-size: 16px;
}
</style>