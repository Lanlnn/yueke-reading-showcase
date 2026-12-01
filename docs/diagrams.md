# 产品图集

[项目首页](../README.md) · [完整产品案例](product-case.md) · [Android 截图](screenshots.md)

18 张流程图、时序图、决策图和产品分析图，覆盖需求、交互方案与交付验证。点击查看原图。

[用户需求与产品定义](#用户需求与产品定义) · [导入阅读与记录](#导入阅读与记录) · [AI 辅助阅读](#ai-辅助阅读) · [图谱与复盘](#图谱与复盘) · [交付验收与度量](#交付验收与度量)

## 用户需求与产品定义

从需求假设到第一版的交付范围。

| 01 · 用户旅程 | 02 · 场景与目标 |
| :---: | :---: |
| <a href="../diagrams/01-user-journey.png"><img src="../diagrams/01-user-journey.png" alt="导入、阅读、记录和回顾时，读者的目标、摩擦与观察信号" width="450"></a> | <a href="../diagrams/02-user-scenarios.png"><img src="../diagrams/02-user-scenarios.png" alt="深度阅读、学习理解和专题回顾的触发、期望与观察任务" width="450"></a> |

| 03 · 需求优先级 | 04 · 核心产品闭环 |
| :---: | :---: |
| <a href="../diagrams/03-priority.png"><img src="../diagrams/03-priority.png" alt="按基础闭环和依赖复杂度梳理优先级" width="450"></a> | <a href="../diagrams/04-product-loop.png"><img src="../diagrams/04-product-loop.png" alt="导入、选段、保存、找笔记、回到原文的完整闭环" width="450"></a> |

## 导入阅读与记录

说明阅读入口如何组织、笔记怎样保存，以及找不到准确段落时的处理。

| 05 · 信息架构 | 06 · 本地导入流程 |
| :---: | :---: |
| <a href="../diagrams/05-information-architecture.png"><img src="../diagrams/05-information-architecture.png" alt="书架、笔记、图谱、我的四个导航入口和页面" width="450"></a> | <a href="../diagrams/06-import-flow.png"><img src="../diagrams/06-import-flow.png" alt="文件读取、保存、开始阅读，以及失败后重试的分支" width="450"></a> |

| 07 · 选区交互流程 | 08 · 保存想法时序 |
| :---: | :---: |
| <a href="../diagrams/07-reader-actions.png"><img src="../diagrams/07-reader-actions.png" alt="从正文选区进入划线、想法、摘录和 AI" width="450"></a> | <a href="../diagrams/08-note-sequence.png"><img src="../diagrams/08-note-sequence.png" alt="读者、阅读器、本地存储和笔记列表之间的保存时序" width="450"></a> |

**09 · 回到原文决策**

<a href="../diagrams/09-source-resolution.png"><img src="../diagrams/09-source-resolution.png" alt="按段落精确命中、章节回退和来源不可用分流" width="450"></a>

## AI 辅助阅读

分别展示段落解释、单书追问和书籍分析何时介入，以及失败时怎么继续。

| 10 · 段落解释时序 | 11 · 问本书时序 |
| :---: | :---: |
| <a href="../diagrams/10-ai-explain-sequence.png"><img src="../diagrams/10-ai-explain-sequence.png" alt="选区请求、展示依据、保存和请求失败的替代路径" width="450"></a> | <a href="../diagrams/11-ask-book-sequence.png"><img src="../diagrams/11-ask-book-sequence.png" alt="检索可用书内材料、生成回答、跳回原文和保存" width="450"></a> |

**12 · 单书分析状态**

<a href="../diagrams/12-ai-analysis-states.png"><img src="../diagrams/12-ai-analysis-states.png" alt="等待分析、分析中、完成及失败时的页面状态" width="450"></a>

## 图谱与复盘

把笔记和分析结果组织成带出处的材料，支持从单书进入跨书主题。

| 13 · 知识图谱数据流 | 14 · 跨书复盘流程 |
| :---: | :---: |
| <a href="../diagrams/13-graph-pipeline.png"><img src="../diagrams/13-graph-pipeline.png" alt="个人记录和 AI 分析如何形成两类图谱入口" width="450"></a> | <a href="../diagrams/14-cross-book-flow.png"><img src="../diagrams/14-cross-book-flow.png" alt="选择共同主题、展开节点并查看不同书籍的原文" width="450"></a> |

## 交付验收与度量

交付门槛、失败恢复和指标用于后续内测验证。

| 15 · 本地写入与同步时序 | 16 · 分阶段验收 |
| :---: | :---: |
| <a href="../diagrams/15-sync-sequence.png"><img src="../diagrams/15-sync-sequence.png" alt="先向读者确认本地保存，再处理云端更新和删除状态" width="450"></a> | <a href="../diagrams/16-release-gates.png"><img src="../diagrams/16-release-gates.png" alt="基础阅读闭环、理解与复盘、扩大内测的验收条件" width="450"></a> |

| 17 · 回源指标树 | 18 · 内测反馈流程 |
| :---: | :---: |
| <a href="../diagrams/17-metric-tree.png"><img src="../diagrams/17-metric-tree.png" alt="每周完成笔记回源的读者数、诊断漏斗与质量护栏" width="450"></a> | <a href="../diagrams/18-feedback-loop.png"><img src="../diagrams/18-feedback-loop.png" alt="从记录问题、复现、分级到修复和复测" width="450"></a> |
