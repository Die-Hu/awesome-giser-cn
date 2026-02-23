# 卫星影像

精选卫星影像数据源合集，涵盖从免费政府资助任务到商业高分辨率提供商。

> **快速推荐**
> - **前沿方案**: [Copernicus Data Space Ecosystem](https://dataspace.copernicus.eu) -- 免费 Sentinel 数据，支持 openEO 处理和 STAC API
> - **最佳免费**: [Google Earth Engine](https://earthengine.google.com) -- PB 级分析就绪的 Landsat/Sentinel/MODIS 一站式平台
> - **最快上手**: [Sentinel-2 L2A COG on AWS](https://registry.opendata.aws/sentinel-2-l2a-cogs/) -- 开放 S3 存储桶，无需注册，COG 格式

## 免费数据源

可免费获取的卫星影像产品，适用于研究、监测和大规模分析。

| 数据源 | 提供商 | 分辨率 | 重访周期 | 波段 | 格式 | 访问方式 | 标签 |
|--------|--------|--------|----------|------|------|----------|------|
| Landsat 8/9 | USGS/NASA | 30m（多光谱），15m（全色） | 8 天（双星联合） | 11 | COG | [USGS EarthExplorer](https://earthexplorer.usgs.gov)、[GEE](https://earthengine.google.com)、[STAC on AWS](https://landsatlook.usgs.gov/stac-server) | 免费 / 前沿 |
| Sentinel-2 L2A | ESA/Copernicus | 10m / 20m / 60m | 5 天 | 13 | COG（AWS/GCS）、SAFE | [Copernicus Data Space](https://dataspace.copernicus.eu)、[AWS S3](https://registry.opendata.aws/sentinel-2-l2a-cogs/)、[GEE](https://earthengine.google.com) | 免费 / 前沿 |
| Sentinel-1 GRD & SLC | ESA/Copernicus | 5x20m（IW 模式） | 6 天 | C 波段 SAR | SAFE、COG（通过 ASF） | [Copernicus Data Space](https://dataspace.copernicus.eu)、[ASF DAAC](https://search.asf.alaska.edu) | 免费 / 实用 |
| MODIS (Terra/Aqua) | NASA | 250m-1km | 1-2 天 | 36 | HDF4、GeoTIFF | [NASA Earthdata](https://search.earthdata.nasa.gov)、[GEE](https://earthengine.google.com)、[LP DAAC](https://lpdaac.usgs.gov) | 免费 / 实用 |
| VIIRS (Suomi-NPP/NOAA-20) | NASA/NOAA | 375m-750m | 每日 | 22 | HDF5、NetCDF | [NASA Earthdata](https://search.earthdata.nasa.gov)、[LAADS DAAC](https://ladsweb.modaps.eosdis.nasa.gov) | 免费 / 实用 |
| Landsat 1-7 历史档案 | USGS | 30-80m | 历史数据 | 不定 | GeoTIFF | [USGS EarthExplorer](https://earthexplorer.usgs.gov)、[GEE](https://earthengine.google.com) | 免费 |
| Harmonized Landsat Sentinel-2 (HLS) | NASA | 30m | 2-3 天 | 12+ | COG | [NASA Earthdata](https://search.earthdata.nasa.gov)、[LP DAAC](https://lpdaac.usgs.gov) | 免费 / 前沿 |
| Sentinel-3 OLCI/SLSTR | ESA/Copernicus | 300m (OLCI)、500m-1km (SLSTR) | 每日 | 21/11 | NetCDF | [Copernicus Data Space](https://dataspace.copernicus.eu) | 免费 |
| Sentinel-5P TROPOMI | ESA/Copernicus | 3.5x7km | 每日 | 大气气体 | NetCDF | [Copernicus Data Space](https://dataspace.copernicus.eu)、[GEE](https://earthengine.google.com) | 免费 |
| GOES-16/17/18 | NOAA | 0.5-2km | 5-15 分钟 | 16 | NetCDF | [NOAA CLASS](https://www.avl.class.noaa.gov)、[AWS](https://registry.opendata.aws/noaa-goes/) | 免费 |
| ESA WorldCover 2021 | ESA | 10m | 年度（2020、2021） | 土地覆盖分类 | COG | [ESA WorldCover](https://worldcover2021.esa.int)、[GEE](https://earthengine.google.com) | 免费 / 前沿 |
| Dynamic World | Google/WRI | 10m | 近实时（Sentinel-2 频率） | 9 类土地覆盖 | GeoTIFF | [GEE](https://earthengine.google.com)、[Dynamic World App](https://dynamicworld.app) | 免费 / 前沿 |
| Google/Microsoft Open Buildings | Google、Microsoft | 从影像提取的建筑轮廓 | 一次性 + 更新 | 矢量（多边形） | CSV、GeoJSON、GeoParquet | [Google Open Buildings](https://sites.research.google/open-buildings/)、[MS Buildings](https://github.com/microsoft/GlobalMLBuildingFootprints) | 免费 / 前沿 |
| NASA Black Marble (VNP46A) | NASA | 500m | 每日夜间 | 夜间灯光 | HDF5 | [NASA Earthdata](https://search.earthdata.nasa.gov) | 免费 |

## 商业数据源

用于精细分析的高分辨率商业影像。仅供对比参考。

| 数据源 | 提供商 | 分辨率 | 重访周期 | 波段 | 访问方式 | 标签 |
|--------|--------|--------|----------|------|----------|------|
| PlanetScope | Planet | 3m | 每日 | 8 | [Planet Explorer](https://www.planet.com/explorer/) | 商业 / 前沿（每日覆盖） |
| SkySat | Planet | 0.5m | 每日（任务） | 4 | [Planet Explorer](https://www.planet.com/explorer/) | 商业 |
| WorldView Legion | Maxar | 0.3m | 每日 15 次重访 | 8+ | [Maxar SecureWatch](https://www.maxar.com) | 商业 / 前沿（分辨率） |
| Pleiades Neo | Airbus | 0.3m | 每日 | 6 | [Airbus OneAtlas](https://oneatlas.airbus.com) | 商业 |
| SuperView NEO (SV-1/2) | 四维测绘/长光卫星 | 0.5m | 不定 | 4 | [中国资源卫星应用中心](http://www.cresda.com) | 商业（中国） |
| ICEYE | ICEYE | 0.25m（SAR 聚束） | 每日 | X 波段 SAR | [ICEYE](https://www.iceye.com) | 商业 / 前沿 SAR |
| Capella Space | Capella | 0.3m（SAR 聚束） | 亚小时级 | X 波段 SAR | [Capella Console](https://www.capellaspace.com) | 商业 SAR |
| Umbra | Umbra | 0.16m（SAR） | 任务 | X 波段 SAR | [Umbra](https://umbra.space) | 商业 / 最高分辨率 SAR |

## 下载工具与平台

用于发现、下载和访问卫星影像的工具和平台。

| 工具 / 平台 | 类型 | 支持数据源 | 许可证/费用 | 备注 |
|-------------|------|-----------|------------|------|
| [USGS EarthExplorer](https://earthexplorer.usgs.gov) | Web 门户 | Landsat、MODIS、航空影像 | 免费（需注册） | 支持批量下载 |
| [Copernicus Data Space Ecosystem](https://dataspace.copernicus.eu) | Web 门户 + API | Sentinel-1/2/3/5P、Copernicus 服务 | 免费（需注册） | 替代旧的 Copernicus Open Access Hub；含 openEO、STAC API | 前沿 |
| [Google Earth Engine](https://earthengine.google.com) | 云平台 | Landsat、Sentinel、MODIS、900+ 数据集 | 科研/教育免费 | Python 和 JS API，海量数据目录 | 前沿 |
| [Microsoft Planetary Computer](https://planetarycomputer.microsoft.com) | 云平台 | Landsat、Sentinel、MODIS、NAIP、Copernicus DEM | 免费 | STAC API，Dask/xarray 集成 | 前沿 |
| [NASA Earthdata Search](https://search.earthdata.nasa.gov) | Web 门户 | 所有 NASA 任务 | 免费（需注册） | 支持 CMR STAC 和 OPeNDAP |
| [ASF DAAC（阿拉斯加卫星设施）](https://search.asf.alaska.edu) | Web 门户 | Sentinel-1、ALOS PALSAR、UAVSAR | 免费（需注册） | 最佳 SAR 数据门户 |
| [sentinelsat](https://github.com/sentinelsat/sentinelsat) | Python 库 | Sentinel 系列（通过 Data Space） | 免费 / 开源 | CLI 和 Python API，用于 Copernicus Data Space |
| [landsatxplore](https://github.com/yannforget/landsatxplore) | Python 库 | Landsat、Sentinel-2 | 免费 / 开源 | CLI 和 Python API，用于 USGS EarthExplorer |
| [eodag](https://eodag.readthedocs.io) | Python 库 | 50+ 提供商（统一 API） | 免费 / Apache-2.0 | 支持 STAC、Copernicus、USGS、Planet 等 | 前沿 |
| [pystac-client](https://github.com/stac-utils/pystac-client) | Python 库 | 任何 STAC 兼容目录 | 免费 / Apache-2.0 | 标准 STAC API 客户端 |
| [odc-stac](https://github.com/opendatacube/odc-stac) | Python 库 | 任何 STAC 目录 | 免费 / Apache-2.0 | 将 STAC 项直接加载到 xarray |
| [STAC Browser](https://radiantearth.github.io/stac-browser/) | Web 应用 | 任何 STAC 目录 | 免费 / 开源 | 任意 STAC 端点的可视化浏览器 |
| [Radiant MLHub](https://mlhub.earth) | 云平台 | ML/EO 训练数据 | 免费（需注册） | STAC 原生 ML 训练数据集 |

## STAC 目录

用于发现卫星影像的关键 STAC（时空资产目录）端点。

| 目录 | STAC 端点 | 数据集合 | 备注 |
|------|-----------|----------|------|
| Microsoft Planetary Computer | `https://planetarycomputer.microsoft.com/api/stac/v1` | Sentinel-2、Landsat、NAIP、MODIS、Copernicus DEM | 通过 `planetary-computer` Python 包获取签名 URL |
| Element 84 Earth Search | `https://earth-search.aws.element84.com/v1` | Sentinel-2 L2A COG、Landsat C2 L2、Sentinel-1 GRD | 直接 S3 访问（AWS），无需认证 |
| USGS LandsatLook | `https://landsatlook.usgs.gov/stac-server` | Landsat Collection 2 | USGS 官方 STAC 端点 |
| Copernicus Data Space | `https://catalogue.dataspace.copernicus.eu/stac` | 所有 Sentinel 任务 | ESA 官方 STAC 目录 |
| NASA CMR STAC | `https://cmr.earthdata.nasa.gov/stac` | 所有 NASA EOS 任务 | 跨 DAAC 的联邦 STAC |

## 处理技巧

卫星影像常见预处理和分析工作流指南。

- **大气校正**: 使用 Sen2Cor 处理 Sentinel-2 或 LaSRC 处理 Landsat，转换为地表反射率。优先使用已校正的 L2A 产品。
- **云检测**: 应用 QA 波段或使用 [s2cloudless](https://github.com/sentinel-hub/sentinel2-cloud-detector) 进行 Sentinel-2 云检测。Landsat 使用 QA_PIXEL 波段的 CFMask。
- **全色锐化**: 结合多光谱和全色波段获得更高有效分辨率（如 Landsat 8/9 Band 8 的 15m 全色波段）。
- **指数计算**: NDVI、NDWI、NDBI、EVI 及其他光谱指数，用于专题制图。使用 GEE 或 rasterio/xarray 进行批量计算。
- **镶嵌**: 使用中值合成或最优像元选择合并多景影像实现大区域覆盖。GEE 的 `.median()` 合成是常用方法。
- **格式注意**: 优先使用 Cloud-Optimized GeoTIFF (COG) 以实现高效的云端访问。使用 [rio-cogeo](https://github.com/cogeotiff/rio-cogeo) 进行验证或转换。
- **分析就绪数据 (ARD)**: Landsat Collection 2 和 Sentinel-2 L2A 即 ARD。使用 HLS 获取协调的 Landsat+Sentinel-2 时间序列。
- **STAC 工作流**: 使用 `pystac-client` 搜索目录，`odc-stac` 或 `stackstac` 加载到 xarray，配合 Dask 实现可扩展处理。
