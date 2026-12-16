<script setup>
import { computed, ref } from 'vue'
import TodoHeader from './components/TodoHeader.vue'
import TodoInput from './components/TodoInput.vue'
import TodoFilter from './components/TodoFilter.vue'
import TodoList from './components/TodoList.vue'
import TodoProgress from './components/TodoProgress.vue'

const todos = ref([
  { id: 1, title: '完成 Vue 3 待办清单页面', category: '学习', done: false, starred: true },
  { id: 2, title: '整理小组项目的需求文档', category: '项目', done: false, starred: true },
  { id: 3, title: '去超市买牛奶和水果', category: '生活', done: false, starred: false },
  { id: 4, title: '傍晚慢跑 30 分钟', category: '运动', done: false, starred: false },
  { id: 5, title: '复习 HTML 和 CSS 基础', category: '学习', done: true, starred: false },
  { id: 6, title: '给阳台的绿植浇水', category: '生活', done: true, starred: false },
])

const completed = computed(() => todos.value.filter(todo => todo.done).length)
let nextId = Math.max(...todos.value.map(todo => todo.id), 0) + 1

function addTodo(title) {
  todos.value.unshift({
    id: nextId++,
    title,
    category: '其他',
    done: false,
    starred: false,
  })
}
</script>

<template>
  <main class="planner">
    <TodoHeader />
    <section class="sheet" aria-label="待办清单">
      <TodoInput @add="addTodo" />
      <TodoFilter :total="todos.length" :completed="completed" />
      <TodoList :todos="todos" />
      <TodoProgress :total="todos.length" :completed="completed" />
    </section>
  </main>
</template>

<style src="./style.css"></style>

<style scoped>
.planner {
  width: min(760px, 92%);
  margin: 0 auto;
  padding: clamp(28px, 7vh, 84px) 0 48px;
}

.sheet {
  border: 2px solid var(--ink);
  border-radius: 22px;
  background: white;
  box-shadow: 5px 6px 0 var(--ink);
  overflow: hidden;
}

@media (max-width: 600px) {
  .planner { width: 90%; padding-top: 32px; }
  .sheet { border-radius: 17px; box-shadow: 3px 4px var(--ink); }
}

@media (min-width: 601px) and (max-height: 835px) {
  .planner { padding: 24px 0 28px; }
}
</style>
