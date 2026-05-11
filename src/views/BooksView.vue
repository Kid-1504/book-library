<template>
  <h2>Список книг</h2>
  <br>
  <CategoryFilter :categories="categories" @filter="selectedCategory = $event" />
  <BookList :books="filteredBooks" />
  <AddBook @add="addBook" />
</template>

<script>
import BookList from '../components/BookList.vue'
import AddBook from '../components/AddBook.vue'
import CategoryFilter from '../components/CategoryFilter.vue'

export default {
  components: { BookList, AddBook, CategoryFilter },
  data() {
    return {
      selectedCategory: 'Все',
      books: JSON.parse(localStorage.getItem('books')) || [
        { id: 1, title: 'Мастер и Маргарита', author: 'Булгаков', category: 'Классика' },
        { id: 2, title: 'Война и мир', author: 'Толстой', category: 'Классика' },
        { id: 3, title: 'Чистый код', author: 'Мартин', category: 'Программирование' },
        { id: 4, title: 'Сборник задач по математике', author: 'Петров', category: 'Учебная литература' },
      ]
    }
  },
  computed: {
    categories() {
      return ['Все', ...new Set(this.books.map(b => b.category))]
    },
    filteredBooks() {
      if (this.selectedCategory === 'Все') return this.books
      return this.books.filter(b => b.category === this.selectedCategory)
    }
  },
  methods: {
    addBook(book) {
      book.id = this.books.length + 1
      this.books.push(book)
      localStorage.setItem('books', JSON.stringify(this.books))
    }
  }
}
</script>