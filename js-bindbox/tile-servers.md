# 瓦片服务器与服务

> 用于向 Web 地图客户端提供地图瓦片（矢量和栅格）的自托管和云端解决方案。

> **快速推荐**
> - **最先进**: [PMTiles](https://github.com/protomaps/PMTiles) -- 从单个文件在任意 CDN/S3 上实现无服务器瓦片服务
> - **最佳免费**: [Martin](https://github.com/maplibre/martin) -- 极速 Rust 瓦片服务器，直接从 PostGIS 读取
> - **最快上手**: PMTiles -- 上传一个文件到 S3/CloudFlare R2，即可使用

---

## PMTiles (Protomaps) -- 无服务器革命

**PMTiles** 是一种单文件归档格式，用于瓦片数据，完全不需要瓦片服务器。瓦片通过 HTTP 范围请求从任何静态托管（S3、CloudFlare R2、GitHub Pages、任意 CDN）提供。

- **规范：** [github.com/protomaps/PMTiles](https://github.com/protomaps/PMTiles)
- **核心优势：** 零基础设施——无需瓦片服务器、无需数据库、无需 Docker 容器
- **支持：** 矢量瓦片（MVT）和栅格瓦片（PNG/JPEG/WebP）
- **生态系统：** CLI 工具、MapLibre 插件、Leaflet 插件、QGIS 支持

### PMTiles 为何重要

| 传统瓦片 | PMTiles |
|-------------------|---------|
| 需要瓦片服务器（Martin、TileServer GL 等） | 无需服务器 |
| 需要数据库（PostGIS）或文件目录 | 单个 `.pmtiles` 文件 |
| 扩展 = 更多服务器 | 扩展 = CDN 自动处理 |
| 运维负担：Docker、监控、补丁 | 上传文件即完成 |
| 成本：服务器 + 带宽 | 成本：仅存储 + 带宽 |

### 生成 PMTiles

```bash
# 安装 tippecanoe（矢量瓦片构建工具）
brew install tippecanoe  # macOS
# 或从源码构建：github.com/felt/tippecanoe

# 将 GeoJSON 转换为 PMTiles
tippecanoe -o output.pmtiles -z14 -Z0 --drop-densest-as-needed input.geojson

# 将 MBTiles 转换为 PMTiles
pmtiles convert input.mbtiles output.pmtiles
```

### 在 MapLibre 中使用 PMTiles

```bash
npm install pmtiles maplibre-gl
```

```javascript
import maplibregl from 'maplibre-gl';
import { Protocol } from 'pmtiles';

// 注册 PMTiles 协议
const protocol = new Protocol();
maplibregl.addProtocol('pmtiles', protocol.tile);

const map = new maplibregl.Map({
  container: 'map',
  style: {
    version: 8,
    sources: {
      mydata: {
        type: 'vector',
        url: 'pmtiles://https://your-cdn.com/data.pmtiles'
      }
    },
    layers: [{
      id: 'my-layer',
      type: 'fill',
      source: 'mydata',
      'source-layer': 'your_layer_name',
      paint: { 'fill-color': '#088', 'fill-opacity': 0.6 }
    }]
  }
});
```

---

## 自托管瓦片服务器

### Martin (MapLibre)

- **源码：** [github.com/maplibre/martin](https://github.com/maplibre/martin)
- **语言：** Rust
- **核心功能：** PostGIS 数据源、MBTiles、PMTiles、精灵图、字体、健康检查
- **最适合：** 高性能 PostGIS 矢量瓦片服务

```bash
# Docker 快速启动
docker run -p 3000:3000 \
  -e DATABASE_URL=postgresql://user:pass@host/db \
  ghcr.io/maplibre/martin

# 或使用配置文件
martin --config config.yaml
```

```yaml
# martin config.yaml
postgres:
  connection_string: postgresql://user:pass@localhost/geodata
  auto_publish:
    tables: true
    functions: true

pmtiles:
  sources:
    basemap: /data/basemap.pmtiles

sprites:
  paths: /data/sprites

fonts:
  paths: /data/fonts
```

### TileServer GL

- **源码：** [github.com/maptiler/tileserver-gl](https://github.com/maptiler/tileserver-gl)
- **语言：** Node.js
- **核心功能：** MBTiles 服务、样式渲染、矢量转栅格、WMTS
- **最适合：** 服务预生成的 MBTiles 并提供栅格回退

```bash
# Docker 快速启动
docker run -it -v $(pwd)/data:/data -p 8080:8080 \
  maptiler/tileserver-gl --mbtiles /data/tiles.mbtiles
```

### pg_tileserv

- **源码：** [github.com/CrunchyData/pg_tileserv](https://github.com/CrunchyData/pg_tileserv)
- **语言：** Go
- **核心功能：** PostGIS 直出 MVT、基于函数的瓦片、自动发现
- **最适合：** 无需预处理的快速 PostGIS 矢量瓦片服务

```bash
export DATABASE_URL=postgresql://user:pass@localhost/geodata
pg_tileserv
# 自动发现所有 PostGIS 表并作为矢量瓦片服务
# 浏览：http://localhost:7800
```

### t-rex

- **源码：** [github.com/t-rex-tileserver/t-rex](https://github.com/t-rex-tileserver/t-rex)
- **语言：** Rust
- **核心功能：** PostGIS/GDAL 数据源、内置缓存、TOML 配置
- **最适合：** 从 PostGIS/GDAL 源生成和缓存瓦片

```toml
# t-rex config.toml
[service.mvt]
viewer = true

[datasource]
type = "postgis"
url = "postgresql://user:pass@localhost/geodata"

[[tileset]]
name = "buildings"

[[tileset.layer]]
name = "buildings"
table_name = "buildings"
geometry_field = "geom"
geometry_type = "POLYGON"
```

---

## 瓦片格式参考

### MVT (Mapbox Vector Tiles)

矢量瓦片数据编码的事实标准，使用 Protocol Buffer 格式。

- **编码：** Protocol Buffers (.pbf)
- **使用方式：** 通过 `/{z}/{x}/{y}.pbf` 端点按瓦片服务
- **规范：** [github.com/mapbox/vector-tile-spec](https://github.com/mapbox/vector-tile-spec)

### MBTiles

基于 SQLite 的容器格式，将瓦片集存储为单个文件。

- **格式：** SQLite 数据库，瓦片以 blob 存储
- **元数据：** 缩放范围、边界、格式（pbf/png/jpg）、署名
- **使用方式：** 被 TileServer GL、Martin、QGIS、Mapbox、tippecanoe 输出使用

```bash
# 检查 MBTiles 文件
sqlite3 tiles.mbtiles "SELECT name, value FROM metadata;"
# 提取单个瓦片
sqlite3 tiles.mbtiles "SELECT tile_data FROM tiles WHERE zoom_level=10 AND tile_column=512 AND tile_row=512;"
```

### PMTiles

单文件归档，内置目录，通过无服务器 HTTP 范围请求访问。

- **格式：** 自定义二进制格式，带有聚簇瓦片目录
- **优势：** 无需服务器——在任何支持范围请求的 HTTP 主机上运行
- **版本：** v3（当前版本），可选压缩（gzip、brotli、zstd）

### 格式对比

| 格式 | 需要服务器 | 单文件 | 动态源 | 压缩 | 最适合 |
|--------|----------------|-------------|-----------------|-------------|----------|
| `/{z}/{x}/{y}.pbf` | 是（任意 HTTP） | 否（目录） | 否 | 逐瓦片 gzip | 传统托管 |
| MBTiles | 是（瓦片服务器） | 是 | 否 | 逐瓦片（在 blob 中） | 离线、共享、归档 |
| PMTiles | 否（CDN/S3） | 是 | 否 | gzip/brotli/zstd | 无服务器、静态托管 |
| PostGIS -> MVT | 是（Martin、pg_tileserv） | 否 | 是（实时查询） | 逐瓦片 gzip | 动态/实时数据 |

---

## 云端瓦片服务

### Mapbox

- **官网：** [mapbox.com](https://www.mapbox.com)
- **瓦片：** 矢量和栅格、卫星、地形、交通
- **免费额度：** Web 端每月 200,000 瓦片请求
- **定价：** 超出免费额度按用量计费

### MapTiler

- **官网：** [maptiler.com](https://www.maptiler.com)
- **瓦片：** 矢量、栅格、山体阴影、卫星、基于 OpenStreetMap
- **免费额度：** 每月 100,000 瓦片请求
- **定价：** 从免费到企业级；另提供自托管的 MapTiler Server

### Stadia Maps

- **官网：** [stadiamaps.com](https://stadiamaps.com)
- **瓦片：** 矢量和栅格、Stamen 样式（Toner、Watercolor、Terrain）
- **免费额度：** 非商业用途每月 200,000 积分
- **定价：** 商业用途按用量计费

### 云服务快速定价对比

| 提供商 | 免费额度 | 矢量瓦片 | 卫星 | 地理编码 | 路径规划 |
|----------|-----------|-------------|-----------|-----------|---------|
| Mapbox | 20 万次请求/月 | 是 | 是 | 是 | 是 |
| MapTiler | 10 万次请求/月 | 是 | 是 | 是 | 否 |
| Stadia Maps | 20 万积分/月 | 是 | 否 | 是 (Pelias) | 否 |
| Protomaps (自建) | 无限（自托管） | 是 | 否 | 否 | 否 |

---

## PMTiles vs 传统瓦片服务器

| 方面 | CDN 上的 PMTiles | Martin/pg_tileserv | TileServer GL |
|--------|---------------|-------------------|---------------|
| **部署** | 上传文件到 S3/R2 | Docker + PostGIS | Docker + MBTiles |
| **动态数据** | 否（需重建文件） | 是（实时查询） | 否（静态 MBTiles） |
| **可扩展性** | CDN 级别（无限） | 需要水平扩展 | 需要水平扩展 |
| **大规模成本** | 存储 + CDN 带宽 | 计算 + 数据库 + 带宽 | 计算 + 带宽 |
| **延迟** | CDN 边缘，约 10-50ms | 取决于服务器位置 | 取决于服务器位置 |
| **最适合场景** | 数据不常变化 | 数据频繁变化 | 需要栅格回退 |

> **结论：** 如果你的数据不经常变化，CDN 上的 PMTiles 是最简单、最经济且最具扩展性的方案。如果需要从 PostGIS 实时查询，Martin 是最先进的自托管服务器。

---

## 对比表

| 服务器 | 矢量 | 栅格 | 数据源 | 协议 | 最适合 |
|--------|--------|--------|--------|----------|----------|
| PMTiles | 是 | 是 | 静态文件 | HTTP Range | 无服务器 / 静态托管 |
| Martin | 是 | 否 | PostGIS、MBTiles、PMTiles | HTTP | 高性能 PostGIS 服务 |
| TileServer GL | 是 | 是（渲染） | MBTiles | HTTP、WMTS | MBTiles + 栅格回退 |
| pg_tileserv | 是 | 否 | PostGIS | HTTP | 零配置 PostGIS 瓦片 |
| t-rex | 是 | 否 | PostGIS、GDAL | HTTP | 瓦片生成 + 缓存 |
| Mapbox | 是 | 是 | 云端 | HTTP | 全栈云地图 |
| MapTiler | 是 | 是 | 云端 | HTTP | 云瓦片，可自托管 |
| Stadia Maps | 是 | 是 | 云端 | HTTP | 免费非商业瓦片 |

## 部署快速参考

```bash
# PMTiles：上传并服务（零运维）
aws s3 cp output.pmtiles s3://my-bucket/tiles/
# 直接使用：pmtiles://https://my-bucket.s3.amazonaws.com/tiles/output.pmtiles

# Martin：Docker Compose
docker compose up -d  # 在 docker-compose.yml 中配置 PostGIS + Martin

# TileServer GL：一行命令
docker run -v ./tiles:/data -p 8080:8080 maptiler/tileserver-gl

# pg_tileserv：二进制程序
DATABASE_URL=postgres://... pg_tileserv --port 7800
```
