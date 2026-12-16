<script setup>
import TodoItem from './TodoItem.vue'

defineProps({
  todos: { type: Array, required: true },
})

const emit = defineEmits(['update', 'delete'])
</script>

<template>
  <ul v-if="todos.length" class="tasks">
    <TodoItem
      v-for="todo in todos"
      :key="todo.id"
      :todo="todo"
      @update="emit('update', todo.id, $event)"
      @delete="emit('delete', todo.id)"
    />
  </ul>
  <p v-else class="empty">清单空了，写下新的待办事项吧。</p>
</template>

<style scoped>
.tasks {
  margin: 0 var(--gutter);
  padding: 0;
  list-style: none;
}

.empty {
  margin: 40px var(--gutter);
  color: #74736d;
  text-align: center;
  font-size: 14px;
}
</style>
