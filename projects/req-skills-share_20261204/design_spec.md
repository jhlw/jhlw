<!-- ppt-master-schema: design-spec/v1 -->
# 需求分析技能分享 - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | 需求分析技能分享（req-skills-share） |
| Canvas Format | ppt169（PPT 16:9，1280×720） |
| Page Count | 26 |
| Primary Language | zh-CN |
| Target Audience | 公司其他做需求分析的同事：熟悉需求分析业务与行内流程，但不熟悉 GitHub skill 生态、九技能机制细节与本团队技能挂载位置 |
| Communication Intent | 先按需求分析/业务建模/方案设计三个能力维度建立九技能地图并讲清机制；再以业绩比较基准项目为实例演示七阶段流程与各技能产出物；然后对照轻羽平台已有能力找同名同源与缺口；最后介绍本团队三技能并给出下个项目行动建议 |
| Desired Audience Outcome | 同事能按能力维度选技能、照七阶段流程启动新项目并每阶段落盘产物、知道平台已具备哪些能力与四个待补缺口、知道团队三技能在哪里挂载可用 |
| Core Message / Ask / Action | 问清楚、画成图、落下来——技能把返工挡在开工之前；平台已吸收部分开源同源能力，但确定性测算、SDD 全链、咨询方法论、ADR+硬门禁四个缺口仍需补 |
| Delivery Context | 主要为有主讲的 30 分钟现场分享（投影）；次要为会后同事独立浏览与复用参照 |
| Artifact Afterlife | 作为需求分析条线参照材料：同事启动新项目时照流程走、选技能时对照平台能力表 |
| Reading Mode | balanced |
| Content Strategy | balanced 默认；用户已批准的 26 页大纲（临时工作目录/_ppt_share_extract/PPT大纲.md）作为权威最终页面计划（promotion： presented as final page plan），页序/页题/事实关系保持不变 |
| Design Style | 方向 0「证据课堂」：instructional 论证骨架 × data-journalism 视觉系统 × editorial 渲染候选；银行蓝橙双色、微软雅黑、单页高信息密度、来源行纪律 |
| AI Image Acquisition Path | not applicable（仅 provided 素材，无 AI/web 获取） |
| Generation Mode | continuous |
| Spec Refinement | disabled |
| Speaker Notes | enabled — 用户 Stage-2 显式确认「开」（30 分钟主讲稿） |
| Custom Animations | disabled — final Stage-2 proactive false |
| Narration Audio | disabled — final Stage-2 proactive false |
| Created Date | 2026-12-04 |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | ppt169 |
| Dimensions | 1280 × 720 |
| viewBox | `0 0 1280 720` |
| Margins | 48 px 四边安全边距 |
| Content Area | x 48–1232，y 48–672 |

## III. Visual Theme

### Theme Style

- **Mode**: custom
- **Mode References**: instructional
- **Mode Behavior**: 以 instructional 为唯一骨架：先分解（三能力域→九技能），再循序（七阶段流程），兄弟概念平行展开（同域技能同形同深度）；每页一个教学步，抽象机制配基准项目具体实例；标题陈述"本页教会什么"，页间用 signpost 衔接；Part3/Part4 的对比与广告仍服从"先给结论再给证据"的教学顺序。
- **Visual style**: custom
- **Visual Style References**: data-journalism
- **Visual Style Behavior**: 由 data-journalism 负责出版级信息密度：多栏网格承载小图表与数据表、编辑侧栏与 pull-stat、发丝分隔线、hero 数字、贯穿的来源/脚注行；图表作为页面脊柱而非被框住的插图；数字按语义着色（确认/挂账/风险/焦点）而非装饰；扁平出版质感、无 glow 无装饰阴影；银行蓝橙作为克制场色，橙只标点关键数字与风险。
- **Theme**: 银行蓝橙机构数据长读：白底出版场＋行蓝主色＋橙强调，密而有序的多栏证据版式
- **Tone**: 克制、可信、教学耐心；像金融长读而非发布会

### Color Scheme

| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #FFFFFF | 出版白底场 |
| Secondary background | #F4F7FB | 侧栏/表头/卡片浅蓝灰底 |
| Primary | #003366 | 行蓝：标题、主色块、章节场 |
| Accent | #F08300 | 橙：关键数字、风险/挂账标点、强调规则 |
| Secondary accent | #2E75B6 | 中蓝：第二系列、链接、次级强调 |
| Body text | #212A35 | 正文墨色 |
| Secondary text | #5A6B7E |  captions、来源行、注释 |
| Divider | #D5DEE8 | 发丝分隔线、表格边框 |

