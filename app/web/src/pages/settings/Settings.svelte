<script>
  import { onMount } from 'svelte';
  import { ALGO_VERSION } from '../../core/index.js';
  import { BASELINE_STEPS, PALETTE_LIST, applyPalette } from '../../main.js';
  import { settings } from '../../state/settings.svelte.js';
  import { ui } from '../../state/ui.svelte.js';
  import { TakeStore } from '../../store/takes.js';
  import { confirmDlg } from '../../ui/dialog.js';

  const DUR_STEPS = [60, 120, 180, 300];
  const APP_VERSION = '2.2.0';
  const VIEW_NAMES = {
    record: '练习',
    analysis: '分析',
    history: '手帐',
    mindset: '指南',
    library: '素材库',
  };
  const backView = $derived((ui.prevView && ui.prevView !== 'settings') ? ui.prevView : 'record');
  const backLabel = $derived(VIEW_NAMES[backView] || '练习');
  const storageSizeText = $derived.by(() => {
    const b = settings.takeBytes || 0;
    if (b <= 0) return '0 KB';
    if (b >= 1024 * 1024) return `${(b / (1024 * 1024)).toFixed(1)} MB`;
    return `${Math.max(1, Math.round(b / 1024))} KB`;
  });
  const RELEASES_LATEST_URL = 'https://github.com/xling001/radio-diary/releases/latest';
  const RELEASES_API_URL = 'https://api.github.com/repos/xling001/radio-diary/releases/latest';

  let updateState = $state('idle'); // 'idle' | 'checking' | 'latest' | 'available' | 'android' | 'error'
  let updateTag = $state('');
  let updateUrl = $state(RELEASES_LATEST_URL);
  let updateNote = $state('');

  function compareSemver(a, b) {
    const pa = String(a || '').replace(/^v/i, '').split('.').map((n) => parseInt(n, 10) || 0);
    const pb = String(b || '').replace(/^v/i, '').split('.').map((n) => parseInt(n, 10) || 0);
    for (let i = 0; i < Math.max(pa.length, pb.length); i++) {
      const da = pa[i] || 0;
      const db = pb[i] || 0;
      if (da > db) return 1;
      if (da < db) return -1;
    }
    return 0;
  }

  async function handleCheckUpdate() {
    const isAndroidShell = typeof window !== 'undefined' && Boolean(window.DshFile);
    if (isAndroidShell) {
      updateState = 'android';
      updateUrl = RELEASES_LATEST_URL;
      updateNote = `当前为 v${APP_VERSION}。Android 客户端为守住「零联网权限」隐私边界，不内置联网请求；点下方按钮即可在系统浏览器打开 GitHub Releases 查看最新版。`;
      return;
    }

    updateState = 'checking';
    updateNote = '';
    const ctrl = typeof AbortController !== 'undefined' ? new AbortController() : null;
    const timer = ctrl ? setTimeout(() => ctrl.abort(), 6500) : null;
    try {
      const res = await fetch(RELEASES_API_URL, {
        headers: { Accept: 'application/vnd.github+json' },
        signal: ctrl ? ctrl.signal : undefined,
      });
      if (!res.ok) throw new Error(`HTTP ${res.status}`);
      const data = await res.json();
      const latestTag = String(data?.tag_name || '').trim();
      updateTag = latestTag;
      updateUrl = String(data?.html_url || RELEASES_LATEST_URL);
      if (latestTag && compareSemver(latestTag, APP_VERSION) > 0) {
        updateState = 'available';
        updateNote = `发现新版本 ${latestTag}（当前 v${APP_VERSION}），可前往 Releases 页面下载更新。`;
      } else {
        updateState = 'latest';
        updateNote = `当前 v${APP_VERSION} 已经是最新版本。`;
      }
    } catch {
      updateState = 'error';
      updateUrl = RELEASES_LATEST_URL;
      updateNote = '暂时没连上 GitHub，可直接点下方链接前往 Releases 页面查看。';
    } finally {
      if (timer) clearTimeout(timer);
    }
  }

  onMount(() => {
    settings.refreshMetrics();
    const unsub = ui.subscribe((route) => {
      if (route.view === 'settings') settings.refreshMetrics();
    });
    return unsub;
  });

  function showMsg(msg) {
    if (typeof window !== 'undefined' && typeof window.showNotice === 'function') {
      window.showNotice(msg);
    }
  }

  function pickFloorHz(hz) {
    settings.floorTargetHz = hz;
    try { localStorage.setItem('tv.floorHz', String(hz)); } catch {}
    showMsg(`安全托底线已设为 ${hz} Hz`);
  }

  function pickMaxDur(sec) {
    settings.maxRecSecs = sec;
    try { localStorage.setItem('tv.maxDur', String(sec)); } catch {}
    showMsg(`单次最长录音设为 ${sec} 秒`);
  }

  function pickPalette(p) {
    applyPalette(p.id, true);
    showMsg(`已切换为「${p.name}」`);
  }

  async function handleClearHistory() {
    const ok = await confirmDlg(
      '清空全部录音与手帐曲线？',
      '所有保存在本机的练习音频和曲线记录都会被清掉，且无法找回（你在「每周主观自评」里写下的文字与周记会安全保留）。确定吗？',
      '清空录音',
      '先留着',
      true
    );
    if (!ok) return;
    await TakeStore.clear();
    await settings.refreshMetrics();
    showMsg('已清空录音记录（自评文字已保留）');
  }
