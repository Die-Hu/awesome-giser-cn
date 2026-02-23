# Python 地理空间技术栈

> 每位 GIS 专业人员都应了解的 Python 库精选指南，按用途分类：核心 I/O、可视化、分析和云端大规模处理。

> **快速推荐**
> - **从这里开始：** GeoPandas + Shapely + Rasterio（核心 I/O）
> - **笔记本中最佳可视化：** Lonboard（快速，GPU 加速）或 Folium（经典交互式）
> - **无需 PostGIS 的本地分析：** DuckDB Spatial + GeoParquet
> - **云原生栅格：** xarray + rioxarray + stackstac
> - **轨迹数据：** MovingPandas

---

## 目录

- [核心库](#核心库)
- [可视化](#可视化)
- [分析](#分析)
- [云端与大数据](#云端与大数据)
- [环境搭建](#环境搭建)
- [常用配方](#常用配方)

---

## 核心库

任何 Python 地理空间工作流的基础。这些库处理空间数据的读取、写入、操作和转换。

| 库 | 用途 | 核心功能 | 安装 |
|---|---|---|---|
| [GeoPandas](https://geopandas.org/) | 矢量数据分析 | 空间数据的 DataFrame API、空间连接、叠加、融合 | `conda install geopandas` |
| [Shapely](https://shapely.readthedocs.io/) | 几何操作 | 缓冲、交集、合并、凸包、STRtree 空间索引 | `pip install shapely` |
| [Fiona](https://fiona.readthedocs.io/) | 矢量文件 I/O | 读写 Shapefile、GeoJSON、GPKG、GML；OGR 封装 | `conda install fiona` |
| [Rasterio](https://rasterio.readthedocs.io/) | 栅格文件 I/O | 读写 GeoTIFF、窗口读取、掩模、重投影 | `conda install rasterio` |
| [PyProj](https://pyproj4.github.io/pyproj/) | CRS 转换 | PROJ 绑定、CRS 对象、坐标转换 | `pip install pyproj` |
| [GDAL/OGR (osgeo)](https://gdal.org/api/python.html) | 底层空间 I/O | 完整 GDAL/OGR API、格式支持、高性能 | `conda install gdal` |
| [GeoAlchemy2](https://geoalchemy-2.readthedocs.io/) | PostGIS + SQLAlchemy | 通过 ORM 进行空间查询、WKT/WKB、空间索引 | `pip install geoalchemy2` |
| [GeoArrow](https://geoarrow.org/) + [GeoParquet](https://geoparquet.org/) | 列式空间数据 | 零拷贝交换、快速 I/O、与 Arrow 生态系统互操作 | `pip install geoarrow-pyarrow` |

### 版本兼容性（Python 3.10 / 3.11 / 3.12）

所有主要库（GeoPandas 1.0+、Shapely 2.0+、Rasterio 1.3+、Fiona 1.9+、PyProj 3.6+）均支持 Python 3.10 到 3.12。Shapely 2.0 移除了 `speedups` 模块，将 GEOS 作为默认后端。GeoPandas 1.0 需要 Shapely 2.0+。建议使用 `conda-forge` 频道以获得最佳兼容性。

---

## 可视化

用于创建静态地图、交互式 Web 地图和 3D 可视化的库。

| 库 | 用途 | 核心功能 | 安装 |
|---|---|---|---|
| [Matplotlib](https://matplotlib.org/) + GeoPandas | 静态地图 | 出版级质量、完全控制、子图支持 | `pip install matplotlib` |
| [Folium](https://python-visualization.github.io/folium/) | 交互式 Web 地图 | Leaflet.js 封装、分级统计图、标记、热力图 | `pip install folium` |
| [Plotly](https://plotly.com/python/) | 交互式图表 + 地图 | Mapbox 集成、scatter_mapbox、choropleth_mapbox | `pip install plotly` |
| [Pydeck](https://deckgl.readthedocs.io/) | 3D Web 地图 | deck.gl 绑定、大数据集、GPU 渲染 | `pip install pydeck` |
| [Contextily](https://contextily.readthedocs.io/) | 底图瓦片 | 为 matplotlib/GeoPandas 图添加底图 | `pip install contextily` |
| [Datashader](https://datashader.org/) | 大数据栅格化 | 渲染数百万点、动态重聚合 | `conda install datashader` |
| [Lonboard](https://developmentseed.org/lonboard/) | 笔记本快速 Web 地图 | GPU 加速，在 Jupyter 中处理数百万要素 | `pip install lonboard` |

### 选择可视化库

- **Jupyter 中快速探索：** Lonboard（大数据集最快）或 Folium（更简单的 API）
- **出版级静态地图：** Matplotlib + GeoPandas + Contextily
- **交互式仪表盘：** Plotly 或 Pydeck
- **数百万点：** Datashader（服务端）或 Lonboard（客户端 WebGL）

---

## 分析

用于空间统计、地统计学和空间建模的库。

| 库 | 用途 | 核心功能 | 安装 |
|---|---|---|---|
| [PySAL](https://pysal.org/) | 空间分析套件 | 权重、自相关、聚类、回归、不等式 | `conda install pysal` |
| [Scikit-learn](https://scikit-learn.org/) | 机器学习 | 分类、回归、聚类（结合空间特征使用） | `pip install scikit-learn` |
| [SciPy (spatial)](https://docs.scipy.org/doc/scipy/reference/spatial.html) | 空间算法 | KDTree、Voronoi、Delaunay、凸包、距离矩阵 | `pip install scipy` |
| [MovingPandas](https://movingpandas.github.io/movingpandas/) | 轨迹分析 | 移动数据、速度、方向、分割、聚合 | `conda install movingpandas` |
| [xarray-spatial](https://xarray-spatial.readthedocs.io/) | 栅格分析 | 焦点运算、分区运算、表面分析、邻近度、路径查找（基于 xarray） | `pip install xarray-spatial` |
| [NetworkX](https://networkx.org/) + [OSMnx](https://osmnx.readthedocs.io/) | 网络分析 | 基于图的路径规划、中心性、等时圈、OSM 下载 | `pip install osmnx` |
| [Tobler](https://pysal.org/tobler/) | 面积插值 | 人口密度制图、面积守恒插值、基于模型的方法 | `pip install tobler` |
| [pointpats](https://pysal.org/pointpats/) | 点模式分析 | 样方分析、最近邻、K 函数、G 函数 | `pip install pointpats` |

### 应该使用哪个分析库？

- **空间连接、叠加、融合：** GeoPandas
- **自相关、聚类、回归：** PySAL
- **点模式分析：** pointpats (Python) 或 spatstat (R)
- **网络路径规划和可达性：** OSMnx + NetworkX
- **轨迹/移动数据：** MovingPandas
- **栅格焦点、分区、表面分析：** xarray-spatial
- **面积插值（人口普查区、区域）：** Tobler
- **空间特征上的通用 ML：** scikit-learn + XGBoost

---

## 云端与大数据

用于处理大规模地理空间数据、云优化格式和分布式计算的库。

| 库 | 用途 | 核心功能 | 安装 |
|---|---|---|---|
| [xarray](https://docs.xarray.dev/) | N 维数组 | NetCDF、Zarr、标签维度、惰性加载 | `conda install xarray` |
| [rioxarray](https://corteva.github.io/rioxarray/) | xarray + Rasterio | CRS 感知的 xarray、裁剪、重投影、to_raster | `pip install rioxarray` |
| [Dask-GeoPandas](https://dask-geopandas.readthedocs.io/) | 并行 GeoPandas | 分布式空间操作、内存外处理 | `pip install dask-geopandas` |
| [stackstac](https://stackstac.readthedocs.io/) | STAC + xarray | 将 STAC 项加载为 xarray DataArrays、惰性云访问 | `pip install stackstac` |
| [Planetary Computer SDK](https://planetarycomputer.microsoft.com/) | 微软数据目录 | 通过 STAC + Dask 访问 Sentinel、Landsat、NAIP | `pip install planetary-computer` |
| [Google Earth Engine (ee)](https://earthengine.google.com/) | 云端地理处理 | 服务端计算、PB 级影像数据 | `pip install earthengine-api` |
| [DuckDB (spatial)](https://duckdb.org/docs/extensions/spatial.html) | 分析型 SQL | 快速本地分析、空间扩展、Parquet/GeoParquet | `pip install duckdb` |

### DuckDB Spatial：无需 PostGIS 的本地分析

DuckDB Spatial 是本地地理空间分析的革命性工具。它在本地文件上提供类似 PostGIS 的 SQL 空间函数——无需数据库服务器。可直接读取 GeoParquet、Shapefile、GeoJSON 和 FlatGeobuf。

```python
import duckdb

con = duckdb.connect()
con.install_extension("spatial")
con.load_extension("spatial")

# 读取 GeoParquet 并执行空间 SQL
con.sql("""
    SELECT name, ST_Area(geom) as area
    FROM 'buildings.parquet'
    WHERE ST_Within(geom, ST_GeomFromText('POLYGON((...))'))
""")
```

### GeoArrow / GeoParquet 生态系统

GeoParquet 是列式地理空间数据的新兴标准。它提供比 Shapefile 快 10-100 倍的 I/O，并与 Arrow 生态系统集成，实现 Python、R、DuckDB 和 WASM 之间的零拷贝数据交换。

```python
import geopandas as gpd

# 读写 GeoParquet（GeoPandas 1.0+ 内置）
gdf = gpd.read_parquet("data.parquet")
gdf.to_parquet("output.parquet")
```

### 云平台成本对比

| 平台 | 免费额度 | 按需付费 | 最适合 |
|---|---|---|---|
| Google Earth Engine | 研究免费 | 企业定价 | PB 级遥感分析 |
| Microsoft Planetary Computer | 免费（Hub 访问） | Azure 计算成本 | 基于 STAC 的数据访问 |
| AWS (S3 + Lambda) | 5 GB S3、100 万次 Lambda | ~$0.023/GB 存储 | 自定义管线 |
| 本地 (DuckDB + GeoParquet) | 免费 | 仅硬件成本 | 隐私敏感、离线场景 |

---

## 环境搭建

### 推荐：Conda (Mamba)

Conda 处理 pip 经常难以搞定的 C/C++ 依赖（GDAL、GEOS、PROJ）。

```bash
# 安装 mamba（更快的 conda）
conda install -n base -c conda-forge mamba

# 创建地理空间环境
mamba create -n geo python=3.11 \
  geopandas rasterio fiona shapely pyproj \
  matplotlib folium plotly pydeck contextily \
  pysal scikit-learn scipy xarray rioxarray \
  jupyterlab ipywidgets

# 激活
conda activate geo
```

### 替代方案：Pip + 系统 GDAL

如果你更喜欢 pip，先安装系统 GDAL：

```bash
# Ubuntu/Debian
sudo apt-get install gdal-bin libgdal-dev
export GDAL_VERSION=$(gdal-config --version)

# 然后 pip 安装
pip install GDAL==$GDAL_VERSION
pip install geopandas rasterio fiona shapely pyproj
```

### Docker

用于可复现环境，使用预构建的地理空间 Docker 镜像：

```dockerfile
FROM ghcr.io/osgeo/gdal:ubuntu-small-3.8.0
RUN pip install geopandas rasterio pysal scikit-learn folium
```

### Docker Compose：JupyterLab + PostGIS

```yaml
version: '3.8'
services:
  postgis:
    image: postgis/postgis:16-3.4
    environment:
      POSTGRES_DB: gisdb
      POSTGRES_USER: gis
      POSTGRES_PASSWORD: gispass
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data

  jupyter:
    image: quay.io/jupyter/scipy-notebook:latest
    ports:
      - "8888:8888"
    volumes:
      - ./notebooks:/home/jovyan/work
    environment:
      JUPYTER_ENABLE_LAB: "yes"
    command: >
      bash -c "pip install geopandas rasterio fiona shapely pyproj
      folium contextily pysal scikit-learn duckdb lonboard &&
      start-notebook.sh --NotebookApp.token=''"
    depends_on:
      - postgis

volumes:
  pgdata:
```

---

## 常用配方

常用操作的快速参考。每个配方都是自包含的代码片段。

### 读取 Shapefile 并重投影

```python
import geopandas as gpd

gdf = gpd.read_file("input.shp")
gdf_utm = gdf.to_crs(epsg=32633)  # 重投影到 UTM Zone 33N
gdf_utm.to_file("output.gpkg", driver="GPKG")
```

### 空间连接（点在多边形内）

```python
points = gpd.read_file("points.geojson")
polygons = gpd.read_file("zones.gpkg")
joined = gpd.sjoin(points, polygons, how="inner", predicate="within")
```

### 缓冲与融合

```python
gdf["geometry"] = gdf.geometry.buffer(500)  # 500 米缓冲（投影坐标系）
dissolved = gdf.dissolve(by="category")
```

### 分区统计（栅格 + 矢量）

```python
from rasterstats import zonal_stats
stats = zonal_stats("zones.geojson", "elevation.tif",
                    stats=["mean", "min", "max", "std"])
```

### 从 S3 读取云优化 GeoTIFF (COG)

```python
import rioxarray
ds = rioxarray.open_rasterio(
    "https://example.com/data/cog.tif",
    overview_level=2  # 以降低分辨率读取
)
```

### 用 Folium 创建分级统计图

```python
import folium
m = folium.Map(location=[40, -100], zoom_start=4)
folium.Choropleth(
    geo_data=gdf.__geo_interface__,
    data=gdf, columns=["id", "population"],
    key_on="feature.properties.id",
    fill_color="YlOrRd"
).add_to(m)
```

### 使用 Dask-GeoPandas 并行处理

```python
import dask_geopandas
ddf = dask_geopandas.from_geopandas(gdf, npartitions=8)
result = ddf.geometry.buffer(100).compute()
```

---

[返回数据分析](README.md) · [返回主 README](../README.md)