## IV. Typography System

### Font Plan

| Role | Character (Reference) | Primary | English if non-English | Fallback tail |
| --- | --- | --- | --- | --- |
| Title | 机构黑体加重、左对齐齐flush | Microsoft YaHei | Arial | sans-serif |
| Body | 中性黑体、清晰行距 | Microsoft YaHei | Arial | sans-serif |
| Data | 等宽 lining 数字、表格/公式精度 | Consolas | Consolas | monospace |

- **Title stack**: Microsoft YaHei, Arial, sans-serif
- **Body stack**: Microsoft YaHei, Arial, sans-serif
- **Data stack**: Consolas, Microsoft YaHei, monospace
- **Role rationale**: Data 角色为 recurring 表格数字/公式/代码节选提供等宽精度（data-journalism 的 precise-data 性格），与雅黑正文形成 contrast pairing。

### Font Size Hierarchy

| Purpose | Anchor Size (px) |
| --- | ---: |
| Body | 24 |
| Title | 40 |
| Subtitle | 30 |
| Lead | 28 |
| Annotation | 18 |
| Footnote | 16 |
| Data | 22 |
| Display | 84 |
| Chapter | 48 |
| Cover | 68 |

## V. Layout Principles

### Deck-wide Direction

- **Hierarchy direction**: 结论句标题 → hero 数字/主证据 → 多栏支撑证据 → 底部来源行；视线自左上标题沿栏下行
- **Composition tendency**: 图表/表格作脊柱、侧栏切进网格、stat band 横贯；非坐标约束，Executor 自定几何
- **Cross-page continuity**: 贯穿 motif＝底部来源/脚注行＋左上章节 kicker＋橙强调规则；七阶段流程条在 Part2 各页以"当前阶段高亮"复用
- **Spacing posture**: dense 基线、anchor/breathing 换气（幕封/收束）
- **Spacing anchors**: page margin 48；block gap 24；column gutter 24；corner radius 4；body leading 36

## VI. Icon Usage Specification

- **Primary bundled library**: tabler-outline
- **Stroke Width**: 2

| Icon Path | Suitable Scenarios |
| --- | --- |
| tabler-outline/message-question | 拷问/澄清 |
| tabler-outline/book | 术语表/知识库 |
| tabler-outline/chart-bar | 流程测算/数据 |
| tabler-outline/database | 表结构/建模 |
| tabler-outline/file-text | 规格/方案/PRD |
| tabler-outline/bulb | 头脑风暴/创意 |
| tabler-outline/presentation | 汇报/PPT |
| tabler-outline/list-check | 清单/验收/工单 |
| tabler-outline/search | 检索/核查 |
| tabler-outline/users | 团队/干系人 |
| tabler-outline/alert-triangle | 风险/挂账/缺口 |
| tabler-outline/check | 确认/闭环 |
| tabler-outline/arrow-right | 流程推进/接力 |
| tabler-outline/clock | 时序/耗时 |
| tabler-outline/shield | 门禁/合规 |
| tabler-outline/git-branch | 版本/迭代 |
| tabler-outline/target | 目标/口径 |
| tabler-outline/tool | 脚本/工具 |
| tabler-outline/stack | 分层/资产 |
| tabler-outline/send | 推送/交付 |

## VII. Visualization Reference List

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| P10 | table | record_table | 七阶段×主力skill×产物 的流程地图行记录 |
| P12 | table | record_table | 澄清定稿 Q/C 记录行（题号/问题/定稿/状态） |
| P14 | table | record_table | 000270 日频序列节选行（日期/净值/日因子/基准收益率/累计） |
| P17 | table | record_table | PRD 公式汇总行（构成类型/计息/公式要点/适用） |
| P18 | chart | column_chart | 平台 12 分类技能数量对比 |
| P20 | table | comparison_matrix | 九技能×平台相关技能/机制差异 对比矩阵 |
| P23 | chart | grouped_bar_chart | 数字化引擎五阶段 AI 前后耗时对比 |

## VIII. Image Resource List

