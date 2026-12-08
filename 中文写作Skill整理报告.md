# GitHub 中文写作 Skill 整理报告

> 整理日期：2026-12-07  
> 检索范围：`https://github.com/` 公开仓库（中文写作优先，涵盖自媒体与商业文案、小说与故事创作、通用润色与去 AI 味、技术/学术/公文写作及中文 Skill 合集）  
> 仓库形态：以包含标准 `SKILL.md` 的 AI Agent Skill 为主，高星多技能工作流/Prompt 仓库作补充  
> 本地技能目录：[writing-skills/](writing-skills/)（已同步下载 20 份核心 `SKILL.md`）

---

## 一、快速选型指南（按副业与写作场景推荐）

| 使用场景 | 推荐组合 | 核心作用 |
| :--- | :--- | :--- |
| **微信公众号爆款/深度写作** | `wechat-viral-writer` / `wechat-tech-insight-writer` + `humanizer-zh` + `wechat-skill` | 从选题/完读率量化自检、强观点长文撰写、去 AI 味润色到微信内联 HTML 排版推送 |
| **小红书图文变现** | `xhs-visual-director` 或 `guizang-social-card-skill` | 苏格拉底式选题澄清、3:4 卡片排版规划、逐页生图提示词与发布文案 |
| **电商主图与详情页文案** | `ecommerce-visual-copywriting-skill` | 商品资料转证据账本、成交卖点、分镜、图内文案与生图 Prompt |
| **X (Twitter) 中文账号增长** | `x-mentor-skill` | 推文/长文选题、创作、复盘与账号增长策略 |
| **个人风格复刻 + 去 AI 味** | `writing-dna-skill` + `lieflat-less-ai-tone` / `shuorenhua` / `renwei-writing` | 从 20+ 篇历史文章蒸馏写作 DNA，再用量化体检或极简减法去 AI 味、保住“人味” |
| **网文/长短篇小说连载** | `oh-story` 或 `chinese-webnovel-skill` / `webnovel-writer` | 扫榜选材、黄金三章、双时间线防遗忘、正文生成与去 AI 味 |
| **科研论文 / 学位论文** | `anti-defensive-writing` + `research-writing-skill` / `thesis-skill-hub` | 消除防御性示弱表述、构建强论证叙事、理工科论文因果链总审 |
| **公文材料 / 技术长文** | `lieflat-gongwen` / `dyz-gongwen-skills` / `gracker-writing` | 量化控制公文句长与规范（防编造数据）、工程师口吻技术复盘长文 |

---

## 二、分类仓库清单（共 22 个已核验仓库）

> 注：Star 数与最近更新时间为 2026-12-07 通过 GitHub 页面及 REST API 核验的实时数据。

### 1. 自媒体与商业文案（公众号 / 小红书 / 电商 / X）

