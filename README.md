<div align="center">

# Creation-by-Zero Skills

**Curated AI Agent Skills (`SKILL.md`) for Chinese Writing & Video Creation**

[![Skills](https://img.shields.io/badge/Skills-38%20Curated-blue)](#repository-structure)
[![Reports](https://img.shields.io/badge/Reports-2%20Guides-green)](#curated-reports)
[![Compatible](https://img.shields.io/badge/Compatible-Antigravity%20%7C%20Claude%20Code%20%7C%20Codex-purple)](#quick-start)

[English](README.md) | [简体中文](README.zh-CN.md) | [日本語](README.ja.md)

</div>

---

## Overview

**Creation-by-Zero Skills** is a curated collection of **38 core `SKILL.md` files** and **2 structured evaluation reports** gathered from high-star and community-verified GitHub repositories (audited as of `2026-12-07`).

It is designed for creators, indie hackers, and AI-assisted workflows across two main tracks:
1. **Chinese & Bilingual Writing (`writing-skills/`, 20 skills)** — WeChat Official Accounts, Xiaohongshu visual cards, e-commerce copywriting, X (Twitter) growth, web novels, academic/thesis writing, official documents, style cloning, and de-AI-fying ("humanizing") prose.
2. **Video Creation & Production (`video-skills/`, 18 skills)** — Talking-head & explainer motion graphics, product launch videos, faceless stickman shorts, AI short dramas / comic dramas (`Seedance 2.0` / `2.5`), programmatic video rendering (`Remotion`, `HyperFrames`, `Manim`), and local `FFmpeg` / `OpenChatCut` editing.

---

## Repository Structure

```text
creation-by-zero-skills/
├── README.md                     # Documentation (English)
├── README.zh-CN.md               # Documentation (Simplified Chinese)
├── README.ja.md                  # Documentation (Japanese)
├── 中文写作Skill整理报告.md        # Detailed Writing Skills Report (22 verified repos)
├── 视频创作Skill整理报告.md        # Detailed Video Skills Report (15 high-star repos)
├── writing-skills/               # 20 synced core writing SKILL.md directories
└── video-skills/                 # 18 synced core video SKILL.md directories
```

---

## Curated Reports

For full Star counts, update dates, licensing notes, upstream URLs, and scenario-based skill combinations, see the two reports:

- **[中文写作 Skill 整理报告 (Chinese Writing Skills Report)](中文写作Skill整理报告.md)** — Covers 22 verified repositories across self-media & commercial copy, fiction/webnovels, humanizing & style distillation, academic/technical/official writing, and ecosystem lists.
- **[视频创作 Skill 整理报告 (Video Creation Skills Report)](视频创作Skill整理报告.md)** — Covers 15 rigorously selected high-star repositories across scripting/storyboarding, AI short-drama pipelines, programmatic rendering, post-production/ASR, and benchmarked awesome lists.

---

## Included Skills (`38` Total)

> **Standalone vs. Full-Repo Note**: Some skills work out of the box from a single `SKILL.md` file (e.g., `humanizer-zh`, `anti-defensive-writing`, `seedance2-zh`). Others rely on upstream `scripts/`, `references/`, or local CLIs/MCP servers (e.g., `Remotion`, `HyperFrames`, `FFmpeg`, `OpenChatCut`) to run automated rendering or scoring pipelines; check the reports for full upstream install commands (`npx skills add ...` or `git clone`).

### 1. Writing Skills ([`writing-skills/`](writing-skills/) — 20 Skills)

| Category | Skill Directory | Skill `name` | Core Focus |
| :--- | :--- | :--- | :--- |
| **WeChat & Self-Media** | [`wechat-viral-writer`](writing-skills/wechat-viral-writer/SKILL.md) | `wechat-viral-writer` | WeChat viral article drafting & read-completion scoring |
| **WeChat & Self-Media** | [`wechat-tech-insight-writer`](writing-skills/wechat-tech-insight-writer/SKILL.md) | `wechat-tech-insight-writer` | Opinionated tech/AI deep-dive articles |
| **WeChat & Self-Media** | [`wechat-content-pipeline`](writing-skills/wechat-content-pipeline/SKILL.md) | `wechat-content-pipeline` | End-to-end WeChat topic-to-draft pipeline |
| **WeChat & Self-Media** | [`wechat-skill`](writing-skills/wechat-skill/SKILL.md) | `wechat-skill` | Inline HTML formatting & multi-account draft push |
| **Social & E-Commerce** | [`guizang-social-card-skill`](writing-skills/guizang-social-card-skill/SKILL.md) | `guizang-social-card-skill` | Xiaohongshu cards & WeChat 21:9 / 1:1 covers |
| **Social & E-Commerce** | [`xhs-visual-director`](writing-skills/xhs-visual-director/SKILL.md) | `xhs-visual-director` | Xiaohongshu 3:4 visual planning & image prompts |
| **Social & E-Commerce** | [`ecommerce-visual-copywriting-skill`](writing-skills/ecommerce-visual-copywriting-skill/SKILL.md) | `ecommerce-visual-copywriting` | 7-step SOP for e-commerce hero/detail/A+ visuals |
| **Social & E-Commerce** | [`x-mentor-skill`](writing-skills/x-mentor-skill/SKILL.md) | `x-mastery-mentor` | X (Twitter) topics, threads, diagnosis & growth |
| **Fiction & Webnovels** | [`oh-story`](writing-skills/oh-story/SKILL.md) | `oh-story` | Multi-skill webnovel router & timeline tracking |
| **Fiction & Webnovels** | [`chinese-webnovel-skill`](writing-skills/chinese-webnovel-skill/SKILL.md) | `webnovel-writing` | Chinese webnovel topic selection & "Golden 3 Chapters" |
| **Humanizing & Style** | [`humanizer-zh`](writing-skills/humanizer-zh/SKILL.md) | `humanizer-zh` | **Standalone** — Remove 31 Chinese AI-writing patterns |
| **Humanizing & Style** | [`lieflat-less-ai-tone`](writing-skills/lieflat-less-ai-tone/SKILL.md) | `lieflat-less-ai-tone` | Quantitative AI-tone inspection & minimal edits |
| **Humanizing & Style** | [`writing-dna-skill`](writing-skills/writing-dna-skill/SKILL.md) | `writing-dna-skill` | Distill & clone author style from 20+ full articles |
| **Humanizing & Style** | [`shuorenhua`](writing-skills/shuorenhua/SKILL.md) | `shuorenhua` | Strip jargon/hype & plain-language review/rewrite |
| **Humanizing & Style** | [`renwei-writing`](writing-skills/renwei-writing/SKILL.md) | `renwei-writing` | Subtractive editing preserving authentic human voice |
| **Academic, Tech & Gov** | [`anti-defensive-writing`](writing-skills/anti-defensive-writing/SKILL.md) | `anti-defensive-writing` | **Standalone** — Academic paper & rebuttal reframing |
| **Academic, Tech & Gov** | [`research-writing-skill`](writing-skills/research-writing-skill/SKILL.md) | `research-writing-skill` | Academic paper drafting without fabricated data/DOIs |
| **Academic, Tech & Gov** | [`thesis-skill-hub`](writing-skills/thesis-skill-hub/SKILL.md) | `thesis-skill-hub` | STEM thesis global review & cross-chapter causality |
| **Academic, Tech & Gov** | [`lieflat-gongwen`](writing-skills/lieflat-gongwen/SKILL.md) | `lieflat-gongwen` | Chinese official document drafting & parameter checks |
| **Academic, Tech & Gov** | [`gracker-writing`](writing-skills/gracker-writing/SKILL.md) | `gracker-writing` | Engineer-voiced technical deep dives & postmortems |

### 2. Video Skills ([`video-skills/`](video-skills/) — 18 Skills)

| Category | Skill Directory | Skill `name` | Core Focus |
| :--- | :--- | :--- | :--- |
| **AI Video & Short Drama** | [`seedance2-zh`](video-skills/seedance2-zh/SKILL.md) | `seedance-prompt-zh` | **Standalone** — ByteDance Jimeng Seedance 2.0 `@` prompt guide |
| **AI Video & Short Drama** | [`novel-script`](video-skills/novel-script/SKILL.md) | `novel-script` | Novel-to-short-drama beat script with 10 quality gates |
| **AI Video & Short Drama** | [`novel-storyboard`](video-skills/novel-storyboard/SKILL.md) | `novel-storyboard` | 3-tier storyboarding & keyframes with 18 quality gates |
| **AI Video & Short Drama** | [`short-drama`](video-skills/short-drama/SKILL.md) | `short-drama` | End-to-end AI short/comic drama production router |
| **AI Video & Short Drama** | [`short-drama-storyboard`](video-skills/short-drama-storyboard/SKILL.md) | `short-drama-storyboard` | Short drama shot breakdown & start/end keyframes |
| **AI Video & Short Drama** | [`short-drama-video-prompts`](video-skills/short-drama-video-prompts/SKILL.md) | `short-drama-video-prompts` | Motion, camera & BGM prompts for short drama clips |
| **AI Video & Short Drama** | [`manju-laoli-director`](video-skills/manju-laoli-director/SKILL.md) | `short-drama-director` | Douyin/Hongguo comic-drama director spec (V8.2.0-SLIM) |
| **Product & Shorts** | [`video-shotcraft`](video-skills/video-shotcraft/SKILL.md) | `video-shotcraft` | Product promo shots (124 shot cards) & Remotion/Jianying |
| **Product & Shorts** | [`stickman-video-director`](video-skills/stickman-video-director/SKILL.md) | `directing-stickman-videos` | Faceless stickman explainer shorts (20+ visual styles) |
| **Product & Shorts** | [`video-talkcraft`](video-skills/video-talkcraft/SKILL.md) | `video-talkcraft` | Chinese talking-head motion graphics & word-level sync |
| **Programmatic Rendering** | [`hyperframes`](video-skills/hyperframes/SKILL.md) | `hyperframes` | Deterministic HTML/CSS/GSAP-to-MP4 rendering |
| **Programmatic Rendering** | [`remotion-best-practices`](video-skills/remotion-best-practices/SKILL.md) | `remotion-best-practices` | Official Remotion React video master routing index |
| **Programmatic Rendering** | [`remotion-create`](video-skills/remotion-create/SKILL.md) | `remotion-create` | Remotion project scaffolding (`create-video`) |
| **Programmatic Rendering** | [`remotion-captions`](video-skills/remotion-captions/SKILL.md) | `remotion-captions` | Remotion `Caption` schema & subtitle workflows |
| **Programmatic Rendering** | [`huashu-art-motion`](video-skills/huashu-art-motion/SKILL.md) | `huashu-art-motion` | 36 art styles & 9 explainer motion grammars |
| **Programmatic Rendering** | [`manimce-best-practices`](video-skills/manimce-best-practices/SKILL.md) | `manimce-best-practices` | 3Blue1Brown-style Manim Community math animations |
| **Editing & Post** | [`ffmpeg-skill`](video-skills/ffmpeg-skill/SKILL.md) | `ffmpeg-skill` | Local FFmpeg workflow (41 tools, karaoke subs, EBU R128) |
| **Editing & Post** | [`openchatcut`](video-skills/openchatcut/SKILL.md) | `openchatcut` | Conversational local multi-track editor via MCP |

---

## Quick Start

### 1. Use in Antigravity (Workspace-Scoped)
Copy any desired skill folder into `.agent/skills/<skill-name>/` inside your workspace:

```powershell
# Example: enable humanizer-zh and seedance2-zh in your workspace
Copy-Item -Recurse .\writing-skills\humanizer-zh .\.agent\skills\humanizer-zh
Copy-Item -Recurse .\video-skills\seedance2-zh .\.agent\skills\seedance2-zh
```

### 2. Use in Claude Code / Codex (Global or Project-Scoped)
Copy the desired skill folder to `~/.claude/skills/<skill-name>/` (global) or `.claude/skills/<skill-name>/` (project-level).

### 3. Install Full Upstream Packages (When Scripts / Renderers Are Needed)
For skills that require `scripts/`, `references/`, or local rendering engines (`Remotion`, `HyperFrames`, `FFmpeg`, `OpenChatCut`, `drama-skills`, etc.), install the full upstream repository using the commands documented in the two reports:

```bash
# Examples from the reports
npx skills add https://github.com/op7418/Humanizer-zh.git
npx skills add zenstory-ai/drama-skills -y -g
npx skills add heygen-com/hyperframes
npx ffmpeg-skill setup
```

---

## License & Attribution

All `SKILL.md` files retain their original upstream frontmatter, authorship, and specifications. Please comply with each upstream repository's individual license (e.g., MIT, Apache-2.0, AGPL, PolyForm Noncommercial, or commercial authorization notices such as `writing-dna-skill` and `video-talkcraft`) before commercial use.
