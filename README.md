# 陆雷的技能商店 · Skill Store

**204 个技能 · 13 个分类**。每个都写清「干什么、什么时候用、交付什么」。

**在线货架**：[`index.html`](index.html)（开 GitHub Pages 即为首页）· **机器可读**：[`data/skills.json`](data/skills.json) · 数据更新 2026-12-06

技能就是一个 `SKILL.md`：放进技能根目录，Agent 读到就会照里面的流程干活。这个仓库是索引，也是货架。

评分看四条：场景是否说清、有没有工作流与质量门、是否带脚本与参考、体量是否可控（满分 12）。

---

## 精选 12

| 技能 | 一句定位 | 评分 |
|---|---|---|
| **`novel-storyboard`** | 分镜三层结构 段→分镜→分镜图，每段自带镜头语言和冻结关键帧提示词 | 10/12 |
| **`novel-script`** | 把分集梗概落成场次＋节拍流，台词逐句带语气，时长按语速确定性折算 | 10/12 |
| **`character-refs`** | 角色的正面锚点＋侧面＋背面＋细节条，一次出一整套设定图，系列不走形 | 9/12 |
| **`web-3d-build-loop`** | 单文件 three.js 产物＋补丁脚本＋无头实渲验收，3D 页面快速迭代 | 9/12 |
| **`short-drama-develop`** | 一句话把小说或梗概变成可拍的短剧方案：改编说明、人物表、爽点表、分集梗概 | 8/12 |
| **`khazix-writer`** | 公众号长文写作引擎：结构、节奏、案例、金句按同一套手感生成 | 8/12 |
| **`ziwei-doushu`** | 三合派紫微排盘引擎，速读与全解两档，能出 SVG/PNG 命盘 | 8/12 |
| **`first-principles-diagnosis`** | 对代码库或方案做第一性原理诊断：证据报告＋三版方案＋最强反对意见 | 8/12 |
| **`precise-click`** | 桌面 GUI 自动化的高精度点击规范：量像素、归一化、回点验证 | 8/12 |
| **`hyperframes`** | 用 HTML 或模板渲染成 MP4，代码即视频，批量出片不靠剪辑软件 | 7/12 |
| **`cet-skill`** | 四级冲刺教练：定制计划、作文翻译逐句打分批改 | 7/12 |
| **`tomato-weird-infinite-flow`** | 番茄诡异无限流与规则怪谈架构：副本体系、开篇前三章诊断 | 7/12 |

---

## 分类

### 短剧与影视 · 22
从小说到成片的整条链：原著拆解 → 大纲五件套 → 剧本 → 视觉设定 → 分镜 → 视频提示词 → 成片剪辑 → 成片拆解。
`novel-outline` · `novel-script` · `novel-storyboard` · `novel-art` · `novel-staging` · `short-drama-develop` · `short-drama-write` · `short-drama-review` · `short-drama-breakdown` · `stickman-video-director`

### 视频制作 · 16
`jianying-create` · `campus-event-video-cuts` · `doubao-shortvideo-writing` · `video-generation-qa-flow` · `beat-cut-qc` · `doubao-explainer-video` · `code2video` · `byted-mediakit-*`

### 图像与视觉设计 · 20
`doubao-visualization` · `dreamina-canvas-cli` · `character-refs` · `doubao-creative-design` · `doubao-ui-design` · `excalidraw` · `carousel-scripter`

### 内容与写作 · 16
`doubao-novel-writing` · `doubao-wechat-writing` · `khazix-writer` · `doubao-human-signal`（去 AI 味）· `doubao-market-hotspot` · `reference-curation` · `clarify-then-script`

### 办公与文档 · 19
`word` · `ppt` · `sheet` · `pdf` · `lark-doc` · `lark-base` · `presentation-change-control` · `doubao-journal-format` · `camscanner-mcp`

### 数据与金融 · 15
`doubao-industry-analysis` · `doubao-earnings-analysis` · `multi-stock-comparison` · `doubao-public-company-analysis` · `doubao-wealth-planning` · `ab-experiment-analysis` · `data-storyteller`

### 学术与研究 · 16
`doubao-academic-researcher` · `doubao-research-proposal` · `paper-review-assistant` · `research-idea-refiner` · `hv-analysis` · `first-principles-diagnosis` · `proposal-bid-generation`

### 编程与工程 · 17
`doubao-coding-*`（读码/设计/开发/修 Bug/补测试/性能/审码）· `doubao-app-builder` · `doubao-product-qa` · `web-3d-build-loop` · `comfyui-workflow-validation` · `github-remote`

### 技能与智能体 · 11
`leader`（一句话拆成 agent 任务书）· `skill-creator-for-work` · `neat-freak` · `doubao-cron-scheduler` · `superbrain-setup-wizard` · `openviking-memory`

### 效率与系统 · 20
`doubao-pc-optimizer` · `precise-click` · `storage-analyzer` · `browser-use` · `computer-use-automation` · `octopus-rpa` · 飞书全家桶（`lark-im` `lark-mail` `lark-calendar` `lark-approval` `lark-meeting` `lark-task` `lark-okr`）

### 校园职场与考试 · 20
`cet-skill` · `exam-prep-coach` · `exam-interview-training` · `resume-career-development` · `college-growth-roadmap-cn` · `internship-recruiting-tracker` · `student-organize-lecture-notes` · `speech-campaign-intro-coach`

### 音频与语音 · 4
`doubao-record`（录音转写）· `seed-audio`（文生音频）· `doubao-interpretation`（同传）· `record-operations-to-skill`

### 生活与工具 · 8
`ziwei-doushu` / `ziwei-doushu-quick` / `ziwei-doushu-full` · `doubao-map-moa` · `amap-maps-mcp` · `miniapp-caocao-ride-hailing-moa` · `gift-card-redemption` · `floating-novel-reader`

---

## 怎么装

```text
1. 把技能目录（里面有 SKILL.md）放到技能根目录
2. 常见位置：
     Claude Code     ~/.claude/skills/<name>/SKILL.md
     Codex / 通用     ~/.agents/skills/<name>/SKILL.md
     豆包工作         <profile>/.doubao/agent_mode/workspace/.user_skills/<name>/SKILL.md
3. 新开一个会话，Agent 就能看见它
```

## 说明

本仓库收录 204 个技能：44 个自装、160 个随客户端内置；内置部分版权归原厂商，此处仅作本机能力索引，不构成分发许可。

页面刷新方式：`python build_store.py`（脚本在本地，改完 audit 数据重跑即可）。
