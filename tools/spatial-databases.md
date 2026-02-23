# 空间数据库

具有空间扩展功能的数据库引擎，用于大规模存储、查询和分析地理空间数据。

> **快速推荐**
> - :trophy: **最先进**：[DuckDB Spatial](https://duckdb.org/docs/extensions/spatial.html) --- 零配置，直接读取 Parquet/GeoJSON/Shapefile，极速分析
> - :moneybag: **最佳免费选择**：[PostGIS 3.4+](https://postgis.net) --- 生产环境空间数据库的黄金标准，完整支持 OGC 规范
> - :zap: **最快上手**：[DuckDB](https://duckdb.org) --- `pip install duckdb`，加载空间扩展，几秒内即可查询文件，无需服务器

## 对比表

| 数据库 | 类型 | 空间扩展 | 许可证 | 最新版本 | 最适合 | 最大数据集规模 |
|--------|------|---------|--------|---------|--------|---------------|
| PostgreSQL + PostGIS | 基于服务器的 RDBMS | PostGIS | 开源 | PostGIS 3.4 / PG 16 | 生产环境 GIS、复杂查询、企业级 | TB 级以上 |
| SQLite + SpatiaLite | 基于文件的 RDBMS | SpatiaLite | 开源 | 5.1 | 轻量级、嵌入式、移动端 | ~140 TB（理论值） |
| GeoPackage | 基于文件（SQLite） | 内置 | OGC 标准 | 1.4 | 数据交换、离线、野外工作 | GB 级 |
| DuckDB + Spatial | 嵌入式 OLAP | duckdb_spatial | MIT | 1.1+ | 分析、大规模扫描、Parquet/Arrow | 受内存限制（100 GB+） |
| H3 | 空间索引 | 不适用（索引系统） | Apache 2.0 | 4.x | 六角网格、聚合、分析 | 不适用 |
| FlatGeobuf | 文件格式（流式） | 不适用 | BSD-2 | 3.x | Web 友好的矢量流式传输、空间过滤 | GB 级 |
| GeoParquet | 文件格式（列式） | 不适用 | Apache 2.0 | 1.1 | 云原生分析、数据湖集成 | TB 级以上 |

## PostGIS

空间数据库的黄金标准。通过几何类型、空间索引和数百个空间函数扩展 PostgreSQL。PostGIS **3.4** 改进了 ST_Intersects 的性能、更好的 GIST 索引支持和改进的 GeoJSON 输出。

- **当前版本**：3.4（基于 PostgreSQL 16）
- **安装**：`apt install postgresql-16-postgis-3` 或 Docker：`docker run postgis/postgis:16-3.4`
- **链接**：[postgis.net](https://postgis.net) | [PostGIS 文档](https://postgis.net/docs/)

### 主要特性

- 完整的 OGC Simple Features 和 SQL/MM Spatial 支持
- 通过 PostGIS Raster 支持栅格数据
- 拓扑支持，用于共享几何编辑
- 3D 几何和地理类型（Z 和 M 坐标）
- 通过 pgPointCloud 支持点云
- 通过 pgRouting 支持网络路由
- 与 QGIS、GeoServer、MapServer 以及几乎所有 GIS 工具集成
- PostgreSQL 16+ 中空间操作的并行查询支持

### 快速入门

```sql
-- 启用 PostGIS 扩展
CREATE EXTENSION postgis;

-- 创建空间表
CREATE TABLE cities (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100),
    population INTEGER,
    geom GEOMETRY(Point, 4326)
);

-- 创建空间索引（GiST）
CREATE INDEX idx_cities_geom ON cities USING GIST (geom);

-- 插入一个点
INSERT INTO cities (name, population, geom)
VALUES ('Beijing', 21540000, ST_SetSRID(ST_MakePoint(116.4, 39.9), 4326));

-- 空间查询：查找某点 50km 内的城市
SELECT name, population,
       ST_Distance(geom::geography, ST_SetSRID(ST_MakePoint(116.4, 39.9), 4326)::geography) AS dist_m
FROM cities
WHERE ST_DWithin(
    geom::geography,
    ST_SetSRID(ST_MakePoint(116.4, 39.9), 4326)::geography,
    50000
);
```

### PostGIS 高级用法

```sql
-- 空间连接：统计多边形内的点数
SELECT p.name, COUNT(pt.id) AS num_pois
FROM polygons p
LEFT JOIN points pt ON ST_Contains(p.geom, pt.geom)
GROUP BY p.name;

-- 缓冲区与融合
SELECT ST_Union(ST_Buffer(geom::geography, 500)::geometry) AS buffer_zone
FROM fire_stations;

-- 使用 KNN 运算符（<->）进行最近邻搜索
SELECT name, geom
FROM restaurants
ORDER BY geom <-> ST_SetSRID(ST_MakePoint(116.4, 39.9), 4326)
LIMIT 5;

-- 生成 H3 索引（需要 h3-pg 扩展）
CREATE EXTENSION h3;
SELECT h3_lat_lng_to_cell(ST_Y(geom), ST_X(geom), 9) AS h3_index
FROM cities;

-- 直接导入 GeoJSON（PostGIS 3.4+）
INSERT INTO my_table (name, geom)
SELECT properties->>'name',
       ST_SetSRID(ST_GeomFromGeoJSON(geometry::text), 4326)
FROM json_populate_recordset(NULL::json_row,
     (SELECT content FROM http_get('https://example.com/data.geojson'))::json->'features');
```

## SpatiaLite

SQLite 的空间扩展，提供轻量级、基于文件的空间数据库。无需运行数据库服务器即可在应用程序中嵌入空间查询，非常理想。

- **当前版本**：5.1
- **安装**：大多数 GDAL 安装已包含；或 `apt install libsqlite3-mod-spatialite`
- **链接**：[gaia-gis.it/fossil/libspatialite](https://www.gaia-gis.it/fossil/libspatialite/index)

### 主要特性

- 无需服务器 -- 单文件数据库
- 完整的 OGC Simple Features 支持
- 兼容 QGIS、GDAL/OGR
- 适用于嵌入式应用、原型开发和移动应用
- R-tree 空间索引支持

### 快速入门

```sql
-- 加载 SpatiaLite 扩展
SELECT load_extension('mod_spatialite');
SELECT InitSpatialMetaData();

-- 创建空间表
CREATE TABLE pois (id INTEGER PRIMARY KEY, name TEXT);
SELECT AddGeometryColumn('pois', 'geom', 4326, 'POINT', 'XY');
SELECT CreateSpatialIndex('pois', 'geom');

-- 插入一个点
INSERT INTO pois (name, geom)
VALUES ('Park', MakePoint(116.4, 39.9, 4326));

-- 空间查询
SELECT name FROM pois
WHERE ST_Within(geom, BuildMbr(116.0, 39.5, 117.0, 40.5, 4326));
```

## GeoPackage

基于 SQLite 的 OGC 标准文件格式。Shapefile 的现代替代品，被国家测绘机构和国际组织广泛采用。

- **规范版本**：1.4
- **链接**：[geopackage.org](https://www.geopackage.org) | [OGC GeoPackage 标准](https://www.ogc.org/standard/geopackage/)

### 主要特性

- 单个文件包含矢量、栅格和属性
- 无字段名长度限制（不像 Shapefile 的 10 字符限制）
- 支持大型数据集和多个图层
- 内置空间索引（R-tree）
- 被 QGIS、GDAL、ArcGIS 和大多数 GIS 工具广泛支持
- 可使用标准 SQLite 库读写

### 相比 Shapefile 的优势

| 特性 | Shapefile | GeoPackage |
|------|-----------|------------|
| 每个数据集的文件数 | 3-12+（.shp、.dbf、.shx、.prj、.cpg 等） | 1（.gpkg） |
| 字段名长度 | 10 字符 | 无限制 |
| 文件大小限制 | 2 GB | 无（实际上） |
| NULL 几何 | 不支持 | 支持 |
| 多种几何类型 | 不支持 | 支持 |
| 多个图层 | 不支持 | 支持 |
| 日期/时间字段 | 有限 | 完整 SQL 类型 |
| 编码 | 取决于 .cpg | 始终 UTF-8 |

## DuckDB Spatial

**GIS 分析领域的游戏规则改变者。** DuckDB 是一个进程内分析数据库（类似 SQLite 但面向列式存储），其空间扩展允许你直接对 GeoParquet、GeoJSON、Shapefile 和 FlatGeobuf 文件运行 SQL 查询 --- 无需 ETL、无需服务器、无需配置。

- **当前版本**：DuckDB 1.1+ 配合 `duckdb_spatial` 0.11+
- **安装**：`pip install duckdb`（Python）或 `brew install duckdb`（CLI）或从 [duckdb.org](https://duckdb.org) 下载
- **链接**：[DuckDB Spatial 文档](https://duckdb.org/docs/extensions/spatial.html) | [github.com/duckdb/duckdb_spatial](https://github.com/duckdb/duckdb_spatial)

### 为什么 DuckDB Spatial 是游戏规则改变者

1. **零配置** -- 无需数据库服务器、无需安装。安装、加载扩展、开始查询。
2. **直接读取一切** -- GeoParquet、GeoJSON、Shapefile、FlatGeobuf、CSV 等。无需导入步骤。
3. **SQL 原生** -- 完整 SQL 加空间函数。如果你会 SQL，你就会用 DuckDB Spatial。
4. **极速** -- 列式存储、向量化执行、自动并行。对于分析查询比传统工具快 10-100 倍。
5. **GeoParquet 一等支持** -- 原生读写这一新兴的云原生地理空间格式。
6. **随处运行** -- Python、R、Node.js、CLI、Jupyter Notebook 或嵌入你的应用。
7. **内存高效** -- 从磁盘流式读取数据；可查询超过 RAM 的数据集。

### 快速入门

```sql
-- 安装并加载空间扩展
INSTALL spatial;
LOAD spatial;

-- 直接读取 GeoParquet（无需导入！）
SELECT * FROM read_parquet('buildings.parquet')
WHERE ST_Within(geometry, ST_GeomFromText('POLYGON((116 39, 117 39, 117 40, 116 40, 116 39))'))
LIMIT 10;

-- 直接读取 GeoJSON
SELECT * FROM ST_Read('cities.geojson');

-- 直接读取 Shapefile
SELECT * FROM ST_Read('parcels.shp');

-- 直接读取 FlatGeobuf
SELECT * FROM ST_Read('buildings.fgb');

-- 从 HTTP/S3 读取远程 GeoParquet
SELECT * FROM read_parquet('https://data.source.coop/vida/google-microsoft-open-buildings/geoparquet/by_country/country_iso=CHN/*.parquet');
```

### DuckDB Spatial 实用示例

```sql
INSTALL spatial; LOAD spatial;

-- 空间连接：多边形内的点
SELECT p.name AS district, COUNT(*) AS num_buildings
FROM ST_Read('districts.geojson') p
JOIN ST_Read('buildings.fgb') b
  ON ST_Contains(p.geom, b.geom)
GROUP BY p.name
ORDER BY num_buildings DESC;

-- 缓冲区分析
SELECT name, ST_Buffer(geom, 0.01) AS buffer_geom
FROM ST_Read('schools.geojson');

-- 聚合到 H3 六角网格（使用 h3 扩展）
INSTALL h3 FROM community; LOAD h3;
SELECT h3_latlng_to_cell(ST_Y(geom), ST_X(geom), 7) AS h3_id,
       COUNT(*) AS cnt,
       AVG(price) AS avg_price
FROM ST_Read('properties.geojson')
GROUP BY h3_id;

-- 格式转换
COPY (SELECT * FROM ST_Read('input.shp'))
TO 'output.parquet' (FORMAT PARQUET);

-- 查询 Overture Maps 数据（S3 上的 GeoParquet）
SELECT names.primary AS name, geometry
FROM read_parquet('s3://overturemaps-us-west-2/release/2024-09-18.0/theme=places/type=place/*')
WHERE bbox.xmin BETWEEN 116 AND 117
  AND bbox.ymin BETWEEN 39 AND 40;

-- 计算面积和周长
SELECT name,
       ST_Area(geom) AS area_sq_deg,
       ST_Perimeter(geom) AS perimeter_deg
FROM ST_Read('parcels.gpkg');
```

### DuckDB 与 PostGIS 的使用场景对比

| 场景 | DuckDB Spatial | PostGIS |
|------|---------------|---------|
| 即席文件分析 | 最佳选择 -- 无需配置 | 过于复杂 |
| GeoParquet 分析 | 原生支持，速度快 | 需要导入 |
| 多用户生产系统 | 不适合 | 最佳选择 |
| 并发写入 | 单写入者 | 完整 MVCC |
| 大规模复杂空间连接 | 批处理优秀 | 带索引表现优秀 |
| Web 应用后端 | 不理想 | 标准选择 |
| Notebook/数据科学工作流 | 出色 | 良好（需要服务器） |
| 流式/实时数据 | 不适合 | 可通过 LISTEN/NOTIFY 实现 |

## H3

Uber 的层次化六角空间索引系统，用于高效的地理空间聚合和分析。H3 将地球划分为 16 个分辨率级别的六角网格。

- **当前版本**：4.x
- **安装**：`pip install h3`（Python）、`npm install h3-js`（JavaScript）
- **链接**：[h3geo.org](https://h3geo.org) | [github.com/uber/h3](https://github.com/uber/h3)

### 主要特性

- 16 个分辨率级别（0-15），从约 430 万 km2 到约 0.9 m2
- 均匀的六角网格避免了方形网格的边角畸变
- 高效的邻域遍历和层次化的父子关系
- 支持 Python、JavaScript、Java、Go、Rust、PostgreSQL（h3-pg）和 DuckDB 的绑定

### 应用场景

- 网约车需求聚合（Uber 的原始用例）
- 大规模空间连接（将两个数据集转换为 H3 索引后进行连接）
- 点聚合和密度分析
- 多分辨率空间分析
- 大型点数据集可视化（将百万级点聚合到六角网格）

```python
# Python 示例
import h3

# 将经纬度转换为分辨率 9 的 H3 索引
h3_index = h3.latlng_to_cell(39.9, 116.4, 9)
print(h3_index)  # 例如 '891f0c4a4c7ffff'

# 获取六角网格边界的经纬度对
boundary = h3.cell_to_boundary(h3_index)

# 获取相邻六角网格（距离为 1 的环）
neighbors = h3.grid_ring(h3_index, 1)

# 获取更粗分辨率的父网格
parent = h3.cell_to_parent(h3_index, 7)

# 用 H3 网格填充多边形
polygon = h3.LatLngPoly(
    [(39.8, 116.3), (40.0, 116.3), (40.0, 116.5), (39.8, 116.5)]
)
cells = h3.polygon_to_cells(polygon, 9)
print(f"多边形包含 {len(cells)} 个分辨率 9 的 H3 网格")
```

```sql
-- PostgreSQL 中的 H3（h3-pg 扩展）
CREATE EXTENSION h3;
CREATE EXTENSION h3_postgis;  -- 用于 PostGIS 集成

-- 将点索引到 H3 网格
SELECT h3_lat_lng_to_cell(geom, 9) AS h3_index,
       COUNT(*) AS point_count
FROM my_points
GROUP BY h3_index;

-- 获取六角边界的 PostGIS 几何
SELECT h3_cell_to_boundary_geometry(h3_lat_lng_to_cell(geom, 7)) AS hex_geom
FROM my_points;
```

## 现代地理空间文件格式

### GeoParquet

云原生地理空间数据的新兴标准。GeoParquet 以 Apache Parquet 格式存储矢量数据，具有标准化的几何编码和空间元数据。

- **规范版本**：1.1
- **链接**：[geoparquet.org](https://geoparquet.org) | [github.com/opengeospatial/geoparquet](https://github.com/opengeospatial/geoparquet)
- **重要性**：列式存储支持快速分析查询；Parquet 是数据湖的通用语言；GeoParquet 在 GIS 与现代数据生态系统（Spark、DuckDB、Polars、BigQuery）之间架起桥梁。

```python
# 使用 GeoPandas 读取 GeoParquet
import geopandas as gpd
gdf = gpd.read_parquet("buildings.parquet")

# 写入 GeoParquet
gdf.to_parquet("output.parquet")
```

### FlatGeobuf

一种高性能的地理数据二进制编码格式，针对流式传输和通过 HTTP 范围请求进行空间过滤进行了优化。

- **链接**：[flatgeobuf.org](https://flatgeobuf.org) | [github.com/flatgeobuf/flatgeobuf](https://github.com/flatgeobuf/flatgeobuf)
- **重要性**：文件中内置空间索引，允许浏览器仅获取所需的要素（HTTP 范围请求）。非常适合大型数据集的 Web 地图。

```bash
# 从 GeoJSON 创建 FlatGeobuf
ogr2ogr -f FlatGeobuf output.fgb input.geojson

# 在 DuckDB 中读取
SELECT * FROM ST_Read('output.fgb') WHERE ST_Intersects(geom, ST_MakeEnvelope(116, 39, 117, 40));
```
