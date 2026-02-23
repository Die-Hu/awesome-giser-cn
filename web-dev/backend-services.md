# 后端服务

地理空间后端服务处理从瓦片生成和要素 API 到地理编码和路由的一切。本指南涵盖主要的开源选项、OGC 兼容服务，以及如何为项目选择合适的工具。

> **快速推荐**
> - **PostGIS 矢量瓦片:** Martin（Rust，最快）或 pg_tileserv（Go，零配置）
> - **PostGIS 要素 API:** pg_featureserv 或 FastAPI + GeoAlchemy2
> - **COG 栅格瓦片:** TiTiler（Python，动态）
> - **完整 OGC 合规:** GeoServer 或 pygeoapi
> - **瓦片生成管线:** Tippecanoe（GeoJSON 转 PMTiles/MBTiles）

---

## 瓦片服务器

瓦片服务器从地理空间数据源生成和提供地图瓦片（栅格或矢量）。它们是大多数 Web 地图应用的骨干。

### GeoServer

功能最丰富的开源地理空间服务器。支持 WMS、WFS、WMTS、WCS 和 OGC API 标准。

- **语言**: Java
- **数据源**: PostGIS, Shapefile, GeoTIFF, GeoPackage 等
- **优势**: 完整 OGC 合规，SLD 样式，内置管理 UI
- **劣势**: 资源占用大，依赖 Java，配置复杂

### MapServer

基于 C 语言的轻量级地图服务器，在 GIS 社区有悠久历史。

- **语言**: C
- **数据源**: PostGIS, Shapefile, GeoTIFF, OGR/GDAL 数据源
- **优势**: 渲染快，内存占用低，Mapfile 配置
- **劣势**: 配置不够直观，社区比 GeoServer 小

### Martin

用 Rust 编写的快速、轻量级 PostGIS 矢量瓦片服务器。

- **语言**: Rust
- **数据源**: PostGIS, MBTiles, PMTiles
- **优势**: 极速，资源占用低，设置简单
- **劣势**: 仅矢量瓦片，不支持栅格

### pg_tileserv

以最少配置直接从 PostGIS 提供矢量瓦片。

- **语言**: Go
- **数据源**: 仅 PostGIS
- **优势**: 零配置，自动发现表/函数，轻量
- **劣势**: 仅 PostGIS，样式选项有限

### 瓦片服务器比较

