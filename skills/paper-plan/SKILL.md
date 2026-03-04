# Skill: paper-plan

## 基本信息

- **名称**: paper-plan
- **描述**: 生成阅读计划，根据用户时间和论文优先级智能分配
- **触发方式**: 用户说"生成阅读计划"、"我想在 N 天内读完"、"安排阅读任务"等

## 参数定义

```json
{
  "days": {
    "type": "integer",
    "description": "计划天数"
  },
  "daily_count": {
    "type": "integer",
    "description": "每天阅读论文数量",
    "default": 1
  },
  "filter_status": {
    "type": "string",
    "enum": ["unread", "reading", "all"],
    "default": "unread"
  },
  "category": {
    "type": "string",
    "description": "指定分类，可选"
  }
}
```

## 执行流程

1. **读取论文库**: 读取 `INDEX.md` 获取所有论文
2. **筛选论文**: 根据状态(unread/reading/all)和分类筛选
3. **智能排序**:
   - 优先级高(5)的优先
   - 同优先级按添加日期排序
   - 可考虑领域相关性聚类
4. **分配任务**: 按天数和每日阅读量分配
5. **生成计划**: 写入 `PLAN.md`
6. **输出预览**: 显示阅读计划概览

## 智能排序算法

```
排序分数 = 优先级 * 10 + 时间衰减因子

其中:
- 优先级: 1-5
- 时间衰减因子: 越早添加分数越高 (鼓励先读旧论文)
```

## 输出格式

### PLAN.md 结构

```markdown
# 阅读计划

生成时间: 2026-03-04
计划周期: 7天
每日目标: 2篇

## 统计信息

- 待读论文: 10篇
- 已完成: 0篇
- 完成率: 0%

## 每日计划

### Day 1 (2026-03-05)

- [ ] [Attention Is All You Need](data/papers/001_Vaswani_Attention_Is_All_You_Need.md) - 优先级: 5
- [ ] [BERT: Pre-training](data/papers/002_Devlin_BERT_Pre-training.md) - 优先级: 5

### Day 2 (2026-03-06)

- [ ] [GPT-3](data/papers/003_Brown_GPT-3.md) - 优先级: 4
- [ ] [ResNet](data/papers/004_He_ResNet.md) - 优先级: 4

...

### Day 7 (2026-03-11)

- [ ] [论文标题](data/papers/010_作者_标题.md) - 优先级: 2
- [ ] [论文标题](data/papers/011_作者_标题.md) - 优先级: 1
```

### 计划预览输出

```markdown
## 阅读计划已生成

| 属性 | 值 |
|---|---|
| 计划天数 | 7天 |
| 每日阅读 | 2篇 |
| 覆盖论文 | 10篇 |
| 优先级分布 | P5:4篇, P4:3篇, P3:2篇, P2:1篇 |

### 前3天预览

**Day 1** (2026-03-05)
- Attention Is All You Need [P5]
- BERT: Pre-training [P5]

**Day 2** (2026-03-06)
- GPT-3 [P4]
- ResNet [P4]

**Day 3** (2026-03-07)
- Vision Transformer [P4]
- 待安排 [P3]

计划已保存至 PLAN.md，开始阅读吧！
```

## 更新机制

- 重新生成计划时会覆盖原有计划
- 保留已完成标记（如果论文在旧计划中已标记完成）
- 支持增量添加新论文到计划

## 边界情况

- 论文数量不足: 提示用户添加更多论文或减少天数
- 论文数量过多: 建议延长计划天数或提高每日阅读量
- 无待读论文: 提示用户所有论文已读完
