# 3D 地图与地球

> 用于 3D 地理空间可视化、地球渲染和沉浸式地图体验的 JavaScript 库。

> **快速推荐**
> - **最先进**: [CesiumJS](https://cesium.com) -- 3D Tiles 1.1、Google 真实感 3D 瓦片、支持时态数据的完整地球
> - **最佳免费**: [deck.gl](https://deck.gl) -- GPU 加速图层，支持数百万点，开源
> - **最快上手**: [Globe.gl](https://globe.gl) -- 三行代码创建交互式 3D 地球

## CesiumJS

领先的开源 3D 地球和地图库，原生支持 3D Tiles、地形和地理空间数据格式。

- **官网：** [cesium.com](https://cesium.com)
- **核心优势：** 真实 3D 地球、3D Tiles 1.1、地形渲染、时态动态数据
- **最适合：** 数字孪生、飞行模拟、城市规划、卫星影像

### 安装

```bash
npm install cesium
```

### 快速上手

```javascript
import { Viewer, Ion, createWorldTerrainAsync } from 'cesium';
import 'cesium/Build/Cesium/Widgets/widgets.css';

// 设置 Cesium Ion 访问令牌
Ion.defaultAccessToken = 'YOUR_CESIUM_ION_TOKEN';

const viewer = new Viewer('cesiumContainer', {
  terrain: await createWorldTerrainAsync()
});

// 飞到指定位置
viewer.camera.flyTo({
  destination: Cesium.Cartesian3.fromDegrees(116.4, 39.9, 15000)
});
```

### Cesium Ion 与 3D Tiles 1.1

[Cesium Ion](https://ion.cesium.com/) 是用于托管、切片和流式传输 3D 内容的云平台：

- **3D Tiles Next (1.1)：** 新增 glTF 内容（替代 b3dm/i3dm）、逐要素/逐顶点元数据、隐式切片以加速遍历，以及 S2 地球切片
- **资产管线：** 上传 CityGML、LAS/LAZ、GeoTIFF、KML，Ion 自动转换为优化的 3D Tiles
- **精选内容：** Cesium World Terrain、Cesium OSM Buildings、Bing Maps 影像

```javascript
import { Cesium3DTileset } from 'cesium';

// 从 Cesium Ion 加载 3D Tiles
const tileset = await Cesium3DTileset.fromIonAssetId(96188); // OSM Buildings
viewer.scene.primitives.add(tileset);
```

### 通过 Cesium 使用 Google 真实感 3D 瓦片

```javascript
// Google 真实感 3D 瓦片（需要 Google Maps API 密钥）
const googleTileset = await Cesium3DTileset.fromUrl(
  `https://tile.googleapis.com/v1/3dtiles/root.json?key=YOUR_GOOGLE_KEY`
);
viewer.scene.primitives.add(googleTileset);

// 或通过 Cesium Ion（资产 ID 2275207）
const googleViaIon = await Cesium3DTileset.fromIonAssetId(2275207);
viewer.scene.primitives.add(googleViaIon);
```

---

## deck.gl

基于 WebGL/WebGPU 的大数据集可视化探索性分析框架，由 Vis.gl（OpenJS Foundation）构建。

- **官网：** [deck.gl](https://deck.gl)
- **核心优势：** GPU 加速渲染、数百万数据点、基于图层的架构
- **最适合：** 大规模数据可视化、轨迹/行程分析、科学数据

### 安装

```bash
npm install deck.gl
```

### 快速上手

```javascript
import { Deck } from '@deck.gl/core';
import { GeoJsonLayer } from '@deck.gl/layers';
import { Map } from 'maplibre-gl';

const deck = new Deck({
  initialViewState: {
    longitude: 116.4, latitude: 39.9, zoom: 10, pitch: 45
  },
  controller: true,
  layers: [
    new GeoJsonLayer({
      id: 'buildings',
      data: '/data/buildings.geojson',
      extruded: true,
      getElevation: d => d.properties.height,
      getFillColor: [160, 160, 180],
      opacity: 0.8
    })
  ]
});
```

### deck.gl 9.x 新特性

- **WebGPU 支持：** 可选 WebGPU 后端，提供下一代 GPU 性能
- **地球视图：** 内置地球投影（简单地球场景无需 Cesium）
- **Arrow/Parquet 支持：** 直接从 Apache Arrow 和 GeoParquet 文件加载大数据集
- **改进的 TypeScript：** 所有图层的完整类型覆盖
- **MapLibre 集成：** `@deck.gl/maplibre` 模块实现无缝叠加

```javascript
import { COORDINATE_SYSTEM } from '@deck.gl/core';
import { _GlobeView as GlobeView } from '@deck.gl/core';

// deck.gl 9.x 地球视图
const deckInstance = new Deck({
  views: new GlobeView(),
  initialViewState: { longitude: 0, latitude: 20, zoom: 1 },
  layers: [/* ... */]
});
```

---

## Three.js + 地理数据

使用 Three.js 结合地理数据，实现超越传统地图的自定义 3D 可视化。

- **官网：** [threejs.org](https://threejs.org)
- **核心优势：** 完全 3D 渲染控制、自定义着色器、丰富生态系统
- **最适合：** 自定义 3D 效果、艺术化地理可视化、AR/VR 地理空间应用

### three-geo 示例

[three-geo](https://github.com/w3reality/three-geo) 基于真实世界高程数据构建 Three.js 地形网格：

```bash
npm install three three-geo
```

```javascript
import * as THREE from 'three';
import ThreeGeo from 'three-geo';

const scene = new THREE.Scene();
const camera = new THREE.PerspectiveCamera(75, innerWidth / innerHeight, 0.1, 1000);
const renderer = new THREE.WebGLRenderer();
renderer.setSize(innerWidth, innerHeight);
document.body.appendChild(renderer.domElement);

// 构建富士山周围的地形网格
const tgeo = new ThreeGeo({
  tokenMapbox: 'YOUR_MAPBOX_TOKEN'
});

const terrain = await tgeo.getTerrainRgb(
  [35.3606, 138.7274],  // 富士山的纬度、经度
  13.0,                   // 半径（千米）
  12                      // 缩放级别
);
scene.add(terrain);

camera.position.set(0, 8, 8);
camera.lookAt(0, 0, 0);

function animate() {
  requestAnimationFrame(animate);
  terrain.rotation.z += 0.002;
  renderer.render(scene, camera);
}
animate();
```

---

## Globe.gl

基于 Three.js 的轻量级高层封装，用最少代码创建交互式 3D 地球。

- **官网：** [globe.gl](https://globe.gl)
- **仓库：** [github.com/vasturiano/globe.gl](https://github.com/vasturiano/globe.gl)
- **核心优势：** 声明式 API、内置弧线/点/多边形/六边形分箱、底层基于 Three.js
- **最适合：** 快速 3D 地球原型、数据叙事、网络/流量可视化

### 安装

```bash
npm install globe.gl
```

### 快速上手

```javascript
import Globe from 'globe.gl';

const globe = Globe()
  .globeImageUrl('//unpkg.com/three-globe/example/img/earth-blue-marble.jpg')
  .pointsData(cities)
  .pointLat('lat')
  .pointLng('lng')
  .pointAltitude('population_norm')
  .pointColor(() => '#ff6b6b')
  (document.getElementById('globe'));
```

> Globe.gl 适合在几分钟而非几小时内完成 3D 地球。对于复杂应用，建议升级到 CesiumJS 或 deck.gl。

---

## MapLibre 3D 功能

MapLibre GL JS 内置 3D 功能，包括地形、建筑拉伸和天空/大气效果。

- **核心功能：** 地形夸张、3D 建筑拉伸、山体阴影图层、天空图层
- **最适合：** 在 2D 矢量地图上添加 3D 上下文，无需完整 3D 引擎

### 地形与 3D 拉伸

```javascript
import maplibregl from 'maplibre-gl';

const map = new maplibregl.Map({
  container: 'map',
  style: 'https://demotiles.maplibre.org/style.json',
  center: [11.39, 47.27],
  zoom: 12,
  pitch: 60
});

map.on('load', () => {
  // 启用 3D 地形
  map.addSource('terrain', {
    type: 'raster-dem',
    url: 'https://demotiles.maplibre.org/terrain-tiles/tiles.json',
    tileSize: 256
  });
  map.setTerrain({ source: 'terrain', exaggeration: 1.5 });

  // 添加天空大气效果
  map.addLayer({
    id: 'sky',
    type: 'sky',
    paint: {
      'sky-type': 'atmosphere',
      'sky-atmosphere-sun': [0.0, 90.0],
      'sky-atmosphere-sun-intensity': 15
    }
  });

  // 3D 建筑拉伸
  map.addLayer({
    id: '3d-buildings',
    source: 'openmaptiles',
    'source-layer': 'building',
    type: 'fill-extrusion',
    paint: {
      'fill-extrusion-color': '#aaa',
      'fill-extrusion-height': ['get', 'render_height'],
      'fill-extrusion-base': ['get', 'render_min_height'],
      'fill-extrusion-opacity': 0.6
    }
  });
});
```

---

## 对比表

| 库 | 3D Tiles | 地形 | 性能 | 打包体积 | 最适合 |
|---------|----------|---------|-------------|-------------|----------|
| CesiumJS | 1.1 原生 | 原生 | 高 | ~3 MB | 数字孪生、地球应用 |
| deck.gl 9.x | 通过加载器 | 通过图层 | 非常高（GPU/WebGPU） | ~300 KB+ | 大数据可视化、分析 |
| Three.js + geo | 手动 | three-geo | 高 | ~150 KB | 自定义 3D、创意可视化 |
| Globe.gl | 不支持 | 不支持 | 中等 | ~200 KB | 快速地球原型 |
| MapLibre 3D | 不支持 | 原生 | 高 | ~220 KB | 3D 增强的 2D 地图 |

## 使用场景指南

| 使用场景 | 推荐库 | 原因 |
|----------|-------------------|--------|
| 城市级数字孪生 | CesiumJS | 3D Tiles 1.1 + 地形 + 时间支持 |
| Google 真实感 3D | CesiumJS | 通过 Cesium Ion 官方集成 |
| 可视化数百万 GPS 点 | deck.gl | GPU 加速点渲染 |
| 交互式 3D 地形地图 | MapLibre GL JS | 轻量地形 + 矢量数据 |
| 自定义 3D 数据雕塑 | Three.js | 完全创作控制 |
| 航班/卫星追踪 | CesiumJS | 真实地球 + 时态动态实体 |
| 交通流量分析 | deck.gl TripsLayer | 动画轨迹渲染 |
| 快速地球原型 | Globe.gl | 三行代码创建交互式地球 |
| AR/VR 地理空间 | Three.js + WebXR | 访问 WebXR Device API |

## 集成模式

### deck.gl 叠加在 MapLibre 上

```javascript
import { MapboxOverlay } from '@deck.gl/maplibre';
import { ScatterplotLayer } from '@deck.gl/layers';

const overlay = new MapboxOverlay({
  layers: [
    new ScatterplotLayer({
      data: points,
      getPosition: d => [d.lng, d.lat],
      getRadius: d => Math.sqrt(d.population),
      getFillColor: [255, 140, 0],
      radiusScale: 10
    })
  ]
});
map.addControl(overlay);
```

### CesiumJS + deck.gl（通过 @deck.gl/carto 或自定义方式）

要将 Cesium 的地球和 3D Tiles 与 deck.gl 的分析图层结合使用，可以使用 `@deck.gl/carto` 模块或将 deck.gl 图层渲染为 Cesium primitives。
