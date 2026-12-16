<script setup>
defineProps({
  total: { type: Number, required: true },
  completed: { type: Number, required: true },
})
</script>

<template>
  <footer class="summary">
    <svg class="icon" viewBox="0 0 24 24" aria-hidden="true">
      <path d="M5 22V4" />
      <path fill="#ffce43" d="M5 4c6-5 10 4 16-1v11c-6 5-10-4-16 1Z" />
    </svg>
    今日进度
    <span class="count"><strong>{{ completed }}</strong> / {{ total }}</span>
    <progress :max="total || 1" :value="completed" aria-label="今日进度"></progress>
    <strong>{{ total ? Math.round(completed / total * 100) : 0 }}%</strong>
  </footer>
</template>

<style scoped>
.summary {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 22px var(--gutter);
  background: #fff9df;
  border-top: 1.5px solid var(--ink);
  font-weight: 600;
  font-size: 15px;
}

.count { color: #777263; font-weight: 500; }
.count strong { color: var(--ink); }

progress {
  appearance: none;
  flex: 1;
  min-width: 0;
  height: 14px;
  margin: 0 6px 0 12px;
  border: 1.5px solid var(--ink);
  border-radius: 16px;
  background: white;
  overflow: hidden;
}

progress::-webkit-progress-bar { background: white; }
progress::-webkit-progress-value { background: var(--yellow); border-right: 1.5px solid var(--ink); }
progress::-moz-progress-bar { background: var(--yellow); }

@media (max-width: 600px) {
  .summary { font-size: 13px; gap: 5px; padding-block: 18px; }
  progress { margin: 0 3px; height: 12px; }
}

@media (min-width: 601px) and (max-height: 835px) {
  .summary { padding-block: 17px; }
}
</style>
