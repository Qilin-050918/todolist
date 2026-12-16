<template>
  <main class="planner">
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
      <img class="cat" src="./assets/cat.svg" alt="" />
    </header>

    <section class="sheet" aria-label="待办清单">
      <!-- 新增任务 -->
      <div class="composer">
        <label class="entry">
          <svg class="icon" viewBox="0 0 24 24" aria-hidden="true">
            <path d="m4 16 12-12a3 3 0 0 1 4 4L8 20l-5 1ZM14 6l4 4" />
          </svg>
          <input type="text" aria-label="新任务" placeholder="写下新的待办事项…" readonly />
        </label>
        <button class="add" disabled>
          <svg class="icon" viewBox="0 0 24 24" aria-hidden="true">
            <path d="M12 4v16M4 12h16" />
          </svg>
          添加
        </button>
      </div>

      <!-- 状态筛选 -->
      <div class="toolbar">
        <button class="active" disabled>全部 <span>6</span></button>
        <button disabled>待完成 <span>4</span></button>
        <button disabled>已完成 <span>2</span></button>
        <button class="clear" disabled aria-label="清除已完成">
          <svg class="icon" viewBox="0 0 24 24" aria-hidden="true">
            <path d="M3 6h18M9 6V3h6v3M5.5 6l1 14q0 1 1.5 1h8q1.5 0 1.5-1l1-14M10 10v7m4-7v7" />
          </svg>
          <span>清除已完成</span>
        </button>
      </div>

      <!-- 任务列表 -->
      <svg width="0" height="0" style="position: absolute" aria-hidden="true">
        <symbol id="star" viewBox="0 0 24 24">
          <path d="M11 3q1-2 2 0l2.6 5.3 5.7.8q2 .3.5 1.8l-4.1 4 .9 5.7q.4 2-1.5 1L12 19l-5.1 2.6q-1.9 1-1.5-1l.9-5.7-4.1-4Q.7 9.4 2.7 9l5.7-.8Z" />
        </symbol>
      </svg>
      <ul class="tasks">
        <li>
          <input type="checkbox" aria-label="完成 Vue 3 待办清单页面" disabled />
          <span class="task-name">完成 Vue 3 待办清单页面</span>
          <span class="tag study">学习</span>
          <svg class="icon star starred" role="img" aria-label="已星标"><use href="#star" /></svg>
        </li>
        <li>
          <input type="checkbox" aria-label="整理小组项目的需求文档" disabled />
          <span class="task-name">整理小组项目的需求文档</span>
          <span class="tag project">项目</span>
          <svg class="icon star starred" role="img" aria-label="已星标"><use href="#star" /></svg>
        </li>
        <li>
          <input type="checkbox" aria-label="去超市买牛奶和水果" disabled />
          <span class="task-name">去超市买牛奶和水果</span>
          <span class="tag life">生活</span>
          <svg class="icon star" role="img" aria-label="未星标"><use href="#star" /></svg>
        </li>
        <li>
          <input type="checkbox" aria-label="傍晚慢跑 30 分钟" disabled />
          <span class="task-name">傍晚慢跑 30 分钟</span>
          <span class="tag sport">运动</span>
          <svg class="icon star" role="img" aria-label="未星标"><use href="#star" /></svg>
        </li>
        <li class="done">
          <input type="checkbox" aria-label="复习 HTML 和 CSS 基础" checked disabled />
          <span class="task-name">复习 HTML 和 CSS 基础</span>
          <span class="tag study">学习</span>
          <svg class="icon star" role="img" aria-label="未星标"><use href="#star" /></svg>
        </li>
        <li class="done">
          <input type="checkbox" aria-label="给阳台的绿植浇水" checked disabled />
          <span class="task-name">给阳台的绿植浇水</span>
          <span class="tag life">生活</span>
          <svg class="icon star" role="img" aria-label="未星标"><use href="#star" /></svg>
        </li>
      </ul>

      <!-- 完成进度 -->
      <footer class="summary">
        <svg class="icon" viewBox="0 0 24 24" aria-hidden="true">
          <path d="M5 22V4" />
          <path fill="#ffce43" d="M5 4c6-5 10 4 16-1v11c-6 5-10-4-16 1Z" />
        </svg>
        今日进度
        <span class="count"><strong>2</strong> / 6</span>
        <progress max="6" value="2" aria-label="今日进度"></progress>
        <strong>33%</strong>
      </footer>
    </section>
  </main>
</template>

<style src="./style.css"></style>
