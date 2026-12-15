# Blog 写作待办

> 只记录**未完成**的草稿与写作计划；完成后直接从清单移除，日期留在 git commit / `notes/archive/`。
> 当前 `content/` 下 `draft: true` 的 7 篇文章与本清单「草稿」一节一一对应。

---

## 草稿（`draft: true`）

### 股权财政的幻觉：地方收益不等于全国增量，也接不了土地财政的班
- 位置：`content/blog/systems_and_governance/Chinese_government/股权财政接不了土地财政的班-存量被社保认领-增量也走不通.md`
- 待办：
  - [ ] 附注措辞定夺："洞张大的速度远快于天花板收缩的速度"两端绝对变动量其实可比（缺口 −28.6% vs 利润 −6.3%），拟软化为"两端相向而行、交点正在消失"
  - [ ] 通读全文，核对 §四 信任段与结语信任核口径、交叉引用（零件一/附注/§五）无悬空
  - [ ] 复核数字口径（4.04 万亿 = 全部非金融国企利润总额）、Hugo 构建
  - [ ] 翻 `draft: false` 时必须同步恢复 `Chinese_government/_index.md` 栏目页 relref（拉回草稿时已删）：位置在 `## 人口、老龄化与财政挤压` 前一段列表末尾，链接文字用新题 `* [股权财政的幻觉：地方收益不等于全国增量，也接不了土地财政的班]({{< relref "./股权财政接不了土地财政的班-存量被社保认领-增量也走不通.md" >}})`；同时给《合肥模式与属地税制的悖论》补栏目页 relref。**发布顺序**：与合肥篇同轮发布，或先发合肥篇（本篇公开链接回指合肥篇）

### 合肥模式与属地税制的悖论：地方理性为什么导致全国错配
- 位置：`content/blog/systems_and_governance/Chinese_government/合肥模式与生产税的悖论-地方理性为什么导致全国错配.md`（文件名仍为旧题"生产税"）
- 待办：
  - [ ] 发布前通读、核对数字口径（三笔投资均为二手媒体口径，只说明量级）、Hugo 构建
  - [ ] 翻 `draft: false`；`Chinese_government/_index.md` 补本篇 relref
  - [ ] 与《股权财政》同轮或先于它发布

### 戴上镣铐的央行（预期管理两篇之一）
- 位置：`content/blog/investment/戴上镣铐的央行-预期管理工具的五次重写.md`
- 配套大纲：`notes/fed-expectations-management-outline.md`（v4，两篇总纲）
- 待办：
  - [ ] 发布前通读、核对判据（"承诺写在条件层"）与五轮表口径，Hugo 构建
  - [ ] 翻 `draft: false`；`investment/_index.md` 补链接
  - [ ] 第二篇《不交点阵：2026 年新任美联储主席的沟通重置与遗留问题》（slug `no-dot-plot-fed-communication-reset-2026`）目前只有大纲，需按大纲起稿（已核事实／我们的分析／我们的预测三分）

### 不是逃离，是退出：论"润"作为一种个体权利
- 位置：`content/blog/systems_and_governance/不是逃离是退出-论润作为一种个体权利.md`
- 状态：2026-09-11 起稿，长期搁置
- 待办：
  - [ ] 决定去留：补完发布，或按 `notes/archive/` 格式归档"决定不写"（先确认与《免于提防的自由》《威权治理系统总纲》边界不重复）
  - [ ] 若发布：通读、核对站内链接、翻 `draft: false`、`systems_and_governance/_index.md` 补 relref

### 四条腿的桌子：定规则的人放弃了哪一条（博弈论系列卡 5）
- 位置：`content/blog/systems_and_governance/game_theory/四条腿的桌子-定规则的人放弃了哪一条.md`（slug `mechanism-design-who-sets-the-rules`）
- 相关：`notes/game-theory-series/05-卡5-谁定规则-大纲.md`、`附件-四条腿的桌子-v1开场备份.md`（均未入库）；**工作区有未提交改动**
- 待办：
  - [ ] 发布轮同一 commit：翻 `draft: false`、`game_theory/_index.md` 加"已发布"、执行《破局》L63 修订

