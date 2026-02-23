# 🔧 工具

从桌面应用到云平台的必备 GIS 工具，涵盖地理空间工作流的完整范围。

> **对比方式**：每个章节都会推荐最先进（SOTA）的工具以及免费开源替代方案，帮助你根据预算和使用场景选择合适的工具。

## 目录

- [桌面 GIS](desktop-gis.md) - 功能完善的桌面应用，用于空间分析和制图
- [命令行工具](cli-tools.md) - 用于批处理、格式转换和自动化的命令行实用工具
- [空间数据库](spatial-databases.md) - 具有空间扩展功能的数据库引擎，用于存储和查询地理数据
- [云平台](cloud-platforms.md) - 基于云的大规模地理空间分析和可视化平台
- [移动端 GIS](mobile-gis.md) - 用于移动设备的野外数据采集、导航和测量工具

## 如何选择

| 需求 | 推荐起点 |
|------|---------|
| 通用 GIS 分析 | 桌面 GIS（QGIS 3.36+） |
| 批处理与自动化 | 命令行工具（GDAL 3.9+、tippecanoe、PDAL） |
| 大数据集存储与查询 | 空间数据库（PostGIS 或 DuckDB Spatial） |
| 快速即席文件分析 | DuckDB Spatial（零配置，可读取 Parquet/GeoJSON/SHP） |
| 行星级遥感分析 | 云平台（Google Earth Engine） |
| 无服务器空间 API | 云平台（Fused.io） |
| 野外数据采集 | 移动端 GIS（QField 3.x / Mergin Maps） |
