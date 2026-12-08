# GitHub 视频创作 Skill 整理报告

> 整理日期：2026-12-07  
> 检索范围：`https://github.com/` 公开仓库（严格高星优先，覆盖中英双语生态，涵盖脚本/分镜与短视频策划、AI 视频生成与漫剧流水线、编程出片与动画渲染、剪辑/口播/字幕后制及视频专项导航合集）  
> 仓库形态：以包含标准 `SKILL.md` 的 AI Agent Skill 为主，顶流 Agentic 视频制片系统与合集作补充  
> 本地技能目录：[video-skills/](video-skills/)（已同步下载 18 份核心 `SKILL.md`）

---

## 一、快速选型指南（按副业与视频创作场景推荐）

| 使用场景 | 推荐组合 | 核心作用 |
| :--- | :--- | :--- |
| **自媒体口播 / 科普解说视频** | `video-talkcraft` 或 `huashu-art-motion` + `ffmpeg-skill` | 口播稿配音对齐字级时间戳、去气口、108 动效卡 / 36 种艺术画风与 9 种解说语法，配合 Remotion 出片与剪映导出（注：`video-talkcraft` 工具商用需关注 PolyForm 许可） |
| **产品宣传片 / 软件更新短片** | `video-shotcraft` 或 `hyperframes` | 抓取真实页面与产品组件，利用 124 张镜头配方卡或 HTML/GSAP 帧精确渲染 MP4，支持导出剪映工程 |
| **YouTube / Shorts / TikTok 无人出镜赛道** | `stickman-video-director` + `ffmpeg-skill` | 一句话生成火柴人科普/故事短视频（20+ 画风、配音、字幕、音效全自动），再用 FFmpeg 做 9:16 裁剪与响度达标 |
| **AI 短剧 / 漫剧工业化连载** | `shuohao-skills` + `drama-skills`（或 `manju-laoli-skill`）+ `seedance2-zh` | 从小说拆解、角色/场景美术设定、节拍剧本、首尾帧分镜到 Seedance 2.0/2.5 多模态提示词与 C1~C41 质量门禁 |
| **即梦 Seedance 2.0 精细提示词** | `seedance2-zh` | 单文件即用，掌握 `@图片/@视频/@音频` 引用语法、运镜复刻、4–15 秒分时段描述与电商/短剧模板 |
| **编程自动化视频 / React & 数学动画** | `remotion-best-practices` / `hyperframes` / `manimce-best-practices` | 用 React（Remotion）、HTML/CSS/GSAP（HyperFrames）或 Python 数学引擎（Manim）代码级确定性生成 MP4 |
| **本地精细剪辑 / 字幕 / 多轨成片** | `ffmpeg-skill` 或 `openchatcut` | 本地零云端 41 个 FFmpeg 工具（卡拉 OK 字幕、去静音、响度均衡、审片页）或连接本地多轨时间线 + Whisper ASR |
| **全栈一键制片工作台 / 持续寻新** | `OpenMontage` + `awesome-claude-video-skills` | `OpenMontage` 集成 Seedance/Sora/Veo/Remotion/HyperFrames/FFmpeg 等 12 条管线；`awesome-claude-video-skills` 持续追踪 600+ 视频 Skill 实测榜 |

---

## 二、分类仓库清单（共 15 个严格精选高星仓库）

> 注：筛选门槛为 **≥ 300 Stars 或官方/顶流合集（宁缺毋滥精选 15 个，入选仓库最低 1,420 Stars）**；Star 数与最近更新时间为 2026-12-07 通过浏览器端 GitHub 检索及 GitHub REST API 核验的实时数据。

### 1. 脚本、分镜与自媒体短视频策划

