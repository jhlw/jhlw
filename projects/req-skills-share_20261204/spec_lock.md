<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- viewBox: 0 0 1280 720
- format: ppt169

## communication
- primary_language: zh-CN
- audience: 公司其他做需求分析的同事（熟悉业务与行内流程，不熟悉 GitHub skill 生态与团队技能挂载位置）
- objective: 让同事按三能力维度选技能、照七阶段流程启动新项目并每阶段落盘、认清平台已有能力与四缺口、知道团队三技能挂载位置
- core_message: 问清楚、画成图、落下来——技能把返工挡在开工之前；平台四缺口（确定性测算/SDD全链/咨询方法论/ADR+硬门禁）待补
- consumption_mode: balanced

## mode
- mode: custom
- mode_references: instructional
- mode_behavior: 以 instructional 为唯一骨架：先分解三能力域九技能、再循序七阶段流程、兄弟概念平行展开；每页一个教学步、抽象机制配基准项目实例；标题陈述本页教会什么、页间 signpost 衔接；对比与广告仍服从先结论后证据的教学顺序。

## visual_style
- visual_style: custom
- visual_style_references: data-journalism
- visual_style_behavior: 由 data-journalism 负责出版级密度：多栏网格承载小图表与数据表、编辑侧栏与 pull-stat、发丝分隔线、hero 数字、贯穿来源/脚注行；图表作页面脊柱；数字按语义着色（确认/挂账/风险/焦点）；扁平出版质感无 glow 无装饰阴影；银行蓝橙克制场色、橙只标点关键数字与风险。

## colors
- background: #FFFFFF
- secondary_bg: #F4F7FB
- primary: #003366
- accent: #F08300
- secondary_accent: #2E75B6
- body_text: #212A35
- secondary_text: #5A6B7E
- divider: #D5DEE8

## typography
- font_family: Microsoft YaHei, Arial, sans-serif
- title_family: Microsoft YaHei, Arial, sans-serif
- body_family: Microsoft YaHei, Arial, sans-serif
- data_family: Consolas, Microsoft YaHei, monospace
- body: 24
- title: 40
- subtitle: 30
- lead: 28
- annotation: 18
- footnote: 16
- data: 22
- display: 84
- chapter: 48
- cover: 68

## icons
- library: tabler-outline
- stroke_width: 2
- inventory: tabler-outline/message-question, tabler-outline/book, tabler-outline/chart-bar, tabler-outline/database, tabler-outline/file-text, tabler-outline/bulb, tabler-outline/presentation, tabler-outline/list-check, tabler-outline/search, tabler-outline/users, tabler-outline/alert-triangle, tabler-outline/check, tabler-outline/arrow-right, tabler-outline/clock, tabler-outline/shield, tabler-outline/git-branch, tabler-outline/target, tabler-outline/tool, tabler-outline/stack, tabler-outline/send

## page_rhythm
- P01: anchor
- P02: dense
- P03: dense
- P04: dense
- P05: dense
- P06: dense
- P07: dense
- P08: dense
- P09: anchor
- P10: dense
- P11: dense
- P12: dense
- P13: dense
- P14: dense
- P15: breathing
- P16: dense
- P17: dense
- P18: anchor
- P19: dense
- P20: dense
- P21: dense
- P22: anchor
- P23: dense
- P24: dense
- P25: dense
- P26: anchor

## pptx_structure
- mode: flat

## images
- p15: images/prototype-s1-benchmark-query.png | source=user | crop=no-crop

## page_visualizations
- P10: table/record_table
- P12: table/record_table
- P14: table/record_table
- P17: table/record_table
- P18: chart/column_chart
- P20: table/comparison_matrix
- P23: chart/grouped_bar_chart

## forbidden
- `mask`, `<style>`, `class`, external CSS, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<set>`, `<script>` / event attributes, `<iframe>`
- HTML named entities in text; write typography as raw Unicode and escape XML reserved characters