<template>
  <div class="filter">
    <label>Категория: </label>
    <select @change="$emit('filter', $event.target.value)">
      <option v-for="cat in categories" :key="cat" :value="cat">{{ cat }}</option>
    </select>
  </div>
</template>

<script>
export default {
  props: ['categories'],
  emits: ['filter']
}
</script>

<style scoped>
.filter {
  margin-bottom: 16px;
}

select {
  padding: 6px 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 14px;
}
</style>