| Filename | Dimensions | Ratio | Purpose | Type | Image pattern | Crop Policy | Acquire Via | Status | Reference | text_policy | page_role |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| prototype-s1-benchmark-query.png | 1280×800 | 1.60 | P15 原型产物证据：基准查询高保真界面 | Screenshot | 右半证据面板完整展示查询屏（左菜单+查询区+数据表），左侧配用例流清单；截图保持完整不裁 | no-crop | user | Existing | 用户项目 ux-flows/mockups 实截（Playwright+http.server） | none | local |

## IX. Content Outline

### Part 0: 开场

#### Slide 01 - 封面：用 Skill 武装需求分析

- **Audience move**: 陌生/好奇 → 知道这是一次"能力地图+实战+平台对比+团队广告"的需求分析技能分享
- **Relationships**: 主标题与副标（GitHub Top3 × 基准实战 × 平台对比）为 parent；九技能接力缩略 motif 支撑主标题
- **Cover impact**: hook＝"需求返工的最大祸源是沉默假设——技能把它挡在开工之前"；composition＝左侧大字主标题+右侧九技能三段接力缩略图（问清楚→画成图→落下来）
- **Title**: 用 Skill 武装需求分析
- **Core message**: 技能把返工挡在开工之前
- **Content**: 主标题《用 Skill 武装需求分析》；副标"GitHub Top3 × 业绩比较基准实战 × 轻羽平台对比"；meta 行"需求分析条线内部分享 · 2026-12 · 30 min"；hook 句；接力 motif 三段标签

#### Slide 02 - 三大返工源与九技能地图

- **Audience move**: 以为返工是开发问题 → 认识到返工源于需求期"问不清/画不出/落不下"，并看到三域九技能对策地图
- **Relationships**: 三返工源（问不清/画不出/落不下）与三能力域（需求分析/业务建模/方案设计）为 contrast 对应；九技能 membership 于三域；域间 order 接力
- **Composition**: 上排三痛点卡 → 下排三域×Top3 地图（接力箭头）
- **Title**: 返工挡在开工之前：三域九技能地图
- **Core message**: 问不清→需求分析域、画不出→业务建模域、落不下→方案设计域，各 Top3 共九技能
- **Content**: 痛点三卡（沉默假设→开发期返工／流程数据靠感觉／口头共识隔周失忆）；三域地图：需求分析=grilling·requirements-grilling·product-manager-skill；业务建模=domain-modeling·process-mapper·database-designer；方案设计=brainstorming·speckit·mckinsey-consultant-11；议程四部分条

### Part 1: 三域 Top3

#### Slide 03 - 需求分析① grilling：问到没有暗区

- **Audience move**: 不知拷问机制 → 理解决策树/frontier 轮问与"查事实=AI、做决策=用户"分工
- **Relationships**: 轮问步骤 order（盘点已知→逐轮追问→收口）；每题与推荐答案 link；事实/假设/未定 contrast 三栏
- **Composition**: 左机制轮问时序、右分工铁律与提醒侧栏
- **Title**: grilling：每题带推荐答案，问到 frontier 清空
- **Core message**: 把沉默假设烤成显式决策记录；mattpocock/skills ★330k·已装
- **Content**: 大白话"像婚前盘问，点头摇头就行"；机制：决策树建模、每轮只问前沿、整批发出、答完外扩、清空收工；分工铁律：查事实派子代理、做决策归用户；提醒：不产出代码、共识前不动手、预留答题时间；实证预告：基准 47 题（Part2）

#### Slide 04 - 需求分析② 五分离契约 × 中文产品军师

- **Audience move**: 只知 grilling → 补齐 requirements-grilling 的"五分离+完成契约"与 product-manager-skill 的"三模式+三闸门"
- **Relationships**: 两技能 contrast 并列（左/右）；五分离五堆 membership；三模式与三闸门各自 order
- **Composition**: 左右双栏平行卡，同形同深度
- **Title**: requirements-grilling 管签字，product-manager-skill 管出稿
- **Core message**: 五分离让评审一眼看出拍脑袋；三闸门防 AI 顺着用户说
- **Content**: 左：五分离（事实/用户决策/硬约束/工作假设/未决）+完成契约"换任何实施者无需发明产品行为即可开工"+定位 specify 后 plan 前质检；右：三模式（引导式/材料直灌/最佳猜测）+三闸门（存在性校验/框架门抓方案偷渡/小缺口标注）+PRD/优先级/竞品/Mermaid/H5 一体机；提醒：广度卖点、单点深度移交 grilling/speckit

