# 中国专题数据

中国特有的地理空间数据源，包括政府门户、坐标系指南、POI 数据、地图 API、遥感平台和学术数据仓库。

> **快速推荐**
> - **前沿方案**: [PIE-Engine](https://engine.piesat.cn) -- 中国版 Google Earth Engine，集成国产卫星数据，支持 Python/JS API
> - **最佳免费**: [天地图](https://www.tianditu.gov.cn) -- 免费官方底图和地理编码 API，在中国合法使用
> - **最快上手**: [高德地图 JS API](https://lbs.amap.com) -- 免费额度慷慨，POI 数据丰富，Web 地图集成简单

> **重要提示**: 中国使用非标准坐标系（GCJ-02、BD-09），对 WGS-84 坐标施加偏移。处理中国地理空间数据时务必验证并转换坐标。详见下方[坐标系](#坐标系gcj-02bd-09)章节。

## 政府门户

中国官方政府地理空间信息数据源。

| 数据集 | 提供方 | 内容 | 格式 | URL | 标签 |
|--------|--------|------|------|-----|------|
| 国家基础地理信息中心（NGCC） | 自然资源部 | 底图、边界、地名、1:100 万矢量数据 | SHP、DWG、多种 | [ngcc.cn](https://www.ngcc.cn)、[webmap.cn](https://www.webmap.cn) | 免费（需注册） |
| 天地图 | NGCC/自然资源部 | 官方底图瓦片、地理编码、路径规划、POI 搜索 | Web API (REST/WMTS) | [tianditu.gov.cn](https://www.tianditu.gov.cn) | 免费（需 API Key） / 前沿（中国合规） |
| 国家地球系统科学数据中心 | 中科院 | 地球科学数据集、气候、生态、土壤 | NetCDF、GeoTIFF、SHP、CSV | [geodata.cn](http://www.geodata.cn) | 免费（需注册） |
| 中国气象数据网 | 中国气象局 | 气象站数据、气候记录、卫星产品 | CSV、GRIB、HDF | [data.cma.cn](http://data.cma.cn) | 免费（需注册，有配额） |
| 国家地理信息目录服务 | NGCC | 1:25 万-1:100 万地形图、影像 | SHP、TIFF、多种 | [webmap.cn](https://www.webmap.cn) | 免费（需注册） |
| 自然资源部开放数据 | 自然资源部 | 土地利用调查、海洋数据、地质调查 | SHP、PDF、多种 | [mnr.gov.cn](https://www.mnr.gov.cn) | 免费 / 受限 |
| 国家统计局 | 统计局 | 人口普查、经济统计、可地理编码的行政单元 | CSV、XLS、API | [stats.gov.cn](https://www.stats.gov.cn)、[data.stats.gov.cn](https://data.stats.gov.cn) | 免费 |
| 国家地理信息公共服务平台 | 自然资源部 | 综合地理信息服务平台 | Web 服务 | [tianditu.gov.cn](https://www.tianditu.gov.cn) | 免费 |
| 中国地质调查局数据 | 地质调查局 | 地质图、矿产资源、水文地质 | SHP、GeoTIFF | [geocloud.cgs.gov.cn](https://geocloud.cgs.gov.cn) | 免费（需注册） |

## 天地图 API

天地图是由国家基础地理信息中心运营的中国官方 Web 地图服务。为中国境内应用提供合规的底图和 GIS 服务。

| 服务 | 端点 | 描述 | 频率限制 | 标签 |
|------|------|------|----------|------|
| 地图瓦片 (WMTS) | `https://t{0-7}.tianditu.gov.cn/{layer}/wmts` | 底图瓦片（矢量、影像、地形、注记） | 10,000 次/天（免费） | 免费 / 前沿 |
| 地理编码 API | `https://api.tianditu.gov.cn/geocoder` | 地址转坐标（仅限中国） | 10,000 次/天 | 免费 |
| 逆地理编码 | `https://api.tianditu.gov.cn/geocoder` | 坐标转地址 | 10,000 次/天 | 免费 |
| POI 搜索 | `https://api.tianditu.gov.cn/search` | POI 关键词和半径搜索 | 10,000 次/天 | 免费 |
| 路径规划 | `https://api.tianditu.gov.cn/drive` | 驾车、步行、公交导航 | 10,000 次/天 | 免费 |
| 行政区划查询 | `https://api.tianditu.gov.cn/administrative` | 按编码/名称查询行政边界 | 10,000 次/天 | 免费 |

> **使用技巧**: 天地图使用 CGCS2000 坐标系（与 WGS-84 实际相同）。它是唯一**不使用** GCJ-02 加密的主要中国地图服务，因此更容易与国际数据集成。

## 坐标系（GCJ-02、BD-09）

中国对国内地图服务强制使用加密坐标系。了解这些对准确的地理空间工作至关重要。

| 坐标系 | 使用方 | 与 WGS-84 的偏移 | 备注 |
|--------|--------|------------------|------|
| WGS-84 | GPS 原始数据、国际数据、天地图 | 无（参考基准） | 全球标准 CRS |
| GCJ-02（火星坐标） | 高德地图、腾讯地图、Google Maps 中国版、Apple Maps 中国版 | ~100-700m | 政府强制要求的所有国内地图加密 |
| BD-09 | 仅百度地图 | 在 GCJ-02 基础上额外偏移 | 百度专有的二次加密 |
| CGCS2000（中国大地坐标系） | 官方测绘、天地图 | ~0m（与 WGS-84 实际相同） | 中国大地坐标系 2000，国家标准 |

### 坐标转换库

用于 WGS-84、GCJ-02 和 BD-09 坐标系之间转换的工具。

| 库名 | 语言 | 转换方向 | Stars | URL | 标签 |
|------|------|----------|-------|-----|------|
| eviltransform | Python、Go、JS、C、Java、Rust、Dart、PHP | WGS-84 <-> GCJ-02 <-> BD-09 | 5k+ | [github.com/googollee/eviltransform](https://github.com/googollee/eviltransform) | 前沿 / 多语言 |
| coordtransform | JavaScript、Python | WGS-84 <-> GCJ-02 <-> BD-09 | 4k+ | [github.com/wandergis/coordtransform](https://github.com/wandergis/coordtransform) | 实用 / 流行 |
| gcoord | JavaScript/TypeScript | WGS-84、GCJ-02、BD-09、EPSG:3857、Mapbar | 1k+ | [github.com/hujiulong/gcoord](https://github.com/hujiulong/gcoord) | 前沿 (JS) -- 可集成 Leaflet/MapLibre |
| coord-convert (Python) | Python | WGS-84 <-> GCJ-02 <-> BD-09（批量） | -- | [pypi.org/project/coord-convert](https://pypi.org/project/coord-convert/) | 实用 / pip install |
| prcoords | 多语言（JS、Python、C#、Rust） | WGS-84 <-> GCJ-02 <-> BD-09（高精度） | 500+ | [github.com/caoccao/prcoords](https://github.com/Artoria2e5/PRCoords) | 实用 / 高精度 |
| QGIS ChinaGeocodingTools 插件 | QGIS Python 插件 | 批量地理编码 + 坐标转换 | -- | QGIS 插件仓库 | 实用 |

> **法律提示**: 从 GCJ-02 反向转换回 WGS-84 在中国处于法律灰色地带。加密算法未正式公开，现有的转换都是逆向工程的近似值，精度约为 ~1m。

## 地图 API（POI 数据与服务）

具有慷慨免费额度的商业地图 API，为中国提供 POI 数据、地理编码、路径规划和底图。

| API | 提供商 | 免费额度 | 坐标系 | 核心特性 | URL | 标签 |
|-----|--------|----------|--------|----------|-----|------|
| 高德地图 JS/REST API | 阿里巴巴 | 5,000 次/天（基础），30 万/天（企业） | GCJ-02 | POI 搜索、地理编码、路径规划、实时路况、Web 地图 SDK | [lbs.amap.com](https://lbs.amap.com) | 前沿 / 实用 |
| 百度地图 JS/REST API | 百度 | 5,000-30,000 次/天 | BD-09 | POI、地理编码、路径规划、热力图、室内地图 | [lbsyun.baidu.com](https://lbsyun.baidu.com) | 实用 |
| 腾讯地图 API | 腾讯 | 10,000 次/天 | GCJ-02 | POI、地理编码、路径规划、微信小程序集成 | [lbs.qq.com](https://lbs.qq.com) | 实用 |
| 天地图 API | NGCC/自然资源部 | 10,000 次/天 | CGCS2000（兼容 WGS-84） | 官方底图、地理编码、POI -- 政府项目合规 | [lbs.tianditu.gov.cn](https://lbs.tianditu.gov.cn) | 免费 / 官方 |
| SuperMap iServer REST API | 超图 | 开发者许可证（免费试用） | 支持多种 CRS | 企业 GIS 服务器、空间分析、3D、瓦片服务 | [supermap.com](https://www.supermap.com/en-us/a/product/iServer.html) | 商业 / 前沿（企业级） |

> **POI 数据技巧**: 高德和百度提供最全面的中国大陆 POI 数据。使用批量 POI 抓取工具时请谨慎，务必查看其服务条款。政府/官方项目请使用天地图。

## 遥感平台

中国卫星项目和遥感数据访问平台。

| 平台 / 卫星 | 提供方 | 分辨率 | 数据类型 | 访问方式 | 标签 |
|-------------|--------|--------|----------|----------|------|
| 高分一号 (GF-1) | 国家航天局/中国资源卫星应用中心 | 2m（全色）、8m（多光谱）、16m（宽幅） | 光学 | [cresda.com](http://www.cresda.com)、[CNSA 数据中心](http://www.cnsa.gov.cn) | 免费（需注册） |
| 高分二号 (GF-2) | 国家航天局/中国资源卫星应用中心 | 0.8m（全色）、3.2m（多光谱） | 光学 | [cresda.com](http://www.cresda.com) | 免费（需注册） |
| 高分三号 (GF-3) | 国家航天局/中国资源卫星应用中心 | 1-500m（SAR，多模式） | C 波段 SAR | [cresda.com](http://www.cresda.com) | 免费（需注册） |
| 高分七号 (GF-7) | 国家航天局/中国资源卫星应用中心 | 0.65m（全色）、2.6m（多光谱）、立体 | 光学立体 + 激光测高 | [cresda.com](http://www.cresda.com) | 免费（需注册） |
| 资源三号 (ZY-3) | 国家航天局/中国资源卫星应用中心 | 2.1m（全色）、5.8m（多光谱）、立体 | 光学立体测图 | [cresda.com](http://www.cresda.com) | 免费（需注册） |
| 环境二号 (HJ-2A/2B) | 国家航天局/中国资源卫星应用中心 | 16m（多光谱）、48m（高光谱） | 光学、高光谱、红外 | [cresda.com](http://www.cresda.com) | 免费（需注册） |
| 珞珈一号 | 武汉大学 | 130m | 夜间灯光（高灵敏度） | [59.175.109.173:8888](http://59.175.109.173:8888) | 免费 / 学术 |
| PIE-Engine（航天宏图） | 航天宏图 | N/A（平台） | 多源数据（国产 + 国际） | [engine.piesat.cn](https://engine.piesat.cn) | 免费层级 / 前沿 |
| AIEarth（阿里云 AI Earth） | 阿里云 | N/A（平台） | 多源分析 + AI 模型 | [engine-aiearth.aliyun.com](https://engine-aiearth.aliyun.com) | 免费层级 |
| 遥感云（RSCloudS） | 多家 | N/A（平台） | 云端遥感处理 | 多个提供商 | 商业 |

### PIE-Engine 详情

PIE-Engine 是中国领先的云端遥感平台，提供类似 Google Earth Engine 的功能，并集成国产卫星数据。

| 特性 | 描述 |
|------|------|
| 数据目录 | 100+ 数据集，包括高分系列、Sentinel、Landsat、MODIS、ERA5 |
| 编程语言 | Python SDK (`piesat`)、JavaScript API |
| 处理能力 | 服务端并行计算、GPU 加速 |
| AI 模型 | 内置深度学习模型，用于土地覆盖、变化检测、目标提取 |
| 免费额度 | 100 GB 存储，适度计算配额 |
| URL | [engine.piesat.cn](https://engine.piesat.cn) |

### SuperMap iServer

超图是中国领先的企业级 GIS 平台，广泛应用于政府和基础设施项目。

| 特性 | 描述 |
|------|------|
| 核心功能 | 全功能 GIS 服务器：地图服务、空间分析、三维 GIS、大数据 GIS |
| API | REST、OGC (WMS/WFS/WMTS)、JavaScript、Python |
| 三维 | SuperMap iClient3D for Cesium，基于 WebGL 的三维可视化 |
| 格式 | SHP、GeoJSON、UDBX（原生）、PostGIS、Oracle Spatial、HDFS |
| 许可证 | 商业（提供开发者测试许可证） |
| URL | [supermap.com](https://www.supermap.com) |

## 学术数据源

中国学术机构提供的地理空间研究数据。

| 数据集 | 机构 | 内容 | 格式 | 访问方式 | 标签 |
|--------|------|------|------|----------|------|
| 资源环境科学与数据中心 | 中科院地理科学与资源研究所 | 土地利用（1980-2020）、人口网格、GDP 网格、土壤类型 | GeoTIFF、SHP | [resdc.cn](https://www.resdc.cn) | 免费（需注册） / 前沿（中国土地利用） |
| 国家青藏高原科学数据中心 (TPDC) | 中科院 | 青藏高原气候、冰冻圈、水文、生态 | NetCDF、GeoTIFF、CSV | [data.tpdc.ac.cn](https://data.tpdc.ac.cn) | 免费（需注册） |
| OpenStreetMap 中国提取 | Geofabrik | 中国 OSM 矢量数据 | PBF、SHP | [download.geofabrik.de](https://download.geofabrik.de/asia/china.html) | 免费 |
| WorldPop 中国 | WorldPop / 南安普顿大学 | 100m/1km 人口网格 | GeoTIFF | [worldpop.org](https://www.worldpop.org) | 免费 |
| CLCD（中国土地覆盖数据集） | 武汉大学（杨/黄教授） | 中国 30m 年度土地覆盖，1985-2023 | GeoTIFF | [GEE](https://developers.google.com/earth-engine/datasets)、[Zenodo](https://zenodo.org) | 免费 / 前沿（中国土地覆盖） |
| 中国城市统计年鉴 | 统计局 / 各市政府 | 城市人口、经济、基础设施（可地理编码） | PDF、XLS | 大学图书馆、[stats.gov.cn](https://www.stats.gov.cn) | 免费 / 受限 |
| CHAP（中国高分辨率大气污染物） | 清华/北大 | PM2.5、NO2、O3、SO2，1-10km，逐日 | NetCDF、GeoTIFF | [weijing-rs.github.io/product](https://weijing-rs.github.io/product.html) | 免费 / 学术 |
| ChinaGEOSS 数据共享网络 | NASG/中科院 | 多领域地球观测数据 | 多种 | [chinageoss.cn](http://www.chinageoss.cn) | 免费（需注册） |
| 中国 1km 月度气候数据（1901 至今） | 中科院/国家气象信息中心 | 气温、降水、太阳辐射 | NetCDF | [data.tpdc.ac.cn](https://data.tpdc.ac.cn) | 免费 |
| 全球城市边界 (GUB) | 清华大学 | 中国城市范围界定 | SHP、GeoTIFF | [data.ess.tsinghua.edu.cn](http://data.ess.tsinghua.edu.cn) | 免费 / 学术 |

## 中国数据访问技巧

- **VPN/网络**: 部分国际数据源（GEE、AWS S3、Google Cloud）在中国大陆可能访问缓慢或不可用。PIE-Engine 和 AIEarth 提供国内替代方案。
- **注册**: 大多数中国政府数据门户需要使用中国手机号进行实名注册。
- **语言**: 政府门户主要为中文界面。可使用浏览器翻译或查找英文界面切换。
- **天地图合规性**: 如果为中国境内使用构建应用，天地图底图可确保符合中国地图法规。
- **坐标转换流程**: 在项目初期务必建立清晰的坐标转换流程。在批量处理前先用已知点测试转换精度。
- **学术数据访问**: 许多中国学术数据集需要机构身份。国际研究人员通常可以通过合作协议获得访问权限。
