# 2D 地图库

> 用于渲染交互式 2D Web 地图的核心 JavaScript 库。

> **快速推荐**
> - **最先进**: [MapLibre GL JS](https://maplibre.org) -- 开源矢量瓦片 + WebGL，社区活跃度极高
> - **最佳免费**: [Leaflet](https://leafletjs.com) -- 零成本，700+ 插件，极简 API
> - **最快上手**: [MapTiler SDK](https://docs.maptiler.com/sdk-js/) -- 预配置的 MapLibre 封装，内置底图

## Leaflet

轻量级、移动端友好的交互式地图库，拥有庞大的插件生态系统。

- **官网：** [leafletjs.com](https://leafletjs.com)
- **核心优势：** 简洁 API、丰富插件（700+）、优秀文档
- **最适合：** 快速原型、标准 Web 地图、移动端优先项目

### 安装

```bash
npm install leaflet
```

**CDN：**
```html
<link rel="stylesheet" href="https://unpkg.com/leaflet@1.9/dist/leaflet.css" />
<script src="https://unpkg.com/leaflet@1.9/dist/leaflet.js"></script>
```

### 快速上手

```javascript
import L from 'leaflet';
import 'leaflet/dist/leaflet.css';

const map = L.map('map').setView([39.9, 116.4], 10);
L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
  attribution: '&copy; OpenStreetMap contributors'
}).addTo(map);

L.marker([39.9, 116.4]).addTo(map).bindPopup('Beijing');
```

### 热门插件

| 插件 | 安装 | 用途 |
|--------|---------|---------|
| [Leaflet.markercluster](https://github.com/Leaflet/Leaflet.markercluster) | `npm i leaflet.markercluster` | 密集点数据的动画标记聚合 |
| [Leaflet.heat](https://github.com/Leaflet/Leaflet.heat) | `npm i leaflet.heat` | 基于 Canvas 的轻量热力图图层 |
| [Leaflet.draw](https://github.com/Leaflet/Leaflet.draw) | `npm i leaflet-draw` | 绘制和编辑矢量图形（多边形、圆形、矩形） |
| [Leaflet-Geoman](https://github.com/geoman-io/leaflet-geoman) | `npm i @geoman-io/leaflet-geoman-free` | Leaflet.draw 的现代替代方案，支持吸附 |
| [leaflet-omnivore](https://github.com/mapbox/leaflet-omnivore) | `npm i @mapbox/leaflet-omnivore` | 加载 CSV、KML、GPX、TopoJSON、WKT |

```javascript
// 标记聚合示例
import 'leaflet.markercluster';
import 'leaflet.markercluster/dist/MarkerCluster.css';

const markers = L.markerClusterGroup();
data.features.forEach(f => {
  const [lng, lat] = f.geometry.coordinates;
  markers.addLayer(L.marker([lat, lng]));
});
map.addLayer(markers);
```

```javascript
// 热力图示例
import 'leaflet.heat';

const heat = L.heatLayer(
  points.map(p => [p.lat, p.lng, p.intensity]),
  { radius: 25, blur: 15, maxZoom: 17 }
).addTo(map);
```

---

## MapLibre GL JS

Mapbox GL JS 的开源分支，用于通过 WebGL 渲染矢量瓦片地图。

- **官网：** [maplibre.org](https://maplibre.org)
- **核心优势：** 矢量瓦片、平滑缩放/旋转、样式规范、WebGL 渲染
- **最适合：** 矢量瓦片地图、自定义样式、高性能渲染

### 安装

```bash
npm install maplibre-gl
```

**CDN：**
```html
<link rel="stylesheet" href="https://unpkg.com/maplibre-gl/dist/maplibre-gl.css" />
<script src="https://unpkg.com/maplibre-gl/dist/maplibre-gl.js"></script>
```

### 快速上手

```javascript
import maplibregl from 'maplibre-gl';
import 'maplibre-gl/dist/maplibre-gl.css';

const map = new maplibregl.Map({
  container: 'map',
  style: 'https://demotiles.maplibre.org/style.json',
  center: [116.4, 39.9],
  zoom: 10
});
```

### 数据驱动样式

```javascript
// 通过数据驱动的填充颜色实现分级统计图
map.on('load', () => {
  map.addSource('population', {
    type: 'geojson',
    data: '/data/regions.geojson'
  });

  map.addLayer({
    id: 'population-fill',
    type: 'fill',
    source: 'population',
    paint: {
      'fill-color': [
        'interpolate', ['linear'],
        ['get', 'density'],
        0,    '#f7fbff',
        50,   '#6baed6',
        200,  '#2171b5',
        1000, '#08306b'
      ],
      'fill-opacity': 0.75
    }
  });

  // 基于属性的等比圆
  map.addLayer({
    id: 'city-circles',
    type: 'circle',
    source: 'cities',
    paint: {
      'circle-radius': [
        'interpolate', ['linear'],
        ['get', 'population'],
        10000,  4,
        100000, 12,
        1000000, 24
      ],
      'circle-color': '#e31a1c',
      'circle-opacity': 0.7
    }
  });
});
```

---

## MapTiler SDK

基于 MapLibre GL JS 的开箱即用封装，预配置底图、地理编码和实用工具。

- **官网：** [docs.maptiler.com/sdk-js](https://docs.maptiler.com/sdk-js/)
- **核心优势：** 基于 MapLibre、免费底图额度、内置地理编码/地理定位、TypeScript 优先
- **最适合：** 从零到样式化矢量地图的最快路径

### 安装

```bash
npm install @maptiler/sdk
```

### 快速上手

```javascript
import * as maptilersdk from '@maptiler/sdk';
import '@maptiler/sdk/dist/maptiler-sdk.css';

maptilersdk.config.apiKey = 'YOUR_MAPTILER_KEY';

const map = new maptilersdk.Map({
  container: 'map',
  style: maptilersdk.MapStyle.STREETS,
  center: [116.4, 39.9],
  zoom: 10
});
```

> MapTiler SDK 与 MapLibre GL JS API 完全兼容——任何 MapLibre 插件或代码模式都可以直接使用。

---

## OpenLayers

功能齐全的企业级地图库，具有全面的格式和投影支持。

- **官网：** [openlayers.org](https://openlayers.org)
- **核心优势：** WMS/WFS/WMTS 支持、投影处理、功能丰富的 API
- **最适合：** 企业级 GIS、OGC 服务集成、复杂制图需求

### 安装

```bash
npm install ol
```

### 快速上手

```javascript
import Map from 'ol/Map';
import View from 'ol/View';
import TileLayer from 'ol/layer/Tile';
import OSM from 'ol/source/OSM';

const map = new Map({
  target: 'map',
  layers: [new TileLayer({ source: new OSM() })],
  view: new View({ center: [0, 0], zoom: 2 })
});
```

### OGC 服务集成

```javascript
import TileWMS from 'ol/source/TileWMS';

// WMS 图层
const wmsLayer = new TileLayer({
  source: new TileWMS({
    url: 'https://example.com/geoserver/wms',
    params: { LAYERS: 'topp:states', TILED: true },
    serverType: 'geoserver'
  })
});
map.addLayer(wmsLayer);
```

```javascript
import VectorSource from 'ol/source/Vector';
import GeoJSON from 'ol/format/GeoJSON';
import { bbox as bboxStrategy } from 'ol/loadingstrategy';

// WFS 矢量数据源
const wfsSource = new VectorSource({
  format: new GeoJSON(),
  url: (extent) => {
    return `https://example.com/geoserver/wfs?service=WFS&version=2.0.0` +
      `&request=GetFeature&typeName=topp:states&outputFormat=application/json` +
      `&srsname=EPSG:3857&bbox=${extent.join(',')},EPSG:3857`;
  },
  strategy: bboxStrategy
});
```

---

## 对比表

| 库 | 体积 (gzip) | 渲染方式 | 矢量瓦片 | 学习曲线 | 最适合 |
|---------|-------------|-----------|--------------|----------------|----------|
| Leaflet | ~40 KB | Canvas/SVG | 通过插件 | 低 | 简单地图、原型开发 |
| MapLibre GL JS | ~220 KB | WebGL | 原生支持 | 中等 | 矢量地图、自定义样式 |
| MapTiler SDK | ~230 KB | WebGL | 原生支持 | 低 | 快速矢量地图 |
| OpenLayers | ~160 KB | Canvas/WebGL | 原生支持 | 高 | 企业级、OGC 服务 |

### 渲染性能说明

- **Leaflet** 在 SVG 模式下可轻松处理约 1 万个要素；更大数据集可使用 Canvas 渲染器（`preferCanvas: true`）。
- **MapLibre GL JS** 通过矢量瓦片渲染 10 万+ 要素，在现代 GPU 上保持稳定 60fps。
- **OpenLayers** WebGL 渲染器（通过 `ol/layer/WebGLPoints`）可处理数百万个点。

---

## 决策流程图

```
开始
  |
  +-- 需要原生矢量瓦片支持？
  |     +-- 是 --> MapLibre GL JS（或 MapTiler SDK 以更快上手）
  |     +-- 否  |
  |             v
  +-- 需要 OGC 服务（WMS/WFS/WMTS）？
  |     +-- 是 --> OpenLayers
  |     +-- 否  |
  |             v
  +-- 需要简单快捷的开发体验？
  |     +-- 是 --> Leaflet
  |     +-- 否  |
  |             v
  +-- 需要全面功能（投影、格式、编辑）？
  |     +-- 是 --> OpenLayers
  |
  +-- 仍然不确定？ --> 从 Leaflet 开始，随需求增长再迁移
```

## 迁移提示

| 从 | 到 | 主要变化 |
|------|----|-------------|
| Leaflet -> MapLibre | 将 `L.tileLayer` 替换为样式 JSON；标记变为 GeoJSON 数据源 + symbol 图层 |
| Leaflet -> OpenLayers | 将 `L.map` 替换为 `new Map()`；坐标顺序在 OL 中为 `[x, y]`（经度, 纬度） |
| Mapbox GL JS -> MapLibre | 直接替换——将导入从 `mapbox-gl` 改为 `maplibre-gl` 并移除访问令牌 |
