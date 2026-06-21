# Quick Start — 快速上手

## 初始化一个小说项目

```bash
mkdir my-novel && cd my-novel
git init
cp -r /path/to/daxia-gaf-skill/docs/examples/novel_state.json ./state.json
mkdir -p chapters characters outline

# 第一轮创作
echo "# 第一章" > chapters/01.md
git add . && git commit -m "init: 小说项目初始化，第一章草稿"

# 修改大纲
vim outline/structure.md
git add . && git commit -m "update: 调整章节结构"
```

## 初始化一个企业维基

```bash
mkdir company-wiki && cd company-wiki
git init
cp -r /path/to/daxia-gaf-skill/docs/examples/wiki_state.json ./state.json
mkdir -p departments/rd departments/sales departments/hr standards

# 初始提交
git add . && git commit -m "init: 企业维基建库"

# 发布版本
git tag v1.0
```

## 初始化一个聊天存档

```bash
mkdir chat-archive && cd chat-archive
git init

# 存档脚本（示例）
cat > archive.sh << 'EOF'
#!/bin/bash
python3 log_keeper.py --source "$1" --output ./logs/
git add ./logs/
git commit -m "auto-save $(date '+%Y-%m-%d %H:%M')"
EOF
chmod +x archive.sh
```

## 提示词合成器 (compose_prompt.py)

```python
#!/usr/bin/env python3
"""compose_prompt.py — 从 state.json 生成提示词"""
import json

with open('state.json') as f:
    state = json.load(f)

prompt = f"""
项目类型：{state.get('type', '通用')}
当前状态：{state.get('status', '写作中')}
当前章节：{state.get('current_chapter', 1)}

请根据以上状态，创作下一章内容。
"""

with open('prompt_out.md', 'w') as f:
    f.write(prompt)

print(f"✅ 提示词已生成 → prompt_out.md")
```
