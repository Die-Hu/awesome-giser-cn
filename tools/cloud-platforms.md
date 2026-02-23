# 云平台

基于云的大规模地理空间数据分析、可视化和应用开发平台。

> **快速推荐**
> - :trophy: **最先进**：[Google Earth Engine](https://earthengine.google.com) --- PB 级卫星影像分析，无需基础设施管理
> - :moneybag: **最佳免费选择**：[Microsoft Planetary Computer](https://planetarycomputer.microsoft.com) --- 免费 STAC 目录、免费 JupyterHub，非常适合环境科学
> - :zap: **最快上手**：[Fused.io](https://fused.io) --- 无服务器地理 UDF；编写 Python，几分钟内获得瓦片端点

## 对比表

| 平台 | 免费层级 | 最新更新 | API | 定价模式 |
|------|---------|---------|-----|---------|
| Google Earth Engine | 科研/教育/非营利免费 | Dynamic World 土地覆盖、Sentinel-1 ARD、扩展商业访问 | Python、JavaScript | 免费（非商业）、付费（商业） |
| Microsoft Planetary Computer | 免费（公共数据集 + 计算中心） | 扩展 STAC 目录、Sentinel-2 L2A 全球、ALOS World 3D | Python、STAC API | 免费（计算中心）、Azure 定价 |
| AWS Earth Search v1 | 免费公共数据集；AWS 免费层级 | Earth Search v1 STAC API、Overture Maps、Sentinel-2 COGs | REST、Boto3 | 按量付费 |
| Wherobots | 免费社区层级 | 托管 Apache Sedona、Spatial SQL、Notebook 环境 | Python、SQL | 免费增值、按用量计费 |
| Fused.io | 有免费层级 | 无服务器 UDF、瓦片服务器、与 DuckDB 和 QGIS 集成 | Python、HTTP | 免费增值、按用量计费 |
| Mapbox | 免费层级（每月 5 万次地图加载） | MapLibre 分支生态、Mapbox Standard 样式、3D 地形 | REST、JS SDK | 免费增值、按用量计费 |
| CARTO | 免费层级（有限制） | CARTO + BigQuery/Snowflake/Databricks 集成、H3 分析 | REST、SQL API | 免费增值、企业版 |

## Google Earth Engine

Google 的地理空间分析云计算平台，拥有 PB 级的数据目录。GEE 持续扩展其数据目录，并已为企业用户开放商业访问。

- **链接**：[earthengine.google.com](https://earthengine.google.com) | [GEE 数据目录](https://developers.google.com/earth-engine/datasets)

### 主要特性

- PB 级卫星影像档案（Landsat、Sentinel、MODIS、VIIRS 及 900+ 数据集）
- 服务端计算 -- 无需下载数据
- JavaScript（代码编辑器）和 Python API（`earthengine-api`、`geemap`）
- 社区数据集和用户资产上传
- 导出到 Google Drive、Cloud Storage 或 Earth Engine Assets
- Dynamic World：近实时全球土地覆盖分类
- Sentinel-1 SAR 分析就绪数据

### 访问方式

- 科研、教育和非营利用途免费
- 商业使用需要 Google Earth Engine for Commercial（联系 Google）
- 在 [earthengine.google.com](https://earthengine.google.com) 注册

### 快速入门（JavaScript 代码编辑器）

```javascript
// 加载 Sentinel-2 地表反射率，过滤并合成
var s2 = ee.ImageCollection('COPERNICUS/S2_SR_HARMONIZED')
  .filterDate('2024-01-01', '2024-12-31')
  .filterBounds(roi)
  .filter(ee.Filter.lt('CLOUDY_PIXEL_PERCENTAGE', 20))
  .median();

Map.addLayer(s2, {bands: ['B4', 'B3', 'B2'], min: 0, max: 3000}, 'Sentinel-2 RGB');

// 计算 NDVI
var ndvi = s2.normalizedDifference(['B8', 'B4']).rename('NDVI');
Map.addLayer(ndvi, {min: -0.2, max: 0.8, palette: ['red', 'yellow', 'green']}, 'NDVI');
```

### 快速入门（Python + geemap）

```python
import ee
import geemap

ee.Authenticate()
ee.Initialize(project='my-project')

Map = geemap.Map(center=[39.9, 116.4], zoom=10)

s2 = (ee.ImageCollection('COPERNICUS/S2_SR_HARMONIZED')
      .filterDate('2024-01-01', '2024-12-31')
      .filterBounds(ee.Geometry.Point(116.4, 39.9))
      .filter(ee.Filter.lt('CLOUDY_PIXEL_PERCENTAGE', 20))
      .median())

vis = {'bands': ['B4', 'B3', 'B2'], 'min': 0, 'max': 3000}
Map.addLayer(s2, vis, 'Sentinel-2')
Map
```

## Microsoft Planetary Computer

Microsoft 的平台，通过集成的 JupyterHub 计算环境提供环境数据集访问。是环境数据科学最好的免费资源之一。

- **链接**：[planetarycomputer.microsoft.com](https://planetarycomputer.microsoft.com) | [STAC API](https://planetarycomputer.microsoft.com/api/stac/v1)

### 主要特性

- 符合 STAC 标准的数据目录，包含 Landsat、Sentinel、NAIP、Copernicus DEM、ALOS 和环境数据集
- 免费 JupyterHub 环境（Planetary Computer Hub），预装地理空间工具栈
- 与 PySTAC、xarray、Dask 和 stackstac 生态系统集成
- 托管在 Azure 上，可选扩展到 Azure 计算
- 数据集包括：Sentinel-2 L2A、Landsat Collection 2、NAIP、Copernicus DEM、Daymet、TerraClimate、ALOS World 3D

### 访问方式

- 公开 STAC API 可自由访问（元数据查询无需账号）
- 计算中心需要免费 Microsoft 账号和审批
- [planetarycomputer.microsoft.com](https://planetarycomputer.microsoft.com)

### 快速入门

```python
import pystac_client
import planetary_computer
import stackstac

# 连接 STAC API
catalog = pystac_client.Client.open(
    "https://planetarycomputer.microsoft.com/api/stac/v1",
    modifier=planetary_computer.sign_inplace,
)

# 搜索 Sentinel-2 影像
search = catalog.search(
    collections=["sentinel-2-l2a"],
    bbox=[116.0, 39.5, 117.0, 40.5],
    datetime="2024-06-01/2024-08-31",
    query={"eo:cloud_cover": {"lt": 20}},
)

items = search.item_collection()
print(f"找到 {len(items)} 个场景")

# 通过 stackstac 加载到 xarray（惰性加载 -- 计算前不会下载数据）
stack = stackstac.stack(items, assets=["B04", "B03", "B02", "B08"])
median = stack.median(dim="time")
```

## AWS（Earth Search、S3 COG、开放数据）

Amazon Web Services 托管和处理地理空间数据的基础设施，包括 AWS 开放数据计划和由 Element84 运营的 Earth Search STAC API。

- **链接**：[Earth Search v1](https://earth-search.aws.element84.com/v1) | [AWS 开放数据](https://registry.opendata.aws/)

### 主要特性

- AWS 开放数据计划托管免费公共数据集（Landsat、Sentinel、NAIP、Copernicus DEM 等）
- 云优化 GeoTIFF（COG）支持，实现高效的范围请求访问
- Earth Search v1：跨主要卫星数据集的 STAC 标准搜索
- 通过 Lambda、EC2、SageMaker 和 AWS Batch 实现可扩展计算
- Overture Maps Foundation 数据以 GeoParquet 格式发布在 S3 上

### AWS 上的关键数据集

| 数据集 | S3 存储桶 | 格式 | STAC 目录 | 更新频率 |
|--------|----------|------|-----------|---------|
| Sentinel-2 L2A（COG） | sentinel-cogs | COG | Earth Search v1 | ~5 天 |
| Landsat Collection 2 | usgs-landsat | COG | Earth Search v1 | ~16 天 |
| NAIP 影像 | naip-analytic | COG | Earth Search v1 | ~2-3 年周期 |
| Copernicus DEM 30m | copernicus-dem-30m | COG | Earth Search v1 | 静态 |
| Overture Maps | overturemaps-us-west-2 | GeoParquet | 无 | 季度 |
| ERA5（气候） | era5-pds | NetCDF | 无 | 月度 |
| NOAA GOES-16/17 | noaa-goes16 | NetCDF | 无 | 实时 |

### 快速入门

```python
from pystac_client import Client

# 连接 Earth Search v1
catalog = Client.open("https://earth-search.aws.element84.com/v1")

# 搜索 Sentinel-2 数据
results = catalog.search(
    collections=["sentinel-2-l2a"],
    bbox=[116.0, 39.5, 117.0, 40.5],
    datetime="2024-06-01/2024-08-31",
    max_items=10,
)

for item in results.items():
    print(f"{item.id}: cloud_cover={item.properties['eo:cloud_cover']:.1f}%")
```

## Wherobots

Apache Sedona 的托管云平台，提供可扩展的空间 SQL 分析和基于 Notebook 的界面。可以理解为"地理空间领域的 Databricks"。

- **链接**：[wherobots.com](https://www.wherobots.com) | [Apache Sedona](https://sedona.apache.org)

### 主要特性

- 托管 Apache Sedona（分布式空间 SQL 引擎）
- SQL、Python 和 Scala 接口
- 读取 GeoParquet、Shapefile、GeoJSON、COG 等
- 分布式空间连接、KNN 和栅格处理
- 内置 Notebook 环境和可视化
- 与 Spark 生态系统集成（Delta Lake、Iceberg）
- WherobotsDB：完全托管的空间数据仓库

### 应用场景

- 大规模空间连接（数十亿条记录）
- 跨国建筑物轮廓分析
- 出行数据处理（GPS 轨迹、行程）
- 大规模栅格分析

### 快速入门

```python
# Wherobots / Apache Sedona Python
from sedona.spark import SedonaContext

sedona = SedonaContext.builder().getOrCreate()

# 读取 GeoParquet
df = sedona.read.format("geoparquet").load("s3://my-bucket/buildings.parquet")

# 空间 SQL
df.createOrReplaceTempView("buildings")
result = sedona.sql("""
    SELECT district_name, COUNT(*) as building_count, SUM(ST_Area(geometry)) as total_area
    FROM buildings
    GROUP BY district_name
    ORDER BY building_count DESC
""")
result.show()
```

## Fused.io

无服务器地理空间平台，让你编写 Python UDF（用户自定义函数）并即时获取瓦片端点、HTTP API 或批处理输出。弥合了数据科学 Notebook 和生产级瓦片服务器之间的差距。

- **链接**：[fused.io](https://www.fused.io) | [Fused 文档](https://docs.fused.io)

### 主要特性

- 编写 Python UDF；即时获取实时瓦片服务器 URL
- 无服务器执行 -- 无需管理基础设施
- 从 S3、GCS、HTTP 读取（GeoParquet、COG、FlatGeobuf 等）
- 与 DuckDB、QGIS、Leaflet、MapLibre、Deck.gl 集成
- 社区 UDF 目录，包含预构建的地理空间函数
- 低延迟瓦片服务，适用于 Web 应用

### 应用场景

- 将空间分析快速原型化为实时地图瓦片
- 提供衍生数据产品（NDVI、建筑物计数、H3 聚合）
- 将 Jupyter Notebook 连接到实时地图界面
- 无需后端基础设施构建空间 API

### 快速入门

```python
# Fused UDF 示例
import fused

@fused.udf
def udf(bbox: fused.types.Bbox):
    import geopandas as gpd
    import duckdb

    # 查询当前视口内的 Overture Maps 建筑物
    con = duckdb.connect()
    con.sql("INSTALL spatial; LOAD spatial; INSTALL httpfs; LOAD httpfs;")

    df = con.sql(f"""
        SELECT geometry, names.primary as name
        FROM read_parquet('s3://overturemaps-us-west-2/release/2024-09-18.0/theme=buildings/type=building/*')
        WHERE bbox.xmin BETWEEN {bbox.xmin} AND {bbox.xmax}
          AND bbox.ymin BETWEEN {bbox.ymin} AND {bbox.ymax}
        LIMIT 5000
    """).df()

    return gpd.GeoDataFrame(df, geometry="geometry")
```

## Mapbox

自定义地图设计、地理编码、导航和空间数据可视化平台。Mapbox GL 生态系统（及其开源分支 MapLibre GL）驱动了大量 Web 地图。

- **链接**：[mapbox.com](https://www.mapbox.com) | [Mapbox GL JS](https://docs.mapbox.com/mapbox-gl-js/)

### 主要特性

- 通过 Mapbox Studio 自定义地图样式
- 矢量瓦片托管和服务（tileset API）
- 地理编码、路径规划、等时圈和矩阵 API
- Mapbox GL JS 用于高性能 Web 地图（基于 WebGL）
- Mapbox Standard：3D 地形、大气和建筑物挤出
- 卫星影像底图

### 免费层级

- 每月 50,000 次地图加载
- 每月 100,000 次地理编码请求
- 每月 100,000 次路径规划请求
- [mapbox.com/pricing](https://www.mapbox.com/pricing)

## CARTO

云原生空间分析平台，用于商业智能和数据科学。CARTO 作为现有云数据仓库（BigQuery、Snowflake、Redshift、Databricks）之上的一层运行。

- **链接**：[carto.com](https://carto.com) | [CARTO Analytics Toolbox](https://docs.carto.com/analytics-toolbox-bigquery/overview/)

### 主要特性

- 基于 SQL 的空间分析（CARTO Analytics Toolbox），部署在你的数据仓库内部
- 原生集成 BigQuery、Snowflake、Redshift、Databricks 和 PostgreSQL
- 无代码空间可视化和仪表盘 Builder
- 来自 Data Observatory 的空间数据增强（人口统计、POI、边界）
- Analytics Toolbox 内置 H3 空间索引和聚合
- 地理编码、路径规划和等值线分析

### 免费层级

- CARTO 免费计划，数据和地图视图有限制
- 学生和研究项目可用
- [carto.com/pricing](https://carto.com/pricing)

## 平台选择指南

| 使用场景 | 推荐平台 |
|---------|---------|
| 卫星影像时间序列分析 | Google Earth Engine |
| 环境/气候数据科学 | Microsoft Planetary Computer |
| 设计可控的自定义 Web 地图 | Mapbox |
| 数据仓库上的空间分析 | CARTO |
| 大规模分布式空间 SQL | Wherobots（Apache Sedona） |
| 无服务器空间 API / 瓦片服务 | Fused.io |
| 通用云基础设施 + COG 托管 | AWS（S3 + Earth Search） |