#### Slide 05 - 业务建模① domain-modeling：团队词典

- **Audience move**: 术语各说各话 → 理解 GLOSSARY+ADR 双资产与"冲突当场质疑"五动作
- **Relationships**: 术语表与 ADR 为 link 双资产；五动作 order；ADR 三条件 membership（缺一不写）
- **Composition**: 左双资产卡、右五动作+ADR 三条件侧栏
- **Title**: domain-modeling：同一个词只有一个意思
- **Core message**: 领域语言资产化，随做随写；mattpocock/skills ★330k·已装
- **Content**: 大白话"团队词典，冲突当场逮住"；GLOSSARY 词条带 Avoid 禁用叫法；ADR 三条件（难逆转+无上下文会困惑+真实权衡）；五动作（冲突质疑/模糊词锐化/边缘压测/代码交叉验证/即时写入）；实证：基准 VBA 黑话定死、产品画像"三层而非两层"ADR

#### Slide 06 - 业务建模② 流程 X 光 × 数据体检

- **Audience move**: 流程/数据靠感觉 → 理解 process-mapper 确定性三脚本与 database-designer 三工具流水线
- **Relationships**: 两技能 contrast 并列；process-mapper 三脚本 order（泳道→VA%→瓶颈）；database-designer 三工具 order（审查→索引→迁移）
- **Composition**: 左右双栏；各配一条"确定性"callout
- **Title**: process-mapper 掐表找堵点，database-designer 审表开方
- **Core message**: 结论由脚本算出，同一输入两次同答案；alirezarezvani/claude-skills ★30k
- **Content**: 左：三脚本（process_documenter 泳道／cycle_time VA% >25%健康 <10%废物密集／bottleneck 排名）+Goldratt 单点干预+须录 P50/P90；右：schema_analyzer 1NF–BCNF+ERD／index_optimizer 查询驱动／migration_generator expand-contract 零停机+回滚+"跑工具别手分析"+须录热点查询

#### Slide 07 - 方案设计① speckit：按图施工

- **Audience move**: 口头改需求 → 理解 SDD 命令链每步落盘、跨会话不丢上下文
- **Relationships**: 命令链 order（constitution→specify→clarify→plan→tasks→issues）；每步与落盘产物 link
- **Composition**: 横向命令链流程条+下方实证/提醒侧栏
- **Title**: speckit：一句话需求变成可销号的任务单
- **Core message**: 规格驱动开发事实标准；github/spec-kit ★151k·已装 v1.0.8
- **Content**: 大白话"盖楼先图纸，AI 按图施工，失忆图纸还在"；命令链六步每步落盘 specs/ git 可管；实证：净收入比例录入工单 #1–#7 闭环、跨周不衰减；提醒：不替代业务调研、clarify 别跳过

#### Slide 08 - 方案设计② 硬门禁 × 咨询包装

- **Audience move**: 以为 AI 可直接开工 → 理解 brainstorming HARD-GATE 与 mckinsey Dummy Page 方法论
- **Relationships**: 两技能 contrast 并列；HARD-GATE 与回放确认 link；mckinsey 三阶段 order
- **Composition**: 左右双栏；左硬门禁 callout、右三阶段八步条
- **Title**: brainstorming 没点头不准动手，mckinsey 先定结论再填数据
- **Core message**: 硬门禁消灭越权开工；Dummy Page 先骨架后数据
- **Content**: 左：HARD-GATE（获批前禁写代码/搭脚手架/装依赖）+回放确认 200–300 字+每条消息一个问题+"听起来同意不算同意"；obra/superpowers ★324k·已装 v7.0.0；右：假设驱动/MECE/Issue Tree/Dummy Page 三阶段 8 步+渐进披露省 70% 上下文+单轮 90–110 分钟排预算；fleurytian ★330

### Part 2: 业绩比较基准实战

#### Slide 09 - 幕封：一个 VBA 手工项目的统一计算之路

