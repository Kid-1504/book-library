<template>
  <ul class="book-list">
    <BookItem v-for="book in books" :key="book.id" :book="book" />
  </ul>
</template>

<script>
import BookItem from './BookItem.vue'

export default {
  components: { BookItem },
  props: ['books']
}
</script>

<style scoped>
.book-list {
  list-style: none;
  margin-bottom: 24px;
}
</style>