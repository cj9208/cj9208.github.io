# Engineering Guardrails

## 一、核心观点

**Automate the Fundamentals.**

不要把能够自动化验证的基础质量问题留给人工处理。

AI Coding 大幅降低了代码生成成本，但没有自动降低代码验证成本。相反，Agent 可能生成大规模修改、引入不必要的复杂度，增加 Code Review 的负担。

因此，我们需要建立一套工程质量保障机制，让：

- 机器负责确定性检查。
- Agent 遵循统一工程规范。
- 人负责真正需要专业判断的事情。

核心原则：

> **Automate what can be deterministically verified.**
>
> **Reserve human judgment for what actually requires human judgment.**

## 二、整体方案：三个层次

| 层次 | 内容 | 作用 |
| --- | --- | --- |
| Layer 1 | **AI Coding Instructions** / **AGENTS.md** | 为 Agent 提供统一的工程指导，包括架构约束、代码规范、最小修改原则、测试要求和安全规则。 |
| Layer 2 | **Automated Validation** / **Engineering Guardrails** | 通过 Pre-commit、CI、静态分析和自动化测试，验证代码质量。 |
| Layer 3 | **Human Review** / **Engineering Judgment** | 人工重点关注架构、业务逻辑、复杂度、设计决策和潜在风险。 |

三个层次分别解决：

- Instructions：减少错误发生的概率。
- Automation：自动发现确定性问题。
- Human Review：处理需要判断的问题。

## 三、第一项：建立 AI Coding Starter Kit

这是本次讨论中新增的一个重要行动建议。

不只是提供一份 AGENTS.md 文档，而是建立一个可以直接复用的工程模板。

### 1. Template 内容

| 文件 / 模块                   | 职责            |
| ------------------------- | ------------- |
| `AGENTS.md`               | Agent 的基础工程规范 |
| `config/`                 | 不同技术栈的配置      |
| `.pre-commit-config.yaml` | 本地自动化检查       |
| `.github/workflows/`      | CI 自动化验证      |
| `scripts/`                | 统一验证脚本        |
| `README.md`               | 接入和使用说明       |
| `CHANGELOG.md`            | 规范版本管理        |

### 2. AGENTS.md 的核心规则

建议包含八个部分：

| 部分 | 内容 |
| --- | --- |
| 1. Project Context | 项目背景和结构。 |
| 2. Architecture | 架构边界和模块职责。 |
| 3. Coding Standards | 编码规范。 |
| 4. Change Scope | 最小修改原则，避免无关重构。 |
| 5. Testing | 测试和验证要求。 |
| 6. Dependencies | 依赖管理和复用。 |
| 7. Security | 密钥、权限和敏感数据保护。 |
| 8. Completion Criteria | 完成前检查和结果汇报。 |

尤其强调四条：

- Understand Before Modify.
- Minimal Change Principle.
- Test Before Complete.
- Keep Changes Reviewable.

### 3. 实现方式

采用渐进式方案：

| 阶段   | 实现                         |
| ---- | -------------------------- |
| 第一阶段 | GitHub Template Repository |
| 第二阶段 | 不同技术栈的 Starter Profiles    |
| 第三阶段 | 共享 CI Workflow 和工程配置       |
| 长期   | CLI Generator、版本升级机制       |

**推荐先建立一个可直接运行的 Template Repository，而不是一开始就开发平台。**

## 四、第二项：建立自动化质量保障

建议分成四个阶段：

| 阶段      | 机制                   | 检查内容                                                  |
| ------- | -------------------- | ----------------------------------------------------- |
| Local   | Pre-commit           | Formatting、Lint、Basic Static Checks                   |
| CI      | Automated Validation | Build、Type Check、Unit Tests、Integration Tests         |
| Merge   | Quality Gates        | Required Checks、Security Scanning、Review Requirements |
| Release | Deployment Assurance | Release Validation、Smoke Tests、Rollback               |

