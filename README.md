<p align="center"><img src="assets/yueke-icon.png" width="64" height="64" alt="阅刻应用图标"></p>

<h1 align="center">阅刻 · Yueke Reading</h1>

<p align="center"><strong>在原文里理解、记录，在回顾时找得回去。</strong><br>面向深度阅读的 Android 应用 · 2.1 内测展示</p>

<p align="center">
  <a href="#完整需求">完整需求</a> ·
  <a href="#应用截图">15 张应用截图</a> ·
  <a href="#产品路线与验证">产品路线与验证</a> ·
  <a href="docs/diagrams.md">18 张产品图</a>
</p>

## 用户需求与产品目标

**读者想要什么。** 读到重点能随手记，读到难点能看懂依据，几天后能找到原文，准备分享时能把几本书的观点放在一起查证。

**阅刻优先做成什么。** 让读者从导入一本书开始，在正文保存一条想法，下次从笔记打开正确的段落。AI 问答和跨书复盘都沿用这条原文线索。

| 读者遇到的场景 | 阅刻提供的路径 |
| --- | --- |
| 正在读，不想为记一句话切去别的应用 | 长按选段，原地划线、写想法或做书摘，保存时一并保留出处。 |
| 遇到难懂的说法，想知道作者在这段里讲什么 | 就着选区看解释，或追问本书。回答给出可以打开核对的来源。 |
| 几天后只记得关键词，或者想比较两本书 | 按书、章节和标签找笔记，从笔记或跨书主题打开各自的原文。 |

## 完整需求

| 功能与状态 | 产品方案 | 验收条件 |
| --- | --- | --- |
| **本地导入** · 已实现 | 导入 TXT、EPUB，读取书名、章节和可用封面，保留导入结果。 | 导入成功后能从书架打开正文，按目录进入正确章节。失败可查、可重试。 |
| **书架与书籍详情** · 已实现 | 展示书籍、阅读状态、进度和目录，提供继续阅读入口。 | 重新打开同一本书，可以找回上次阅读位置。 |
| **阅读器** · 已实现 | 滚动阅读、切换章节、使用书签，调整主题、字号、行距和亮度。 | 切章后能继续阅读，重新进入时保留阅读偏好。 |
| **选区与划线** · 已实现 | 正文长按选段，选择划线样式，或进入想法、书摘及解释。 | 保存后正文显示标记，之后可以查看对应原文。 |
| **笔记** · 已实现 | 保存想法、摘录和 AI 回答，支持关键词、书籍、标签和时间筛选，支持删除和恢复。 | 能找到已保存的记录并查看出处，删除后可以从回收站恢复。 |
| **原文定位** · 已实现 | 记录书籍、章节、段落位置和摘录。从笔记详情发起回源。 | 优先打开来源段落，精确定位失效时打开对应章节。 |
| **AI 段落解释** · 内测验证 | 用选段与附近内容解释当前问题，支持追问和主动保存。 | 能看到解释与可用依据。服务异常时有提示，读者仍可继续阅读和记录。 |
| **问本书与 AI 导读** · 内测验证 | 在单书范围提问、续问和回看对话，查看导读和知识点。 | 能回看记录并核对可用来源，上下文不足时看到相应说明。 |
| **单书与笔记图谱** · 已实现 | 用笔记和标签组织概念，展开节点查看相关记录。 | 从相关节点找到笔记或知识点，打开对应书籍的来源。 |
| **跨书主题** · 内测验证 | 将多本书中的共同线索按主题组织，查看观点、笔记和轻量摘要。 | 从一个主题可以打开至少两本书各自的材料和原文。 |
| **账号与云同步** · 内测验证 | 登录后同步阅读进度、笔记、划线、已导入书籍和设置。 | 数据先在本地保存，联网后同步。重试时旧记录不会覆盖删除状态。 |
| **内测反馈** · 已实现 | 在应用内提交反馈并显示处理结果。 | 读者能提交遇到的问题，并看到提交成功或失败。 |

「已实现」表示已有对应功能。「内测验证」表示已有实现，仍需验证真实使用场景。

### 质量要求

| 场景 | 必须验证的表现 |
| --- | --- |
| 无网或 AI 异常 | 已导入的书能继续阅读，划线和笔记仍可保存，AI 状态和下一步操作清楚。 |
| 段落重排或重复摘录 | 分别检查精确命中、章节回退和来源不可用。 |
| 大书和大量笔记 | 检查导入内存峰值、正文打开时间和笔记列表滚动表现。 |
| 双设备修改、删除和重试 | 核对两端最终结果，确认旧记录不会被错误恢复。 |
| 覆盖安装 | 已导入的书、笔记和阅读进度在升级后仍可使用。 |

## 应用截图

以下 15 张来自运行中的阅刻 2.1。示例书、演示账号与 AI 回答来自本地测试环境。点击任意截图查看原图。

### 从导入到开读

