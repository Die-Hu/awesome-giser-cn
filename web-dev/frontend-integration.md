# 前端集成

将交互式地图集成到现代前端框架中，需要理解地图库的生命周期和框架的渲染模型。本指南涵盖 React、Vue、Svelte 和原生 JavaScript 的实践组件模式。

> **快速推荐**
> - **React + WebGL 地图:** react-map-gl + MapLibre GL JS（2025 年最流行的组合）
> - **React + 大数据:** @deck.gl/react 叠加在 MapLibre 上
> - **Vue 3:** vue-maplibre-gl 用于 WebGL，vue-leaflet 用于 SVG
> - **Svelte:** svelte-maplibre（优秀的响应式集成）
> - **3D 地球:** Resium（React 版 CesiumJS）

---

## React + 地图库

### react-leaflet

最流行的 React Leaflet 封装器。提供与 Leaflet API 紧密对应的声明式组件。

```jsx
import { MapContainer, TileLayer, Marker, Popup } from 'react-leaflet';

function MyMap() {
  return (
    <MapContainer center={[51.505, -0.09]} zoom={13}>
      <TileLayer url="https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png" />
      <Marker position={[51.505, -0.09]}>
        <Popup>Hello world</Popup>
      </Marker>
    </MapContainer>
  );
}
```

- **优点**: 成熟，大型插件生态，声明式
- **缺点**: Leaflet 基于 SVG/DOM，大量要素时性能有限

### react-map-gl (Mapbox GL / MapLibre)

Uber 的 Mapbox GL JS / MapLibre GL JS React 封装器。最适合 WebGL 渲染的地图。

```jsx
import Map, { Marker, NavigationControl } from 'react-map-gl/maplibre';

function MyMap() {
  return (
    <Map initialViewState={{ longitude: -122.4, latitude: 37.8, zoom: 14 }}>
      <NavigationControl />
      <Marker longitude={-122.4} latitude={37.8} />
    </Map>
  );
}
```

- **优点**: WebGL 性能，3D 支持，原生矢量瓦片
- **缺点**: 学习曲线较陡，需要样式规范

### Resium (React 版 Cesium)

CesiumJS 的 React 组件，领先的 3D 地球库。

- **优点**: 真正的 3D 地球，地形，3D Tiles 支持
- **缺点**: 包体积大，设置复杂

```jsx
import { Viewer, Entity, CameraFlyTo } from 'resium';
import { Cartesian3 } from 'cesium';

function Globe() {
  return (
    <Viewer full>
      <Entity
        position={Cartesian3.fromDegrees(-122.4, 37.8, 100)}
        point={{ pixelSize: 10, color: Cesium.Color.RED }}
      />
      <CameraFlyTo
        destination={Cartesian3.fromDegrees(-122.4, 37.8, 10000)}
        duration={3}
      />
    </Viewer>
  );
}
```

### Next.js + MapLibre（2025 年最流行模式）

Next.js 需要动态导入地图组件，因为 MapLibre 使用 DOM。

```jsx
// components/Map.jsx
'use client';
import Map, { Source, Layer, NavigationControl } from 'react-map-gl/maplibre';
import 'maplibre-gl/dist/maplibre-gl.css';

export default function GISMap({ geojsonData }) {
  return (
    <Map
      initialViewState={{ longitude: -122.4, latitude: 37.8, zoom: 12 }}
      style={{ width: '100%', height: '100vh' }}
      mapStyle="https://demotiles.maplibre.org/style.json"
    >
      <NavigationControl position="top-right" />
      {geojsonData && (
        <Source type="geojson" data={geojsonData}>
          <Layer type="fill" paint={{ 'fill-color': '#088', 'fill-opacity': 0.6 }} />
        </Source>
      )}
    </Map>
  );
}
```

### Deck.gl + React 模式

deck.gl 使用 GPU 加速渲染百万级要素，叠加在 MapLibre 上。

