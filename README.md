# 🎯 技能商店 - Skill Store

![Stars](https://img.shields.io/github/stars/kskbl-u/skill-store?style=flat-square&color=c2452a) ![Forks](https://img.shields.io/github/forks/kskbl-u/skill-store?style=flat-square&color=c2452a) ![Last Commit](https://img.shields.io/github/last-commit/kskbl-u/skill-store?style=flat-square&color=c2452a) ![Issues](https://img.shields.io/github/issues/kskbl-u/skill-store?style=flat-square&color=c2452a)
![Skills](https://img.shields.io/badge/%E6%8A%80%E8%83%BD-204%20%E4%B8%AA-c2452a?style=flat-square) ![Categories](https://img.shields.io/badge/%E5%88%86%E7%B1%BB-13%20%E7%B1%BB-17160f?style=flat-square) ![Data](https://img.shields.io/badge/%E4%BD%93%E6%A3%80-%E4%B9%9D%E9%A1%B9%E4%BF%A1%E5%8F%B7-17160f?style=flat-square)

把自己电脑里的 **204 个 Agent 技能**全部摊开，一个技能一句话，说清它**干什么、什么时候用、交付什么**。

这不是一个技能包仓库，是一张**带评分的索引**：44 个自装 + 160 个随客户端内置，按 13 类归位，附一个静态货架页和一份机器可读数据。

> 📄 本仓库只有三件东西：清单、页面、数据。技能本体不在里面；内置部分版权归原厂商，此处仅作本机能力索引，不构成分发许可。

## 📊 统计数据

- **技能总数**: 204 个
- **分类**: 13 类
- **来源构成**: 自装 44 个 / 客户端内置 160 个
- **精选推荐**: 12 个
- **体检口径**: 9 项信号，0–12 分（场景说没说清、有没有工作流与质量门、带不带脚本与素材、体量是否可控）
- **最后更新**: 2026-12-06

## 🌟 核心特性

### 🗂 一个技能一句话
不抄 SKILL.md 的原文，把它压成一句人话：干什么、什么时候用、交付什么。204 条全部写。

### 🧪 档案卡式体检
每条读 frontmatter、目录体量、脚本与参考文件，按 9 项信号打 0–12 分。分数高的直接能用，分数低的先别装。

### 🖥 零依赖货架页
`index.html` 单文件，无构建无 CDN，搜、筛、复制技能名、评分条。丢进任何静态托管都能跑。

### 🔍 可检索数据
`data/skills.json` 是唯一数据源：名称、一句定位、分类、评分、来源。想接自己的前端或做二次分析，直接读它。

## 💾 技能清单（204 个 · 13 类）

### 短剧与影视（22）
从小说到成片的整条链：原著拆解 → 大纲 → 剧本 → 视觉设定 → 分镜 → 视频提示词 → 成片。
- **novel-outline** — 小说改编短剧大纲五件套：改编说明、人物表、爽点表、分集梗概、资产清单。
- **novel-script** — 分集梗概落成场次 + 节拍流，台词逐句带语气，时长按语速折算。
- **novel-storyboard** — 分镜三层：段 → 分镜 → 分镜图，每段自带镜头语言与冻结关键帧提示词。
- **short-drama-breakdown** — 拆解对标成片：集长、镜长、对白密度、下集怎么接，读出可迁移的机制。
- **stickman-video-director** — 火柴人短片完整生产：分场、配音、配乐、剪辑。

### 视频制作（16）
- **jianying-create** — 剪映多轨道剪辑：口播去水词、智能包装、按稿粗剪、导出。
- **campus-event-video-cuts** — 活动录像切成 20–30 秒可直接拼接的素材段，静音、变速、统一遮幅。
- **code2video** — 用代码做动画与教学视频，16:9 MP4，自带配音、字幕、配乐。
- **video-generation-qa-flow** — 视频生成前后的素材与参数检查、失败分流、成片验片。
- **beat-cut-qc** — 按音轨重拍卡点混剪，并逐帧做成片质检。

### 图像与视觉设计（20）
- **character-refs** — 一次出一整套角色设定：正面锚点 + 侧面 + 背面 + 细节条，系列不走形。
- **doubao-visualization** — 趋势、占比、流程、架构、时间线，任何一种都用最合适的图讲。
- **dreamina-canvas-cli** — 即梦画布：文生图、图生图、文生视频、智能配音，含任务管理。
- **excalidraw** — 交互式架构图、流程图、思维导图。

### 内容与写作（16）
- **khazix-writer** — 公众号长文写作引擎，结构、节奏、案例、金句同一套手感。
- **doubao-human-signal** — 去 AI 味：把模板腔、空泛感、机械排比一行行改掉。
- **doubao-novel-writing** — 网文开篇、章节、大纲、人设、卖点包装与市场调查。
- **clarify-then-script** — 口播脚本前置澄清：受众、卖点、平台、时长不到位就先问。

### 办公与文档（19）
- **word** — Office Word 阅读、新建、修改，含图文转 Word。
- **sheet** — 表格全场景：读写、分析、计算、财务建模、可视化与美化。
- **pdf-processing** — 抽取、OCR、合并、拆分、表单填写、扫描件解析。
- **presentation-change-control** — 已有 PPT 局部增删改重排，保住页序与关键数字。

### 数据与金融（15）
- **doubao-industry-analysis** — 行业中长期基本面：规模、产业链、竞争格局、政策、周期、三情景。
- **doubao-earnings-analysis** — 财报深度因果：亮点、风险、超预期原因、毛利率与现金流归因。
- **doubao-public-company-analysis** — 单公司商业模式、竞争位、财务质量、估值与风险。
- **quantitative-audit-recalculation** — 重算合计、占比、排序、边界条件，并输出差异证据。

### 学术与研究（16）
- **doubao-academic-researcher** — 方向级文献调研：概念、机制、争议、代表工作与目录。
- **paper-review-assistant** — 以期刊审稿人视角评审草稿，逐节十分制打分。
- **research-idea-refiner** — 把模糊想法磨成可检验、有理论贡献的研究问题。
- **first-principles-diagnosis** — 对代码库或方案做第一性原理诊断：证据报告 + 三版方案 + 最强反对意见。

### 编程与工程（17）
- **doubao-coding-analyze-codebase** — 只读调查建立可核验的代码库心智模型：入口、调用链、数据流、副作用。
- **doubao-coding-diagnose-and-fix-bugs** — 报错、崩溃、回归、间歇故障的根因定位与原因级补丁。
- **doubao-coding-review-code** — 审 MR/PR/本地 diff，只报本次新引入且证据闭合的缺陷。
- **web-3d-build-loop** — 单文件 three.js + 补丁脚本 + 无头实渲验收，3D 页面快速迭代。

### 技能与智能体（11）
- **leader** — 一句话想法拆成 agent 能独立跑完的目标任务书。
- **skill-creator-for-work** — 写高质量 Skill 的规范与模板。
- **neat-freak** — 干完活的知识收尾：文档、规则文件、记忆对齐到线上真实状态。
- **doubao-cron-scheduler** — 定时任务：一次性提醒、周期任务、复杂日历规则、后台监控。

### 效率与系统（20）
- **doubao-pc-optimizer** — 清垃圾、释放空间、卡顿与开机慢、帧率优化，出安全清理脚本。
- **precise-click** — 桌面 GUI 自动化高精度点击规范：量像素、归一化、回点验证。
- **storage-analyzer** — 只读扫描整机磁盘，找出占空间大户，分三级给可执行处置。
- **octopus-rpa** — 零代码数据采集与 RPA 自动化。

### 校园职场与考试（20）
- **cet-skill** — 四六级备考：定制计划、真题拆解、作文与翻译逐句打分批改。
- **exam-prep-coach** — 考研、考证、课程考试的备考教练与打卡。
- **resume-career-development** — 基于真实经历改简历，并给出职业路径。
- **student-organize-lecture-notes** — 课堂录音、课件、板书整理成可追溯的结构化笔记。

### 音频与语音（4）
- **doubao-record** — 录音转写：会议、课堂、通话、口述，实时转文字并出纪要。
- **seed-audio** — 用自然语言描述场景，一次生成对话、环境声、音效与配乐。
- **doubao-interpretation** — AI 同传，边说边译。

### 生活与工具（8）
- **ziwei-doushu** — 三合派紫微排盘，速读与全解两档，可出 SVG/PNG 命盘。
- **doubao-map-moa** — 地点、附近、距离耗时、公交地铁线路与导航。
- **floating-novel-reader** — 把小说做成透明悬浮阅读器：Windows exe / 安卓 APK / iPhone 单页。

> 剩下的一百多条不在这里展开，全部在 [`data/skills.json`](data/skills.json)，或在货架页里搜。

## 🚀 快速开始

### 1. 看页面

```bash
git clone https://github.com/kskbl-u/skill-store.git
cd skill-store
python -m http.server 8080
# 浏览器打开 http://localhost:8080
```

也可以直接在 GitHub 仓库的 Settings → Pages 里选 `main` / `root`，开完访问 `https://kskbl-u.github.io/skill-store/`。

### 2. 装一个技能

```text
把技能目录（里面必须有 SKILL.md）放进你的技能根目录：

  Claude Code    ~/.claude/skills/<name>/SKILL.md
  Codex / 通用    ~/.agents/skills/<name>/SKILL.md
  豆包工作        <profile>/.doubao/agent_mode/workspace/.user_skills/<name>/SKILL.md

新开一个会话，Agent 就能看见它。
```

### 3. 读数据

```bash
# 204 条索引，字段 n / d / c / s / k
cat data/skills.json
```

## 🛠 目录结构

```text
skill-store/
├── README.md          商店首页
├── index.html         零依赖货架页（搜索 / 筛选 / 复制）
└── data/
    └── skills.json    204 条索引
```

## 📦 数据格式

```json
{
  "owner": "天辰",
  "generated": "2026-12-06",
  "total": 204,
  "categories": [{ "name": "短剧与影视", "count": 22 }],
  "skills": [
    {
      "n": "novel-storyboard",
      "d": "分镜三层：段 → 分镜 → 分镜图",
      "c": "短剧与影视",
      "s": 10,
      "k": "自装"
    }
  ]
}
```

`n` 名称 · `d` 一句定位 · `c` 分类 · `s` 评分（0–12）· `k` 来源（自装 / 内置）

## 🎯 核心技能推荐

### ⭐⭐⭐⭐⭐ 十分档

1. **novel-storyboard** — 分镜三层结构，每段自带镜头语言与冻结关键帧。
2. **novel-script** — 场次 + 节拍流，台词带语气，时长可折算。
3. **novel-outline** — 小说到短剧大纲五件套。
4. **novel-staging** — 每场开场站位，从场景图推出可站可坐的位置。
5. **novel-art** — 场景与道具美术设定集，一致性锚点写清。

### ⭐⭐⭐⭐ 九分档

6. **character-refs** — 角色设定图一次出全套。
7. **web-3d-build-loop** — three.js 产物 + 实渲验收闭环。
8. **doubao-coding-review-code** — 只报本次新引入的真缺陷。
9. **doubao-product-qa** — PRD 到风险用例、执行证据、发布判断。

### ⭐⭐⭐ 八分档

10. **khazix-writer** — 公众号长文手感。
11. **ziwei-doushu** — 三合派排盘，两档深度。
12. **first-principles-diagnosis** — 诊断报告 + 三版方案 + 反方意见。

## 🔗 相关链接

- **在线货架**：[kskbl-u.github.io/skill-store](https://kskbl-u.github.io/skill-store/)（需先在 Settings → Pages 开启）
- **仓库**：[github.com/kskbl-u/skill-store](https://github.com/kskbl-u/skill-store)
- **数据**：[data/skills.json](https://github.com/kskbl-u/skill-store/blob/main/data/skills.json)
- **结构参考**：[anbeime/skill](https://github.com/anbeime/skill)

## 🤝 贡献

发现哪条定位写歪了、评分给高了，直接开 Issue 说一句，我改数据重跑一次就行。想加自己的技能，把 `SKILL.md` 和一句定位发过来。

## 📄 说明与版权

- 204 条里 44 条自装、160 条随客户端内置；内置技能的版权归原厂商。
- 本仓库的清单、页面与数据是对本机能力的索引与整理，不包含也不分发这些技能的原始文件。
- 评分是单向口径的体检结果，不是质量认证。

## 📝 更新日志

### v1.0（2026-12-06）
- 首次公开：204 个技能、13 类、九项体检、12 个精选
- 上线零依赖货架页 `index.html` 与索引 `data/skills.json`

---

**维护者**：天辰 · [GitHub](https://github.com/kskbl-u)
