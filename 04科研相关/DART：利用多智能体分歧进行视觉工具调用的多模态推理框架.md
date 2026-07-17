

  

## 1. 研究背景与动机

  

### 1.1 VLM 的能力与局限

  

- VLM 具备强大的视觉语言推理能力

- 但在以下任务中仍存在不足：

  

  - Grounding（目标定位）

  - OCR（文字识别）

  - Spatial Reasoning（空间推理）

  - 细粒度视觉理解

  

核心问题：

  

> VLM 如何发现自身不足，并主动获取外部视觉信息？

  

---

  

### 1.2 现有方法的问题

  

#### Multi-Agent Debate（多智能体辩论）

  

##### LLM 中的成功经验

  

在 LLM 中，Multi-Agent Debate 已被证明能够提升复杂推理能力。

  

基本思想：

  

1. 多个 Agent 独立生成推理过程

2. 不同 Agent 提供不同观点

3. 通过讨论发现逻辑错误

4. 综合多个观点得到最终答案

  

##### VLM 中的迁移问题

  

然而，将 Multi-Agent Debate 从 LLM 迁移到 VLM 存在新的挑战。

  

LLM 的推理主要依赖语言信息，因此多个 Agent 产生不同观点时，可以通过语言层面的讨论不断修正。

  

但是 VLM 的错误不仅来自推理过程，还可能来自视觉感知：

  

- 目标识别错误

- OCR 错误

- 空间关系理解错误

- 属性判断错误

  

由于多个 Agent 共享同一视觉输入：

  

- 如果视觉信息本身错误

- 单纯语言讨论无法产生新的视觉证据

  

因此：

  

> Multi-Agent Debate 可以发现分歧，但无法解决视觉层面的不确定性。

  

---

  

#### Tool Calling（工具调用）

  

另一类增强 VLM 的方法是调用外部视觉工具：

  

例如：

  

- OCR

- Grounding

- Detector

- Spatial Reasoning

  

但是存在问题：

  

- 工具选择依赖任务描述

- 不知道什么时候需要调用工具

- 不知道当前缺失哪一种视觉能力

  

因此：

  

> 传统工具调用缺少根据模型自身不确定性主动选择工具的机制。

  

## 2. DART 核心思想

  

关键洞察：

  

> DART 的关键洞察在于重新理解 Multi-Agent Debate 中的 disagreement（分歧）：分歧不应该被简单视为需要消除的错误，而应该被视为暴露模型视觉能力不足的重要信号，并利用该信号主动调用外部视觉专家。

  

整体流程：

  

```mermaid

flowchart TD

  

Q[Image + Question]

  

Q --> A1[Agent 1<br/>Answer + Reasoning]

Q --> A2[Agent 2<br/>Answer + Reasoning]

Q --> A3[Agent 3<br/>Answer + Reasoning]

  

A1 --> D[Disagreement<br/>分析智能体分歧]

A2 --> D

A3 --> D

  

D --> R[Recruiter Agent<br/>定位分歧来源]

  

R --> T[Expert Tools<br/>OCR / Grounding / Detector / Spatial]

  

T --> E[External Visual Evidence<br/>获得外部视觉证据]

  

E --> S[Agreement Score<br/>评价Agent可靠性]

  

S --> C[Discussion<br/>基于证据重新推理]

  

C --> F[Aggregator<br/>最终答案]

```

  

## 3.DART 的核心构建

  

DART 将 Multi-Agent Debate 与 Tool Use 结合，并引入一个关键中间过程：

  

> 利用 disagreement（分歧）作为视觉工具调用的触发信号。

  

整体解决流程：

  

---

  

### 3.1 Multiple Agents：产生多样化视觉判断

  

多个不同 Agent 对同一视觉问题进行独立推理。

  

每个 Agent 输出：

  

- Answer（答案）

- Reasoning（推理过程）

- Confidence（置信度）

  

目的：

  

不是简单通过投票选择答案，而是利用不同 Agent 的推理差异，暴露潜在的视觉理解不足。

  

---

  

### 3.2 Recruiter Agent：分析分歧来源

  

当多个 Agent 产生不同答案时，Recruiter Agent 负责分析：

  

> 当前分歧来自哪一种视觉能力不足？

  

根据不同类型的 disagreement，选择对应的专家工具。

  

| 分歧类型         | 对应工具  |
| ---------------- | --------- |
| 文字内容不同    | OCR       |
| 目标是否存在不同 | Grounding |
| 目标数量不同     | Detector  |
| 空间关系不同     | Spatial   |
| 物体属性不同     | Attribute |

  

Recruiter 的作用：

  

将：

  

> Agent 之间的答案冲突

  

转化为：

  

> 对具体视觉能力缺陷的诊断。

  

---

  