```jsx
import { DeckGL } from '@deck.gl/react';
import { ScatterplotLayer } from '@deck.gl/layers';
import Map from 'react-map-gl/maplibre';

function BigDataMap({ data }) {
  const layers = [
    new ScatterplotLayer({
      id: 'scatter',
      data,
      getPosition: d => [d.lng, d.lat],
      getRadius: 50,
      getFillColor: [255, 140, 0],
    }),
  ];

  return (
    <DeckGL
      initialViewState={{ longitude: -122.4, latitude: 37.8, zoom: 10 }}
      controller
      layers={layers}
    >
      <Map mapStyle="https://demotiles.maplibre.org/style.json" />
    </DeckGL>
  );
}
```

---

## Vue + 地图库

### vue-leaflet

支持 Composition API 的 Vue 3 Leaflet 组件。

```vue
<template>
  <l-map :zoom="13" :center="[51.505, -0.09]">
    <l-tile-layer url="https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png" />
    <l-marker :lat-lng="[51.505, -0.09]">
      <l-popup>Hello world</l-popup>
    </l-marker>
  </l-map>
</template>
```

### vue-maplibre-gl

MapLibre GL JS 的 Vue 3 封装器。

- **优点**: WebGL 性能，良好的 Vue 3 集成
- **缺点**: 社区比 react-map-gl 小

```vue
<template>
  <MglMap :mapStyle="styleUrl" :center="[116.4, 39.9]" :zoom="10">
    <MglNavigationControl position="top-right" />
    <MglGeoJsonSource source-id="buildings" :data="geojson">
      <MglFillLayer layer-id="buildings-fill" :paint="{ 'fill-color': '#088' }" />
    </MglGeoJsonSource>
  </MglMap>
</template>

<script setup>
import { MglMap, MglNavigationControl, MglGeoJsonSource, MglFillLayer } from 'vue-maplibre-gl';
const styleUrl = 'https://demotiles.maplibre.org/style.json';
</script>
```

---

## Svelte + 地图

Svelte 的响应式模型与地图库配合特别好，因为地图状态更新可以通过 store 处理。

### svelte-maplibre

```svelte
<script>
  import { MapLibre, Marker, NavigationControl } from 'svelte-maplibre';
</script>

<MapLibre center={[-122.4, 37.8]} zoom={14}>
  <NavigationControl />
  <Marker lngLat={[-122.4, 37.8]} />
</MapLibre>
```

### Svelte + MapLibre（完整示例）

```svelte
<script>
  import { MapLibre, Marker, NavigationControl, GeoJSON, FillLayer } from 'svelte-maplibre';

  let geojsonData = null;
  async function loadData() {
    const res = await fetch('/api/zones.geojson');
    geojsonData = await res.json();
  }
  loadData();
</script>

<MapLibre
  style="https://demotiles.maplibre.org/style.json"
  center={[-122.4, 37.8]}
  zoom={12}
  class="w-full h-screen"
>
  <NavigationControl />
  {#if geojsonData}
    <GeoJSON data={geojsonData}>
      <FillLayer paint={{ 'fill-color': '#088', 'fill-opacity': 0.5 }} />
    </GeoJSON>
  {/if}
</MapLibre>
```

### 直接 Leaflet 集成（Svelte Action）

```svelte
<script>
  import L from 'leaflet';

  function leafletMap(node) {
    const map = L.map(node).setView([51.505, -0.09], 13);
    L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png').addTo(map);
    return { destroy() { map.remove(); } };
  }
</script>

<div use:leafletMap style="width:100%;height:400px" />
```

---

## 地理空间数据的状态管理

### 挑战

- 地图状态（中心、缩放、范围）频繁变化，必须与 UI 同步
- 要素集合可能很大（数千个要素），diff 开销大
- 选中要素、过滤器和图层可见性需要协调

### 策略

| 策略 | 适用场景 |
|------|---------|
| 局部组件状态 | 交互较少的简单地图 |
| Context / provide-inject | 在兄弟组件间共享地图实例 |
| 全局状态（Zustand, Pinia, Svelte stores） | 多视图依赖地图状态的复杂应用 |
| URL 状态（查询参数） | 可分享的地图视图，可收藏的状态 |
| 服务端状态（React Query, SWR） | 从 API 获取的要素数据 |

