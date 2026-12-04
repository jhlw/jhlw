# 九个 Skill 大白话图解：问清、画图、落盘 {#skills-plain}

把一次需求分析想成装修房子：先问清要什么，再画图，最后开工。九个 skill 就是三班人马：问诊台把话问清，绘图桌把业务画成图，验收钳把方案落成文档。五个已装好，三个装上就能用。

- 问不清就开工，返工最多。brainstorming 和 grilling 专治这一条。
- 图比感觉牢靠。process-mapper 用脚本算出流程堵在哪，两次跑出同一答案。[](source:alirezarezvani)
- 落盘才不丢。speckit 把需求变成规格和任务单，隔周接着干不衰减。[](source:speckit)
- 结论要包装。mckinsey-consultant 把分析做成一本咨询级汇报 PPT。[](source:fleurytian)

@answer scope="方案设计 / 业务建模 / 需求分析三域 Top3，共 9 个 skill；细节版见同目录 Word 报告；2026-11-23 调研"
@meta locale=zh-CN style=clean

@source speckit title="github/spec-kit（speckit 命令链）" url=https://github.com/github/spec-kit
@source superpowers title="obra/superpowers（brainstorming 硬门禁）" url=https://github.com/obra/superpowers
@source alirezarezvani title="alirezarezvani/claude-skills（process-mapper、database-designer）" url=https://github.com/alirezarezvani/claude-skills
@source fleurytian title="fleurytian/awesome-claude-skills（mckinsey-consultant-11）" url=https://github.com/fleurytian/awesome-claude-skills

## 先认人：九个 skill 各像谁？{#who}

| Skill | 像谁 | 一句话干什么 | 状态 |
| --- | --- | --- | --- |
| brainstorming | 上门量房的设计师 | 问完"几口人住、做饭多不多"才动锤子 {good:已装} | 已装 |
| grilling | 较真的老友 | 连环追问"预算多少？超了怎么办？"问到没有暗区 {good:已装} | 已装 |
| requirements-grilling | 动工前的签字单 | 事实、假设、没定的分开列，签完字才开工 | 待装 |
| product-manager-skill | 贴身产品军师 | 给材料就出 PRD；没证据的需求不给评分 | 待装 |
| domain-modeling | 项目黑话词典 | "赎回"到底是啥，白纸黑字，全员一个叫法 {good:已装} | 已装 |
| process-mapper | 流程 X 光机 | 哪里在干活、哪里在排队，一眼看出堵点 | 待装 |
| database-designer | 柜子设计师 | 抽屉怎么分、放什么、贴什么标签，动锯前先审图 | 待装 |
| speckit | 盖楼图纸流程 | 立规矩、画图、答疑、出施工单，一步一落盘 {good:已装} | 已装 |
| mckinsey-consultant-11 | 请来的咨询顾问 | 先猜答案再找证据，最后出一本汇报 PPT | 待装 |

## 全流程：一次需求怎么接力？{#relay}

@workflow id=skill-relay title="九个 skill 的接力顺序"
| lane ask | 问清楚 |
| lane draw | 画成图 |
| lane build | 落成文档 |
| ask | 聊透需求 | frontend | ask |
| grill | 连环追问 | security | ask |
| model | 统一词·画流程 | database | draw |
| spec | 规格→任务 | backend | build |
| deck | 汇报成册 | cloud | build |
| ask > grill | 问完再烤 |
| grill > model | 共识成型 |
| model > spec | 图定开工 |
| spec > deck | 结论上会 |

@prose id=relay-map
| 五步走完，需求从一句话变成可开工的任务加一本汇报材料。这张图是地图，下面三块是放大镜。 |
| 问的路放大在[第 3 块](block:grill-map)，画的路放大在[第 4 块](block:model-map)，落盘与汇报放大在[第 5 块](block:design-map)。三块按接力顺序排，顺着读就是流程本身。 |

## 需求分析：问到没有暗区 {#grill}