- **Audience move**: 进入实例 → 知道项目背景、三目标与监管时限
- **Relationships**: 现状（VBA 手工）与目标（统一计算披露）contrast；三目标 membership；监管链 order（行动方案→指引十六条→编报规则2号）
- **Composition**: 章节幕封：左背景+三目标、右监管时限大字
- **Title**: 业绩比较基准：从 VBA 手工到统一计算披露
- **Core message**: 三条业务目标＋2027-03-01 监管时限驱动全流程
- **Content**: 背景一句话（A股基金业绩数据更新靠 VBA 手工跑→统一计算与披露系统）；三目标（算基准收益率／估值系统取净值／推送官网+APP，2026-10-14）；监管链+2027-03-01 时限加粗；大字报预告 47题/十版/逐位吻合

#### Slide 10 - 七阶段流程总览

- **Audience move**: 看到散点技能 → 建立"阶段×skill×产物"的全流程地图
- **Relationships**: 八阶段 order（0接件→1拷问→2方案→3验算→4原型→5汇报→6PRD→7复盘）；每阶段与主力skill、产物 link
- **Composition**: 横贯流程条+阶段×skill×产物记录表
- **Title**: 七阶段全链路：每阶段都有落盘产物
- **Core message**: 隔月接手不丢线，靠的是每阶段落盘
- **Content**: 流程条 0–7；记录表行（阶段/主力skill/产物）；来源：docs/项目分析流程.md
- **Visualization**: table/record_table（stage-map）；Native-ready: stage-map=yes

#### Slide 11 - 阶段0 接件与解读

- **Audience move**: 以为读材料即可 → 理解宏提取/OCR 与"公式级逐页核查"教训
- **Relationships**: 旧工具xlsm与监管附件为 parallel 输入；术语基线条目 membership；教训与做法 link
- **Composition**: 左做法+术语表节选、右教训 callout
- **Title**: 阶段0：把 VBA 黑话与监管原文定成口径基线
- **Core message**: 权威源优先级＝监管原文>合同>业务定稿>系统现状；公式级必须逐页核查
- **Content**: 做法（oletools 提宏/openpyxl 读结构/扫描附件 OCR）；术语表节选（万份收益连乘/日因子/ACT360与365/每日再平衡/透传不重算）；教训卡（附件3连乘规则曾被总结漏掉→逐页核查）；来源：VBA解读.md

#### Slide 12 - 阶段1 需求拷问：47 题问穿口径

- **Audience move**: 看到清单 → 理解轮次推进与"定稿/挂账"处置纪律
- **Relationships**: 轮次 order（v0.1→v1.0→v1.1→合并定稿）；Q16 与 C 表为 parallel 证据；47题处置分布 membership
- **Composition**: 上轮次条+大字报处置分布、下 Q16 定稿行与 C 表节选双证据
- **Title**: 阶段1：47 题＝34确认/6关闭/5挂起/2部分确认/0待定
- **Core message**: 每题带推荐、过半"按推荐"；未定挂账写归口（开口仅 C1/C5）
- **Content**: 轮次条；大字报 34/6/5/2/0；Q16 定稿行（天数分时点：2026-07-01 前 ACT/360、起 ACT/365，跨切换日逐日计提自然分段）；C 表节选（C2/C3/C4/C6 已定夺带日期、C1/C5 开口带归口）；来源：澄清清单合并定稿.md
- **Visualization**: table/record_table（clarify-records）；Native-ready: clarify-records=yes

#### Slide 13 - 阶段2 方案撰写：十版迭代就地维护

- **Audience move**: 以为方案一次写完 → 理解每轮批复回写同一份、最新版就地维护
- **Relationships**: 版本 order（v2.0→v2.9）；八章骨架 membership；v2.9 公式与口径来源 link
- **Composition**: 上版本时间轴、下八章骨架条+v2.9 公式证据
- **Title**: 阶段2：v2.0→v2.9 十版迭代，每口径注定稿来源
- **Core message**: 不改口不散佚；现行 v2.9 除息参考价口径（2026-12-01）
- **Content**: 时间轴 v2.0首版→v2.1–2.5回写→v2.6回复→v2.7定稿→v2.8产品日历→v2.9除息参考价；八章骨架（背景→名字解释→现状→目标→改动点→流程→公式→功能设计）；v2.9 公式节选；纪律（就地维护/审核过的docx走unpack改XML pack保批注）
- **Mathematical content**: R(t) = \frac{NAV(t)}{NAV(t-1) - D(t)} - 1

