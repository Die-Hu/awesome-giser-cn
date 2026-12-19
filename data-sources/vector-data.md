# 矢量数据

精选矢量数据集，用于 GIS 分析、制图和应用开发。涵盖全球社区驱动项目、权威政府数据源和专题数据集。

> **快速推荐**
> - **前沿方案**: [Overture Maps Foundation](https://overturemaps.org) -- 融合 OSM+Microsoft+Meta+Google 数据的 GeoParquet 格式，按月更新
> - **最佳免费**: [OpenStreetMap via Geofabrik](https://download.geofabrik.de) -- 最完整的免费全球矢量数据集
> - **最快上手**: [Natural Earth](https://naturalearthdata.com) -- 即时下载，公有领域，非常适合底图制作

## Overture Maps Foundation

Overture Maps Foundation（Linux 基金会）通过整合 OSM、Microsoft、Meta 及其他数据源，提供开放、可互操作且质量有保障的地图数据。数据按月发布，采用 GeoParquet 格式。

| 数据集 | 覆盖范围 | 格式 | 许可证 | URL | 标签 |
|--------|----------|------|--------|-----|------|
| Overture Places | 全球（5300 万+ POI） | GeoParquet | CDLA Permissive 2.0 | [overturemaps.org](https://overturemaps.org) | 前沿 |
| Overture Buildings | 全球（23 亿+ 建筑轮廓） | GeoParquet | ODbL + CDLA | [overturemaps.org](https://overturemaps.org) | 前沿 |
| Overture Transportation | 全球（路网） | GeoParquet | ODbL | [overturemaps.org](https://overturemaps.org) | 前沿 |
| Overture Addresses | 全球（2 亿+） | GeoParquet | CDLA Permissive 2.0 | [overturemaps.org](https://overturemaps.org) | 前沿 |
| Overture Base（陆地、水体、土地利用） | 全球 | GeoParquet | ODbL | [overturemaps.org](https://overturemaps.org) | 前沿 |
| Overture Divisions（行政区划） | 全球 | GeoParquet | 多种 | [overturemaps.org](https://overturemaps.org) | 前沿 |

> **访问技巧**: 使用 DuckDB 直接查询 Overture 数据：`SELECT * FROM read_parquet('s3://overturemaps-us-west-2/release/...')`。详见 [Overture 文档](https://docs.overturemaps.org)获取 schema 说明。

## OpenStreetMap

全球最大的协作地图项目，为全球提供免费矢量数据。

| 数据集 | 覆盖范围 | 格式 | 许可证 | URL | 标签 |
|--------|----------|------|--------|-----|------|
| OSM 全球文件 | 全球 | PBF、XML | ODbL | [planet.openstreetmap.org](https://planet.openstreetmap.org) | 免费 |
| Geofabrik 区域提取 | 区域/国家 | SHP、PBF、GeoParquet | ODbL | [download.geofabrik.de](https://download.geofabrik.de) | 免费 / 实用 |
| BBBike 自定义区域提取 | 城市级自定义区域 | SHP、GeoJSON、PBF、Garmin | ODbL | [extract.bbbike.org](https://extract.bbbike.org) | 免费 |
| Overpass API | 自定义查询（实时） | JSON、XML、CSV | ODbL | [overpass-turbo.eu](https://overpass-turbo.eu) | 免费 |
| ohsome API | OSM 历史分析 | JSON、CSV | ODbL | [ohsome.org](https://ohsome.org) | 免费 / 实用 |
| Protomaps OSM 底图 | 全球 | PMTiles | ODbL | [protomaps.com](https://protomaps.com) | 免费 / 前沿（瓦片） |
| osmium Tool | 处理工具库 | PBF、XML | 开源 | [osmcode.org/osmium-tool](https://osmcode.org/osmium-tool/) | 免费 |

## Natural Earth

公有领域地图数据集，提供 1:10m、1:50m 和 1:110m 三种比例尺，用于制图和 GIS。

| 数据集 | 覆盖范围 | 格式 | 许可证 | URL | 标签 |
|--------|----------|------|--------|-----|------|
| 文化要素矢量（国家、城市、道路） | 全球 | SHP、GeoJSON、GeoPackage、SQLite | 公有领域 | [naturalearthdata.com](https://www.naturalearthdata.com) | 免费 |
| 自然要素矢量（陆地、海洋、河流、湖泊） | 全球 | SHP、GeoJSON、GeoPackage、SQLite | 公有领域 | [naturalearthdata.com](https://www.naturalearthdata.com) | 免费 |
| 栅格数据（晕渲、水深、土地覆盖） | 全球 | TIFF | 公有领域 | [naturalearthdata.com](https://www.naturalearthdata.com) | 免费 |
| Natural Earth via npm（矢量瓦片） | 全球 | TopoJSON、GeoJSON | 公有领域 | [github.com/nvkelso/natural-earth-vector](https://github.com/nvkelso/natural-earth-vector) | 免费 |

## GADM

全球行政区域数据库，提供所有国家及其行政区划的边界数据。

| 数据集 | 覆盖范围 | 格式 | 许可证 | URL | 标签 |
|--------|----------|------|--------|-----|------|
| GADM v4.1 | 全球（40 万+ 区域） | SHP、GeoJSON、GPKG、KMZ、R (sp/sf) | 仅学术/非商业用途 | [gadm.org](https://gadm.org) | 免费（非商业） |
| GADM via GEE | 全球 | FeatureCollection | 学术/非商业 | [GEE Catalog](https://developers.google.com/earth-engine/datasets/catalog/FAO_GAUL_2015_level0) | 免费 |

## Google 和 Microsoft 开放建筑轮廓

利用深度学习从卫星影像中提取的全球规模建筑轮廓数据集。

| 数据集 | 覆盖范围 | 数量 | 格式 | 许可证 | URL | 标签 |
|--------|----------|------|------|--------|-----|------|
| Google Open Buildings v3 | 非洲、南亚/东南亚、拉丁美洲 | 18 亿+ 建筑 | CSV、GeoJSON | CC BY 4.0 | [sites.research.google/open-buildings](https://sites.research.google/open-buildings/) | 免费 / 前沿 |
| Microsoft Global ML Building Footprints | 全球（190+ 国家） | 12 亿+ 建筑 | ODbL | [github.com/microsoft/GlobalMLBuildingFootprints](https://github.com/microsoft/GlobalMLBuildingFootprints) | 免费 / 前沿 |
| Overture Buildings（合并版） | 全球 | 23 亿+ 建筑 | ODbL + CDLA | [overturemaps.org](https://overturemaps.org) | 免费 / 前沿 |
| Google-Microsoft-OSM 合并版（via Vida） | 全球 | 25 亿+ | GeoParquet、PMTiles | 混合 | [source.coop](https://source.coop) | 免费 / 前沿 |

## 政府开放数据门户

权威的高质量官方政府矢量数据源。

| 数据集 | 覆盖范围 | 格式 | 许可证 | URL | 标签 |
|--------|----------|------|--------|-----|------|
| US Census TIGER/Line | 美国（道路、铁路、水系、边界） | SHP、GeoJSON | 公有领域 | [census.gov/geographies](https://www.census.gov/geographies) | 免费 |
| Ordnance Survey Open Data | 英国（道路、建筑、地形） | GeoPackage、SHP、GML | OGL v3 | [osdatahub.os.uk](https://osdatahub.os.uk) | 免费 |
| data.gouv.fr (IGN) | 法国（行政、地籍、地址） | SHP、GeoJSON、GeoPackage | Open License 2.0 | [data.gouv.fr](https://www.data.gouv.fr) | 免费 |
| GeoBasis-DE (BKG) | 德国（行政、道路、建筑） | SHP、GML、GeoPackage | dl-de/by-2-0 | [gdz.bkg.bund.de](https://gdz.bkg.bund.de) | 免费 |
| Statistics Canada Boundary Files | 加拿大（省、普查区） | SHP | Open Government License | [statcan.gc.ca](https://www12.statcan.gc.ca) | 免费 |
| ABS ASGS | 澳大利亚（统计区、地方政府区） | SHP、GeoJSON、GeoPackage | CC BY 4.0 | [abs.gov.au](https://www.abs.gov.au) | 免费 |
| Japan GSI Vector Tiles | 日本（建筑、道路、地形） | GeoJSON、Vector Tiles | CC BY 4.0 | [gsi.go.jp](https://www.gsi.go.jp) | 免费 |
| Kadaster PDOK | 荷兰（BAG 建筑、地址） | GeoJSON、GeoPackage、WFS | 公有领域 | [pdok.nl](https://www.pdok.nl) | 免费 |
| EU INSPIRE Geoportal | 欧盟成员国 | GML、GeoJSON (WFS) | 各异 | [inspire-geoportal.ec.europa.eu](https://inspire-geoportal.ec.europa.eu) | 免费 |

## 专题数据集

按主题组织的专业矢量数据集。

### 交通运输

| 数据集 | 覆盖范围 | 格式 | 许可证 | URL | 标签 |
|--------|----------|------|--------|-----|------|
| Global Roads (gROADS) | 全球 | SHP | 开放 | [SEDAC](https://sedac.ciesin.columbia.edu/data/set/groads-global-roads-open-access-v1) | 免费 |
| OpenFlights（机场、航空公司、航线） | 全球（1 万+ 机场） | CSV | ODbL | [openflights.org](https://openflights.org) | 免费 |
| OpenRailwayMap | 全球（来源于 OSM） | GeoJSON、via Overpass | ODbL | [openrailwaymap.org](https://www.openrailwaymap.org) | 免费 |
| OurAirports | 全球（7 万+ 机场） | CSV | 公有领域 | [ourairports.com](https://ourairports.com/data/) | 免费 |
| Global Shipping Routes (MarineTraffic) | 全球 | AIS 数据 | 商业 | [marinetraffic.com](https://www.marinetraffic.com) | 商业 |

### 水文

| 数据集 | 覆盖范围 | 格式 | 许可证 | URL | 标签 |
|--------|----------|------|--------|-----|------|
| HydroSHEDS v2 | 全球 | SHP、GeoTIFF、GeoPackage | 非商业免费 | [hydrosheds.org](https://www.hydrosheds.org) | 免费 / 前沿 |
| JRC Global Surface Water | 全球（1984-2021） | 栅格 + 矢量 | 免费（Copernicus） | [global-surface-water.appspot.com](https://global-surface-water.appspot.com) | 免费 |
| NHD（国家水文数据集） | 美国 | GDB、SHP | 公有领域 | [usgs.gov/nhd](https://www.usgs.gov/national-hydrography/national-hydrography-dataset) | 免费 |
| GloFAS（全球洪水预警系统） | 全球 | NetCDF、GeoTIFF | Copernicus 许可证 | [globalfloods.eu](https://www.globalfloods.eu) | 免费 |
| OpenStreetMap 水系要素 | 全球 | via Overpass/Geofabrik | ODbL | [overpass-turbo.eu](https://overpass-turbo.eu) | 免费 |

### 土地利用 / 土地覆盖

| 数据集 | 覆盖范围 | 格式 | 许可证 | URL | 标签 |
|--------|----------|------|--------|-----|------|
| ESA WorldCover 2021 | 全球（10m） | COG | CC BY 4.0 | [worldcover2021.esa.int](https://worldcover2021.esa.int) | 免费 / 前沿 |
| Dynamic World (Google) | 全球（10m，近实时） | GeoTIFF（via GEE） | CC BY 4.0 | [dynamicworld.app](https://dynamicworld.app) | 免费 / 前沿 |
| CORINE Land Cover 2018 | 欧洲（100m） | SHP、GeoTIFF | 免费（Copernicus） | [Copernicus Land Monitoring](https://land.copernicus.eu/pan-european/corine-land-cover) | 免费 |
| NLCD 2021 | 美国（30m） | GeoTIFF | 公有领域 | [mrlc.gov](https://www.mrlc.gov) | 免费 |
| GlobeLand30 | 全球（30m，2000/2010/2020） | GeoTIFF | 免费（需注册） | [globallandcover.com](http://www.globallandcover.com) | 免费 |
| ESRI 10m Land Cover | 全球（10m，年度） | GeoTIFF | CC BY 4.0 | [livingatlas.arcgis.com](https://livingatlas.arcgis.com/landcover/) | 免费 |
| Copernicus Global Land Cover | 全球（100m） | GeoTIFF | Copernicus 许可证 | [Copernicus Land Monitoring](https://land.copernicus.eu/global/) | 免费 |

### 人口与社会经济

| 数据集 | 覆盖范围 | 格式 | 许可证 | URL | 标签 |
|--------|----------|------|--------|-----|------|
| WorldPop | 全球（100m-1km） | GeoTIFF | CC BY 4.0 | [worldpop.org](https://www.worldpop.org) | 免费 |
| Meta High Resolution Settlement Layer | 全球（30m） | GeoTIFF、CSV | CC BY 4.0 | [data.humdata.org](https://data.humdata.org/organization/facebook) | 免费 / 前沿 |
| GPW v4（全球人口网格） | 全球（~1km） | GeoTIFF、NetCDF | CC BY 4.0 | [SEDAC](https://sedac.ciesin.columbia.edu/data/collection/gpw-v4) | 免费 |
| GHS-POP（全球人类聚落） | 全球（100m-1km） | GeoTIFF | CC BY 4.0 | [ghsl.jrc.ec.europa.eu](https://ghsl.jrc.ec.europa.eu) | 免费 |
| 日本茶叶产区地理数据集（Japan Tea-Growing Regions Geo Data） | 日本（19个主产县） | GeoJSON (RFC 7946)、CSV、JSON、PNG/PDF | CC BY 4.0 / 日本 PDL 1.0 | [github.com/carrabre/japan-tea-regions-geo-data](https://github.com/carrabre/japan-tea-regions-geo-data) | 免费 |
