<!--
  TaskItem.svelte — 人生 APP 核心任务卡片组件
  
  设计理念:
  - 多邻国风格: 圆角卡片 + 游戏化 EXP 徽章
  - 极简 DOM 结构: 仅 button > div*3，最小化布局计算开销
  - 动效策略: Svelte 内置 fly 过渡（GPU 加速 transform），
    避免触发 layout/paint 的属性动画
  - 平台兼容: Haptics 通过 try/catch 降级，
    Tauri(PC) 端静默跳过，Capacitor(Android) 端触发振动
-->
<script lang="ts">
  import { fly } from 'svelte/transition';
  import { Haptics, ImpactStyle } from '@capacitor/haptics';

  /* ── 类型定义 ── */
  interface Task {
    id: string;
    title: string;
    exp: number;
    status: 'pending' | 'completed';
  }

  /* ── Props ── */
  let {
    task = $bindable(),
    onToggle,
    index = 0
  }: {
    task: Task;
    onToggle?: (id: string) => void;
    index?: number;  // 用于错开入场动画延迟
  } = $props();

  /* ── 内部状态: 控制勾选图标的弹出动效 ── */
  let justCompleted = $state(false);

  /**
   * toggleTask — 任务状态切换核心函数
   * 
   * 执行流程:
   * 1. 翻转本地 status (直接修改绑定对象，O(1) 操作)
   * 2. 触发 Haptics 振动反馈 (Capacitor 原生桥接调用)
   * 3. 回调通知父组件
   * 4. [预留] 网络同步到 Cloudflare Workers
   *
   * 性能注意: Haptics 调用是异步的且不阻塞 UI 线程，
   * 故不 await，避免延迟视觉反馈
   */
  function toggleTask(): void {
    const wasCompleted = task.status === 'completed';
    
    // ① 翻转状态 — 直接修改引用，Svelte 5 rune 自动追踪变更
    task.status = wasCompleted ? 'pending' : 'completed';

    // ② 触觉反馈 — fire-and-forget 模式，不阻塞主线程
    // try/catch 确保 Tauri (PC) 环境下 Capacitor 插件不可用时静默降级
    try {
      Haptics.impact({ style: ImpactStyle.Light });
    } catch {
      // PC 端 (Tauri) 无 Haptics 支持，静默忽略
    }

    // ③ 触发勾选弹出动效
    if (!wasCompleted) {
      justCompleted = true;
      setTimeout(() => (justCompleted = false), 400);
    }

    // ④ 通知父组件状态变更
    onToggle?.(task.id);

    // ⑤ TODO: 通过 fetch() 同步状态到 Cloudflare Workers API
    // 预留接口示例:
    // fetch(`${API_BASE}/tasks/${task.id}`, {
    //   method: 'PATCH',
    //   headers: { 'Content-Type': 'application/json' },
    //   body: JSON.stringify({ status: task.status })
    // });
  }

  /* ── 派生状态 ── */
  let isCompleted = $derived(task.status === 'completed');
</script>

<!-- 
  入场动画: fly from bottom, 每项错开 60ms
  GPU 加速: fly 仅使用 transform + opacity 
-->
<div
  in:fly={{ y: 30, duration: 350, delay: index * 60 }}
  class="group"
>
  <button
    onclick={toggleTask}
    class="
      w-full flex items-center gap-4 p-4
      bg-bg-card hover:bg-bg-card-hover
      rounded-[var(--radius-card)]
      shadow-md hover:shadow-lg
      transition-all duration-200 ease-out
      cursor-pointer select-none
      border-2 border-transparent
      {isCompleted ? 'opacity-60' : 'hover:border-primary/30'}
    "
    aria-label="切换任务: {task.title}"
  >
    <!-- ── 勾选圆圈 ── -->
    <div
      class="
        relative flex-shrink-0 w-7 h-7
        rounded-full border-[2.5px] transition-colors duration-200
        {isCompleted
          ? 'bg-primary border-primary'
          : 'border-text-muted group-hover:border-primary'}
      "
    >
      {#if isCompleted}
        <!-- 
          SVG 对勾: 内联而非外部引用，消除 HTTP 请求
          stroke-dasharray 动画实现绘制效果
        -->
        <svg
          class="absolute inset-0 w-full h-full p-[3px] {justCompleted ? 'check-pop' : ''}"
          viewBox="0 0 24 24"
          fill="none"
          stroke="white"
          stroke-width="3.5"
          stroke-linecap="round"
          stroke-linejoin="round"
        >
          <polyline points="4,12 10,18 20,6" />
        </svg>
      {/if}
    </div>

    <!-- ── 标题 ── -->
    <span
      class="
        flex-1 text-left text-[15px] font-medium
        transition-all duration-200
        {isCompleted
          ? 'line-through text-text-muted'
          : 'text-text-primary'}
      "
    >
      {task.title}
    </span>

    <!-- ── EXP 徽章 ── -->
    <div
      class="
        flex-shrink-0 px-3 py-1 rounded-full text-xs font-bold
        transition-all duration-200
        {isCompleted
          ? 'bg-primary/20 text-primary'
          : 'bg-secondary/15 text-secondary'}
      "
    >
      +{task.exp} XP
    </div>
  </button>
</div>
