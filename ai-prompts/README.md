# AI 提示词 -- GIS 专用

> 为 GIS 专业人员量身定制的 AI 提示词和工作流精选合集。这正是本仓库与众不同之处 -- 没有其他 awesome 列表涵盖 GIS 专用的 AI 技能。

无论你是在清洗混乱的空间数据、设计出版级地图样式、编写 QGIS 插件，还是撰写研究论文，本模块中的提示词模板都能让你快速上手。每个提示词都经过主流 LLM 测试，并由一线 GIS 从业者反复打磨。

---

## 为什么需要 GIS 专用 AI 提示词？

GIS 工作处于空间数据、领域专业知识和软件工程的交汇点。通用 AI 提示词生成的代码往往会忽略坐标参考系统、错误处理几何类型，或使用已弃用的空间库。**GIS 专用提示词通过将领域知识融入每个请求来解决这一问题。**

精心设计的 GIS 提示词能带来：

- **CRS 感知代码** -- 提示词明确要求 EPSG 代码，因此 AI 不会静默丢弃或猜测你的投影。
- **格式熟练度** -- 提示词指定确切的地理空间格式（GeoPackage、GeoParquet、Cloud-Optimized GeoTIFF），而非听天由命。
- **库精准性** -- 提示词选择正确的工具：GeoPandas 处理矢量、Rasterio 处理栅格、PySAL 做空间统计、ee 用于 Earth Engine。
- **可复现性** -- 每个提示词包含版本锁定、参数说明和验证步骤，确保输出可审计。
- **节省时间** -- 一个精心设计的 GIS 提示词可以替代 30 分钟的 StackOverflow / GIS StackExchange 搜索。

如果你曾让 ChatGPT "写一个空间连接"，却得到导入了 `shapely` 但忘记 `geopandas` 的代码，或者调用了 `fiona` 却未设置驱动程序，那么这些提示词正是为你准备的。

---

## 目录

| 页面 | 内容概述 |
|---|---|
| [数据分析提示词](data-analysis-prompts.md) | 数据清洗、空间连接、统计分析、格式转换、GeoParquet |
| [遥感提示词](remote-sensing-prompts.md) | 分类、SAM 分割、光谱指数、变化检测、GEE 代码 |
| [地图样式提示词](map-styling-prompts.md) | 配色方案、MapLibre 样式 JSON、暗色模式、SLD/QML、SVG 图标 |
| [插件开发提示词](plugin-dev-prompts.md) | QGIS 插件与 Processing 算法、MapLibre 控件、CLI 工具 |
| [学术写作提示词](academic-writing-prompts.md) | 文献综述、方法论、研究区域图、LaTeX 表格、审稿回复 |
| [自动化工作流](automation-workflows.md) | 批处理、ETL、Claude Code 工作流、项目初始化、CI/CD |

---

## GIS 提示词工程技巧

要从 AI 获得优秀的空间任务结果，需要 GIS 特定的提示词规范。遵循以下规则，你的输出质量将大幅提升。

### 1. 始终指定 CRS

差：*"将我的数据重投影到投影坐标系"*
好：*"使用 pyproj 3.6+ 将数据从 EPSG:4326（WGS 84）重投影到 EPSG:32650（UTM Zone 50N）"*

没有明确的 EPSG 代码，模型会猜测 -- 而且会猜错你所在的半球。

### 2. 指明文件格式和驱动

差：*"加载我的空间数据"*
好：*"使用 GeoPandas 的 pyogrio 引擎加载 GeoPackage 文件（roads.gpkg，图层名：major_roads）"*

GIS 有数十种矢量和栅格格式。明确指定格式、图层名和 I/O 驱动。

### 3. 指定期望的输出格式

明确告诉 AI 你想要什么：
- "返回一个包含 `main()` 函数和 CLI 参数的独立 Python 脚本"
- "返回一个 PostGIS SQL 查询，带有解释每个子句的注释"
- "返回一个 MapLibre 样式 JSON 对象，而不是 JavaScript 代码"
- "返回 LaTeX 格式的表格，而不是 Markdown"

### 4. 使用领域术语

使用精确的 GIS 术语：*spatial join*（而非"按位置合并"）、*zonal statistics*（而非"按多边形聚合栅格"）、*cloud masking*（而非"去除白色像素"）、*topology validation*（而非"检查形状重叠"）。

你的语言越专业，模型就越能激活正确的知识。

### 5. 锁定库版本

差：*"使用 GDAL 转换"*
好：*"使用 GDAL 3.8+（通过 osgeo 的 Python 绑定）或基于 GDAL 3.8 的 rasterio 1.3+"*

空间库在不同版本之间会更改 API。至少锁定主版本号。

### 6. 提供数据样例

粘贴属性表的 3-5 行数据或描述栅格的波段布局。这可以避免 AI 虚构列名和使用错误的波段索引。

### 7. 要求验证

在每个提示词末尾加上：*"添加验证步骤，确认输出的 CRS、要素数量和边界框符合预期。"* 这可以捕获困扰地理空间流水线的静默错误。

---

## Agent 团队模式

现代 AI 工具（Claude Code、Cursor Composer、ChatGPT Canvas）支持多步骤 Agent 工作流。你可以**跨模块串联提示词**来构建完整的 GIS 流水线。以下是经过验证的模式：

### 土地覆盖分析流水线

```
# Agent 团队模式：土地覆盖分析
#
# 步骤 1：remote-sensing-prompts.md → "Sentinel-2 云掩膜" 下载和预处理影像
# 步骤 2：remote-sensing-prompts.md → "监督分类工作流" 执行分类
# 步骤 3：data-analysis-prompts.md  → "数据质量验证" 对分类结果进行质检
# 步骤 4：map-styling-prompts.md    → "无障碍配色方案" 设置输出样式
# 步骤 5：academic-writing-prompts.md → "精度评估报告" 撰写结果
```

