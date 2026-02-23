# 性能优化

地理空间应用通常需要处理大数据集、复杂几何和实时渲染需求。本指南涵盖了从数据库查询到浏览器渲染的全栈优化策略。

> **快速推荐**
> - **零基础设施瓦片服务:** PMTiles 放在 CDN 上（Cloudflare R2 免费出站流量）
> - **矢量瓦片生成:** Tippecanoe（标准工具）
> - **云端栅格访问:** 云优化 GeoTIFF 配合 HTTP range request
> - **客户端地理处理:** WebAssembly（GEOS 通过 geos-wasm，Proj 通过 proj4js）
> - **最快渲染:** MapLibre GL JS 或 Deck.gl（基于 WebGL）

---

## 矢量瓦片优化

矢量瓦片是将大型要素数据集传送到浏览器的最高效方式。适当的优化可以将瓦片大小减少 10 倍或更多。

### Tippecanoe

Mapbox 的 tippecanoe 是生成优化矢量瓦片集的标准工具。

关键策略：

- **简化**: 在较低缩放级别减少顶点数量（`--simplification`）
- **要素丢弃**: 在较低缩放级别移除不太重要的要素（`--drop-densest-as-needed`）
- **属性过滤**: 仅包含所需属性（`--include`）
- **缩放范围**: 为每个图层设置合适的最小/最大缩放（`--minimum-zoom`, `--maximum-zoom`）
- **瓦片大小限制**: 限制瓦片大小以防止渲染缓慢（`--maximum-tile-bytes`）

```bash
tippecanoe -o output.pmtiles \
  --minimum-zoom=2 --maximum-zoom=14 \
  --simplification=10 \
  --drop-densest-as-needed \
  --include=name,type,population \
  input.geojson
```

### 几何简化

| 算法 | 用途 | 库 |
|------|------|---|
| Douglas-Peucker | 通用简化 | GEOS, Shapely, Turf |
| Visvalingam-Whyatt | 基于面积，更好的视觉质量 | Topojson, Mapshaper |
| 拓扑保持 | 共享边界（行政区域） | Mapshaper, PostGIS |

### PMTiles: 零基础设施瓦片服务

