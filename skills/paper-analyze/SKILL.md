# Skill: paper-analyze

## 基本信息

- **名称**: paper-analyze
- **描述**: AI 分析论文，生成摘要、深度分析或问答
- **触发方式**: 用户说"分析这篇论文"、"总结一下"、"我想问关于这篇论文的问题"等

## 参数定义

```json
{
  "mode": {
    "type": "string",
    "enum": ["summary", "deep", "qa"],
    "description": "分析模式"
  },
  "paper_id": {
    "type": "string",
    "description": "论文ID或标题关键词"
  },
  "question": {
    "type": "string",
    "description": "QA模式下的用户问题"
  }
}
```

## 执行流程

### summary - 结构化摘要

1. **定位论文**: 根据ID或关键词找到论文文件
2. **读取内容**: 读取论文PDF或现有Markdown文件
3. **生成摘要**:
   - 研究问题 (Research Question)
   - 方法 (Methodology)
   - 主要贡献 (Key Contributions)
   - 实验结果 (Experimental Results)
   - 结论 (Conclusion)
4. **追加到论文文件**: 在论文Markdown文件中添加分析章节
5. **输出结果**: 显示结构化摘要

### deep - 深度分析

1. **定位论文**: 根据ID或关键词找到论文文件
2. **深度分析维度**:
   - 创新点 (Novelty)
   - 技术细节 (Technical Details)
   - 局限性 (Limitations)
   - 与相关工作对比 (Comparison with Related Work)
   - 潜在影响 (Potential Impact)
   - 未来方向 (Future Directions)
3. **追加到论文文件**: 在论文Markdown文件中添加深度分析章节
4. **输出结果**: 显示深度分析报告

### qa - 交互式问答

1. **定位论文**: 根据ID或关键词找到论文文件
2. **进入对话模式**: 持续接收用户问题
3. **基于论文内容回答**: 引用论文具体内容
4. **输出结果**: 回答用户问题

## 输出格式

### 结构化摘要

```markdown
## 论文分析: Attention Is All You Need

### 研究问题
如何摆脱对RNN和CNN的依赖，实现更高效的序列建模？

### 方法
提出Transformer架构，完全基于自注意力机制:
- Multi-Head Self-Attention
- Positional Encoding
- Feed-Forward Networks

### 主要贡献
1. 首次证明注意力机制 alone 可以达到SOTA
2. 提出可并行化的架构，训练速度大幅提升
3. 引入多头注意力机制捕获不同子空间信息

### 实验结果
- WMT 2014英德翻译: BLEU 28.4 (SOTA)
- WMT 2014英法翻译: BLEU 41.8 (SOTA)
- 训练时间: 12小时 on 8 P100 GPUs

### 结论
Transformer架构在质量和效率上都优于基于RNN/CNN的模型，为后续大语言模型奠定基础。
```

### 深度分析

```markdown
## 深度分析: Attention Is All You Need

### 创新点
1. **完全基于注意力**: 摒弃递归和卷积，开创性思路
2. **多头机制**: 允许模型关注不同表示子空间
3. **位置编码**: 巧妙引入序列顺序信息

### 技术细节
- 注意力计算复杂度: O(n²·d)
- 残差连接 + Layer Normalization
- 学习率预热策略

### 局限性
1. 长序列内存消耗大 (O(n²))
2. 缺乏显式的位置感知能力
3. 对超参数敏感

### 与相关工作对比
| 模型 | BLEU | 训练速度 |
|---|---|---|
| GNMT | 24.6 | 慢 |
| ConvS2S | 25.2 | 中等 |
| **Transformer** | **28.4** | **快** |

### 潜在影响
- 奠定BERT、GPT等预训练模型基础
- 推动NLP进入大模型时代

### 未来方向
1. 降低长序列复杂度
2. 改进位置编码机制
3. 多模态扩展
```

## 数据持久化

分析结果追加写入对应论文的Markdown文件:

```markdown
---
作者：作者1, 作者2
年份：2024
...
---

# 论文标题

## 摘要
（原始摘要）

## AI分析

### 结构化摘要
（summary模式输出）

### 深度分析
（deep模式输出）

### 问答记录
**Q**: 这个方法的核心思想是什么？
**A**: ...
```
