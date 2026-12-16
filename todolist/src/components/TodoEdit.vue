<script setup>
import { onMounted, ref } from 'vue'

const props = defineProps({
  todo: { type: Object, required: true },
})
const emit = defineEmits(['save', 'cancel'])

// 先编辑副本，取消时原任务保持不变。
const title = ref(props.todo.title)
const category = ref(props.todo.category)
const categories = ['学习', '项目', '生活', '运动', '其他']
const input = ref(null)

onMounted(() => {
  input.value.focus()
  input.value.select()
})

function save() {
  const text = title.value.trim()
  if (!text) return
  emit('save', { title: text, category: category.value })
}
</script>

<template>
  <form class="editor" @submit.prevent="save" @keydown.esc="!$event.isComposing && emit('cancel')">
    <input ref="input" v-model="title" type="text" aria-label="任务名称" placeholder="请输入任务名称" />
    <select v-model="category" aria-label="任务分类">
      <option v-for="item in categories" :key="item">{{ item }}</option>
    </select>
    <button type="button" @click="emit('cancel')">取消</button>
    <button class="save" type="submit" :disabled="!title.trim()">保存</button>
    <small v-if="!title.trim()" role="alert">任务名称不能为空</small>
  </form>
</template>

<style scoped>
.editor {
  flex: 1;
  min-width: 0;
  display: grid;
  grid-template-columns: minmax(0, 1fr) auto auto auto;
  gap: 10px;
  font-size: 15px;
}

input, select, button {
  min-width: 0;
  height: 38px;
  padding: 0 10px;
  border: 1px solid #dad8cf;
  border-radius: 9px;
  background: #fbfaf7;
  color: var(--ink);
  font: inherit;
}

input:focus, select:focus { outline: 2px solid #c99618; }
select, button { cursor: pointer; }
button { justify-content: center; }
.save { background: var(--yellow); border-color: var(--ink); font-weight: 600; }
.save:disabled { cursor: not-allowed; opacity: 0.5; }
small { grid-column: 1 / -1; color: #b23b30; }

@media (max-width: 600px) {
  .editor { grid-template-columns: 1fr auto auto; font-size: 14px; }
  input { grid-column: 1 / -1; font-size: 16px; }
}
</style>
