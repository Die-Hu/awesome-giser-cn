# 地图样式提示词

> 用于配色方案生成、Mapbox/MapLibre 样式 JSON、QGIS SLD/QML 样式、图例设计和制图标注的提示词模板。

> **快速推荐**
> - :trophy: **最实用**：[色盲友好配色方案](#提示词-1--色盲友好配色方案) -- 无障碍地图应该是默认选项，而非事后补救
> - :rocket: **最省时**：[暗色底图](#提示词-3--暗色底图) -- 一个提示词生成可投入使用的暗色样式 JSON
> - :new: **最前沿**：[无障碍合规配色方案](#提示词-4--无障碍合规配色方案) -- 符合 WCAG 2.1 AA 标准的地图，自动化对比度检查

---

## 目录

- [配色方案生成](#配色方案生成)
- [MapLibre / Mapbox 样式 JSON](#maplibre--mapbox-样式-json)
- [QGIS SLD / QML 样式](#qgis-sld--qml-样式)
- [图例设计](#图例设计)
- [标注放置](#标注放置)
- [SVG 地图图标](#svg-地图图标)

---

## 配色方案生成

### 提示词 1 -- 色盲友好配色方案

**上下文：** 你需要一个对色觉缺陷读者友好的专题地图配色方案。

**模板：**

```
Generate a [diverging / sequential / qualitative] color palette for a [map type, e.g., choropleth]
showing [variable, e.g., population density change from -20% to +40%].

Requirements:
- [N] classes/stops
- Colorblind-safe (deuteranopia and protanopia friendly)
- Print-friendly (distinguishable in grayscale)
- Perceptually uniform lightness progression
- Return as: hex codes, RGB tuples, and a CSS/JSON-ready array
- Suggest a neutral/midpoint color for [diverging: the zero-change class]

Also suggest a background color and label color that provide sufficient contrast (WCAG AA).
```

**需要自定义的变量：**
- 配色类型（发散、顺序、分类）
- 类别数量
- 变量描述和数据范围
- 无障碍要求

**预期输出格式：** hex 颜色代码列表，包含 RGB 值、JSON 数组和对比度建议。

---

### 提示词 2 -- 基于参考的主题配色

**上下文：** 你想要一个与设计参考（品牌标识、已有出版物或美学主题）匹配的配色方案。

**模板：**

```
I am creating a map series for [context, e.g., a municipal government report / an environmental NGO].
The brand colors are: [list primary and secondary hex codes].

Generate a [sequential / diverging] color palette with [N] classes that:
- Incorporates the brand colors as anchors
- Maintains perceptual uniformity between steps
- Works on both light and dark basemaps
- Is distinguishable in print

Return the palette as:
1. Hex codes
2. Mapbox GL expression: ["interpolate", ["linear"], ["get", "value"], ...]
3. QGIS graduated renderer XML snippet
```

**需要自定义的变量：**
- 品牌颜色
- 配色类型和类别数量
- 底图背景
- 所需输出格式

**预期输出格式：** 多格式颜色定义，可直接复制粘贴。

---

## MapLibre / Mapbox 样式 JSON

### 提示词 1 -- 自定义底图样式

**上下文：** 你想为 Web 地图应用创建自定义底图样式。

**模板：**

```
Create a Mapbox GL / MapLibre style JSON for a [theme, e.g., dark mode / minimal / topographic] basemap.

Source: [vector tile source, e.g., OpenMapTiles / Mapbox / Protomaps]
Target use: [e.g., data visualization overlay — needs to be subtle and not compete with data layers]

Layer styling requirements:
- Water: [color]
- Land/background: [color]
- Roads: [hierarchical styling — highway, major, minor, path]
- Buildings: [3D extrusion / flat fill / hide]
- Labels: [language preference, font, halo]
- Boundaries: [admin level styling]
- Terrain: [hillshade yes/no]

Return the complete style JSON with:
- "sources" block for the tile source
- "layers" array with all styled layers
- "glyphs" and "sprite" URLs
- Appropriate zoom-level transitions (minzoom/maxzoom)
```

**需要自定义的变量：**
- 主题和色彩基调
- 瓦片来源
- 图层可见性和样式偏好
- 标注语言

**预期输出格式：** 完整的 Mapbox/MapLibre 样式 JSON 文件。

---

### 提示词 2 -- 数据驱动图层样式

**上下文：** 你想使用 Mapbox/MapLibre 的数据驱动表达式为 GeoJSON 数据图层设置样式。

**模板：**

```
Write a MapLibre GL JS layer definition for a [geometry type: point / line / polygon] layer
displaying [data description, e.g., earthquake events].

The GeoJSON properties include:
- [property A]: [type, range, e.g., "magnitude": number, 1.0 - 9.0]
- [property B]: [type, categories, e.g., "type": string, one of "earthquake", "explosion", "quarry blast"]
- [property C]: [type, e.g., "depth_km": number, 0 - 700]

Styling rules:
- [Size / width / radius] driven by [property A]: [describe mapping]
- [Color] driven by [property B]: [categorical mapping] or [property C]: [gradient]
- [Opacity] driven by [property, e.g., age — more recent = more opaque]
- Interactive: highlight on hover, popup on click showing [fields]

Return the `map.addLayer()` call with Mapbox GL expressions and a matching `map.on('click', ...)`
event handler.
```

**需要自定义的变量：**
- 几何类型
- 数据属性和值范围
- 视觉编码（大小、颜色、透明度）
- 交互行为

**预期输出格式：** JavaScript 代码，包含 `addLayer()` 和事件处理器。

---

### 提示词 3 -- 暗色底图

**上下文：** 你需要一个暗色底图样式，用于数据可视化叠加、仪表盘或演示，数据图层需要在低调的背景上突出显示。

**模板：**

```
Create a complete MapLibre GL style JSON for a dark mode basemap optimized for data visualization overlays.

Tile source: [OpenMapTiles / Protomaps PMTiles / Mapbox Vector Tiles]
Source URL: [tile URL or PMTiles URL]

Design requirements:
- Background: #0d1117 (GitHub dark) or [custom dark color]
- Water: #0a1628 with subtle wave pattern or flat fill
- Land: #161b22 or [custom]
- Roads hierarchy (all desaturated, low contrast):
  - Motorway: #30363d, width: zoom-interpolated 1px at z5 to 4px at z14
  - Primary: #21262d, width: 0.5px at z8 to 3px at z14
  - Secondary: #21262d, width: 0.5px at z10 to 2px at z16
  - Minor roads: visible only at z13+, #1c2128
- Buildings: #1c2128 at z14+, no 3D extrusion (flat, subtle)
- Boundaries:
  - Country: dashed #30363d, width 1px
  - State/province: dotted #21262d, width 0.5px, visible z4+
- Labels:
  - Primary: #8b949e, font: ["Noto Sans Regular"]
  - City labels: scaled by population rank, z5+ for capitals, z8+ for major cities
  - Road labels: #484f58, z14+
  - Text halo: #0d1117, width 1px
- Terrain hillshade: very subtle, opacity 0.08, highlight #1c2128, shadow #010409
- POIs: hidden by default (this is a data viz basemap, not a reference map)

Return the complete style JSON with:
- "version": 8
- "name": "Dark Mode Data Viz"
- "sources": { ... } block with the tile source
- "glyphs": "https://demotiles.maplibre.org/font/{fontstack}/{range}.pbf" (or [custom])
- "layers": [ ... ] complete array with all layers in correct order
- Proper minzoom/maxzoom for each layer
- zoom-interpolate expressions for road widths and label sizes

The style should be a valid, self-contained JSON file that works when loaded directly:
  const map = new maplibregl.Map({ container: 'map', style: 'dark-mode.json' });
```

**需要自定义的变量：**
- 瓦片来源和 URL
- 配色方案（GitHub Dark、Dracula、自定义）
- 标注语言
- 要素可见性偏好

**预期输出格式：** 完整、有效的 MapLibre 样式 JSON 文件（根据复杂度 50-200 行）。

---

### 提示词 4 -- 无障碍合规配色方案

**上下文：** 你需要一个符合 WCAG 2.1 AA 无障碍标准的地图配色方案，对所有类型的色觉缺陷用户可用，且在屏幕和打印环境下都能正常工作。

**模板：**

```
Design an accessibility-compliant color scheme for a [map type, e.g., choropleth / categorical / bivariate]
map showing [variable(s), e.g., "population density across census tracts"].

Requirements:
- Number of classes: [N]
- Palette type: [sequential / diverging / qualitative]
- Must pass ALL of these checks:
  1. WCAG 2.1 AA contrast ratio >= 4.5:1 between text labels and fill colors
  2. Distinguishable under deuteranopia (red-green, ~8% of males)
  3. Distinguishable under protanopia (red deficiency)
  4. Distinguishable under tritanopia (blue-yellow, rare but should still work)
  5. Distinguishable in grayscale print (monotonically increasing lightness)
  6. Minimum delta-E (CIEDE2000) of 20 between adjacent classes

For each color in the palette, return:
- Hex code
- RGB values
- HSL values
- CIELAB L* value (for verifying lightness progression)
- Simulated appearance under deuteranopia and protanopia (use Brettel/Vienot simulation)

Also provide:
- A recommended background color with its contrast ratios against each class
- A recommended text/label color for each class fill (black or white, whichever has higher contrast)
- The palette formatted as:
  1. CSS custom properties: --class-1: #hex; --class-2: #hex; ...
  2. Mapbox GL expression: ["interpolate", ["linear"], ["get", "value"], stop1, color1, ...]
  3. QGIS graduated renderer color ramp (comma-separated hex list)
  4. Python matplotlib colormap: ListedColormap([...])
  5. D3.js scale: d3.scaleThreshold().domain([...]).range([...])

If the map type is bivariate (two variables), design a 3x3 or 4x4 matrix palette where both
axes maintain accessibility. Provide the matrix as a 2D hex array.
```

**需要自定义的变量：**
- 地图类型和变量
- 类别数量
- 配色类型
- 需要满足的具体无障碍标准
- 输出格式偏好

**预期输出格式：** 详细的颜色规格，包含 hex/RGB/HSL/LAB 值、无障碍验证和多格式输出。

---

## QGIS SLD / QML 样式

### 提示词 1 -- 分级符号 SLD

**上下文：** 你想使用 SLD（样式图层描述符）为 WMS/WFS 图层设置分级符号样式，通过 GeoServer 或 QGIS Server 共享。

**模板：**

```
Write an SLD (Styled Layer Descriptor) XML file for a [geometry type] layer with graduated symbology.

Layer name: [name]
Attribute for classification: [column name]
Classification method: [equal interval / quantile / natural breaks]
Number of classes: [N]
Value range: [min] to [max]

Color ramp: [e.g., YlOrRd / Blues / custom hex list]

Requirements:
- Include a human-readable title and abstract
- Each rule should have a descriptive name (e.g., "Low: 0 - 100")
- Add a stroke (outline) of [color] with width [X]
- Set opacity to [value]
- For polygons, include a PolygonSymbolizer; for points, use a PointSymbolizer with circle marks
- Valid against SLD 1.0 schema

The file should be directly importable into GeoServer or QGIS.
```

**需要自定义的变量：**
- 几何类型和图层名
- 分类属性、方法和类别数
- 色带
- 描边和透明度设置

**预期输出格式：** 完整的 SLD XML 文件。

---

### 提示词 2 -- 分类符号 QML 样式

**上下文：** 你想将 QGIS 分类样式保存并共享为 QML 文件。

**模板：**

```
Write a QGIS QML style file for a [geometry type] layer with categorized symbology.

Attribute: [column name]
Categories and colors:
- "[value 1]": [hex color], label: "[display label]"
- "[value 2]": [hex color], label: "[display label]"
- "[value 3]": [hex color], label: "[display label]"
[... repeat for all categories]

Additional styling:
- Stroke color: [hex], width: [mm]
- Fill opacity: [0-100]%
- Default symbol for unmatched values: [color]
- Label field: [column] with font [name] at size [pt], with halo

The QML should include the renderer, labeling, and symbol definitions.
```

**需要自定义的变量：**
- 类别、颜色和标签
- 描边和透明度
- 标注配置

**预期输出格式：** 完整的 QML XML 文件，可直接导入 QGIS。

---

## 图例设计

### 提示词 1 -- 图例布局建议

**上下文：** 你需要为特定地图类型创建清晰有效的地图图例的指导。

**模板：**

```
I am designing a legend for a [map type, e.g., bivariate choropleth / proportional symbol / dot density] map
showing [variables] for [audience, e.g., city planners / general public / academic journal].

Map details:
- Number of classes/categories: [N]
- Symbology type: [graduated color / categorized / proportional circles / hatching]
- Map size: [A4 print / web 1200x800px / poster A0]
- Output: [print / screen / both]

Provide recommendations for:
1. Legend title wording (concise, describes the variable and unit)
2. Class label formatting (number format, rounding, ranges vs break points)
3. Symbol ordering (high-to-low vs low-to-high, and why)
4. Legend position on the map
5. Font sizes for title, labels, and source text
6. Whether to use a continuous gradient or discrete swatches
7. How to handle "No Data" / "Not Applicable" categories

If it is a bivariate map, suggest a 3x3 or 4x4 matrix legend layout.
```

**需要自定义的变量：**
- 地图类型、变量、受众
- 类别数量
- 输出介质和尺寸

**预期输出格式：** 带有理由的文字建议，可选配文字版图例草图。

---

### 提示词 2 -- 生成 SVG 图例

**上下文：** 你想生成独立的图例图形，用于嵌入报告或网页。

**模板：**

```
Generate an SVG legend graphic for the following map symbology:

Type: [graduated / categorized / proportional symbol]
Title: "[legend title]"
Classes:
- [label]: [hex color] [optional: size/pattern]
- [label]: [hex color]
- [... repeat]

Requirements:
- SVG width: [X]px, scale to fit
- Font: [sans-serif / specific font]
- Include a "No Data" entry in gray
- Horizontal / Vertical orientation
- Add a subtle border and background

Return raw SVG code that I can embed in an HTML page or import into Inkscape.
```

**需要自定义的变量：**
- 符号类型和类别定义
- 尺寸和方向
- 字体和样式

**预期输出格式：** 原始 SVG 标记代码。

---

## 标注放置

### 提示词 1 -- 制图标注规则

**上下文：** 你正在地图上标注要素，希望遵循可读性和美观性的最佳实践。

**模板：**

```
I am labeling [feature type, e.g., cities / rivers / regions] on a [scale, e.g., 1:250,000] map
in [software: QGIS / ArcGIS Pro / Mapbox GL].

Feature details:
- Geometry type: [point / line / polygon]
- Label field: [column name]
- Number of features to label: approximately [N]
- Language: [e.g., English / Chinese / mixed bilingual]
- Map purpose: [reference / thematic / navigation]

Provide:
1. Recommended font family and size (in mm for print, px for web)
2. Text halo/buffer settings (color, size)
3. Placement rules (e.g., points: prefer upper-right; lines: follow curvature; polygons: horizontal centered)
4. Priority rules for label conflicts (which features get labeled first)
5. Scale-dependent visibility (which labels show at which zoom levels)
6. Abbreviation rules for long names
7. The specific configuration in [software] — either as menu steps or as a code/JSON snippet

For bilingual labels, recommend stacking order (primary language on top or bottom)
and font size ratio between languages.
```

**需要自定义的变量：**
- 要素类型和几何类型
- 软件
- 语言和双语要求
- 地图比例尺和用途

**预期输出格式：** 标注规则加上软件特定配置（QGIS 标注属性或 Mapbox layout/paint JSON）。

---

### 提示词 2 -- Mapbox GL 标注表达式

**上下文：** 你需要一个 Mapbox/MapLibre 文本图层，根据缩放级别和要素属性动态格式化标注。

**模板：**

```
Write a MapLibre GL JS symbol layer definition for labeling [features, e.g., cities].

Data properties:
- "name": city name (string)
- "name_local": local language name (string)
- "population": number
- "capital": boolean

Labeling rules:
- At zoom < 5: show only capitals, label = name
- At zoom 5-8: show cities with population > [threshold], label = name
- At zoom > 8: show all cities, label = "name\nname_local" (stacked)
- Font size: scaled by population ([min]px to [max]px)
- Color: [hex] with white halo
- Collision priority: capitals first, then by population descending
- Anchor: top, offset [0, 0.5em] below the icon

Return the complete `map.addLayer()` call with Mapbox GL expressions.
```

**需要自定义的变量：**
- 要素类型和属性
- 缩放级别依赖规则
- 字体缩放范围
- 优先级规则

**预期输出格式：** JavaScript `map.addLayer()` 调用，包含所有 layout 和 paint 属性。

---

## SVG 地图图标

### 提示词 1 -- 生成 SVG 地图图标

**上下文：** 你需要自定义地图标记图标或符号图标，用于 Web 地图、打印地图或图例。AI 可以生成干净的 SVG 代码，你可以直接用于 MapLibre 雪碧图、Leaflet 标记或 QGIS SVG 标记。

**模板：**

```
Generate SVG map icons for [use case, e.g., "a city services web map" / "a natural hazard warning system" /
"a tourism map of national parks"].

Icons needed (one SVG per icon):
1. [Icon name]: [description, e.g., "Hospital — red cross on white circle with subtle shadow"]
2. [Icon name]: [description, e.g., "Fire station — flame icon in red, minimal style"]
3. [Icon name]: [description, e.g., "School — book/graduation cap, blue"]
4. [Icon name]: [description, e.g., "Park — tree silhouette, green"]
5. [Icon name]: [description, e.g., "Parking — P letter in blue circle"]
[... add more as needed]

Design specifications:
- Viewbox: 0 0 [size] [size] (e.g., 24x24 for web, 32x32 for retina, 64x64 for print)
- Style: [flat / outlined / filled / Material Design-like / hand-drawn]
- Stroke width: [value]px (if outlined style)
- Color palette: [list primary colors, or "monochrome" / "each icon uses its own semantic color"]
- Background: [none (transparent) / circle / rounded square / pin/teardrop shape]
- Must be pixel-aligned for crisp rendering at small sizes
- No external dependencies (no <use> referencing external files)
- Each SVG should be self-contained with no embedded fonts (use paths instead)

For MapLibre/Mapbox sprite sheet compatibility:
- Also provide a sprite sheet JSON index with icon names, positions, width, height, pixelRatio
- Combine all icons into a single SVG sprite sheet as well

For QGIS SVG marker compatibility:
- Use param(fill) and param(outline) placeholders so QGIS can override colors:
  fill="param(fill) [default hex]" stroke="param(outline) [default hex]"

Return each icon as:
1. Standalone SVG code block
2. Base64 data URI (for inline use in JavaScript: `new Image().src = 'data:image/svg+xml;base64,...'`)
3. Optimized SVG (run through SVGO rules: remove metadata, collapse groups, simplify paths)
```

**需要自定义的变量：**
- 图标列表及描述
- 尺寸和样式
- 配色方案
- 目标平台（Web/MapLibre、QGIS、打印）
- 是否需要雪碧图格式

**预期输出格式：** 每个图标的独立 SVG 代码块，可选雪碧图和 QGIS 兼容版本。

---

[返回 AI 提示词](README.md) · [返回主 README](../README.md)
