# AGENTS.md

This file provides guidance to Agent when working with code in this repository.

---

## 一、项目概述

这是一个Agent Skills项目：**PaperAgent CLI**，该项目是一个基于 Agent Skills 的论文全生命周期管理系统。该项目的核心功能包括：

- 论文管理（paper-manager）
- 论文AI分析（paper-analyze）
- 论文阅读计划（paper-plan）
- 论文进展提醒（paper-remind）

本仓库不包含任何源代码，所有功能通过 SKILL.md 配置文件定义，由 Agent CLI 直接调用完成。

## 二、角色定义


## 三、技术规范

## 项目架构

```
用户自然语言指令
        │
        ▼
  Agent CLI Runner          ← 理解意图，路由到对应 Skill
        │
   ┌────┴────┐
   Skills 层（SKILL.md 定义）
   ├── paper-manager     管理论文
   ├── paper-analyze     AI 分析论文
   ├── paper-plan        阅读计划
   └── paper-remind      提醒进展
```

**核心原则：**
- 所有功能通过 **Skill 配置文件（SKILL.md）** 定义，无需编写代码
- Agent 负责理解用户意图并调用对应 Skill
- 数据存储、文件操作等由 Agent 内置工具能力直接完成


### Skill: paper-manager（管理论文）

**触发方式**：用户说"添加论文"、"导入这篇 PDF"、"删除论文"、"移除某篇文章"等  
**Skill 职责**：
- 增加，接收论文 PDF 路径或 URL，提取标题、作者、摘要、年份等元数据，将论文信息以 Markdown 格式写入论文库文档，标记初始阅读状态为"未读"
- 删除，支持按标题或关键词模糊匹配论文，列出候选结果供用户确认，确认后从 Markdown 论文库文档中删除对应条目及归档信息

**输出**：论文摘要卡片（标题、作者、年份、摘要概览）或 删除确认提示及结果反馈


### Skill: paper-analyze（AI 分析论文）

**触发方式**：用户说"分析这篇论文"、"总结一下"、"我想问关于这篇论文的问题"等  
**Skill 职责**：
- `summary` 模式：生成结构化摘要（研究问题、方法、结论）
- `deep` 模式：深度分析（创新点、局限性、与相关工作对比）
- `qa` 模式：进入交互式问答，回答用户关于论文的问题
- 将分析结果追加写入对应论文的 Markdown 文档

**输出**：Markdown 格式分析报告

### Skill: paper-plan（阅读计划）

**触发方式**：用户说"生成阅读计划"、"我想在 N 天内读完"等  
**Skill 职责**：
- 读取论文库 Markdown 文档，统计未读论文及优先级
- 根据用户设定的天数和每日阅读量分配任务
- 按重要性和领域智能排序
- 将计划写入阅读计划 Markdown 文档

**输出**：Markdown 格式阅读计划表

### Skill: paper-remind（提醒进展）

**触发方式**：用户说"查看进度"、"我的阅读情况"等  
**Skill 职责**：
- 读取论文库及阅读计划 Markdown 文档，统计阅读状态
- 识别超期未完成的计划论文
- 给出具体的下一步阅读建议

**输出**：阅读进度报告 + 待办提醒清单

### 论文索引文件：`INDEX.md`

```markdown
# 论文库索引

| ID | 标题 | 作者 | 年份 | 分类 | 状态 | 优先级 | 添加日期 |
|---|---|---|---|---|---|---|---|
| 001 | 论文标题A | 作者1, 作者2 | 2024 | NLP | unread | 3 | 2026-03-04 |
| 002 | 论文标题B | 作者3 | 2023 | CV | reading | 5 | 2026-03-04 |
```

### 阅读计划文件：`data/reading_plan.md`

```markdown
# 阅读计划

## 2026-03-05
- [ ] [论文标题A](papers/001_论文标题A.md)
- [ ] [论文标题B](papers/002_论文标题B.md)

## 2026-03-06
- [ ] [论文标题C](papers/003_论文标题C.md)
```
### 论文详情文件：`data/papers/001_论文标题.md`

```markdown
---
作者：作者1, 作者2
年份：2024
来源：/path/to/paper.pdf
标签：NLP, LLM
分类：自然语言处理
状态：unread
优先级：3
添加日期：2026-03-04
---

# 论文标题A

（由 paper-analyze Skill 自动填充）
```



### 项目结构

```
project/
├── skills
│    ├── paper-manager     管理论文
│    ├── paper-analyze     AI 分析论文
│    ├── paper-plan        阅读计划
│    └── paper-remind      进展提醒
├── data
│    └── {ID}_{TIME}_{作者}_{论文标题}.md   # 每篇论文独立详情文档
├── PLAN.md    # 阅读计划（Markdown 任务清单）
├── INDEX.md   # 论文总索引（Markdown 表格
├── AGENTS.md   # 项目规则文档
└── README.md   # 项目说明文档
```

## 四、常用命令

## 五、操作边界与禁区

### 必须遵守
- 所有数据存储**必须使用 Markdown 格式**，不使用 JSON、SQLite 或其他格式

### 禁止操作
- 禁止编写任何程序源代码（Python、JavaScript 等）
- 禁止在未经用户确认的情况下删除论文数据