@sequence id=grill-loop title="grilling：轮问到没有暗区"
| actor ai | AI | backend |
| actor biz | 业务方 | frontend |
| actor sub | 子代理 | backend |
| phase | 盘点已知 |
| ai | sub | 去环境里查事实 |
| sub | ai | 事实回报 | return |
| ai | biz | 事实、假设、未定分三栏汇报 |
| phase | 逐轮追问 |
| ai | biz | 列题一批，每题带推荐答案 |
| biz | ai | 逐题批复：按推荐或改 |
| ai | biz | 缺口补题，二次追问 |
| biz | ai | 二次补答，口径钉死 |
| phase | 收口 |
| ai | biz | 决策记录 ＋ C1–C6 挂账 |

@prose id=grill-map
| 本块放大接力图的『问清楚』段（[返回地图](block:relay-map)）。 |

grilling 把需求想成一棵问题树：每轮只问"现在能问的"，每题附推荐答案，答"是"就采纳。能自己查的事它去查，不拿去烦用户；该用户拍板的事，一题不落。树问空了才收工，产出一份决策记录。另两个 skill 是它的左右手：

- requirements-grilling 管签字：事实、假设、没定的事分三栏列清，签完才准开工。
- product-manager-skill 管出稿：材料齐就直接出 PRD，材料缺就边问边出草稿。
- 它认死理：没证据的需求，不给评分。

## 业务建模：词、流程、数据 {#model}

@workflow id=model-pipeline title="建模三步：词、流程、数据"
| glossary | 统一叫法 | frontend |
| process | 流程找堵点 | backend |
| data | 数据定结构 | database |
| glossary > process | 话一致 |
| process > data | 堵点清 |

@prose id=model-map
| 本块放大接力图的『画成图』段（[返回地图](block:relay-map)），三步各管一摊。 |

第一步 domain-modeling 编词典：谁的用词和词典冲突，当场叫停。第二步 process-mapper 拍 X 光：把流程录进表，脚本画出泳道图，算出增值比和堵点排名。第三步 database-designer 审数据：查范式、补约束、给高频查询配索引。

@callout id=deterministic level=note title="为什么说它不靠感觉"
process-mapper 的结论由脚本算出：同一份输入，两次跑出同一答案。模型只负责录入和解读。

## 方案设计：从一句话到任务单 {#design}

@workflow id=speckit-chain title="speckit：一句话需求怎么变成任务单"
| lane rule | 立规矩 |
| lane write | 写规格 |
| lane split | 拆活 |
| const | 项目宪法 | security | rule |
| specify | 生成 spec | backend | write |
| clarify | 答疑回填 | frontend | write |
| plan | 技术方案 | backend | write |
| tasks | 任务清单 | database | split |
| issues | 转 Issues | cloud | split |
| const > specify | 先立后写 |
| specify > clarify | 有问必答 |
| clarify > plan | 边界钉死 |
| plan > tasks | 方案拆条 |
| tasks > issues | 逐张销号 |

@prose id=design-map
| 本块放大接力图的『落成文档』段（[返回地图](block:relay-map)）。 |

speckit 像盖楼：宪法是物业规则，spec 是图纸，clarify 是图纸会审，plan 是施工组织设计，tasks 是工单。每步都落成文件，隔周接着干不丢线。brainstorming 守在链条最前面，它有一条硬规矩：用户没点头，一行代码都不准写。[](source:superpowers)

@callout id=hard-gate level=note title="硬门禁（HARD-GATE）"
没获用户批准的完整描述，禁止写产品代码、禁止搭脚手架、禁止装依赖。"听起来同意了"不算同意。

## 装机清单 {#install}

五个已装：brainstorming、grilling、domain-modeling（mattpocock 与 superpowers 系列）、speckit 全链。三个待装，都装用户级 `~/.claude/skills/`：

- [ ] 补装 mckinsey-consultant-11：方案加汇报一条龙
- [ ] 补装 process-mapper：流程拍 X 光找堵点
- [ ] 补装 product-manager-skill：PRD 军师，中文原生