| 导入成功 | 书架与阅读进度 | 书籍详情与目录 |
| :---: | :---: | :---: |
| <a href="screenshots/android/06-import-complete.png"><img width="202" src="screenshots/android/06-import-complete.png" alt="导入完成，提供开始阅读与详情入口"></a> | <a href="screenshots/android/07-bookshelf.png"><img width="202" src="screenshots/android/07-bookshelf.png" alt="书架展示三本示例书及各自的阅读进度"></a> | <a href="screenshots/android/10-book-detail.png"><img width="202" src="screenshots/android/10-book-detail.png" alt="单本书的简介、进度、AI 入口与章节目录"></a> |

### 在正文里操作

| 阅读正文 | 切换章节 | 长按选区 |
| :---: | :---: | :---: |
| <a href="screenshots/android/13-reader.png"><img width="202" src="screenshots/android/13-reader.png" alt="全屏阅读正文，显示书籍章节与页码"></a> | <a href="screenshots/android/16-reader-contents.png"><img width="202" src="screenshots/android/16-reader-contents.png" alt="在正文上打开目录，显示当前章节和进度"></a> | <a href="screenshots/android/17-text-selection.png"><img width="202" src="screenshots/android/17-text-selection.png" alt="长按选段，打开划线、想法、分享书摘和解释菜单"></a> |

### 从想法回到原文

| 在正文写想法 | 笔记详情 | 回到原文 |
| :---: | :---: | :---: |
| <a href="screenshots/android/19-note-editor.png"><img width="202" src="screenshots/android/19-note-editor.png" alt="在正文底部写下读书想法并保留引用"></a> | <a href="screenshots/android/33-note-detail.png"><img width="202" src="screenshots/android/33-note-detail.png" alt="笔记详情中的摘录、标签、关联知识点与回到原文入口"></a> | <a href="screenshots/android/34-return-to-source.png"><img width="202" src="screenshots/android/34-return-to-source.png" alt="从笔记打开原章节，突出显示对应段落"></a> |

### 用 AI 辅助理解

| 选段解释 | 带依据的问书回答 | 单书导读 |
| :---: | :---: | :---: |
| <a href="screenshots/android/21-ai-explain.png"><img width="202" src="screenshots/android/21-ai-explain.png" alt="段落解释在正文内展示解读、原文参考和保存入口"></a> | <a href="screenshots/android/23-ask-answer.png"><img width="202" src="screenshots/android/23-ask-answer.png" alt="问本书回答展示依据，支持跳回相关原文"></a> | <a href="screenshots/android/11-ai-guide.png"><img width="202" src="screenshots/android/11-ai-guide.png" alt="导读展示书籍主线和章节中的核心观点"></a> |

### 用图谱做专题回顾

| 笔记图谱 | 知识点详情 | 跨书观点与出处 |
| :---: | :---: | :---: |
| <a href="screenshots/android/52-notes-graph.png"><img width="202" src="screenshots/android/52-notes-graph.png" alt="笔记图谱按划线、想法、摘录和 AI 解释组织记录"></a> | <a href="screenshots/android/56-knowledge-detail.png"><img width="202" src="screenshots/android/56-knowledge-detail.png" alt="知识点图谱节点展开后展示核心观点和关联章节"></a> | <a href="screenshots/android/60-cross-book-source.png"><img width="202" src="screenshots/android/60-cross-book-source.png" alt="跨书主题详情展示两本书的来源和原文入口"></a> |

账号、导入历史、阅读设置、回收站等其他页面收录在完整图集。[全部 48 张 Android 截图](docs/screenshots.md)

## 产品路线与验证

[![从导入、选段、保存到回到原文的产品闭环](diagrams/04-product-loop.png)](docs/product-case.md)

1. **先验收单书闭环。** 从导入开始，检查首次阅读、保存和正确回源，优先修复数据丢失和错误跳转。
2. **再验证理解和复盘。** 核对 AI 回答是否带可打开的依据、服务失败时能否接着读，以及跨书观点能否回到各自来源。
3. **扩大内测前处理规模和冲突。** 测量大文件和长列表的表现，验证增量同步、双设备编辑及删除重试，记录真实 AI 的延迟与失败率。

拟用**每周完成笔记回源的读者数**衡量笔记是否被再次使用。观察「导入成功 → 首次阅读 → 首次保存 → 首次回源」漏斗，分别记录导入失败率、AI 不可恢复错误率和段落定位准确率。[交付与验收](docs/delivery.md) · [设计取舍](docs/design.md)

## 项目讲解

从「准备读书分享，却找不到一条摘录的上下文」讲起。先用选区和笔记详情演示怎样保留出处，再用回源流程和跨书图谱说明这条记录之后怎样被找到、核对和复用。[用户旅程](diagrams/01-user-journey.png) · [回源决策](diagrams/09-source-resolution.png) · [完整产品案例](docs/product-case.md)

本仓库收录阅刻的产品需求、方案、流程图与界面截图。应用源码保存在私有仓库。