| 仓库 | Stars | 更新时间 | 形态 | 语言与核心场景 | 核心能力与安装提示 |
| :--- | :---: | :---: | :--- | :--- | :--- |
| [`op7418/guizang-social-card-skill`](https://github.com/op7418/guizang-social-card-skill) | 8,418 | 2026-10-30 | `SKILL.md` Skill | 中英双语；小红书图文卡片、公众号 21:9 + 1:1 封面 | 28 种版式、10 套 Swiss/Editorial 主题，HTML 渲染转 PNG；需配合仓库 `references/` 与 `scripts/` 使用 |
| [`feichanggege/ecommerce-visual-copywriting-skill`](https://github.com/feichanggege/ecommerce-visual-copywriting-skill) | 1,664 | 2026-10-30 | `SKILL.md` Skill | 中文 & 跨境英文；淘宝/京东/小红书/Amazon 主图、详情页、A+ 图内文案 | 7 步 SOP + 五维 ≥80 分自审机制，严禁编造资质功效；安装：`npx skills add feichanggege/ecommerce-visual-copywriting-skill` |
| [`ziguishian/xhs-visual-director-skill`](https://github.com/ziguishian/xhs-visual-director-skill) | 1,629 | 2026-07-03 | `SKILL.md` Skill | 中文；小红书 3:4 图文策划、视觉方案与发布文案 | 先以 10 个苏格拉底式问题澄清需求，输出风格判断报告、6-8 页结构、逐页生图 Prompt 及发布文案 |
| [`alchaincyf/x-mentor-skill`](https://github.com/alchaincyf/x-mentor-skill) | 1,366 | 2026-12-05 | `SKILL.md` Skill | 中文为主；X (Twitter) 选题、推文/Thread 写作、诊断与增长 | 蒸馏多位创作者方法论与算法启发式规则，适配多款 Agent（仓库含 `references/` 语料） |
| [`TanShilongMario/ArticleSkill`](https://github.com/TanShilongMario/ArticleSkill) | 187 | 2026-01-26 | Prompt / 多模块工作流 | 中文；微信公众号爆款与深度认知文章 | 包含作者人设配置模板、参考风格学习、热点分析、4 类标题公式及去 AI 润色模块（基于 `CLAUDE.md` 与 `skills/*.md`） |
| [`843645440/wechat-skill`](https://github.com/843645440/wechat-skill) | 147 | 2026-10-25 | Multi-skill + Python | 中文；公众号选题、爆款/科技长文写作、去 AI 味、HTML 排版与草稿推送 | 仓库 `.agents/skills/` 内含 `wechat-viral-writer`（含完读率评分脚本）、`wechat-tech-insight-writer`、`wechat-content-pipeline`，根目录 `SKILL.md` 负责防丢样式的内联 HTML 排版与多账号推送 |

### 2. 小说与故事创作（网文 / 长短篇连载）

| 仓库 | Stars | 更新时间 | 形态 | 语言与核心场景 | 核心能力与安装提示 |
| :--- | :---: | :---: | :--- | :--- | :--- |
| [`zenstory-ai/oh-story-claudecode`](https://github.com/zenstory-ai/oh-story-claudecode) | 9,210 | 2026-12-06 | Multi-skill Repo（14 个子技能） | 中文为主；起点/番茄/晋江/七猫/知乎盐言长短篇网文 | 覆盖扫榜选材、拆书、大纲、正文、去 AI 味（`story-deslop`）、审校与封面生成，通过 `_tracking-state.json` 维护双时间线与伏笔；安装：`npx skills add zenstory-ai/oh-story-claudecode -y -g` |
| [`lingfengQAQ/webnovel-writer`](https://github.com/lingfengQAQ/webnovel-writer) | 8,150 | 2026-12-04 | Claude Code 插件 / 工作台 | 中文；200 万字量级长篇网文连载 | 针对长篇创作“遗忘”与“幻觉”痛点，串联初始化设定、卷纲、写章、审查、记忆沉淀与状态可视化面板 |
| [`Tomsawyerhu/Chinese-WebNovel-Skill`](https://github.com/Tomsawyerhu/Chinese-WebNovel-Skill) | 1,121 | 2026-08-28 | `SKILL.md` + 语料模块 | 中文；网文选材、黄金三章、卷纲章纲与正文改写 | “主 SKILL 路由 + 10 个专项模块 + 本地语料检索”架构，硬约束开头抓手与去 AI 味（默认分支 `v2`） |

### 3. 通用润色、去 AI 味与风格复刻

| 仓库 | Stars | 更新时间 | 形态 | 语言与核心场景 | 核心能力与安装提示 |
| :--- | :---: | :---: | :--- | :--- | :--- |
| [`blader/humanizer`](https://github.com/blader/humanizer) | 77,811 | 2026-11-19 | `SKILL.md` Skill | 英文（中文生态众多 Humanizer 的上游原版） | 基于 Wikipedia *Signs of AI writing* 构建，去除假对比、强凑三连、破折号滥用等 AI 腔；做英文写作时必装 |
| [`op7418/Humanizer-zh`](https://github.com/op7418/Humanizer-zh) | 24,498 | 2026-09-23 | `SKILL.md` Skill | 中文；博客、评论、技术文档、商务文本去模板化润色 | 深度汉化与规则重构，总结 31 条中文 AI 味线索，强调保事实、保作者声音、保护代码块与 URL；安装：`npx skills add https://github.com/op7418/Humanizer-zh.git` |
| [`larashero3-dotcom/lieflat-less-ai-tone`](https://github.com/larashero3-dotcom/lieflat-less-ai-tone) | 9,722 | 2026-11-11 | `SKILL.md` + Python 检测 | 中文为主；成稿量化体检与最小改动去 AI 味 | 基于 1,169 篇语料研究，先跑 `detect.py`（90 项指标）+ 语义打标输出检测报告，待用户确认后再按白名单最小改写；安装：`npx skills add larashero3-dotcom/lieflat-less-ai-tone` |
| [`larashero3-dotcom/writing-dna-skill`](https://github.com/larashero3-dotcom/writing-dna-skill) | 3,441 | 2026-11-11 | `SKILL.md` Skill | 中英双语；从 ≥20 篇全文中蒸馏并复刻特定作者文风 | 6 层风格蒸馏（表层语言/结构/选题/素材/认知/视觉），生成 `Writing-DNA.md` 并衔接去 AI 味清理（注：含商业授权提示） |
| [`MrGeDiao/shuorenhua`](https://github.com/MrGeDiao/shuorenhua) | 2,954 | 2026-12-06 | `SKILL.md` Skill | 中文优先；去黑话、去宣传腔、长文平实改写、只审不改 | 支持在文件内生成带编号修订清单并按编号撤销，保留数字、术语与代码块；安装：`npx skills add MrGeDiao/shuorenhua` |
| [`orange2ai/renwei-writing`](https://github.com/orange2ai/renwei-writing) | 1,138 | 2026-06-13 | `SKILL.md` Skill | 中文为主；个人随笔与口述稿润色（保留“人味儿”） | “位置、代价、手迹”三原则，坚持只做减法、不写金句、保留语气词与白描 |

### 4. 技术、学术与公文写作

| 仓库 | Stars | 更新时间 | 形态 | 语言与核心场景 | 核心能力与安装提示 |
| :--- | :---: | :---: | :--- | :--- | :--- |
| [`Adkid-Zephyr/anti-defensive-writing-Skill`](https://github.com/Adkid-Zephyr/anti-defensive-writing-Skill) | 7,878 | 2026-11-15 | `SKILL.md` + Prompt | 中英双语；学术论文写作、摘要/引言重构与 Rebuttal | 提出“学术发布会原则”，禁止防御性示弱词，围绕最强证据重构叙事并附 8 项交稿自查清单 |
| [`zLanqing/codex-claude-academic-skills`](https://github.com/zLanqing/codex-claude-academic-skills) | 6,551 | 2026-05-14 | Multi-skill Repo | 中文优先；科研论文撰写、学术 Word/PPT、科研绘图 | 含 `research-writing-skill`、`office-academic-skill`、`scientific-toolkit-skill`，严格禁止编造数据与 DOI |
| [`larashero3-dotcom/lieflat-gongwen`](https://github.com/larashero3-dotcom/lieflat-gongwen) | 2,837 | 2026-11-11 | `SKILL.md` + 校验脚本 | 中文；调研报告、领导讲话、工作方案等 7 类公文 | 基于 102 万字语料统计量化句长、顿号密度与标题层级，缺数据时标 `【待补：xx】` 绝不编造 |
| [`duyunzhoudyz/dyz-gongwen-skills`](https://github.com/duyunzhoudyz/dyz-gongwen-skills) | 1,027 | 2026-12-03 | Multi-skill Repo（22 个） | 中文；机关/国企/高校/医院公文起草、核稿与国标排版 | 支持涉密识别拦截、13 类规则机检与 GB/T 9704-2012 版式导出（支持离线/信创环境） |
| [`DQXCJ-a11y/thesis-skill-hub`](https://github.com/DQXCJ-a11y/thesis-skill-hub) | 213 | 2026-03-16 | `SKILL.md` + 网页 Prompt | 中文；理工科硕博学位论文总审与分章精修 | 无需命令行，直接粘贴至网页版 AI 对话使用，强调跨章因果链一致性与禁编数据 |
| [`Gracker/gracker-writing`](https://github.com/Gracker/gracker-writing) | 54 | 2026-12-04 | `SKILL.md` Skill | 中文为主；技术深度文章、实战复盘、访谈报道与公众号长文 | 强调工程师直接交流口吻与事实边界，按任务路由按需加载 `references/` 细则；安装：`npx skills add Gracker/gracker-writing --yes --global` |

### 5. 中文 Skill 合集与生态导航

| 仓库 | Stars | 更新时间 | 形态 | 语言与核心场景 | 核心能力与安装提示 |
| :--- | :---: | :---: | :--- | :--- | :--- |
| [`laolaoshiren/claude-code-skills-zh`](https://github.com/laolaoshiren/claude-code-skills-zh) | 935 | 2026-12-01 | Awesome List + 22 个原创技能 | 中文；覆盖公众号、小红书、学术、开发效率等全场景 | 收录 456+ 核验中文资源目录与 22 个原创技能，适合持续发现新中文写作 Skill |

---

## 三、本地已下载 `SKILL.md` 清单与使用方式

已将最核心的 **20 份 `SKILL.md`** 原文件同步下载至本地 [writing-skills/](writing-skills/) 目录（保留原仓库 YAML frontmatter 与正文规范，兼容 Antigravity 与 Claude Code）。

> **重要提示**：部分 Skill 仅靠单份 `SKILL.md` 即可直接工作（**单文件可用**）；另一部分复杂 Skill 在正文内会引用原仓库的 `scripts/` 或 `references/`（**需按需补全仓库**，若只需要其方法论与写作约束也可直接阅读/粘贴使用，若需跑自动化脚本或全套模板请执行对应的 `git clone` 或 `npx skills add`）。

| 本地目录 | Skill `name` | 大小 | 所属分类 | 独立性 / 依赖说明 |
| :--- | :--- | :---: | :--- | :--- |
| [`writing-skills/humanizer-zh/SKILL.md`](writing-skills/humanizer-zh/SKILL.md) | `humanizer-zh` | 20.5 KB | 去 AI 味润色 | **单文件立即可用**（无外部脚本/参考文件依赖） |
| [`writing-skills/anti-defensive-writing/SKILL.md`](writing-skills/anti-defensive-writing/SKILL.md) | `anti-defensive-writing` | 5.5 KB | 学术论文写作 | **单文件立即可用**（无外部脚本/参考文件依赖） |
| [`writing-skills/thesis-skill-hub/SKILL.md`](writing-skills/thesis-skill-hub/SKILL.md) | `thesis-skill-hub` | 4.5 KB | 学位论文总审 | 含阶段入口索引，单文件可做总审；分章精修需原仓库 `deep/` 目录 |
| [`writing-skills/renwei-writing/SKILL.md`](writing-skills/renwei-writing/SKILL.md) | `renwei-writing` | 5.9 KB | 人味儿润色 | 核心规则在 `SKILL.md` 内完整自洽；可选补全 `references/post-edit-checklist.md` |
| [`writing-skills/shuorenhua/SKILL.md`](writing-skills/shuorenhua/SKILL.md) | `shuorenhua` | 10.0 KB | 平实改写/审稿 | 核心规则在 `SKILL.md` 内完整自洽；另有 `references/` 案例补充 |
| [`writing-skills/lieflat-less-ai-tone/SKILL.md`](writing-skills/lieflat-less-ai-tone/SKILL.md) | `lieflat-less-ai-tone` | 28.2 KB | 量化去 AI 味 | 完整流程需原仓库 `scripts/detect.py` 与 `references/semantic-criteria.md` |
| [`writing-skills/writing-dna-skill/SKILL.md`](writing-skills/writing-dna-skill/SKILL.md) | `writing-dna-skill` | 15.0 KB | 风格蒸馏复刻 | 完整流程需原仓库 `templates/author-corpus/zh/`（注意：商业用途需按作者说明获取授权） |
| [`writing-skills/wechat-viral-writer/SKILL.md`](writing-skills/wechat-viral-writer/SKILL.md) | `wechat-viral-writer` | 6.1 KB | 公众号爆款写作 | 写作方法论已完整包含；量化体检需原仓库 `scripts/score_draft.py` |
| [`writing-skills/wechat-tech-insight-writer/SKILL.md`](writing-skills/wechat-tech-insight-writer/SKILL.md) | `wechat-tech-insight-writer` | 6.3 KB | 公众号科技长文 | 主流程已包含；结构轮换与清单细则需原仓库 `references/` |
| [`writing-skills/wechat-content-pipeline/SKILL.md`](writing-skills/wechat-content-pipeline/SKILL.md) | `wechat-content-pipeline` | 8.1 KB | 公众号全流程流水线 | 需原仓库 `scripts/` 与多技能协同才能自动排版推草稿 |
| [`writing-skills/wechat-skill/SKILL.md`](writing-skills/wechat-skill/SKILL.md) | `wechat-skill` | 8.8 KB | 公众号排版与推送 | 需原仓库 `scripts/render_article.py` 与主题配置才能生成微信 HTML |
| [`writing-skills/guizang-social-card-skill/SKILL.md`](writing-skills/guizang-social-card-skill/SKILL.md) | `guizang-social-card-skill` | 33.5 KB | 小红书/封面卡片 | 视觉版式与 HTML 渲染需原仓库 `references/` 与 `scripts/` |
| [`writing-skills/xhs-visual-director/SKILL.md`](writing-skills/xhs-visual-director/SKILL.md) | `xhs-visual-director` | 20.2 KB | 小红书视觉导演 | 策划规则完整，按需读取原仓库 `docs/` 与 `templates/` |
| [`writing-skills/ecommerce-visual-copywriting-skill/SKILL.md`](writing-skills/ecommerce-visual-copywriting-skill/SKILL.md) | `ecommerce-visual-copywriting` | 39.1 KB | 电商视觉与文案 | SOP 与五维自审极详细；平台细则需原仓库 `references/` |
| [`writing-skills/x-mentor-skill/SKILL.md`](writing-skills/x-mentor-skill/SKILL.md) | `x-mastery-mentor` | 10.8 KB | X 运营与写作 | 核心框架完整；案例库在原仓库 `references/` |
| [`writing-skills/chinese-webnovel-skill/SKILL.md`](writing-skills/chinese-webnovel-skill/SKILL.md) | `webnovel-writing` | 11.2 KB | 中文网文主技能 | 选材/开头原则完整；专项阶段细则需原仓库 `references/modules/` |
| [`writing-skills/oh-story/SKILL.md`](writing-skills/oh-story/SKILL.md) | `oh-story` | 9.7 KB | 网文全流程路由 | 多技能路由总控，完整使用建议执行 `npx skills add zenstory-ai/oh-story-claudecode -y -g` |
| [`writing-skills/research-writing-skill/SKILL.md`](writing-skills/research-writing-skill/SKILL.md) | `research-writing-skill` | 4.3 KB | 科研论文写作 | 核心原则完整；分章节修辞参考需原仓库 `references/paper-writing/` |
| [`writing-skills/lieflat-gongwen/SKILL.md`](writing-skills/lieflat-gongwen/SKILL.md) | `lieflat-gongwen` | 23.0 KB | 中文公文写作 | 核心参数与写法完整；量化脚本需原仓库 `scripts/check_params.py` |
| [`writing-skills/gracker-writing/SKILL.md`](writing-skills/gracker-writing/SKILL.md) | `gracker-writing` | 7.6 KB | 工程师技术长文 | 路由框架与约束完整；细则在原仓库 `references/` |

---

## 四、如何在 Antigravity 或 Claude Code 中启用

1. **先浏览挑选**：打开 [`writing-skills/`](writing-skills/) 下任意目录的 `SKILL.md` 查看详细指令。
2. **仅在本工作区启用（Antigravity）**：将选中的技能目录复制到当前工作区的 `.agent/skills/<skill-name>/` 下即可在本项目自动发现生效。
3. **全局/Claude Code 启用**：
   - 将选中目录复制到 `~/.claude/skills/<skill-name>/`（或工作区 `.claude/skills/<skill-name>/`）；
   - 对于依赖 `scripts/` 与 `references/` 的仓库，推荐直接使用命令行安装完整包（例如 `npx skills add <owner>/<repo>` 或 `git clone` 完整仓库）。