| 仓库 | Stars | 更新时间 | 形态 | 语言与核心场景 | 核心能力与安装 / 许可提示 |
| :--- | :---: | :---: | :--- | :--- | :--- |
| [`Vincentwei1021/video-shotcraft`](https://github.com/Vincentwei1021/video-shotcraft) | 25,473 | 2026-12-05 | `SKILL.md` Skill | 中英双语；产品宣传片、短视频镜头设计、音效匹配 | 内含 124 张镜头配方卡、150 个动态预览、Freesound 选材脚本与 Ink Press 模板，基于 Remotion 渲染并支持剪映导出（Apache-2.0，Remotion 另遵循其许可）；安装：`npx skills add Vincentwei1021/video-shotcraft` |
| [`kaomei/stickman-video-director`](https://github.com/kaomei/stickman-video-director) | 10,257 | 2026-12-07 | `SKILL.md` Skill | 多语含中英；YouTube / Shorts / TikTok 无人出镜火柴人视频 | 支持模型引擎（A1–A9，含橡皮管/吉卜力/方块沙盒等）与代码引擎（B1–B9，含手绘/复古电视/9:16 动感 Meme/白板等）共 20+ 风格，覆盖脚本、配音、字幕与音效全流程（MIT） |
| [`eternityspring/shuohao-skills`](https://github.com/eternityspring/shuohao-skills) | 7,527 | 2026-11-09 | Multi-skill Repo（7 个子技能） | 中英双语；AI 短剧前期筹备（拆角色、大纲、美术、剧本、分镜） | 包含 `novel-outline`、`novel-script`（场次+节拍流+10 道质量门）、`novel-storyboard`（段 ≤15s → 2–5s 分镜 → 关键帧+18 道质量门）等 7 个技能（Apache-2.0）；需 `git clone` 完整仓库配合脚本运行 |

### 2. AI 视频生成与漫剧流水线

| 仓库 | Stars | 更新时间 | 形态 | 语言与核心场景 | 核心能力与安装 / 许可提示 |
| :--- | :---: | :---: | :--- | :--- | :--- |
| [`zenstory-ai/drama-skills`](https://github.com/zenstory-ai/drama-skills) | 5,464 | 2026-12-01 | Multi-skill Repo（12 个子技能） | 中英双语；AI 短剧与漫剧全流程制作（原生适配 Antigravity / Claude Code / Codex） | 覆盖立项统筹、原著拆解、剧本、Lookdev 视觉设定、分镜首尾帧、生图/生视频提示词、剪辑渲染与连戏审查，自带本地 Dashboard 创作台（MIT）；安装：`npx skills add zenstory-ai/drama-skills -y -g` |
| [`dexhunter/seedance2-skill`](https://github.com/dexhunter/seedance2-skill) | 4,648 | 2026-09-19 | `SKILL.md` Skill | 中英双语；字节即梦 Seedance 2.0 多模态视频提示词工程 | 完整沉淀 `@图片/@视频/@音频` 引用语法、输入上限与合规约束、4–15 秒分时段描写、运镜词库及电商/短剧/卡点模板（MIT）；安装：`npx skills add dexhunter/seedance2-skill` |
| [`lixiaoxiao9888-create/manju-laoli-skill`](https://github.com/lixiaoxiao9888-create/manju-laoli-skill) | 3,682 | 2026-11-26 | Multi-skill Repo（1 总控 + 10 子技能） | 中文；抖音/红果爆款 AIGC 短剧与漫剧工业化生产 | “漫剧老李 V8.2.0-SLIM”导演系统，内置五道前置锁+画风锁、五宫格场景资产、文武三轨分镜、Seedance 2.5/2.0 七段式投喂与 C1~C41 机检（MIT） |

### 3. 编程出片与动画渲染（HTML / Remotion / Manim）

| 仓库 | Stars | 更新时间 | 形态 | 语言与核心场景 | 核心能力与安装 / 许可提示 |
| :--- | :---: | :---: | :--- | :--- | :--- |
| [`heygen-com/hyperframes`](https://github.com/heygen-com/hyperframes) | 96,830 | 2026-12-07 | 官方渲染引擎 + Multi-skill Repo（12 个） | 英文；HTML/CSS/JS 转 MP4 视频创作、Studio 编辑与参考片复刻 | HeyGen 开源框架，无需 React；通过确定性时间轴将 HTML/GSAP/Lottie/3D 渲染为 MP4，配套 `hyperframes`、`reverse-any-video`、`figma`、`slideshow` 等官方 Skill（Apache-2.0）；安装：`npx skills add heygen-com/hyperframes` |
| [`OpenMontageInc/OpenMontage`](https://github.com/OpenMontageInc/OpenMontage) | 86,006 | 2026-12-01 | Agentic 制片系统（高星工作流补充） | 英文；全自动端到端视频制片工厂 | 三层知识架构（`tools/` + `skills/` + `.agents/skills/` 92 技能），内置 12 条管线与 700+ 文件，统一调度 Seedance 2.0 / Sora 2 / Veo 3.1 / LTX / Remotion / HyperFrames / FFmpeg / WhisperX / Manim；需 `git clone` 完整仓库使用 |
| [`remotion-dev/skills`](https://github.com/remotion-dev/skills) | 8,912 | 2026-12-02 | 官方 Multi-skill Repo（14 个子技能） | 英文；React 编程视频工程搭建、字幕、地图、多媒体与渲染 | Remotion 官方 Agent Skills：`remotion-best-practices` 作为总路由索引，配套 `remotion-create`、`remotion-captions`、`remotion-maps`、`remotion-render` 等 14 个专项技能；安装：`npx remotion skills add` 或 `npx skills add remotion-dev/skills` |
| [`alchaincyf/huashu-art-motion`](https://github.com/alchaincyf/huashu-art-motion) | 8,366 | 2026-12-05 | `SKILL.md` Skill | 中文为主（多语）；艺术动画、科普解说动画与画风迁移 | 内置 36 种实做艺术风格 + 16 种研究配方 + 9 种解说动画语法，包含镜头语言硬规范与反 PPT/反 AI 味自动质检（代码与文档 MIT，依赖 `uv`/`ffmpeg`/Playwright）；安装：`npx skills add alchaincyf/huashu-art-motion` |
| [`adithya-s-k/manim_skill`](https://github.com/adithya-s-k/manim_skill) | 1,420 | 2026-01-23 | Multi-skill Repo（2 个子技能） | 英文；3Blue1Brown 风格数学/物理/算法原理动画 | 同时覆盖 `manimce-best-practices`（社区版）与 `manimgl-best-practices`（3b1b 原版），内含规则文档、测试示例与场景模板；安装：`npx skills add adithya-s-k/manim_skill` |

### 4. 剪辑、口播、字幕与后制

| 仓库 | Stars | 更新时间 | 形态 | 语言与核心场景 | 核心能力与安装 / 许可提示 |
| :--- | :---: | :---: | :--- | :--- | :--- |
| [`kajisho5/ffmpeg-skill`](https://github.com/kajisho5/ffmpeg-skill) | 14,834 | 2026-12-07 | `SKILL.md` Skill + MCP + CLI | 英文/日文（审片页支持中文）；本地 FFmpeg 无云端剪辑与平台交付 | 封装 41 个标准库 Python + FFmpeg 工具：无损裁剪、卡拉 OK 字幕、9:16 构图适配、去静音、EBU R128 响度达标、FCP7 XML 导出与本地 HTML 交互审片页（MIT）；安装：`npx ffmpeg-skill setup` |
| [`0xsline/OpenChatCut`](https://github.com/0xsline/OpenChatCut) | 3,519 | 2026-12-02 | Agent-Native 剪辑器 + `SKILL.md` | 中英双语；本地优先对话式多轨视频剪辑与字幕成片 | 提供专业多轨时间线与 MCP 接口，内置本地 Whisper 字幕、Remotion 渲染与可选 Kling/Seedance/MiniMax/Wan 生成资产导入（AGPL）；安装：`npx skills add 0xsline/OpenChatCut` 并运行桌面端/MCP |
| [`Vincentwei1021/video-talkcraft`](https://github.com/Vincentwei1021/video-talkcraft) | 2,714 | 2026-12-05 | `SKILL.md` Skill | 中英日；中文口播视频动效、去气口、声画字级对齐 | 集成 FireRedASR2-CTC / Whisper 本机 CPU 字级时间戳、口水词预剪、108 动效配方卡、七层反 PPT 运镜、Remotion 渲染与剪映透明通道导出（**PolyForm Noncommercial 1.0.0**：成片归用户所有，工具本身商用需授权）；安装：`npx skills add Vincentwei1021/video-talkcraft` |

### 5. 视频 Skill 专项合集与实测导航

| 仓库 | Stars | 更新时间 | 形态 | 语言与核心场景 | 核心能力与生态价值 |
| :--- | :---: | :---: | :--- | :--- | :--- |
| [`zhuyansen/awesome-claude-video-skills`](https://github.com/zhuyansen/awesome-claude-video-skills) | 3,493 | 2026-12-06 | Awesome List + 端到端实测对比 | 中英双语；全网视频创作 Skill 分类索引与安全评级 | 收录 10 大类别共 634 个视频创作 Skill/工具，对每个仓库做安全分级（`SAFE`/`CAUTION`），并附 16 款主流视频 Skill 在同一条 15 秒 Brief 下的端到端成片耗时、画风与音频盲测对比 |

---

## 三、本地已下载 `SKILL.md` 清单与使用方式

已将上述 13 个 `SKILL.md` 核心仓库中最关键的 **18 份 `SKILL.md`** 原文件同步下载至本地 [video-skills/](video-skills/) 目录（保留原仓库 YAML frontmatter 与正文规范，兼容 Antigravity、Claude Code 与 Codex）。

> **重要提示**：仅 `seedance2-zh` 为**单文件完全自洽立即可用**；视频创作类 Skill 普遍深度依赖原仓库的本地渲染脚本（`scripts/`）、规则库（`references/`）或配套 CLI/MCP（例如 Remotion/HyperFrames/FFmpeg/OpenChatCut）。若只需借鉴其提示词工程、分镜规范与镜头语言，可直接阅读或引用本地 `SKILL.md`；若需跑自动化脚本或渲染 MP4 成片，请按表内命令执行完整安装。

| 本地目录 | Skill `name` | 大小 | 所属分类 | 独立性 / 依赖说明 |
| :--- | :--- | :---: | :--- | :--- |
| [`video-skills/seedance2-zh/SKILL.md`](video-skills/seedance2-zh/SKILL.md) | `seedance-prompt-zh` | 17.0 KB | AI 视频提示词 | **单文件立即可用**（含完整 `@` 引用语法、约束与场景模板，无脚本依赖） |
| [`video-skills/video-shotcraft/SKILL.md`](video-skills/video-shotcraft/SKILL.md) | `video-shotcraft` | 21.2 KB | 产品宣传/分镜 | 流程与选卡规则完整；124 张镜头卡、音效脚本与模板需原仓库 `references/`、`assets/`、`template/` |
| [`video-skills/stickman-video-director/SKILL.md`](video-skills/stickman-video-director/SKILL.md) | `directing-stickman-videos` | 19.5 KB | 火柴人短视频 | 模式调度规则完整；20+ 画风细则与本地渲染需原仓库 `references/`、`scripts/`、`assets/` |
| [`video-skills/novel-script/SKILL.md`](video-skills/novel-script/SKILL.md) | `novel-script` | 9.0 KB | AI 短剧剧本 | 剧本节拍流与约束完整；10 道确定性质量门脚本需原仓库 `scripts/`（Node >= 18） |
| [`video-skills/novel-storyboard/SKILL.md`](video-skills/novel-storyboard/SKILL.md) | `novel-storyboard` | 14.1 KB | AI 短剧分镜 | 三层分镜与 H3 提示词规范完整；18 道质量门与导出包脚本需原仓库 `references/`、`scripts/` |
| [`video-skills/short-drama/SKILL.md`](video-skills/short-drama/SKILL.md) | `short-drama` | 10.3 KB | 短剧/漫剧总控 | 跨环节路由与项目规范完整；创作台 Dashboard 与校验脚本需原仓库 `scripts/`、`references/` |
| [`video-skills/short-drama-storyboard/SKILL.md`](video-skills/short-drama-storyboard/SKILL.md) | `short-drama-storyboard` | 7.7 KB | 短剧/漫剧分镜 | 轻量草稿模式可直接拆镜出首尾帧；正式项目校验与拍法手册在原仓库 `references/` |
| [`video-skills/short-drama-video-prompts/SKILL.md`](video-skills/short-drama-video-prompts/SKILL.md) | `short-drama-video-prompts` | 7.8 KB | 短剧动态提示词 | 轻量草稿模式可直接写视频动作/配乐提示词；模型档位细则在原仓库 `references/` |
| [`video-skills/manju-laoli-director/SKILL.md`](video-skills/manju-laoli-director/SKILL.md) | `short-drama-director` | 145.9 KB | 抖音/红果漫剧总控 | 超详尽总控规范（五道锁/文武三轨/V8.2.0 规则摘要）；机检脚本与 10 个子技能需原仓库完整目录 |
| [`video-skills/hyperframes/SKILL.md`](video-skills/hyperframes/SKILL.md) | `hyperframes` | 7.8 KB | HTML-to-MP4 引擎 | 渲染契约与工作流完整；实际渲染与模板需 `npx hyperframes` CLI 与原仓库 `references/` |
| [`video-skills/remotion-best-practices/SKILL.md`](video-skills/remotion-best-practices/SKILL.md) | `remotion-best-practices` | 4.7 KB | Remotion 总路由 | 官方索引路由文件；具体规范需配套 `remotion-*` 子目录及 `REFERENCE.md` |
| [`video-skills/remotion-create/SKILL.md`](video-skills/remotion-create/SKILL.md) | `remotion-create` | 3.0 KB | Remotion 建项 | **轻量可用**（含 `create-video` 脚手架与 Studio 启动规范） |
| [`video-skills/remotion-captions/SKILL.md`](video-skills/remotion-captions/SKILL.md) | `remotion-captions` | 1.1 KB | Remotion 字幕 | 含 `Caption` 类型契约；转录/展示/SRT 导入细则在原仓库同级 `.md` 文件中 |
| [`video-skills/huashu-art-motion/SKILL.md`](video-skills/huashu-art-motion/SKILL.md) | `huashu-art-motion` | 24.2 KB | 艺术与解说动画 | 镜头语言与六种做坏方式核心方法论完整；渲染引擎、色板与风格卡需原仓库 `scripts/`、`references/` |
| [`video-skills/manimce-best-practices/SKILL.md`](video-skills/manimce-best-practices/SKILL.md) | `manimce-best-practices` | 5.8 KB | Manim 数学动画 | 核心规范与最小场景模板已包含；各专题规则与示例在原仓库 `rules/`、`examples/`、`templates/` |
| [`video-skills/ffmpeg-skill/SKILL.md`](video-skills/ffmpeg-skill/SKILL.md) | `ffmpeg-skill` | 15.0 KB | 本地 FFmpeg 剪辑 | 8 步编辑工作流与约束完整；41 个执行脚本需安装 `npx ffmpeg-skill setup`（Python 3.10+ & FFmpeg 6.1+） |
| [`video-skills/openchatcut/SKILL.md`](video-skills/openchatcut/SKILL.md) | `openchatcut` | 2.7 KB | 多轨对话剪辑 | MCP 会话入口规范完整；需先启动本地 OpenChatCut 编辑器（默认端口 `5199`） |
| [`video-skills/video-talkcraft/SKILL.md`](video-skills/video-talkcraft/SKILL.md) | `video-talkcraft` | 60.8 KB | 中文口播动效 | 含极详尽流程、时间戳对齐与验收规范；实际执行需原仓库 `scripts/`、`runtime/`、`template/`（商用工具需授权） |

> 注：榜单中的 [`OpenMontageInc/OpenMontage`](https://github.com/OpenMontageInc/OpenMontage) 属于多层级完整制片工程（700+ 文件），[`zhuyansen/awesome-claude-video-skills`](https://github.com/zhuyansen/awesome-claude-video-skills) 属于索引导航仓库，均不对应单一 `SKILL.md`，未向 `video-skills/` 写入非标准文件。

---

## 四、如何在 Antigravity 或 Claude Code 中启用

1. **先浏览挑选**：打开 [`video-skills/`](video-skills/) 下任意目录的 `SKILL.md` 查看详细提示词与工作流规范（其中 `seedance2-zh`、`short-drama-storyboard` 轻量模式、`remotion-create` 等无需额外构建即可直接参考/调用）。
2. **仅在本工作区启用（Antigravity）**：将选中的技能目录复制到当前工作区的 `.agent/skills/<skill-name>/` 下即可在本项目自动发现生效。
3. **全局 / Claude Code / Codex 启用**：
   - 将选中目录复制到 `~/.claude/skills/<skill-name>/`（或工作区 `.claude/skills/<skill-name>/`）；
   - **重要**：对于需要渲染 MP4、调用 FFmpeg、本地对齐语音时间戳或启动创作台（Dashboard）的仓库，强烈建议直接运行对应的一键安装命令（如 `npx skills add zenstory-ai/drama-skills -y -g`、`npx ffmpeg-skill setup`、`npx remotion skills add`、`npx skills add heygen-com/hyperframes`）或 `git clone` 完整仓库，以确保配套 `scripts/`、`references/` 与本地运行时齐全。
