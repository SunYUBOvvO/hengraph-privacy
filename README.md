# 衡绘 Hengraph · 隐私与支持

衡绘是面向 HarmonyOS 手机和平板的本地绘图分析工具，包名为 `com.sunyubo.sciviz`。本网站提供 1.2.0 的功能指南、隐私政策和帮助信息。

| 页面 | 内容 |
| --- | --- |
| [首页](index.html) | Excel 和 CSV 快速入门、图表导出、AI 提示词与材料选择 |
| [隐私政策](privacy/index.html) | 政策 1.3，共 14 节，修订于 2026 年 12 月 16 日 |
| [历史政策](privacy/v1.2/index.html) | 保留隐私政策 1.2 的原文 |
| [隐私权利](rights/index.html) | 查看与删除项目、管理图表外观和导出副本 |
| [联系与支持](contact/index.html) | 文件要求、常见问题、应用市场反馈指引和支持邮箱 |

## 站点结构

站点使用静态 HTML、共享的 `assets/style.css` 和首页内嵌的 SVG 示意图。各页使用相对链接，不使用脚本、外部字体或统计组件。

在仓库根目录运行 `python -m http.server 8000 --bind 127.0.0.1`，访问 [本地预览](http://127.0.0.1:8000/)。GitHub Pages 使用 `main` 分支根目录发布，保留 `.nojekyll`。

## 文档维护

公开政策正文与应用内相应版本一致，政策版本独立于应用版本。历史文本留在原政策对应的归档目录中。反馈方式见[联系与支持](contact/index.html)。
