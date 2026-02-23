# 数据源

面向 GIS 专业人员、研究人员和开发者的免费开放地理空间数据源综合目录。

> **快速推荐**
> - **前沿方案**: [Copernicus Data Space Ecosystem](https://dataspace.copernicus.eu) -- 免费 Sentinel 数据，支持 openEO 按需处理
> - **最佳免费**: [Google Earth Engine](https://earthengine.google.com) -- PB 级免费分析就绪影像，面向科研用途
> - **最快上手**: [Overture Maps](https://overturemaps.org) -- 通过 DuckDB 或 Amazon S3 几分钟即可下载 GeoParquet 矢量数据

> **所有列出的数据源均为免费或有免费层级。** 在相关位置，我们附上了前沿商业替代方案作为对比，帮助你做出明智决策。

### 2025 时代的格式与标准

- **GeoParquet**: 面向快速分析查询的列式地理空间格式（被 Overture Maps、Microsoft 等使用）
- **Cloud-Optimized GeoTIFF (COG)**: 支持 HTTP Range 请求的栅格格式 -- 云原生影像的标准格式
- **STAC (SpatioTemporal Asset Catalog)**: 基于 JSON 的规范，用于跨提供商搜索和发现地理空间资产
- **FlatGeobuf**: 为 Web 应用优化的流式二进制矢量格式
- **PMTiles**: 单文件瓦片归档，用于无服务器矢量/栅格瓦片托管

## 目录

- [卫星影像](satellite-imagery.md) - Landsat、Sentinel、MODIS 及商业提供商的光学和雷达影像
- [矢量数据](vector-data.md) - OpenStreetMap、Natural Earth、政府开放数据门户和专题数据集
- [高程与地形](elevation-terrain.md) - 全球 DEM、水深测量和 LiDAR 数据源
- [行政区划](administrative-boundaries.md) - 国家边界、行政区划和标准化边界数据集
- [气候与天气](climate-weather.md) - 再分析数据、站点观测、预报和气候预估
- [中国专题数据](china-specific.md) - 政府门户、坐标系、POI 数据和学术数据源

## 核心亮点

- **免费优先**: 每个章节都优先列出免费开放数据源，再列出商业选项
- **实用格式**: 数据源按分辨率、覆盖范围、格式和直接访问链接组织
- **前沿对比**: 包含前沿商业替代方案，帮助你了解完整的数据格局
- **中国覆盖**: 专设中国数据源、坐标系和访问方法章节
- **下载工具**: 每个章节都包含推荐的数据访问和处理工具与平台
- **云原生**: 强调 STAC 目录、COG、GeoParquet 等云优化格式，适配现代工作流
