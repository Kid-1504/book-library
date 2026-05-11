<template>
  <div class="add-book">
    <h3>Добавить книгу</h3>
    <input v-model="title" placeholder="Название" />
    <input v-model="author" placeholder="Автор" />
    <input v-model="category" placeholder="Категория" />
    <button @click="submit">Добавить</button>
  </div>
</template>

<script>
export default {
  emits: ['add'],
  data() {
    return { title: '', author: '', category: '' }
  },
  methods: {
    submit() {
      if (!this.title || !this.author || !this.category) return
      this.$emit('add', { title: this.title, author: this.author, category: this.category })
      this.title = ''
      this.author = ''
      this.category = ''
    }
  }
}
</script>

<style scoped>
.add-book {
  border-top: 1px solid #eee;
  padding-top: 20px;
}

.add-book h3 {
  margin-bottom: 12px;
}

.add-book input {
  display: block;
  width: 100%;
  padding: 8px 10px;
  margin-bottom: 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 14px;
}

.add-book button {
  padding: 8px 20px;
  background: #4a90d9;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
}

.add-book button:hover {
  background: #357abd;
}
</style>