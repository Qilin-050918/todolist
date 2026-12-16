<template>
  <header class="heading">
    <h1>今日清单
      <svg viewBox="0 0 40 40" aria-hidden="true">
        <path d="M6 21 11 5M17 27 31 13M23 37 37 33" />
      </svg>
    </h1>
    <time datetime="2026-12-16">
      <svg class="icon" viewBox="0 0 24 24" aria-hidden="true">
        <rect x="3" y="5" width="18" height="16" rx="3" />
        <path d="M7.5 3v4m9-4v4M3 10h18" />
      </svg>
      2026年12月16日　星期三
    </time>
    <img class="cat" src="../assets/cat.svg" alt="" />
  </header>
</template>

<style scoped>
.heading {
  position: relative;
  padding: 8px 0 26px 6px;
}

h1 {
  position: relative;
  width: fit-content;
  margin: 0 0 15px;
  font-size: 42px;
  line-height: 1.2;
  letter-spacing: 2px;
}

h1::before {
  content: "";
  position: absolute;
  z-index: -1;
  inset: auto -3px 0 -4px;
  height: 14px;
  background: var(--yellow);
  transform: rotate(-2deg);
  border-radius: 35% 12%;
}

h1 svg {
  position: absolute;
  width: 36px;
  left: 102%;
  top: -9px;
  stroke: var(--ink);
  stroke-width: 4;
  stroke-linecap: round;
}

time {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 15px;
  color: #615f57;
}

time .icon { width: 17px; }

.cat {
  width: 232px;
  position: absolute;
  right: 24px;
  bottom: -28px;
}

@media (max-width: 600px) {
  .heading { padding: 0 0 20px; }
  h1 { font-size: 30px; margin-bottom: 12px; }
  h1 svg { width: 24px; }
  time { font-size: 12px; gap: 4px; }
  .cat { width: 37vw; bottom: calc(-4.26vw - 1px); right: 0; }
}
</style>