[PMTiles](https://protomaps.com/docs/pmtiles) 是一种单文件瓦片归档格式，支持 HTTP range request，无需瓦片服务器。

```javascript
// MapLibre + PMTiles 协议
import { Protocol } from 'pmtiles';
import maplibregl from 'maplibre-gl';

const protocol = new Protocol();
maplibregl.addProtocol('pmtiles', protocol.tile);

const map = new maplibregl.Map({
  style: {
    sources: {
      buildings: {
        type: 'vector',
        url: 'pmtiles://https://r2.example.com/buildings.pmtiles'
      }
    },
    layers: [{ id: 'buildings', type: 'fill', source: 'buildings', 'source-layer': 'buildings' }]
  }
});
```

**部署:** 将 `.pmtiles` 文件上传到 S3/R2/GCS 并设置 CORS 头。无需服务器。

### 文件大小前后对比

| 数据集 | GeoJSON | Shapefile | PMTiles (z2-14) | 缩减率 |
|---|---|---|---|---|
| 美国县界（3K 要素） | 45 MB | 12 MB | 3 MB | 93% |
| 纽约建筑（100 万要素） | 2.1 GB | 800 MB | 120 MB | 94% |
| 全球行政边界 | 350 MB | 150 MB | 25 MB | 93% |

---

## 栅格优化

### 云优化 GeoTIFF (COG)

COG 允许对云存储上的栅格数据进行高效的 range request 访问，无需下载整个文件。

```bash
gdal_translate input.tif output_cog.tif \
  -of COG \
  -co COMPRESS=ZSTD \
  -co OVERVIEW_RESAMPLING=AVERAGE \
  -co BLOCKSIZE=512
```

### 关键栅格优化技术

| 技术 | 目的 | 工具 |
|------|------|------|
| 概览（金字塔） | 低缩放级别快速显示 | gdaladdo |
| 压缩（ZSTD, LZW, JPEG） | 减小文件大小 | gdal_translate |
| 切片（内部瓦片） | 启用部分读取 | gdal_translate (-co TILED=YES) |
| COG 转换 | 云原生访问 | gdal_translate (-of COG) |
| 波段缩减 | 移除未使用的波段 | gdal_translate (-b) |
| 位深优化 | 在可能的地方降低精度 | gdal_translate (-ot) |

### COG 读取模式（客户端）

云优化 GeoTIFF 允许通过 HTTP range request 读取特定区域，无需下载整个文件。

```javascript
import GeoTIFF from 'geotiff';

// 从远程 COG 读取特定范围框
const tiff = await GeoTIFF.fromUrl('https://s3.example.com/data.tif');
const image = await tiff.getImage();
const data = await image.readRasters({
  bbox: [-122.5, 37.7, -122.3, 37.9],
  width: 256,
  height: 256
});
```

### 压缩比较（1 GB 未压缩 GeoTIFF）

| 压缩方式 | 文件大小 | 读取速度 | 最佳适用 |
|---|---|---|---|
| 无压缩 | 1000 MB | 最快 | 本地 SSD |
| LZW | 450 MB | 快 | 通用 |
| ZSTD | 380 MB | 快 | 现代系统（最佳比率+速度） |
| DEFLATE | 420 MB | 中等 | 最大兼容性 |
| JPEG（有损） | 120 MB | 快 | 视觉影像（RGB） |
| LERC | 350 MB | 快 | 浮点高程数据 |

---

## 空间索引策略

空间索引显著加速涉及位置过滤、最近邻搜索和空间连接的查询。

### 索引类型

| 索引类型 | 最佳适用 | 实现 |
|---------|---------|------|
| R-tree (GiST) | 通用空间查询，范围框 | PostGIS（默认），SQLite |
| SP-GiST | 点数据，四叉树式分区 | PostGIS |
| BRIN | 具有空间局部性的超大表 | PostGIS |
| H3 | 六边形网格聚合，分析 | H3 库，DuckDB |
| S2 | 全球球面索引，BigQuery | Google S2，BigQuery |
| Geohash | 简单的前缀式邻近 | Redis，Elasticsearch |

### PostGIS 索引技巧

```sql
-- 标准空间索引
CREATE INDEX idx_geom ON my_table USING GIST (geom);

-- 特定要素类型的部分索引
CREATE INDEX idx_buildings ON my_table USING GIST (geom)
  WHERE type = 'building';

-- 大型时空数据的 BRIN 索引
CREATE INDEX idx_brin ON sensor_data USING BRIN (geom, timestamp);
```

### HTTP Range Request 用于空间数据

Range request 让客户端只获取大文件中需要的字节。支持 range request 的关键格式：

| 格式 | 类型 | Range Request 支持 | 用途 |
|---|---|---|---|
| COG（云优化 GeoTIFF） | 栅格 | 原生（内部瓦片 + 概览） | 遥感，高程 |
| PMTiles | 矢量/栅格瓦片 | 原生（目录 + 瓦片数据） | CDN 地图瓦片 |
| GeoParquet | 矢量 | 通过 Parquet 行组 | 大型矢量数据集 |
| FlatGeobuf | 矢量 | 通过空间索引 + HTTP range | 流式矢量要素 |

### WebAssembly 客户端地理处理

WASM 使浏览器中以接近原生速度运行空间操作成为可能。

| 库 | 用途 | 大小 | 性能 |
|---|---|---|---|
| [geos-wasm](https://github.com/nicklockwood/geos-wasm) | GEOS 操作（缓冲、相交、合并） | ~500 KB | 接近原生 |
| [proj4js](https://github.com/proj4js/proj4js) | CRS 转换 | ~100 KB | 快 |
| [Turf.js](https://turfjs.org/) | 空间分析（JS，非 WASM） | 可按需引入 | 简单操作效果好 |
| [loaders.gl](https://loaders.gl/) | 解析空间格式（Shapefile, GeoPackage） | 模块化 | 良好 |
| [DuckDB-WASM](https://duckdb.org/docs/api/wasm/) | 浏览器中 SQL 分析 | ~10 MB | 接近原生 |

---

## 前端渲染优化

### WebGL 渲染

基于 WebGL 的渲染器（MapLibre, Deck.gl）相比 SVG/DOM 渲染器（Leaflet）可以处理数十万要素。

| 技术 | 描述 | 库 |
|------|------|---|
| GPU 渲染 | 将几何卸载到 GPU | MapLibre, Deck.gl |
| 实例化渲染 | 重复要素复用几何 | Deck.gl |
| 二进制数据传输 | 使用二进制格式跳过 JSON 解析 | Deck.gl（binary） |

### Web Workers

将繁重计算卸载到后台线程以保持 UI 响应。

- 几何操作（简化、缓冲）
- 数据解析（CSV, GeoJSON）
- 空间查询（点在多边形内、最近邻）

### 虚拟化

仅渲染当前视口中可见的要素。大多数地图库对瓦片自动执行此操作，但自定义图层可能需要手动视口裁剪。

### Web Worker 示例

```javascript
// worker.js
import * as turf from '@turf/turf';
self.onmessage = (e) => {
  const { geojson, distance } = e.data;
  const buffered = turf.buffer(geojson, distance, { units: 'kilometers' });
  self.postMessage(buffered);
};

// main.js
const worker = new Worker('worker.js', { type: 'module' });
worker.postMessage({ geojson: featureCollection, distance: 5 });
worker.onmessage = (e) => map.getSource('buffer').setData(e.data);
```

---

## 缓存策略

| 策略 | 层级 | 工具 | 最佳适用 |
|------|------|------|---------|
| 瓦片缓存 | 服务器 | GeoWebCache, Varnish, nginx | 栅格/矢量瓦片复用 |
| CDN | 网络 | CloudFront, Cloudflare, Fastly | 全球瓦片分发 |
| Service Worker | 浏览器 | Workbox, 自定义 SW | 离线地图，重复访问 |
| HTTP 缓存 | 浏览器 | Cache-Control 头 | 静态瓦片，不频繁更新 |
| 内存缓存 | 服务器 | Redis, Memcached | 要素 API 响应 |
| 浏览器存储 | 浏览器 | IndexedDB, Cache API | 离线要素存储 |

### 缓存失效

- 在瓦片 URL 中使用基于内容的哈希进行缓存刷新
- 设置适当的 `Cache-Control` / `ETag` 头
- 考虑频繁更新数据的瓦片过期策略

### Nginx 瓦片缓存配置

```nginx
proxy_cache_path /var/cache/tiles levels=1:2 keys_zone=tiles:10m max_size=10g inactive=30d;

location /tiles/ {
    proxy_pass http://martin:3000/;
    proxy_cache tiles;
    proxy_cache_valid 200 30d;
    add_header X-Cache-Status $upstream_cache_status;
    add_header Cache-Control "public, max-age=2592000";
}
```

---

## 数据库优化

### PostGIS 性能

#### 索引

```sql
-- 确保空间索引存在
CREATE INDEX IF NOT EXISTS idx_geom ON features USING GIST (geom);

-- 分析表统计信息供查询规划器使用
ANALYZE features;

-- 按空间索引聚簇表以提高局部性
CLUSTER features USING idx_geom;
```

#### 查询优化

- 使用 `ST_Intersects` 配合范围框过滤器（`&&` 操作符）
- 优先使用 `ST_DWithin` 而非 `ST_Distance < X`（索引友好）
- 在服务较低缩放级别时在查询中使用 `ST_Simplify`
- 限制返回的列和行

#### 连接池

使用 PgBouncer 或内置连接池（SQLAlchemy, asyncpg）避免连接开销。

| 工具 | 类型 | 最佳适用 |
|------|------|---------|
| PgBouncer | 外部连接池 | 高并发应用 |
| pgpool-II | 外部连接池 + 负载均衡 | 读副本 |
| SQLAlchemy pool | 应用级 | Python 应用 |
| asyncpg pool | 应用级（异步） | FastAPI / 异步 Python |

### EXPLAIN ANALYZE 示例

```sql
-- 范围框查询（高效使用空间索引）
EXPLAIN ANALYZE
SELECT id, name, ST_AsGeoJSON(geom)
FROM buildings
WHERE geom && ST_MakeEnvelope(-122.5, 37.7, -122.3, 37.9, 4326);

-- 距离查询（索引友好版本）
EXPLAIN ANALYZE
SELECT id, name FROM buildings
WHERE ST_DWithin(geom, ST_SetSRID(ST_MakePoint(-122.4, 37.8), 4326), 0.01);
-- 使用 ST_DWithin 替代 ST_Distance < X 以利用索引
```

---

## 基准测试工具和指标

| 工具 | 测量 | 用途 |
|------|------|------|
| pgbench + 自定义 SQL | 数据库查询吞吐量 | PostGIS 查询性能 |
| k6 / wrk | HTTP 请求吞吐量 | 瓦片服务器负载测试 |
| Lighthouse | 前端性能分数 | 整体 Web 性能 |
| Chrome DevTools（Performance） | 渲染帧率，JS 执行 | 地图渲染性能 |
| tippecanoe --stats | 瓦片大小统计 | 矢量瓦片优化 |
| gdalinfo | 栅格文件结构 | COG 验证 |

### 关键监控指标

- **瓦片响应时间**: 缓存 < 200ms，生成 < 1s
- **首个瓦片时间**: 初始地图加载速度
- **帧率**: 地图交互时目标 60fps
- **要素查询时间**: 典型空间查询 < 500ms
- **瓦片大小**: 矢量瓦片 < 500KB，理想 < 256KB