重点推动：

- 统一基础代码规范。
- 引入 Pre-commit Hooks。
- 建立 CI 自动化检查。
- 关键模块建立测试要求。
- 设置明确的合并门槛。
- AI 生成代码执行同样的验证标准。

### 特别关注 AI Coding 的新增问题

- 大规模 PR：提醒 Agent 保持变更范围合理。
- 不必要的重构：避免顺手修改无关模块。
- 重复依赖：优先复用现有实现。
- 测试质量：不能只看测试通过，还要关注测试是否真正验证需求。
- 安全风险：检查 Secrets、依赖漏洞和敏感模块修改。

## 五、第三项：避免 Guardrails 变成官僚主义

这套机制必须遵循几个原则：

- 不要所有检查都设置为 Blocking。
- 不要一次性治理全部历史技术债务。
- 控制 CI 反馈时间。
- 保证测试可靠，避免 Flaky Tests。
- 优先复用统一配置，而不是每个项目独立维护。

尤其需要区分：

| Mandatory    | Recommended |
| ------------ | ----------- |
| Build 必须通过   | 尽量保持小型 PR   |
| 必要测试必须通过     | 避免不必要的抽象    |
| 不能泄露 Secrets | 尽量减少跨模块修改   |
| 关键安全问题必须处理   | 持续改善代码复杂度   |

另外，AGENTS.md 只是指导文件，不是强制执行机制。能够机器验证的要求，应该真正落实到 Hooks、CI 和权限控制中。

## 六、实施路线

建议以一个真实项目为试点。

1. **Phase 1 — Build the Starter Kit**
   - 建立 AGENTS.md。
   - 选择 Python 作为第一个技术栈。
   - 配置 Pre-commit、Lint、Formatter。
   - 建立 CI Workflow。
2. **Phase 2 — Pilot**
   - 在真实项目中接入。
   - 使用 Agent 完成实际开发任务。
   - 验证规则是否有效。
   - 观察 CI 是否能发现问题。
3. **Phase 3 — Standardize**
   - 优化模板。
   - 增加其他技术栈。
   - 建立版本管理。
   - 发布组织级 Starter Kit。
4. **Phase 4 — Organization Adoption**
   - 推广到更多项目。
   - 共享 CI 和配置。
   - 持续收集反馈和改进。

## 七、最终 Presentation 版本

我建议将 Engineering Guardrails 的整体结构确定为：

### Engineering Guardrails

#### Automate the Fundamentals

| Proposal | 内容 |
| --- | --- |
| **Proposal 1 — Standardize AI Coding Instructions** | Build a reusable AI Engineering Starter Kit with standardized AGENTS.md and technology-specific configurations. |
| **Proposal 2 — Automate Quality Validation** | Introduce Pre-commit Hooks, automated CI checks, and enforceable Quality Gates. |
| **Proposal 3 — Improve AI Change Management** | Encourage focused changes, manageable PRs, and appropriate risk-based reviews. |

## 八、这项工作的真正价值

我认为最终应该落在三个层次：

| 层次           | 创造的价值                   |
| ------------ | ----------------------- |
| Individual   | 降低工程师使用 AI Coding 的重复成本 |
| Team         | 提高代码质量一致性和 Review 效率    |
| Organization | 将个人工程经验转化成可复用的组织能力      |

这和你的整个 presentation 的核心思想高度一致：

**Good code reduces the cost of change. Good architecture creates leverage. And AI amplifies both.**

而 Engineering Guardrails 进一步解决的是：

**How do we make good engineering practices repeatable across the organization?**

最值得强调的不是增加更多规则，也不是要求每个人成为优秀的 Senior Engineer。

而是：

> **Don't make every team reinvent engineering practices. Build a reusable foundation once, and let every project benefit from it.**

这就是这项 Proposal 的核心：把个人经验变成组织能力，把重复的人工作业变成自动化机制，让好的工程实践成为默认行为。