### 3.3 Expert Tools：提供缺失视觉证据

  

根据 Recruiter 判断的分歧类型，调用对应视觉专家工具。

  

工具输出：

  

为 Agent 提供额外的视觉信息。

  

例如：

  

- OCR 提供图像中的真实文本

- Grounding 提供目标位置

- Detector 提供目标类别与数量

- Attribute 提供物体属性信息

  

这些外部证据用于辅助后续推理。

  

---

  

### 3.4 Agreement Score：利用专家信息重新评价 Agent

  

获得专家工具结果后，DART 需要进一步判断：

  

> 哪个 Agent 的答案更加可信？

  

因此，DART 引入 **Tool-based Agreement Score（基于工具的一致性评分）**。

  

对于每个 Agent 的答案与推理过程：

  

$$

(a_i,r_i)

$$

  

以及专家工具输出：

  

$$

E_j

$$

  

使用 Agreement Scorer LLM 判断 Agent 输出与专家工具结果之间的一致程度：

  

$$

s_{ij}\in[0,1]

$$

  

其中：

  

- $s_{ij}$：第 i 个 Agent 与第 j 个专家工具输出之间的一致性评分

- 数值越高，表示 Agent 判断与专家工具提供的视觉证据越一致

  

最终通过多个工具结果求平均：

  

$$

S_i=\frac{1}{|E|}\sum_{E_j\in E}s_{ij}

$$

  

其中：

  

- $S_i$：第 i 个 Agent 的最终 Agreement Score

- $E$：调用的专家工具集合

- $|E|$：专家工具的数量

- $s_{ij}$：Agent i 与专家工具 j 输出之间的一致性评分

  

得到每个 Agent 的 Agreement Score，并用于后续 Discussion 阶段的可信度判断。

  

相比 Agent 自己报告的 Confidence：

  

- **Confidence**：模型自身认为答案是否正确

- **Agreement Score**：外部专家证据是否支持该判断

  

因此，DART 将推理过程从：

  

> 模型主观判断

  

转变为：

  

> 引入外部视觉证据的可信度评价。

  

---

  

### 3.5 Discussion & Aggregation：基于证据修正答案

  

在获得专家信息和 Agreement Score 后，Agent 重新进行推理。

  

输入：

  

- 其他 Agent 的观点

- 专家工具结果

- Agreement Score

  

目标：

  

根据新的视觉证据修正原始判断。

  

最终，Aggregator 综合所有 Agent 输出，生成最终答案。

  

## 4. 实验分析

  

### 4.1 Baseline（基线方法）


| 数据集 | 类型 | 测试重点 |
| --- | --- | --- |
| A-OKVQA | 视觉常识问答 | 常识推理与图像理解 |
| MMMU | 多学科多模态推理 | 复杂知识与专业推理 |
| NaturalBench | 自然场景理解 | 视觉关系与细粒度推理 |
| M3D | 医学多模态任务 | 专业领域工具增强能力 |

  

- Single Agent

- Multi-Agent Debate

- Tool Calling

  

验证：

  

- 多 Agent 是否有效

- 工具是否有效

- disagreement 驱动工具选择是否有效

  

---

  

### 4.2 Main Results（主要结果）

  

DART 优于：

  

- 单 Agent

- 普通工具调用

- Multi-Agent Debate

  

核心原因：

  

引入：

  

```text

Disagreement

  

↓

  

Expert Evidence

  

↓

  

Reasoning Refinement

```

  

---

  

### 4.3 Ablation（消融实验）

  

验证：

  

- Multi-Agent

- Expert Tools

- Agreement Score

  

三个模块的重要性。

  

---

  

## 5 总结与疑问

  

### 工具增强推理

  

这篇文章所属的范畴是工具增强推理，这个领域的主要工作是分解一个视觉任务，尤其是要将专业化任务和泛化任务分离开来。在这个框架下专业化任务会交由专家模型处理，其余的任务会交给 vlm，然后在由一个大模型做统筹。而这篇文章给了改善智能体辩论和工具调用的新思路。

  

### 有效性疑问

  

| 方法 | A-OKVQA Accuracy (%) | 工具配置 |
| --- | --- | --- |
| DART | 68.9 | VLM-based tools + Specialized model tools |
| DART (VLM as all tools) | 66.0 | 使用单个 VLM 替代所有专家工具 |
| DART (no VLM-based tools) | 66.7 | 去除 VLM 类工具，仅保留专用视觉工具 |
| DART (no specialized model tools) | 65.6 | 去除专用视觉工具，仅保留 VLM 类工具 |
  

其中第二项用 vlm 代替专家工具正确率仅相差 2.9%但是附录中指出 A-OKVQA 中采用 1135 个样本，所以正确的个数只多了 32 个样本，算得上有效吗。