<template>
  <BookDetail v-if="book" :book="book" />
  <p v-else>Книга не найдена</p>
  <router-link class="back-link" to="/books"><< Назад</router-link>
</template>

<script>
import BookDetail from '../components/BookDetail.vue'

export default {
  components: { BookDetail },
  data() {
    return {
      books: JSON.parse(localStorage.getItem('books')) || [
        { id: 1, title: 'Мастер и Маргарита', author: 'Булгаков', category: 'Классика' },
        { id: 2, title: 'Война и мир', author: 'Толстой', category: 'Классика' },
        { id: 3, title: 'Чистый код', author: 'Мартин', category: 'Программирование' },
        { id: 4, title: 'Сборник задач по математике', author: 'Петров', category: 'Учебная литература' },
      ]
    }
  },
  computed: {
    book() {
      return this.books.find(b => b.id === Number(this.$route.params.id))
    }
  }
}
</script>

<style scoped>
.back-link {
  display: inline-block;
  margin-top: 20px;
  color: #4a90d9;
  text-decoration: none;
}

.back-link:hover {
  text-decoration: underline;
}
</style>