#### Slide 14 - 阶段3 实盘验算：逐位吻合

- **Audience move**: 怀疑口径对错 → 看到 000270 真实产品逐日比对证据
- **Relationships**: Python 计算链与 Excel 公式链 link 同构；日频序列行 order 时间；hero 累计与序列 link
- **Composition**: 左 hero 数字+精度 callout、右日频序列节选表
- **Title**: 阶段3：000270 基准累计 57.2573% 逐位吻合
- **Core message**: 样例随方案口径同步；30 位精度靠 Python decimal（Excel 仅 15–17 位）
- **Content**: hero 57.2573%；序列节选（2019-10-11~2026-10-20 日期/1＋基准收益率/累计/基准收益率，v4 口径）；精度 callout（ROUND(,30) 名义30实际截断）；纪律（样例滞后=口径未验证）；来源：000270 日频序列 xlsx
- **Visualization**: table/record_table（daily-series）；Native-ready: daily-series=yes

#### Slide 15 - 阶段4 原型与 UX：双向同步

- **Audience move**: 以为原型是美工 → 理解用例流+线框+高保真与方案双向同步
- **Relationships**: 7用例流 membership；线框与高保真 contrast 双版；原型与方案 link 互引章节
- **Composition**: 左用例流 screen-map 清单、右原型实截图证据面板
- **Title**: 阶段4：16 屏线框+高保真，原型↔方案双向同步
- **Core message**: 原型不是美工，是口径的可视化验收
- **Content**: 7用例流（uc-001基准查询…uc-007行情维护）；16屏线框+高保真双版；实截图（s1 基准查询）；纪律（双向同步互引章节号）；来源：ux-flows/
- **Images**: prototype-s1-benchmark-query.png 右半证据面板完整不裁

#### Slide 16 - 阶段5 图示与汇报：叙事弧+定夺清单

- **Audience move**: 以为汇报是总结 → 理解钩子→定调→收束叙事弧与"必带请求定夺清单"
- **Relationships**: 叙事弧 order（钩子→定调→收束）；泳道图与叙事弧 parallel 产物；C6 与汇报会 link
- **Composition**: 左泳道图缩略、右叙事弧三段+定夺纪律 callout
- **Title**: 阶段5：钩子"10-08 单日 +7.798132%？"收束"逐位吻合"
- **Core message**: 汇报必带请求定夺清单（C6 就是汇报会后定夺的）
- **Content**: 泳道图（每日计算与披露流程）；叙事弧（钩子反差问题→定调 7类构成/8种日期情形→收束逐位吻合）；纪律（必带定夺清单）；来源：DummyPages md／ppt大纲-v1.md

#### Slide 17 - 阶段6–7 PRD 交接与复盘资产化

- **Audience move**: 以为项目做完就结束 → 理解 PRD 门禁拆票与题库/模板回填资产
- **Relationships**: PRD 与工单 order（归零才拆票）；题库九类 membership；回填与项目 link 只增不删
- **Composition**: 左 PRD 公式表节选、右题库回填+门禁 callout
- **Title**: 阶段6–7：PRD 开放问题归零才拆票，复盘回填题库
- **Core message**: 项目做完资产留下——下个项目启动即有弹药
- **Content**: PRD 公式表节选（7类构成×计息×公式要点×适用）；门禁（归零才拆票；speckit specify→plan→tasks→issues）；题库回填 9类40题（目标类开场先问、2026-11-30 候选五转正）；模板八章注来源只增不删；来源：PRD xlsx／需求拷问题库.md
- **Visualization**: table/record_table（prd-formula）；Native-ready: prd-formula=yes

### Part 3: 轻羽平台对比

#### Slide 18 - 幕封：平台不是空白

- **Audience move**: 以为平台无能力 → 看到 2469 技能 12 分类全景
- **Relationships**: 12分类 membership 于 2469 总数；三目标分类（需求管理/原型/系统设计）contrast 突出
- **Composition**: 章节幕封+hero 2469+分类柱状图
- **Title**: 轻羽技能广场：2469 技能 · 12 分类
- **Core message**: 对比目的不是"有没有"，是"同名同源吗、机制等价吗、缺口在哪"
- **Content**: hero 2469/12；分类柱状（需求管理377/系统设计200/原型与可视化63/测试质控192/代码管控186/文档提效131/其他1095…）；三目标分类高亮；来源：技能广场技能清单.xlsx Sheet1
- **Visualization**: chart/column_chart（category-counts）；Native-ready: category-counts=yes

