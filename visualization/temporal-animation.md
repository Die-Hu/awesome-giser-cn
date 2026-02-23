# 时序动画

> 随时间动画化地理空间数据以揭示模式、趋势和移动的工具与技术。

> **快速推荐**
> - **最先进**: [deck.gl TripsLayer](https://deck.gl/docs/api-reference/geo-layers/trips-layer) -- GPU 加速的大规模轨迹动画
> - **最佳免费**: [Kepler.gl](https://kepler.gl) -- 拖拽式时间回放，零代码
> - **最快上手**: [Felt](https://felt.com) -- 上传数据，几分钟内分享动态时序地图

## 时间序列地图动画

跨时间步骤动画化空间数据，展示变化、增长或移动。

### 方法

| 方法 | 描述 | 最佳适用 | 示例 |
|------|------|---------|------|
| **逐帧** | 在每个时间步骤渲染地图，循环播放帧 | 离散快照（年度普查、月度卫星） | QGIS 时间控制器 |
| **插值** | 时间步骤间平滑过渡 | 连续移动（车辆跟踪） | deck.gl TripsLayer |
| **流式** | 使用实时数据持续更新 | 实时仪表板（物联网、交通） | MapLibre + WebSocket |

### 关键考虑

- **时间分辨率:** 将动画速度匹配到数据频率（秒、小时、天、年）
- **播放控制:** 播放、暂停、速度、进度条、当前时间戳显示
- **图例和时间戳:** 始终醒目地显示当前时间
- **性能:** 对于大型时间序列，预聚合或使用 GPU 渲染（deck.gl）

---

## Kepler.gl 时序可视化

Kepler.gl 为任何包含时间戳列的数据集提供内置时间回放。

- **功能:** 时间过滤器组件、回放速度控制、时间窗口聚合
- **格式:** 包含 ISO 8601 时间戳或 Unix 时间戳的 CSV/GeoJSON
- **最佳适用:** 无需编码的快速探索性时序分析

### 配置指南

1. **上传数据**，包含时间戳列（如 `timestamp`、`date`、`datetime`）
2. **添加过滤器** -- Kepler 自动检测时间列并显示时间滑块
3. **配置回放:**
   - 拖动滑块手柄设置时间窗口宽度
   - 点击播放按钮在时间范围内动画
   - 使用速度控件调整速度
4. **时间窗口模式:**
   - *移动窗口* -- 显示固定持续时间的滑动窗口
   - *累积* -- 显示截至当前时间的所有数据
   - *时间点* -- 仅显示当前时间戳的数据
5. **导出:** 保存为 HTML 进行自包含分享，或导出帧用于制作视频

---

## deck.gl TripsLayer

轨迹和移动数据的动画尾迹渲染。

- **功能:** 尾迹长度、淡出效果、循环动画、基于时间戳的回放
- **数据格式:** 带有时间戳的路径点数组
- **最佳适用:** 车辆跟踪、交通流量、迁移模式

### 代码示例

```javascript
import { Deck } from '@deck.gl/core';
import { TripsLayer } from '@deck.gl/geo-layers';

let currentTime = 0;

const layer = new TripsLayer({
  id: 'trips',
  data: '/data/trips.json',
  getPath: d => d.waypoints.map(wp => [wp.lng, wp.lat]),
  getTimestamps: d => d.waypoints.map(wp => wp.timestamp),
  getColor: [253, 128, 93],
  widthMinPixels: 2,
  trailLength: 200,       // 时间戳单位的尾迹长度
  currentTime,
  shadowEnabled: false
});

// 动画循环
function animate() {
  currentTime += 1;
  layer.setProps({ currentTime });
  requestAnimationFrame(animate);
}
animate();
```

### 数据格式规范

```json
[
  {
    "id": "trip_001",
    "waypoints": [
      { "lng": 116.40, "lat": 39.90, "timestamp": 0 },
      { "lng": 116.42, "lat": 39.91, "timestamp": 100 },
      { "lng": 116.45, "lat": 39.93, "timestamp": 250 }
    ]
  }
]
```

---

## Felt.com 轻松时序可视化

[Felt](https://felt.com) 是一个协作式 Web 地图平台，内置时序可视化功能。

- **功能:** 上传带时间戳的数据，自动时间滑块，协作编辑
- **最佳适用:** 无需代码的团队协作时序制图
- **分享:** 通过 URL 分享，嵌入页面，评论和标注

> Felt 非常适合需要探索时序数据的非技术利益相关者。如需自定义动画，请使用 deck.gl 或 D3。

---

## Flowmap.blue 流量可视化

[Flowmap.blue](https://flowmap.blue) 是一个专用于可视化起点-终点（流量）数据随时间变化的工具。

- **功能:** 动画流线、时间过滤、聚类、暗色/亮色主题
- **输入:** Google Sheets 或 CSV，包含起点、终点、数量和可选时间戳
- **最佳适用:** 通勤模式、迁移、贸易流、供应链

### 数据格式

Flowmap.blue 需要三个表/数据集：

| 表 | 列 |
|---|---|
| **位置** | id, name, lat, lon |
| **流量** | origin, dest, count |
| **属性**（可选） | title, description, mapbox_token |

---

## Google Earth Engine 延时摄影

[Google Earth Engine Timelapse](https://earthengine.google.com/timelapse/) 提供 1984 年至今卫星影像的现成时序可视化。

- **覆盖范围:** 全球，来自 Landsat 和 Sentinel-2 的年度合成
- **功能:** 平移、缩放、搜索位置、嵌入为 iframe
- **最佳适用:** 展示土地利用变化、城市化、森林砍伐、冰川退缩
- **自定义:** 使用 Earth Engine JS API 从任意影像集合构建自定义延时动画

```javascript
// Earth Engine JS API: 导出延时帧
var collection = ee.ImageCollection('LANDSAT/LC08/C02/T1_TOA')
  .filterBounds(geometry)
  .filterDate('2015-01-01', '2024-12-31')
  .filter(ee.Filter.lt('CLOUD_COVER', 20));

// 创建年度中值合成
var years = ee.List.sequence(2015, 2024);
var annualComposites = years.map(function(year) {
  return collection
    .filter(ee.Filter.calendarRange(year, year, 'year'))
    .median()
    .set('year', year);
});
```

---

## QGIS 时间控制器

QGIS 内置时间控制器，用于随时间动画化地图图层。

- **功能:** 逐帧导出、可配置时间范围、多图层同步
- **数据源:** 任何包含日期/时间字段的图层
- **导出:** 图片序列用于 GIF/视频制作
- **最佳适用:** 桌面端时序分析和动画导出

### 设置指南

1. 打开图层属性 -> **时间** 选项卡
2. 设置**配置:** "带日期/时间的单字段"
3. 选择时间戳字段
4. 打开**时间控制器**面板（视图 -> 面板 -> 时间控制器）
5. 设置时间范围、步长和帧率
6. 点击播放预览；使用导出按钮保存图片序列
7. 将帧转换为视频: `ffmpeg -framerate 10 -i frame_%04d.png -c:v libx264 output.mp4`

---

## 导出格式

| 格式 | 类型 | 交互性 | 文件大小 | 最佳适用 |
|------|------|-------|---------|---------|
| GIF | 动画图片 | 无 | 中等 | 社交媒体、简单循环 |
| MP4/WebM | 视频 | 无 | 较小 | 演示、嵌入 |
| Web 动画 | HTML/JS | 完整 | 不适用（托管） | 交互式探索 |
| Lottie | 矢量动画 | 有限 | 较小 | UI 嵌入动画 |

### 导出工作流

| 输出 | 工具链 |
|------|-------|
| GIF | QGIS 时间控制器 -> PNG 序列 -> `ffmpeg` 或 ImageMagick `convert` |
| MP4 | QGIS 时间控制器 -> PNG 序列 -> `ffmpeg -framerate 10 -i frame_%04d.png output.mp4` |
| Web | deck.gl / Kepler.gl -> 导出 HTML 或部署 React 应用 |
| 嵌入 | Kepler.gl 导出 HTML -> iframe 嵌入 |

---

## 工具比较

| 工具 | 类型 | 交互性 | 导出 | 编码 | 最佳适用 |
|------|------|-------|------|------|---------|
| Kepler.gl | Web 应用 | 高 | 图片/视频/HTML | 无需 | 快速探索性分析 |
| deck.gl TripsLayer | JS 库 | 完整 | Web | JS | 自定义行程动画 |
| QGIS 时间控制器 | 桌面端 | 回放 | 图片序列 | 无需 | 桌面分析、打印 |
| D3.js + transitions | JS 库 | 完整 | Web/SVG | JS | 自定义动画图表 |
| MapLibre + setData | JS 库 | 完整 | Web | JS | 实时数据更新 |
| Felt | Web 平台 | 中等 | 分享链接 | 无需 | 协作式时序地图 |
| Flowmap.blue | Web 工具 | 中等 | 图片/嵌入 | 无需 | 起点-终点流量 |
| GEE Timelapse | Web 平台 | 平移/缩放 | 嵌入 | 可选 | 卫星延时摄影 |

### 性能指南

| 数据集规模 | 推荐方法 |
|-----------|---------|
| <1 万要素 | 任何工具均可；D3 过渡效果流畅 |
| 1 万 - 10 万要素 | MapLibre 配合 setData 或 deck.gl |
| 10 万 - 100 万要素 | deck.gl 配合二进制数据（Arrow/Parquet） |
| >100 万要素 | 预聚合到网格/H3，然后动画化聚合结果 |
