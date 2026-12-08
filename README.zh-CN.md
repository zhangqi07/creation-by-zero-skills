<div align="center">

# Creation-by-Zero Skills

**中文写作与视频创作 AI Agent Skill（`SKILL.md`）精选合集**

[![Skills](https://img.shields.io/badge/Skills-38%20个核心技能-blue)](#仓库结构)
[![Reports](https://img.shields.io/badge/Reports-2%20份整理报告-green)](#整理报告)
[![Compatible](https://img.shields.io/badge/兼容-Antigravity%20%7C%20Claude%20Code%20%7C%20Codex-purple)](#快速开始)

[English](README.md) | [简体中文](README.zh-CN.md) | [日本語](README.ja.md)

</div>

---

## 项目简介

**Creation-by-Zero Skills** 整理并同步了 GitHub 公开生态中经过核验与高星筛选的 **38 份核心 `SKILL.md` 文件** 与 **2 份结构化选型整理报告**（数据核验日期：`2026-12-07`）。

项目围绕内容创作与副业变现两大高频赛道展开：
1. **中文与双语写作（`writing-skills/`，20 份）**：涵盖微信公众号爆款/深度长文与排版、小红书图文视觉策划、电商主图/详情页文案、X (Twitter) 账号增长、长短篇网文连载、个人风格蒸馏复刻、去 AI 味润色，以及科研论文、学位论文、公文与技术长文写作。
2. **视频创作与制片（`video-skills/`，18 份）**：涵盖自媒体口播动效、产品宣传短片、无人出镜火柴人科普短视频、AI 短剧与漫剧流水线（含 `Seedance 2.0` / `2.5`）、编程确定性出片（`Remotion`、`HyperFrames`、`Manim`），以及本地无云端剪辑与字幕后制（`FFmpeg`、`OpenChatCut`）。

---

## 仓库结构

```text
creation-by-zero-skills/
├── README.md                     # 英文说明文档
├── README.zh-CN.md               # 简体中文说明文档
├── README.ja.md                  # 日文说明文档
├── 中文写作Skill整理报告.md        # 中文写作 Skill 整理报告（含 22 个已核验仓库）
├── 视频创作Skill整理报告.md        # 视频创作 Skill 整理报告（含 15 个高星精选仓库）
├── writing-skills/               # 20 份已同步的写作核心 SKILL.md 目录
└── video-skills/                 # 18 份已同步的视频核心 SKILL.md 目录
```

---

## 整理报告

如需查看各仓库的实时 Star 数、更新时间、许可协议提醒、原仓库链接及分场景推荐组合，请直接阅读两份整理报告：

- **[中文写作 Skill 整理报告](中文写作Skill整理报告.md)**：涵盖自媒体与商业文案、小说故事连载、通用润色与去 AI 味、技术/学术/公文写作及中文生态合集共 22 个仓库。
- **[视频创作 Skill 整理报告](视频创作Skill整理报告.md)**：严格高星筛选 15 个仓库（脚本分镜、AI 短剧/漫剧流水线、编程出片与动画渲染、剪辑口播字幕后制及实测导航合集）。

---

## 已收录 Skill 清单（共 38 份）

> **独立可用性说明**：部分 Skill（如 `humanizer-zh`、`anti-defensive-writing`、`seedance2-zh`）仅凭单份 `SKILL.md` 即可直接生效；另一部分复杂 Skill 需要依赖原仓库的 `scripts/`、`references/` 或本地 CLI/MCP（如 `Remotion`、`HyperFrames`、`FFmpeg`、`OpenChatCut`）才能执行自动化脚本或渲染 MP4。具体依赖与安装命令请参考两份整理报告。

### 1. 中文写作技能（[`writing-skills/`](writing-skills/) — 20 份）

| 分类 | 本地目录 | Skill `name` | 核心能力 |
| :--- | :--- | :--- | :--- |
| **公众号与自媒体** | [`wechat-viral-writer`](writing-skills/wechat-viral-writer/SKILL.md) | `wechat-viral-writer` | 公众号爆款写作与完读率量化自检 |
| **公众号与自媒体** | [`wechat-tech-insight-writer`](writing-skills/wechat-tech-insight-writer/SKILL.md) | `wechat-tech-insight-writer` | 强观点科技/AI 深度长文撰写 |
| **公众号与自媒体** | [`wechat-content-pipeline`](writing-skills/wechat-content-pipeline/SKILL.md) | `wechat-content-pipeline` | 公众号选题到草稿全流程流水线 |
| **公众号与自媒体** | [`wechat-skill`](writing-skills/wechat-skill/SKILL.md) | `wechat-skill` | 防丢样式内联 HTML 排版与多账号草稿推送 |
| **小红书 / 电商 / X** | [`guizang-social-card-skill`](writing-skills/guizang-social-card-skill/SKILL.md) | `guizang-social-card-skill` | 小红书图文卡片与公众号 21:9 / 1:1 封面 |
| **小红书 / 电商 / X** | [`xhs-visual-director`](writing-skills/xhs-visual-director/SKILL.md) | `xhs-visual-director` | 小红书 3:4 图文策划、视觉方案与生图 Prompt |
| **小红书 / 电商 / X** | [`ecommerce-visual-copywriting-skill`](writing-skills/ecommerce-visual-copywriting-skill/SKILL.md) | `ecommerce-visual-copywriting` | 电商主图/详情页/A+ 文案 7 步 SOP 与五维自审 |
| **小红书 / 电商 / X** | [`x-mentor-skill`](writing-skills/x-mentor-skill/SKILL.md) | `x-mastery-mentor` | X (Twitter) 选题、推文/Thread 创作与增长诊断 |
| **小说与网文连载** | [`oh-story`](writing-skills/oh-story/SKILL.md) | `oh-story` | 网文全流程路由与双时间线防遗忘跟踪 |
| **小说与网文连载** | [`chinese-webnovel-skill`](writing-skills/chinese-webnovel-skill/SKILL.md) | `webnovel-writing` | 中文网文选材、黄金三章与正文去 AI 味 |
| **去 AI 味与风格复刻** | [`humanizer-zh`](writing-skills/humanizer-zh/SKILL.md) | `humanizer-zh` | **单文件可用** — 消除 31 条中文 AI 味线索 |
| **去 AI 味与风格复刻** | [`lieflat-less-ai-tone`](writing-skills/lieflat-less-ai-tone/SKILL.md) | `lieflat-less-ai-tone` | 成稿量化体检与白名单最小改动去 AI 味 |
| **去 AI 味与风格复刻** | [`writing-dna-skill`](writing-skills/writing-dna-skill/SKILL.md) | `writing-dna-skill` | 从 20+ 篇历史文章 6 层蒸馏并复刻个人文风 |
| **去 AI 味与风格复刻** | [`shuorenhua`](writing-skills/shuorenhua/SKILL.md) | `shuorenhua` | 去黑话、去宣传腔、长文平实改写与审稿 |
| **去 AI 味与风格复刻** | [`renwei-writing`](writing-skills/renwei-writing/SKILL.md) | `renwei-writing` | 只做减法、保留“人味儿”的随笔与口述稿润色 |
| **科研 / 公文 / 技术** | [`anti-defensive-writing`](writing-skills/anti-defensive-writing/SKILL.md) | `anti-defensive-writing` | **单文件可用** — 消除学术论文防御性示弱表述 |
| **科研 / 公文 / 技术** | [`research-writing-skill`](writing-skills/research-writing-skill/SKILL.md) | `research-writing-skill` | 科研论文撰写（严格禁止编造数据与 DOI） |
| **科研 / 公文 / 技术** | [`thesis-skill-hub`](writing-skills/thesis-skill-hub/SKILL.md) | `thesis-skill-hub` | 理工科硕博学位论文总审与跨章因果链检查 |
| **科研 / 公文 / 技术** | [`lieflat-gongwen`](writing-skills/lieflat-gongwen/SKILL.md) | `lieflat-gongwen` | 7 类中文公文写作与句长/格式量化校验 |
| **科研 / 公文 / 技术** | [`gracker-writing`](writing-skills/gracker-writing/SKILL.md) | `gracker-writing` | 工程师口吻技术深度文章与实战复盘 |

### 2. 视频创作技能（[`video-skills/`](video-skills/) — 18 份）

| 分类 | 本地目录 | Skill `name` | 核心能力 |
| :--- | :--- | :--- | :--- |
| **AI 视频与短剧漫剧** | [`seedance2-zh`](video-skills/seedance2-zh/SKILL.md) | `seedance-prompt-zh` | **单文件可用** — 即梦 Seedance 2.0 `@` 引用提示词工程 |
| **AI 视频与短剧漫剧** | [`novel-script`](video-skills/novel-script/SKILL.md) | `novel-script` | 小说拆解与节拍流短剧剧本（10 道质量门） |
| **AI 视频与短剧漫剧** | [`novel-storyboard`](video-skills/novel-storyboard/SKILL.md) | `novel-storyboard` | 三层分镜、关键帧与 H3 提示词（18 道质量门） |
| **AI 视频与短剧漫剧** | [`short-drama`](video-skills/short-drama/SKILL.md) | `short-drama` | AI 短剧与漫剧全流程制作总控路由 |
| **AI 视频与短剧漫剧** | [`short-drama-storyboard`](video-skills/short-drama-storyboard/SKILL.md) | `short-drama-storyboard` | 短剧分镜拆解与首尾帧提示词生成 |
| **AI 视频与短剧漫剧** | [`short-drama-video-prompts`](video-skills/short-drama-video-prompts/SKILL.md) | `short-drama-video-prompts` | 短剧动态视频、运镜与配乐提示词 |
| **AI 视频与短剧漫剧** | [`manju-laoli-director`](video-skills/manju-laoli-director/SKILL.md) | `short-drama-director` | 抖音/红果爆款漫剧老李 V8.2.0-SLIM 导演规范 |
| **宣传片与短视频** | [`video-shotcraft`](video-skills/video-shotcraft/SKILL.md) | `video-shotcraft` | 产品宣传片（124 张镜头卡）+ Remotion/剪映导出 |
| **宣传片与短视频** | [`stickman-video-director`](video-skills/stickman-video-director/SKILL.md) | `directing-stickman-videos` | 无人出镜火柴人科普短视频（20+ 画风全流程） |
| **宣传片与短视频** | [`video-talkcraft`](video-skills/video-talkcraft/SKILL.md) | `video-talkcraft` | 中文口播动效、去气口与字级声画对齐 |
| **编程出片与动画** | [`hyperframes`](video-skills/hyperframes/SKILL.md) | `hyperframes` | HTML/CSS/GSAP 确定性时间轴渲染 MP4 |
| **编程出片与动画** | [`remotion-best-practices`](video-skills/remotion-best-practices/SKILL.md) | `remotion-best-practices` | Remotion React 视频官方总路由索引 |
| **编程出片与动画** | [`remotion-create`](video-skills/remotion-create/SKILL.md) | `remotion-create` | Remotion 视频工程脚手架与 Studio 启动规范 |
| **编程出片与动画** | [`remotion-captions`](video-skills/remotion-captions/SKILL.md) | `remotion-captions` | Remotion `Caption` 字幕数据契约与呈现 |
| **编程出片与动画** | [`huashu-art-motion`](video-skills/huashu-art-motion/SKILL.md) | `huashu-art-motion` | 36 种艺术画风与 9 种解说动画镜头语法 |
| **编程出片与动画** | [`manimce-best-practices`](video-skills/manimce-best-practices/SKILL.md) | `manimce-best-practices` | 3Blue1Brown 风格 Manim Community 数学动画 |
| **本地剪辑与后制** | [`ffmpeg-skill`](video-skills/ffmpeg-skill/SKILL.md) | `ffmpeg-skill` | 本地 FFmpeg 41 个无云端剪辑/字幕/响度工具 |
| **本地剪辑与后制** | [`openchatcut`](video-skills/openchatcut/SKILL.md) | `openchatcut` | 本地优先对话式多轨视频剪辑 MCP 入口 |

---

## 快速开始

### 1. 在 Antigravity 中启用（工作区级）
将选中的技能目录复制到目标工作区的 `.agent/skills/<skill-name>/` 下即可自动发现生效：

```powershell
# 示例：在当前工作区启用 humanizer-zh 与 seedance2-zh
Copy-Item -Recurse .\writing-skills\humanizer-zh .\.agent\skills\humanizer-zh
Copy-Item -Recurse .\video-skills\seedance2-zh .\.agent\skills\seedance2-zh
```

### 2. 在 Claude Code / Codex 中启用（全局或项目级）
将选中的技能目录复制到 `~/.claude/skills/<skill-name>/`（全局）或项目目录下的 `.claude/skills/<skill-name>/`。

### 3. 安装完整原仓库（需要跑脚本或本地渲染时）
对于依赖原仓库 `scripts/`、`references/` 或本地渲染环境（如 `Remotion`、`HyperFrames`、`FFmpeg`、`OpenChatCut`、`drama-skills`）的技能，请按整理报告中的对应命令安装完整包：

```bash
# 整理报告中的常见安装示例
npx skills add https://github.com/op7418/Humanizer-zh.git
npx skills add zenstory-ai/drama-skills -y -g
npx skills add heygen-com/hyperframes
npx ffmpeg-skill setup
```

---

## 版权与许可说明

本仓库收录的所有 `SKILL.md` 均保留原仓库的 YAML frontmatter、作者归属与规范文本。商用前请务必核对原仓库各自的开源或授权协议（如 MIT、Apache-2.0、AGPL、PolyForm Noncommercial，以及 `writing-dna-skill`、`video-talkcraft` 等仓库的商业授权提示）。
