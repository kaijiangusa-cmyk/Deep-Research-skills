---
name: research-add-items
user-invocable: true
description: 向现有调研outline补充items（调研对象）。
allowed-tools: Bash, Read, Write, Glob, WebSearch, Task, AskUserQuestion
---

> **⚙️ Hermes 适配说明**（本 skill 源自 Claude Code，工具名需按下表映射）
>
> | 原文工具 | Hermes 对应 | 说明 |
> |---|---|---|
> | `Task`（启动独立 agent） | `delegate_task` | 并行子代理调研 |
> | `WebSearch` | `web_search` | 联网搜索 |
> | `AskUserQuestion` | `clarify` | 向用户提问确认 |
> | `Read` / `Write` / `Glob` | `read_file` / `write_file` / `search_files` | 文件读写 |
> | `Bash` | `terminal` | 命令行 |
>
> 斜杠命令（如 `/research <topic>`）：在 Hermes 中直接描述意图即可触发本 skill。
>

# Research Add Items - 补充调研对象

## 触发方式
`/research-add-items`

## 执行流程

### Step 1: 自动定位Outline
在当前工作目录查找 `*/outline.yaml` 文件，自动读取。

### Step 2: 并行获取补充来源
同时进行：
- **A. 询问用户**：需要补充哪些items？有具体名称吗？
- **B. 询问是否需要Web Search**：是否启动agent搜索更多items？

### Step 3: 合并更新
- 将新items追加到outline.yaml
- 展示给用户确认
- 避免重复
- 保存更新后的outline

## 输出
更新后的 `{topic}/outline.yaml` 文件（原地修改）
