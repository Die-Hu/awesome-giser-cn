# 🌍 Awesome GISer

**GitHub 上最全面的 GIS 百科全书**

> *数据 → 分析 → 可视化 → 发布 — 每一步都有 AI 助力*

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![Last Updated](https://img.shields.io/badge/Last_Updated-2025-blue.svg)](#2025-年度前沿亮点)

一个精心整理的知识库，涵盖**完整的 GISer 工作流程**：从原始数据获取、空间分析与可视化，一直到 Web 发布和学术产出。无论你是学生、开发者还是研究人员，这个仓库都是你的一站式参考。

### 有什么不同？

- **GIS 专用 AI 提示词** — 即用型提示词，用于数据整理、遥感影像解译、地图制图样式设计和空间开发。
- **前沿 vs 经济方案对比** — 每个工具章节都会列出最先进的方案和实用的免费/低成本替代方案，帮助你做出明智选择。
- **全流程覆盖** — 八个互相关联的模块，映射真实的 GIS 工作流程：数据 → 分析 → 可视化 → 发布。
- **AI 友好设计** — 每个模块都可以被 Claude Code 或 Cursor 等 AI 编程助手编排调用，实现自动化 GIS 工作流。

---

## 目录

| # | 模块 | 目录 | 描述 |
|---|------|------|------|
| 1 | 📡 **数据源** | [`data-sources/`](data-sources/) | 免费卫星影像、矢量数据集、高程模型、行政区划和气候数据 |
| 2 | 🛠️ **工具** | [`tools/`](tools/) | 桌面 GIS、命令行工具、空间数据库和云平台 |
| 3 | 🗺️ **JS 百宝箱** | [`js-bindbox/`](js-bindbox/) | 2D/3D 地图库、浏览器端空间分析和瓦片服务 |
| 4 | 🤖 **AI 提示词** | [`ai-prompts/`](ai-prompts/) | GIS 专用提示词，用于数据分析、遥感、样式设计和开发 |
| 5 | 🎨 **可视化** | [`visualization/`](visualization/) | 专题地图、动画、3D 可视化、仪表盘和制图设计 |
| 6 | 📊 **数据分析** | [`data-analysis/`](data-analysis/) | Python/R 空间技术栈、空间统计和 GIS 机器学习 |
| 7 | 🌐 **Web 开发** | [`web-dev/`](web-dev/) | 全栈 GIS Web 架构、前后端框架和性能调优 |
| 8 | 📚 **学术** | [`academic/`](academic/) | 期刊、写作模板、制图标准和投稿指南 |

---

## AI 驱动的 GIS 流水线

这是 Awesome GISer 的独特之处：整个仓库被构建为一个**可由 AI 编排的流水线**。

```
┌─────────────┐    ┌──────────────┐    ┌────────────────┐    ┌──────────────┐
│  📡 数据     │───▶│  📊 分析      │───▶│  🎨 可视化     │───▶│  📚 发布      │
│  获取        │    │  与处理       │    │  与 Web 开发    │    │  与分享       │
└─────────────┘    └──────────────┘    └────────────────┘    └──────────────┘
       │                  │                    │                     │
   🤖 AI 提示词       🤖 AI 提示词        🤖 AI 提示词         🤖 AI 提示词
   在每一步            在每一步             在每一步              在每一步
   提供辅助            提供辅助             提供辅助              提供辅助
```

本仓库的每个模块都设计为 **AI 友好** 的。你可以使用 Claude Code、Cursor 或任何 AI 编程助手，通过引用本合集中的提示词和资源来编排多步骤的 GIS 工作流。

### 示例：Agent 团队工作流

```
# 使用 Claude Code 构建土地覆盖变化分析
#
# Agent 团队设置：
# ├── data-agent     → 使用 data-sources/ 查找 Sentinel-2 影像
# ├── analysis-agent → 使用 data-analysis/ + ai-prompts/ 运行分类
# ├── viz-agent      → 使用 visualization/ + js-bindbox/ 创建 Web 地图
# └── report-agent   → 使用 academic/ + ai-prompts/ 撰写研究报告
```

将你的 AI 助手指向这个仓库并描述你的 GIS 任务。助手可以浏览各模块、提取相关提示词、参考工具对比，并串联起一个完整的工作流 — 从数据发现到成果发布。

---

## 2025 年度前沿亮点

各模块中收录的前沿工具和标准：

| 类别 | 亮点 |
|------|------|
| **矢量数据** | GeoParquet 和 Overture Maps — 行星级规模的列式地理空间数据 |
| **瓦片托管** | PMTiles — 无服务器、单文件矢量瓦片托管，无需后端 |
| **本地分析** | DuckDB Spatial — 在笔记本电脑上进行极速 SQL 地理空间数据分析 |
| **地理空间 AI** | Segment Anything Model (SAM) — 遥感影像零样本分割 |
| **LLM 自动化** | Claude / GPT for GIS — 自然语言空间查询、代码生成和分析 |
| **Web 地图** | MapLibre + deck.gl — 开源、GPU 加速的 2D/3D 地图渲染 |
| **云原生** | Cloud-Optimized GeoTIFF (COG) + STAC — 流式栅格访问，无需完整下载 |

---

## 快速开始

选择与你角色匹配的路径，直接开始：

### "我是**学生**"

从探索免费数据开始，了解学术全貌，然后深入分析：

1. [数据源](data-sources/) — 为你的课程作业查找免费卫星影像和开放数据集。
2. [学术](academic/) — 发现重要期刊、引用工具和写作模板。
3. [数据分析](data-analysis/) — 学习用于毕业论文的 Python 和 R 空间技术栈。

### "我是**开发者**"

专注于驱动现代 GIS 应用的库、Web 框架和工具链：

1. [JS 百宝箱](js-bindbox/) — 对比地图库（Mapbox GL、Leaflet、Cesium、deck.gl 等）。
2. [Web 开发](web-dev/) — 用瓦片、缓存和 API 的最佳实践构建全栈 GIS 应用。
3. [工具](tools/) — 搭建空间数据库、命令行流水线和云端处理环境。

### "我是**研究人员**"

利用 AI 加速你的研究，运行高级空间分析，高效发表成果：

1. [AI 提示词](ai-prompts/) — 使用精选提示词加速数据清洗、解译和写作。
2. [数据分析](data-analysis/) — 将空间统计和机器学习模型应用于你的研究问题。
3. [学术](academic/) — 导航期刊选择、图表标准和同行评审。

---

## 如何配合 AI 助手使用本仓库

本仓库被设计为 AI 辅助 GIS 工作的**上下文库**。以下是充分利用它的方法：

- **将 `ai-prompts/` 中的任何提示词复制到 ChatGPT 或 Claude 中** — 每个提示词都是独立完整的，可以直接使用。粘贴后填入方括号中的变量，即可获得结果。

- **在让 AI 设计解决方案时引用工具对比** — 当你问"提供矢量瓦片的最佳方式是什么？"时，将 AI 指向 `tools/` 和 `js-bindbox/`，这样它可以基于这里整理的选项给出有依据的答案。

- **使用工作流模板作为 AI 辅助开发的起点** — 各模块按流水线阶段组织。告诉你的 AI 助手你处于哪个阶段，它就能提取正确的资源。

- **将本仓库作为 GIS 项目的上下文提供给 Claude Code 或 Cursor** — 将此仓库添加到你的项目上下文中，让你的 AI 助手了解可用的数据源、工具和最佳实践的完整图景。

```bash
# 示例：在 Claude Code 中将此仓库作为上下文打开
cd /path/to/awesome-giser
claude "帮我用免费高程数据和 MapLibre 构建一个洪水风险仪表盘"
```

---

## 贡献

我们欢迎各种形式的贡献 — 新的资源条目、勘误、翻译和全新章节。请在提交拉取请求之前阅读我们的[贡献指南](CONTRIBUTING.md)。
- [UPGIS](https://upgis.com/) - 中文 GIS 社区与地图开发资源门户。

## 许可证

本作品采用[知识共享署名 4.0 国际许可协议](LICENSE)进行许可。

你可以自由分享和改编本材料用于任何目的，包括商业用途，只要你注明出处。
