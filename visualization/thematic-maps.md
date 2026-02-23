# 专题地图

> 通过视觉变量（颜色、大小、形状和图案）表示空间数据的技术。

> **快速推荐**
> - **最先进**: [Kepler.gl](https://kepler.gl) -- 拖拽式零代码专题制图
> - **最佳免费**: [QGIS](https://qgis.org) -- 完整的分类控制，印刷级输出
> - **最快上手**: [Kepler.gl](https://kepler.gl) -- 放入 CSV/GeoJSON，秒级获得交互式地图

## 分级设色图

根据统计变量对区域进行阴影着色的地图。

### 分类方法

| 方法 | 描述 | 最佳适用 | 注意事项 |
|------|------|---------|---------|
| **等间距** | 将范围分成等宽的类别 | 均匀分布的数据 | 偏态数据会产生空类别 |
| **分位数** | 每个类别包含相同数量的要素 | 强调排名/分布 | 可能将相似值分到不同类别 |
| **自然断点 (Jenks)** | 最小化类内方差 | 揭示自然分组 | 不同数据集间不可比较 |
| **标准差** | 基于与均值距离的分类 | 展示与平均值的偏差 | 假设近似正态分布 |
| **手动** | 用户自定义断点 | 特定领域阈值 | 需要领域知识 |

### 分类方法比较

选择分类方法时，需考虑数据分布：

- **均匀数据** -> 等间距效果好
- **偏态数据**（常见于人口、收入数据）-> 分位数或自然断点
- **有已知阈值的数据**（如空气质量指数等级）-> 手动断点
- **与基准对比** -> 标准差

> **经验法则:** 探索性分析优先使用自然断点（Jenks）。如需每个类别具有相同的视觉权重，切换到分位数。当领域有既定阈值时使用手动分类。

### 配色方案

- **顺序色**: 浅到深，用于有序数据（如人口密度）
- **发散色**: 双色调方案，用于有意义中间点的数据（如温度异常）
- **定性色**: 不同色调，用于分类数据（如土地利用类型）

### 调色板资源

| 资源 | 网址 | 类型 | 备注 |
|------|------|------|------|
| ColorBrewer 2.0 | [colorbrewer2.org](https://colorbrewer2.org) | 顺序色、发散色、定性色 | 经典之作——含色盲安全标识 |
| CARTOColors | [carto.com/carto-colors](https://carto.com/carto-colors) | 顺序色、发散色、定性色 | 专为地图可视化设计的现代调色板 |
| Viridis | [bids.github.io/colormap](https://bids.github.io/colormap/) | 顺序色（感知均匀） | 色盲安全，灰度打印效果好 |
| d3-scale-chromatic | [d3js.org/d3-scale-chromatic](https://d3js.org/d3-scale-chromatic) | 所有类型 | JS 即用，包含所有 ColorBrewer 方案 |
| Chroma.js | [gka.github.io/chroma.js](https://gka.github.io/chroma.js/) | 编程式 | 生成自定义色阶，插值颜色 |
| Viz Palette | [projects.susielu.com/viz-palette](https://projects.susielu.com/viz-palette) | 测试工具 | 检查调色板区分度和色盲安全性 |

---

## Kepler.gl 快速专题制图

[Kepler.gl](https://kepler.gl) 是 Vis.gl 开发的开源工具，用于无代码创建专题地图：

- **输入:** 直接在浏览器中拖放 CSV、GeoJSON 或 Arrow 文件
- **地图类型:** 分级设色、点、聚类、六边形分箱、热力图、弧线、线条、网格、H3
- **分类:** 内置分位数、等间距和自定义断点支持
- **导出:** 图片、HTML（自包含）、JSON 配置
- **分享:** 以 JSON 保存和分享地图配置

**何时使用 Kepler.gl vs 代码：**
- 用 Kepler.gl 进行探索、利益相关者演示和快速分析
- 当需要自定义交互、嵌入式仪表板或生产部署时，转向 D3/MapLibre/deck.gl

---

## 点与聚类地图

用符号表示离散位置，可在较低缩放级别进行聚类。

- **比例符号:** 圆圈大小映射到变量
- **分类标记:** 按类别设置图标或颜色
- **聚类:** 聚合密集点（Supercluster, Leaflet.markercluster）

### 聚类配置

```javascript
// MapLibre GL JS 内置聚类
map.addSource('earthquakes', {
  type: 'geojson',
  data: '/data/earthquakes.geojson',
  cluster: true,
  clusterMaxZoom: 14,
  clusterRadius: 50
});

map.addLayer({
  id: 'clusters',
  type: 'circle',
  source: 'earthquakes',
  filter: ['has', 'point_count'],
  paint: {
    'circle-color': [
      'step', ['get', 'point_count'],
      '#51bbd6', 100, '#f1f075', 750, '#f28cb1'
    ],
    'circle-radius': ['step', ['get', 'point_count'], 20, 100, 30, 750, 40]
  }
});
```

---

## 热力图

点密度或加权值的连续曲面表示。

- **核密度估计**用于平滑曲面
- **可配置:** 半径、强度、颜色渐变
- **库:** Leaflet.heat, MapLibre heatmap 图层, deck.gl HeatmapLayer

### 热力图参数调优

| 参数 | 效果 | 典型范围 |
|------|------|---------|
| 半径 | 每个点的影响范围大小 | 10-50 像素 |
| 强度 | 密度值的乘数 | 0.1-5.0 |
| 权重 | 每个点的贡献 | 属性驱动或均匀 |
| 最大缩放 | 全强度应用的缩放级别 | 15-18 |
| 颜色渐变 | 将密度映射到颜色渐变 | 蓝-黄-红是常见选择 |

> **提示:** 热力图最适合展示密度模式。不要用它来展示需要精确值的数据——请改用比例符号。

---

## 流量图（OD 可视化）

可视化起点-终点对之间的移动、迁移或贸易。

- **弧线图:** OD 对之间的曲线
- **[Flowmap.blue](https://flowmap.blue):** 专用流量可视化工具（见时序动画页面）
- **deck.gl ArcLayer / LineLayer:** GPU 加速的流量渲染

### 流量图数据格式

```json
[
  { "origin": [116.4, 39.9], "dest": [121.5, 31.2], "count": 15000 },
  { "origin": [116.4, 39.9], "dest": [113.3, 23.1], "count": 8500 }
]
```

关键样式决策：
- **线宽**与流量成正比
- **颜色**用于方向或类别
- **透明度**处理重叠流量
- **弯曲度**区分方向（顺时针 = 流出惯例）

---

## 双变量与多变量地图

在单个地图上同时展示两个或多个变量。

- **双变量分级设色:** 3x3 或 4x4 颜色网格组合两个变量
- **点密度:** 不同颜色的点表示不同类别
- **小多图:** 并排地图进行比较

### 双变量图例构造

3x3 双变量分级设色使用 9 种颜色的网格，混合两个顺序色方案：

```
           变量 B（低 -> 高）
            低      中      高
变   高 | #574249 #627F8C #64ACBE
量   中 | #985356 #AD9EA5 #B0D5DF
A   低 | #C85A5A #E4ACAC #E8E8E8
```

步骤：
1. 将每个变量分为 3 个类别（三分位数/分位数）
2. 为每个组合分配 3x3 网格中的颜色
3. 在地图上包含 2D 图例——读者需要它来解读

> **参考资源:** Joshua Stevens 的双变量分级设色地图指南是权威参考。

---

## 工具推荐

| 地图类型 | 推荐工具 |
|---------|---------|
| 分级设色 | QGIS, D3.js, Mapbox Studio, Kepler.gl |
| 点与聚类 | Leaflet + Supercluster, MapLibre, deck.gl |
| 热力图 | Leaflet.heat, MapLibre, deck.gl HeatmapLayer |
| 流量图 | Flowmap.blue, deck.gl ArcLayer, D3.js |
| 双变量 | QGIS（手动）, D3.js, Observable Plot |

---

## 颜色无障碍指南

- 始终使用色盲模拟器测试（[Coblis](https://www.color-blindness.com/coblis-color-blindness-simulator/), Sim Daltonism）
- 选择调色板时使用 ColorBrewer 的"色盲安全"筛选
- 提供冗余编码：图案 + 颜色，或大小 + 颜色
- 对于顺序色方案，Viridis 系列（viridis, plasma, inferno, magma）感知均匀且色盲安全
- 分级设色图最多 7 个类别（5 个通常更好）
- 在工具提示和图例中包含数值，而不仅仅是颜色
