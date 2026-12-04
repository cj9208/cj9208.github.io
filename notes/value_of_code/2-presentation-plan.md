# Presentation Plan — The Value of Good Code

Rethinking Software Engineering in the AI Era

**核心论点：**

> Good code reduces the cost of change. Good architecture creates leverage. And AI amplifies both.

## 整体结构

| Part | 主题 | 内容 |
| --- | --- | --- |
| **Part 1 — The Case: 16K vs 2K** | **What makes code valuable?** | 用真实重构案例引出问题，让听众先观察、判断，再理解价值。 |
| **Part 2 — The Philosophy: Rethinking Code** | **Complexity ≠ Value** | 重新定义什么是 Good Code，提出认知可理解性和可验证性。 |
| **Part 3 — The Future: Engineering in the AI Era** | **AI amplifies engineering quality.** | 讨论 AI 如何放大架构质量，以及团队应该如何改变工程实践。 |

## 演讲策略

### 希望听众记住什么

这场分享应当让听众带走三个核心观点：

1. **16K vs 2K。** 这是事实证据，也是整场分享的入口。
2. **Complexity ≠ Value + Cognitive Tractability。** 这是要传达的工程理念；Cognitive Tractability 让分享不只是传统的 Clean Code 讨论，而是触及 AI 时代人和系统的关系。
3. **Good Architecture Creates Leverage。** 这是从个人重构上升到商业价值和团队生产力的桥梁。

### 内容边界

不要试图在 12 页里把之前讨论过的所有东西都讲完。

Requirements 质量、Business 和 IT 的责任划分、架构图的边界、Agent 工作流等，都可以作为后续团队分享的独立主题。这次只需要在合适的地方轻轻触及。

**这场分享最重要的不是证明你写出了更好的代码，而是让听众重新思考：我们究竟应该优化什么，才能让软件系统在未来持续创造价值。**

## 演讲页总览

| 页数 | 标题                                          | 主要目的            |
| -- | ------------------------------------------- | --------------- |
| 1  | 16K vs 2K                                   | 引起好奇，提出价值问题     |
| 2  | Before & After                              | 展示重构前后差异        |
| 3  | What Actually Changed?                      | 解释如何消除复杂度       |
| 4  | The Business Value                          | 展示经济价值          |
| 5  | What Do We Actually Want from Code?         | 从案例转向理念         |
| 6  | Complexity ≠ Value                          | 核心理念一           |
| 7  | Cognitive Tractability                      | 核心理念二           |
| 8  | What Makes Good Code?                       | 建立评价框架          |
| 9  | AI Makes Code Cheaper                       | 引入 AI 时代的新问题    |
| 10 | AI Amplifies Engineering Quality            | 解释架构如何影响 AI 生产力 |
| 11 | From Individual Practice to Team Capability | 落到团队标准          |
| 12 | Good Code Compounds                         | 总结              |

建议时长：20–25 分钟。部分内容可根据实际听众背景合并。

## 逐页内容

### Part 1 — The Case

*从实际结果引入，让数据和案例自己说话。*

#### Slide 1. 16K vs 2K

**Opening**

| Codebase | Lines of code |
| --- | --- |
| Codebase A | **16,000** |
| Codebase B | **2,000** |

**Which one is better?**

**Which one creates more value?**

**展示原则：**

- 不提前告诉大家功能相同。
- 不提前告诉大家哪个是重构后的版本。
- 不解释为什么 2K 更好。
- 让听众先产生自己的判断。

这页只需要两个数字和两个问题。

#### Slide 2. Before & After

揭示两个版本的实际情况：

- 两者实现相同的业务功能。
- 16K 是原系统。
- 2K 是重构后的系统。

展示几个关键区别：

| 维度   | Before   | After  |
| ---- | -------- | ------ |
| 代码组织 | 高度耦合     | 模块化    |
| 逻辑职责 | 混杂       | 清晰独立   |
| 修改影响 | 容易波及其他模块 | 影响范围可控 |
| 测试   | 整体验证负担大  | 模块独立验证 |
| 理解成本 | 需要大量上下文  | 局部理解   |
| 扩展能力 | 修改成本高    | 更容易演进  |

建议放一张 Before / After 架构图，直观展示模块关系，而不是展示大量代码。

#### Slide 3. What Actually Changed?

这一页回答：为什么可以从 16K 变成 2K？

展示重构过程中真正发生的变化：

- 拆分成五六个主要模块、20 多个文件。
- 模块通常只有 300–500 行。
- 明确输入、输出和职责。
- 确定性逻辑与 LLM 逻辑分离。
- 使用 Config-driven 设计。
- 大量业务逻辑从 Prompt 中移出。
- 每个模块可以独立验证。

重构过程：

`Understand → Identify → Isolate → Verify → Document`

重点不是介绍技术细节，而是证明：代码减少是消除不必要复杂度的结果，而不是牺牲功能的结果。

#### Slide 4. The Business Value

这里加入之前的经济价值估算。

| 指标        | Before  | After        |
| --------- | ------- | ------------ |
| 代码规模      | 16K     | 2K           |
| 单次迭代      | 2–5 人日  | 1–2 小时       |
| 模块理解      | 大量全局上下文 | 通常约一小时理解一个模块 |
| Prompt 逻辑 | 原有规模    | 减少 70% 以上    |
| 输出变量      | 原有规模    | 减少约 2/3      |
| Token 消耗  | 原有规模    | 预计减少约 50%    |

再展示三类价值：

- Development cost：开发成本下降。
- Operational cost：运维、排查和咨询成本下降。
- Future flexibility：未来每次变化的成本下降。

