# 高程与地形数据

全球和区域高程数据集，包括数字高程模型（DEM）、水深测量数据和 LiDAR 点云。

> **快速推荐**
> - **前沿方案**: [Copernicus GLO-30 DEM](https://spacedata.copernicus.eu/collections/copernicus-digital-elevation-model) -- 基于 TanDEM-X 的全球 30m DEM，免费，AWS 上提供 COG 格式
> - **最佳免费**: [FABDEM](https://data.bris.ac.uk/data/dataset/s5hqmjcdj8yo2ibzi9b4ew3sn) -- 从 Copernicus DEM 中去除了森林和建筑，非常适合水文分析
> - **最快上手**: [Mapzen Terrain Tiles on AWS](https://registry.opendata.aws/terrain-tiles/) -- 预切片全球高程数据，可直接用于 Web 可视化

## 全球 DEM

可免费获取的全球数字高程模型，用于地形分析、水文建模和可视化。

### SRTM

航天飞机雷达地形测绘任务，提供 2000 年近全球高程覆盖。

| 数据集 | 分辨率 | 覆盖范围 | 格式 | 访问方式 | 标签 |
|--------|--------|----------|------|----------|------|
| SRTM 1 角秒（30m） | ~30m | 60N - 56S | GeoTIFF、HGT | [USGS EarthExplorer](https://earthexplorer.usgs.gov)、[GEE](https://earthengine.google.com) | 免费 |
| SRTM 3 角秒（90m） | ~90m | 60N - 56S | GeoTIFF、HGT | [USGS EarthExplorer](https://earthexplorer.usgs.gov) | 免费 |
| SRTM 空洞填补版（v3） | ~30m | 60N - 56S | GeoTIFF | [USGS EarthExplorer](https://earthexplorer.usgs.gov) | 免费 |
| SRTM via AWS | ~30m | 60N - 56S | GeoTIFF (COG) | [AWS Open Data](https://registry.opendata.aws/terrain-tiles/) | 免费 |

### ASTER GDEM

先进星载热发射与反射辐射计全球数字高程模型。

| 数据集 | 分辨率 | 覆盖范围 | 格式 | 访问方式 | 标签 |
|--------|--------|----------|------|----------|------|
| ASTER GDEM v3 | ~30m | 83N - 83S | GeoTIFF | [NASA Earthdata](https://search.earthdata.nasa.gov)、[GEE](https://earthengine.google.com) | 免费 |
| ASTER GDEM via LP DAAC | ~30m | 83N - 83S | GeoTIFF、COG | [LP DAAC](https://lpdaac.usgs.gov) | 免费 |

### Copernicus DEM

源自 WorldDEM/TanDEM-X 数据的 Copernicus 数字高程模型。目前最好的免费全球 DEM。

| 数据集 | 分辨率 | 覆盖范围 | 格式 | 访问方式 | 标签 |
|--------|--------|----------|------|----------|------|
| GLO-30 | ~30m | 全球 | COG | [AWS Open Data](https://registry.opendata.aws/copernicus-dem/)、[Copernicus PANDA](https://panda.copernicus.eu)、[Planetary Computer](https://planetarycomputer.microsoft.com) | 免费 / 前沿 |
| GLO-90 | ~90m | 全球 | COG | [AWS Open Data](https://registry.opendata.aws/copernicus-dem/)、[Copernicus PANDA](https://panda.copernicus.eu) | 免费 |
| EEA-10 | ~10m | 欧洲 | COG | [Copernicus Data Space](https://dataspace.copernicus.eu) | 免费（仅欧洲） |

### ALOS World 3D

日本宇宙航空研究开发机构的全球高程数据集。

| 数据集 | 分辨率 | 覆盖范围 | 格式 | 访问方式 | 标签 |
|--------|--------|----------|------|----------|------|
| AW3D30 v3.2 | ~30m | 全球 | GeoTIFF | [JAXA ALOS Research](https://www.eorc.jaxa.jp/ALOS/en/dataset/aw3d30/aw3d30_e.htm)、[GEE](https://earthengine.google.com) | 免费 |
| AW3D5（商业版） | ~5m | 全球 | GeoTIFF | [JAXA](https://www.aw3d.jp/en/) | 商业 |

### 其他全球 DEM

| 数据集 | 分辨率 | 覆盖范围 | 格式 | 访问方式 | 标签 |
|--------|--------|----------|------|----------|------|
| NASADEM | ~30m | 60N - 56S | GeoTIFF | [NASA Earthdata](https://search.earthdata.nasa.gov)、[GEE](https://earthengine.google.com) | 免费 -- 重处理的 SRTM |
| FABDEM | ~30m | 全球 | GeoTIFF | [University of Bristol](https://data.bris.ac.uk/data/dataset/s5hqmjcdj8yo2ibzi9b4ew3sn) | 免费 / 前沿 -- 去除建筑和森林 |
| MERIT DEM | ~90m | 60N - 60S | GeoTIFF | [U-Tokyo Hydro Lab](http://hydro.iis.u-tokyo.ac.jp/~yamadai/MERIT_DEM/) | 免费 -- 误差消除 |
| MERIT Hydro | ~90m | 60N - 60S | GeoTIFF | [U-Tokyo Hydro Lab](http://hydro.iis.u-tokyo.ac.jp/~yamadai/MERIT_Hydro/) | 免费 -- 水文校正 |
| Mapzen Terrain Tiles | ~30m（不等） | 全球 | Terrarium/Normal PNG、Quantized Mesh | [AWS Open Data](https://registry.opendata.aws/terrain-tiles/) | 免费 -- Web 优化 |
| TanDEM-X 90m | ~90m | 全球 | GeoTIFF | [DLR](https://tandemx-90m.dlr.de/) | 免费（需注册） |

## 水深测量

海底和水下地形高程数据集。

| 数据集 | 分辨率 | 覆盖范围 | 格式 | 访问方式 | 标签 |
|--------|--------|----------|------|----------|------|
| GEBCO 2023 | 15 角秒（~450m） | 全球海洋 | NetCDF、GeoTIFF、COG | [gebco.net](https://www.gebco.net) | 免费 / 前沿 |
| ETOPO 2022（全球地形起伏模型） | 15/60 角秒 | 全球（陆地 + 海洋合并） | NetCDF、GeoTIFF、COG | [NOAA NCEI](https://www.ncei.noaa.gov/products/etopo-global-relief-model) | 免费 / 前沿 |
| EMODnet Bathymetry | ~115m | 欧洲海域 | GeoTIFF、ASCII、WMS | [emodnet.ec.europa.eu](https://emodnet.ec.europa.eu/en/bathymetry) | 免费 |
| SRTM15+ v2.5 | 15 角秒 | 全球（陆地 + 海洋） | NetCDF | [topex.ucsd.edu](https://topex.ucsd.edu/marine_grav/srtm15.html) | 免费 |
| NOAA Coastal Relief Model | 3 角秒（~90m） | 美国沿海水域 | NetCDF、ASCII | [NOAA NCEI](https://www.ncei.noaa.gov/products/coastal-relief-model) | 免费 |

## LiDAR 数据源

用于高分辨率地形测绘的机载和地面 LiDAR 点云数据集。

| 数据集 | 分辨率 | 覆盖范围 | 格式 | 访问方式 | 标签 |
|--------|--------|----------|------|----------|------|
| USGS 3DEP | 1m / 0.5m (QL1/QL2) | 美国（~85% 完成） | LAZ、LAS、COG（衍生产品） | [USGS National Map](https://apps.nationalmap.gov/lidar-explorer/)、[AWS](https://registry.opendata.aws/usgs-lidar/) | 免费 / 前沿 |
| AHN（荷兰现势高程）v4 | 0.5m | 荷兰 | LAZ、GeoTIFF | [ahn.nl](https://www.ahn.nl) | 免费 |
| Environment Agency LiDAR | 0.25m-2m | 英格兰 | ASC、LAZ、GeoTIFF | [data.gov.uk](https://environment.data.gov.uk/DefraDataDownload/?Mode=survey) | 免费 |
| OpenTopography | 不等（0.25m-5m） | 全球（部分区域，300+ 数据集） | LAZ、LAS | [opentopography.org](https://opentopography.org) | 免费（需注册） |
| ICESat-2 ATL08（陆地与植被） | 足迹级 | 全球 | HDF5 | [NASA Earthdata](https://search.earthdata.nasa.gov)、[NSIDC](https://nsidc.org/data/atl08) | 免费 |
| GEDI L2A/L2B（森林结构） | 25m 足迹 | 51.5N - 51.5S | HDF5 | [NASA Earthdata](https://search.earthdata.nasa.gov)、[GEE](https://earthengine.google.com) | 免费 / 前沿（森林冠层高度） |
| EU-DEM v1.1 | 25m | 欧洲（EEA39） | GeoTIFF | [Copernicus Land Monitoring](https://land.copernicus.eu/imagery-in-situ/eu-dem) | 免费 |
| Geoscience Australia LiDAR | 1-5m | 澳大利亚（部分区域） | LAZ | [elvis.ga.gov.au](https://elevation.fsdf.org.au/) | 免费 |
