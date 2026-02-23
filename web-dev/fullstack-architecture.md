# 全栈 GIS 架构

设计地理空间 Web 应用需要仔细考虑数据从采集到渲染的流转方式。本指南涵盖架构模式、常见技术栈、API 设计策略和参考架构，帮助你构建可扩展的 GIS 应用。

> **快速推荐**
> - **现代全栈:** PostGIS + Martin + MapLibre + React/Next.js
> - **零基础设施:** S3/R2 COG + PMTiles + 静态前端
> - **企业/OGC:** PostGIS + GeoServer + Leaflet
> - **最快原型:** DuckDB + PMTiles + Deck.gl
> - **基于标准的 API:** OGC API Features/Tiles（替代 WMS/WFS）

---

## 架构模式

### 单体 vs 微服务 GIS

在单体架构和微服务架构之间选择取决于团队规模、数据复杂性和可扩展性需求。

**单体架构**

单个应用处理数据采集、处理、服务和渲染。适合较小团队和较简单的用例。

```
┌─────────────────────────────────────────┐
│            单体应用                       │
│  ┌──────┐ ┌──────┐ ┌───────┐ ┌───────┐ │
│  │ 采集 │ │ 存储 │ │ 服务  │ │ 渲染  │ │
│  └──────┘ └──────┘ └───────┘ └───────┘ │
│            ┌──────────┐                  │
│            │ PostGIS  │                  │
│            └──────────┘                  │
└─────────────────────────────────────────┘
```

**微服务架构**

每个关注点是一个独立服务，有各自的扩展配置。适合大型团队和复杂工作负载。

```
┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐
│  采集    │  │  瓦片    │  │  API     │  │  前端    │
│  服务    │  │  服务器  │  │  网关    │  │  应用    │
└────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘
     │             │             │              │
     ▼             ▼             ▼              ▼
┌──────────────────────────────────────────────────────┐
│                 PostGIS / 对象存储                     │
└──────────────────────────────────────────────────────┘
```

### 决策标准

选择**单体**当：小团队（<5人），单一数据源，简单的读多写少工作负载，快速上市。

选择**微服务**当：瓦片和 API 需要独立扩展，多数据源（PostGIS + S3 + 外部 API），团队可以负责各自服务，需要独立部署。

---

## 常见技术栈

### 栈 1: PostGIS + GeoServer + Leaflet

传统的开源 GIS 技术栈。文档完善，广泛使用，符合标准。

- **数据库**: PostgreSQL / PostGIS
- **瓦片服务器**: GeoServer (WMS, WFS, WMTS)
- **前端**: Leaflet 及其插件
- **最佳适用**: 企业 GIS，OGC 兼容系统

### 栈 2: PostGIS + FastAPI + MapLibre

现代的基于 Python 的技术栈，优化了矢量瓦片和开发体验。

- **数据库**: PostgreSQL / PostGIS
- **API / 瓦片**: FastAPI + pg_tileserv 或 Martin
- **前端**: MapLibre GL JS
- **最佳适用**: 现代 Web 应用，矢量瓦片工作流

### 栈 3: DuckDB + PMTiles + Deck.gl

Serverless 友好的技术栈，用于大规模数据可视化。

- **数据库**: DuckDB（带空间扩展）或平面文件（GeoParquet）
- **瓦片**: 预生成的 PMTiles 放在 CDN 上
- **前端**: Deck.gl 或 MapLibre GL JS
- **最佳适用**: 数据可视化，静态托管，分析仪表板

### 栈 4: PostGIS + Django/GeoDjango + OpenLayers

功能齐全的 Python Web 框架，内置 GIS 支持。

- **数据库**: PostgreSQL / PostGIS
- **API**: Django + GeoDjango（管理后台, ORM, REST 框架）
- **前端**: OpenLayers
- **最佳适用**: 数据管理应用，管理后台密集型工作流

### 栈 5: PostGIS + Martin + MapLibre + Next.js（现代全栈）

2025 年最流行的生产 Web GIS 应用技术栈。

- **数据库**: PostgreSQL / PostGIS
- **瓦片服务器**: Martin（Rust 编写，极速矢量瓦片）
- **前端**: Next.js + MapLibre GL JS + react-map-gl
- **API**: Next.js API 路由或独立 FastAPI 服务
- **最佳适用**: 生产应用，SSR 友好，现代开发体验

### 栈 6: S3 COG + PMTiles + 静态托管（Serverless）

零基础设施模式，用于数据可视化和分析仪表板。

- **栅格**: 云优化 GeoTIFF 放在 S3/R2 上，通过 TiTiler 或直接 range request 提供
- **矢量**: PMTiles 放在 CDN 上（Cloudflare R2 免费出站流量）
- **前端**: 静态站点（Vite + MapLibre 或 Deck.gl），部署到 Vercel/Netlify
- **最佳适用**: 公共数据门户，成本敏感项目，静态数据集

### OGC API 模式（现代标准）

WMS/WFS/WMTS 的现代替代。RESTful，基于 JSON，OpenAPI 文档化。

- **服务器**: pygeoapi, ldproxy, 或 GeoServer 2.24+
- **标准**: OGC API - Features (GeoJSON), OGC API - Tiles (MVT/PNG)
- **前端**: 任何地图库（MapLibre, Leaflet, OpenLayers）
- **最佳适用**: 政府，INSPIRE 合规，互操作系统

---

## 技术栈比较

