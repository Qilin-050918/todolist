<script setup>
defineProps({
  todo: { type: Object, required: true },
})

const emit = defineEmits(['delete'])
</script>

<template>
  <li class="task" :class="{ done: todo.done }">
    <input type="checkbox" :aria-label="todo.title" :checked="todo.done" disabled />
    <span class="task-name">{{ todo.title }}</span>
    <span class="tag" :data-category="todo.category">{{ todo.category }}</span>
    <svg
      class="icon star"
      :class="{ starred: todo.starred }"
      role="img"
      :aria-label="todo.starred ? '已星标' : '未星标'"
      viewBox="0 0 24 24"
    >
      <path d="M11 3q1-2 2 0l2.6 5.3 5.7.8q2 .3.5 1.8l-4.1 4 .9 5.7q.4 2-1.5 1L12 19l-5.1 2.6q-1.9 1-1.5-1l.9-5.7-4.1-4Q.7 9.4 2.7 9l5.7-.8Z" />
    </svg>
    <button
      class="delete"
      type="button"
      :aria-label="'删除任务：' + todo.title"
      title="删除任务"
      @click="emit('delete')"
    >
      <svg class="icon" viewBox="0 0 24 24" aria-hidden="true">
        <path d="M3 6h18M9 6V3h6v3M5.5 6l1 14q0 1 1.5 1h8q1.5 0 1.5-1l1-14M10 10v7m4-7v7" />
      </svg>
    </button>
  </li>
</template>

<style scoped>
.task {
  display: flex;
  align-items: center;
  gap: 18px;
  min-height: 66px;
  padding: 12px 2px;
}

.task + .task { border-top: 1px solid var(--line); }

.task input {
  appearance: none;
  flex: none;
  margin: 0;
  width: 22px;
  height: 22px;
  border-radius: 7px;
  border: 2px solid #53534d;
}

.task input:checked {
  background: var(--yellow);
  border-color: var(--ink);
}

.task input:checked::after {
  content: "";
  display: block;
  margin: 2px auto;
  width: 5px;
  height: 10px;
  border: solid var(--ink);
  border-width: 0 2.5px 2.5px 0;
  transform: rotate(45deg);
}

.task-name {
  flex: 1;
  line-height: 1.6;
  overflow-wrap: anywhere;
  text-wrap: balance;
}

.done .task-name {
  color: #92928d;
  text-decoration: line-through;
}

.tag {
  font-size: 13px;
  padding: 4px 13px;
  border-radius: 8px;
}

.tag[data-category="学习"] { color: #5262a5; background: #e9edff; }
.tag[data-category="项目"] { color: #905790; background: #f7e8f8; }
.tag[data-category="生活"] { color: #267557; background: #def5e9; }
.tag[data-category="运动"] { color: #a45423; background: #ffebda; }
.tag[data-category="其他"] { color: #615f57; background: #f3f3ef; }

.star { width: 22px; height: 22px; color: #c1c1b9; }
.starred { fill: var(--yellow); color: var(--ink); }

.delete {
  flex: none;
  justify-content: center;
  width: 36px;
  height: 36px;
  margin: 0 -7px;
  border-radius: 9px;
  color: #827f78;
  cursor: pointer;
}

.delete:hover, .delete:focus-visible {
  color: #b23b30;
  background: #ffede9;
}

@media (max-width: 600px) {
  .task { gap: 10px; font-size: 14px; min-height: 63px; }
  .tag { font-size: 12px; padding: 3px 7px; }
  .star, .task input { width: 20px; height: 20px; }
}

@media (min-width: 601px) and (max-height: 835px) {
  .task { min-height: 60px; }
}

@media (max-width: 360px) {
  .task { gap: 7px; }
}
</style>
