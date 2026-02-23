# JavaScript 空间分析

> 用于执行地理空间分析、坐标转换和空间索引的客户端和服务端 JavaScript 库。

> **快速推荐**
> - **最先进**: [Turf.js](https://turfjs.org) -- 模块化、可 tree-shaking，覆盖 90% 的浏览器端空间操作
> - **最佳免费**: [H3-js](https://h3geo.org) -- Uber 的六边形空间索引，非常适合聚合和分析
> - **最快上手**: [Turf.js](https://turfjs.org) -- `npm install @turf/turf` 一行命令即可开始分析

## Turf.js

最流行的 JavaScript 地理空间分析库，提供一整套模块化的空间操作。

- **官网：** [turfjs.org](https://turfjs.org)
- **核心优势：** 模块化（可 tree-shaking）、原生 GeoJSON、全面的操作集
- **最适合：** 客户端空间分析、要素操作、测量

### 安装

```bash
# 完整库
npm install @turf/turf

# 单独模块（推荐，减小打包体积）
npm install @turf/buffer @turf/intersect @turf/centroid
```

### 操作目录

| 分类 | 操作 | 文档 |
|----------|-----------|------|
| **测量** | distance、area、length、along、midpoint、center、centroid、bbox | [turfjs.org/docs/#measurement](https://turfjs.org/docs/#measurement) |
| **变换** | buffer、union、intersect、difference、dissolve、simplify、bezierSpline | [turfjs.org/docs/#transformation](https://turfjs.org/docs/#transformation) |
| **分类** | pointsWithinPolygon、tag、nearest、tin、voronoi | [turfjs.org/docs/#classification](https://turfjs.org/docs/#classification) |
| **聚合** | collect、clustersDbscan、clustersKmeans | [turfjs.org/docs/#aggregation](https://turfjs.org/docs/#aggregation) |
| **插值** | interpolate、isobands、isolines、planepoint、tin | [turfjs.org/docs/#interpolation](https://turfjs.org/docs/#interpolation) |
| **网格** | hexGrid、pointGrid、squareGrid、triangleGrid | [turfjs.org/docs/#grids](https://turfjs.org/docs/#grids) |
| **布尔** | booleanContains、booleanCrosses、booleanOverlap、booleanWithin | [turfjs.org/docs/#booleans](https://turfjs.org/docs/#booleans) |
| **连接** | tag、spatialJoin（通过 pointsWithinPolygon） | [turfjs.org/docs/#joins](https://turfjs.org/docs/#joins) |

### 常用操作示例

```javascript
import * as turf from '@turf/turf';

// 对点进行 5 千米缓冲
const point = turf.point([116.4, 39.9]);
const buffered = turf.buffer(point, 5, { units: 'kilometers' });

// 计算多边形面积（平方米）
const area = turf.area(polygon);

// 多边形内的点
const within = turf.pointsWithinPolygon(pointCollection, polygon);

// 两点之间的距离（千米）
const dist = turf.distance(
  turf.point([116.4, 39.9]),
  turf.point([121.5, 31.2]),
  { units: 'kilometers' }
);

// 在边界框上生成六边形网格
const bbox = [116.0, 39.5, 117.0, 40.5];
const hexgrid = turf.hexGrid(bbox, 2, { units: 'kilometers' });
```

---

## JSTS

Java Topology Suite (JTS) 的 JavaScript 移植版，提供稳健的计算几何操作。

- **仓库：** [github.com/bjornharrtell/jsts](https://github.com/bjornharrtell/jsts)
- **核心优势：** 拓扑正确性、完整 JTS API、精度模型
- **最适合：** 复杂多边形操作、拓扑验证、精度敏感的分析

### 安装

```bash
npm install jsts
```

### 用法及与 Turf.js 的比较

```javascript
import { GeoJSONReader, GeoJSONWriter } from 'jsts/org/locationtech/jts/io';
import { BufferOp } from 'jsts/org/locationtech/jts/operation/buffer';

const reader = new GeoJSONReader();
const writer = new GeoJSONWriter();

// 读取 GeoJSON、缓冲、写回
const geom = reader.read(geojsonPolygon);
const buffered = BufferOp.bufferOp(geom, 0.01); // 度
const result = writer.write(buffered);
```

| 方面 | Turf.js | JSTS |
|--------|---------|------|
| API 风格 | 函数式，GeoJSON 输入/输出 | 面向对象，JTS 兼容 |
| 拓扑正确性 | 大多数情况良好 | 保证（精度模型） |
| 打包体积 | 可 tree-shaking，单模块体积小 | 完整约 200 KB |
| 最适合 | 90% 的空间操作 | 边界情况、验证、拓扑 |

> **经验法则：** 优先使用 Turf.js。当遇到拓扑边界情况（自相交多边形、布尔运算精度误差）时再使用 JSTS。

---

## Proj4js

用于不同地图投影之间坐标转换的 JavaScript 库。

- **仓库：** [github.com/proj4js/proj4js](https://github.com/proj4js/proj4js)
- **核心优势：** 支持数千种 CRS 定义、EPSG 代码、自定义投影
- **最适合：** 在浏览器中重投影不同坐标系统之间的数据

### 安装

```bash
npm install proj4
```

```javascript
import proj4 from 'proj4';

// WGS84 转 Web 墨卡托
const result = proj4('EPSG:4326', 'EPSG:3857', [116.4, 39.9]);
console.log(result); // [12958175.4, 4852834.1]

// 注册自定义投影（例如 CGCS2000 / 中国带）
proj4.defs('EPSG:4547',
  '+proj=tmerc +lat_0=0 +lon_0=114 +k=1 +x_0=500000 +y_0=0 ' +
  '+ellps=GRS80 +units=m +no_defs'
);

const cgcs = proj4('EPSG:4326', 'EPSG:4547', [114.0, 30.5]);
```

> **提示：** 在 [epsg.io](https://epsg.io) 查找 proj4 字符串——按 EPSG 代码搜索并复制 Proj4js 定义。

---

## geotiff.js

直接在浏览器中读取和解析 GeoTIFF / Cloud Optimized GeoTIFF (COG) 文件。

- **仓库：** [github.com/geotiffjs/geotiff.js](https://github.com/geotiffjs/geotiff.js)
- **核心优势：** COG 支持（HTTP 范围请求）、多波段、兼容 Web Worker
- **最适合：** 在客户端加载栅格数据（高程、卫星影像、分析结果）

### 安装

```bash
npm install geotiff
```

```javascript
import { fromUrl } from 'geotiff';

// 从 URL 读取 Cloud Optimized GeoTIFF
const tiff = await fromUrl('https://example.com/data/elevation.tif');
const image = await tiff.getImage();
const data = await image.readRasters();

console.log('Width:', image.getWidth());
console.log('Height:', image.getHeight());
console.log('Bands:', data.length);
console.log('Pixel [0][0]:', data[0][0]); // 第一波段，第一个像素
```

---

## loam（WebAssembly 版 GDAL）

将 GDAL 编译为 WebAssembly，在浏览器中运行栅格/矢量地理空间操作。

- **仓库：** [github.com/azavea/loam](https://github.com/azavea/loam)
- **核心优势：** 浏览器中的真实 GDAL，支持 140+ 种栅格/矢量格式、重投影、变形
- **最适合：** 无需服务器的格式转换、重投影和栅格分析

### 安装

```bash
npm install loam
```

```javascript
import loam from 'loam';

await loam.initialize();

// 打开 GeoTIFF 并重投影
const dataset = await loam.open(file);
const info = await dataset.convert(['-t_srs', 'EPSG:4326']);
const reprojected = await info.bytes();
```

> **注意：** loam 加载约 10 MB 的 WASM 二进制文件。最适合无法使用服务端处理的工具/应用场景。

---

## H3-js（六边形空间索引）

Uber H3 分层六边形空间索引系统的 JavaScript 绑定。

- **官网：** [h3geo.org](https://h3geo.org)
- **仓库：** [github.com/uber/h3-js](https://github.com/uber/h3-js)
- **核心优势：** 分层分辨率（0-15）、均匀面积六边形、快速邻域/环操作
- **最适合：** 空间聚合、分析、网格化分析、将点数据连接到区域

### 安装

```bash
npm install h3-js
```

```javascript
import { latLngToCell, cellToBoundary, gridDisk, cellToLatLng } from 'h3-js';

// 将经纬度转换为分辨率 7 的 H3 单元格
const h3Index = latLngToCell(39.9, 116.4, 7);
console.log(h3Index); // 例如 '872830828ffffff'

// 获取六边形边界的 [lat, lng] 对
const boundary = cellToBoundary(h3Index);

// 获取 2 环内的所有六边形
const neighbors = gridDisk(h3Index, 2);

// 将点聚合到六边形分箱中
const hexCounts = {};
points.forEach(p => {
  const cell = latLngToCell(p.lat, p.lng, 7);
  hexCounts[cell] = (hexCounts[cell] || 0) + 1;
});
```

| H3 分辨率 | 平均六边形面积 | 使用场景 |
|---------------|-------------|----------|
| 3 | ~12,400 km^2 | 国家/大陆级分析 |
| 5 | ~253 km^2 | 区域聚合 |
| 7 | ~5.16 km^2 | 城市级分析 |
| 9 | ~0.105 km^2 | 社区级 |
| 11 | ~0.002 km^2 | 街道级 |

---

## Flatbush / RBush

用于快速点和矩形查询的高性能空间索引库。

### Flatbush

- **类型：** 静态空间索引（R-tree）
- **最适合：** 为大型静态数据集建索引，实现快速空间查询
- **性能：** 对批量加载数据极快

### RBush

- **类型：** 动态空间索引（R-tree）
- **最适合：** 频繁变化的数据、实时应用
- **性能：** 支持插入/删除操作

### 安装

```bash
npm install flatbush rbush
```

```javascript
import Flatbush from 'flatbush';

// 索引 100 万个边界框
const index = new Flatbush(points.length);
points.forEach(p => index.add(p.minX, p.minY, p.maxX, p.maxY));
index.finish();

// 查询：查找所有与边界框相交的项
const results = index.search(116.0, 39.5, 117.0, 40.5);
// results = 原始数据中的索引数组
```

| 库 | 类型 | 插入/删除 | 批量加载 | 内存 | 最适合 |
|---------|------|---------------|-----------|--------|----------|
| Flatbush | 静态 R-tree | 不支持 | 支持 | 低 | 大型静态数据集 |
| RBush | 动态 R-tree | 支持 | 支持 | 中等 | 动态实时数据 |

---

## 常用操作配方

| 配方 | 使用的库 | 描述 |
|--------|---------------|-------------|
| 点在多边形内查询 | Turf.js + RBush | 快速空间过滤点 |
| 缓冲与融合 | Turf.js | 服务区域生成 |
| 重投影与分析 | Proj4js + Turf.js | 在投影坐标系中分析数据 |
| 拓扑验证 | JSTS | 验证和修复多边形几何 |
| 最近邻搜索 | Flatbush + Turf.js | 高效查找最近要素 |
| 六边形分箱与聚合 | H3-js | 将点数据聚合到均匀六边形 |
| 栅格值提取 | geotiff.js + Turf.js | 在点位置采样高程/栅格值 |

### 配方：带空间索引的点在多边形内查询

```javascript
import RBush from 'rbush';
import * as turf from '@turf/turf';

// 对多边形建立空间索引
const tree = new RBush();
polygons.features.forEach((f, i) => {
  const [minX, minY, maxX, maxY] = turf.bbox(f);
  tree.insert({ minX, minY, maxX, maxY, index: i });
});

// 对每个点，通过边界框找到候选多边形，然后精确测试
points.features.forEach(pt => {
  const [x, y] = pt.geometry.coordinates;
  const candidates = tree.search({ minX: x, minY: y, maxX: x, maxY: y });
  for (const c of candidates) {
    if (turf.booleanPointInPolygon(pt, polygons.features[c.index])) {
      pt.properties.region = polygons.features[c.index].properties.name;
      break;
    }
  }
});
```
