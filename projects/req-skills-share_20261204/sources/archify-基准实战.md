# 九个 Skill 实战与产物样例：业绩比较基准项目 {#bench-skills}

业绩比较基准项目把这九个 skill 走了一遍。前半程问清：三条业务目标，加 47 题口径拷问。后半程落盘：统一术语、建表建模，方案八版迭代到 v2.7。末了留 6 个口子（C1–C6）等归口，本页先讲站位、再给样例。

- 过半答复是"按推荐"：出题自带答案，业务点头即过，一轮能问一批。[](source:clarify)
- 方案从 v2.0 迭代到 v2.7：每轮批复都有文件对应，隔月接手不丢线。
- 关键口径白纸黑字：Q16 天数分时点切换、Q22 精度分场景，设计照办。[](source:clarify)
- 没定的事挂账：C1–C6 写明归口，不拿假设当共识。

@answer scope="材料＝业绩比较基准实际文件＋全仓库产物样例（七真两示意）；skill 机制见同目录《Top3Skill详解》与《Skill图解》"
@meta locale=zh-CN style=clean

@source clarify title="业务澄清问题清单（合并定稿版，9 类 47 题）" path=项目/业绩比较基准/业绩比较基准项目-业务澄清问题清单-合并定稿.md
@source vba title="A 股基金业绩数据更新 VBA 解读（口径基线）" path=项目/业绩比较基准/A股基金业绩数据更新VBA-解读.md
@source plan title="业绩比较基准收益率统一计算与披露业务解决方案 v2.2" path=项目/业绩比较基准/业绩比较基准收益率统一计算与披露业务解决方案v2.2.md
@source design title="产品谱系及产品画像设计方案（brainstorming 产物）" path=docs/superpowers/specs/2026-08-14-产品谱系与产品画像-design.md
@source spec title="净收入比例录入 spec（speckit 产物）" path=specs/001-net-income-ratio-entry/spec.md
@source terms title="专户 KPI 术语表（domain-modeling 产物）" path=项目/净收入比例录入/CONTEXT.md
@source adr title="ADR-0001 累计净值口径（domain-modeling 产物）" path=项目/私募业绩披露/docs/adr/0001-累计净值口径.md
@source ppt title="取数逻辑 PPT 大纲 v1（汇报产物）" path=项目/业绩比较基准/ppt/大纲-v1.md
@source prd title="业绩比较基准计算公式汇总表 PRD" path=项目/业绩比较基准/业绩比较基准计算公式汇总表-PRD.xlsx

## 谁在哪个位置干活？{#who-did-what}

| Skill | 在本项目干了什么 | 对应真实产物 |
| --- | --- | --- |
| brainstorming | 问出三条目标：算基准、取净值、推官网 | 启动口径（2026-10-14 三目标） |
| grilling | 9 类 47 题连环问，每题带推荐答案 | 澄清清单 v0.1 → 合并定稿 |
| requirements-grilling | 事实与未定分栏，签收后开工 | 编制说明 ＋ C1–C6 挂账 |
| domain-modeling | 把 VBA 黑话定成统一术语 | VBA 解读文档、口径基线 |
| process-mapper | 旧流程靠 VBA 手工跑，找堵点换自动 | 目标流程：接口直连自动算 |
| database-designer | 定核心表与唯一键 | 基准主数据以 Wind 代码为键（Q4） |
| speckit | 方案落盘逐轮迭代 | 解决方案 v2.0 → v2.7 共八版 |
| mckinsey-consultant-11 | 立项与进展汇报成册 | 项目 ppt/ 汇报材料 |
| product-manager-skill | PRD 与界面原型 | 公式汇总表 PRD、ux-flows 线框 |

@workflow id=bench-relay title="九个 skill 的接力顺序（基准项目版）"
| lane wen | 问清 |
| lane mod | 建模 |
| lane pan | 落盘汇报 |
| goal | 问出三目标 | external | wen |
| grill | 47题烤问 | security | wen |
| term | 统一黑话 | frontend | mod |
| flow | 流程找堵点 | backend | mod |
| table | 表结构定型 | database | mod |
| spec | 方案落盘 | backend | pan |
| deck | 汇报成册 | cloud | pan |
| goal > grill | 目标定调 |
| grill > term | 口径问穿 |
| term > flow | 话一致 |
| flow > table | 图定建表 |
| table > spec | 表定写方案 |
| spec > deck | 结论上会 |

