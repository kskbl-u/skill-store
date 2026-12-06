# 🎯 技能商店 · Skill Store

![Stars](https://img.shields.io/github/stars/kskbl-u/skill-store?style=flat-square&color=c2452a) ![Forks](https://img.shields.io/github/forks/kskbl-u/skill-store?style=flat-square&color=c2452a) ![Last Commit](https://img.shields.io/github/last-commit/kskbl-u/skill-store?style=flat-square&color=c2452a) ![Issues](https://img.shields.io/github/issues/kskbl-u/skill-store?style=flat-square&color=c2452a)

![Skills](https://img.shields.io/badge/%E6%8A%80%E8%83%BD-204%20%E4%B8%AA-c2452a?style=flat-square) ![Domains](https://img.shields.io/badge/%E5%9F%9F-13-17160f?style=flat-square) ![Groups](https://img.shields.io/badge/%E7%BB%84-40-17160f?style=flat-square) ![Audit](https://img.shields.io/badge/%E4%BD%93%E6%A3%80-%E4%B9%9D%E9%A1%B9%E4%BF%A1%E5%8F%B7-c2452a?style=flat-square)

> **你的 AI 里其实早就躺着一支 204 人的团队，只是从来没人给它编过目录。**

这个仓库做的事很朴素：把本机 204 个 Agent 技能全部过一遍，每个写一句人话——**干什么、什么时候用、交付什么**，再按 13 个域 / 40 个组码成货架。不用记名字，翻两屏就知道该喊谁上。

它不是一个技能包仓库，是一张**带评分的作战地图**：44 个自装 + 160 个随客户端内置，全部实测过体量与结构。

---

## 😮‍💨 先说痛点，你大概率也踩过

- **装了不用**：技能装了 200 个，真到要用的时候想不起它叫 `short-drama-develop` 还是 `short-drama-write`，最后手动写完。
- **装了不会**：名字很唬人，点开 SKILL.md 是三千字流程，读完已经不想干了。
- **装了找不到**：两百多条平铺在一起，翻到第三屏就开始怀疑人生。
- **装了不敢用**：不知道哪个真能交付、哪个只是半成品提示词，试错成本比自己做还高。

## ✅ 所以这里给了四样东西

### 1️⃣ 一句话一条命，204 条全写
不抄 SKILL.md 原文，压成一句能读的话：它干什么、什么时候该喊它、交付长什么样。看完这一句你就知道要不要继续。

### 2️⃣ 九项信号体检，满分 12
每条都读 frontmatter、目录体量、脚本与参考文件，按四项口径打分：**场景说没说清、有没有工作流与质量门、带不带脚本与素材、体量是否可控**。分数高的直接能用，分数低的先别装——省下的是你试错的时间。

### 3️⃣ 两层目录：13 个域，40 个组
先按域找方向（我要做视频还是写论文），再看组分堆（视频里的剪辑、生成、媒资各是一堆）。每组 2–14 个，**翻一屏就是一整类活**，不用在全量列表里刨。

### 4️⃣ 零依赖货架页 + 机器可读数据
`index.html` 单文件，没构建、没 CDN、没 npm install，搜、筛、复制技能名、看评分条。丢进任何静态托管就能跑。`data/skills.json` 是唯一数据源，想接自己的前端或做二次分析，直接读它。

## 🥊 它和那些 awesome-list 不一样在哪

- **不是抄来的链接清单**：这 204 条来自本机真实安装的技能目录，逐条读过、量过、打过分的。
- **不是只夸不筛**：有评分，也有实话——内置那 160 个里体量超限、场景虚的，分就低，自己会沉到组尾。
- **不是死文档**：分类、评分、一句话全部来自 `data/skills.json`，改数据重跑一次，页面和 README 一起更新。
- **不是只看不用**：每条都写清装哪里、怎么触发，看完就能上手，不用再翻官方文档。

## 📊 统计数据

- **技能总数**：204 个
- **域 / 组**：13 个域 / 40 个组
- **来源构成**：自装 44 个 / 客户端内置 160 个
- **编辑精选**：12 个
- **体检口径**：9 项信号，0–12 分
- **最后更新**：2026-12-06

## 🗂 目录结构速览

| 域 | 组数 | 技能数 |
|---|---|---|
| **短剧与影视** | 2 | 22 |
| **视频制作** | 4 | 17 |
| **图像与视觉设计** | 3 | 10 |
| **内容与写作** | 4 | 14 |
| **办公与文档** | 5 | 26 |
| **数据与金融** | 4 | 20 |
| **学术与研究** | 3 | 16 |
| **编程与工程** | 3 | 20 |
| **技能与智能体** | 2 | 12 |
| **校园职场与考试** | 4 | 24 |
| **效率与系统** | 2 | 11 |
| **音频与语音** | 1 | 4 |
| **生活与工具** | 3 | 8 |
| **合计** | **40** | **204** |

## 💾 全部技能（按域 → 组）

### 短剧与影视 · 22 个

**短剧流水线**（14） — `jimeng-drama` · `short-drama-edit` · `short-drama-novel-analyze` · `short-drama-write` · `short-drama` · `short-drama-assets` · `short-drama-breakdown` · `short-drama-develop` · `short-drama-produce` · `short-drama-review` · `short-drama-video-prompts` · `ai-manju-qc` · `short-drama-image-prompts` · `short-drama-storyboard`

**小说与剧本**（8） — `doubao-novel-writing` · `novel-art` · `novel-outline` · `novel-script` · `novel-staging` · `novel-storyboard` · `novel-characters` · `tomato-weird-infinite-flow`

### 视频制作 · 17 个

**生成与渲染**（7） — `doubao-creative-video` · `remotion` · `stickman-video-director` · `hyperframes` · `openfilm` · `code2video` · `seedance-25`

**讲解与验片**（3） — `video-generation-qa-flow` · `doubao-explainer-video` · `video-shotcraft`

**剪辑与脚本**（4） — `jianying-create` · `campus-event-video-cuts` · `doubao-shortvideo-writing` · `beat-cut-qc`

**媒资处理**（3） — `byted-mediakit-shared` · `byted-mediakit-video` · `byted-mediakit-image`

### 图像与视觉设计 · 10 个

**画面生成**（5） — `dreamina-canvas-cli` · `character-refs` · `doubao-creative-design` · `seedream-50` · `seedream-55`

**界面与版式**（2） — `doubao-ui-design` · `carousel-scripter`

**图表与图示**（3） — `doubao-visualization` · `excalidraw` · `processon-mindmap`

### 内容与写作 · 14 个

**公众号与长文**（5） — `doubao-wechat-writing` · `doubao-human-signal` · `khazix-writer` · `douyin-content-skill` · `creator-content-calendar`

**资讯与阅读**（4） — `ai-news-collector` · `doubao-critical-reading-companion` · `xparse-parse` · `aihot`

**文案与翻译**（3） — `speech-campaign-intro-coach` · `clarify-then-script` · `domain-consistent-translation`

**引用与核查**（2） — `doubao-reference-audit` · `reference-curation`

### 办公与文档 · 26 个

**文档与 PDF**（6） — `word-document-processing` · `lark-doc` · `pdf-processing` · `word` · `lark-markdown` · `pdf`

**表格与数据库**（2） — `sheet` · `lark-base`

**演示与成稿**（3） — `course-presentation-builder` · `presentation-change-control` · `ppt`

**飞书沟通与日程**（10） — `lark-im` · `lark-mail` · `lark-okr` · `lark-approval` · `lark-calendar` · `lark-contact` · `lark-meeting` · `lark-meeting-realtime` · `lark-task` · `lark-attendance`

**飞书空间与知识**（5） — `lark-drive` · `lark-openapi-explorer` · `lark-whiteboard` · `lark-wiki` · `lark-workflow-standup-report`

### 数据与金融 · 20 个

**公司与行业**（5） — `doubao-industry-analysis` · `doubao-earnings-analysis` · `doubao-market-hotspot` · `doubao-public-company-analysis` · `doubao-announcement-analysis`

**选股与资产**（3） — `doubao-wealth-planning` · `multi-stock-comparison` · `doubao-stock-screening`

**实验与统计**（5） — `data-analysis-skill` · `experiment-data-analysis` · `experiment-stimulus-designer` · `quantitative-audit-recalculation` · `ab-experiment-analysis`

**数据叙事与核数**（7） — `evaluation-evidence-synthesis` · `evidence-gap-mapping` · `excel-structured-analysis` · `verify-ocr-table-extraction` · `survey-report-mcp` · `verify-data-before-predict` · `data-storyteller`

### 学术与研究 · 16 个

**论文写作与评审**（6） — `doubao-academic-researcher` · `paper-craft-master` · `paper-review-assistant` · `doubao-academic-evaluator` · `doubao-paper-close-reading` · `doubao-academic-polish`

**投稿与课题**（4） — `doubao-journal-format` · `doubao-research-proposal` · `academic-journal-submission-planning` · `proposal-bid-generation`

**研究方法与检索**（6） — `hv-analysis` · `research-idea-refiner` · `research-study-designer` · `scale-maker` · `consensus` · `baixiao-academic-search`

### 编程与工程 · 20 个

**代码工程**（9） — `doubao-coding-optimize-performance` · `doubao-coding-review-code` · `doubao-coding-analyze-codebase` · `doubao-coding-design-solution` · `doubao-coding-develop-backend-features` · `doubao-coding-develop-frontend-features` · `doubao-coding-develop-unit-tests` · `doubao-coding-diagnose-and-fix-bugs` · `github-remote`

**诊断与质量**（3） — `doubao-product-qa` · `comfyui-workflow-validation` · `first-principles-diagnosis`

**网页与应用**（8） — `doubao-desktop-pet-builder` · `doubao-game-designer` · `web-3d-build-loop` · `doubao-app-builder` · `floating-novel-reader` · `html` · `neon` · `wolfram`

### 技能与智能体 · 12 个

**技能与工作流**（9） — `leader` · `skill-creator-for-work` · `doubao-cron-scheduler` · `neat-freak` · `record-operations-to-skill` · `prompt-workflow-design` · `superbrain-setup-wizard` · `openviking-memory` · `workbuddy-playbook`

**外部检索与采集**（3） — `camscanner-mcp` · `doubao-enterprise-search` · `bocha-web-search`

### 校园职场与考试 · 24 个

**大学事务**（8） — `student-organize-lecture-notes` · `campus-document-writer-cn` · `campus-service-navigator` · `navigate-campus-places-and-services` · `plan-course-registration-cn` · `student-campus-purchase-digital-decision-cn` · `student-life-freshman-housing-rental-decision` · `student-prepare-campus-registration-cn`

**学生干部与社团**（7） — `campus-club-advisor` · `coordinate-group-assignment` · `student-leader-workbench` · `build-club-recruitment-kit` · `college-growth-roadmap-cn` · `competition-scholarship-application` · `quiz-generator`

**考试与升学**（4） — `exam-prep-coach` · `exam-interview-training` · `study-abroad-program-planning` · `cet-skill`

**求职与招聘**（5） — `internship-recruiting-tracker` · `job-modeling-and-selection-design` · `resume-career-development` · `liepin-job-search` · `cover-letter-writer`

### 效率与系统 · 11 个

**桌面与浏览器自动化**（9） — `browser-use` · `browser-use-automation` · `computer-use-automation` · `precise-click` · `browser-operator` · `chrome-devtools` · `computer-operator` · `general-computer-use` · `octopus-rpa`

**系统维护**（2） — `doubao-pc-optimizer` · `storage-analyzer`

### 音频与语音 · 4 个

**语音生成与转写**（4） — `doubao-record` · `seed-audio` · `byted-mediakit-audio` · `doubao-interpretation`

### 生活与工具 · 8 个

**命理排盘**（3） — `ziwei-doushu` · `ziwei-doushu-full` · `ziwei-doushu-quick`

**出行与本地**（3） — `doubao-map-moa` · `miniapp-caocao-ride-hailing-moa` · `amap-maps-mcp`

**选购与兑换**（2） — `gift-card-redemption` · `shop-scout`

---

## ⭐ 精选 12：先装这 12 个

| 技能 | 一句定位 | 评分 | 域 |
|---|---|---|---|
| **`short-drama-develop`** | 一句话把小说或梗概变成能拍的短剧方案：改编说明、人物表、爽点表、分集梗概。 | 8/12 | 短剧与影视 |
| **`novel-storyboard`** | 分镜三层结构 段→分镜→分镜图，每段自带镜头语言和冻结关键帧提示词。 | 10/12 | 短剧与影视 |
| **`novel-script`** | 把分集梗概落成场次＋节拍流，台词逐句带语气，时长按语速确定性折算。 | 10/12 | 短剧与影视 |
| **`character-refs`** | 角色的正面锚点＋侧面＋背面＋细节条，一次出一整套设定图，系列不走形。 | 9/12 | 图像与视觉设计 |
| **`khazix-writer`** | 公众号长文写作引擎：结构、节奏、案例、金句按同一套手感生成。 | 8/12 | 内容与写作 |
| **`ziwei-doushu`** | 三合派紫微排盘引擎，速读与全解两档，能出 SVG/PNG 命盘。 | 8/12 | 生活与工具 |
| **`first-principles-diagnosis`** | 对代码库或方案做第一性原理诊断：证据报告＋三版方案＋最强反对意见。 | 8/12 | 编程与工程 |
| **`hyperframes`** | 用 HTML 或模板渲染成 MP4，代码即视频，批量出片不靠剪辑软件。 | 7/12 | 视频制作 |
| **`web-3d-build-loop`** | 单文件 three.js 产物＋补丁脚本＋无头实渲验收，3D 页面快速迭代。 | 9/12 | 编程与工程 |
| **`cet-skill`** | 四级冲刺教练：定制计划、作文翻译逐句打分批改。 | 7/12 | 校园职场与考试 |
| **`tomato-weird-infinite-flow`** | 番茄诡异无限流与规则怪谈架构：副本体系、开篇前三章诊断。 | 7/12 | 短剧与影视 |
| **`precise-click`** | 桌面 GUI 自动化的高精度点击规范：量像素、归一化、回点验证。 | 8/12 | 效率与系统 |

## 🚀 快速开始

**一分钟看货架**

```bash
git clone https://github.com/kskbl-u/skill-store.git
cd skill-store && python -m http.server 8080
# 打开 http://localhost:8080
```

也可以直接在仓库 Settings → Pages 里选 `main` / `root`，开完访问 `https://kskbl-u.github.io/skill-store/`。

**装一个技能**

```text
把技能目录（里面必须有 SKILL.md）放进你的技能根目录：

  Claude Code     ~/.claude/skills/<name>/SKILL.md
  Codex / 通用     ~/.agents/skills/<name>/SKILL.md
  豆包工作         <profile>/.doubao/agent_mode/workspace/.user_skills/<name>/SKILL.md

新开一个会话，Agent 就能看见它。
```

**读数据做二次开发**

```bash
cat data/skills.json      # 204 条索引，字段 n / d / c / g / s / k
```

## 📁 仓库结构

```text
skill-store/
├── README.md          商店首页
├── index.html         零依赖货架页（搜索 / 按域筛 / 复制技能名）
└── data/
    └── skills.json    204 条索引 + 13 域 40 组结构
```

## 📦 数据格式

```json
{
  "owner": "天辰",
  "generated": "2026-12-06",
  "total": 204,
  "domains": [
    { "name": "短剧与影视", "count": 22,
      "groups": [{ "name": "短剧流水线", "count": 14 }] }
  ],
  "skills": [
    { "n": "novel-storyboard", "d": "分镜三层：段 → 分镜 → 分镜图",
      "c": "短剧与影视", "g": "小说与剧本", "s": 10, "k": "自装" }
  ]
}
```

`n` 名称 · `d` 一句定位 · `c` 域 · `g` 组 · `s` 评分（0–12）· `k` 来源（自装 / 内置）

## 🔗 相关链接

- **在线货架**：[kskbl-u.github.io/skill-store](https://kskbl-u.github.io/skill-store/)（需先在 Settings → Pages 开启）
- **仓库**：[github.com/kskbl-u/skill-store](https://github.com/kskbl-u/skill-store)
- **数据**：[data/skills.json](https://github.com/kskbl-u/skill-store/blob/main/data/skills.json)
- **结构参考**：[anbeime/skill](https://github.com/anbeime/skill)

## 🤝 贡献

哪条定位写歪了、评分给高了，开个 Issue 说一句，我改数据重跑一次。想把自己的技能挂上货架，把 `SKILL.md` 和一句定位发过来——合适的我直接收进对应的组。

## 📄 说明与版权

- 204 条里 44 条自装、160 条随客户端内置；内置技能的版权归原厂商。
- 本仓库的清单、页面与数据是对本机能力的索引与整理，不包含也不分发这些技能的原始文件。
- 评分是单向口径的体检结果，不是质量认证，也不构成任何效果承诺。

## 📝 更新日志

### v1.1（2026-12-06）
- 分类从 13 个平铺类升级为 13 域 / 40 组两层，每件技能**显式指派**到组，不再靠关键词猜
- 货架页改为分组浏览：先域后组，每组一屏；搜索仍走全量平铺
- 数据字段新增 `g`（组），`categories` 升级为 `domains[].groups`

### v1.0（2026-12-06）
- 首次公开：204 个技能、九项体检、12 个精选
- 上线零依赖货架页 `index.html` 与索引 `data/skills.json`

---

**维护者**：天辰 · [GitHub](https://github.com/kskbl-u)
