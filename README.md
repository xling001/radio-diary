<p align="center">
  <img src="./assets/social-preview.png" alt="电波日记 MtF 版 · 面向跨性别女性的纯本地嗓音练习手帐" width="100%" />
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-lightgrey.svg" alt="License: MIT" /></a>
  <a href="https://github.com/xling001/radio-diary/releases/latest"><img src="https://img.shields.io/badge/Release-v2.2.2-5BCEFA.svg" alt="Release v2.2.2" /></a>
  <a href="https://xling001.github.io/radio-diary/"><img src="https://img.shields.io/badge/Web%20PWA-iOS%20%26%20Desktop-7BC2BC.svg" alt="Web PWA Online" /></a>
  <img src="https://img.shields.io/badge/Focus-MtF%20%2F%20Transfemme-F5A9B8.svg" alt="MtF Focused" />
  <img src="https://img.shields.io/badge/Privacy-100%25%20Offline-7BB4D8.svg" alt="100% Offline" />
  <img src="https://img.shields.io/badge/Platform-Android%20%7C%20iOS%20Web-E6B8A2.svg" alt="Platform Android and iOS Web" />
  <a href="CONTRIBUTING.md"><img src="https://img.shields.io/badge/PRs-welcome-f5a9b8.svg" alt="PRs Welcome" /></a>
</p>

# 电波日记 MtF 版 (Radio Diary · MtF Edition)

> **面向跨性别女性（MtF）的纯本地嗓音练习手帐**  
> 零联网上传 · 去病理化表达 · 离线声学反馈 · 水彩练习手帐 · 外部 AI 导出联动

---

## 🔗 快速入口

