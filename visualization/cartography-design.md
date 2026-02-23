# 制图与设计

> 地图设计原则、排版、色彩理论和样式工具，用于创建清晰、易用且美观的地图。

> **快速推荐**
> - **最先进**: [Maputnik](https://maputnik.github.io) -- 开源的 MapLibre/Mapbox GL 样式可视化编辑器
> - **最佳免费**: [QGIS](https://qgis.org) -- 完整的制图控制和打印布局编辑器
> - **最快上手**: [Mapbox Studio](https://studio.mapbox.com) -- 可视化样式编辑器，即时预览

## 地图设计原则

有效制图传达的基本指南。

### 视觉层次

建立清晰的重要性层级，让读者的视线从主要信息移向次要信息。

1. **图底关系:** 将主题从背景中分离
2. **对比:** 使用大小、颜色和字重区分重要性
3. **平衡:** 在地图布局中分配视觉重量
4. **简化:** 去除不必要的细节；只展示服务于目的的内容

### 核心原则

| 原则 | 描述 |
|------|------|
| 目的驱动 | 每个设计决策都应服务于地图的传达目标 |
| 数据墨水比 | 最大化用于呈现数据的墨水比例（Tufte） |
| 综合 | 根据比例尺适当简化几何和内容 |
| 一致性 | 对相似要素保持统一样式 |

### 设计资源

| 资源 | 网址 | 描述 |
|------|------|------|
| **Cartography Guide**（Axis Maps） | [axismaps.github.io/thematic-cartography](https://axismaps.github.io/thematic-cartography/) | 全面的专题地图设计指南——分类、颜色、标注 |
| Mapschool | [mapschool.io](https://mapschool.io) | 免费的地理概念和制图入门 |
| Geospatial Design Patterns | [mapstyle.withgoogle.com](https://mapstyle.withgoogle.com) | Google 的地图样式参考 |
| TypeBrewer | [typebrewer.org](http://typebrewer.org) | 制图标注的排版指南 |

---

## Maputnik -- 最先进的开源样式编辑器

[Maputnik](https://maputnik.github.io) 是一个免费、开源的 MapLibre GL / Mapbox GL 样式规范可视化编辑器。

- **网站:** [maputnik.github.io](https://maputnik.github.io)
- **仓库:** [github.com/maputnik/editor](https://github.com/maputnik/editor)
- **核心优势:** 基于浏览器，无需账户，导出标准 GL JSON 样式，适用于任何矢量瓦片源
- **最佳适用:** 为 MapLibre、Mapbox 或任何兼容 GL 的渲染器创建和编辑矢量瓦片样式

### Maputnik 工作流

1. **打开** [maputnik.github.io/editor](https://maputnik.github.io/editor)
2. **选择基础样式**（OSM Liberty, Positron, Dark Matter 等）或从空白开始
3. **连接瓦片源** -- 添加矢量瓦片 URL（PMTiles, Martin, MapTiler 等）
4. **可视化编辑图层:**
   - 点击任意图层修改 paint/layout 属性
   - 使用过滤器编辑器进行数据驱动的可见性控制
   - 拖拽图层重新排列 z-index
5. **导出:** 下载样式为 JSON -- 直接用于 MapLibre GL JS

```javascript
// 在 MapLibre 中使用 Maputnik 导出的样式
const map = new maplibregl.Map({
  container: 'map',
  style: '/styles/my-custom-style.json',  // 从 Maputnik 导出
  center: [116.4, 39.9],
  zoom: 10
});
```

> **提示:** Maputnik 可以从 URL 加载样式，方便迭代 Martin 或 TileServer GL 提供的样式。

---

## 地图排版

为地图选择和放置文本，提升可读性和美观度。

### 指南

- **字体选择:** 数字地图用无衬线字体；自然/物理要素用衬线字体（经典惯例）
- **大小层次:** 标题 > 副标题 > 标注 > 注释
- **光晕/缓冲:** 添加文字光晕以在复杂背景上保持可读性
- **放置规则:** 水体标注用斜体，城市标注用正体，面标注用间距/弧形

### 推荐字体

| 字体 | 类型 | 最佳适用 |
|------|------|---------|
| Noto Sans | 无衬线 | 多语言地图标注 |
| Source Sans Pro | 无衬线 | 简洁的 UI 和 Web 地图 |
| Open Sans | 无衬线 | 通用 |
| Lora | 衬线 | 自然要素、印刷地图 |
| Inter | 无衬线 | 现代 UI、仪表板 |

### 字体搭配示例

| 地图类型 | 标题字体 | 标注字体 | 备注 |
|---------|---------|---------|------|
| 现代 Web 地图 | Inter Bold | Noto Sans Regular | 简洁，各种尺寸均适用 |
| 经典/编辑风格 | Playfair Display | Source Sans Pro | 优雅，适合印刷 |
| 技术/科学 | Source Sans Pro Bold | Source Sans Pro Light | 极简，数据为主 |
| 多语言 | Noto Sans Bold | Noto Sans Regular | 覆盖 1000+ 种语言 |

---

## 色彩理论与无障碍

有效使用颜色，确保地图对所有用户都可访问。

### 颜色注意事项

- **顺序方案**用于有序数据（浅到深）
- **发散方案**用于有意义中间点的数据
- **定性方案**用于分类数据（最多 8-10 种不同色调）
- **避免**仅用红绿区分（8% 的男性有红绿色盲）

### 无障碍检查清单

- [ ] 使用色盲模拟器测试（如 [Coblis](https://www.color-blindness.com/coblis-color-blindness-simulator/), Sim Daltonism）
- [ ] 确保足够的对比度（WCAG AA 最低要求：文本 4.5:1）
- [ ] 提供冗余编码（图案 + 颜色，大小 + 颜色）
- [ ] 为 Web 地图添加替代文本
- [ ] 支持交互式地图的键盘导航
- [ ] 在不同屏幕尺寸和缩放级别下测试

### 颜色无障碍测试流程

1. **设计**你的配色方案，使用 ColorBrewer（启用"色盲安全"筛选）
2. **预览**正常显示的地图
3. **模拟**使用 [Coblis](https://www.color-blindness.com/coblis-color-blindness-simulator/) -- 上传截图并检查红色色盲、绿色色盲、蓝色色盲
4. **验证**使用 [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/) 检查对比度
5. **添加冗余:** 如果模拟下任何类别无法区分，添加图案、标签或大小变化

| 资源 | 用途 |
|------|------|
| [ColorBrewer](https://colorbrewer2.org) | 带色盲安全选项的制图配色方案 |
| [Viz Palette](https://projects.susielu.com/viz-palette) | 检查调色板区分度和色盲安全性 |
| [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/) | 验证文本/背景对比度 |
| [Coblis 模拟器](https://www.color-blindness.com/coblis-color-blindness-simulator/) | 模拟所有类型的色觉缺陷 |

---

## 图例与布局最佳实践

设计有效的地图图例、标题、比例尺和整体布局。

### 图例设计

- 将图例放置在不遮挡重要地图内容的位置
- 按逻辑顺序排列图例条目（从高到低，或分类分组）
- 使用清晰、简洁的标签；避免术语
- 图例符号与地图符号精确匹配

### 布局元素

| 元素 | 用途 | 位置 |
|------|------|------|
| 标题 | 传达地图主题 | 顶部居中或左上 |
| 图例 | 解读符号和颜色 | 右下或浮动面板 |
| 比例尺 | 标示距离 | 左下 |
| 指北针 | 标示方向 | 右上（仅当北方不在上方时） |
| 来源/版权 | 注明数据提供者 | 底部边缘 |
| 附图 | 提供位置上下文 | 角落 |

### 布局排版技巧

- **Web 地图:** 使用浮动面板和可折叠图例以最大化地图区域
- **印刷地图:** 使用清晰的网格布局；QGIS 打印布局非常适合
- **仪表板:** 将地图作为主要元素，图表和过滤器围绕它
- **叙事:** 使用滚动叙事逐步揭示地图图层

---

## 样式资源

### 地图样式

| 资源 | 描述 |
|------|------|
| [OpenMapTiles styles](https://openmaptiles.org/styles/) | 矢量瓦片的免费底图样式 |
| [Mapbox Gallery](https://www.mapbox.com/gallery) | 社区贡献的 Mapbox 样式 |
| [Stamen designs](https://maps.stamen.com/) | 艺术风格地图（Toner, Watercolor, Terrain）-- 现由 Stadia Maps 提供 |
| [Positron / Dark Matter](https://carto.com/basemaps/) | 为数据可视化优化的 CARTO 底图样式 |
| [OSM Liberty](https://maputnik.github.io/osm-liberty/) | 免费的 MapLibre 兼容样式，简洁美观 |

### 图标集

| 资源 | 图标 | 许可 |
|------|------|------|
| [Maki](https://labs.mapbox.com/maki-icons/) | 面向地图的 POI 图标 | CC0 |
| [Temaki](https://ideditor.github.io/temaki/docs/) | 扩展的 Maki 图标集（500+图标） | CC0 |
| Font Awesome | 通用 | 免费 + 专业版 |
| [Material Symbols](https://fonts.google.com/icons) | Google 图标集 | Apache 2.0 |

### MapLibre 中的 SVG 图标集成

```javascript
// 加载自定义 SVG 图标
const img = await map.loadImage('/icons/hospital.png');
map.addImage('hospital-icon', img.data);

map.addLayer({
  id: 'hospitals',
  type: 'symbol',
  source: 'pois',
  filter: ['==', 'type', 'hospital'],
  layout: {
    'icon-image': 'hospital-icon',
    'icon-size': 0.5,
    'text-field': ['get', 'name'],
    'text-offset': [0, 1.2],
    'text-size': 12,
    'text-font': ['Noto Sans Regular']
  }
});
```

---

## 工具

### QGIS 样式

- 符号图层、基于规则的渲染、数据定义属性
- 打印布局编辑器，用于出版级地图
- 样式管理器，用于保存和分享样式（.qml / .sld）
- **工作流:** 在 QGIS 中设计样式 -> 导出为 SLD -> 通过 GeoServer 发布

### Mapbox Studio

- Mapbox GL 样式的可视化编辑器
- 自定义字体、图标和精灵图
- 基于表达式的数据驱动样式
- **工作流:** 在 Studio 中编辑 -> 复制样式 JSON -> 用于 MapLibre（移除 token 要求）

### Maputnik

- MapLibre/Mapbox GL 样式的开源可视化编辑器
- 基于浏览器，无需账户
- 导出样式为 JSON，适用于任何基于 GL 的渲染器
- **工作流:** 打开 Maputnik -> 连接瓦片源 -> 编辑图层 -> 导出 JSON -> 部署

### 工具比较

| 工具 | 开源 | Web 端 | 输出格式 | 矢量瓦片样式 | 打印布局 |
|------|------|--------|---------|------------|---------|
| Maputnik | 是 | 是 | GL Style JSON | 是 | 否 |
| Mapbox Studio | 否 | 是 | GL Style JSON | 是 | 否 |
| QGIS | 是 | 否（桌面端） | QML, SLD, GL JSON（插件） | 有限 | 是 |
| ArcGIS Pro | 否 | 否（桌面端） | lyrx, VTPK | 是 | 是 |

### 暗色模式地图样式

暗色底图在数据可视化仪表板中越来越受欢迎。关键注意事项：

- **底色:** 使用深蓝灰色（#1a1a2e）而非纯黑色
- **标注:** 暗色背景上使用浅灰色（#c0c0c0）；增加光晕不透明度
- **数据图层:** 使用饱和、明亮的颜色以在暗色背景上突出显示
- **现成暗色样式:** CARTO Dark Matter, Mapbox Dark, MapTiler Dark
