<script>
  import { onMount, tick } from 'svelte';
  import { normalizeStats, pitchName } from '../../core/index.js';
  import { exportBatchMarkdown, renderBatchMarkdown } from '../../core/export.js';
  import { TakeStore, subscribeTakes } from '../../store/takes.js';
  import { SelfCheckStore, subscribeSelfChecks } from '../../store/selfCheck.js';
  import { ui } from '../../state/ui.svelte.js';
  import { settings } from '../../state/settings.svelte.js';
  import { confirmDlg } from '../../ui/dialog.js';
  import Empty from '../../ui/Empty.svelte';
  import { audioSession } from '../record/audioSession.svelte.js';
  import { paintHeatmap, paintTrendChart } from './charts.js';
  import SelfCheckPage from './SelfCheckPage.svelte';

  const OPEN_MAP_KEY = 'tv.jGroupOpenMap';

  let takes = $state([]);
  let loading = $state(true);
  let filterFav = $state(false);
  let trendMetric = $state('heatmap'); // 'heatmap' | 'pitch' | 'weight'
  let batchMode = $state(false);
  let selectedIds = $state(new Set());
  let includeSelfCheckInBatch = $state(false);
  let groupOpenMap = $state(loadOpenMap());

  let heatmapCanvas = $state(null);
  let trendCanvas = $state(null);

  let selfChecks = $state(SelfCheckStore.allCached());
  let currentSub = $state(ui.subRoute);
  const isSelfCheckDone = $derived(SelfCheckStore.isDoneThisWeek(selfChecks));

  async function reloadSelfChecks() {
    selfChecks = await SelfCheckStore.all();
  }

  function loadOpenMap() {
    try {
      return JSON.parse(localStorage.getItem(OPEN_MAP_KEY) || '{}') || {};
    } catch {
      return {};
    }
  }

  function saveOpenMap(map) {
    try {
      localStorage.setItem(OPEN_MAP_KEY, JSON.stringify(map));
    } catch {}
  }

  async function refreshTakes() {
    loading = true;
    try {
      takes = await TakeStore.all();
    } finally {
      loading = false;
      requestAnimationFrame(drawCharts);
    }
  }

  function drawCharts() {
    if (trendMetric === 'heatmap') {
      if (heatmapCanvas) paintHeatmap(heatmapCanvas, takes);
    } else if (trendCanvas) {
      paintTrendChart(trendCanvas, takes, trendMetric, settings.floorTargetHz);
    }
  }

  onMount(() => {
    refreshTakes();
    reloadSelfChecks();
    const unsubUi = ui.subscribe((route) => {
      currentSub = route.view === 'history' ? route.sub : null;
      if (route.view === 'history' && !route.sub) {
        refreshTakes();
        reloadSelfChecks();
      }
    });
    const unsubTakes = subscribeTakes(() => refreshTakes());
    const unsubSelf = subscribeSelfChecks(() => reloadSelfChecks());
    const onTheme = () => requestAnimationFrame(drawCharts);
    window.addEventListener('tv-theme-change', onTheme);
    window.addEventListener('resize', drawCharts);
    return () => {
      unsubUi();
      unsubTakes();
      unsubSelf();
      window.removeEventListener('tv-theme-change', onTheme);
      window.removeEventListener('resize', drawCharts);
    };
  });

  $effect(() => {
    const _m = trendMetric;
    const _len = takes.length;
    const _f = settings.floorTargetHz;
    tick().then(() => requestAnimationFrame(drawCharts));
  });

  function showMsg(msg) {
    if (typeof window !== 'undefined' && typeof window.showNotice === 'function') {
      window.showNotice(msg);
    }
  }

  function dayKey(ts) {
    const d = new Date(ts || Date.now());
    return `${d.getFullYear()}-${String(d.getMonth() + 1).padStart(2, '0')}-${String(d.getDate()).padStart(2, '0')}`;
  }

  function formatDayTitle(key) {
    const todayKey = dayKey(Date.now());
    const yestKey = dayKey(Date.now() - 86400000);
    if (key === todayKey) return `${key} · 今天`;
    if (key === yestKey) return `${key} · 昨天`;
    return key;
  }

  function formatTimeOnly(ts) {
    const d = new Date(ts || Date.now());
    return `${String(d.getHours()).padStart(2, '0')}:${String(d.getMinutes()).padStart(2, '0')}`;
  }

  const streakDays = $derived.by(() => {
    const days = new Set(takes.map((t) => dayKey(t.ts)));
    if (!days.size) return 0;
    let count = 0;
    let cursor = new Date();
    cursor.setHours(0, 0, 0, 0);
    if (!days.has(dayKey(cursor.getTime()))) {
      cursor = new Date(cursor.getTime() - 86400000);
    }
    while (days.has(dayKey(cursor.getTime()))) {
      count += 1;
      cursor = new Date(cursor.getTime() - 86400000);
    }
    return count;
  });

  const favCount = $derived(takes.filter((t) => t.fav).length);

  const visibleTakes = $derived(filterFav ? takes.filter((t) => t.fav) : takes);

  const allVisibleSelected = $derived(
    visibleTakes.length > 0 && visibleTakes.every((t) => selectedIds.has(t.id))
  );

  function isDayAllSelected(grp) {
    return grp.items.length > 0 && grp.items.every((t) => selectedIds.has(t.id));
  }

  function toggleDaySelection(e, grp) {
    e.stopPropagation();
    const next = new Set(selectedIds);
    const allInDay = isDayAllSelected(grp);
    for (const item of grp.items) {
      if (allInDay) next.delete(item.id);
      else next.add(item.id);
    }
    selectedIds = next;
  }

  function toggleSelectAllVisible() {
    if (allVisibleSelected) {
      selectedIds = new Set();
    } else {
      selectedIds = new Set(visibleTakes.map((t) => t.id));
    }
  }

  const groupedDays = $derived.by(() => {
    const groups = new Map();
    for (const t of visibleTakes) {
      const k = dayKey(t.ts);
      if (!groups.has(k)) groups.set(k, []);
      groups.get(k).push(t);
    }
    return [...groups.entries()].map(([key, items], idx) => ({
      key,
      items,
      isOpen: groupOpenMap[key] !== undefined ? groupOpenMap[key] : idx === 0,
    }));
  });

  function toggleGroup(key, current) {
    const next = { ...groupOpenMap, [key]: !current };
    groupOpenMap = next;
    saveOpenMap(next);
  }

  function openTakeAnalysis(t) {
    if (batchMode) {
      const next = new Set(selectedIds);
      if (next.has(t.id)) next.delete(t.id);
      else next.add(t.id);
      selectedIds = next;
      return;
    }
    audioSession.selectedTakeId = t.id;
    ui.navigate(`analysis/${t.id}`);
  }

  async function toggleFav(e, t) {
    e.stopPropagation();
    await TakeStore.put({ ...t, fav: !t.fav });
  }

  async function handleBatchExportAi() {
    const chosen = takes.filter((t) => selectedIds.has(t.id));
    if (chosen.length < 2) {
      showMsg('请至少勾选 2 条录音进行横向对比');
      return;
    }
    const scPayload = includeSelfCheckInBatch ? selfChecks.slice(0, 4) : [];
    await exportBatchMarkdown(chosen, { selfChecks: scPayload });
    showMsg(scPayload.length
      ? `已导出 ${chosen.length} 条对比手帐（含近 ${scPayload.length} 次自评与周记）`
      : `已导出 ${chosen.length} 条客观对比手帐（不含自评周记）`);
    batchMode = false;
    selectedIds = new Set();
  }

  async function handleBatchCopyAi() {
    const chosen = takes.filter((t) => selectedIds.has(t.id));
    if (chosen.length < 2) {
      showMsg('请至少勾选 2 条录音再复制对比给 AI');
      return;
    }
    const scPayload = includeSelfCheckInBatch ? selfChecks.slice(0, 4) : [];
    const md = renderBatchMarkdown(chosen, scPayload);
    try {
      await navigator.clipboard.writeText(md);
      showMsg(scPayload.length
        ? `已复制 ${chosen.length} 条对比（含近 ${scPayload.length} 次自评与周记原文）给 AI`
        : `已复制 ${chosen.length} 条客观对比数据（不含自评周记）给 AI`);
      batchMode = false;
      selectedIds = new Set();
    } catch {
      showMsg('当前环境不支持自动剪贴板，请改用「导出对比 (.md)」');
    }
  }

  async function handleBatchDelete() {
    const count = selectedIds.size;
    if (!count) return;
    const ok = await confirmDlg(`删除选中的 ${count} 条录音？`, '删除后将无法恢复。', '删除', '先留着', true);
    if (!ok) return;
    for (const id of selectedIds) {
      await TakeStore.remove(id);
    }
    await settings.refreshMetrics();
    selectedIds = new Set();
    batchMode = false;
    showMsg(`已删除 ${count} 条记录`);
  }
  const MOOD_EMOJI_FALLBACK = {
    '轻松': '😊',
    '平稳': '😌',
    '顺畅满意': '✨',
    '很喜欢': '🌸',
    '摸索中': '🤔',
    '有点累': '😮‍💨',
    '略干紧': '💧',
    '抱抱自己': '🫂',
  };

  const MOOD_TONE_MAP = {
    '轻松': 'mint',
    '平稳': 'sky',
    '顺畅满意': 'mint',
    '很喜欢': 'coral',
    '摸索中': 'lavender',
    '有点累': 'indigo',
    '略干紧': 'lavender',
    '抱抱自己': 'coral',
  };

  function parseMoodSeal(stamp) {
    const raw = String(stamp?.mood || '').trim();
    if (!raw) return null;
    const labelOnly = raw.replace(/^[\u{1F300}-\u{1FAFF}\u2600-\u27BF\uFE0F\u200D\s]+/gu, '').trim() || raw;
    const tone = stamp?.tone || MOOD_TONE_MAP[labelOnly] || 'mint';
    if (/^[\u{1F300}-\u{1FAFF}\u2600-\u27BF]/u.test(raw)) return { text: raw, tone };
    const emoji = MOOD_EMOJI_FALLBACK[raw] || '';
    return { text: emoji ? `${emoji} ${raw}` : raw, tone };
  }
