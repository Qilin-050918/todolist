<script setup>
import { ref } from 'vue'

const emit = defineEmits(['add'])
const title = ref('')
const input = ref(null)

function submitTodo() {
  const text = title.value.trim()
  if (!text) return

  emit('add', text)
  title.value = ''
  input.value.focus()
}
</script>

<template>
  <form class="composer" @submit.prevent="submitTodo">
    <label class="entry">
      <svg class="icon" viewBox="0 0 24 24" aria-hidden="true">
        <path d="m4 16 12-12a3 3 0 0 1 4 4L8 20l-5 1ZM14 6l4 4" />
      </svg>
      <input
        ref="input"
        v-model="title"
        type="text"
        aria-label="新任务"
        placeholder="写下新的待办事项…"
      />
    </label>
    <button class="add" type="submit" :disabled="!title.trim()">
      <svg class="icon" viewBox="0 0 24 24" aria-hidden="true">
        <path d="M12 4v16M4 12h16" />
      </svg>
      添加
    </button>
  </form>
</template>

<style scoped>
.composer {
  display: flex;
  gap: 14px;
  padding: 34px var(--gutter) 0;
}

.entry {
  display: flex;
  align-items: center;
  flex: 1;
  min-width: 0;
  height: 52px;
  padding: 0 16px;
  gap: 12px;
  color: #85847c;
  background: #fbfaf7;
  border: 1.5px solid #dad8cf;
  border-radius: 12px;
}

.entry:focus-within { border-color: #c99618; box-shadow: 0 0 0 3px #ffda5440; }
.entry input { width: 100%; min-width: 0; color: var(--ink); outline: none; }
.entry input::placeholder { color: #898981; }

.add {
  justify-content: center;
  width: 114px;
  background: var(--yellow);
  border: 2px solid var(--ink);
  box-shadow: 2px 3px var(--ink);
  border-radius: 12px;
  font-weight: 700;
  font-size: 17px;
}

.add .icon { stroke-width: 2.6; }
.add:enabled { cursor: pointer; }
.add:enabled:hover { background: #ffce32; }
.add:enabled:active { transform: translate(2px, 3px); box-shadow: none; }
.add:disabled { cursor: not-allowed; }

@media (max-width: 600px) {
  .composer { gap: 9px; padding-top: 24px; }
  .entry { height: 46px; gap: 7px; padding: 0 10px; }
  .entry input { font-size: 14px; }
  .add { width: 78px; font-size: 15px; gap: 4px; }
}

@media (max-width: 360px) {
  .entry .icon { display: none; }
}
</style>