## grilling 真身：47 题怎么问穿口径？{#grill47}

@sequence id=clarify-rounds title="澄清清单的轮次推进"
| actor an | 需求分析 | backend |
| actor bz | 业务方 | frontend |
| phase | v0.1 → v1.0 |
| an | bz | 初稿 31 题，每题带推荐 |
| bz | an | 当场逐题作答 |
| phase | v1.1 增补 |
| an | bz | 增补到 47 题 |
| bz | an | Q7/Q13/Q27 二次补答 |
| phase | 合并定稿 |
| an | bz | 47 题全部处置定稿 |
| an | bz | C1–C6 挂账待归口 |

47 题处置：30 确认、6 关闭、5 挂起、3 部分确认、3 待定，加起来正好 47。[](source:clarify) 几道决定性题目长这样：

| 题号 | 问什么 | 定稿结论 |
| --- | --- | --- |
| Q1 | 每日再平衡全产品适用？ | 仅每日再平衡，无口径分支 {good:确认} |
| Q3 | 基准变更要不要追溯？ | 要重算，配置带版本 {caution:加机制} |
| Q16 | 利率天数统一 ACT/360？ | 分时点：2026-07-01 前后不同口径 |
| Q22 | 舍入与精度？ | 中间 8 位；展示非货基 4 位、货基 6 位 |
| Q26 | 成分缺行情怎么办？ | 阻断该基金并告警，不降级 {bad:硬约束} |
| Q46 | 新老并行验证？ | 不设，以测试验证为准 |

## 统一黑话之后，流程长什么样？{#model}

VBA 解读文档先把黑话定死，后面每道题才问得准。[](source:vba)

| 黑话 | 定死的意思 |
| --- | --- |
| 万份收益连乘 | 货基基准按日连乘，不按区间一次算 |
| 日因子 | 每日收益折算因子，连乘得累计 |
| ACT/360 与 ACT/365 | 天数基准：实际天数除以 360 或 365 |
| 每日再平衡 | 组合基准每天按权重回到 100% |
| 透传不重算 | 净值增长率以估值系统为准，本系统只转发 |

@workflow id=bench-pipeline title="目标数据流水线：取数、计算、推送"
| lane in | 取数 |
| lane calc | 计算 |
| lane out | 推送 |
| nav | 估值净值 | external | in |
| wind | Wind行情 | cloud | in |
| factor | 日因子连乘 | backend | calc |
| seg | 区间拼接 | database | calc |
| push | 推送双端 | frontend | out |
| nav > factor | 净值轴 |
| wind > factor | 行情齐套 |
| factor > seg | 逐日连乘 |
| seg > push | 官网+APP |

旧流程同一张图中间是 VBA 手工环节：人工导数、人工拆利率分段、缺数无告警。process-mapper 会把等待段标红，告诉你先换掉哪一段。

## 数据表长什么样？{#erd}

@erd id=bench-erd title="核心五表（简化示意）"
| entity fund | 基金 |
| entity benchmark | 基准主数据 |
| entity holding | 基准成分配置 |
| entity quote | 行情序列 |
| entity rate | 利率分段 |
| fund.code | varchar | pk |
| benchmark.code | varchar | pk |
| benchmark.name | varchar | |
| benchmark.kind | varchar | |
| benchmark.accrual | varchar | |
| holding.id | bigint | pk |
| holding.fund | varchar | fk | fund.code |
| holding.benchmark | varchar | fk | benchmark.code |
| holding.weight | decimal | |
| holding.eff_from | date | |
| holding.eff_to | date | |
| quote.id | bigint | pk |
| quote.benchmark | varchar | fk | benchmark.code |
| quote.d | date | |
| quote.v | decimal | |
| rate.id | bigint | pk |
| rate.benchmark | varchar | fk | benchmark.code |
| rate.eff_from | date | |
| rate.eff_to | date | |
| rate.v | decimal | |
| fund > holding | one:many | 配置成分 |
| benchmark > quote | one:many | 日行情 |
| benchmark > rate | one:many | 分段计息 |