| 技术栈 | 复杂度 | 可扩展性 | 成本 | 最佳适用 |
|-------|-------|---------|------|---------|
| PostGIS + GeoServer + Leaflet | 中等 | 中等 | 低 | 企业 / OGC 合规 |
| PostGIS + FastAPI + MapLibre | 中等 | 高 | 低 | 现代矢量瓦片应用 |
| DuckDB + PMTiles + Deck.gl | 低 | 高 | 极低 | Serverless / 静态托管 |
| PostGIS + Django + OpenLayers | 中等 | 中等 | 低 | 管理后台 / 数据管理 |
| PostGIS + Martin + MapLibre + Next.js | 中等 | 高 | 低 | 现代生产应用 |
| S3 COG + PMTiles + 静态 | 极低 | 极高 | 极低 | Serverless / 静态数据 |
| pygeoapi + PostGIS | 中等 | 中等 | 低 | OGC API 合规 |

### 月成本估算（中小规模）

| 技术栈 | 托管 | 数据库 | CDN | 月总计 |
|---|---|---|---|---|
| PostGIS + Martin + Next.js | $20 (VPS) | 已含 | $0-10 | ~$20-30 |
| DuckDB + PMTiles + Vercel | $0 (Vercel 免费) | 不适用 | $0 (R2) | ~$0-5 |
| PostGIS + GeoServer | $40（需要更多内存） | 已含 | $0-10 | ~$40-50 |
| 托管服务（AWS RDS + ECS） | $50-100 | $30-50 | $10-30 | ~$90-180 |

---

## 参考架构

### 典型 Web GIS 应用

```
                    ┌─────────────┐
                    │   浏览器    │
                    │  (MapLibre/ │
                    │   Leaflet)  │
                    └──────┬──────┘
                           │
                    ┌──────▼──────┐
                    │   CDN /     │
                    │   Nginx     │
                    └──────┬──────┘
                           │
              ┌────────────┼────────────┐
              │            │            │
       ┌──────▼──┐  ┌─────▼─────┐  ┌──▼───────┐
       │  瓦片   │  │  要素    │  │  搜索    │
       │  服务器 │  │  API     │  │  API     │
       │ (Martin)│  │ (FastAPI)│  │(Pelias)  │
       └────┬────┘  └─────┬─────┘  └──┬───────┘
            │             │            │
            └─────────────┼────────────┘
                          │
                   ┌──────▼──────┐
                   │   PostGIS   │
                   └─────────────┘
```

---

## 地理空间 API 设计

### REST vs GraphQL vs gRPC

| 方案 | 优势 | 劣势 | 最佳适用 |
|------|------|------|---------|
| REST | 简单，可缓存，工具完善 | 过度获取，端点多 | 公共 API，瓦片服务 |
| GraphQL | 灵活查询，单端点 | 复杂空间查询，缓存困难 | 功能丰富的应用 |
| gRPC | 高性能，流式传输 | 浏览器支持，调试困难 | 服务间通信 |
| OGC API | 基于标准，互操作 | 灵活性较低 | 政府 / 企业 |

### 端点示例

**REST:**
```
GET /api/features?bbox=-122.5,37.7,-122.3,37.8&limit=100
GET /api/tiles/{z}/{x}/{y}.mvt
```

**OGC API - Features:**
```
GET /collections/buildings/items?bbox=-122.5,37.7,-122.3,37.8&limit=100
GET /collections/buildings/items/{featureId}
```

**OGC API - Tiles:**
```
GET /collections/buildings/tiles/WebMercatorQuad/{z}/{x}/{y}?f=mvt
```

### OGC API

现代 OGC API 是 RESTful 和基于 JSON 的，替代传统 XML 服务：

- **OGC API - Features**: 替代 WFS，提供 GeoJSON
- **OGC API - Tiles**: 替代 WMTS，提供矢量/栅格瓦片
- **OGC API - Maps**: 替代 WMS，提供渲染后的地图图片
- **OGC API - Processes**: 替代 WPS，执行服务端操作

---

## 数据流

典型的地理空间数据管线分为五个阶段：

```
采集  ──▶  验证  ──▶  存储  ──▶  服务  ──▶  渲染
  │          │          │         │          │
  │          │          │         │          │
Shapefile  模式检查   PostGIS  瓦片服务器  MapLibre
GeoJSON    CRS变换    S3/COG   REST API   Leaflet
GeoPackage 拓扑修复   GeoParquet OGC API  Deck.gl
CSV/GPS    去重       DuckDB   GraphQL    OpenLayers
```

### 阶段详情

1. **采集**: 从上传、API、传感器或 ETL 管线接收数据
2. **验证**: 检查模式，转换 CRS，修复拓扑，去重
3. **存储**: 写入 PostGIS、对象存储（COG/PMTiles）或文件格式（GeoParquet）
4. **服务**: 通过瓦片服务器、要素 API 或 OGC 兼容服务暴露
5. **渲染**: 使用基于 WebGL 或 SVG 的地图库在浏览器中显示

### 采集示例（Python）

```python
# 上传 Shapefile，验证并存储到 PostGIS
import geopandas as gpd
from sqlalchemy import create_engine

gdf = gpd.read_file("upload.shp")
gdf = gdf.to_crs(epsg=4326)  # 标准化 CRS
assert gdf.geometry.is_valid.all(), "发现无效几何"
engine = create_engine("postgresql://user:pass@localhost/gisdb")
gdf.to_postgis("features", engine, if_exists="append")
```
