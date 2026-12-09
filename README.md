# Obsidian Breeze

[![Obsidian Breeze 主页效果图，含搜索、快捷入口、待办和日历](assests/homepage-preview.png)](assests/homepage-preview.png)

[查看原尺寸效果图（2379 × 1156）](assests/homepage-preview.png)

Obsidian Breeze 是一个以 `Home.md` 为起点的 Obsidian 库模板。主页用蓝天横幅和草地页脚框住搜索、快捷操作和四个笔记入口，下方显示最近编辑的笔记与未完成任务。工作区左侧是文件列表和书签，右侧是日历与关系图谱。

## 开始使用

1. 下载或复制整个文件夹，保留隐藏的 `.obsidian/`。在 Obsidian 中选择「打开本地文件夹作为仓库」，指向模板根目录。
2. 使用支持 Bases 的 Obsidian 版本。随附插件的清单中，最高的最低版本要求为 **1.13.6**（Image Converter）。
3. 在「设置 → 第三方插件」中关闭受限模式，确认启用下表中标为主页或辅助的插件。在「设置 → 外观」中选择浅色模式和 **Composer Minimal**，并核对 CSS 代码片段是否开启。
4. 用阅读视图打开 [Home.md](Home.md)。如需恢复侧栏布局，从命令面板打开「管理工作区布局」，载入保存的 `Home.md` 工作区。

## 主页功能

| 功能 | 实现 |
| --- | --- |
| 启动时回到主页 | Homepage 加载保存的 `Home.md` 工作区 |
| 蓝天横幅、草地页脚和标志 | Pixel Banner 读取主页的 `banner` 属性，CSS Resource Variables 提供页脚和标志的本地资源变量，`homepage.css` 控制裁切与样式 |
| 库内搜索 | Embedded-Omnisearch 提供主页搜索框，Omnisearch 提供索引和查询 |
| 常用命令 | Meta Bind 按钮打开新建笔记、快速切换、日记、命令面板和设置 |
| 四个入口 | Meta Bind 链接到 [项目管理](项目管理.md)、[光学工程](光学工程.md)、[知识库](知识库.md) 和 [创作](创作.md) |
| 最近编辑 | 内置 Bases 按修改时间倒序列出最多 5 条 Markdown 笔记，排除主页和本说明。[Bases 语法](https://obsidian.md/help/bases/syntax) |
| 待办 | Tasks 从库中汇总最多 5 条未完成任务，按优先级和截止日期排序。[Todo.md](Todo.md) 中已有示例任务，可直接勾选或替换 |

## 社区插件

| 插件 | 随附版本 | 用途 |
| --- | --- | --- |
| Homepage | 4.6.0 | 主页 · 启动和新标签页的主页行为 |
| Pixel Banner | 3.7.4 | 主页 · 读取本地横幅，无需图片服务 API 密钥 |
| CSS Resource Variables | 1.0.1 | 主页 · 将本地图片路径映射为 CSS 变量 |
| Embedded-Omnisearch | 1.4.1 | 主页 · 嵌入搜索界面 |
| Omnisearch | 1.32.0 | 主页 · 建立搜索索引并返回结果 |
| Meta Bind | 1.5.1 | 主页 · 快捷命令和导航按钮 |
| Tasks | 8.7.0 | 主页 · 渲染待办查询 |
| Calendar | 1.5.10 | 辅助 · 右侧日历 |
| Iconic | 1.1.11 | 辅助 · 文件、文件夹与标签页图标 |
| Image Converter | 1.5.8 | 辅助 · 转换和管理图片 |
| Table Drag Resizer | 0.1.0 | 辅助 · 拖拽调整 Markdown 表格尺寸 |

主页还使用内置的 **Bases**、**日记**、**快速切换**、**命令面板**和**工作区**功能。默认主题为 **Composer Minimal**，库中也附带 Composer、Minimal 和 Baseline。

## CSS 代码片段

片段位于 [`.obsidian/snippets/`](.obsidian/snippets/)。

| 片段 | 默认 | 作用 |
| --- | --- | --- |
| `homepage.css` | 开启 | 主页排版、横幅和页脚、搜索框、按钮、两列面板与窄屏适配 |
| `obsidian-github-light.css` | 开启 | GitHub 风格的浅色界面配色 |
| `page-width.css` | 开启 | 调整阅读和编辑视图的正文宽度 |
| `notion-media-radius.css` | 开启 | 为笔记中的图片和视频添加圆角与边框 |
| `hide-assets.css` | 开启 | 在文件列表中隐藏附件目录 `assests/` |

## 目录和自定义

- `Home.md` 保存主页的属性、按钮和查询。修改 `meta-bind-button` 区块中的 `label` 和 `link` 即可更换入口。
- `项目/`、`知识库/`、四个入口笔记和 `Todo.md` 提供起始结构，空白笔记可直接填写。
- `assests/` 沿用原库的目录名，存放主页背景、标志和此说明的效果图。更换背景时，同步更新 `Home.md` 的 `banner` 和「CSS Resource Variables」里的 `home-footer-image`。同一张图默认用于顶部和底部，裁切位置在 `homepage.css` 中调整。
- `.obsidian/` 包含主题、插件、CSS 代码片段及工作区配置。打包时请确认压缩包包含这个隐藏目录。
- 公开分发前，请核对随附背景图、标志、插件和主题的再分发条款。