#### Slide 19 - 同名核查：平台已吸收开源同源

- **Audience move**: 以为平台封闭 → 知道 brainstorming/archify/prototype 等已同源上架，ui-ux-pro-max 同名不同物
- **Relationships**: 同源清单 membership；ui-ux-pro-max 平台版与本地版 contrast；近亲 link
- **Composition**: 左同源✅清单、右同名不同物⚠️+近亲≈侧栏
- **Title**: 同名核查：brainstorming/archify/prototype 已上架，ui-ux-pro-max 同名不同物
- **Core message**: 平台已在吸收开源生态，但九技能中仅 brainstorming 同名上架
- **Content**: ✅同源（brainstorming 其他类 superpowers 原文／archify／prototype mattpocock 原文／image-to-code／excalidraw）；⚠️ui-ux-pro-max 平台=银行竞品分析、本地=设计智能；≈近亲（frontend-skill/文绘原型≈frontend-design、线框图生成≈ux-flow-designer）；来源：技能广场清单全量

#### Slide 20 - 三域对比：九技能×平台相关推荐

- **Audience move**: 知道有缺口 → 拿到每技能的平台替代/相关技能与机制差异
- **Relationships**: 九技能与平台相关技能 link 映射；每行机制差异 contrast；三域 membership
- **Composition**: 全宽对比矩阵（技能/域/平台相关/机制差异）
- **Title**: 三域对比：平台有相关技能，但机制不等价
- **Core message**: 平台强在知识库/模板/RAT 接口，弱在确定性机制与全链落盘
- **Content**: 矩阵九行（grilling→"京"益求精·一句话需求拷问/W6-1/需求分析与头脑风暴助手；requirements-grilling→RequirementAnalysis/需求智析01+04；product-manager→需求原型工坊/智能生成PRD/资深产品经理解决方案；domain-modeling→结构化业务知识抽取/document-extractor；process-mapper→图个明白/business-process-designer；database-designer→WHD22/WHD10-schema-reader/详细设计数据库评审；speckit→WHD00-design-planner/TechnicalDesign；brainstorming→同名已上架；mckinsey→ccb-fintech-ppt-skill）；每行机制差异一句；来源：技能广场清单
- **Visualization**: table/comparison_matrix（skill-platform-map）；Native-ready: skill-platform-map=yes

#### Slide 21 - 四缺口与建议

- **Audience move**: 看到对比 → 明确四个待补缺口与补装/组合建议
- **Relationships**: 四缺口 membership；每缺口与建议 link；平台×开源 contrast 互补
- **Composition**: 四缺口卡+下方组合拳 callout
- **Title**: 四缺口：确定性测算／SDD 全链／咨询方法论／ADR+硬门禁
- **Core message**: 优先补 process-mapper+database-designer；平台技能×开源技能互补不互斥
- **Content**: 四缺口（VA%/P50P90/瓶颈脚本／宪法→spec→clarify→plan→tasks→issues 销号／MECE/Issue Tree/Dummy Page／ADR 决策记录+HARD-GATE）；建议（优先补两脚本技能；speckit 思想借鉴 RAT 需求项；汇报 ccb-fintech 已够、方法论引 mckinsey）；组合拳 callout

### Part 4: 团队技能广告

#### Slide 22 - 幕封：本团队三技能

- **Audience move**: 进入广告 → 知道三技能定位与共同底色
- **Relationships**: 三技能 membership；共同底色（隐性经验显性化）parent
- **Composition**: 章节幕封+三卡总览
- **Title**: 本团队三技能：把隐性经验显性化
- **Core message**: 规则/模板/基线立住了，AI 才跑得动
- **Content**: 三卡（需求工程数字化引擎=全流程SOP／业务需求分析助理=工艺蒸馏+Wiki／AI产品工厂=参数提取）；均挂公司 AI 平台；共同底色句

#### Slide 23 - 需求工程数字化引擎：19→8 工作日