| 入口 | 说明 | 链接 |
| :--- | :--- | :--- |
| 🌐 **在线网页版（PWA）** | **免安装即用**，适合 iOS Safari（「添加到主屏幕」可离线使用）与桌面浏览器，纯本地计算 | 👉 [打开在线网页版](https://xling001.github.io/radio-diary/) |
| ⚡ **Android 安装包（国内高速分流）** | **蓝奏云免登录直下**，国内网络推荐（提取密码：`1cvt`） | 👉 [蓝奏云高速下载](https://wwbhg.lanzouv.com/b0o0ji4bc) |
| 📦 **Android 安装包（GitHub 官方）** | 官方正式版 APK（当前 `v2.2.2`）与全版本历史更新日志 | 👉 [GitHub Releases](https://github.com/xling001/radio-diary/releases/latest) |
| 📖 **配套知识库（在线交互阅读）** | 普通话嗓音训练解剖、现代声学双支柱与实验语音学常模手册 | 👉 [国内加速站](https://mandarin-tone-formant.pages.dev/) · [GitHub Pages](https://xling001.github.io/transvoice-mandarin-handbook/) |
| 📚 **配套知识库（开源仓库）** | 完整知识库 Markdown 原文、版本演进与社区反馈 | 👉 [transvoice-mandarin-handbook](https://github.com/xling001/transvoice-mandarin-handbook) |

<sub>完整版本演进记录请查阅 [CHANGELOG.md](CHANGELOG.md)。</sub>

---

## 🌸 这是什么？适合谁？

**电波日记 MtF 版**是一款完全在设备本地离线运行的嗓音练习记录与声学辅助工具，帮助你用温和、直观、无焦虑的方式观察并记录自己的发声变化。

- **主要面向跨性别女性（MtF / Transfeminine）**：内置声学参考带（可调安全托底线 150–165 Hz、女声参考区 > 175 Hz、前高元音共鸣 $\Delta F$ 等）、去病理化提示文案、分场景普通话素材库及实践指南，均以服务跨性别女性的日常练习为设计目标。
- **欢迎跨性别男性、非二元群体与人声探索者复用算法**：如果你有声音男性化需求（如 **跨性别男性 / FtM** 关注音域下探与共鸣下沉），或是有中性与多元声线探索需求的 **非二元（Non-binary）群体** 与开发者，非常欢迎自由参考与复用本项目的开源离线 DSP 声学引擎（YIN 基频追踪、LPC 共振峰与 $\Delta F$、$H_1-H_2$ 音重、Jitter / Shimmer / HNR / CPP、咝音重心等）。

---

## 📱 实机界面预览

<table>
  <tr>
    <td align="center" width="33%">
      <img src="./assets/screenshots/01-practice-script.jpg" width="220" alt="练习页 · 读素材与实时音高曲线" /><br />
      <sub><b>练习 · 分场景跟读与实时音高</b><br />眉批提示 · 160 Hz 托底参照线</sub>
    </td>
    <td align="center" width="33%">
      <img src="./assets/screenshots/02-analysis-pitch.jpg" width="220" alt="分析页 · 音高与声带状态" /><br />
      <sub><b>分析 · 音高与声带振动指标</b><br />音区分布 · H1-H2 / HNR / 抖动</sub>
    </td>
    <td align="center" width="33%">
      <img src="./assets/screenshots/03-analysis-quadrant.jpg" width="220" alt="分析页 · 谐波谱与音色象限" /><br />
      <sub><b>分析 · 谐波衰减与音色象限</b><br />F1–F3 / ΔF 共振与咝音重心</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <img src="./assets/screenshots/04-mood-stamp.jpg" width="220" alt="体感印章 · 心情与喉部体感记录" /><br />
      <sub><b>体感印章 · 主观状态备忘</b><br />舒适感优先 · 与数据对照复盘</sub>
    </td>
    <td align="center" width="33%">
      <img src="./assets/screenshots/05-history-journal.jpg" width="220" alt="手帐页 · 12周练习脚印与自评" /><br />
      <sub><b>手帐 · 12 周脚印与按天归档</b><br />每周自评入口 · 批量对比导出</sub>
    </td>
    <td align="center" width="33%">
      <img src="./assets/screenshots/06-library-sets.jpg" width="220" alt="素材库 · 8大分类与自定义导入" /><br />
      <sub><b>素材库 · 8 大内置分类与自建</b><br />日常对话 · 故事 · 文学少女</sub>
    </td>
  </tr>
</table>

---

## ✨ 核心特性

### 1. 三种练习模式 + 自由照镜 + 音频导入
- **自由说**：自然聊天、清唱或朗读任意文本，支持最长 5 分钟录制与原地改名，实时观察音高曲线、可调安全托底线（150–165 Hz）与发声轻重/明暗提示。
- **读素材**：内置 8 大分类普通话素材库并支持自建导入，提供「逐句跟练」与无注释「瀑布流连读」（支持两档柔和自动滚动）双模式。
- **做测试**：针对持续元音（`/i/`、`/u/`）与清擦音 `/s/` 的基准测量，观察前腔共鸣间距 $\Delta F$ 与发音状态。
- **自由照镜 & 本地导入**：关闭「记入手帐」即可随时照镜练习不占空间；亦支持导入设备中的已有录音复用离线分析。

### 2. 纯本地离线声学引擎 (`ALGO_VERSION 0.5.0` / `KB_VERSION 1.3.0`)
全部计算在本地 Web Worker 中异步执行，音频绝不离开设备：
- **音高与安全托底**：YIN 基频追踪、异常跳变剔除、语调跨度（$P_{10}$–$P_{90}$ 半音跨度 `ST`）与跌破托底线比例。
- **音重与声门闭合 (Vocal Weight)**：$H_1-H_2$ 修正开商差值、斜率指标与基频减半（Halving）检出，帮助区分挤压压喉与轻盈振动。
- **前腔共鸣与明亮度 (Resonance)**：LPC 线性预测共振峰与 $\Delta F$ 计算、清擦音 `/s/` 频谱重心分析及代偿联动提示。
- **气流与稳定度**：Jitter、Shimmer、HNR 谐噪比与 CPP 倒谱峰突出度。

### 3. 四套日夜水彩手帐主题 & 外部 AI 联动
- **柔雾粉蜡笔美学**：内置「珊瑚燕麦 / 鸢尾丁香 / 鼠尾草青 / 柔雾樱粉」四套日夜联动主题，支持无障碍高对比度与减弱动效。
- **零联网隐私与可控导出**：零云端 API、零埋点；支持盖下心情体感印章、记录每周主观自评、本地 `.json` 备份恢复，以及一键生成结构化 Markdown 报告交由你信任的外部 AI 辅助复盘（默认不附带个人周记原文，按需勾选）。

---

## 📦 使用方式

- **Android 客户端**：从顶部表格选择 **蓝奏云国内高速分流** 或 **GitHub Releases** 下载最新 `radio-diary-v2.2.2.apk` 直接安装；后续版本保留包名 `com.transvoice.voice`，可直接覆盖升级并完整保留本地手帐数据。
- **iOS / 桌面端（免安装）**：用 Safari / Chrome / Edge 打开 [在线网页版](https://xling001.github.io/radio-diary/)；iOS Safari 点底部分享键选择 **「添加到主屏幕」** 后支持断网离线冷启动，体验接近原生应用。

---

## 🛠️ 开发者与本地构建

<details>
<summary>点击展开：目录结构、环境要求、自动化测试与 Android APK 打包步骤</summary>

### 目录结构

```text
radio-diary/
├── assets/                      # 仓库展示横幅与实机界面截图
├── app/
│   ├── android/                 # 免 Gradle 原生 Android WebView 宿主外壳（包名 com.transvoice.voice）
│   │   ├── AndroidManifest.xml
│   │   ├── java/com/transvoice/voice/MainActivity.java
│   │   └── res/                 # 应用图标与字符串资源
│   ├── web/                     # Svelte 5 + Vite 前端与离线声学引擎
│   │   ├── index.html
│   │   ├── package.json
│   │   ├── vite.config.js
│   │   ├── serve.mjs            # 零依赖本地预览静态服务器
│   │   └── src/
│   │       ├── audio/           # 音频帧抽取与门控前处理 (capture.js)
│   │       ├── core/            # 算法只读门面、分类与报告导出 (index.js, catalog.js, export.js)
│   │       ├── dsp/             # 纯算法模块 (pitch, formants, spectralVoice, sibilance, tone, voiceQuality, cpp, fft)
│   │       ├── metrics/         # 声学常模 (kbNorms.js)、门控汇总与分段统计
│   │       ├── pages/           # 练习、分析、手帐、素材库、指南、设置页面
│   │       ├── state/ & store/  # Svelte 5 状态与本地持久化存储
│   │       ├── style/           # 设计 Token 与四套日夜水彩手帐主题样式
│   │       └── ui/              # 基础 UI 组件与弹窗
│   └── scripts/                 # 自动化校验、合成音单测与 Android APK 构建脚本
├── CHANGELOG.md
├── LICENSE
└── LICENSE-THIRD-PARTY.md
```

### 环境要求
- **Node.js**（建议 v20+，含 `npm`）
- **仅 Android 打包需要**：JDK 17+ / 21、Android SDK `platforms;android-34` 与 `build-tools;34.0.0`（可通过 `app/scripts/setup-android.ps1` 自动配置）

### 1. 安装前端依赖与本地调试
```bash
cd app/web
npm ci
npm run dev       # 启动 Vite 本地开发服务器
npm run build     # 生成纯静态产物至 app/web/dist/
```

### 2. 运行全套静态检查与声学单测（无需真实录音或设备）
```powershell
# PowerShell 静态语法、DOM 引用与转义检查
.\app\scripts\check.ps1

# 架构红线、去病理化措辞、Token 门禁与门面一致性校验
node .\app\scripts\verify-contract.mjs

# Svelte 组件 Design Token 审计
node .\app\scripts\audit-svelte-tokens.mjs

# 声学算法合成信号回归测试
node .\app\scripts\test-pitch.mjs
node .\app\scripts\test-formants-vowel.mjs
node .\app\scripts\test-sibilance.mjs
node .\app\scripts\test-vq.mjs
node .\app\scripts\test-metrics.mjs
node .\app\scripts\test-dsp-full.mjs
node .\app\scripts\test-audit-round.mjs
```

### 3. 构建 Android APK（免 Gradle 极速出包）
```powershell
# 自动触发 Vite build，并通过 aapt2 + javac + d8 + zipalign + apksigner 打包
.\app\scripts\build-apk.ps1
# 输出位于：app\build\radio-diary-v2.2.2.apk
```

</details>

---

## 📖 致谢与参考

感谢在跨性别嗓音训练科普、开源工具与语音声学规范上铺路的先驱与研究者：
- **Aoi 的跨性别嗓音训练指南** — 通俗易懂的训练框架与包容视角
- **TransVoice-Wiki 中文翻译项目** & **SumianVoice / Voice Resource Project** — 现代双支柱声学感知框架
- **[Koenami](https://github.com/transnavi/koenami)** — 指标定义、基频减半检出与归一化参考
- **[simple-voice-tools-for-trans](https://github.com/theforeveriris/simple-voice-tools-for-trans)** — 纯前端 YIN 与共振峰实现参考
- **Praat** (Paul Boersma & David Weenink) — 语音声学对照基准
- **《嗓音解剖》(Anatomy of the Voice)** (Theodore Dimon) — 喉部软骨与肌群解剖学参考

### 研发与致谢
- **设计与研发**：**溪泠 ([@xling001](https://github.com/xling001))**，协同 Google Antigravity 完成全栈架构、DSP 算法工程化与手帐交互打磨。
- **声学顾问与评审**：感谢 **DSH 老师** 在算法演进过程中提供的严谨声学审计与临床常模建议。

---

## 🤝 参与贡献与社区规范

- **贡献指南**：提交 Issue 或 Pull Request 前请先阅读 [CONTRIBUTING.md](CONTRIBUTING.md)。
- **行为准则**：请共同维护友善、去病理化、尊重多元性别的社区环境，详见 [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)。
- **安全与隐私**：如发现本地存储、导出或 WebView 权限边界相关问题，请参考 [SECURITY.md](SECURITY.md)。

---

## 📄 开源许可证

本项目基于 [MIT License](LICENSE) 开源；构建期依赖与算法参考声明详见 [LICENSE-THIRD-PARTY.md](LICENSE-THIRD-PARTY.md)。
