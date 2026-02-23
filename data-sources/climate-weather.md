# 气候与天气数据

大气再分析产品、站点观测、天气预报和长期气候预估，用于地理空间分析。

> **快速推荐**
> - **前沿方案**: [ERA5 via Copernicus CDS](https://cds.climate.copernicus.eu) -- 再分析数据的黄金标准，1940 年至今的全球逐小时数据
> - **最佳免费**: [CHIRPS](https://www.chc.ucsb.edu/data/chirps) -- 1981 年至今的高分辨率降水数据，非常适合干旱监测
> - **最快上手**: [Open-Meteo API](https://open-meteo.com) -- 免费天气 API，无需 API Key，返回 JSON

## 再分析数据

将模型输出与观测相结合的网格化大气数据集，生成时空一致的记录。

### ERA5

ECMWF 第五代全球再分析数据，覆盖 1940 年至今。全球使用最广泛的再分析产品。

| 数据集 | 分辨率 | 覆盖范围 | 时间维度 | 格式 | 访问方式 | 标签 |
|--------|--------|----------|----------|------|----------|------|
| ERA5 逐小时（气压层） | 0.25 度（~31km），37 层 | 全球 | 1940 至今，逐小时 | NetCDF、GRIB | [Copernicus CDS](https://cds.climate.copernicus.eu) | 免费 / 前沿 |
| ERA5 逐小时（单层） | 0.25 度（~31km） | 全球 | 1940 至今，逐小时 | NetCDF、GRIB | [Copernicus CDS](https://cds.climate.copernicus.eu) | 免费 / 前沿 |
| ERA5-Land | 0.1 度（~9km） | 全球陆地 | 1950 至今，逐小时 | NetCDF、GRIB | [Copernicus CDS](https://cds.climate.copernicus.eu) | 免费 / 前沿 |
| ERA5 月均值 | 0.25 度（~31km） | 全球 | 1940 至今，逐月 | NetCDF、GRIB | [Copernicus CDS](https://cds.climate.copernicus.eu) | 免费 |
| ERA5 on Google Cloud | 0.25 度 | 全球 | 1940 至今 | Zarr（via BigQuery） | [Google Cloud Public Datasets](https://cloud.google.com/storage/docs/public-datasets/era5) | 免费 |
| ERA5 on AWS | 0.25 度 | 全球 | 1979 至今 | NetCDF | [AWS Open Data](https://registry.opendata.aws/ecmwf-era5/) | 免费 |

### MERRA-2

NASA 现代回顾性研究与应用再分析第 2 版。

| 数据集 | 分辨率 | 覆盖范围 | 时间维度 | 格式 | 访问方式 | 标签 |
|--------|--------|----------|----------|------|----------|------|
| MERRA-2（完整集合） | 0.5 x 0.625 度（~50km） | 全球 | 1980 至今，逐小时/逐月 | NetCDF4 | [NASA GES DISC](https://disc.gsfc.nasa.gov/datasets?project=MERRA-2) | 免费 |
| MERRA-2 via GEE | 0.5 x 0.625 度 | 全球 | 1980 至今 | ImageCollection | [GEE Catalog](https://developers.google.com/earth-engine/datasets/catalog/NASA_GSFC_MERRA) | 免费 |

### 其他再分析产品

| 数据集 | 分辨率 | 覆盖范围 | 时间维度 | 格式 | 访问方式 | 标签 |
|--------|--------|----------|----------|------|----------|------|
| JRA-55 | ~55km (TL319) | 全球 | 1958 至今 | GRIB、NetCDF | [JMA](https://jra.kishou.go.jp/JRA-55/index_en.html) | 免费 |
| NCEP/NCAR Reanalysis 1 | 2.5 度（~278km） | 全球 | 1948 至今 | NetCDF | [NOAA PSL](https://psl.noaa.gov/data/gridded/data.ncep.reanalysis.html) | 免费 |
| NCEP-DOE Reanalysis 2 | 2.5 度（~278km） | 全球 | 1979 至今 | NetCDF | [NOAA PSL](https://psl.noaa.gov/data/gridded/data.ncep.reanalysis2.html) | 免费 |
| CFS Reanalysis (CFSR) | ~38km (T382) | 全球 | 1979-2011 | GRIB2 | [NOAA NCEI](https://www.ncei.noaa.gov/products/weather-climate-models/climate-forecast-system) | 免费 |
| 20th Century Reanalysis v3 | ~75km | 全球 | 1836-2015 | NetCDF | [NOAA PSL](https://psl.noaa.gov/data/gridded/data.20thC_ReanV3.html) | 免费 -- 最长记录 |

## 站点数据

来自气象站和监测网络的站点观测数据。

| 数据集 | 覆盖范围 | 变量 | 时间维度 | 格式 | 访问方式 | 标签 |
|--------|----------|------|----------|------|----------|------|
| GHCN-Daily | 全球（~10 万站点） | 降水、气温（最高/最低）、降雪 | 1763 至今，逐日 | CSV | [NOAA NCEI](https://www.ncei.noaa.gov/products/land-based-station/global-historical-climatology-network-daily) | 免费 / 实用 |
| GSOD（全球每日摘要） | 全球（~9000 站点） | 气温、降水、风速、气压、能见度 | 1929 至今，逐日 | CSV | [NOAA NCEI](https://www.ncei.noaa.gov/access/search/data-search/global-summary-of-the-day) | 免费 |
| ISD（综合地面数据库） | 全球（~3.5 万站点） | 100+ 变量 | 1901 至今，逐小时/亚小时 | 定宽、CSV | [NOAA NCEI](https://www.ncei.noaa.gov/products/land-based-station/integrated-surface-database) | 免费 |
| CRU TS v4.07 | 全球（站点网格化） | 气温、降水、云量、日温差、水汽压 | 1901 至今，逐月 | NetCDF | [UEA CRU](https://crudata.uea.ac.uk/cru/data/hrg/) | 免费 |
| WorldClim v2.1 | 全球（插值） | 气温（最低/最高/平均）、降水 | 气候态（1970-2000） | GeoTIFF | [worldclim.org](https://www.worldclim.org) | 免费 / 实用 |
| CHIRPS v2.0 | 50N-50S | 降水 | 1981 至今，日/候/月 | GeoTIFF、NetCDF、BIL | [CHG UCSB](https://www.chc.ucsb.edu/data/chirps) | 免费 / 前沿 |
| GPM IMERG | 60N-60S | 降水 | 2000 至今，30 分钟/日/月 | HDF5、NetCDF | [NASA GES DISC](https://disc.gsfc.nasa.gov/datasets?keywords=IMERG) | 免费 / 前沿 |
| TerraClimate | 全球（~4km） | 气温、降水、蒸散、土壤湿度等 14 个变量 | 1958 至今，逐月 | NetCDF | [climatologylab.org](https://www.climatologylab.org/terraclimate.html)、[GEE](https://earthengine.google.com) | 免费 |

## 预报数据

数值天气预报和短期预报数据集。

| 数据集 | 分辨率 | 覆盖范围 | 预报时效 | 格式 | 访问方式 | 标签 |
|--------|--------|----------|----------|------|----------|------|
| GFS（全球预报系统） | 0.25 度（~28km） | 全球 | 16 天 | GRIB2 | [NOAA NOMADS](https://nomads.ncep.noaa.gov)、[AWS](https://registry.opendata.aws/noaa-gfs-bdp-pds/) | 免费 / 实用 |
| ECMWF IFS (HRES) | ~9km (Tco1279) | 全球 | 10 天（集合预报 15 天） | GRIB | [ECMWF](https://www.ecmwf.int)（注册用户） | 免费（基础） / 前沿 |
| ECMWF Open Data | 0.25 度 | 全球 | 10 天 | GRIB2 | [ECMWF Open Data](https://www.ecmwf.int/en/forecasts/datasets/open-data) | 免费 |
| ICON（非静力正二十面体模型） | ~13km（全球）、~6.5km（欧洲） | 全球 / 欧洲 | 7.5 天 | GRIB2 | [DWD Open Data](https://opendata.dwd.de/weather/nwp/) | 免费 |
| NAM（北美中尺度模型） | 12km / 3km（CONUS 嵌套） | 北美 | 84 小时 | GRIB2 | [NOAA NOMADS](https://nomads.ncep.noaa.gov) | 免费 |
| HRRR（高分辨率快速刷新） | 3km | CONUS | 48 小时（逐小时更新） | GRIB2 | [AWS](https://registry.opendata.aws/noaa-hrrr-pds/)、[Google Cloud](https://console.cloud.google.com/marketplace/details/noaa-public/hrrr) | 免费 / 前沿（CONUS） |
| Open-Meteo API | 不定（最优 NWP） | 全球 | 7-16 天 | JSON | [open-meteo.com](https://open-meteo.com) | 免费（无需 API Key） |

## 气候预估

长期气候模式输出，用于未来情景分析。

| 数据集 | 分辨率 | 情景 | 时间维度 | 格式 | 访问方式 | 标签 |
|--------|--------|------|----------|------|----------|------|
| CMIP6 | 不等（50-250km，30+ 模式） | SSP1-2.6 至 SSP5-8.5 | 2015-2100+ | NetCDF | [ESGF](https://esgf-node.llnl.gov/projects/cmip6/)、[GEE](https://earthengine.google.com) | 免费 / 前沿 |
| CORDEX（区域降尺度） | ~12-50km（降尺度） | RCP/SSP | 2006-2100 | NetCDF | [ESGF](https://esgf-node.llnl.gov/projects/cordex/)、[Copernicus CDS](https://cds.climate.copernicus.eu) | 免费 |
| NEX-GDDP-CMIP6 | 0.25 度（~28km，偏差校正） | SSP2-4.5、SSP5-8.5 | 1950-2100，逐日 | NetCDF | [NASA NEX](https://www.nccs.nasa.gov/services/data-collections/land-based-products/nex-gddp-cmip6)、[GEE](https://earthengine.google.com) | 免费 / 前沿（偏差校正） |
| WorldClim Future Bioclim | ~1km（降尺度） | SSP1-2.6 至 SSP5-8.5 | 2021-2100（4 个时段） | GeoTIFF | [worldclim.org](https://www.worldclim.org) | 免费 / 实用 |
| CHELSA v2.1 | ~1km（降尺度） | SSP1-2.6 至 SSP5-8.5 | 2011-2100 | GeoTIFF | [chelsa-climate.org](https://chelsa-climate.org) | 免费 / 前沿（高分辨率） |
| ISIMIP | 不等（0.5 度常用） | SSP1-2.6 至 SSP5-8.5 | 1850-2100 | NetCDF | [isimip.org](https://www.isimip.org/outputdata/) | 免费 -- 多部门影响 |

## 处理工具

| 工具 | 类型 | 用途 | 许可证 | URL |
|------|------|------|--------|-----|
| [xarray](https://xarray.dev) | Python 库 | 多维数组处理，支持 NetCDF/GRIB/Zarr | Apache-2.0 | [docs.xarray.dev](https://docs.xarray.dev) |
| [cfgrib](https://github.com/ecmwf/cfgrib) | Python 库 | 将 GRIB 文件读入 xarray | Apache-2.0 | [PyPI](https://pypi.org/project/cfgrib/) |
| [CDO（气候数据操作工具）](https://code.mpimet.mpg.de/projects/cdo) | 命令行工具 | 处理气候/NWP 模式输出 | GPL-2.0 | [MPI-M](https://code.mpimet.mpg.de/projects/cdo) |
| [NCO（NetCDF 操作工具）](https://nco.sourceforge.net) | 命令行工具 | 操作 NetCDF 文件（子集、合并、计算） | GPL-3.0 | [nco.sourceforge.net](https://nco.sourceforge.net) |
| [Copernicus CDS API](https://cds.climate.copernicus.eu/api-how-to) | Python API | 下载 ERA5 及其他 CDS 数据集 | 免费 | [cds.climate.copernicus.eu](https://cds.climate.copernicus.eu) |
