<script setup>
import TodoItem from './TodoItem.vue'

defineProps({
  todos: { type: Array, required: true },
})
</script>

<template>
  <ul class="tasks">
    <TodoItem v-for="todo in todos" :key="todo.id" :todo="todo" />
  </ul>
</template>

<style scoped>
.tasks {
  margin: 0 var(--gutter);
  padding: 0;
  list-style: none;
}
</style>
