<h1 align="center">阅刻 · Yueke Reading</h1>

<p align="center"><strong>读到哪里，就在那里理解和记录。回顾时，随时找到原文。</strong></p>

<p align="center">Android 深度阅读应用 · 内测版 2.1</p>

<p align="center">
  <a href="docs/screenshots.md">完整截图</a> ·
  <a href="docs/design.md">设计理念</a> ·
  <a href="docs/requirements.md">功能需求与进度</a>
</p>

<p align="center">
  <a href="screenshots/android/07-bookshelf.png"><img src="screenshots/android/07-bookshelf.png" width="220" alt="阅刻书架与阅读进度"></a>
  <a href="screenshots/android/17-text-selection.png"><img src="screenshots/android/17-text-selection.png" width="220" alt="在阅读页选中段落并打开操作工具栏"></a>
  <a href="screenshots/android/60-cross-book-source.png"><img src="screenshots/android/60-cross-book-source.png" width="220" alt="跨书主题关系与两本书的原文入口"></a>
</p>

## 为什么做阅刻

读到一段难懂的话，切到搜索或聊天应用，回来还要找刚才的阅读位置。几周后翻到笔记，往往只剩一句摘录，已经不记得作者在什么条件下说的话。阅刻把**原文位置**贯穿在阅读、理解、记录和回顾之间。

## 从一段原文开始

### 选中一段文字，当场记录

从书架进入书籍，长按正文就能划线、写想法或做书摘。选区既是操作入口，也是后来找回这段话的依据。阅读主题、字号、书签和目录收在阅读工具栏，正文可以保持干净。

| 写想法 | 分享书摘 |
| :---: | :---: |
| <a href="screenshots/android/19-note-editor.png"><img src="screenshots/android/19-note-editor.png" width="245" alt="在阅读页写想法并保留引用"></a> | <a href="screenshots/android/20-excerpt-share.png"><img src="screenshots/android/20-excerpt-share.png" width="245" alt="从选区制作带书名与作者的书摘卡片"></a> |

### 看不懂时，就着这段话问

段落解释在阅读页内展开，保留选区和附近原文。「AI 问书」把问题放在一本书的可用上下文中，回答可展示依据、跳回相关章节，也可由读者存成笔记。截图中的回答来自本地演示服务。

| 段落解释 | 带来源的问书回答 |
| :---: | :---: |
| <a href="screenshots/android/21-ai-explain.png"><img src="screenshots/android/21-ai-explain.png" width="245" alt="段落解释、关键要点、原文参考和保存入口"></a> | <a href="screenshots/android/23-ask-answer.png"><img src="screenshots/android/23-ask-answer.png" width="245" alt="问书回答附依据、跳原文和保存入口"></a> |

### 回顾时，沿着笔记和图谱回到原文

笔记详情保留书籍、章节、摘录和段落位置。「回到原文」从这里打开对应位置。精确定位失效时，可以退回章节核对。图谱把笔记与知识点组织成可展开的节点，跨书视图再按共同主题并排呈现各书来源。

| 笔记详情 | 从笔记返回原文 | 知识点节点 |
| :---: | :---: | :---: |
| <a href="screenshots/android/33-note-detail.png"><img src="screenshots/android/33-note-detail.png" width="220" alt="笔记详情中的原文摘录、关联知识点和回到原文入口"></a> | <a href="screenshots/android/34-return-to-source.png"><img src="screenshots/android/34-return-to-source.png" width="220" alt="返回带高亮定位的正文"></a> | <a href="screenshots/android/56-knowledge-detail.png"><img src="screenshots/android/56-knowledge-detail.png" width="220" alt="图谱节点详情，带核心观点、关联章节和原文片段"></a> |

## 功能与进度

| 模块 | 内测版覆盖 |
| --- | --- |
| 导入与书架 | TXT / EPUB、导入结果与历史、书籍详情、目录、继续阅读 |
| 阅读与笔记 | 主题与字号、划线、书签、想法、书摘、书内筛选、回到原文 |
| AI 辅助阅读 | 选段解释、单书问答、导读与知识点，依赖可用的 AI 配置 |
| 图谱与复盘 | 笔记图谱、AI 知识点图谱、跨书主题与原文依据 |
| 账号与数据 | 登录、注册、阅读统计、同步及 AI 设置 |

核心阅读和记录先保存在设备上。当前内测重点是检查大文件导入、长笔记列表和多设备同步冲突。[完整需求、验收条件与后续优先级](docs/requirements.md)

## 项目讲解

可以从 [选区工具栏](screenshots/android/17-text-selection.png) 开始，讲清为什么把 AI 和笔记放在阅读现场。接着展示 [笔记详情](screenshots/android/33-note-detail.png) 如何 [回到原文](screenshots/android/34-return-to-source.png)，最后用 [跨书节点](screenshots/android/60-cross-book-source.png) 演示一个主题如何指向两本书里的具体段落。

本仓库收录阅刻的产品设计、功能需求和界面截图。应用源码保存在私有仓库。