表结构处处是澄清结论。主数据用 Wind 代码做唯一键（Q4）。成分配置带生效起止日，支撑版本化追溯（Q3），以外键挂到基准主数据。利率按生效区间分段记录（Q9），行情表另加（基准＋日期）唯一键，防重复入库。

## 方案怎么从 v2.0 长到 v2.7？{#spec27}

@facts id=spec-facts
- 首版 | v2.0：统一计算与披露业务解决方案
- 逐轮吸收 | v2.1–v2.5：回写澄清定稿结论
- 回复版 | v2.6--回复--20261118
- 现行版 | v2.7：2026-11-19 定稿，已提交推送

八版迭代就是 speckit 的"落盘"思想：每轮批复改动都写回同一份方案，不改口、不散佚。[](source:plan)

@callout id=speckit-map level=note title="项目与 speckit 链的对应"
宪法＝口径基线（VBA 解读）；spec＝业务解决方案；clarify＝澄清清单；tasks＝PRD 公式表加 ux-flows 用例。项目用文档迭代走完了同一条链，speckit 把它做成标准命令。

## 样例地图：九份产物，七真两示意 {#map}

站位讲完，看长相。样例即验收标准：产出长这个样子，skill 就算用对了。

| Skill | 样例 | 来源 | 真伪 |
| --- | --- | --- | --- |
| brainstorming | 设计文档节选 | docs/superpowers/specs/ | {good:真实} |
| grilling | Q16 定稿行 | 澄清清单合并定稿 | {good:真实} |
| requirements-grilling | C1–C3 挂账行 | 澄清清单合并定稿 | {good:真实} |
| domain-modeling | 术语词条＋ADR | CONTEXT.md、docs/adr/ | {good:真实} |
| process-mapper | 阶段录入 JSON | — | {caution:示意} |
| database-designer | 审查与索引建议 | — | {caution:示意} |
| speckit | User Story＋验收场景 | specs/001…/spec.md | {good:真实} |
| product-manager-skill | PRD 公式行 | 公式汇总表 PRD.xlsx | {good:真实} |
| mckinsey-consultant-11 | PPT 叙事弧 | ppt/大纲-v1.md | {good:真实} |

## 问出来的三份样例 {#ask}

brainstorming 的产物是设计文档：背景、范围、非目标一次写清，获批才动工。[](source:design)

```md title="brainstorming 样例（节选）"
# 产品谱系及产品画像设计方案
- 日期：2026-08-14 · 状态：已评审通过（会话内分节确认）
- 交付形态：两阶段——业务规范 → 系统概念设计，不细化到页面与接口
- 产品范围：公募为主，谱系结构预留私募资管/专户扩展位
- 画像用途：一个模板、两个视图（销售视图 / 内部管理视图）
```

grilling 的产物是"一题一记录"：问什么、推荐什么、业务定什么。[](source:clarify)

```md title="grilling 样例（Q16 原文节选）"
| 编号 | 优先级 | 澄清问题 |
| 16 | 高 | 利率类基准 ACT/360 是否统一口径？ |

定稿结论：天数基准分时点切换——2026-07-01 前（至 06-30）ACT/360，
2026-07-01 起（含当日）ACT/365。跨越切换日的区间逐日计提、自然分段。
状态：确认
```

requirements-grilling 的产物是挂账清单：没定的事写明归口，不硬猜。[](source:clarify)

```md title="requirements-grilling 样例（C1–C3 原文节选）"
| 编号 | 事项 | 归口 | 关联题 |
| C1 | 估值系统对接方式（直连/接口/文件）、数据到位时点 | 与估值系统方讨论 | Q35 |
| C2 | 官网/APP 推送方式（API 拉取 or 文件推送、通道） | 与官网/APP 侧讨论 | Q39 |
| C3 | 推送频率与时限（T 日几点前展示更新） | 待业务老师明确 | Q40 |
```

## 建出来的三份样例 {#build}

