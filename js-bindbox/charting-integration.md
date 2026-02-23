# 图表与地图集成

> 用于将图表、图形和统计可视化与地理空间地图集成的库和模式。

> **快速推荐**
> - **最先进**: [D3.js](https://d3js.org) + MapLibre -- 完全控制制图 + 统计渲染
> - **最佳免费**: [Apache ECharts 5.x](https://echarts.apache.org) -- 一体化图表 + 地图，支持联动视图
> - **最快上手**: [Observable Framework](https://observablehq.com/framework) -- 基于 Markdown 的地理仪表盘，支持实时数据

## D3.js 地理模块

D3 的地理投影和路径渲染系统，是自定义制图可视化的基础。

- **官网：** [d3js.org](https://d3js.org)
- **核心优势：** 完全投影控制、数据驱动绑定、分级统计图/变形地图支持
- **最适合：** 自定义分级统计图、变形地图、出版级地理可视化

### 核心模块

- `d3-geo` -- 投影、路径、经纬网
- `d3-geo-projection` -- 扩展投影库（100+ 种投影）
- `d3-scale-chromatic` -- 专题地图配色方案

### 安装

```bash
npm install d3 d3-geo d3-geo-projection d3-scale-chromatic topojson-client
```

### 分级统计图示例

```javascript
import * as d3 from 'd3';
import * as topojson from 'topojson-client';

const width = 960, height = 600;
const svg = d3.select('#map').append('svg')
  .attr('viewBox', [0, 0, width, height]);

const projection = d3.geoMercator().fitSize([width, height], geojson);
const path = d3.geoPath(projection);

// 颜色比例尺
const color = d3.scaleQuantize()
  .domain([0, d3.max(geojson.features, d => d.properties.density)])
  .range(d3.schemeBlues[7]);

svg.selectAll('path')
  .data(geojson.features)
  .join('path')
  .attr('d', path)
  .attr('fill', d => color(d.properties.density))
  .attr('stroke', '#fff')
  .attr('stroke-width', 0.5)
  .append('title')
  .text(d => `${d.properties.name}: ${d.properties.density}`);
```

### D3 + Mapbox/MapLibre 集成模式

将 D3 SVG 叠加到 MapLibre 地图上，使要素随底图重投影和缩放：

```javascript
import maplibregl from 'maplibre-gl';
import * as d3 from 'd3';

const map = new maplibregl.Map({
  container: 'map',
  style: 'https://demotiles.maplibre.org/style.json',
  center: [-96, 38], zoom: 4
});

map.on('load', () => {
  const container = map.getCanvasContainer();
  const svg = d3.select(container).append('svg')
    .style('position', 'absolute')
    .style('width', '100%')
    .style('height', '100%');

  function project(d) {
    const p = map.project(new maplibregl.LngLat(d[0], d[1]));
    return [p.x, p.y];
  }

  const path = d3.geoPath().projection(
    d3.geoTransform({
      point: function(lng, lat) {
        const [x, y] = project([lng, lat]);
        this.stream.point(x, y);
      }
    })
  );

  const features = svg.selectAll('path')
    .data(geojson.features)
    .join('path')
    .attr('d', path)
    .attr('fill', d => colorScale(d.properties.value))
    .attr('stroke', '#333')
    .attr('opacity', 0.7);

  // 地图移动时重绘
  map.on('viewreset', () => features.attr('d', path));
  map.on('move', () => features.attr('d', path));
});
```

---

## Apache ECharts 5.x

Apache ECharts 内置地图和地理组件，可将图表与地理可视化结合。

- **官网：** [echarts.apache.org](https://echarts.apache.org)
- **核心优势：** 丰富图表类型、地图系列、提示框集成、大数据集支持
- **最适合：** 仪表盘中的地图-图表组合、散点/气泡地图、联动视图

### 安装

```bash
npm install echarts
```

### ECharts 5.x 地理功能

- **GeoJSON 注册：** 加载自定义区域边界
- **视觉映射：** 连续和分段的数据到颜色映射
- **地图上的散点：** 绘制带有大小/颜色数据编码的点
- **线系列：** 带动画的流量/OD 线
- **大数据集支持：** `dataset` 组件 + `transform` 用于过滤/排序
- **全局过渡：** 图表类型之间的动画过渡

### 地图 + 图表联动示例

```javascript
import * as echarts from 'echarts';

// 注册你的区域 GeoJSON
echarts.registerMap('china', chinaGeoJSON);

const chart = echarts.init(document.getElementById('dashboard'));

chart.setOption({
  // 共享数据集
  dataset: {
    source: [
      ['province', 'gdp', 'population'],
      ['Beijing',   40269, 2189],
      ['Shanghai',  43214, 2487],
      ['Guangdong', 124369, 12684],
      // ...
    ]
  },
  // 网格布局：左侧地图，右侧柱状图
  grid: { left: '55%', right: '5%', top: '15%', bottom: '10%' },
  xAxis: { type: 'value' },
  yAxis: { type: 'category', inverse: true },
  geo: {
    map: 'china',
    left: '5%', right: '50%',
    roam: true,
    emphasis: { itemStyle: { areaColor: '#fdb462' } }
  },
  visualMap: {
    type: 'continuous', min: 0, max: 150000,
    inRange: { color: ['#e0f3f8', '#313695'] },
    seriesIndex: 0
  },
  series: [
    {
      type: 'map', map: 'china', geoIndex: 0,
      encode: { value: 'gdp', itemName: 'province' }
    },
    {
      type: 'bar', encode: { x: 'gdp', y: 'province' },
      label: { show: true, position: 'right' }
    }
  ]
});
```

---

## Observable Framework

Observable Framework 是基于 Markdown 的静态站点生成器，用于数据应用，内置响应式数据加载器。

- **官网：** [observablehq.com/framework](https://observablehq.com/framework)
- **核心优势：** Markdown + JS 代码块、响应式数据流、内置 Plot/D3/MapLibre、部署为静态站点
- **最适合：** 数据新闻、地理仪表盘、可分享的分析报告

### 快速地理仪表盘

在 Observable Framework 项目中，编写嵌入 JS 的 Markdown：

````markdown
# 区域人口仪表盘

```js
const data = await FileAttachment("data/regions.geojson").json();
```

```js
// 交互式 MapLibre 地图
const map = new maplibregl.Map({
  container: display(document.createElement("div")),
  style: "https://demotiles.maplibre.org/style.json",
  center: [-98, 39], zoom: 4
});
```

```js
// 使用 Observable Plot 的联动直方图
Plot.plot({
  marks: [
    Plot.rectY(data.features, Plot.binX(
      { y: "count" },
      { x: d => d.properties.population, fill: "steelblue" }
    )),
    Plot.ruleY([0])
  ]
})
```
````

> Observable Framework 部署为静态站点——无需服务器。数据加载器在构建时运行，因此即使数据处理较重，仪表盘也很快。

---

## Observable Plot + 地理

Observable Plot 提供简洁的高级 API，用于支持地理感知的统计图形。

- **官网：** [observablehq.com/plot](https://observablehq.com/plot)
- **核心优势：** 声明式 API、地理标记、分面、自动比例尺
- **最适合：** 探索性地理统计分析、快速地理绘图

### 安装

```bash
npm install @observablehq/plot
```

```javascript
import * as Plot from '@observablehq/plot';

// 约 5 行代码实现分级统计图
const chart = Plot.plot({
  projection: 'albers-usa',
  color: { scheme: 'blues', legend: true },
  marks: [
    Plot.geo(statesGeoJSON, {
      fill: d => populationMap.get(d.properties.name),
      stroke: 'white',
      title: d => `${d.properties.name}: ${populationMap.get(d.properties.name)}`
    })
  ]
});
document.getElementById('chart').append(chart);
```

---

## Plotly.js 地图

Plotly.js 包含地图 trace 类型，可将地理和统计可视化结合。

- **官网：** [plotly.com/javascript](https://plotly.com/javascript)
- **核心优势：** 交互式、scattergeo/choropleth trace、Mapbox 集成、Python/R 互操作
- **最适合：** 交互式仪表盘、科学地理可视化

### 安装

```bash
npm install plotly.js-dist
```

```javascript
import Plotly from 'plotly.js-dist';

// 分级统计图
Plotly.newPlot('map', [{
  type: 'choropleth',
  locations: ['CA', 'TX', 'NY'],
  z: [39.5, 29.0, 19.5],
  locationmode: 'USA-states',
  colorscale: 'Viridis'
}], {
  geo: { scope: 'usa', showlakes: true, lakecolor: '#99c0db' }
});

// 点数据的 Scattergeo
Plotly.newPlot('scatter', [{
  type: 'scattergeo',
  lat: [39.9, 31.2, 23.1],
  lon: [116.4, 121.5, 113.3],
  text: ['Beijing', 'Shanghai', 'Guangzhou'],
  marker: { size: [20, 18, 15], color: ['red', 'blue', 'green'] }
}]);
```

---

## 集成模式：图表 + 地图同步

用于同步图表选择和地图视图的模式，实现协调的多视图分析。

### 模式 1：点击过滤

在地图上选择一个区域，过滤相邻图表中的数据。

### 模式 2：刷选联动

在图表上刷选一个范围（例如直方图），在地图上高亮对应的要素。

### 模式 3：提示框协调

悬停在图表元素上高亮地理要素，反之亦然。

### 模式 4：共享状态管理

使用共享状态存储（例如 Zustand、Redux）保持地图和图表视图同步。

| 模式 | 复杂度 | 库 | 使用场景 |
|---------|-----------|-----------|----------|
| 点击过滤 | 低 | 任意地图 + 图表库 | 基于区域的仪表盘 |
| 刷选联动 | 中等 | D3 + Leaflet/MapLibre | 探索性分析 |
| 提示框协调 | 低 | ECharts 或 Plotly | 悬停式洞察 |
| 共享状态 | 中高 | React + MapLibre + D3 | 完整仪表盘应用 |

### 同步刷选示例（D3 + MapLibre）

```javascript
import * as d3 from 'd3';
import maplibregl from 'maplibre-gl';

// 共享选择状态
let selectedIds = new Set();

// --- 带刷选的直方图 ---
const brush = d3.brushX()
  .extent([[0, 0], [chartWidth, chartHeight]])
  .on('brush end', ({ selection }) => {
    if (!selection) {
      selectedIds.clear();
    } else {
      const [x0, x1] = selection.map(xScale.invert);
      selectedIds = new Set(
        data.filter(d => d.value >= x0 && d.value <= x1).map(d => d.id)
      );
    }
    updateMap();
    updateBars();
  });

svg.append('g').call(brush);

// --- 地图响应刷选 ---
function updateMap() {
  map.setPaintProperty('points-layer', 'circle-opacity', [
    'case',
    ['in', ['get', 'id'], ['literal', [...selectedIds]]],
    1.0,  // 选中
    0.15  // 未选中
  ]);
}

// --- 柱状图响应刷选 ---
function updateBars() {
  svg.selectAll('.bar')
    .attr('opacity', d => selectedIds.size === 0 || selectedIds.has(d.id) ? 1 : 0.15);
}
```

## 对比表

| 库 | 地图类型 | 图表类型 | 打包体积 | 框架 | 最适合 |
|---------|-----------|-------------|-------------|-----------|----------|
| D3.js | 自定义（任意投影） | 无限（自定义） | ~30 KB (d3-geo) | 原生 JS | 完全控制 |
| ECharts 5.x | 注册 GeoJSON 地图 | 20+ 种图表类型 | ~300 KB | 原生 / Vue / React | 一体化仪表盘 |
| Observable Plot | 内置投影 | 统计标记 | ~80 KB | Observable / 原生 | 快速地理统计分析 |
| Plotly.js | Scattergeo、choropleth、Mapbox | 40+ 种 trace 类型 | ~1 MB | 原生 / React / Python | 交互式仪表盘 |
| Observable Framework | MapLibre、D3、Plot | 任意 JS 库 | 静态站点 | Markdown + JS | 数据新闻 |
