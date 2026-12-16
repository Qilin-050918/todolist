<script setup>
import { computed } from 'vue'

const props = defineProps({
  total: { type: Number, required: true },
  completed: { type: Number, required: true },
})

const emit = defineEmits(['set-all', 'invert', 'clear-completed'])
const allDone = computed(() => props.total > 0 && props.completed === props.total)
</script>

<template>
  <div class="toolbar">
    <div class="filters">
      <button class="active" disabled>全部 <span>{{ total }}</span></button>
      <button disabled>待完成 <span>{{ total - completed }}</span></button>
      <button disabled>已完成 <span>{{ completed }}</span></button>
    </div>
    <div class="batch" role="group" aria-label="批量操作">
      <label class="select-all">
        <input
          type="checkbox"
          :checked="allDone"
          :indeterminate="completed > 0 && !allDone"
          :disabled="total === 0"
          @change="emit('set-all', $event.target.checked)"
        />
        {{ allDone ? '取消全选' : '全选' }}
      </label>
      <button type="button" class="invert" :disabled="!total" @click="emit('invert')">
        <svg class="icon" viewBox="0 0 24 24" aria-hidden="true">
          <path d="M4 7h16l-4-4M20 17H4l4 4" />
        </svg>
        反选
      </button>
      <button
        class="clear"
        type="button"
        :disabled="completed === 0"
        @click="emit('clear-completed')"
      >
        <svg class="icon" viewBox="0 0 24 24" aria-hidden="true">
          <path d="M3 6h18M9 6V3h6v3M5.5 6l1 14q0 1 1.5 1h8q1.5 0 1.5-1l1-14M10 10v7m4-7v7" />
        </svg>
        清除已完成
      </button>
    </div>
  </div>
</template>

<style scoped>
.toolbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin: 19px var(--gutter) 0;
  border-bottom: 1px solid var(--line);
}

.filters { display: flex; gap: 28px; }

.filters button {
  height: 58px;
  color: #74736d;
  font-size: 15px;
}

.filters span {
  padding: 1px 7px;
  border-radius: 7px;
  background: #f3f3ef;
  font: 600 13px/19px "Segoe UI", sans-serif;
}

.toolbar .active {
  position: relative;
  color: var(--ink);
  font-weight: bold;
}

.toolbar button.active span { background: var(--yellow); }

.active::after {
  content: "";
  position: absolute;
  inset: auto 0 -1px;
  height: 3px;
  border-radius: 4px;
  background: currentColor;
}

.batch {
  display: flex;
  align-items: center;
  gap: 18px;
  color: #615f57;
  font-size: 13px;
}

.select-all, .batch button {
  display: flex;
  align-items: center;
  gap: 5px;
  min-height: 40px;
  cursor: pointer;
}

.select-all input {
  width: 17px;
  height: 17px;
  margin: 0;
  accent-color: var(--yellow);
  cursor: inherit;
}

.batch .icon { width: 17px; }
.batch button:disabled, .select-all:has(:disabled) { opacity: 0.5; cursor: not-allowed; }
.invert:enabled:hover, .select-all:hover { color: var(--ink); }
.clear:enabled:hover, .clear:focus-visible { color: #b23b30; }

@media (max-width: 700px) {
  .toolbar { flex-direction: column; align-items: stretch; margin-top: 10px; }
  .filters { justify-content: space-between; gap: 6px; border-bottom: 1px solid var(--line); }
  .filters button { height: 48px; gap: 4px; font-size: 14px; }
  .filters span { font-size: 12px; padding: 0 5px; }
  .batch { gap: 8px; justify-content: space-between; min-height: 46px; }
}

@media (max-width: 360px) {
  .batch .icon { display: none; }
}

@media (min-width: 601px) and (max-height: 835px) {
  .toolbar { margin-top: 12px; }
}

</style>