### The r^H Law（harness-engineering 系列 07）
- 位置：`content/blog/AI_study/harness-engineering/07-The-rH-Law-Why-Long-Horizon-Reliability-Is-a-Dependency-Chain-Problem.md`
- 待办：
  - [ ] 用户通读后翻 `draft: false`（`_index.md` 条目与 04 交叉链接已加）
  - [ ] §1 的 r^H 表已按 p=0.9/0.95/0.99 重算；勿再用旧 `1.md` 的 0.42/0.33/0.24
  - [ ] 旧 `1.md` 中无出处断言（Google 7 天持久化 / 99.999% / 97.3% / trace 3x 等）未采用；若要恢复须先补来源

### 晋升是验证，不是选拔：两种人才管理取向的成本账
- 位置：`content/blog/systems_and_governance/corporate/晋升是验证不是选拔-两种人才管理取向的成本账.md`（slug `promotion-verification-vs-selection`）
- 待办：
  - [ ] 用户通读后决定去留
  - [ ] 发布前补"适用边界"/局限：外企观察为单一样本，Tenure 与岗位制只作制度参照
  - [ ] 若发布：翻 `draft: false`、复核站内公开链接与 slug、`systems_and_governance/_index.md` 或 `corporate` 上级索引补 relref、Hugo 构建

---

## 写作计划（未建正文）

### 博弈论系列
- 规划底稿：`notes/game-theory-series/`（`00` 调研、`01` 验证与总纲计划、`02` 卡 1 大纲、`99` 修订日志）
- 已发布：卡 1、卡 3、卡 6；卡 5 见上
- 待写：
  - [ ] 卡 2《先认结构再开药：五类 $(T,R,P,S)$ 排序》——靶子《官僚博弈》L197
  - [ ] 卡 4《多任务激励》——靶子 `goodharts-law-protocol-reconstruction` L25
  - [ ] 卡 7《演化与 ESS》——靶子 `proof-of-work-trust-recruitment-endgame` L89/L101
  - [ ] 卡 8《AI 作为玩家》
  - [ ] 八篇写完后补 `game_theory/_index.md` 的逻辑段（按 `01` §2.6 的 section 页约定）
  - [ ] 总纲《赌桌下的手》——层级反转只能在总纲里写（硬约束 1）
  - [ ] 《极简制度论》v2——排在总纲之后，走 `-v2` 副本（硬约束 2）
- 挂起（先完成系列本体）：卡 1 名下五处修订 M3 + 三篇知乎标注，按 `02` §4 表执行，立场类在 `99-修订日志.md` 留一行；每处同步 `lastmod`：
  - [ ] 《职场的分布式共生》L46：TFT 不是收益最大化的纳什均衡；改为 δ 足够大时合作可维持，且有噪声/锦标赛条件下结论要限定
  - [ ] 《论中国微观治理中的官僚博弈与防御性共谋》L197：改为吹哨不等式，删"瞬间"
  - [ ] 《零余量时代的微观窒息》L43/L89：补追溯性执法压低 δ、阈值失效的限定
  - [ ] 《混沌中的信任重构》L190：延伸阅读注限定为"重复博弈且 δ 足够大时"
  - [ ] 《信任的终结与重生》L164：同上限定
  - [ ] 知乎标注：《分布式共生》L20、《零余量》L17、《缓冲垫》L17

### harness-engineering 08：Memory 记忆系统（英文，尚未建正文）
- 拟承接 07，从第一性原理讲记忆系统（率失真视角、七张力、六轴与家族横向、RecMem worked case）
- 参考笔记：`notes/reading/2026-12-10-memory-systems-first-principles-recmm-notes.md`、`notes/reading/2026-10-27-agent-memory-landscape-notes.md`、`notes/reading/2026-10-20-dream-rsi-replay-simulator-notes.md`
- 待办：
  - [ ] 定大纲：综述式长文还是系列 08 单篇；与 02/04/05 的 context 布局只回指不重复
  - [ ] 建正文、补 front matter、`draft: true`、登记路径与 slug
  - [ ] 发布轮：翻 `draft: false`、`harness-engineering/_index.md` 加条目、复核交叉链接、Hugo 构建

### 思考：什么是乘法工作、什么是加法工作（2026-11-20）
- [ ] 把"做乘法端的事"从例子推进到可逐件事跑的判据；**暂不写文章**，先用候选判据扫一周真实工作验证，再决定是否重开归档
- 候选判据与残差：`notes/archive/2026-11-20-architecture-multiplier-and-presence.md`（概念已并入 `ai-coding-evolution` §五）
- 口径护栏：乘法只描述工作性质，不作个人价值标签

### 杂项
- [ ] 单例 tag 历史存量（约 280 个）收敛：仅当想让 `/tags/` 页面承担导航功能时才做