</script>

<div class="set-page">
  <div class="set-top">
    <button type="button" class="back-pill" onclick={() => ui.navigate(backView)}>
      ← 返回{backLabel}
    </button>
  </div>

  <!-- 录制设置 -->
  <section class="summary-sheet set-card">
    <h2 class="summary-sheet-title">录制设置</h2>

    <div class="set-block">
      <div class="set-block-head">
        <div>
          <div class="set-lbl">低音托底线</div>
          <div class="set-desc">用来参考说话时有没有掉破设定低音，可按自己的舒适区间随时调整。</div>
        </div>
        <strong class="tnum set-badge">{settings.floorTargetHz} Hz</strong>
      </div>
      <div class="chip-grid-4" role="group" aria-label="低音托底线频率">
        {#each BASELINE_STEPS as hz}
          <button
            type="button"
            aria-pressed={settings.floorTargetHz === hz}
            class="opt-chip tnum {settings.floorTargetHz === hz ? 'active' : ''}"
            onclick={() => pickFloorHz(hz)}
          >
            {hz} Hz
          </button>
        {/each}
      </div>
    </div>

    <div class="set-block">
      <div class="set-block-head">
        <div class="set-lbl">单次最长录音时长</div>
        <strong class="tnum set-badge">{settings.maxRecSecs} 秒</strong>
      </div>
      <div class="chip-grid-4" role="group" aria-label="单次最长录音时长">
        {#each DUR_STEPS as sec}
          <button
            type="button"
            aria-pressed={settings.maxRecSecs === sec}
            class="opt-chip tnum {settings.maxRecSecs === sec ? 'active' : ''}"
            onclick={() => pickMaxDur(sec)}
          >
            {sec} 秒
          </button>
        {/each}
      </div>
      {#if settings.maxRecSecs === 300}
        <div class="set-desc">5 分钟档适合清唱整首歌，单条无损音频约占 25～30 MB 本地空间。</div>
      {/if}
    </div>

    <div class="set-row">
      <div>
        <div class="set-lbl">录完后自动跳转分析页</div>
        <div class="set-desc">关闭后录完会留在当前练习页，适合连续多条跟练</div>
      </div>
      <button
        type="button"
        role="switch"
        aria-checked={settings.autoJump}
        aria-label="录完后自动跳转分析页"
        class="inline-switch {settings.autoJump ? 'is-on' : 'is-off'}"
        onclick={() => settings.toggleAutoJump()}
      >
        <span class="isw-state">{settings.autoJump ? '开' : '关'}</span>
        <span class="isw-knob"></span>
      </button>
    </div>

    <div class="set-row">
      <div>
        <div class="set-lbl">麦克风状态</div>
        <div class="set-desc">{settings.micDesc}</div>
      </div>
      <button type="button" class="mini-check-btn" onclick={() => { settings.refreshMetrics(); showMsg('已重新检查设备支持情况'); }}>
        检查
      </button>
    </div>
  </section>

  <!-- 主题配色 -->
  <section class="summary-sheet set-card">
    <h2 class="summary-sheet-title">主题配色</h2>

    <div class="palette-grid" role="group" aria-label="主题配色">
      {#each PALETTE_LIST as p (p.id)}
        <button
          type="button"
          aria-pressed={settings.palettePref === p.id}
          class="palette-chip {settings.palettePref === p.id ? 'active' : ''}"
          onclick={() => pickPalette(p)}
        >
          <span class="swatch-dot sw-{p.id}" aria-hidden="true"></span>
          <span class="palette-meta">
            <strong class="palette-name">{p.name}</strong>
            <span class="palette-desc">{p.desc}</span>
          </span>
        </button>
      {/each}
    </div>
  </section>

  <!-- 版本更新与手动检查（绝不自动联网） -->
  <section class="summary-sheet set-card">
    <h2 class="summary-sheet-title">版本更新</h2>
    <div class="set-row">
      <div>
        <div class="set-lbl tnum">当前版本 v{APP_VERSION}</div>
        <div class="set-desc">平时完全离线运行，仅在你手动点击时才查看版本</div>
      </div>
      <button
        type="button"
        class="mini-check-btn"
        disabled={updateState === 'checking'}
        onclick={handleCheckUpdate}
      >
        {updateState === 'checking' ? '查询中…' : '检查更新'}
      </button>
    </div>

    {#if updateState !== 'idle' && updateNote}
      <div class="update-box tone-{updateState === 'available' ? 'coral' : (updateState === 'latest' ? 'mint' : 'sky')}">
        <p class="update-msg">{updateNote}</p>
        {#if updateState === 'available' || updateState === 'android' || updateState === 'error'}
          <a
            class="update-link"
            href={updateUrl}
            target="_blank"
            rel="noopener noreferrer"
          >
            前往 GitHub Releases 查看{updateTag ? ` (${updateTag})` : ''} ↗
          </a>
        {/if}
      </div>
    {/if}
  </section>

  <!-- 本机手帐数据 -->
  <section class="summary-sheet set-card">
    <h2 class="summary-sheet-title">本地数据</h2>
    <div class="set-row">
      <div>
        <div class="set-lbl">全部数据仅存于你的设备本地</div>
        <div class="set-desc tnum">
          当前共保存 {settings.takeCount} 条练习记录与音频（音频约占 {storageSizeText}，清空不影响自评文字）
        </div>
      </div>
      <button
        type="button"
        class="danger-pill"
        disabled={settings.takeCount === 0}
        onclick={handleClearHistory}
      >
        清空录音
      </button>
    </div>
  </section>

  <div class="ver-foot">
    电波日记 v{APP_VERSION} · 声学内核 v{ALGO_VERSION} · Soft Crayon
  </div>
</div>

<style>
  .set-page {
    display: flex;
    flex-direction: column;
    gap: 12px;
  }

  .back-pill {
    border: 1px solid var(--border-soft);
    background: var(--paper-card);
    color: var(--ink-1);
    font-size: var(--fs-12);
    font-weight: 600;
    padding: 7px 14px;
    border-radius: 999px;
    box-shadow: var(--shadow);
    cursor: pointer;
  }

  .set-card {
    margin-bottom: 0;
    display: flex;
    flex-direction: column;
    gap: 14px;
  }

  .set-block {
    display: flex;
    flex-direction: column;
    gap: 8px;
    padding-bottom: 12px;
    border-bottom: 1px solid var(--hairline);
  }
  .set-block:last-child {
    border-bottom: none;
    padding-bottom: 0;
  }

  .set-block-head {
    display: flex;
    align-items: flex-start;
    justify-content: space-between;
    gap: 10px;
  }

  .set-row {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 12px;
    padding-bottom: 12px;
    border-bottom: 1px solid var(--hairline);
  }
  .set-row:last-child {
    border-bottom: none;
    padding-bottom: 0;
  }

  .set-row > div:first-child {
    min-width: 0;
    flex: 1;
  }

  .set-lbl {
    font-size: var(--fs-14);
    font-weight: 600;
    color: var(--ink-1);
  }
  .set-desc {
    font-size: var(--fs-11);
    color: var(--ink-3);
    margin-top: 2px;
    line-height: 1.45;
  }
  .set-badge {
    font-size: var(--fs-13);
    color: var(--accent-ink);
    background: var(--accent-soft);
    padding: 2px 9px;
    border-radius: 999px;
    white-space: nowrap;
  }

  .inline-switch {
    position: relative;
    appearance: none;
    width: 48px;
    height: 26px;
    border-radius: 999px;
    border: 1px solid var(--border-soft);
    background: var(--paper-groove);
    padding: 0 7px;
    display: inline-flex;
    align-items: center;
    cursor: pointer;
    flex-shrink: 0;
    transition: background-color 0.2s ease, border-color 0.2s ease, transform 0.12s ease;
  }
  .inline-switch:active {
    transform: scale(0.95);
  }
  .inline-switch.is-on {
    background: var(--accent-fill);
    border-color: var(--accent-fill);
  }
  .isw-state {
    font-size: var(--fs-11);
    font-weight: 700;
    line-height: 1;
    width: 100%;
    transition: color 0.18s ease;
  }
  .inline-switch.is-on .isw-state {
    color: var(--accent-on);
    text-align: left;
  }
  .inline-switch.is-off .isw-state {
    color: var(--ink-3);
    text-align: right;
  }
  .isw-knob {
    position: absolute;
    top: 2px;
    left: 2px;
    width: 20px;
    height: 20px;
    border-radius: 50%;
    background: var(--paper-2);
    box-shadow: var(--shadow);
    transition: transform 0.22s cubic-bezier(0.34, 1.56, 0.64, 1);
  }
  .inline-switch.is-on .isw-knob {
    transform: translateX(22px);
  }

  .chip-grid-4 {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 6px;
  }

  .opt-chip {
    border: 1px solid var(--border-soft);
    background: var(--paper-3);
    color: var(--ink-2);
    font-size: var(--fs-12);
    font-weight: 600;
    padding: 8px 6px;
    border-radius: var(--radius-sm);
    cursor: pointer;
    text-align: center;
  }
  .opt-chip.active {
    background: var(--accent-fill);
    color: var(--accent-on);
    border-color: var(--accent-fill);
  }

  .palette-grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 8px;
  }
  .palette-chip {
    display: flex;
    align-items: center;
    gap: 9px;
    border: 1px solid var(--border-soft);
    background: var(--paper-3);
    border-radius: var(--radius-sm);
    padding: 8px 10px;
    cursor: pointer;
    text-align: left;
    transition: border-color 0.18s cubic-bezier(0.22, 1, 0.36, 1), background-color 0.18s ease, transform 0.14s ease;
  }
  .palette-chip:active {
    transform: scale(0.97);
  }
  .palette-chip.active {
    background: var(--accent-soft);
    border-color: var(--accent);
    box-shadow: var(--shadow);
  }
  .swatch-dot {
    width: 22px;
    height: 22px;
    border-radius: 50%;
    border: 1px solid var(--border-soft);
    flex-shrink: 0;
  }
  .swatch-dot.sw-coral {
    background: var(--sw-coral-fg);
    box-shadow: inset 0 0 0 3px var(--sw-coral-bg), var(--shadow);
  }
  .swatch-dot.sw-lavender {
    background: var(--sw-lavender-fg);
    box-shadow: inset 0 0 0 3px var(--sw-lavender-bg), var(--shadow);
  }
  .swatch-dot.sw-sage {
    background: var(--sw-sage-fg);
    box-shadow: inset 0 0 0 3px var(--sw-sage-bg), var(--shadow);
  }
  .swatch-dot.sw-sakura {
    background: var(--sw-sakura-fg);
    box-shadow: inset 0 0 0 3px var(--sw-sakura-bg), var(--shadow);
  }
  .palette-meta {
    display: flex;
    flex-direction: column;
    min-width: 0;
  }
  .palette-name {
    font-size: var(--fs-12);
    font-weight: 700;
    color: var(--ink-1);
    line-height: 1.3;
  }
  .palette-chip.active .palette-name {
    color: var(--accent-ink);
  }
  .palette-desc {
    font-size: var(--fs-10);
    color: var(--ink-3);
    line-height: 1.3;
  }

  .mini-check-btn {
    border: 1px solid var(--border-soft);
    background: var(--paper-3);
    color: var(--ink-1);
    font-size: var(--fs-12);
    font-weight: 600;
    padding: 7px 14px;
    border-radius: 999px;
    cursor: pointer;
    white-space: nowrap;
    flex-shrink: 0;
  }

  .danger-pill {
    border: none;
    background: var(--crayon-coral-soft);
    color: var(--danger-ink);
    font-size: var(--fs-12);
    font-weight: 600;
    padding: 7px 14px;
    border-radius: 999px;
    cursor: pointer;
    flex-shrink: 0;
  }
  .danger-pill:disabled {
    opacity: 0.45;
    cursor: not-allowed;
  }

  .ver-foot {
    text-align: center;
    font-size: var(--fs-11);
    color: var(--ink-3);
    padding: 4px 0 8px;
  }

  .update-box {
    padding: 10px 12px;
    border-radius: var(--radius-sm);
    background: var(--paper-3);
    border: 1px solid var(--hairline);
    display: flex;
    flex-direction: column;
    gap: 8px;
  }
  .update-box.tone-coral {
    background: var(--crayon-coral-soft);
    border-color: var(--crayon-coral);
  }
  .update-box.tone-mint {
    background: var(--crayon-mint-soft);
    border-color: var(--crayon-mint);
  }
  .update-msg {
    margin: 0;
    font-size: var(--fs-12);
    color: var(--ink-1);
    line-height: 1.5;
  }
  .update-link {
    align-self: flex-start;
    display: inline-flex;
    align-items: center;
    font-size: var(--fs-12);
    font-weight: 600;
    color: var(--crayon-sky-ink);
    background: var(--crayon-sky-soft);
    padding: 5px 12px;
    border-radius: 999px;
    text-decoration: none;
  }
</style>