| 服务器 | 语言 | 矢量瓦片 | 栅格瓦片 | OGC 支持 | 管理 UI | 最佳适用 |
|--------|------|---------|---------|---------|--------|---------|
| GeoServer | Java | 是 | 是 | 完整 | 是 | 企业 / OGC 合规 |
| MapServer | C | 有限 | 是 | WMS/WFS | 否 | 高性能栅格 |
| Martin | Rust | 是 | 否 | 否 | 否 | 快速矢量瓦片服务 |
| pg_tileserv | Go | 是 | 否 | 否 | 否 | 快速 PostGIS 原型 |
| [TiTiler](https://developmentseed.org/titiler/) | Python | 否 | 是（COG 动态） | 否 | 否 | COG 动态栅格瓦片 |
| [Terracotta](https://terracotta-python.readthedocs.io/) | Python | 否 | 是 | 否 | 否 | 轻量栅格瓦片 |
| [pg_featureserv](https://access.crunchydata.com/documentation/pg_featureserv/) | Go | GeoJSON 要素 | 否 | 部分（OGC API Features） | 否 | PostGIS RESTful 要素服务 |

### pg_featureserv

直接从 PostGIS 表和函数提供 GeoJSON 要素。是 pg_tileserv 的伴侣。

- **语言**: Go
- **数据源**: 仅 PostGIS
- **优势**: 自动发现表/函数，过滤，分页，OGC API Features 兼容
- **劣势**: 仅 PostGIS，只读

### TiTiler: COG 动态栅格瓦片

TiTiler 从云优化 GeoTIFF 动态生成栅格瓦片，实现 Serverless 栅格瓦片服务。

- **语言**: Python (FastAPI)
- **数据源**: S3、本地或任何 HTTP 端点上的 COG 文件
- **优势**: 动态波段运算，色表，统计端点，STAC 集成
- **劣势**: 每次请求都需要计算（无预渲染）

### Tippecanoe: 矢量瓦片生成管线

[Tippecanoe](https://github.com/felt/tippecanoe) 将 GeoJSON/FlatGeobuf/CSV 转换为优化的矢量瓦片集（PMTiles 或 MBTiles）。

```bash
# 自动缩放级别和简化生成 PMTiles
tippecanoe -o buildings.pmtiles \
  --minimum-zoom=2 --maximum-zoom=14 \
  --drop-densest-as-needed \
  --extend-zooms-if-still-dropping \
  buildings.geojson
```

---

## API 框架

### FastAPI + GIS (Python)

FastAPI 配合 Shapely、GeoPandas 和 asyncpg 构建高性能地理空间 API。

```python
from fastapi import FastAPI
from geojson_pydantic import FeatureCollection

app = FastAPI()

@app.get("/features", response_model=FeatureCollection)
async def get_features(bbox: str = None):
    # 查询 PostGIS 并返回 GeoJSON
    ...
```

- **优势**: 异步，自动生成文档，类型安全，Python GIS 生态
- **最佳适用**: 现代 Python GIS API

### Express + Turf.js (Node.js)

Express.js 配合 Turf.js 进行服务端地理空间操作。

- **优势**: JavaScript 全栈，大型 npm 生态
- **最佳适用**: JavaScript 团队，Socket.io 实时应用

### Django + GeoDjango (Python)

Django 内置 GIS 框架，ORM 支持空间查询。

- **优势**: 管理界面，ORM 空间查询，成熟生态
- **最佳适用**: 数据管理应用，CRUD 密集型工作流

### FastAPI + SQLAlchemy + GeoAlchemy2 模式

现代异步 Python API，通过 ORM 进行 PostGIS 空间查询。

```python
from fastapi import FastAPI, Query
from sqlalchemy.ext.asyncio import create_async_engine, AsyncSession
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column
from geoalchemy2 import Geometry
from geoalchemy2.functions import ST_AsGeoJSON, ST_MakeEnvelope, ST_Intersects
import json

app = FastAPI()
engine = create_async_engine("postgresql+asyncpg://user:pass@localhost/gisdb")

class Base(DeclarativeBase):
    pass

class Building(Base):
    __tablename__ = "buildings"
    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str]
    geom = mapped_column(Geometry("POLYGON", srid=4326))

@app.get("/buildings")
async def get_buildings(
    bbox: str = Query(..., description="minx,miny,maxx,maxy")
):
    coords = [float(c) for c in bbox.split(",")]
    async with AsyncSession(engine) as session:
        result = await session.execute(
            select(Building.id, Building.name, ST_AsGeoJSON(Building.geom))
            .where(ST_Intersects(Building.geom, ST_MakeEnvelope(*coords, 4326)))
            .limit(1000)
        )
        return {"type": "FeatureCollection", "features": [
            {"type": "Feature", "properties": {"id": r[0], "name": r[1]},
             "geometry": json.loads(r[2])} for r in result
        ]}
```

### Express + Turf.js 示例

```javascript
const express = require('express');
const turf = require('@turf/turf');

const app = express();

app.post('/api/buffer', express.json(), (req, res) => {
  const { geojson, distance } = req.body;
  const buffered = turf.buffer(geojson, distance, { units: 'kilometers' });
  res.json(buffered);
});

app.listen(3000);
```

---

## OGC 服务

### 传统服务

| 服务 | 全称 | 用途 |
|------|------|------|
| WMS | Web 地图服务 | 渲染后的地图图片 |
| WFS | Web 要素服务 | 矢量要素访问（GML/GeoJSON） |
| WMTS | Web 地图瓦片服务 | 预渲染瓦片访问 |
| WCS | Web 覆盖服务 | 栅格数据访问 |
| WPS | Web 处理服务 | 服务端地理处理 |

### 现代 OGC API

OGC 正在从基于 XML 的服务过渡到 RESTful JSON API：

| OGC API | 替代 | 格式 | 状态 |
|---------|------|------|------|
| OGC API - Features | WFS | GeoJSON | 已批准 |
| OGC API - Tiles | WMTS | MVT / PNG | 已批准 |
| OGC API - Maps | WMS | PNG / JPEG | 草案 |
| OGC API - Processes | WPS | JSON | 已批准 |
| OGC API - Coverages | WCS | COG / GeoTIFF | 草案 |
| OGC API - Records | CSW | JSON | 草案 |

**规范:** [ogcapi.ogc.org](https://ogcapi.ogc.org/)

**实现:** [pygeoapi](https://pygeoapi.io/) (Python), [ldproxy](https://github.com/interactive-instruments/ldproxy) (Java), [GeoServer 2.24+](https://geoserver.org/) (OGC API 模块), [QGIS Server](https://qgis.org/en/site/about/features.html)

---

## 地理编码服务

地理编码将地址转换为坐标（正向）以及坐标转换为地址（反向）。

| 服务 | 类型 | 可自托管 | API 限制 | 最佳适用 |
|------|------|---------|---------|---------|
| Nominatim | 正向/反向 | 是 | 有频率限制 | 基于 OpenStreetMap 的地理编码 |
| Pelias | 正向/反向 | 是 | 无限制（自托管） | 自定义部署 |
| Photon | 正向/反向 | 是 | 无限制（自托管） | 快速自动补全 |
| Mapbox Geocoding | 正向/反向 | 否 | 按请求付费 | 商业应用 |
| Google Geocoding | 正向/反向 | 否 | 按请求付费 | 高精度，全球覆盖 |

**自托管 Nominatim:** `docker run -it -e PBF_URL=https://download.geofabrik.de/europe-latest.osm.pbf mediagis/nominatim:4.4`

**自托管 Pelias:** 参见 [pelias/docker](https://github.com/pelias/docker) 了解使用 OSM + OpenAddresses 数据的 Docker Compose 设置。

---

## 路由引擎

路由引擎计算道路网络上两点之间的路径。

| 引擎 | 语言 | 算法 | 功能 | 最佳适用 |
|------|------|------|------|---------|
| OSRM | C++ | 收缩层次 | 快速，汽车/自行车/步行配置 | 高性能路由 |
| Valhalla | C++ | 双向 A* | 逐步导航，等时线，地图匹配 | 功能全面的路由 |
| GraphHopper | Java | CH + A* | 多配置，高程 | 带高程的灵活路由 |
| pgRouting | SQL (C) | Dijkstra, A* 等 | 基于 SQL，PostGIS 集成 | 数据库集成路由 |

**OSRM 快速开始:** `docker run -t -v "${PWD}:/data" ghcr.io/project-osrm/osrm-backend osrm-extract -p /opt/car.lua /data/map.osm.pbf && docker run -t -p 5000:5000 ghcr.io/project-osrm/osrm-backend osrm-routed /data/map.osrm`

**路由请求:** `GET http://localhost:5000/route/v1/driving/13.388860,52.517037;13.397634,52.529407?overview=full`

---

## 服务比较

| 服务 | 类型 | 语言 | OGC 支持 | 可自托管 | 最佳适用 |
|------|------|------|---------|---------|---------|
| GeoServer | 瓦片/要素服务器 | Java | 完整 | 是 | 企业 OGC 合规 |
| Martin | 瓦片服务器 | Rust | 否 | 是 | 快速矢量瓦片 |
| pg_tileserv | 瓦片服务器 | Go | 否 | 是 | 快速 PostGIS 原型 |
| FastAPI | API 框架 | Python | 通过插件 | 是 | 现代 Python API |
| GeoDjango | API 框架 | Python | 通过插件 | 是 | 管理后台密集应用 |
| Nominatim | 地理编码 | C++ | 否 | 是 | OSM 地理编码 |
| OSRM | 路由 | C++ | 否 | 是 | 高性能路由 |
| Valhalla | 路由 | C++ | 否 | 是 | 功能全面的路由 |

### 资源需求

| 服务 | 最低内存 | CPU | 磁盘 | 设置复杂度 |
|---|---|---|---|---|
| GeoServer | 2 GB | 2 核 | 1 GB+ | 中等（Java, 配置） |
| Martin | 128 MB | 1 核 | 极少 | 低（单二进制文件） |
| pg_tileserv | 64 MB | 1 核 | 极少 | 极低（自动发现） |
| pg_featureserv | 64 MB | 1 核 | 极少 | 极低（自动发现） |
| TiTiler | 512 MB | 1 核 | 极少 | 低（pip install） |
| Nominatim | 2 GB+ | 2 核 | 50 GB+（全球） | 高（数据导入） |
| OSRM | 4 GB+ | 2 核 | 10 GB+ | 中等（数据预处理） |