可以展示之前讨论的三年 Value Opportunity 情景估算，但必须明确区分实际观察、假设和产能释放价值。

**这一部分的落点：**

> Good code is not just cheaper to write. It makes every subsequent action cheaper, faster, and more predictable.

最后引出问题：

**But what exactly makes code good?**

### Part 2 — The Philosophy

*这是整场分享的思想核心。*

#### Slide 5. What Do We Actually Want from Code?

先提出一个问题：

**Is code the goal, or is it a means to an end?**

然后给出你的答案：

> Code is not the goal. Solving problems and delivering value is the goal.

代码是手段，不是目的。

这句话是整个 Part 2 的逻辑起点。

#### Slide 6. Complexity ≠ Value

**Core principle 1 — Complexity ≠ Value**

区分两种复杂度：

| 类型                    | 含义           | 应对方式      |
| --------------------- | ------------ | --------- |
| Essential Complexity  | 业务问题本身固有的复杂度 | 理解、管理     |
| Accidental Complexity | 人为引入的不必要复杂度  | 消除、隔离、自动化 |

举例：

- 为什么一个小需求需要修改大量模块？
- 为什么每次都要重新理解整个系统？
- 为什么 AI 每次都需要大量上下文？
- 为什么一个模块不能独立测试？
- 为什么相同的问题需要不断重复解决？

你的核心观点：

> The goal of good engineering is not to manage unnecessary complexity better, but to eliminate it.

#### Slide 7. Cognitive Tractability

**Core principle 2 — A system must remain cognitively tractable.**

这是我们刚刚讨论出来、我认为非常值得加入的新观点。

系统应该保持在负责它的人能够理解、验证和控制的范围内。

这里展示三个层次：

| 层次 | 含义 |
| --- | --- |
| **Understand** | 我理解它为什么这样工作。 |
| **Verify** | 即使不完全理解，也能独立验证它是否符合预期。 |
| **Control** | 我能判断影响、发现问题、决定是否接受，并在必要时修正。 |

特别强调：

- 不要求每个人理解每一行代码。
- 不要求所有技术细节都在个人认知范围内。
- 但系统必须存在可靠的理解或验证路径。

这里可以引入我们讨论的原则：

> Never accept what you cannot understand or verify.

这一页会让听众理解，为什么模块化、明确 Contract、独立测试不只是技术规范，而是为了保持系统的可理解性和可控性。

#### Slide 8. What Makes Good Code?

把前面两页整合，形成你的 Good Code 定义。

我建议采用三个维度：

**The Value of Good Code**

| 维度 | 问题 | 含义 |
| --- | --- | --- |
| **1. Functional Value** | Does it solve the intended problem? | 真正解决业务问题。 |
| **2. Economic Value** | What does it cost to build, change and operate? | 降低全生命周期成本。 |
| **3. Cognitive Tractability** | Can humans understand, verify and control it? | 保持系统可理解、可验证、可控制。 |

这一页相当于给出你的工程质量评价框架。

### Part 3 — Engineering in the AI Era

*把前面的工程理念放到 AI 时代，解释为什么它们变得更加重要。*

#### Slide 9. AI Makes Code Cheaper. What Becomes Valuable?

这是一个很好的转折页。

AI 已经大幅降低代码生成成本。

但代码生成便宜，不意味着：

- 理解系统便宜。
- 验证正确性便宜。
- 维护系统便宜。
- 解决错误需求的代价便宜。

这里引入：

**Cognitive Debt / Cognitive Surrender / Cognitive Bypass**

尤其是 Cognitive Bypass：

直接跳过问题理解和系统分析，从需求跳到 AI 生成的交付物。

你的观点：

> AI should amplify human engineering capabilities, not replace human understanding.

#### Slide 10. AI Amplifies Engineering Quality

**AI engineering**

展示影响 AI 实际生产力的四个因素：

- **Model Capability**
- **Context Quality**
- **Architecture**
- **Verification**

→ **Effective AI Productivity**

这是一个启发式框架，不是严格的数学公式。

结合你的实际观察：

你使用能力相对有限的模型，却在某些工程任务上取得了比部分使用更强模型的 IT 同事更高的效率。

原因可能在于：

- 你的系统上下文更清晰。
- AI 不需要理解整个系统。
- 模块边界清楚。
- 任务范围明确。
- 有独立验证手段。

核心表达：

> Don't just give AI a better model. Give AI a better system to work with.

#### Slide 11. From Individual Practice to Team Capability

最后回到团队。

你想推动的不只是一次重构，而是让工程质量成为团队共同能力。

可以把实践转化成五项 Engineering Standards：

| 原则                     | 实际要求       |
| ---------------------- | ---------- |
| Clear Responsibilities | 职责清晰       |
| Explicit Contracts     | 输入输出明确     |
| Controlled Complexity  | 控制不必要耦合    |
| Testable & Verifiable  | 可以独立验证     |
| Maintainable by Others | 其他人能够理解和维护 |

同时连接你正在推动的两个方向：

- 以这次重构为例，在整个 Team 分享工程质量标准。
- 推动 Team-level Agent 和 Use Case 共享，复用团队经验。

最终希望实现的是：个人经验转化为团队可复用的工程能力。

#### Slide 12. Closing — Good Code Compounds

- **Good Code Is a Business Capability.**
- **Good code reduces the cost of change.**
- **Good architecture creates leverage.**
- **AI amplifies both.**

The best engineering work doesn't just solve today's problems. It makes tomorrow's problems easier to solve.
