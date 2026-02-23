# 桌面 GIS

功能完善的桌面应用程序，用于空间数据可视化、分析和制图。

> **快速推荐**
> - :trophy: **最先进**：[QGIS 3.36+](https://qgis.org) --- 免费、跨平台、无与伦比的插件生态系统和社区发展势头
> - :moneybag: **最佳免费选择**：[GRASS GIS 8.4](https://grass.osgeo.org) --- 最深度的栅格/矢量建模分析工具箱
> - :zap: **最快上手**：[QGIS](https://qgis.org/download/) --- 单一安装程序，开箱即用于 Windows/macOS/Linux

## 对比表

| 工具 | 类型 | 最新版本 | 费用 | 平台 | 最适合 |
|------|------|---------|------|------|--------|
| QGIS | 开源 | 3.36 LTR / 3.40 | 免费 | Win/Mac/Linux | 通用 GIS、制图、插件生态 |
| GRASS GIS | 开源 | 8.4 | 免费 | Win/Mac/Linux | 高级栅格/矢量分析、建模 |
| gvSIG | 开源 | 2.6 | 免费 | Win/Mac/Linux | 轻量级 GIS，带遥感工具 |
| ArcGIS Pro | 商业 | 3.4 | ~$100+/年（个人使用） | Windows | 企业级 GIS、3D、深度学习集成 |
| MapInfo Pro | 商业 | 2024 | 订阅制 | Windows | 商业制图、电信、公用事业 |
| Global Mapper | 商业 | 25.1 | ~$550+/年 | Windows | 格式支持、LiDAR、地形分析 |
| SAGA GIS | 开源 | 9.4 | 免费 | Win/Mac/Linux | 地形分析、地貌计量学、网格处理 |
| Whitebox GIS | 开源 | 2.3 / WhiteboxTools | 免费 | Win/Mac/Linux | 水文建模、地貌计量分析 |

## 开源软件

### QGIS

领先的免费开源 GIS，拥有丰富的插件生态系统和强大的社区。QGIS 3.36+（LTR）引入了原生点云渲染支持、改进的网格图层处理、全新的草图/注记系统以及大型矢量图层的性能提升。

- **当前版本**：3.36 LTR (Sketcher) / 3.40 最新版
- **优势**：丰富的插件库（1,800+ 插件）、强大的制图功能和打印布局管理器、Python 脚本（PyQGIS）、数据库集成、原生点云和网格支持
- **数据格式**：通过 GDAL/OGR 支持 100+ 种格式，包括 GeoPackage、GeoParquet、FlatGeobuf、PMTiles、COG
- **社区**：活跃的开发模式，6 个月发布周期，庞大的用户社区，年度 QGIS 用户大会
- **3.36+ 新特性**：原生 GeoParquet 读取、改进的 3D 地图视图、GPS 草图工具、注记图层增强、用于动画地图的时间控制器改进
- **链接**：[qgis.org](https://qgis.org) | [文档](https://docs.qgis.org/) | [插件仓库](https://plugins.qgis.org/)

### GRASS GIS

强大的栅格、矢量和地理空间建模分析引擎。作为最古老的开源 GIS 项目之一（始于 1982 年），GRASS 8.x 带来了现代化的 Python API 和改进的 Jupyter Notebook 集成。

- **当前版本**：8.4
- **优势**：500+ 个空间分析模块，涵盖水文建模、图像处理和地形分析
- **集成**：可通过 Processing 框架作为 QGIS 的后端使用；也可从 Python 和 Jupyter 调用
- **脚本**：支持 Python 和 Shell 脚本；`grass.script` 和 `grass.jupyter` 模块支持可重复工作流
- **应用场景**：流域划分、视域分析、太阳辐照建模、景观生态指标
- **链接**：[grass.osgeo.org](https://grass.osgeo.org) | [手册](https://grass.osgeo.org/grass84/manuals/)

### gvSIG

轻量级桌面 GIS，内置遥感和 3D 可视化功能。

- **当前版本**：2.6
- **优势**：遥感工具、内置栅格计算器、Jython 脚本、3D 视图
- **特点**：包含 gvSIG Mobile 用于野外工作；在拉丁美洲和西班牙语社区有很高的采用率
- **链接**：[gvsig.com](http://www.gvsig.com/en)

## 商业软件

### ArcGIS Pro

Esri 的旗舰桌面 GIS 应用程序，是许多组织的行业标准。ArcGIS Pro 3.x 引入了 ArcPy 3（Python 3.11）、与 ArcGIS Online 的深度集成以及 AI 驱动的地理处理助手。

- **当前版本**：3.4
- **优势**：企业集成、3D 分析、深度学习工具（Esri Deep Learning 框架）、ArcGIS Online 连接、ModelBuilder 和 Notebooks、实景建图
- **3.x 新特性**：Python 3.11 运行时、AI/ML 目标检测、Notebook 中的栅格分析、改进的 Voxel 图层支持、链接分析、知识图谱
- **授权**：命名用户或并发使用；包含在 ArcGIS Online 订阅中
- **注意**：通过 Esri 教育计划对学生和教育者免费；ArcGIS Pro 仅支持 Windows（无原生 macOS/Linux 版本）
- **链接**：[esri.com/en-us/arcgis/products/arcgis-pro](https://www.esri.com/en-us/arcgis/products/arcgis-pro/overview)

### MapInfo Pro

成熟的桌面 GIS，专注于商业智能和空间分析。

- **当前版本**：MapInfo Pro 2024
- **优势**：商业制图、区域管理、数据可视化、地理编码和路径规划
- **集成**：与 Pitney Bowes 数据产品协同；集成 Spectrum Spatial 用于企业部署
- **链接**：[precisely.com/product/mapinfo-pro](https://www.precisely.com/product/mapinfo-pro)

### Global Mapper

多功能桌面 GIS，以广泛的格式支持和地形工具著称。

- **当前版本**：25.1
- **优势**：支持 300+ 种格式、LiDAR 处理（点云分类、曲面生成）、3D 可视化、内置脚本 API
- **特点**：常被用作格式转换主力工具；LiDAR 模块是专业点云软件的高性价比替代方案
- **链接**：[bluemarblegeo.com/global-mapper](https://www.bluemarblegeo.com/global-mapper/)

## QGIS 插件精选

显著扩展 QGIS 功能的必备插件。在 QGIS 中通过 **插件 > 管理和安装插件** 安装。

| 插件 | 用途 | 分类 | 说明 |
|------|------|------|------|
| QuickOSM | 使用 Overpass 查询下载 OSM 数据 | 数据获取 | 替代手动 OSM 下载；直接运行 Overpass API 查询 |
| QuickMapServices | 添加底图（OSM、Google、Bing 等） | 底图 | 一键访问 30+ 个底图提供商 |
| Semi-Automatic Classification Plugin (SCP) | 遥感分类和下载 | 遥感 | 下载 Sentinel-2/Landsat，执行监督分类，波段运算 |
| qgis2web | 将地图导出为 Leaflet/OpenLayers/Mapbox GL JS | Web 制图 | 从 QGIS 项目生成独立的 HTML 地图 |
| Processing R Provider | 在 QGIS 中运行 R 脚本 | 分析 | QGIS 与 R 统计计算之间的桥梁 |
| TimeManager | 时间数据动画 | 可视化 | 从基于属性的时间戳创建时间序列动画 |
| Profile Tool | 从 DEM 提取高程剖面 | 地形 | 沿绘制线段的交互式横截面剖面 |
| dzetsaka | 机器学习分类 | 遥感 | 随机森林、SVM、GMM 栅格数据分类器 |
| Sketcher | 地图画布上的自由草图和注记 | 草图 | 在野外审查时注释和标记地图 |
| QGIS Hub Plugin Manager | 发现社区样式、模型、脚本 | 社区 | 集中访问共享资源 |
| MapSwipe Tool | 图层并排/滑动对比 | 可视化 | 对比前后影像或分类结果 |
| Point Sampling Tool | 在点位置提取栅格值 | 分析 | 将多波段栅格采样到点属性表 |

## 入门建议

- **初学者**：从 QGIS 开始 -- 免费、跨平台，有优秀的文档和教程。内置培训手册逐步引导核心概念。
- **企业用户**：如果你的组织已经使用 Esri 产品，选择 ArcGIS Pro；它提供通往 ArcGIS Online、Enterprise 和 Esri 云分析的最顺畅路径。
- **深度分析**：考虑使用 GRASS GIS 进行复杂的栅格建模、水文分析和景观生态指标计算。可独立使用或作为 QGIS Processing 后端。
- **格式转换**：Global Mapper 擅长处理冷门格式和 LiDAR 数据；GDAL/OGR CLI 是免费替代方案。
- **学习路径**：QGIS 教程在 [qgis.org/resources/hub/](https://qgis.org/resources/hub/) 和 [docs.qgis.org](https://docs.qgis.org/)。ArcGIS Pro 教程见 [learn.arcgis.com](https://learn.arcgis.com/)。
- **YouTube 频道**：Klas Karlsson（QGIS）、Hatari Labs、Open Source Options、GeoDelta Labs
