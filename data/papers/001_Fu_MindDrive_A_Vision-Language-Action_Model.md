---
作者：Haoyu Fu, Diankun Zhang, Zongchuang Zhao, Jianfeng Cui, Hongwei Xie, Bing Wang, Guang Chen, Dingkang Liang, Xiang Bai
年份：2025
来源：https://arxiv.org/abs/2512.13636
标签：Autonomous Driving, VLA, Reinforcement Learning
分类：自动驾驶
状态：unread
优先级：3
添加日期：2026-03-04
---

# MindDrive: A Vision-Language-Action Model for Autonomous Driving via Online Reinforcement Learning

## 摘要

当前自动驾驶中的视觉-语言-动作(VLA)范式主要依赖模仿学习(IL)，这会导致分布偏移(distribution shift)和因果混淆(causal confusion)等问题。为了克服这些限制，本文提出MindDrive，通过在线强化学习实现试错学习，有效平衡最优决策、类人驾驶行为和高效探索。

## AI分析

### 结构化摘要

#### 研究问题
1. 模仿学习(IL)在自动驾驶VLA模型中存在**分布偏移**和**因果混淆**问题
2. 传统在线强化学习在**连续动作空间**中探索效率低下
3. 如何让VLA模型具备试错学习能力，而非仅仅模仿专家行为

#### 方法 (MindDrive)
MindDrive采用大语言模型(LLM)架构，核心设计包括：

1. **双LoRA专家系统**:
   - **Decision Expert (决策专家)**: 负责高层推理和决策
   - **Action Expert (动作专家)**: 将离散语言决策映射到连续轨迹

2. **离散语言动作空间**: 
   - 将连续动作空间转换为离散语言决策
   - 提高在线强化学习的探索效率

3. **在线强化学习训练**:
   - 支持试错学习，而非单纯模仿
   - 在闭环仿真环境中持续优化

#### 主要贡献
1. **首次验证**在线强化学习在自动驾驶VLA模型中的有效性
2. **创新架构**: 双LoRA专家设计解耦决策与动作生成
3. **离散化策略**: 通过语言化动作空间提升RL探索效率
4. **SOTA性能**: 在Bench2Drive基准上取得领先结果

#### 实验结果
| 指标 | 数值 |
|---|---|
| 基础模型 | Qwen-0.5B |
| Driving Score (DS) | 78.04 |
| Success Rate (SR) | 55.09% |
| 测试基准 | Bench2Drive |

#### 结论
MindDrive有效平衡了：
- 最优决策能力
- 类人驾驶行为
- 在线强化学习中的高效探索

### 深度分析

#### 创新点
1. **范式突破**: 首次将在线RL成功应用于VLA自动驾驶模型
2. **动作空间设计**: 离散语言决策替代连续动作，巧妙解决RL探索难题
3. **模块化架构**: 双LoRA设计实现决策与执行的解耦

#### 技术细节
- 基于Qwen-0.5B轻量级LLM
- Decision Expert处理视觉-语言输入，输出语言化决策
- Action Expert将语言决策转换为具体轨迹规划
- 在CARLA仿真环境中进行在线训练

#### 局限性
1. 仅在仿真环境验证，真实世界部署待验证
2. 依赖预定义的离散决策空间，泛化能力有限
3. 0.5B参数量的LLM推理能力受限

#### 与相关工作对比
| 方法 | 学习范式 | 动作空间 | 可试错 |
|---|---|---|---|
| 传统VLA | 模仿学习 | 连续 | 否 |
| 传统RL | 强化学习 | 连续 | 是(低效) |
| **MindDrive** | **在线RL** | **离散语言** | **是(高效)** |

#### 潜在影响
- 为VLA模型引入强化学习开辟新方向
- 语言化动作空间思路可推广到其他具身智能任务
- 推动端到端自动驾驶向闭环学习演进

#### 未来方向
1. 扩展到更大规模LLM提升推理能力
2. 真实车辆部署验证
3. 多模态感知融合增强
4. 安全约束下的强化学习探索