</script>

{#if currentSub === 'selfcheck'}
  <SelfCheckPage />
{:else}
<div class="hist-page">
  {#if loading && !takes.length}
    <div class="summary-sheet empty-wrap">正在翻开你的声音手帐…</div>
  {:else if !takes.length}
    <div class="summary-sheet">
      <Empty
        title="手帐还是空白的"
        desc="开始录第一段声音，每天的点滴变化都会温柔地沉淀在这里。"
        actionText="去练习"
        onaction={() => ui.navigate('record')}
      />
      <button
        type="button"
        class="empty-self-entry {isSelfCheckDone ? 'is-done' : 'is-pending'}"
        onclick={() => ui.navigate('history/selfcheck')}
      >
        <span>{isSelfCheckDone ? '本周主观自评已记 ✓ · 点此查看详情' : '还没有录音，也可以先写一页「每周主观自评」'}</span>
        <span aria-hidden="true">›</span>
      </button>
    </div>
  {:else}
    <!-- 第一层：热力图与趋势舞台卡（4 格顶栏内嵌自评入口，释放首屏空间给记录列表） -->
    <div class="summary-sheet hist-stage">
      <div class="hist-stats-row">
        <div class="stat-box">
          <span class="stat-val tnum">{takes.length}</span>
          <span class="stat-lbl">总记录</span>
        </div>
        <div class="stat-box">
          <span class="stat-val tnum">{streakDays} 天</span>
          <span class="stat-lbl">连续练习</span>
        </div>
        <div class="stat-box">
          <span class="stat-val tnum">{favCount}</span>
          <span class="stat-lbl">已收藏</span>
        </div>
        <button
          type="button"
          class="stat-box stat-entry {isSelfCheckDone ? 'is-done' : 'is-pending'}"
          onclick={() => ui.navigate('history/selfcheck')}
          aria-label="进入每周主观自评"
        >
          <span class="stat-bow" aria-hidden="true">
            <svg width="11" height="11" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
              <path d="M12 12c-3-4-7.5-4.5-8.5-1.5S6.5 16 12 12z"></path>
              <path d="M12 12c3-4 7.5-4.5 8.5-1.5S17.5 16 12 12z"></path>
              <path d="M12 12l-2.5 6.5"></path>
              <path d="M12 12l2.5 6.5"></path>
            </svg>
          </span>
          <span class="stat-entry-val">
            <span class="stat-entry-dot" aria-hidden="true"></span>
            <span>{isSelfCheckDone ? '已记 ✓' : '待记 ›'}</span>
          </span>
          <span class="stat-lbl">每周自评</span>
        </button>
      </div>

      <div class="trend-head">
        <div class="trend-tabs" role="tablist" aria-label="手帐图表视图">
          <button
            type="button"
            role="tab"
            aria-selected={trendMetric === 'heatmap'}
            class="trend-tab {trendMetric === 'heatmap' ? 'active' : ''}"
            onclick={() => { trendMetric = 'heatmap'; }}
          >
            <span class="trend-dot dot-mint" aria-hidden="true"></span>
            <span>练习脚印</span>
          </button>
          <button
            type="button"
            role="tab"
            aria-selected={trendMetric === 'pitch'}
            class="trend-tab {trendMetric === 'pitch' ? 'active' : ''}"
            onclick={() => { trendMetric = 'pitch'; }}
          >
            <span class="trend-dot dot-sky" aria-hidden="true"></span>
            <span>音高 Hz</span>
          </button>
          <button
            type="button"
            role="tab"
            aria-selected={trendMetric === 'weight'}
            class="trend-tab {trendMetric === 'weight' ? 'active' : ''}"
            onclick={() => { trendMetric = 'weight'; }}
          >
            <span class="trend-dot dot-amber" aria-hidden="true"></span>
            <span>轻重 H1-H2</span>
          </button>
        </div>
      </div>

      {#if trendMetric === 'heatmap'}
        <div role="img" aria-label={`近 12 周练习脚印热力图，共 ${takes.length} 条记录`}>
          <canvas bind:this={heatmapCanvas} class="heatmap-canvas" aria-hidden="true"></canvas>
        </div>
      {:else}
        <div role="img" aria-label={trendMetric === 'pitch' ? '历史练习中位音高 Hz 变化趋势图' : '历史练习发声轻重 H1-H2 变化趋势图'}>
          <canvas bind:this={trendCanvas} class="trend-canvas" aria-hidden="true"></canvas>
        </div>
      {/if}
    </div>
  {/if}

  {#if !loading && takes.length}
    <!-- 第二层：筛选与批量对比条 -->
    <div class="filter-bar">
      <div class="row-gap-sm">
        <button
          type="button"
          aria-pressed={!filterFav}
          class="pill-toggle {!filterFav ? 'active' : ''}"
          onclick={() => { filterFav = false; }}
        >
          全部 ({takes.length})
        </button>
        <button
          type="button"
          aria-pressed={filterFav}
          class="pill-toggle {filterFav ? 'active' : ''}"
          onclick={() => { filterFav = true; }}
        >
          收藏 ({favCount})
        </button>
      </div>

      <button
        type="button"
        aria-pressed={batchMode}
        class="pill-toggle {batchMode ? 'active-sky' : ''}"
        onclick={() => {
          batchMode = !batchMode;
          selectedIds = new Set();
        }}
      >
        {batchMode ? '完成' : '导出与管理'}
      </button>
    </div>

    {#if batchMode}
      <div class="batch-bar">
        <div class="batch-left">
          <span class="batch-cnt tnum">已选 {selectedIds.size} 条</span>
          <button
            type="button"
            class="batch-btn btn-soft"
            disabled={visibleTakes.length === 0}
            onclick={toggleSelectAllVisible}
          >
            {allVisibleSelected ? '取消全选' : '全选'}
          </button>
        </div>
        <div class="row-gap-sm batch-actions">
          <button
            type="button"
            class="batch-btn btn-soft"
            disabled={selectedIds.size < 2}
            onclick={handleBatchCopyAi}
          >
            复制给 AI
          </button>
          <button
            type="button"
            class="batch-btn btn-sky"
            disabled={selectedIds.size < 2}
            onclick={handleBatchExportAi}
          >
            导出对比 (.md)
          </button>
          <button
            type="button"
            class="batch-btn btn-danger"
            disabled={selectedIds.size < 1}
            onclick={handleBatchDelete}
          >
            删除
          </button>
        </div>
        {#if selfChecks.length > 0}
          <label class="batch-privacy-opt">
            <input type="checkbox" bind:checked={includeSelfCheckInBatch} />
            <span>对比给 AI 时附带近 4 次自评与周记原文（默认关闭保护隐私）</span>
          </label>
        {/if}
      </div>
    {/if}

    <!-- 第三层：按天折叠的手帐列表 -->
    <div class="day-groups">
      {#each groupedDays as grp (grp.key)}
        {@const dayAll = isDayAllSelected(grp)}
        <div class="summary-sheet day-card">
          <div class="day-head-row {grp.isOpen ? 'is-open' : ''}">
            <button
              type="button"
              class="day-head"
              aria-expanded={grp.isOpen}
              onclick={() => toggleGroup(grp.key, grp.isOpen)}
            >
              <span class="day-title">{formatDayTitle(grp.key)}</span>
              <span class="day-meta">
                <span>{grp.items.length} 条</span>
                <svg class="day-chev {grp.isOpen ? 'open' : ''}" width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                  <polyline points="9 18 15 12 9 6"></polyline>
                </svg>
              </span>
            </button>
            {#if batchMode}
              <button
                type="button"
                class="day-sel-btn {dayAll ? 'is-all' : ''}"
                onclick={(e) => toggleDaySelection(e, grp)}
              >
                {dayAll ? '取消当天' : '全选当天'}
              </button>
            {/if}
          </div>

          {#if grp.isOpen}
            <div class="take-list">
              {#each grp.items as t (t.id)}
                {@const tNorm = normalizeStats(t)}
                {@const f0 = tNorm.medianF0}
                {@const h12 = tNorm.h1h2}
                {@const checked = selectedIds.has(t.id)}
                {@const seal = t.stamp?.mood ? parseMoodSeal(t.stamp) : null}
                <!-- svelte-ignore a11y_click_events_have_key_events -->
                <div
                  class="take-item {checked ? 'is-selected' : ''} {seal ? `has-seal seal-${seal.tone}` : ''}"
                  role="button"
                  tabindex="0"
                  aria-pressed={batchMode ? checked : undefined}
                  onclick={() => openTakeAnalysis(t)}
                  onkeydown={(e) => {
                    if (e.key === 'Enter' || e.key === ' ') {
                      e.preventDefault();
                      openTakeAnalysis(t);
                    }
                  }}
                >
                  {#if batchMode}
                    <span class="check-dot {checked ? 'checked' : ''}">{checked ? '✓' : ''}</span>
                  {/if}

                  <div class="take-main">
                    <div class="take-top">
                      <strong class="take-name">{t.setName || '自由表达'}</strong>
                      <span class="take-time tnum">{formatTimeOnly(t.ts)}</span>
                      {#if seal}
                        <span class="mood-tag tone-{seal.tone}" title={t.stamp.throat || ''}>{seal.text}</span>
                      {/if}
                    </div>
                    <div class="take-metrics tnum">
                      <span>{f0 ? `${Math.round(f0)} Hz (${pitchName(f0)})` : '音高未测出'}</span>
                      <span>·</span>
                      <span>{h12 != null ? `H1-H2 ${h12 > 0 ? '+' : ''}${h12.toFixed(1)} dB` : '开商待测'}</span>
                    </div>
                  </div>

                  {#if !batchMode}
                    <button
                      type="button"
                      class="fav-btn {t.fav ? 'is-fav' : ''}"
                      onclick={(e) => toggleFav(e, t)}
                      aria-label="切换收藏"
                    >
                      <svg width="16" height="16" viewBox="0 0 24 24" fill={t.fav ? 'currentColor' : 'none'} stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                        <polygon points="12 2 15.09 8.26 22 9.27 17 14.14 18.18 21.02 12 17.77 5.82 21.02 7 14.14 2 9.27 8.91 8.26 12 2"></polygon>
                      </svg>
                    </button>
                  {/if}
                </div>
              {/each}
            </div>
          {/if}
        </div>
      {/each}
    </div>
  {/if}
</div>
{/if}

<style>
  .hist-page {
    display: flex;
    flex-direction: column;
    gap: 12px;
  }
  .empty-wrap {
    text-align: center;
    padding: 32px 16px;
    color: var(--ink-3);
  }

  .hist-stage {
    margin-bottom: 0;
  }

  .hist-stats-row {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 6px;
    margin-bottom: 12px;
  }
  .stat-box {
    background: var(--paper-3);
    border: 1px solid var(--hairline);
    border-radius: var(--radius-md);
    padding: 9px 4px;
    text-align: center;
    display: flex;
    flex-direction: column;
    justify-content: center;
    gap: 2px;
    min-width: 0;
  }
  .stat-entry {
    position: relative;
    cursor: pointer;
    background: linear-gradient(160deg, var(--paper-card) 0%, var(--paper-3) 100%);
    border: 1px solid var(--border-soft);
    box-shadow: inset 0 1.5px 0 var(--sheet-highlight), var(--shadow);
    transition: transform 0.12s ease, box-shadow 0.12s ease;
  }
  .stat-entry:active {
    transform: scale(0.97);
  }
  .stat-bow {
    position: absolute;
    top: 4px;
    right: 5px;
    opacity: 0.72;
    line-height: 1;
    pointer-events: none;
  }
  .stat-entry.is-pending .stat-bow { color: var(--accent); }
  .stat-entry.is-done .stat-bow { color: var(--crayon-mint-ink); }
  .stat-entry.is-pending {
    background: linear-gradient(160deg, var(--paper-card) 0%, var(--accent-soft) 100%);
    border-color: var(--border-soft);
    border-top: 2px solid var(--accent);
  }
  .stat-entry.is-done {
    background: linear-gradient(160deg, var(--paper-card) 0%, var(--crayon-mint-soft) 100%);
    border-color: var(--border-soft);
    border-top: 2px solid var(--crayon-mint);
  }
  .stat-entry-val {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    gap: 4px;
    font-size: var(--fs-13);
    font-weight: 700;
    line-height: 1.3;
  }
  .stat-entry.is-pending .stat-entry-val {
    color: var(--crayon-coral-ink);
  }
  .stat-entry.is-done .stat-entry-val {
    color: var(--crayon-mint-ink);
  }
  .stat-entry-dot {
    width: 6px;
    height: 6px;
    border-radius: 50%;
    flex-shrink: 0;
  }
  .stat-entry.is-pending .stat-entry-dot {
    background: var(--accent);
  }
  .stat-entry.is-done .stat-entry-dot {
    background: var(--crayon-mint);
  }
  .empty-self-entry {
    width: 100%;
    margin-top: 10px;
    padding: 9px 12px;
    border-radius: var(--radius-sm);
    border: 1px solid var(--border-soft);
    background: var(--paper-3);
    color: var(--ink-2);
    font-size: var(--fs-12);
    font-weight: 600;
    display: flex;
    align-items: center;
    justify-content: space-between;
    cursor: pointer;
    box-shadow: inset 0 1px 0 var(--sheet-highlight), var(--shadow);
  }
  .empty-self-entry.is-pending {
    background: linear-gradient(160deg, var(--paper-card) 0%, var(--accent-soft) 100%);
    color: var(--accent-ink);
    border-color: var(--border-soft);
    border-top: 2px solid var(--accent);
  }
  .empty-self-entry.is-done {
    background: var(--crayon-mint-soft);
    color: var(--crayon-mint-ink);
    border-color: var(--crayon-mint);
  }
  .stat-val {
    font-size: var(--fs-18);
    font-weight: 700;
    color: var(--ink-1);
  }
  .stat-lbl {
    font-size: var(--fs-11);
    color: var(--ink-3);
  }

  .heatmap-canvas {
    width: 100%;
    height: 136px;
    display: block;
  }

  .trend-head {
    display: flex;
    align-items: center;
    justify-content: flex-start;
    margin-bottom: 8px;
  }
  .trend-tabs {
    display: inline-flex;
    flex-wrap: wrap;
    background: var(--paper-3);
    border: 1px solid var(--hairline);
    padding: 3px;
    border-radius: 999px;
    gap: 2px;
  }
  .trend-tab {
    border: 1px solid transparent;
    background: transparent;
    color: var(--ink-2);
    font-size: var(--fs-11);
    font-weight: 600;
    padding: 4px 10px;
    border-radius: 999px;
    cursor: pointer;
    display: inline-flex;
    align-items: center;
    gap: 5px;
    white-space: nowrap;
    transition: background 0.15s ease, color 0.15s ease, border-color 0.15s ease;
  }
  .trend-tab.active {
    background: var(--paper-card);
    color: var(--ink-1);
    border-color: var(--border-soft);
    box-shadow: var(--shadow);
  }
  .trend-dot {
    width: 6px;
    height: 6px;
    border-radius: 50%;
    opacity: 0.45;
    flex-shrink: 0;
  }
  .trend-tab.active .trend-dot {
    opacity: 1;
  }
  .trend-dot.dot-sky { background: var(--crayon-sky); }
  .trend-dot.dot-amber { background: var(--crayon-amber); }
  .trend-dot.dot-mint { background: var(--crayon-mint); }

  .trend-canvas {
    width: 100%;
    height: 144px;
    display: block;
  }

  .filter-bar {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 8px;
  }
  .pill-toggle {
    border: 1px solid var(--border-soft);
    background: var(--paper-card);
    color: var(--ink-2);
    font-size: var(--fs-12);
    font-weight: 600;
    padding: 6px 12px;
    border-radius: 999px;
    cursor: pointer;
    box-shadow: var(--shadow);
  }
  .pill-toggle.active {
    background: var(--crayon-coral-soft);
    color: var(--crayon-coral-ink);
    border-color: var(--crayon-coral);
  }
  .pill-toggle.active-sky {
    background: var(--crayon-sky-soft);
    color: var(--crayon-sky-ink);
    border-color: var(--crayon-sky);
  }

  .batch-bar {
    display: flex;
    align-items: center;
    justify-content: space-between;
    flex-wrap: wrap;
    gap: 8px;
    padding: 10px 14px;
    background: var(--crayon-sky-soft);
    border-radius: var(--radius-md);
  }
  .batch-left {
    display: inline-flex;
    align-items: center;
    gap: 8px;
  }
  .batch-actions {
    flex-wrap: wrap;
    justify-content: flex-end;
  }
  .batch-privacy-opt {
    flex-basis: 100%;
    display: inline-flex;
    align-items: center;
    gap: 6px;
    font-size: var(--fs-11);
    color: var(--crayon-sky-ink);
    cursor: pointer;
    padding-top: 2px;
  }
  .batch-privacy-opt input {
    margin: 0;
    accent-color: var(--crayon-sky-solid);
  }
  .batch-cnt {
    font-size: var(--fs-13);
    font-weight: 600;
    color: var(--crayon-sky-ink);
  }
  .batch-btn {
    border: none;
    border-radius: 999px;
    padding: 6px 12px;
    font-size: var(--fs-12);
    font-weight: 600;
    cursor: pointer;
    white-space: nowrap;
  }
  .batch-btn.btn-soft {
    background: var(--paper-card);
    color: var(--crayon-sky-ink);
    border: 1px solid var(--border-soft);
  }
  .batch-btn.btn-sky {
    background: var(--crayon-sky);
    color: var(--rose-on);
  }
  .batch-btn.btn-danger {
    background: var(--crayon-coral-soft);
    color: var(--danger-ink);
  }
  .batch-btn:disabled {
    opacity: 0.45;
    cursor: not-allowed;
  }

  .day-groups {
    display: flex;
    flex-direction: column;
    gap: 10px;
  }
  .day-card {
    margin-bottom: 0;
    padding: 12px 14px;
  }
  .day-head-row {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 8px;
  }
  .day-head-row.is-open {
    border-bottom: 1px dashed var(--border-soft);
    padding-bottom: 8px;
  }
  .day-head {
    flex: 1;
    min-width: 0;
    border: none;
    background: transparent;
    display: flex;
    align-items: center;
    justify-content: space-between;
    cursor: pointer;
    padding: 2px 0;
    text-align: left;
  }
  .day-sel-btn {
    flex-shrink: 0;
    border: 1px solid var(--border-soft);
    background: var(--paper-3);
    color: var(--ink-2);
    border-radius: 999px;
    padding: 3px 10px;
    font-size: var(--fs-11);
    font-weight: 600;
    cursor: pointer;
    white-space: nowrap;
  }
  .day-sel-btn.is-all {
    background: var(--crayon-mint-soft);
    color: var(--crayon-mint-ink);
    border-color: var(--crayon-mint);
  }
  .day-title {
    font-size: var(--fs-14);
    font-weight: 700;
    color: var(--ink-1);
    display: inline-flex;
    align-items: center;
    gap: 8px;
  }
  .day-title::before {
    content: '';
    width: 3px;
    height: 14px;
    border-radius: 3px;
    background: var(--crayon-mint);
    flex-shrink: 0;
  }
  .day-meta {
    font-size: var(--fs-12);
    color: var(--ink-3);
    display: inline-flex;
    align-items: center;
    gap: 4px;
  }
  .day-chev {
    transition: transform 0.2s ease;
  }
  .day-chev.open {
    transform: rotate(90deg);
  }

  .take-list {
    display: flex;
    flex-direction: column;
    gap: 8px;
    margin-top: 10px;
  }
  .take-item {
    display: flex;
    align-items: center;
    gap: 10px;
    background: var(--paper-3);
    border-radius: var(--radius-md);
    padding: 11px 12px;
    border: 1px solid var(--hairline);
    box-shadow: inset 0 1px 0 var(--seal-highlight);
    cursor: pointer;
    transition: transform 0.1s ease, border-color 0.15s ease;
  }
  .take-item:active {
    transform: scale(0.99);
  }
  .take-item.has-seal {
    border-left-width: 3px;
  }
  .take-item.seal-mint     { border-left-color: var(--crayon-mint); }
  .take-item.seal-coral    { border-left-color: var(--crayon-coral); }
  .take-item.seal-sky      { border-left-color: var(--crayon-sky); }
  .take-item.seal-lavender { border-left-color: var(--crayon-lavender); }
  .take-item.seal-indigo   { border-left-color: var(--crayon-indigo); }
  .take-item.is-selected {
    border-color: var(--crayon-sky);
    background: var(--crayon-sky-soft);
  }

  .check-dot {
    width: 22px;
    height: 22px;
    border-radius: 50%;
    border: 1.5px solid var(--ink-3);
    display: inline-flex;
    align-items: center;
    justify-content: center;
    font-size: var(--fs-12);
    flex-shrink: 0;
  }
  .check-dot.checked {
    background: var(--crayon-sky);
    border-color: var(--crayon-sky);
    color: var(--rose-on);
  }

  .take-main {
    flex: 1;
    min-width: 0;
  }
  .take-top {
    display: flex;
    align-items: center;
    gap: 6px;
    margin-bottom: 3px;
  }
  .take-name {
    font-size: var(--fs-13);
    color: var(--ink-1);
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
  }
  .take-time {
    font-size: var(--fs-11);
    color: var(--ink-3);
  }
  .mood-tag {
    font-size: var(--fs-10);
    font-weight: 600;
    background: var(--crayon-mint-soft);
    color: var(--crayon-mint-ink);
    border: 1px solid var(--hairline);
    box-shadow: inset 0 1px 0 var(--seal-highlight);
    padding: 2px 8px;
    border-radius: 999px;
    flex-shrink: 0;
  }
  .mood-tag.tone-coral {
    background: var(--crayon-coral-soft);
    color: var(--crayon-coral-ink);
  }
  .mood-tag.tone-sky {
    background: var(--crayon-sky-soft);
    color: var(--crayon-sky-ink);
  }
  .mood-tag.tone-lavender {
    background: var(--crayon-lavender-soft);
    color: var(--crayon-lavender-ink);
  }
  .mood-tag.tone-indigo {
    background: var(--crayon-indigo-soft);
    color: var(--crayon-indigo-ink);
  }
  .take-metrics {
    display: flex;
    gap: 6px;
    font-size: var(--fs-11);
    color: var(--ink-2);
  }

  .fav-btn {
    border: none;
    background: transparent;
    font-size: var(--fs-18);
    color: var(--ink-3);
    cursor: pointer;
    padding: 4px;
    transition: color 0.18s ease, transform 0.16s cubic-bezier(0.22, 1, 0.36, 1);
  }
  .fav-btn:active {
    transform: scale(0.86);
  }
  .fav-btn.is-fav {
    color: var(--crayon-amber);
    animation: starPop 0.28s cubic-bezier(0.22, 1, 0.36, 1);
  }
  @keyframes starPop {
    0%   { transform: scale(1); }
    45%  { transform: scale(1.24); }
    100% { transform: scale(1); }
  }
</style>
