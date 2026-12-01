<p align="center"><img src="assets/yueke-icon.png" width="64" height="64" alt="阅刻应用图标"></p>

<h1 align="center">阅刻 · Yueke Reading</h1>

<p align="center"><strong>边读边记，回顾时找到原文。</strong><br>Android 深度阅读应用 · 2.1 内测版</p>

<p align="center">
  <a href="#目前已交付">目前已交付</a> ·
  <a href="#完整需求">完整需求</a> ·
  <a href="#应用截图">15 张应用截图</a> ·
  <a href="#技术路线">技术路线</a> ·
  <a href="#合作与内推">合作与内推</a>
</p>

## 用户需求与产品目标

**读者想要**在正文里记重点、理解难点，之后按笔记找回出处，必要时对照几本书的观点。

**阅刻先做成**一条路径。导入一本书，在正文写下想法，再从笔记回到原段落。

## 目前已交付

| 交付项 | 当前结果 |
| --- | --- |
| Android 2.1 | 已产出签名 APK，完成签名校验与模拟器安装。 |
| 阅读与复盘 | 已走通导入、阅读、划线、记笔记、回到原文及跨书查出处。 |
| 后端与 AI | 内测后端已在本地运行，保留部署包。已走通选段解释、单书问答和导读。 |

演示使用模拟器、示例书和固定 AI 回答。[验收记录与范围](docs/delivery.md)

## 完整需求

| 功能 | 实现方式与验收 | 状态 |
| --- | --- | --- |
| 本地导入 | 导入 TXT / EPUB。成功能打开正文，失败可查、可重试。 | 已实现 |
| 书架与详情 | 展示进度、状态和目录。重新打开能继续阅读。 | 已实现 |
| 阅读器 | 翻页、换章、书签、排版和主题。重开保留偏好。 | 已实现 |
| 选区与划线 | 长按查看操作，划线后能在正文回看标记。 | 已实现 |
| 笔记 | 保存想法、书摘和 AI 解释。可筛选、删除、恢复。 | 已实现 |
| 原文定位 | 保存书、章、段落和摘录。优先命中段落，可退回章节。 | 已实现 |
| AI 段落解释 | 就选区提问、追问和保存。能核对出处，失败后可继续读。 | 内测 |
| 问书与导读 | 同书续问、查看导读和知识点。保留对话及可用依据。 | 内测 |
| 单书与笔记图谱 | 展开概念和笔记节点，打开对应原文。 | 已实现 |
| 跨书主题 | 在同一主题下对照观点、笔记和摘要，分别打开各书出处。 | 内测 |
| 账号与同步 | 登录后同步书籍、进度、笔记、划线和偏好。本地先保存。 | 内测 |
| 内测反馈 | 在应用内提交问题，看到成功或失败。 | 已实现 |

### 质量要求

- **断网和 AI 异常。** 已导入的书、划线和笔记仍可使用。
- **重复摘录。** 核对定位是否正确，必要时退回原章节。
- **大书和长列表。** 测导入内存、开书耗时和滚动表现。
- **同步与覆盖安装。** 核对双设备编辑、删除后的结果，以及升级后的书籍、笔记和进度。

[详细验收条件](docs/requirements.md)

## 应用截图

阅刻 2.1 实际界面。点击截图查看原图。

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

[全部 48 张 Android 截图](docs/screenshots.md)

## 技术路线

![阅刻的 Android 客户端、本地存储、后端与 AI](assets/technical-route.png)

| 关键实现 | 技术选择 |
| --- | --- |
| 阅读和保存 | Kotlin + Jetpack Compose。Room 保存书籍与笔记，DataStore 保存偏好。 |
| 回到原文 | 用书籍、章节、段落位置和摘录定位。段落无法匹配时打开章节。 |
| 同步和 AI | Spring Boot + MySQL。联网后按账号同步。AI 结合书内片段，图谱保留观点出处。 |

| 笔记回源 | 本地保存与同步 |
| :---: | :---: |
| <a href="diagrams/09-source-resolution.png"><img width="346" src="diagrams/09-source-resolution.png" alt="笔记回源决策图，区分段落命中、章节回退和来源缺失"></a> | <a href="diagrams/15-sync-sequence.png"><img width="346" src="diagrams/15-sync-sequence.png" alt="先保存本地，再处理云端同步的时序图"></a> |

[实现细节](docs/implementation.md) · [18 张流程图与时序图](docs/diagrams.md) · [产品案例](docs/product-case.md)

## 下一步

扩大内测前，优先验证大书导入、双设备冲突和真实 AI 表现。[验证计划](docs/delivery.md#把异常也做成可验收路径)

## 合作与内推

[wanlann93@gmail.com](mailto:wanlann93@gmail.com)
