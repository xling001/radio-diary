<script>
  let {
    icon = '',
    title = '暂无记录',
    desc = '今天还没有练习过，录一段声音试试吧。',
    actionText = '',
    onaction = null,
    children,
    ...rest
  } = $props();
</script>

<div class="dsh-empty" {...rest}>
  <div class="empty-icon" aria-hidden="true">
    {#if icon}
      {icon}
    {:else}
      <svg class="empty-emblem" width="60" height="60" viewBox="0 0 64 64" fill="none">
        <circle cx="32" cy="32" r="26" fill="var(--accent-soft)" />
        <circle cx="40" cy="24" r="14" fill="var(--crayon-mint-soft)" />
        <rect x="20" y="18" width="24" height="28" rx="5" stroke="var(--accent)" stroke-width="1.8" opacity="0.5" />
        <path d="M16 33c3.2 0 4.6-8.5 7.4-8.5s4 15 7.4 15 4.6-16 7.8-16 3.8 9.5 7.4 9.5" stroke="var(--accent)" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round" />
        <path d="M47 16v5M44.5 18.5h5" stroke="var(--accent)" stroke-width="1.8" stroke-linecap="round" opacity="0.72" />
      </svg>
    {/if}
  </div>
  <div class="empty-title">{title}</div>
  {#if desc}
    <p class="empty-desc">{desc}</p>
  {/if}

  {#if actionText}
    <button class="empty-action-btn" type="button" onclick={onaction}>
      {actionText}
    </button>
  {/if}

  {@render children?.()}
</div>

<style>
  .dsh-empty {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    padding: 36px 16px;
    text-align: center;
    box-sizing: border-box;
  }

  .empty-icon {
    font-size: 32px;
    margin-bottom: 12px;
    animation: emptyFloat 0.36s cubic-bezier(0.22, 1, 0.36, 1);
  }
  @keyframes emptyFloat {
    from { opacity: 0; transform: translateY(6px) scale(0.95); }
    to   { opacity: 1; transform: translateY(0) scale(1); }
  }

  .empty-title {
    font-family: var(--font-title);
    font-size: var(--fs-16, 16px);
    font-weight: 600;
    color: var(--ink-1);
    letter-spacing: 0.02em;
    margin-bottom: 6px;
  }

  .empty-desc {
    margin: 0;
    font-size: var(--fs-12, 12px);
    color: var(--ink-3);
    line-height: 1.6;
    max-width: 260px;
  }

  .empty-action-btn {
    margin-top: 16px;
    min-height: 44px;
    padding: 0 20px;
    border-radius: 999px;
    background: var(--accent-soft);
    color: var(--accent-ink);
    box-shadow: var(--shadow);
    font-size: var(--fs-13, 13px);
    font-weight: 600;
    border: none;
    cursor: pointer;
    user-select: none;
    -webkit-tap-highlight-color: transparent;
    transition: transform 0.14s cubic-bezier(0.22, 1, 0.36, 1), box-shadow 0.14s ease, background-color 0.2s ease;
  }
  .empty-action-btn:active {
    transform: scale(0.96);
  }
</style>
