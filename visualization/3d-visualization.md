# 3D 可视化

> 在三维空间中渲染地理空间数据的技术与工具——地形、建筑、点云和体数据。

> **快速推荐**
> - **最先进**: [CesiumJS](https://cesium.com) + 3D Tiles 1.1 -- 完整地球配合地形、建筑、点云和 Google 真实感瓦片
> - **最佳免费**: [deck.gl](https://deck.gl) -- GPU 加速的 TerrainLayer、PointCloudLayer 和自定义 3D 图层
> - **最快上手**: [Potree](https://potree.github.io) -- 放入 LiDAR 数据即可立即查看数十亿个点

## 3D 地形渲染

将高程数据可视化为 3D 表面，用于地形分析和上下文展示。

### 方法

- **基于 DEM 的渲染:** 使用数字高程模型将影像覆盖在地形上
- **地形瓦片:** 渐进式加载地形数据（Cesium World Terrain, Mapbox Terrain）
- **山体阴影 + 3D 拉伸:** 结合阴影效果和垂直夸张

### 数据源

| 来源 | 分辨率 | 覆盖范围 | 格式 |
|------|-------|---------|------|
| SRTM | 30m / 90m | 全球（北纬60°-南纬56°） | GeoTIFF |
| Copernicus DEM | 30m | 全球 | GeoTIFF, COG |
| ALOS World 3D | 30m | 全球 | GeoTIFF |
| LiDAR 衍生 | <1m | 局部/区域 | LAS, LAZ, GeoTIFF |

### CesiumJS 地形示例

```javascript
import { Viewer, createWorldTerrainAsync, Cartesian3 } from 'cesium';

const viewer = new Viewer('cesiumContainer', {
  terrain: await createWorldTerrainAsync()
});

viewer.camera.flyTo({
  destination: Cartesian3.fromDegrees(86.925, 27.988, 30000),  // 珠穆朗玛峰
  orientation: { heading: 0, pitch: -0.5, roll: 0 }
});
```

### MapLibre 3D 地形

```javascript
map.on('load', () => {
  map.addSource('terrain', {
    type: 'raster-dem',
    url: 'https://demotiles.maplibre.org/terrain-tiles/tiles.json',
    tileSize: 256
  });
  map.setTerrain({ source: 'terrain', exaggeration: 1.5 });
  map.addLayer({
    id: 'hillshade',
    type: 'hillshade',
    source: 'terrain',
    paint: { 'hillshade-shadow-color': '#473B24' }
  });
});
```

### deck.gl TerrainLayer

```javascript
import { TerrainLayer } from '@deck.gl/geo-layers';

const terrain = new TerrainLayer({
  elevationDecoder: { rScaler: 256, gScaler: 1, bScaler: 1 / 256, offset: -32768 },
  elevationData: 'https://s3.amazonaws.com/elevation-tiles-prod/terrarium/{z}/{x}/{y}.png',
  texture: 'https://tile.openstreetmap.org/{z}/{x}/{y}.png',
  meshMaxError: 4.0
});
```

---

## CesiumJS + 3D Tiles 生态系统

CesiumJS 是最全面的 3D 地理空间平台，原生支持整个 3D Tiles 生态系统。

### 3D Tiles 内容类型

| 类型 | 扩展名 | 内容 | 用途 |
|------|-------|------|------|
| Batched 3D Model | .b3dm | 带纹理的网格（建筑） | 城市模型、BIM |
| Instanced 3D Model | .i3dm | 重复模型（树木、路灯） | 植被、基础设施 |
| Point Cloud | .pnts | 着色点 | LiDAR、摄影测量 |
| Composite | .cmpt | 以上类型的混合 | 复杂场景 |
| glTF (3D Tiles 1.1) | .glb/.gltf | 通过 glTF 承载所有内容 | 替代 b3dm/i3dm 的下一代方案 |

### 加载 3D Tiles

```javascript
import { Cesium3DTileset, Cesium3DTileStyle } from 'cesium';

// 从 Cesium Ion 加载
const buildings = await Cesium3DTileset.fromIonAssetId(96188);
viewer.scene.primitives.add(buildings);

// 按属性设置样式
buildings.style = new Cesium3DTileStyle({
  color: {
    conditions: [
      ["${height} > 100", "color('#ff0000')"],
      ["${height} > 50", "color('#ff8800')"],
      ["true", "color('#ffffff')"]
    ]
  }
});

// Google 真实感 3D 瓦片
const google3D = await Cesium3DTileset.fromIonAssetId(2275207);
viewer.scene.primitives.add(google3D);
```

---

## 建筑/城市可视化

渲染 3D 建筑和城市模型，用于规划、模拟和分析。

### 标准

- **3D Tiles 1.1:** OGC 标准，用于流式传输大规模 3D 数据集（建筑、地形、点云）
- **CityGML:** OGC 标准，用于带语义信息的城市模型（LOD 1-4）
- **GeoJSON + 高度:** 从 2D 轮廓配合高度属性进行简单拉伸

### 数据源

- OpenStreetMap 建筑（高度标签）
- Google 真实感 3D 瓦片（通过 Cesium Ion 或直接 API）
- 市政开放数据（CityGML, 3D Tiles）
- Cesium OSM 建筑（全球、免费，通过 Ion 资产 96188）

### MapLibre 中的 3D 建筑拉伸

```javascript
map.addLayer({
  id: '3d-buildings',
  source: 'openmaptiles',
  'source-layer': 'building',
  type: 'fill-extrusion',
  minzoom: 14,
  paint: {
    'fill-extrusion-color': [
      'interpolate', ['linear'], ['get', 'render_height'],
      0, '#e0e0e0', 50, '#a0a0a0', 100, '#606060'
    ],
    'fill-extrusion-height': ['get', 'render_height'],
    'fill-extrusion-base': ['get', 'render_min_height'],
    'fill-extrusion-opacity': 0.7
  }
});
```

---

## 点云可视化

在浏览器中渲染大规模 LiDAR 或摄影测量点云。

### Potree -- Web 点云最先进方案

[Potree](https://potree.github.io) 是领先的开源 Web 大规模点云查看器。

- **仓库:** [github.com/potree/potree](https://github.com/potree/potree)
- **容量:** 通过分层细节级别处理数十亿个点
- **输入:** LAS, LAZ, E57（使用 PotreeConverter 转换）
- **功能:** 测量工具、剖面、分类着色、高程剖面

```bash
# 将 LAS 转换为 Potree 格式
PotreeConverter input.las -o output_potree --generate-page index

# 使用任何 HTTP 服务器提供输出目录
npx serve output_potree
```

### deck.gl PointCloudLayer

```javascript
import { PointCloudLayer } from '@deck.gl/layers';

const pointCloud = new PointCloudLayer({
  id: 'lidar',
  data: '/data/pointcloud.bin',
  getPosition: d => [d.x, d.y, d.z],
  getColor: d => [d.r, d.g, d.b],
  getNormal: [0, 0, 1],
  pointSize: 2,
  coordinateSystem: COORDINATE_SYSTEM.METER_OFFSETS,
  coordinateOrigin: [-122.4, 37.78]
});
```

### 工具比较

| 工具 | 支持格式 | 最大点数 | Web 端 | 最佳适用 |
|------|---------|---------|--------|---------|
| Potree | LAS, LAZ, Potree | 数十亿 | 是 | 大规模 LiDAR 数据集 |
| CesiumJS | 3D Tiles (pnts) | 数十亿 | 是 | 地球上下文中的点云 |
| Three.js + loaders | LAS, PLY | 数百万 | 是 | 自定义点云可视化 |
| deck.gl PointCloudLayer | 二进制 | 数百万 | 是 | 分析叠加 |
| CloudCompare | LAS, LAZ, E57 | 数十亿 | 否（桌面端） | 处理与分类 |

### 点云优化技巧

- **细节级别:** 使用基于八叉树的 LOD（Potree, 3D Tiles）进行流式传输
- **压缩:** LAZ（压缩 LAS）可将文件大小减少 5-10 倍
- **切片:** 将大数据集拆分为空间瓦片以并行加载
- **颜色编码:** 使用分类或高程着色代替 RGB 以减小文件大小
- **预算:** 设置点预算（如 200 万可见点）以保持帧率

---

## 体数据

可视化 3D 连续场，如大气数据、洋流或地下地质。

### 方法

- **等值面:** 从 3D 网格中提取特定值的表面
- **体渲染:** 通过 3D 标量场进行光线投射
- **切面:** 通过体数据集的横截面
- **粒子追踪:** 在 3D 矢量场中动画化粒子

### 工具

- CesiumJS（通过 3D Tiles 的体素支持，实验性）
- ParaView（科学可视化，通过 ParaView Glance 进行 Web 导出）
- deck.gl（使用 WebGL 着色器的自定义图层）
- Three.js（自定义着色器、体渲染）

---

## 工具与平台比较

| 工具/平台 | 地形 | 建筑 | 点云 | 体数据 | Web | 最佳适用 |
|----------|------|------|------|-------|-----|---------|
| CesiumJS | 是 | 是（3D Tiles） | 是 | 部分 | 是 | 完整 3D 地球平台 |
| deck.gl | TerrainLayer | 拉伸 | PointCloudLayer | 自定义 | 是 | 数据驱动的 3D 图层 |
| MapLibre GL JS | 是 | 拉伸 | 否 | 否 | 是 | 轻量级 3D 地图 |
| Three.js | 手动 | 手动 | 是 | 是 | 是 | 自定义 3D 应用 |
| Potree | 否 | 否 | 是（数十亿） | 否 | 是 | 专用点云查看器 |
| QGIS 3D 视图 | 是 | 是 | 是 | 否 | 否 | 桌面 3D 分析 |
| ArcGIS Scene | 是 | 是 | 是 | 是 | 是 | 企业级 3D GIS |
| Unity/Unreal | 是 | 是 | 是 | 是 | 可导出 | 游戏级 3D 地理 |

### 性能与硬件指南

| 用途 | 最低 GPU | 最低内存 | 推荐配置 |
|------|---------|---------|---------|
| MapLibre 3D 地形 | 集成显卡 | 4 GB | 任何现代设备 |
| CesiumJS + 3D Tiles | 独立显卡（2 GB 显存） | 8 GB | GTX 1060+ / M1+ |
| Potree（10亿+点） | 独立显卡（4 GB 显存） | 16 GB | RTX 3060+ / M1 Pro+ |
| deck.gl（100万+要素） | 独立显卡（2 GB 显存） | 8 GB | GTX 1060+ / M1+ |
| 体渲染 | 独立显卡（4 GB+显存） | 16 GB | RTX 3070+ |
