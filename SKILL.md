---
name: "git-all-forever"
description: "万物皆 Git — 通用创作资产管线。小说/音乐/研报/脚本/OA，Git+状态文件+提示词合成=可追溯可回滚的AI协作流"
---

# Git All Forever (GAF) — 通用万能底座

> 万物皆 Git：把一切创作过程、知识管理、企业协作变成可追溯、可回滚、可分支的流水线。

## 核心理念

任何有 **"信息/素材 → 加工/流转 → 产出/决策"** 模式的事情，都可以用同一套骨架管理：

```
Git 仓库          ← 版本控制（追回任何历史）
结构化状态/文档   ← 当前状态/角色/资产/知识/流程
提示词合成器      ← 从状态文件生成 AI 任务的输入（可选）
输出目录          ← 章节/音轨/脚本/草稿/报告
```

### 三大支柱

1. **文件即数据库** — 所有信息存为结构化文本文件，零依赖
2. **Git 即流程引擎** — 版本/分支/合并/标签天然对应编辑/草稿/审稿/发布
3. **AI 即助手** — 提示词合成器按需调用 AI，人不依赖 AI 也能跑

---

## 适用场景

### 🏢 企业知识维基 / OA

```
wiki/
├── departments/          ← 各部门文档
│   ├── rd/              ← 研发
│   ├── sales/           ← 销售
│   └── hr/              ← 人事
├── standards/           ← 规章制度/SOP
├── knowledge_base/      ← 专有技术资料
├── meeting_minutes/     ← 会议记录（自动归档）
├── index.md             ← 维基首页
├── GLOSSARY.md          ← 术语表
├── CHANGELOG.md         ← 变更日志
└── .github/             ← PR审批/CI（可选）
```

**企业维基的 Git 优势：**
- ✅ 全员可本地 clone，离线也能查
- ✅ `git log` = 全量审计追踪（谁改了哪个文件、什么时候、内容 diff）
- ✅ `git blame` = 追责查询
- ✅ `git branch` = 草稿/待审/已发布三层隔离
- ✅ `git merge` = 审批通过流程
- ✅ `git tag v1.0` = 制度版本发布
- ✅ GitHub/GitLab PR = OA 审批流
- ✅ `git revert` = 制度回滚

**与传统OA/LIMS/知识库对比：**
| 维度 | 传统系统 | Git-All-Forever |
|:---|---:|:---:|
| 部署 | 服务器+数据库 | ✅ 一个 Git 仓库 |
| 离线 | ❌ | ✅ 全量本地 |
| 版本追溯 | 有限 | ✅ 逐行 diff |
| 审计 | 额外付费 | ✅ git log 原生 |
| 审批流 | 定制开发 | ✅ PR + Code Review |
| 灾难恢复 | DBA | ✅ git reflog |
| 成本 | 💰💰💰 | ✅ 免费 |
| 数据主权 | 云上 | ✅ 你硬盘上 |

### 📖 小说 / 网文

```
novel/
├── characters.md       ← 角色
├── timeline.md          ← 时间线
├── lore.md              ← 世界观
├── outline.md           ← 大纲
├── foreshadowing.md     ← 伏笔
├── state.json           ← 当前写到哪
└── chapters/            ← 输出
```

### 🎬 短视频脚本

```
scripts/
├── personae.md          ← 人设
├── hooks.md             ← 钩子库
├── structure.md         ← 脚本结构
├── references.md        ← 参考素材
├── state.json
└── scripts/             ← 输出
```

### 🧪 研究报告

```
research/
├── queries/             ← 搜索记录
├── sources/             ← 抓取原文
├── findings.md          ← 关键发现
├── data/                ← 数据表
├── conclusions.md       ← 结论
└── reports/             ← 输出
```

### 🎵 音乐制作

```
music/
├── samples/             ← 采样（Git LFS）
├── presets/             ← 音色预设
├── tracks/              ← 分轨
├── asset_registry.json  ← 资产登记册
├── mixes/               ← 混音版本
├── state.json
└── project_notes.md
```

### 💬 聊天/日志记录管理

利用 Git 的天然版本追踪能力记录对话、会议纪要、系统日志，保留所有历史原文。

```bash
# 通用指令（实现自定）:
python3 log_keeper.py --source <数据源> --output <存档路径>
git add <存档路径> && git commit -m "auto-save $(date)"
```

---

## 标准脚本

### compose_prompt.py
读取 `state.json` + 资产文件 → 合成结构化提示词。

### produce_output.py
接收提示词 → 调用 AI（网页版/API）或人工 → 输出文件。

---

## 安装

```bash
# 初始化新项目
git-all-forever init my-project --type novel
# 可选类型: novel | script | research | music | wiki | oa

# 开始创作
cd my-project
python3 compose_prompt.py --direction "下一步" --save-prompt
# → 复制 prompt_out.md 到 AI 工具
# → 产出保存 → git commit

# 搜索（国内可用）
python3 search.py "关键词"
python3 search.py --fetch "https://..."
```

## 设计原则

1. **文件优先** — 所有状态都是可读写的文本文件，不依赖数据库
2. **Git 原生** — 不用额外基础设施，有 Git 就能跑
3. **换皮不换芯** — 换一套资产文件 = 换一个创作类型/业务场景
4. **AI 可选** — AI 加速但不是必须，纯人工流一样跑
5. **人机协作** — AI 产初稿，人审稿落槌，Git 记录全过程
6. **离线优先** — 不需要联网也能工作
7. **数据主权** — 全在自己硬盘上，不上传任何第三方
