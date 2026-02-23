# 仪表板与交互应用

> 用于构建交互式地理空间仪表板和数据探索应用的框架与平台。

> **快速推荐**
> - **最先进**: [Streamlit](https://streamlit.io) + pydeck -- 不到 50 行 Python 代码构建地理仪表板
> - **最佳免费**: [Observable Framework](https://observablehq.com/framework) -- 基于 Markdown，部署为静态站点，免费开源
> - **最快上手**: [Kepler.gl](https://kepler.gl) -- 零代码，拖拽操作，导出自包含 HTML

## 代码框架

### Streamlit

- **语言:** Python
- **地图支持:** pydeck, folium, Streamlit 原生地图组件
- **核心优势:** 快速原型开发，代码量少，内置组件
- **最佳适用:** 数据科学团队，快速内部仪表板

#### Streamlit + pydeck 示例

```python
import streamlit as st
import pydeck as pdk
import pandas as pd

st.title("地震仪表板")

# 加载数据
df = pd.read_csv("earthquakes.csv")

# 侧边栏过滤器
min_mag = st.sidebar.slider("最小震级", 0.0, 9.0, 3.0)
filtered = df[df["magnitude"] >= min_mag]

# pydeck 3D 地图
layer = pdk.Layer(
    "ColumnLayer",
    data=filtered,
    get_position=["longitude", "latitude"],
    get_elevation="magnitude * 10000",
    elevation_scale=100,
    radius=20000,
    get_fill_color="[magnitude * 30, 100, 200]",
    pickable=True,
)

st.pydeck_chart(pdk.Deck(
    layers=[layer],
    initial_view_state=pdk.ViewState(latitude=35, longitude=135, zoom=4, pitch=45),
))

# 关联图表
st.bar_chart(filtered["magnitude"].value_counts().sort_index())
```

#### Streamlit + Folium 示例

```python
import streamlit as st
import folium
from streamlit_folium import st_folium

m = folium.Map(location=[39.9, 116.4], zoom_start=10)
folium.Choropleth(
    geo_data="districts.geojson",
    data=df, columns=["district", "value"],
    key_on="feature.properties.name",
    fill_color="YlOrRd"
).add_to(m)

output = st_folium(m, width=700, height=500)
# output["last_clicked"] 提供点击坐标用于交互
```

### Panel (HoloViz)

- **语言:** Python
- **地图支持:** GeoViews, hvPlot, Folium, deck.gl
- **核心优势:** Notebook 到仪表板，响应式管道，多页应用
- **最佳适用:** 复杂分析仪表板，Jupyter 原生工作流

### Dash (Plotly)

- **语言:** Python（也支持 R, Julia）
- **地图支持:** Plotly.js 地图, Mapbox 集成, deck.gl
- **核心优势:** 生产级，基于回调的交互，企业功能
- **最佳适用:** 生产仪表板，企业部署

### Observable Framework

- **语言:** JavaScript / Markdown
- **地图支持:** D3, MapLibre, deck.gl, Plot
- **核心优势:** 响应式数据流，实时数据加载器，静态站点生成
- **最佳适用:** 数据新闻，可分享的分析报告

#### Observable 地理仪表板示例

```markdown
# 区域分析

\`\`\`js
const data = await FileAttachment("data/regions.geojson").json();
const map = new maplibregl.Map({
  container: display(html`<div style="height:400px">`),
  style: "https://demotiles.maplibre.org/style.json",
  center: [-98, 39], zoom: 4
});
\`\`\`

\`\`\`js
Plot.plot({
  projection: "albers-usa",
  marks: [Plot.geo(data, { fill: d => d.properties.value })]
})
\`\`\`
```

---

## Grafana + GeoServer 实时仪表板

对于运营/实时地理空间监控，结合 Grafana 和 GeoServer：

- **Grafana** 提供时间序列图表、告警和 Geomap 面板
- **GeoServer** 通过 PostGIS 提供 WMS/WFS 实时空间数据
- **架构:** PostGIS（实时数据）-> GeoServer（WMS/WFS）-> Grafana（展示 + 告警）

### 部署模式

1. **PostGIS:** 存储带时间戳的地理空间数据（传感器读数、车队位置）
2. **GeoServer:** 将 PostGIS 表发布为 WMS/WFS 图层
3. **Grafana:** 使用 Geomap 面板配合 WMS 叠加或 PostgreSQL 数据源直接查询
4. **告警:** 配置 Grafana 告警监控空间条件（如车辆超出地理围栏）

| 组件 | 角色 | 开源 |
|------|------|------|
| PostGIS | 空间数据库 | 是 |
| GeoServer | OGC 瓦片/要素服务器 | 是 |
| Grafana | 仪表板 + 告警 | 是（OSS 版本） |

---

## Evidence.dev 基于 Markdown 的仪表板

[Evidence](https://evidence.dev) 是一个使用 SQL 和 Markdown 构建数据仪表板的框架。

- **语言:** Markdown + SQL
- **核心优势:** SQL 优先，可版本控制，部署为静态站点，内置图表组件
- **最佳适用:** 分析报告，带空间上下文的 KPI 仪表板

### 地理仪表板示例

```markdown
# 车队报告

\`\`\`sql fleet_positions
SELECT vehicle_id, lat, lng, speed, timestamp
FROM fleet_tracking
WHERE timestamp > now() - interval '1 hour'
\`\`\`

<PointMap
  data={fleet_positions}
  lat=lat
  long=lng
  color=speed
  colorPalette={['green', 'yellow', 'red']}
  tooltipType=hover
  tooltip={[
    {id: 'vehicle_id', showColumnName: true},
    {id: 'speed', showColumnName: true, fmt: '0.0'}
  ]}
/>
```

> Evidence 直接连接数据库（PostgreSQL, DuckDB, BigQuery, Snowflake），并从 SQL 查询结果渲染图表。

---

## 无代码/低代码平台

### Kepler.gl

- **类型:** 开源 Web 应用
- **核心功能:** 拖放操作，多种图层类型，时间回放，过滤器组件
- **最佳适用:** 无需编码的快速数据探索
- **导出:** 自包含 HTML，JSON 配置，图片

### CARTO Builder

- **类型:** 云平台
- **核心功能:** 空间 SQL，组件构建器，数据丰富，分享
- **最佳适用:** 位置智能，团队协作

### ArcGIS Dashboards

- **类型:** 企业平台
- **核心功能:** 实时数据，ArcGIS 集成，可配置组件
- **最佳适用:** 企业/政府运营仪表板

---

## 开源仪表板模板

| 模板 | 技术栈 | 功能 | 来源 |
|------|-------|------|------|
| Streamlit 地理入门 | Streamlit + pydeck | 地图 + 图表 + 过滤器 | [streamlit.io/gallery](https://streamlit.io/gallery) |
| Kepler.gl 嵌入 | React + Kepler.gl | 可嵌入的地图探索器 | [github.com/keplergl/kepler.gl](https://github.com/keplergl/kepler.gl/tree/master/examples) |
| Observable 地理报告 | Observable + D3 | 滚动叙事 + 地图 | [observablehq.com/collection/@observablehq/geo](https://observablehq.com/collection/@observablehq/geo) |
| Evidence 空间 | Evidence + DuckDB | 基于 SQL 的空间仪表板 | [github.com/evidence-dev/evidence](https://github.com/evidence-dev/evidence) |

---

## 比较表

| 工具 | 需要编码 | 地图支持 | 实时 | 分享 | 最佳适用 |
|------|---------|---------|------|------|---------|
| Streamlit | 少量（Python） | pydeck, folium | WebSocket | Streamlit Cloud | 快速原型 |
| Panel | 中等（Python） | GeoViews, deck.gl | 是 | Panel Server | 复杂分析 |
| Dash | 中等（Python） | Plotly maps, Mapbox | WebSocket | Dash Enterprise | 生产应用 |
| Observable | 中等（JS） | D3, MapLibre | 数据加载器 | Observable Cloud | 数据新闻 |
| Evidence | 少量（SQL + MD） | 内置 PointMap | 数据库轮询 | 静态部署 | SQL 原生分析 |
| Grafana | 配置（无代码） | Geomap 面板, WMS | 原生 | Grafana Cloud | 实时监控 |
| Kepler.gl | 无需 | 内置 | 否 | 导出 HTML | 快速探索 |
| CARTO Builder | 无需 / SQL | 内置 | 是 | URL 分享 | 位置智能 |
| ArcGIS Dashboards | 无需 / 配置 | ArcGIS 图层 | 是 | Portal 分享 | 企业运营 |

## 部署与扩展

| 框架 | 部署到 | 扩展模型 | 成本 |
|------|-------|---------|------|
| Streamlit | Streamlit Cloud, Docker, 任意 VM | 单进程（使用多副本） | 免费层 + 用量 |
| Dash | Dash Enterprise, Heroku, Docker | 多 Worker (gunicorn) | 免费（OSS）或企业版 |
| Observable | Observable Cloud, 任意静态主机 | 静态站点（CDN 扩展） | 免费 |
| Evidence | Vercel, Netlify, 任意静态主机 | 静态站点（CDN 扩展） | 免费 |
| Grafana | Docker, Kubernetes, Grafana Cloud | 水平扩展 | 免费（OSS）或云版 |
| Kepler.gl | 导出 HTML, 任意 Web 服务器 | 静态文件 | 免费 |