- **Audience move**: 听到名字 → 看到五阶段五关卡结构与量化成效
- **Relationships**: 五阶段 order×五关卡 link；基线库 parent 支撑；AI 前后耗时 contrast
- **Composition**: 上五阶段×五关卡结构条、下前后对比柱状+hero -58%
- **Title**: 数字化引擎：五阶段串行 SOP × 五道关卡，19→8 工作日
- **Core message**: 先把流程拆清楚再谈自动化；问题发现越早改起来越省
- **Content**: 五阶段（收集→调研→评估→设计→文档）×Gate①–⑤×基线库（原文/标准卡）；hero -58%（19→8）；新人 3–6月→2–3周；复用率>70%；澄清覆盖 70%→95%；样本（长护险60期给付14功能点跨4模块）；来源：案例-需求工程数字化引擎.md
- **Visualization**: chart/grouped_bar_chart（engine-before-after）；Native-ready: engine-before-after=yes

#### Slide 24 - 业务需求分析助理：工艺蒸馏+资产Wiki

- **Audience move**: 听到名字 → 理解三件套与反向验证三场景
- **Relationships**: 三件套 membership（工艺蒸馏/Wiki/脚本）；反向三场景 contrast；Wiki 两段式检索 order
- **Composition**: 三件套横排卡+下方反向验证三场景条
- **Title**: 需分助理：工艺蒸馏十九道工序 × 资产Wiki × 文档脚本
- **Core message**: 通用智能体把写文档成本降下来、把做判断成本留给人——这套技能反过来
- **Content**: 工艺蒸馏（五环节十九工序 Phase0–8、判定显性化/产出契约化/门禁脚本化）；资产Wiki（五类实体页+知识图谱、两段式检索替代RAG切片、证据回填带页面ID版本）；文档脚本（读得全/写得回/改得准）；反向三场景（不调技能→平均答案／不挂知识库→名称/结构/判定/关系四层失效／不载脚本→模板格式断裂）；来源：案例-保险需求分析助理.md

#### Slide 25 - AI 产品工厂：2–3 天→约 1 天

- **Audience move**: 听到名字 → 理解四模块分治+出处标注+回补不臆造
- **Relationships**: 流水线 order（提取→分类→生成→审核→填写）；四模块 membership；回补与不臆造 link
- **Composition**: 上流水线条+四模块标签、下 hero 耗时+回补 callout
- **Title**: 产品工厂：四模块分治，每字段带取值+出处，缺失显式回补
- **Core message**: AI 要知道什么时候说不知道；化整为零比一步到位可靠
- **Content**: 流水线五步；四模块（基础/运营/渠道/财务）；4类规格xlsx；05条款参数基准约束；回补机制（不臆造标待确认）；hero 2–3天→约1天；DDYL 10项缺失显式标注；来源：案例-AI产品工厂.md

### Part 5: 收束

#### Slide 26 - 行动建议与资源指引

- **Audience move**: 听完分享 → 拿到下个项目四条照做动作与资源入口
- **Relationships**: 四条行动 order；资源三入口 membership
- **Closing impact**: takeaway＝"问清楚、画成图、落下来——让技能替你把返工挡在开工之前"；composition＝四条行动编号列表+资源指引行+尾页金句
- **Title**: 下个项目照着用：四条行动＋资源指引
- **Core message**: 新需求先出澄清清单、定稿回写未定挂账、建表先定唯一键、每阶段落盘
- **Content**: 四条（①新需求先出澄清清单每题带推荐 ②定稿回写方案未定挂账写归口 ③建表先定唯一键与生效区间 ④每阶段落盘产物隔周不丢线）；资源指引（GitHub 九技能仓库／平台技能广场入口／团队三技能挂载位置）；尾页金句

## X. Speaker Notes Requirements

- **Generation**: enabled
- **Filename**: match each SVG filename under `notes/`
- **Content**: 每页 30 分钟主讲的讲解稿：开场钩子、机制解释、实例过渡、对比结论、广告要点；数字与事实忠实 sources/（47题处置34/6/5/2/0、C表开口C1/C5、v2.9、57.2573%、2469/12、19→8、2–3→1）；不引入素材外事实；示意样例口头标注"示意"
- **Total duration**: 30 分钟（26 页，约 1.1 分钟/页，幕封/收束略短）
- **Notes style**: conversational（教学耐心、signpost 过渡）
- **Presentation purpose**: 三维度九技能地图→基准七阶段实例→平台对比找缺口→团队三技能+行动建议