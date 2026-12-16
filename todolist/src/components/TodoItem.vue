<script setup>
import { nextTick, ref } from 'vue'
import TodoEdit from './TodoEdit.vue'

defineProps({
  todo: { type: Object, required: true },
})

const emit = defineEmits(['update', 'delete'])
const editing = ref(false)
const editButton = ref(null)

async function closeEditor() {
  editing.value = false
  await nextTick()
  editButton.value?.focus()
}

function saveEdit(changes) {
  emit('update', changes)
  closeEditor()
}
</script>

<template>
  <li class="task" :class="{ done: todo.done }">
    <TodoEdit v-if="editing" :todo="todo" @save="saveEdit" @cancel="closeEditor" />
    <template v-else>
      <input
        type="checkbox"
        :aria-label="todo.title"
        :checked="todo.done"
        @change="emit('update', { done: $event.target.checked })"
      />
      <div class="details">
        <span class="task-name" @dblclick="editing = true">{{ todo.title }}</span>
        <span class="tag" :data-category="todo.category">{{ todo.category }}</span>
      </div>
      <div class="actions">
        <button
          type="button"
          class="star"
          :class="{ starred: todo.starred }"
          :aria-label="'星标任务：' + todo.title"
          :aria-pressed="todo.starred"
          :title="todo.starred ? '取消星标' : '添加星标'"
          @click="emit('update', { starred: !todo.starred })"
        >
          <svg class="icon" viewBox="0 0 24 24" aria-hidden="true">
            <path d="M11 3q1-2 2 0l2.6 5.3 5.7.8q2 .3.5 1.8l-4.1 4 .9 5.7q.4 2-1.5 1L12 19l-5.1 2.6q-1.9 1-1.5-1l.9-5.7-4.1-4Q.7 9.4 2.7 9l5.7-.8Z" />
          </svg>
        </button>
        <button
          ref="editButton"
          type="button"
          class="edit"
          :aria-label="'编辑任务：' + todo.title"
          title="编辑任务"
          @click="editing = true"
        >
          <svg class="icon" viewBox="0 0 24 24" aria-hidden="true">
            <path d="m4 16 12-12a3 3 0 0 1 4 4L8 20l-5 1ZM14 6l4 4" />
          </svg>
        </button>
        <button
          type="button"
          class="delete"
          :aria-label="'删除任务：' + todo.title"
          title="删除任务"
          @click="emit('delete')"
        >
          <svg class="icon" viewBox="0 0 24 24" aria-hidden="true">
            <path d="M3 6h18M9 6V3h6v3M5.5 6l1 14q0 1 1.5 1h8q1.5 0 1.5-1l1-14M10 10v7m4-7v7" />
          </svg>
        </button>
      </div>
    </template>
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
  cursor: pointer;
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

.details {
  display: flex;
  align-items: center;
  flex: 1;
  min-width: 0;
  gap: 10px;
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
  flex: none;
  font-size: 13px;
  padding: 4px 13px;
  border-radius: 8px;
}

.tag[data-category="学习"] { color: #5262a5; background: #e9edff; }
.tag[data-category="项目"] { color: #905790; background: #f7e8f8; }
.tag[data-category="生活"] { color: #267557; background: #def5e9; }
.tag[data-category="运动"] { color: #a45423; background: #ffebda; }
.tag[data-category="其他"] { color: #615f57; background: #f3f3ef; }

.actions { display: flex; gap: 3px; margin: 0 -7px; }

.actions button {
  justify-content: center;
  width: 36px;
  height: 36px;
  border-radius: 9px;
  color: #827f78;
  cursor: pointer;
}

.star .icon { width: 22px; height: 22px; }
.starred .icon { fill: var(--yellow); color: var(--ink); }
.star:hover, .edit:hover { color: var(--ink); background: #fff4c6; }
.delete:hover, .delete:focus-visible { color: #b23b30; background: #ffede9; }

@media (max-width: 600px) {
  .task { gap: 10px; font-size: 14px; min-height: 63px; }
  .tag { font-size: 12px; padding: 3px 7px; }
  .star .icon, .task input { width: 20px; height: 20px; }
  .actions { gap: 0; }
  .actions button { width: 33px; }
}

@media (max-width: 480px) {
  .details { flex-direction: column; align-items: flex-start; gap: 4px; }
  .tag { padding: 2px 7px; }
  .task { padding-block: 9px; }
}

@media (min-width: 601px) and (max-height: 835px) {
  .task { min-height: 60px; }
}

@media (max-width: 360px) {
  .task { gap: 7px; }
}
</style>