### 城市规划报告流水线

```
# Agent 团队模式：城市规划报告
#
# 步骤 1：data-analysis-prompts.md   → "GeoParquet + DuckDB" 查询大型城市数据集
# 步骤 2：data-analysis-prompts.md   → "空间自相关报告" 发现热点
# 步骤 3：map-styling-prompts.md     → "暗色底图" 创建演示用底图
# 步骤 4：map-styling-prompts.md     → "数据驱动图层样式" 叠加分析结果
# 步骤 5：automation-workflows.md    → "自动化地图报告" 生成 PDF
```

### 插件开发流水线

```
# Agent 团队模式：从零开始的 QGIS 插件
#
# 步骤 1：plugin-dev-prompts.md      → "插件脚手架" 生成项目结构
# 步骤 2：plugin-dev-prompts.md      → "QGIS Processing 算法" 实现核心逻辑
# 步骤 3：automation-workflows.md    → "GitHub Actions 地理空间项目" 设置 CI
# 步骤 4：academic-writing-prompts.md → "描述处理工作流" 编写文档
```

### 灾害响应流水线

```
# Agent 团队模式：快速洪水制图
#
# 步骤 1：remote-sensing-prompts.md  → "GEE 自动洪水制图" 检测洪水范围
# 步骤 2：data-analysis-prompts.md   → "点在多边形聚合" 统计受影响建筑物
# 步骤 3：map-styling-prompts.md     → "生成 SVG 地图图标" 创建灾损标记
# 步骤 4：automation-workflows.md    → "仪表盘数据准备" 发布实时仪表盘
```

---

## AI 工具兼容性指南

并非所有提示词在所有 AI 工具中效果相同。以下是基于测试的指南。

| 提示词类别 | Claude (Sonnet/Opus) | ChatGPT (GPT-4o) | GitHub Copilot | Cursor / Windsurf | Google Gemini |
|---|---|---|---|---|---|
| **数据分析** | 优秀 -- 上下文中处理大量数据样本 | 优秀 -- pandas/GeoPandas 知识扎实 | 良好，适合行内补全 | 优秀，支持文件引用 | 良好 |
| **遥感** | 很好 -- rasterio/xarray 代码准确 | 很好 -- 偶尔虚构波段索引 | 中等 -- 需要更多上下文 | 良好，需打开项目文件 | 优秀，擅长 GEE（原生） |
| **地图样式** | 优秀 -- 始终生成有效 JSON | 良好 -- 偶尔 JSON 格式错误 | 较差 -- 不适合 JSON 生成 | 良好，适合样式文件 | 中等 |
| **插件开发** | 优秀 -- 精通 PyQGIS，理解 Qt | 良好 -- 可能遗漏 QGIS 特定 API | 优秀，适合代码补全 | 优秀，适合完整文件生成 | 中等 |
| **学术写作** | 最佳 -- 学术语调细腻 | 很好 -- 有时过于正式 | 不适用 | 不适用 | 良好 |
| **自动化 / CI/CD** | 优秀 -- Docker、GitHub Actions、云配置 | 很好 | 良好，适合 YAML 片段 | 优秀 | 良好 |

### 各工具使用技巧

- **Claude**：附上你的实际数据文件（CSV、GeoJSON，甚至小型 GeoTIFF 的 base64）。Claude 的大上下文窗口可以包含完整数据集。多文件项目使用 Claude Code 或 API。
- **ChatGPT**：数据分析提示词使用 Code Interpreter -- 它可以运行 Python 并内联显示输出。地图样式提示词可以附上地图截图。
- **GitHub Copilot**：将提示词模板转换为文件顶部的代码注释。Copilot 在能看到现有导入和数据结构时效果最佳。
- **Cursor / Windsurf**：使用 `@filename` 语法引用项目中的文件。完整代码库上下文使其非常适合插件开发和多文件工作流。
- **Google Gemini**：最适合 Google Earth Engine 提示词 -- Gemini 原生了解 GEE API。用于 GEE JavaScript 代码生成。

---

## 使用指南

### 获得更好结果的技巧

1. **具体描述你的数据** -- 提及 CRS（如 EPSG:4326）、文件格式、列名和行数。
2. **说明输出格式** -- "返回 Python 脚本"、"返回 PostGIS 查询"、"返回 Mapbox 样式 JSON"。
3. **迭代改进** -- 使用后续提示词进行优化。这里的模板只是起点。
4. **提供样例** -- 粘贴属性表的 5-10 行数据，让模型理解你的数据结构。
5. **说明约束条件** -- 内存限制、坐标系要求、软件版本。
6. **串联提示词** -- 使用上述 Agent 团队模式跨模块构建多步骤工作流。
7. **验证输出** -- 始终要求添加验证步骤，检查 CRS、要素数量和边界框。

---

## 提示词格式规范

本合集中每个提示词都遵循一致的结构：

- **上下文** -- 简短段落说明**何时**以及**为何**使用此提示词。
- **模板** -- 你复制粘贴到 AI 工具中的实际文本。需要自定义的变量用 `[方括号]` 包裹。
- **需要自定义的变量** -- 粘贴前需要填写的内容清单。
- **预期输出格式** -- 好的 AI 响应应该是什么样子，以便你判断质量。

---

## 贡献

有个 GIS 提示词帮你节省了数小时工作？欢迎提交 PR！请遵循上述格式，并至少包含一个经过测试的示例输出。如果提示词能在多个 AI 工具中通用，还有额外加分。

---

[返回主 README](../README.md)