domain-modeling 的产物是术语表加决策记录：词条带"避免误用"，取舍留档。[](source:terms)

```md title="domain-modeling 样例一：术语词条（原文节选）"
**比例**:
某归属主体在该产品净收入中的权重；同一产品全部归属主体的比例合计为 100%。
_Avoid_: 拆分标签、分成比例
```

```md title="domain-modeling 样例二：ADR（原文压缩）"
# 收益率以累计净值口径计算（ADR-0001 · accepted）
单位净值 → 分红误算为下跌 → 拒
复权净值 → 估值表不提供、需自建因子 → 拒
累计净值 → 估值表直接可得、渠道习惯一致 → 选
后果：有分红产品涨跌幅报 YieldType=6，年化报 5
```

process-mapper 的输入长这样（本仓库未跑过，数值为示意）：每阶段一行，谁负责、增值还是等待、快慢两档时长。

```json title="process-mapper 样例（示意）"
{ "stages": [
  { "name": "估值取净值",     "owner": "估值系统", "type": "wait",
    "duration_minutes_p50": 30,  "duration_minutes_p90": 120 },
  { "name": "行情齐套检查",   "owner": "本系统",   "type": "value-add",
    "duration_minutes_p50": 5,   "duration_minutes_p90": 5 },
  { "name": "基准逐日计算",   "owner": "本系统",   "type": "value-add",
    "duration_minutes_p50": 10,  "duration_minutes_p90": 15 } ]}
```

录进去之后，脚本自动出泳道图、增值比和堵点排名，不靠感觉。

database-designer 的产出是诊断单（示意）：查出什么病、开什么方。

```text title="database-designer 样例（示意）"
[schema_analyzer] 1NF 违规：利率表列逗号分隔存多值，应拆分段表
[schema_analyzer] 缺唯一约束：行情表（基准代码＋日期）应唯一
[index_optimizer] 建议：CREATE INDEX idx_quote_bd ON 行情表(基准代码, 日期)
[index_optimizer] 冗余：DROP INDEX idx_quote_b —— 无查询命中
```

## 落地的三份样例 {#land}

speckit 的产物是 spec：用户故事带优先级，验收场景用 Given/When/Then。[](source:spec)

```md title="speckit 样例（spec.md 节选）"
### User Story 1 - 新增产品首次确认归属及比例 (Priority: P1)
Given 尚未首次确认的专户产品，When 牵头部门提交归属及比例（合计 100%），
Then 流程进入客户经理确认环节，双方均可见状态。
Given 比例合计不等于 100%，When 发起人提交，Then 系统阻止并提示差额。
```

product-manager-skill 的产物是 PRD 公式表：一行一个口径，构成、计息、公式、适用范围。[](source:prd)

```text title="product-manager-skill 样例（PRD 汇总表前几行节选）"
| 序 | 构成类型 | 计息 | 公式要点 | 适用 |
| 1 | 单指数   | 复利 | R_bench = R_idx；R_idx = ∏(日涨跌幅) | 股票型等 |
| 2 | 单利率   | 单利 | R_bench = r_a × t                    | 1年期定存/LPR+固定点 |
| 4 | 指数+利率 | 指数复利、利率单利 | R_bench = 指数项×W_idx + … | 口径A（主流） |
```

mckinsey-consultant-11 的产物是汇报叙事弧：钩子、定调、收束，页页有安排。[](source:ppt)

```md title="汇报产物样例（PPT 大纲叙事弧节选）"
| 阶段 | 页 | 内容 |
| 钩子 | 1–2 | 封面 + 反差问题：同一份基准，10-08 一行 = +7.798132%？ |
| 定调 | 3   | 数据大字报：7 类构成 / 8 种日期情形 / 6 项全局定夺 |
| 收束 | 20  | 六项全局定夺 + 尾页金句："逐位吻合" |
```

## 下个项目照着用 {#next}

- [ ] 新需求先出澄清清单：每题带推荐答案，按轮次推进
- [ ] 定稿结论回写方案文档；没定的事挂账并写明归口
- [ ] 建表先定唯一键与生效区间，再动手写代码