### 技巧

- 保持地图实例 ref 可访问，但避免将其放入响应式状态
- 使用 `useMemo` / `computed` 进行衍生空间计算（如范围内的要素）
- 防抖地图移动事件后再更新全局状态
- 使用 GeoJSON 作为状态和地图之间的交换格式

### URL 状态示例（React）

```jsx
import { useSearchParams } from 'next/navigation';

function useMapState() {
  const [params, setParams] = useSearchParams();
  const center = [parseFloat(params.get('lat') || 37.8), parseFloat(params.get('lng') || -122.4)];
  const zoom = parseInt(params.get('z') || 12);

  const updateState = (viewState) => {
    setParams({ lat: viewState.latitude.toFixed(4), lng: viewState.longitude.toFixed(4), z: Math.round(viewState.zoom) });
  };
  return { center, zoom, updateState };
}
```

---

## 地图 UI 组件模式

### 常见模式

#### 地图容器

初始化地图并为子组件提供上下文的根组件。

```
┌─────────────────────────────────────┐
│  MapContainer                       │
│  ┌──────────────────────────────┐   │
│  │         地图画布              │   │
│  │                              │   │
│  │  ┌────────┐    ┌─────────┐  │   │
│  │  │ 控件   │    │ 弹窗    │  │   │
│  │  └────────┘    └─────────┘  │   │
│  └──────────────────────────────┘   │
│  ┌──────────────────────────────┐   │
│  │       侧边栏 / 面板          │   │
│  └──────────────────────────────┘   │
└─────────────────────────────────────┘
```

#### 图层控制

管理图层可见性的面板或切换组。

#### 绘制工具

用于创建/编辑几何（多边形、线、点）的工具栏组件。

#### 地理编码搜索

将地址转换为坐标（及反向转换）的自动补全输入。

#### 要素检查器

显示点击或选中要素属性的面板。


---

## 框架比较

| 特性 | React | Vue | Svelte | 原生 JS |
|------|-------|-----|--------|--------|
| Leaflet 封装 | react-leaflet | vue-leaflet | svelte-leaflet | 直接 API |
| MapLibre 封装 | react-map-gl | vue-maplibre-gl | svelte-maplibre | 直接 API |
| Cesium 封装 | resium | vue-cesium | — | 直接 API |
| Deck.gl 集成 | @deck.gl/react | — | — | @deck.gl/core |
| 包体积开销 | 中等 | 中等 | 低 | 无 |
| 学习曲线 | 中等 | 低 | 低 | 不定 |
| 生态规模 | 大 | 中等 | 小 | 大 |
| SSR 支持 | Next.js（动态） | Nuxt（仅客户端） | SvelteKit（仅客户端） | 不适用 |

**封装库链接：**
- [react-leaflet](https://react-leaflet.js.org/) | [react-map-gl](https://visgl.github.io/react-map-gl/) | [resium](https://resium.reearth.io/) | [@deck.gl/react](https://deck.gl/docs/get-started/using-with-react)
- [vue-leaflet](https://github.com/vue-leaflet/vue-leaflet) | [vue-maplibre-gl](https://indoorequal.github.io/vue-maplibre-gl/) | [vue-cesium](https://zouyaoji.top/vue-cesium/)
- [svelte-maplibre](https://github.com/dimfeld/svelte-maplibre)

---

## 常见集成模式

| 模式 | 描述 | 库 |
|------|------|---|
| 地图容器 | 管理地图生命周期的根包装器 | 全部 |
| 图层控制 | 从 UI 切换图层可见性 | react-leaflet, MapLibre |
| 绘制工具 | 在地图上创建/编辑几何 | Leaflet Draw, MapLibre Draw |
| 地理编码 | 带地址自动补全的搜索栏 | Nominatim, Pelias, Mapbox |
| 要素弹窗 | 点击/悬停时显示要素信息 | 全部 |
| 同步地图 | 两个联动移动的地图（对比视图） | 全部（自定义） |
| 缩略图 | 显示当前范围的小概览地图 | Leaflet 插件, 自定义 |
