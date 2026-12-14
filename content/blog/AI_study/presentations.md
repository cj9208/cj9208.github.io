---
title: "Presentations 分享记录"
date: 2026-08-23T09:16:26+08:00
lastmod: 2026-12-14T19:30:12+08:00
draft: false

description: "在外部 AI 社区做过的一些 presentation 的记录。"
summary: "在外部 AI 社区做过的一些 presentation 的记录。"

categories:
  - "AI Study"
tags:
  - "Presentation"

slug: "presentations"
---

这里记录我在外部 AI 社区做过的分享（presentation），包含每次分享的主题、时间、场合、内容大纲、slides/原文链接，以及相关的博客文章。

## 金融风险体检：产品、卖方、制度与你自己

* **时间**：2026-12-13
* **场合**：[EZ.Encoder Academy](https://www.ez-encoder.com/) 社区
* **内容大纲**：

1. 金融的时空视角：把散落的钱在空间上聚拢、在时间上挪到未来；加工发生在哪个维度，风险就从哪个维度冒出来
2. 四层视角：看懂玩法——产品本身怎么加工、卖你的人靠什么挣钱、写规则的那一方把风险留给了谁、你自己能查什么、能控什么（整体框架见[《从第一性原理出发：金融割韭菜的时空降维指南》](https://cj9208.github.io/blog/investment/first-principles-finance-guide/)）。
3. 产品层：
   * 钱在谁手里：钱进的是第三方托管专户，还是销售机构自己的资产负债表（只看钱的位置，不看牌照和承诺）
   * 凭证背后有没有东西：资产有没有第三方能核的物理对应；赚的是标的的分红与经营收益，还是后来人的投入（资金池见[《不清算的代价》](https://cj9208.github.io/blog/systems_and_governance/chinese_government/no-settlement-social-security/)）；并表线与董事席位、持股之外的信用支持或回购承诺、SPV 断流后用户端服务由谁承担
   * 时间：折旧年限是技术寿命还是会计选择（[《重资产租赁局》](https://cj9208.github.io/blog/investment/heavy-asset-leasing-depreciation-fraud/)），这个利润是不是周期顶（[《存储芯片周期》](https://cj9208.github.io/blog/investment/memory-chip-cycle-cxmt-valuation/)、[《50-价格减半》](https://cj9208.github.io/blog/investment/ai-compute-mean-reversion/)），市盈率隐含的增长能不能在产能约束下成立（[《大模型高估值》](https://cj9208.github.io/blog/investment/llm-high-valuation-illusion/)、[《具身智能泡沫》](https://cj9208.github.io/blog/investment/embodied-ai-bubble/)）
4. 卖方层：结算周期短于风险暴露周期，代理人就有动机把风险往后推——分红/储蓄型保险首年结佣、公募按规模计提管理费（代价是激励指向规模，好处是第三方托管、每日净值、每日可赎回）、私募超额提成与高水位线；查的是代理人的钱是"卖给你那一刻"拿的，还是"持续为你赚钱"拿的（详见[《穿透理财迷局》](https://cj9208.github.io/blog/investment/financial-products-mechanism-design/)）
5. 制度层：产品级防御挡不住制度级风险——融资方掌握定价权与准入门槛，把长期风险留给外部社会（[《拆穿“父爱”》](https://cj9208.github.io/blog/investment/financing-market-control-logic/)）；财政与政策叙事主导时，个体的分散和止损在系统性脆弱面前作用有限（[《范式的裂痕》](https://cj9208.github.io/blog/investment/fiscal-dominance-crash/)）
6. 个人层：
   * 把读数退到个人能核的粒度：
     * 不必等内部数据或实地盘库，先在公开信息里找对不上的地方——例如营收很高而应收账款、现金流、库存对不上（这只是最省事的一组，毛利率、折旧年限、关联交易、审计意见同样可用）；
     * 折旧年限、合理毛利率这类参数问懂行的来源拿合理区间，再拿产品给的数字去比
   * 三层约束：资金期限（先分桶，唯一完全由自己安排的风险）、能力圈（能看懂会不会爆雷≠能看懂市场何时转向，看不懂市场时默认不做波段、不加杠杆）、排除项（避开收割结构，只保证不被收割）
   * 懒人做法：不想研究或想直接用现成方案时，最省事的是股票、债券、黄金、现金四等分（配置思路见[《人口老龄化与养老金问题》](https://cj9208.github.io/blog/systems_and_governance/chinese_government/aging-pension-calculations/)）；但这层兜底押的是"相关性不变"——杠杆加足后，一处出现流动性危机，持有人要卖别的东西筹钱，所有资产同时被抛，相关性在压力下趋近 1（比如最近黄金和股票同步下跌）
   * 框架排得掉坑，排不掉波动：2000 年纳斯达克跌 50% 时短期胜率说抛售、长期胜率说加仓，能拿到哪个取决于资金期限和仓位
7. 体检表（分享带走件）：

| 层 | 查什么 | 异常读数 |
| --- | --- | --- |
| 产品 | 钱的位置 | 第三方托管专户，还是销售机构自己的资产负债表 |
| 产品 | 资产的物理对应 | 仓单、序列号、实物盘点对不上 |
| 产品 | 你赚的是什么钱 | 标的的分红与经营收益，还是后来人的投入 |
| 产品 | 并表 / 表外义务 / 用户端 | 控股卡在并表线以下而靠董事席位说不控制；持股为零但有信用支持或回购承诺；SPV 断流后服务没人兜 |
| 产品 | 折旧年限 / 真实收益 | 按技术寿命算还是按会计需要算；租金回报率减真实折旧率接近零或为负 |
| 产品 | 利润的位置 | 周期股在利润峰值时市盈率最低 |
| 卖方 | 结算周期 | 首年佣金对上一份五到二十年的契约 |
| 制度 | 规则把风险留给谁 | 融资方掌握定价权与准入门槛，长期风险由外部社会承担 |
| 制度 | 分散是否还成立 | 政策与财政主导时，个体的分散与止损作用有限 |
| 个人 | 公开数据自洽 | 营收、应收账款、现金流、库存等对不上；毛利率、折旧、关联交易异常 |
| 个人 | 资金期限 / 能力圈 / 排除项 | 应急的钱进了波动资产；看不懂市场却做波段或加杠杆；主动避开收割结构 |
| 个人 | 兜底前提 | 压力下相关性趋近于 1，四等分未必还灵 |

## beyond direct answer

* **时间**：2026-09-05
* **场合**：[EZ.Encoder Academy](https://www.ez-encoder.com/) 社区 · 互需共创板块
* **原文链接**：https://www.ez-encoder.com/c/492a6d/beyond-direct-answer
* **slides**：[2026-9-13-Jack-CS229A-Part4-and-...](https://assets-v2.circle.so/f599kdps4ezya15964vbet9ohjk9)（1.35 MB）
* **内容大纲**：

1. 历史回顾：ReAct、coding agent、multi-step reasoning 等方向本质上仍是让模型"多想想"，感兴趣可看之前的分享
2. 两个 agent 的例子——都做 skill 学习，但验证器（verifier）不同，优化的其他部分也不同
   * wald：选择 **human feedback** 作为 verifier，剩下的就是优化其他部分——降低人类写 feedback 的难度，让 LLM 学习人类如何理解 human feedback，从而最大化利用少量数据
   * google wiki：选择 **LLM as a judge**，剩下的就是优化 context（不可能把所有历史塞进 context，会产生错误模式）；解法是不记录具体案例，而是把案例抽象成一条条经验，从而记住更多样例、不容易遗忘
3. airbnb 的经验：GenAI 落地和传统 ML 一样是工程问题，其中最重要的是 **eval pipeline**——上面两个例子没提到的关键：最后怎么上线，核心还是看评估
   * wald：数据稀少，为防止 overfit，倾向原则性的东西，而不是特定规则
   * google：数据太多，怕遗忘，所以压缩成简短的经验，生成 skill 不易遗漏
   * 两者上线前都会跑 eval pipeline，确保更新后的 skill 真的更好——与 airbnb 的做法及传统 ML 一致
4. 个人建议
   * 职业要去有增量的地方：试错机会多、杠杆大（见 [存量陷阱与增量现实：基于"个人价值闭环"的职业系统选择](https://cj9208.github.io/blog/ai_era_engineering_careers/stagnation-vs-increment-career-choice/)）
   * 学习技术基础而不是 buzzwords：上面三家公司的经验本质是一套系统设计案例——选择什么 verifier、eval 定义系统目标、再针对性优化系统其他设计；这也是我下个阶段系统设计计划的原因（见 [System Design Master Roadmap: Evolutionary Architecture & Complete Learning Blueprint](https://cj9208.github.io/blog/ai_study/system_design/system-design-master-roadmap/)）

* **相关博客文章**：
  * [存量陷阱与增量现实：基于"个人价值闭环"的职业系统选择](https://cj9208.github.io/blog/ai_era_engineering_careers/stagnation-vs-increment-career-choice/)
  * [System Design Master Roadmap: Evolutionary Architecture & Complete Learning Blueprint](https://cj9208.github.io/blog/ai_study/system_design/system-design-master-roadmap/)

## Agentic Post Training 分享总结

* **时间**：2026-08-09
* **场合**：[EZ.Encoder Academy](https://www.ez-encoder.com/) 社区 · 自我介绍（say-hello）板块
* **原文链接**：https://www.ez-encoder.com/c/say-hello/agentic-post-training
* **内容大纲**：

1. 为什么要 agentic post training？
   * prompt engineering 作为 open loop control 的天然不稳定性 + 人为编写 workflow 太复杂、不可遍历所有情况，容易 miss 各种 edge case（承接上次 harness engineering 分享）
   * claude code 第一次被大众所知的 closed loop control：大模型负责根据情况做决定，而训练大模型做决定的过程就需要 agentic post training
   * 数据到了上限、结果超越人类后，再往前走就需要自我学习（RL，强化学习）来进化
2. 算法层面：RLVR（reinforcement learning with verified rewards）
   * 与 AlphaGo 的区别：go 是确定的游戏、reward 清晰，但实际任务并不清晰，验证是一件非常困难的事（见 [The Comparator Trap](https://cj9208.github.io/blog/ai_study/harness-engineering/the-comparator-trap-why-high-stakes-ai-fails/)）
   * 衍生出 process reward model：一般任务搜索空间太大，稀疏奖励基本不可训练，需要研究如何给 partial reward
   * 衍生出 anti reward hacking：防止 LLM 走捷径（参考 SWE-bench 例子，附录 B of [From Board Games to Reasoning Agents](https://cj9208.github.io/blog/ai_study/rl-evolution-llm-reasoning-agents/)，也顺带解释了 GPRO 思路）
3. 商业层面：pro 和 flash 模型的双轮驱动
   * pro 模型负责探索（test time compute / MCTS），解决更多问题、创造更多数据，商业上作为公司的实力担当
   * flash 模型负责商业（on policy distillation）：蒸馏常见，但必须 on policy，解决 make decision 时走错路能回来的问题；只用 happy path 训练，遇到 OOD 路径容易崩溃
4. 更多 topic：confidence calibration、state-faithful training、generate harness（harness + flash model 堪比 pro mode）、self evolving
5. 关于创业：pre-training 十万卡级别只有大公司能做；agentic post training 几千张卡门槛较低，可用行业/私有数据调优，是成本低且不易被巨头颠覆的领域；harness 传统公司和个人可做，不涉及训练
6. 关于 Jeff Dean 离开 Google 的观点（见 [科学家退场与工程收权](https://cj9208.github.io/blog/systems_and_governance/corporate/google-scientist-exit-org-decoupling/)）：AI 时代 Google 商业模型受颠覆、投资重导致内部工业化、scientist 与 engineer 对抗，大佬走人说明 Google 已放下身段、安心做 AI 时代的 Amazon
7. 关于研究与执行：平衡探索和执行，执行中带问题回来探索，探索多了需要一个方向去执行（见 [The State Machine of Technical Research](https://cj9208.github.io/blog/ai_era_engineering_careers/state-machine-technical-research/)）

* **相关博客文章**：
  * [The Death of the Wrapper: How Agentic Post-Training Is Reshaping AI Architecture](https://cj9208.github.io/blog/ai_study/death-of-the-wrapper/)
  * [The Comparator Trap: Why High-Stakes AI Fails](https://cj9208.github.io/blog/ai_study/harness-engineering/the-comparator-trap-why-high-stakes-ai-fails/)
  * [From Board Games to Reasoning Agents: The Evolution of Reinforcement Learning in Large Language Models](https://cj9208.github.io/blog/ai_study/rl-evolution-llm-reasoning-agents/)
  * [科学家退场与工程收权：Google 路线明朗化与 AI 产业的组织解耦](https://cj9208.github.io/blog/systems_and_governance/corporate/google-scientist-exit-org-decoupling/)
  * [The State Machine of Technical Research: Balancing Exploration and Bounded Execution](https://cj9208.github.io/blog/ai_era_engineering_careers/state-machine-technical-research/)

## Agent Harness 框架介绍，工程实践以及传统领域的商业分析

* **时间**：2026-06-28
* **场合**：[EZ.Encoder Academy](https://www.ez-encoder.com/) 社区 · resources（资源）板块
* **原文链接**：https://www.ez-encoder.com/c/resources/agent-harness
* **slides**：[2026-6-28-Jack-The Agent Harness...](https://assets-v2.circle.so/19jxn1s537k4u17ihd7ma95122sa)（181.64 KB）
* **内容大纲**：

1. prompt engineering vs context engineering vs harness engineering：本质是 open loop control 到 closed loop control 的演进，通过增加反馈机制增强表现。通过信息论和系统设计的对比，探讨为何 harness 是必然逻辑
2. Agent Harness 的七大模块（见论文 [LLM-Harness](https://picrew.github.io/LLM-Harness/)）和优化技巧
   * **控制流与编排（Orchestration & Control）**：摒弃过去复杂的图（Graph）工作流，直接把 Context 给大模型让其自主决定下一步（While True 循环）
   * **评估器分离（Comparator）**：为克服大模型的"确认偏差"（认为自己生成的代码都是完美的），必须将生成器与评估器分离，修改后的状态交由全新的大模型独立评判
   * **防止语义偏离（Semantic Drift）**：长时运行任务中，大模型容易"胡扯"并误以为任务已结束；第一步先生成任务说明书（Specification）和验收标准，让评估器严格卡死标准
   * **环境隔离与沙箱（Environmental & Sandbox）**：智能体修复错误时可能破坏已有代码，所有操作先在隔离沙箱执行，通过所有验证后再写入 codebase
   * **上下文管理（Context Management）**：最核心的降本增效手段——按需读取（几十个 task 写入临时 md/json，只读当前部分）、工具与子智能体隔离（上下文剪切 + 只返回精简 json）、确定性过滤（Denoiser 过滤无用日志噪音）、工具分类与动态检索（按阶段分类或 Embedding 相似度动态加载）
3. Reasonix 的具体实践（五层过滤设计：保证效果的前提下尽可能节省 token 费用）
   * 第一层：确定性识别（AST 工具自动补全）
   * 第二层：局部编译器/Linter 检查（静态 linter 或编译工具，确保无语义问题）
   * 第三层：廉价模型（如 Flash Model）微调重试（只修改最后一轮对话 Prompt，最大化命中缓存）
   * 第四层：模型升级（Cluster Failover，Flash 多次失败后升级到 Pro 或推理模型，如 R1/o1）
   * 第五层：人工介入（Human-in-the-loop，Pro 也不行时总结问题征询人工意见）
4. 传统领域（金融/法律/医药）的应用
   * 现状：局限于 Read-Only（只读区域），银行真正上线的只有 IT Chatbot、OCR 文档解析、客服支持等边缘辅助环节；涉及"买股票""投资"等执行权场景因反馈周期长、无法像代码一样即时报错而难以通过合规
   * 痛点：强合规与高错误代价——银行的"幻觉"和"似是而非的错误"可能导致几十亿巨额罚款，且懂技术的合规官极少
   * Harness 的破局点（经济账）：通过闭环控制把失误率从 10% 降到 1%，从概率和经济学角度证明"潜在损失可控、期望收益为正"，推动项目通过合规上线
   * 未来的黄金机会（应用与蒸馏）：顶级 Coding Agent 厉害不仅在于 Harness 框架，更在于与底层大模型（Post-training/SFT/RL）的强绑定；银行等大机构因数据不出境和合规要求必然选择本地私有化部署，harness + 小模型实现大模型效果的技术路线前景广阔；未来 3~5 年算力和大模型成本降低 100 倍，利用 Harness Engineering 做降本增效的"AI 应用岗位"将是未来 5~10 年的黄金赛道
5. 补充：最近的 AI coding 心得（从利用本体 + harness + 多智能体来编写具有业务逻辑的应用代码出发，公众号"工程师的本体论"）

* **相关博客文章**：
  * [The Comparator Trap: Why High-Stakes AI Fails](https://cj9208.github.io/blog/ai_study/harness-engineering/the-comparator-trap-why-high-stakes-ai-fails/)（评估器分离/Comparator）
  * [Harness as an OS: Architectural Musings on Reasonix](https://cj9208.github.io/blog/ai_study/harness-engineering/harness-as-os-reasonix/)（Reasonix 五层过滤）
  * [生态式架构：AI 时代的 EMD 演进逻辑](https://cj9208.github.io/blog/ai_study/eco-architecture-ai-emd-evolution/)（本体/harness/多智能体的编码思路）
  * [AI-Coding 的防御性进化：平台化、业务解耦与结构的自然生长](https://cj9208.github.io/blog/ai_study/ai-coding-evolution/)
  * [算力经济学：从历史沙盘推演 AI 的百倍通缩终局](https://cj9208.github.io/blog/ai_study/compute-economics-deflation/)（算力成本 100 倍降低）
