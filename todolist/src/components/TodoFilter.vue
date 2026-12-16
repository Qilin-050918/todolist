<script setup>
defineProps({
  total: { type: Number, required: true },
  completed: { type: Number, required: true },
})

const emit = defineEmits(['clear-completed'])
</script>

<template>
  <div class="toolbar">
    <button class="active" disabled>全部 <span>{{ total }}</span></button>
    <button disabled>待完成 <span>{{ total - completed }}</span></button>
    <button disabled>已完成 <span>{{ completed }}</span></button>
    <button
      class="clear"
      type="button"
      :disabled="completed === 0"
      @click="emit('clear-completed')"
    >
      <svg class="icon" viewBox="0 0 24 24" aria-hidden="true">
        <path d="M3 6h18M9 6V3h6v3M5.5 6l1 14q0 1 1.5 1h8q1.5 0 1.5-1l1-14M10 10v7m4-7v7" />
      </svg>
      <span>清除已完成</span>
    </button>
  </div>
</template>

<style scoped>
.toolbar {
  display: flex;
  gap: 28px;
  margin: 19px var(--gutter) 0;
  border-bottom: 1px solid var(--line);
}

.toolbar button {
  height: 58px;
  color: #74736d;
  font-size: 15px;
}

.toolbar button:not(.clear) span {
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

.toolbar .clear {
  margin-left: auto;
  gap: 5px;
  font-size: 13px;
}

.clear .icon { width: 16px; }
.clear:enabled { cursor: pointer; }
.clear:enabled:hover, .clear:focus-visible { color: #b23b30; }
.clear:disabled { opacity: 0.55; }

@media (max-width: 600px) {
  .toolbar { gap: 3vw; margin-top: 10px; }
  .toolbar button { gap: 4px; font-size: 14px; }
  .toolbar button:not(.clear) span { font-size: 12px; padding: 0 5px; }
  .clear .icon { display: none; }
  .toolbar .clear { font-size: 12px; }
}

@media (min-width: 601px) and (max-height: 835px) {
  .toolbar { margin-top: 12px; }
}

@media (max-width: 360px) {
  .toolbar { gap: 2vw; }
  .toolbar button { gap: 2px; font-size: 13px; }
}
</style>
