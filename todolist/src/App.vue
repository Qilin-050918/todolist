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
const beforeDelete = ref(null)
let nextId = Math.max(...todos.value.map(todo => todo.id), 0) + 1

function addTodo(title) {
  beforeDelete.value = null
  todos.value.unshift({
    id: nextId++,
    title,
    category: '其他',
    done: false,
    starred: false,
  })
}

function updateTodo(id, changes) {
  const todo = todos.value.find(item => item.id === id)
  // 保留任务对象，撤销删除时也能保留对其他任务的修改。
  if (todo) Object.assign(todo, changes)
}

function setAllDone(done) {
  todos.value.forEach(todo => {
    todo.done = done
  })
}

function invertSelection() {
  todos.value.forEach(todo => {
    todo.done = !todo.done
  })
}

// filter 返回新数组，保留删除前的列表就能按原顺序撤销。
function removeTodos(shouldRemove) {
  beforeDelete.value = todos.value
  todos.value = todos.value.filter(todo => !shouldRemove(todo))
}

function deleteTodo(id) {
  removeTodos(todo => todo.id === id)
}

function clearCompleted() {
  removeTodos(todo => todo.done)
}

function undoDelete() {
  if (!beforeDelete.value) return
  todos.value = beforeDelete.value
  beforeDelete.value = null
}
</script>

<template>
  <main class="planner">
    <TodoHeader />
    <section class="sheet" aria-label="待办清单">
      <TodoInput @add="addTodo" />
      <TodoFilter
        :total="todos.length"
        :completed="completed"
        @set-all="setAllDone"
        @invert="invertSelection"
        @clear-completed="clearCompleted"
      />
      <div v-if="beforeDelete" class="notice" role="status">
        已删除 {{ beforeDelete.length - todos.length }} 条任务
        <button type="button" @click="undoDelete">撤销</button>
      </div>
      <TodoList :todos="todos" @update="updateTodo" @delete="deleteTodo" />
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

.notice {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin: 12px var(--gutter) 0;
  padding: 4px 12px;
  border-radius: 9px;
  background: #fff9df;
  font-size: 14px;
}

.notice button {
  padding: 8px;
  font-weight: 600;
  text-decoration: underline;
  text-underline-offset: 3px;
  cursor: pointer;
}

@media (max-width: 600px) {
  .planner { width: 90%; padding-top: 32px; }
  .sheet { border-radius: 17px; box-shadow: 3px 4px var(--ink); }
}

@media (min-width: 601px) and (max-height: 835px) {
  .planner { padding: 24px 0 28px; }
}
</style>
