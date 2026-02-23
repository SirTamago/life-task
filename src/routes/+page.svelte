<!--
  +page.svelte — 人生 APP 首页 · 今日任务演示
  
  演示数据直接内联，未来替换为 Cloudflare D1 查询结果。
  EXP 统计使用 $derived 响应式派生，O(n) 遍历仅在状态变更时触发。
-->
<script lang="ts">
  import '../app.css';
  import TaskItem from '$lib/components/TaskItem.svelte';

  /* ── 模拟任务数据 ── */
  /* 
   * 未来此数据将从 Cloudflare Workers API 获取:
   * const res = await fetch(`${API_BASE}/tasks?date=today`);
   * tasks = await res.json();
   */
  let tasks = $state([
    { id: '1', title: '完成晨间锻炼 · 20分钟有氧', exp: 30, status: 'pending' as const },
    { id: '2', title: '阅读《代码大全》第7章', exp: 50, status: 'pending' as const },
    { id: '3', title: '复习数字信号处理笔记', exp: 40, status: 'pending' as const },
    { id: '4', title: '整理桌面文件归档到 R2', exp: 20, status: 'completed' as const },
    { id: '5', title: '编写人生 APP 组件原型', exp: 60, status: 'pending' as const },
  ]);

  /* ── 派生统计 ── 
   * $derived 惰性求值: 仅当 tasks 数组中某元素的 status 变化时重算
   * reduce 单次遍历同时计算已完成 EXP 和总 EXP，避免双重遍历
   */
  let stats = $derived.by(() => {
    let earned = 0, total = 0;
    for (const t of tasks) {
      total += t.exp;
      if (t.status === 'completed') earned += t.exp;
    }
    return { earned, total };
  });

  let progressPercent = $derived(
    stats.total > 0 ? Math.round((stats.earned / stats.total) * 100) : 0
  );

  /** 
   * 任务切换回调 — 当前仅用于日志/调试
   * 未来可在此处触发全局状态更新或乐观 UI 同步
   */
  function handleToggle(id: string): void {
    console.log(`[TaskItem] toggled: ${id}`);
    // TODO: 触发 Cloudflare Workers 同步
  }
</script>

<svelte:head>
  <title>人生 APP · 今日任务</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="anonymous" />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
</svelte:head>

<main class="min-h-screen bg-bg-base px-4 py-8 max-w-lg mx-auto">
  <!-- ── 头部 ── -->
  <header class="mb-8">
    <h1 class="text-2xl font-extrabold text-text-primary tracking-tight">
      🎯 今日任务
    </h1>
    <p class="text-sm text-text-secondary mt-1">
      完成任务，积累经验，升级人生
    </p>
  </header>

  <!-- ── EXP 进度条 ── -->
  <div class="mb-6 bg-bg-card rounded-[var(--radius-card)] p-4 shadow-md">
    <div class="flex items-center justify-between mb-2">
      <span class="text-sm font-semibold text-text-secondary">今日经验</span>
      <span class="text-sm font-bold text-primary">
        {stats.earned} / {stats.total} XP
      </span>
    </div>
    <!-- 
      进度条: 使用 CSS transform scaleX 而非 width 动画
      scaleX 在合成层(compositor)上执行，不触发重排(reflow)
    -->
    <div class="w-full h-3 bg-bg-surface rounded-full overflow-hidden">
      <div
        class="h-full rounded-full transition-transform duration-500 ease-out origin-left"
        style="
          transform: scaleX({progressPercent / 100});
          background: linear-gradient(90deg, var(--color-primary), var(--color-primary-light));
        "
      ></div>
    </div>
    <p class="text-right text-xs text-text-muted mt-1">{progressPercent}%</p>
  </div>

  <!-- ── 任务列表 ── -->
  <div class="flex flex-col gap-3">
    {#each tasks as task, i (task.id)}
      <TaskItem bind:task={tasks[i]} onToggle={handleToggle} index={i} />
    {/each}
  </div>

  <!-- ── 底部提示 ── -->
  <p class="text-center text-xs text-text-muted mt-8">
    ✨ 每一个小任务，都是人生的经验值
  </p>
</main>
