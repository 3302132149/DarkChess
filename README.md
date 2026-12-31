© 2026 3302132149(小杰). All rights reserved.
# Game - 暗棋小游戏

纯净无广暗棋小游戏，单文件 HTML5 网页，无框架、无构建工具、无后端依赖，浏览器打开即玩。

## 🎮 在线试玩
👉 [点击开始游戏](https://3302132149.github.io/Game/)

## ✨ 特点
- 单文件 `index.html`，完全离线可运行
- 纯原生 JavaScript（ES6+），无 React/Vue
- 内嵌 AI：Web Worker + 迭代加深 Alpha-Beta 搜索
- 支持 DOM 动画、localStorage 保存残局与战绩
- 零外部请求，图标使用 Data URI 内嵌

## 🛠️ 技术栈
| 层次 | 技术 |
| --- | --- |
| 结构 | HTML5，单文件 `index.html`，内嵌全部内容 |
| 样式 | CSS3：Grid、Flex、媒体查询、渐变、自定义属性、@keyframes |
| 逻辑 | 原生 JavaScript（ES6+） |
| AI | Web Worker（Blob 内嵌脚本）+ 迭代加深 Alpha-Beta 搜索 + 概率期望 |
| 动画 | Web Animations API（element.animate） |
| 存储 | localStorage 保存未完成棋局与胜负战绩 |
| 图标 | Data URI 内嵌 SVG，避免额外请求 |
| 部署 | GitHub Pages 纯静态托管 |

## 📦 本地运行
下载 `index.html`，双击用浏览器打开即可。
![暗棋小游戏截图](./anqi.png)
