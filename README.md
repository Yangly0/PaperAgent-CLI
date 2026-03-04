# PaperAgent CLI

基于 Agent Skills 的论文全生命周期管理系统。

## 功能特性

- **论文管理** (paper-manager): 添加、删除、查询论文
- **AI 分析** (paper-analyze): 生成摘要、深度分析、交互问答
- **阅读计划** (paper-plan): 智能生成阅读计划
- **进展提醒** (paper-remind): 查看进度、超期提醒、阅读建议

## 项目结构

```
project/
├── skills/
│   ├── paper-manager/     # 管理论文
│   ├── paper-analyze/     # AI 分析论文
│   ├── paper-plan/        # 阅读计划
│   └── paper-remind/      # 进展提醒
├── data/
│   └── papers/            # 论文详情文件
├── INDEX.md               # 论文总索引
├── PLAN.md                # 阅读计划
├── AGENTS.md              # 项目规则文档
└── README.md              # 项目说明文档
```

## 快速开始

### 添加论文

```
添加论文 /path/to/paper.pdf
导入这篇论文 https://arxiv.org/abs/1706.03762
```

### 分析论文

```
分析论文 Attention Is All You Need
总结一下这篇论文
深度分析论文 001
```

### 生成计划

```
生成7天阅读计划
我想在10天内读完所有论文
```

### 查看进度

```
查看我的阅读进度
今天读什么
超期任务提醒
```

## 数据格式

所有数据以 Markdown 格式存储，便于查看和版本控制。

### 论文索引 (INDEX.md)

| ID | 标题 | 作者 | 年份 | 分类 | 状态 | 优先级 | 添加日期 |
|---|---|---|---|---|---|---|---|

### 论文详情 (data/papers/)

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

# 论文标题

## 摘要
...

## AI分析
...
```

## 状态定义

- `unread`: 未开始阅读
- `reading`: 正在阅读
- `completed`: 已读完

## 优先级定义

- `5`: 最高优先级（必读经典）
- `4`: 高优先级（重要工作）
- `3`: 中等优先级（相关领域）
- `2`: 低优先级（参考阅读）
- `1`: 最低优先级（可选阅读）

## 技术架构

```
用户自然语言指令
        │
        ▼
  Agent CLI Runner
        │
   ┌────┴────┐
   Skills 层（SKILL.md 定义）
   ├── paper-manager
   ├── paper-analyze
   ├── paper-plan
   └── paper-remind
```

所有功能通过 Skill 配置文件定义，无需编写代码。

## 许可证

MIT
