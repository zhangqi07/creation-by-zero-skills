<div align="center">

# Creation-by-Zero Skills

**中国語ライティング・動画制作向け AI Agent Skill（`SKILL.md`）厳選コレクション**

[![Skills](https://img.shields.io/badge/Skills-38%20件収録-blue)](#リポジトリ構成)
[![Reports](https://img.shields.io/badge/Reports-2%20件の調査レポート-green)](#調査レポート)
[![Compatible](https://img.shields.io/badge/対応-Antigravity%20%7C%20Claude%20Code%20%7C%20Codex-purple)](#クイックスタート)

[English](README.md) | [简体中文](README.zh-CN.md) | [日本語](README.ja.md)

</div>

---

## 概要

**Creation-by-Zero Skills** は、GitHub の公開リポジトリから精査・選定した **38 個のコア `SKILL.md` ファイル** と **2 本の体系的な調査・選定レポート** をまとめたコレクションです（調査基準日：`2026-12-07`）。

主に以下の 2 つのクリエイティブ領域をカバーしています：
1. **中国語・バイリンガルライティング（`writing-skills/`、20 スキル）**：WeChat 公式アカウント記事・HTML 整形、小紅書（RED）ビジュアル構成、EC 商品コピー、X（Twitter）運用、Web 小説連載、文体蒸留・再現、AI 感の除去（ヒューマナイズ）、学術論文・学位論文・公文書・技術記事の執筆。
2. **動画制作・映像プロダクション（`video-skills/`、18 スキル）**：トーク解説モーション、製品プロモーション動画、顔出しなし棒人間ショート動画、AI ショートドラマ／漫画ドラマ制作パイプライン（`Seedance 2.0` / `2.5`）、プログラマブル動画レンダリング（`Remotion`、`HyperFrames`、`Manim`）、ローカル `FFmpeg` / `OpenChatCut` 編集。

---

## リポジトリ構成

```text
creation-by-zero-skills/
├── README.md                     # 英語版ドキュメント
├── README.zh-CN.md               # 簡体字中国語版ドキュメント
├── README.ja.md                  # 日本語版ドキュメント
├── 中文写作Skill整理报告.md        # ライティング Skill 調査レポート（検証済み 22 リポジトリ）
├── 视频创作Skill整理报告.md        # 動画制作 Skill 調査レポート（厳選高スター 15 リポジトリ）
├── writing-skills/               # 同期済みライティング系 SKILL.md（20 ディレクトリ）
└── video-skills/                 # 同期済み動画制作系 SKILL.md（18 ディレクトリ）
```

---

## 調査レポート

各リポジトリの Star 数、最終更新日、ライセンス条件、元リポジトリ URL、用途別の推奨組み合わせについては、以下の詳細レポートをご参照ください：

- **[中国語ライティング Skill 整理レポート](中文写作Skill整理报告.md)**：SNS・商用コピー、小説、AI 臭除去・文体再現、技術／学術／公文書など検証済み 22 リポジトリを網羅。
- **[動画制作 Skill 整理レポート](视频创作Skill整理报告.md)**：スクリプト・絵コンテ、AI ショートドラマ、コード駆動レンダリング、ローカル編集・字幕処理など厳選 15 リポジトリを収録。

---

## 収録スキル一覧（全 38 件）

> **単体利用と依存関係について**：`humanizer-zh`、`anti-defensive-writing`、`seedance2-zh` などは単一の `SKILL.md` のみで即座に利用可能です。一方、自動スクリプト実行や MP4 レンダリングが必要なスキルは、元リポジトリの `scripts/`、`references/` やローカル CLI/MCP（`Remotion`、`HyperFrames`、`FFmpeg`、`OpenChatCut` など）を必要とします。導入コマンドはレポート内の記載をご確認ください。

### 1. ライティング系スキル（[`writing-skills/`](writing-skills/) — 20 件）

| カテゴリ | ディレクトリ | Skill `name` | 主な用途 |
| :--- | :--- | :--- | :--- |
| **WeChat・SNS 運用** | [`wechat-viral-writer`](writing-skills/wechat-viral-writer/SKILL.md) | `wechat-viral-writer` | WeChat バズ記事構成・読了率スコアリング |
| **WeChat・SNS 運用** | [`wechat-tech-insight-writer`](writing-skills/wechat-tech-insight-writer/SKILL.md) | `wechat-tech-insight-writer` | 明確な主張を持つテック・AI 長文記事執筆 |
| **WeChat・SNS 運用** | [`wechat-content-pipeline`](writing-skills/wechat-content-pipeline/SKILL.md) | `wechat-content-pipeline` | WeChat 企画から下書き入稿までの自動化 |
| **WeChat・SNS 運用** | [`wechat-skill`](writing-skills/wechat-skill/SKILL.md) | `wechat-skill` | インライン HTML 整形・複数アカウント下書き送信 |
| **SNS・EC・X** | [`guizang-social-card-skill`](writing-skills/guizang-social-card-skill/SKILL.md) | `guizang-social-card-skill` | 小紅書カード画像・WeChat 21:9 / 1:1 カバー生成 |
| **SNS・EC・X** | [`xhs-visual-director`](writing-skills/xhs-visual-director/SKILL.md) | `xhs-visual-director` | 小紅書 3:4 投稿企画・ビジュアル設計・画像 Prompt |
| **SNS・EC・X** | [`ecommerce-visual-copywriting-skill`](writing-skills/ecommerce-visual-copywriting-skill/SKILL.md) | `ecommerce-visual-copywriting` | EC 商品画像・LP・A+ 訴求の 7 ステップ SOP |
| **SNS・EC・X** | [`x-mentor-skill`](writing-skills/x-mentor-skill/SKILL.md) | `x-mastery-mentor` | X (Twitter) ネタ出し・スレッド執筆・アカウント成長 |
| **小説・Web 小説** | [`oh-story`](writing-skills/oh-story/SKILL.md) | `oh-story` | Web 小説の統合ルーターと二重タイムライン管理 |
| **小説・Web 小説** | [`chinese-webnovel-skill`](writing-skills/chinese-webnovel-skill/SKILL.md) | `webnovel-writing` | Web 小説の題材選定・冒頭 3 話設計・文体修正 |
| **AI 臭除去・文体再現** | [`humanizer-zh`](writing-skills/humanizer-zh/SKILL.md) | `humanizer-zh` | **単体利用可** — 中国語 AI 特有表現（31 項目）の除去 |
| **AI 臭除去・文体再現** | [`lieflat-less-ai-tone`](writing-skills/lieflat-less-ai-tone/SKILL.md) | `lieflat-less-ai-tone` | 定量診断と最小限の書き換えによる AI 臭除去 |
| **AI 臭除去・文体再現** | [`writing-dna-skill`](writing-skills/writing-dna-skill/SKILL.md) | `writing-dna-skill` | 20 本以上の記事から著者の文体 DNA を 6 層抽出・再現 |
| **AI 臭除去・文体再現** | [`shuorenhua`](writing-skills/shuorenhua/SKILL.md) | `shuorenhua` | 専門用語・誇張表現を削ぎ落とした平易なリライト |
| **AI 臭除去・文体再現** | [`renwei-writing`](writing-skills/renwei-writing/SKILL.md) | `renwei-writing` | 引き算の編集で「人間味」を残すエッセイ・口述推敲 |
| **学術・技術・公文書** | [`anti-defensive-writing`](writing-skills/anti-defensive-writing/SKILL.md) | `anti-defensive-writing` | **単体利用可** — 学術論文・Rebuttal の弱気表現排除 |
| **学術・技術・公文書** | [`research-writing-skill`](writing-skills/research-writing-skill/SKILL.md) | `research-writing-skill` | データ・DOI 捏造禁止を徹底した研究論文執筆 |
| **学術・技術・公文書** | [`thesis-skill-hub`](writing-skills/thesis-skill-hub/SKILL.md) | `thesis-skill-hub` | 理系修士・博士論文の全体レビューと章間整合性検査 |
| **学術・技術・公文書** | [`lieflat-gongwen`](writing-skills/lieflat-gongwen/SKILL.md) | `lieflat-gongwen` | 中国語公文書 7 類型の執筆と文長・形式チェック |
| **学術・技術・公文書** | [`gracker-writing`](writing-skills/gracker-writing/SKILL.md) | `gracker-writing` | エンジニア視点の技術解説・障害／実践振り返り記事 |

### 2. 動画制作系スキル（[`video-skills/`](video-skills/) — 18 件）

| カテゴリ | ディレクトリ | Skill `name` | 主な用途 |
| :--- | :--- | :--- | :--- |
| **AI 動画・ショートドラマ** | [`seedance2-zh`](video-skills/seedance2-zh/SKILL.md) | `seedance-prompt-zh` | **単体利用可** — Seedance 2.0 `@` 参照プロンプト設計 |
| **AI 動画・ショートドラマ** | [`novel-script`](video-skills/novel-script/SKILL.md) | `novel-script` | 小説からのビート構成ショートドラマ脚本（10 関門） |
| **AI 動画・ショートドラマ** | [`novel-storyboard`](video-skills/novel-storyboard/SKILL.md) | `novel-storyboard` | 3 層絵コンテ・キーフレーム・H3 Prompt（18 関門） |
| **AI 動画・ショートドラマ** | [`short-drama`](video-skills/short-drama/SKILL.md) | `short-drama` | AI ショートドラマ／漫画ドラマ制作統合ルーター |
| **AI 動画・ショートドラマ** | [`short-drama-storyboard`](video-skills/short-drama-storyboard/SKILL.md) | `short-drama-storyboard` | ショートドラマのカット割り・始点／終点フレーム設計 |
| **AI 動画・ショートドラマ** | [`short-drama-video-prompts`](video-skills/short-drama-video-prompts/SKILL.md) | `short-drama-video-prompts` | ショートドラマ向け動作・カメラワーク・BGM Prompt |
| **AI 動画・ショートドラマ** | [`manju-laoli-director`](video-skills/manju-laoli-director/SKILL.md) | `short-drama-director` | Douyin/紅果向け漫画ドラマ監督仕様（V8.2.0-SLIM） |
| **PR・ショート動画** | [`video-shotcraft`](video-skills/video-shotcraft/SKILL.md) | `video-shotcraft` | 製品紹介動画（124 ショットカード）＋ Remotion 出力 |
| **PR・ショート動画** | [`stickman-video-director`](video-skills/stickman-video-director/SKILL.md) | `directing-stickman-videos` | 顔出しなし棒人間解説ショート（20 以上の画風対応） |
| **PR・ショート動画** | [`video-talkcraft`](video-skills/video-talkcraft/SKILL.md) | `video-talkcraft` | 中国語トーク動画のモーション演出・無音カット・字幕同期 |
| **コードレンダリング** | [`hyperframes`](video-skills/hyperframes/SKILL.md) | `hyperframes` | HTML/CSS/GSAP からの決定論的 MP4 レンダリング |
| **コードレンダリング** | [`remotion-best-practices`](video-skills/remotion-best-practices/SKILL.md) | `remotion-best-practices` | Remotion 公式 React 動画制作マスターインデックス |
| **コードレンダリング** | [`remotion-create`](video-skills/remotion-create/SKILL.md) | `remotion-create` | Remotion プロジェクト初期化（`create-video`） |
| **コードレンダリング** | [`remotion-captions`](video-skills/remotion-captions/SKILL.md) | `remotion-captions` | Remotion `Caption` スキーマ・字幕レンダリング規約 |
| **コードレンダリング** | [`huashu-art-motion`](video-skills/huashu-art-motion/SKILL.md) | `huashu-art-motion` | 36 種のアートスタイル・9 種の解説モーション文法 |
| **コードレンダリング** | [`manimce-best-practices`](video-skills/manimce-best-practices/SKILL.md) | `manimce-best-practices` | 3Blue1Brown 風 Manim Community 数理アニメーション |
| **編集・ポスプロ** | [`ffmpeg-skill`](video-skills/ffmpeg-skill/SKILL.md) | `ffmpeg-skill` | ローカル FFmpeg 41 ツール（字幕・無音削除・EBU R128） |
| **編集・ポスプロ** | [`openchatcut`](video-skills/openchatcut/SKILL.md) | `openchatcut` | ローカル対話型マルチトラック動画編集 MCP 連携 |

---

## クイックスタート

### 1. Antigravity で使う（ワークスペース単位）
使いたいスキルのディレクトリを、対象ワークスペースの `.agent/skills/<skill-name>/` にコピーします：

```powershell
# 例：humanizer-zh と seedance2-zh を現在のワークスペースで有効化
Copy-Item -Recurse .\writing-skills\humanizer-zh .\.agent\skills\humanizer-zh
Copy-Item -Recurse .\video-skills\seedance2-zh .\.agent\skills\seedance2-zh
```

### 2. Claude Code / Codex で使う（グローバルまたはプロジェクト単位）
選択したスキルディレクトリを `~/.claude/skills/<skill-name>/`（グローバル）または `.claude/skills/<skill-name>/`（プロジェクト単位）に配置します。

### 3. 完全版パッケージのインストール（スクリプト・レンダリングが必要な場合）
元リポジトリの `scripts/`、`references/` やローカル実行環境（`Remotion`、`HyperFrames`、`FFmpeg`、`OpenChatCut`、`drama-skills` など）が必要な場合は、レポートに記載されたコマンドで元リポジトリ一式を導入してください：

```bash
# レポート記載の導入コマンド例
npx skills add https://github.com/op7418/Humanizer-zh.git
npx skills add zenstory-ai/drama-skills -y -g
npx skills add heygen-com/hyperframes
npx ffmpeg-skill setup
```

---

## ライセンスと帰属表示

収録されているすべての `SKILL.md` は、元リポジトリの YAML frontmatter・著作権表示・仕様を保持しています。商用利用の際は、各リポジトリのライセンス（MIT、Apache-2.0、AGPL、PolyForm Noncommercial、および `writing-dna-skill` や `video-talkcraft` 等の商用利用許諾条項）を必ずご確認ください。
