# 选题大纲 v4：拆分为两篇（历史回顾 + 当下诊断）

> **v4 变更（作者 2026-12-06 裁定）**：原 v3 单篇《承诺写在哪一层：央行预期工具的六次返工》拆为两篇，把事实与分析彻底分开。
> **第一篇（历史回顾，已写全文）**：《戴上镣铐的央行：预期管理工具的五次重写》，slug `shackled-central-bank-five-rewritings`，文件 `content/blog/investment/戴上镣铐的央行-预期管理工具的五次重写.md`。只写已发生的五轮（1970s–2024）并抽出判据。
> **第二篇（当下诊断，仅大纲）**：《不交点阵：2026 年新任美联储主席的沟通重置与遗留问题》，slug `no-dot-plot-fed-communication-reset-2026`。只处理进行中的第六轮，明确分「已核事实／我们的分析／我们的预测」，并补上第一篇没有的制度与政治维度。
> **一句话主旨（两篇共用）**：预期管理不是"越来越透明"的直线进步，而是多轮"观察→调整→遗留"的返工；每一轮都在回答同一个博弈论问题——**承诺写在哪一层才能既被相信、又不被锁死**。答案是条件层，而每次填补都会留下一个未赋值的参数。
> **用途**：第一篇梳理预期理论与发展脉络；第二篇诊断新任主席沟通重置的结构位置与代价。两篇共用一条判据，第二篇直接引用、不重推。

## 拆分对照（v4）

| 维度 | 第一篇：历史回顾 | 第二篇：当下诊断 |
|---|---|---|
| 标题 | 戴上镣铐的央行：预期管理工具的五次重写 | 不交点阵：2026 年新任美联储主席的沟通重置与遗留问题 |
| slug | `shackled-central-bank-five-rewritings` | `no-dot-plot-fed-communication-reset-2026` |
| 范围 | 一–五轮（1970s–2024）＋小结判据 | 第六轮（2026，进行中） |
| 文体 | survey／历史＋理论 | analysis／事实＋分析＋可证伪预测 |
| 独有增量 | 把"承诺写在哪一层"的判据从历史里抽出 | 制度与政治维度：新主席处境、独立性受测、财政风险、机构内部异议 |
| 事实归属 | 理论文献＋历史机构文件（NZ、BoE、2012/2021 FOMC） | 2026 一手文件＋Musalem＋"联储看跌期权"边界 |
| 互链 | 文末指向第二篇 | 开头重放 2012 vs 2026 对照，回链第一篇 |

> **拆分后的核心风险（写作时对照）**：第二篇若只把第一篇的判据重算一遍，就沦为"应用题"；它必须靠制度维度和可证伪预测立住。第一篇则必须在小结留一个指向第二篇的钩子，否则 2026 的动作会显得突然。

---

## 零、定位裁定（动笔前必须先定，否则形态冲突）

站内已有**博弈论模型系列**（`notes/game-theory-series/`，八张卡＋总纲），其硬约束与本选题存在直接冲突：系列单篇固定为"① 模型本体 → ② 参数怎么长出来（反向读数内嵌）→ ③ 案例逐条检验假设（**按假设组织，不按时间线**）→ ⑤ 回到站内修正"，正文上限 15k 字符，且每个抽象必须兑换成"谁付多少钱、什么时候付"。

| 形态 | 做法 | 得 | 失 |
|---|---|---|---|
| **A 独立综述**（推荐） | 编年六节点，每节点五字段；理论推导只引用系列已发布的卡，不重推 | 完整保留"发展脉络"这条作者要的主线；好读 | 不进系列，因此不享受系列的门禁与修订联动 |
| B 系列新卡 | 一个模型（公共信息价值＋条件化承诺的时间一致性），三场局检验三个假设（2011→2012／2013／2021） | 完全符合系列纪律；补上系列在"信息之手"下缺的一张卡（公共信息与协调，卡 3 只覆盖信号与廉价谈话） | 编年脉络被拆散，1970s／1990s 只能压进模型本体与参数推导 |
| C 两篇 | 先 B 作模型篇，再 A 作综述并引用 B | 脉络与判据都保住 | 成本最高；且系列顺序纪律要求模型篇先发布，综述要等 |

**已裁定：A。** 作者 2026-11-10 选定独立综述、落 `content/blog/investment/`，理由是它是卡 6 的应用侧而非模型篇。B／C 两档保留在此以备后续改判。"公共信息与协调"仍作为系列在"信息之手"下的缺口单独记一笔（不在本篇处理，也不改 `01-验证与总纲写作计划.md`——那是活文档，待作者裁决）。

## 站内已有正本（本篇引用，不重述）

