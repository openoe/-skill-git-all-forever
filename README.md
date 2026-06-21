# 🛠️ 大侠通用文创套件 Skill Kit

> **万物皆 Git — 把一切创作、知识、协作变成可追溯可回滚的流水线**
> *Everything is Git — turn creation, knowledge, and collaboration into traceable, rollback-able pipelines*

---

**Daxia GAF Skill Kit** 是一套基于 **Git-All-Forever (GAF)** 理念的通用创作/知识管理资产管线。

它不是工具，而是一种 **可复用的工作流骨架** —— 小说、音乐、短视频、研报、企业维基、OA审批、聊天存档……一切有"素材→加工→产出"流程的事，都能用它管起来。

---

## 🇨🇳 中文说明

### 核心理念

任何有 **信息/素材 → 加工/流转 → 产出/决策** 模式的事情，都可用同一套骨架管理：

```
Git 仓库          ← 版本控制（追回任何历史）
结构化状态/文档   ← 当前状态/角色/资产/知识/流程
提示词合成器      ← 从状态文件生成 AI 任务的输入（可选）
输出目录          ← 章节/音轨/脚本/草稿/报告
```

### 三大支柱

| 支柱 | 作用 |
|:---|---:|
| **文件即数据库** | 所有信息存为结构化文本文件，零依赖 |
| **Git 即流程引擎** | 版本/分支/合并/标签天然对应编辑/草稿/审稿/发布 |
| **AI 即助手** | 提示词合成器按需调用 AI，人不依赖 AI 也能跑 |

### 适用场景

- 📖 **小说/网文** — 角色+大纲+伏笔+章节，全量 Git 追踪
- 🎬 **短视频脚本** — 人设+钩子库+脚本结构+素材参考
- 🧪 **研究报告** — 搜索记录+原文抓取→关键发现→报告输出
- 🏢 **企业知识维基/OA** — 零成本企业级知识库，替代付费OA
- 🎵 **音乐制作** — 采样+音色预设+分轨+混音版本管理
- 💬 **聊天/日志存档** — 自动 Git 提交，永不丢失

### 核心原则

1. **文件优先** — 所有状态都是可读写的文本文件，不依赖数据库
2. **Git 原生** — 不用额外基础设施，有 Git 就能跑
3. **换皮不换芯** — 换一套资产文件 = 换一个创作类型/业务场景
4. **AI 可选** — AI 加速但不是必须，纯人工流一样跑
5. **离线优先** — 不需要联网也能工作
6. **数据主权** — 全在自己硬盘上，不上传任何第三方

### 目录结构

```
my-project/
├── state.json           ← 当前状态（写到哪了/进度/角色）
├── template/            ← 类型模板（novel/script/research/wiki 等）
├── prompts/             ← 提示词模板
├── assets/              ← 素材/参考文件
├── output/              ← 产出
├── compose_prompt.py    ← 提示词合成器
├── produce_output.py    ← 产出入库
└── CHANGELOG.md         ← 变更日志
```

---

## 🇬🇧 English

### Core Philosophy

Any process that follows **Input → Processing → Output** can be managed with the same skeleton:

```
Git repository      ← Version control (recover any point in history)
Structured state    ← Current status, roles, assets, knowledge, flow
Prompt composer     ← Generate AI task inputs from state files (optional)
Output directory    ← Chapters / tracks / scripts / drafts / reports
```

### Three Pillars

| Pillar | Role |
|:---|---:|
| **Files as Database** | All information stored as structured text files, zero dependencies |
| **Git as Engine** | Versions, branches, merges, tags naturally map to editing, drafting, review, and release |
| **AI as Assistant** | Prompt composer calls AI on demand, but humans can run without AI |

### Use Cases

- 📖 **Novels / Web Fiction** — Characters + outline + foreshadowing + chapters
- 🎬 **Short Video Scripts** — Personas + hook library + script structure
- 🧪 **Research Reports** — Search records + source capture → findings → report
- 🏢 **Enterprise Wiki / OA** — Zero-cost enterprise knowledge base
- 🎵 **Music Production** — Samples + presets + tracks + mix versions
- 💬 **Chat / Log Archives** — Auto Git commit, never lose a message

### Design Principles

1. **File-first** — All state is readable/writable text, no database required
2. **Git-native** — No extra infrastructure needed, just Git
3. **Skin-and-bones** — Swap asset files = swap creative type or business scenario
4. **AI-optional** — AI accelerates but isn't required
5. **Offline-first** — Works without internet
6. **Data sovereignty** — Everything stays on your hard drive

---

## 🚀 Quick Start

```bash
# Clone / init your project
git init my-project
cd my-project

# Add the GAF skeleton files from this kit
# (Copy templates from docs/examples/)

# Start creating
python3 compose_prompt.py --direction "next" --save-prompt
# → paste prompt_out.md to AI / write manually
# → save output → git commit

# Track everything
git add .
git commit -m "chapter 1 draft"
```

---

## 📁 Repository Structure

```
daxia-gaf-skill/
├── README.md              ← This file (bilingual)
├── SKILL.md               ← Full skill definition
├── docs/
│   ├── quickstart.md      ← Quick start guide
│   ├── templates/         ← Type templates
│   └── examples/          ← Use case examples
```

---

## 📜 License

MIT — free to use, modify, and share.

---

*Made with 🧬 by 大侠 & 蟹老板*
*CEF Powered — Connect Everything Forever*

---

*CEF Powered — Connect Everything Forever*
*由大侠 & 蟹老板共同维护*
