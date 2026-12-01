<h1 align="center">阅刻 · Yueke Reading</h1>

<p align="center"><strong>在阅读现场记录和理解，回顾时沿着笔记找到原文。</strong></p>

<p align="center">Android 深度阅读应用 · 2.1 内测展示</p>

<p align="center">
  <a href="docs/product-case.md">产品案例</a> ·
  <a href="docs/diagrams.md">18 张产品图</a> ·
  <a href="docs/screenshots.md">48 张 App 截图</a> ·
  <a href="docs/requirements.md">功能需求</a>
</p>

<p align="center">
  <a href="screenshots/android/17-text-selection.png"><img src="screenshots/android/17-text-selection.png" width="216" alt="在正文选区内划线、写想法或问 AI"></a>
  <a href="screenshots/android/33-note-detail.png"><img src="screenshots/android/33-note-detail.png" width="216" alt="笔记详情保留原文与出处，可回到原文"></a>
  <a href="screenshots/android/60-cross-book-source.png"><img src="screenshots/android/60-cross-book-source.png" width="216" alt="从跨书主题核对两本书的具体出处"></a>
</p>

## 用户为什么需要阅刻

阅刻面向会研读非虚构书、教材或专业资料的 Android 读者。读者遇到难懂的段落时，需要留在当前上下文里理解它。之后要引用一条笔记时，又需要确认作者在什么条件下说过这句话。我们把「保留出处、之后找得回」作为笔记的一部分。

| 用户任务 | 遇到什么问题 | 我们怎么实现 |
| --- | --- | --- |
| 边读边记 | 记想法时切出正文，回来还要重新找位置 | 用选区工具栏承接划线、想法和书摘，保存时自动附上引用 |
| 理解一段话 | 单独提问要重述上下文，也难判断回答依据 | 用选区和附近段落解释，可继续问本书，展示原文依据与可用范围 |
| 回顾或引用 | 只记得摘录或关键词，找不到前后文 | 按书、章节或条件找笔记，再回到对应段落，必要时退回来源章节 |
| 比较两本书 | 笔记彼此分散，整理主题时容易丢掉出处 | 在跨书主题下展开观点、记录和各自的原文 |

[目标读者、触发场景、优先级和待验证假设](docs/customer-needs.md)

## 产品怎样实现

[![阅刻核心闭环，从导入、选段和保存到回到原文](diagrams/04-product-loop.png)](docs/product-case.md)

- **先交付一次能完成的阅读任务。** 从书架进正文，在选区留一条记录，之后从笔记回到原文。以这条路径决定基础版本需要哪些页面和数据。[导入、选区与回源流程](docs/diagrams.md#导入阅读与记录)
- **让 AI 提供可以核对的辅助。** 段落解释留在阅读现场，长问题进入问书。解释和答案由读者选择是否存为笔记，服务不可用时可以继续阅读和记录。[AI 解释与问书时序](docs/diagrams.md#ai-辅助阅读)
- **有了带出处的笔记，再组织多书材料。** 单书、笔记和 AI 知识点各有入口。跨书视图按主题串联，观点节点可以回到各书的来源。[图谱数据流与跨书复盘](docs/diagrams.md#图谱与复盘)

## 如何判断方案有效

用**每周完成笔记回源的读者数**检验记录有没有被再次使用。用「导入成功 → 首次阅读 → 首次保存 → 首次回源」排查任务在哪一步中断，另看导入失败、AI 不可恢复错误和段落定位准确率。

目前发布的是 2.1 内测界面与演示路径。截图用示例书、独立账号和本地测试服务采集。指标、异常用例和阶段门槛列在交付文档里，供后续验证。[交付与验收](docs/delivery.md) · [设计取舍](docs/design.md)

## 项目讲解

1. **需求。** 用旅程图指出「记录时中断」和「回看时丢了出处」这两个时刻。[用户旅程](diagrams/01-user-journey.png)
2. **方案。** 用选区、笔记详情和回源联动，演示为什么保存一条笔记需要保留原文位置。[回源决策](diagrams/09-source-resolution.png) · [回到原文截图](screenshots/android/34-return-to-source.png)
3. **取舍与验证。** 解释为什么先验证单书任务，再加入 AI 和跨书复盘。说明如何用完成信号、异常用例和指标判断下一轮改什么。[版本门槛](diagrams/16-release-gates.png) · [指标树](diagrams/17-metric-tree.png)

本仓库收录阅刻的产品设计、功能需求、流程图与界面截图。应用源码保存在私有仓库。