| 已发布 | 它承担什么 | 本篇如何用 |
|---|---|---|
| 《[绑住才可信：相机权是逐期最优，却给出更坏的均衡](https://cj9208.github.io/blog/systems_and_governance/game_theory/tied-hands-credible-commitment/)》（卡 6） | 时间不一致性、承诺＝选择集收缩、声誉与保费三种可信机制 | 节点一的理论正本。**该篇通篇不含央行内容**（已核：全文无"央行/联储/通胀/前瞻指引"），本篇正是它缺失的应用侧 |
| 《[昂贵不等于可分离：信号与筛选](https://cj9208.github.io/blog/systems_and_governance/game_theory/costly-signals-are-not-separating/)》（卡 3） | 信号、筛选、廉价谈话 | 节点五："承认不知道"是不是可信信号 |
| 《[未来的影子：合作是 δ 的函数](https://cj9208.github.io/blog/systems_and_governance/game_theory/discount-factor-retroactive-enforcement/)》（卡 1） | 重复博弈与可验证性 | 节点一的声誉解（Barro 1986）与节点五的校准检验 |

---

## 一 规则的优越性：1970 年代滞胀与时间不一致

- **观察**：失业与通胀同时高企，菲利普斯曲线的权衡关系消失；相机抉择下每一期重新最优化。
- **博弈结构**：公众先形成通胀预期，央行后选通胀率。这是一个**序贯博弈**，央行的最优反应函数被公众预期到，于是均衡被推到"高通胀、产出未更高"。
- **上一轮为什么失败**：失败不在动机而在结构——只要央行在 t 期保留选择权，任何 t−1 期的声明都不是可信承诺（Kydland–Prescott 的核心）。
- **调整与它的博弈论理由**：不能靠"更努力"，只能改变博弈结构，把 t 期的选择权事前拿走。四条工程形式是同一件事：规则（K–P 1977）、声誉（Barro 1986 重复博弈）、委托（Rogoff 1985 保守央行家）、合约（Walsh 1995；Persson–Tabellini 1993）。
- **遗留**：委托解决了动机，没解决信息——公众仍不知道央行如何对数据反应。
- **谁付钱**：付的是央行自己——放弃相机行情的期望收益，就是承诺的价格（卡 6 已算过这笔账）。

## 二 把目标写出来：1990 年代通胀目标制与泰勒规则

- **观察**：多国通胀失控且央行无问责；"规则"在纸面上存在但无人能验证。
- **博弈结构**：委托代理＋可验证绩效指标。公开的数字目标把"努力"转换成"可观测结果"，使事后问责成为可能。
- **上一轮为什么失败**：只有目标没有反应函数时，裁量权仍在；只有反应函数没有公开时，公众无法验证。
- **调整与它的博弈论理由**：泰勒规则（Taylor 1993, *Carnegie-Rochester Conference Series on Public Policy* 39:195–214，已核）把反应函数写成公共知识，私人部门的最优反应因此可计算；通胀目标制把 Walsh 合约公开化——**违约会被自动发现，这是廉价谈话里唯一能变成昂贵信号的形式**。首倡者为新西兰（已核）：1989 年 12 月签署的首份《政策目标协议》(PTA) 把价格稳定定义为通胀率 **0–2%**，并要求在 **1992 年 12 月**止的年度内达标；实际在 1991 年即达成；该区间维持到 1996 年 12 月新 PTA 放宽为 0–3%。随后加拿大、英国、瑞典跟进。
- **遗留**：透明度悖论。目标公开后，沟通本身成为工具，央行开始管理"解读"而不只是管理政策。
- **谁付钱**：付的是达标失败时的信誉，一次性、不可分期。

## 三 零下限的两次返工：日期型指引失败与状态依存阈值

- **观察**：2008 后政策利率触零，传统工具失效，当期行动退化为"关于未来行动的声明"（Woodford 2012 的核心命题：预期渠道成为主渠道）。
- **博弈结构**：央行用未来的行动作当期工具，因此它必须让公众相信未来的自己——这又回到节点一的时间不一致。
- **上一轮为什么失败**：**日期型指引是无条件承诺，因而在时间上不一致**。到了那个日期若数据变了，遵守它不是最优反应，理性公众不该全信；效力随时间衰减，同时把利率路径的波动绑到日历上（KC Fed 证据：日期型指引放大传导敏感度）。
- **调整与它的博弈论理由**：2012-12-12 改为状态依存阈值。声明原文（已核）：只要失业率维持在 **6½% 以上**、且一至两年后的通胀预测**不超过 2½%**、长期通胀预期继续得到良好锚定，就维持异常低的联邦基金利率区间。优越性是严格的——**当条件成立时，遵守承诺恰好是最优反应，因此条件化承诺是唯一自我执行的承诺**。这是"为什么这样做是对的"的博弈论答案，也是全篇的承重句。
- **遗留**：阈值有歧义。同一个公开数字可读作"低于门槛才宽松"或"高于门槛就收紧"，央行没有消歧，于是 2013 年缩减恐慌：伯南克 2013-05-22 在国会联合经济委员会证词的答问中首次透露 FOMC 关于缩减购表的思路（原句："If we see continued improvement, and we …"，全文已核可取），06-19 记者会进一步确认后，十年期美债收益率从 1.66% 升至 2.98%。公共信号成为协调焦点，所有人同时朝同一个方向移动——这次不是朝错误方向，而是朝央行并未承诺的方向。
- **谁付钱**：付的是所有必须自己解读的人——公共信号一撤，解读成本社会化。

## 四 公共信息的两面：协调收益与错误相关化

- **观察**：2013 的歧义与 2021 的误判是同一条定理的两次显形。
- **博弈结构**：央行是公共信号提供者。Morris–Shin（2002, *AER* 92(5):1521–1534）的结论是公共信息的价值取决于其精度相对私人信息的位置：**精度不足却被过度加权的公共信号，会把分散的私人判断拉向同一个错误，此时减少公共信息反而提高福利**。这个结论从未被接受——Svensson（2006, *AER* 96(1):448–452）当场反驳，Morris–Shin–Tong（2006, *AER* 96(1):453–455）答复称该模型"实际上是支持透明的，不是反对"。**综述必须把这组三方交锋写出来**：一个被作者自己重新解释过的定理，引用时只能写条件，不能写结论。
- **上一轮为什么失败**：2021 年的失效点在裁判权独占而不在信息不足——所有人看同一份数据，分歧在分类规则（暂时性 vs 结构性），而只有一套规则有权定政策。公共信号把错误**相关化**：私人信息的分散性被抹平，错误不再互相抵消而是同时发生。这是"单点故障"的严格版本。
- **调整与它的博弈论理由**：FAIT（2020-08-27）是奥德修斯型承诺的样本，但 `for some time` 把松紧留成参数，等于把承诺期权化；就业侧由 `deviations` 改为 `shortfalls` 使框架**非对称**，错误只在一个方向被制度化。反向的调整方向是提供多个公共信号（公布工作人员预测与替代情景），恢复分散性。
- **遗留**：多信号削弱协调，回到 2013 的歧义问题。这是不可两全的取舍，必须写明，不能只写一面。
- **谁付钱**：付的是被相关化错误同时击中的所有人——分散性消失的那一刻，多元化不再保护任何人。

## 五 承认不知道：谦逊沟通与校准

- **观察**：点估计被读成承诺（2013），分布被读成免责（若无检验）。
- **博弈结构**：央行的"承认不知道"是不是可信信号？扇形图宽度可调，因此它本身不是昂贵信号——**只有校准能把它变成可检验的承诺**：宣称的 90% 区间是否真的覆盖 90%。
- **上一轮为什么失败**：不可检验的谦逊与不可检验的精确在博弈上等价，都退化为免责。
- **制度先例（本轮已核，v3 新增）**：英格兰银行自 **1996 年 2 月**《通胀报告》起以扇形图公布通胀的概率分布（首份《通胀报告》为 1993 年 2 月）；King 1996 年 Jackson Hole《How Should Central Banks Reduce Inflation?》是这套做法的理论出处，其《金融炼金术的终结》(2016) 是晚年重述。**关键转折**：2023 年 7 月英格兰银行 Court 宣布由 Bernanke 牵头独立评估自家预测与沟通流程，**2024 年 4 月**发布《Forecasting for monetary policy making and communication at the Bank of England: a review》，银行同日公开回应。其核心建议是**废除扇形图**，改为公布中枢（modal）预测加若干替代情景；评估意见认为扇形图的概念基础薄弱、传递的有用信息有限、公众关注极少。ECB 亦已在其工作人员预测中以三组替代情景取代扇形图（一手文件待核）。
- **调整与它的博弈论理由**：概率性承诺是唯一同时满足"可事后打分"与"不锁死结果"的形式。理论工具现成：校准（Dawid 1984）、正当评分规则（Brier 1950；Gneiting–Raftery 2007）。**但唯一的实际外部评估结论是反向的**——不是"央行没做校准审计"，而是"做了审计，判定这套承认不知道的工具无效"。因此本节点必须写成：概率沟通的失败点不在缺理论，而在**分布无法被事后打分成一个可读的数字**，于是它既不能变成昂贵信号，也不能变成问责对象；替代方案（情景）放弃了概率语言，换来的是可读性，代价是失去了可检验性。这是一次真实的取舍，不是缺陷修补。
- **遗留**：校准需要长期样本与稳定口径，而换指标（trimmed mean／median）会破坏可比性——**口径权本身就是可被操纵的自由裁量**。情景化之后连口径都不再需要公布，这条遗留被放大而不是被解决。
- **谁付钱**：付的是被换掉口径之后无法回溯打分的人；情景化之后，付的是所有必须自己把三组情景折成一个数的人。
- **写作禁区**：不引用任何具体的扇形图覆盖率数字。英格兰银行独立评估办公室 2015 年那份《Evaluating forecast performance》含十一年预测表现统计，但 `bankofengland.co.uk` 对抓取返回 403，未取到原文；在取到一手数据前，本节只能写定性结论。

## 六 第二篇的主题：当下这一轮（2026 年拆承诺，未建规则）

> **作者 2026-11-10 裁定本节点的写法**：现任主席只写事实，不做评价。允许的三件事是——他试图达成什么、他实际做了什么、问题出在哪个结构位置。禁止的是——动机推断、能力评判、任何形容人的词。"宣称与实际作为不一致"作为事实可以写，"他在掩饰"不可以写。

- **观察**：通胀高于目标、财政本身是风险源、独立性受测试。
- **博弈结构**：撤除公共信号（删前瞻指引、主席不交点阵）在 Morris–Shin 框架下**可能**提高福利，前提是私人信息足够精确且不存在协调需求；但兜底未撤（不缩表、国库本金全额展期）意味着协调功能仍在，只是不再被公开定价。
- **上一轮为什么失败**：宣称的公式（"先缩表再降息"）与实际作为相反，说明这轮的约束不在沟通层。
- **联储内部已经出现反向主张（v3 新增，一手材料）**：St. Louis Fed 主席 Musalem，2026-09-29，LSE 演讲《How and Why Communicating Monetary Policy Framework》。四句原文：①"projections published without an explaining framework can anchor expectations counterproductively"；②应当"tell the public not when … but how and why it will decide"；③"A framework is the rare promise that is entirely within the central bank's control"；④他建议公布的是"estimates of how probable each scenario is, and descriptions of how the policy rate would respond under each one"。**第④句就是节点三的状态依存承诺形式**，第③句就是"承诺必须落在自己可控的那一层"。
- **本节点的真问题（v3 改判）**：不是"要不要拆承诺"，而是**拆掉结果层承诺之后，条件层由谁来填**。Musalem 的方案（情景概率＋各情景下的利率反应描述）在结构上正是 2012 年那次的返工方向；主席层的动作则相反。同一机构内部同时存在两个方向的方案，这本身就是节点四"多信号 vs 单信号"取舍的实况。
- **判据**：**撤回公共信号只有在同时提供可检验的反应函数时净收益为正**；否则等于放弃协调而保留裁量——这正是 1977 年的原始病症在 2026 年复现。此判据只评价结构，不评价人。
- **实际作为（已核，见证据账本）**：2026-09-16 加息 25bp 至 3.75–4.00%；10-28 维持、票 10–2；实施说明 `Roll over at auction all principal payments`＝不缩表，机构类本金转投短债；总规模 11-04 为 6.748 万亿；首次声明不到前任一半、删前瞻指引与风险平衡表述；主席未提交点阵（SEP 脚注"18 人提交、其中 1 人未提交"）；点阵转鹰、2026 中位数约 3.8%；偏好 Dallas trimmed mean PCE 与 Cleveland median PCE（读数低于核心口径），官方 2% 仍锚 headline PCE；五个主席工作组；口头重锚 2%（07-29"没有软目标"）。
- **逐次会议细节降级为附注**（作者裁定）：正文只保留上列已核动作与判据，会议逐条时间线进文末附注，避免待核项变成长期维护成本。
- **谁付钱**：付的是波动——撤承诺立即抬高数据敏感度，而波动上升会提前触发它声称要避免的兜底。

### 第二篇结构（v4，仅大纲）

**定位**：不是第一篇的应用题，而是"制度层面的当下诊断＋可证伪预测"。第一篇给判据，第二篇给当下的制度画面与验证路径。

1. **引言**：重放 2012-12-12 条件声明 vs 2026-10-28 无条件的对照，重建拆分后丢失的张力。用一段回扣第一篇判据（公开链接），不重推博弈论。
2. **已核事实**：环境三事实（通胀＞2%、财政风险、独立性受测）＋动作时间线（删前瞻指引、主席不交点阵、09-16 加息 25bp、10-28 维持 10–2、全额展期、WALCL 6.748 万亿、五个工作组、偏好 trimmed mean／median PCE 且官方仍锚 headline PCE）。时间线进附注，正文只留结构相关的动作。
3. **分析一：结构＝撤信号＋留兜底**：Morris–Shin 的前提（私人信息够准且无协调需求）在兜底未撤时不成立——协调需求仍在，只是不再被公开定价。
4. **分析二：制度维度（第二篇的独有增量）**：新任主席面对的三重约束——独立性受测、财政本身成为风险源、机构内部方向分歧。重点写 St. Louis Fed Musalem（2026-09-29, LSE）与主席层动作方向相反；这是"同一机构两个方向"的实况，不做动机推断。
5. **分析三：把判据套到当下**：真正的问题不是要不要拆承诺，而是拆掉结果层承诺之后，条件层由谁填。落在第一/二/三/四节哪一层的判定要给清楚。
6. **预测（可证伪）**：给出观察窗口与指标——未来约一年内是否补上可检验的反应函数（点阵／情景概率／明确框架）。两条路径各自的可观察表现：补齐→数据敏感度可控；不补齐→利率对数据发布的敏感度上升、兜底被更早触发。此节是第二篇唯一的硬产出，必须显要，不埋在文末。
7. **边界**：联储看跌期权是另一条谱系，不并入本轮（沿用原附注二：1987-10 是维持清算、未救机构，Bernanke–Schwartz 1990）。
8. **附录**：2026 动作时间线（已核）＋一手文件来源＋未核项说明。

---

## 理论对照表（节点 → 博弈类型 → 均衡概念 → 一手文献）

| 节点 | 博弈类型 | 均衡／失效概念 | 一手文献（**卷期页码已核者标 ✓**） |
|---|---|---|---|
| 一 | 序贯博弈、动态不一致 | 通胀偏差均衡 | ✓ Kydland–Prescott《Rules Rather than Discretion》*JPE* 85(3), 1977: 473–491；✓ Barro–Gordon《Rules, discretion and reputation in a model of monetary policy》*JME* 12(1), 1983: 101–121；✓ Barro《Reputation in a Model of Monetary Policy with Incomplete Information》*JME* 17(1), 1986: 3–20；✓ Rogoff《The Optimal Degree of Commitment to an Intermediate Monetary Target》*QJE* 100(4), 1985: 1169–1189；✓ Walsh《Optimal Contracts for Central Bankers》*AER* 85(1), 1995: 150–167；Persson–Tabellini《Designing Institutions for Monetary Stability in Europe and the United States》1993（卷期页待核）；✓ Muth《Rational Expectations and the Theory of Price Movements》*Econometrica* 29(3), 1961: 315–335；Lucas《Econometric Policy Evaluation: A Critique》1976（卷期待核） |
| 二 | 委托代理＋可验证指标 | 绩效合约、公共知识 | ✓ Taylor《Discretion versus Policy Rules in Practice》*Carnegie-Rochester Conf. Ser. Public Policy* 39, 1993: 195–214；✓ 新西兰首份 PTA（1989 年 12 月签署，0–2% 带，1992 年 12 月止达标，1991 年实际达成） |
| 三 | 跨期承诺、预期渠道 | 时间一致性／自我执行承诺 | Woodford《Methods of Policy Accommodation at the Interest-Rate Lower Bound》Jackson Hole 2012；✓ **Campbell–Evans–Fisher–Justiniano《Macroeconomic Effects of Federal Reserve Forward Guidance》*BPEA* Spring 2012, vol. 43 (2012-01): 1–80（Odyssean／Delphic 术语的真正出处）**；✓ Del Negro–Giannoni–Woodford《The Forward Guidance Puzzle》*JPE* 2023（DOI 10.1086/724214，卷期页待补）；✓ FOMC 声明 2012-12-12 原文阈值（6½%／2½%／长期预期良好锚定） |
| 四 | 协调博弈、公共信号 | 公共信息的社交价值、错误相关化 | ✓ Morris–Shin《Social Value of Public Information》*AER* 92(5), 2002: 1521–1534；✓ Svensson 反驳《Social Value of Public Information: Comment》*AER* 96(1), 2006: 448–452；✓ Morris–Shin–Tong 答复《… Is Actually Pro-Transparency, Not Con: Reply》*AER* 96(1), 2006: 453–455；Ehrmann 等《Testing the limits to transparency》ECB WP 821 |
| 五 | 信号博弈、校准 | 昂贵信号 vs 廉价谈话 | Dawid 1984；Brier 1950；Gneiting–Raftery 2007（三篇出处待核）；✓ King《How Should Central Banks Reduce Inflation?》Jackson Hole 1996；King《The End of Alchemy》2016；✓ **Bernanke Review：《Forecasting for monetary policy making and communication at the Bank of England: a review》，英格兰银行独立评估办公室，2024 年 4 月（2023 年 7 月由 Court 宣布委托）＋银行同日公开回应——建议废除扇形图** |
| 六 | 公共信号撤除＋保留裁量 | 协调失败与道德风险并存 | Blinder–Ehrmann–de Haan–Jansen（DNB WP 525, 2016，篇名与编号待核）；Sutherland（BIS WP 1024, 2022；*JAE* 2023）；Bell 等《Evolving approaches to monetary policy communication in the face of uncertainty: fan charts, scenarios and guidance》BIS 2026；✓ **Musalem《How and Why Communicating Monetary Policy Framework》St. Louis Fed, 2026-09-29, LSE**；2026 年联储一手文件 |

**引用纪律（本轮已纠正三处常见错误）**：

1. Odyssean／Delphic 二分法出自 **Campbell, Evans, Fisher & Justiniano (2012, *BPEA* Spring 2012, 43: 1–80)**，Woodford (2012) 是引用方而非首创。一手旁证已取到：Campbell, Fisher & Justiniano (NBER 2016) 原文写"Campbell, Evans, Fisher, and Justiniano (2012) **introduced** the theoretical distinction between Delphic and Odyssean forward guidance"。
2. **Barro–Gordon (1983) 在 *Journal of Monetary Economics* 12(1):101–121，不在 *JPE*。** v2 大纲与常见二手引用都写错。
3. **Barro (1986) 的声誉论文在 *Journal of Monetary Economics* 17(1):3–20，不在 *AER*。** 注意同一作者同期还有一篇 *Journal of Business* 1986 年 4 月的文章，极易混淆。

## 证据账本（已核，可直接引用）

| 节点 | 来源 |
|---|---|
| 三 | [Fed FEDS: The Effects of the FOMC's Date-Based Forward Guidance（Raskin 2013）](https://www.federalreserve.gov/econres/feds/the-effects-of-the-federal-reserve39s-date-based-forward-guidance.htm)——"Between August 2011 and December 2012 the FOMC used date-based forward guidance" |
| 三 | [Evans, Macroeconomic Effects of Federal Reserve Forward Guidance（BPEA 2012）](https://www.brookings.edu/wp-content/uploads/2012-03-2012a_evans.pdf)；[芝加哥联储演讲版](https://www.chicagofed.org/publications/speeches/2012-03-22-12-brookings) |
| 三 | [Woodford, Methods of Policy Accommodation（Jackson Hole 2012）](https://www.kansascityfed.org/Jackson%20Hole/documents/6930/Woodford_JH2012.pdf) |
| 三 | [Bundick–Smith–Herriford（KC Fed RWP 17-07）](https://www.kansascityfed.org/documents/3978/rwp17-07bundicksmithherriford.pdf)——日期型指引放大传导敏感度 |
| 三 | [Swanson, Measuring the effects of forward guidance（NBER w23311）](https://sites.socsci.uci.edu/~swanson2/papers/facts3.pdf)——2013-06-19 事件窗口；[Del Negro 等, The Forward Guidance Puzzle（*JPE* 2023）](https://www.journals.uchicago.edu/doi/full/10.1086/724214) |
| 四 | [Fed Guide to changes in the 2020 Statement](https://www.federalreserve.gov/monetarypolicy/guide-to-changes-in-statement-on-longer-run-goals-monetary-policy-strategy-2019-2020.htm)——`averages 2 percent over time`、`moderately above 2 percent for some time`、`deviations`→`shortfalls`、五年审查 |
| 四 | [Mercatus, Assessing the New Powell Monetary Strategy（2021）](https://www.mercatus.org/research/policy-briefs/assessing-new-powell-monetary-strategy)——FAIT as Odyssean Forward Guidance；[ECB WP 2263](https://www.ecb.europa.eu/pub/pdf/scpwps/ecb.wp2263~d433238380.hu.pdf) |
| 五 | [Blinder（DNB WP 525, 2016）](https://www.dnb.nl/media/jszlfs1b/working-paper-525.pdf)；[Sutherland（BIS WP 1024, 2022）](https://www.bis.org/publications/working-paper-1024-forward-guidance-and-expectation-formation-narrative-approach.pdf)／[*JAE* 2023](https://onlinelibrary.wiley.com/doi/full/10.1002/jae.2948) |
| 六 | [2026-06-17](https://www.federalreserve.gov/newsevents/pressreleases/monetary20260617a.htm)、[09-16](https://www.federalreserve.gov/newsevents/pressreleases/monetary20260916a.htm)、[10-28 声明](https://www.federalreserve.gov/newsevents/pressreleases/monetary20261028a.htm)与[实施说明](https://www.federalreserve.gov/newsevents/pressreleases/monetary20261028a1.htm)、[SEP](https://www.federalreserve.gov/monetarypolicy/files/fomcprojtabl20260617.pdf)、[五个主席工作组](https://www.federalreserve.gov/monetarypolicy/task-forces.htm)、[FRED WALCL](https://fred.stlouisfed.org/series/WALCL) |
| 辅 | [Bernanke–Schwartz, Clearing and Settlement during the Crash（*JPE* 1990）](https://www.jstor.org/stable/2961962)——1987 那轮是维持清算，未救机构 |
| 二 | [RBNZ: History of the Remit and Policy Targets Agreement](https://www.rbnz.govt.nz/monetary-policy/about-monetary-policy/history-of-the-remit-and-policy-targets-agreement)；[新西兰议会研究论文](https://www3.parliament.nz/mi/pb/library-research-papers/research-papers/monetary-policy-and-the-policy-targets-agreement/)——首份 PTA 定 0–2%，要求 1992 年 12 月止达标 |
| 三 | [FOMC 声明 2012-12-12 原文](https://www.federalreserve.gov/newsevents/pressreleases/monetary20121212a.htm)（6½%／2½% 阈值）；[当日会议纪要](https://www.federalreserve.gov/monetarypolicy/fomcminutes20121212.htm)；[伯南克 2013-05-22 证词](https://www.federalreserve.gov/newsevents/testimony/bernanke20130522a.htm) |
| 四 | [Morris–Shin (2002) *AER* 92(5)](https://www.aeaweb.org/articles?id=10.1257/000282802762024610)；[Svensson 反驳 (2006) *AER* 96(1)](https://www.aeaweb.org/articles?id=10.1257/000282806776157650)；[Morris–Shin–Tong 答复 (2006)](https://www.aeaweb.org/articles?id=10.1257/000282806776157597)；[Ehrmann 等, Testing the limits to transparency（ECB WP 821）](https://www.ecb.europa.eu/pub/pdf/scpwps/ecbwp821.pdf) |
| 五 | [King, How Should Central Banks Reduce Inflation?（Jackson Hole 1996）](https://www.kansascityfed.org/documents/6767/King_JH96.PDF)；[Bernanke Review 主页（英格兰银行 IEO, 2024-04）](https://www.bankofengland.co.uk/independent-evaluation-office/forecasting-for-monetary-policy-making-and-communication-at-the-bank-of-england-a-review/forecasting-for-monetary-policy-making-and-communication-at-the-bank-of-england-a-review)与[银行回应](https://www.bankofengland.co.uk/independent-evaluation-office/forecasting-for-monetary-policy-making-and-communication-at-the-bank-of-england-a-review/response-forecasting-for-monetary-policy-making-and-communication-at-the-bank-of-england-a-review)（**站点 403，需浏览器取原文**）；[NIESR 摘要](https://niesr.ac.uk/blog/exploring-bernanke-review)；[Aikman 等, Reactions to the Bernanke Review（*Int. J. Forecasting* 2025）](https://www.sciencedirect.com/science/article/pii/S0169207025000342)；[Bell 等, fan charts, scenarios and guidance（BIS 2026）](https://www.bis.org/publications/evolving-approaches-monetary-policy-communication-face-uncertainty-fan-charts-scenarios-and-guidance.pdf) |
| 六 | [Musalem, How and Why Communicating Monetary Policy Framework（St. Louis Fed, 2026-09-29, LSE）](https://www.stlouisfed.org/from-the-president/remarks/2026/how-and-why-communicating-monetary-policy-framework-london) |
| 九 | [2021-04-28 FOMC 声明](https://www.cnbc.com/2021-04-28/fed-holds-interest-rates-near-zero-sees-faster-growth-and-higher-inflation.html)（"transitory"首次出现）；[Ihrig 等, The Federal Reserve's responses to the post-Covid period of high inflation（联储 FEDS Notes, 2024-02-14）](https://www.federalreserve.gov/econres/notes/feds-notes/the-federal-reserves-responses-to-the-post-covid-period-of-high-inflation-20240214.html)（2021-12 删除该词） |

## 待核清单（v3：原 7 条已核掉 4 条，剩这些）

**已核掉（不再列为待核）**：经典文献卷期页大部分（K–P／Barro–Gordon／Barro 1986／Rogoff／Walsh／Muth／Morris–Shin／Campbell 等／Taylor 均 ✓）；新西兰首份 PTA 日期与区间；2012-12-12 声明两个阈值原文；扇形图首次出现年份（1996 年 2 月）；**是否有央行做过校准／沟通外部审计——有，且结论是废除扇形图**（Bernanke Review, 2024-04）。

1. Persson–Tabellini (1993)《Designing Institutions for Monetary Stability in Europe and the United States》的卷期页（搜索无结果，需从 SSRN／*AER* 83(3) 直接核）。
2. Lucas (1976)《Econometric Policy Evaluation: A Critique》的卷期页（*Carnegie-Rochester* 1）。
3. 校准三篇：Dawid (1984)、Brier (1950)、Gneiting–Raftery (2007) 的完整出处。
4. Del Negro–Giannoni–Woodford《The Forward Guidance Puzzle》*JPE* 2023 的卷期页（DOI 已核）。
5. Blinder–Ehrmann–de Haan–Jansen 那篇前瞻指引经验综述的篇名与 DNB 工作论文编号（v2 记为 WP 525，未核）。
6. ECB 以三组替代情景取代扇形图的一手文件（目前只有二手来源与 BIS Bell 等 2026 的转述）。
7. 伯南克 2013-05-22 证词的原句完整文本（已定位到 federalreserve.gov 页面，句子尚未取全）；06-19 记者会原句。
8. **2013 缩减恐慌的收益率数字 1.66%→2.98% 来自二手博客（Risk Hub），未取一手**。若正文要用，必须换成 FRED DGS10 自取数；否则删掉具体数字，只写"长期利率大幅上行"。
9. 2021 年"transitory"的官方原句与出现次数。已核的部分：FOMC 声明 **2021 年 4 月**首次出现该词（原句"Inflation has risen, largely reflecting transitory factors"），**2021 年 12 月**会议将其从声明中删除（联储自家 FEDS Notes, Ihrig 等 2024 已确认）。仍需核的是"出现次数"，此数字若无一手来源就不要写。
10. 2026-10-28 两票异议方向；2020 声明是否在文件层被修订；2026-11-06 报道的"打破 45 年先例"具体所指。
11. 英格兰银行独立评估办公室 2015 年《Evaluating forecast performance》的十一年预测表现统计——**站点 403，抓不到**。若节点五要写任何覆盖率数字，必须先取到这份原文；取不到就只写定性结论（当前口径）。

## 已裁定（作者 2026-11-10 / 2026-12-06）

1. **形态（2026-11-10）**：独立综述，落 `content/blog/investment/`，作为卡 6 的应用侧。
2. **现任主席（2026-11-10）**：只写事实，不做评价。允许写"他试图达成什么"与"问题在哪个结构位置"，禁止动机推断与能力评判。
3. **2026 年逐次会议（2026-11-10）**：降级为文末附注，正文只保留已核动作与判据。
4. **互链方向（2026-11-10）**：单向。链到《从预期理论到社会秩序》并标明是其央行端正本；不回改那篇，因此不动它的 lastmod。
5. **拆分（2026-12-06）**：拆成两篇。第一篇《戴上镣铐的央行：预期管理工具的五次重写》写历史全文（已建文件）；第二篇《不交点阵：2026 年新任美联储主席的沟通重置与遗留问题》先只留大纲（见第六节下的"第二篇结构"）。第一篇不再含 2026，第六轮整体移到第二篇。
6. **标题（2026-12-06）**：第一篇采用《戴上镣铐的央行：预期管理工具的五次重写》。开篇需用一句话校准"镣铐"这一比喻：它指写在未来行动条件上的、可拆的约束，不是固定点位。

## 仍需作者定

- **第二篇的预测口径**：观察窗口取多长（建议 12 个月）、用哪几个指标判定"是否补上反应函数"（点阵恢复／情景概率／一份明确框架三选一或组合）——这决定第二篇预测节的可证伪强度。
- **第二篇文献补充**：若要加强制度维度，考虑补一份"央行独立性受测"的一手材料（如相关立法提案或主席声明），目前大纲里只有间接表述。

## 边界（与站内既有内容）

| 已有 | 已答过 | 本篇不得重述 | 本篇要补 |
|---|---|---|---|
| 卡 6《绑住才可信》 | 时间不一致、承诺＝选择集收缩、三种可信机制 | 两期模型推导与收益表 | 它在央行沟通上的四十年应用史（卡 6 全文不含央行内容，已核） |
| 卡 3《昂贵不等于可分离》 | 信号、筛选、廉价谈话 | 学历信号的例子 | "承认不知道"能否成为昂贵信号（节点五） |
| 《[从预期理论到社会秩序](https://cj9208.github.io/blog/systems_and_governance/expectation-certainty-civilization/)》 | 规则确定性→个体最优策略（社会端支出侧） | 新加坡／ICAC／和稀泥三段案例 | 它借用的"前瞻性指引""预期锚"在央行端的原问题与演进（本篇即其正本） |
| 《[范式的裂痕](https://cj9208.github.io/blog/investment/fiscal-dominance-crash/)》 | Jawboning 撞墙、算法对模糊修辞免疫、Path A/B/C | 第三章盘面分析 | 该结论的谱系：为什么免疫发生在时间依存型而非状态依存型上 |
