# R 地理空间技术栈

> 现代 R 空间生态系统精选指南，按用途分类：核心 I/O、可视化和分析。适用时会标注旧包及其现代继任者。

> **快速推荐**
> - **从这里开始：** sf（矢量）+ terra（栅格）-- 现代核心
> - **最佳交互式地图：** tmap (mode = "view") 或 mapview（一行代码）
> - **出版级地图：** ggplot2 + geom_sf() + tidyterra
> - **3D 可视化：** rayshader
> - **点模式：** spatstat
> - **空间回归：** spatialreg + GWmodel

---

## 目录

- [核心库](#核心库)
- [可视化](#可视化)
- [分析](#分析)
- [环境搭建](#环境搭建)

---

## 核心库

现代 R 空间技术栈已围绕 `sf`（矢量）和 `terra`（栅格）统一，取代了旧的 `sp`、`rgdal` 和 `raster` 包。

| 包 | 用途 | 继任于 | CRAN |
|---|---|---|---|
| [sf](https://r-spatial.github.io/sf/) | 矢量数据 (Simple Features) | `sp`、`rgdal`、`rgeos` | [CRAN](https://cran.r-project.org/package=sf) |
| [terra](https://rspatial.github.io/terra/) | 栅格和矢量数据 | `raster`、`rgdal` | [CRAN](https://cran.r-project.org/package=terra) |
| [stars](https://r-spatial.github.io/stars/) | 时空数组 | `raster`（数据立方体场景） | [CRAN](https://cran.r-project.org/package=stars) |
| [sp](https://edzer.github.io/sp/) | 空间类（旧版） | —（正在退役） | [CRAN](https://cran.r-project.org/package=sp) |
| [s2](https://r-spatial.github.io/s2/) | 球面几何 | `sf` 中的平面几何 | [CRAN](https://cran.r-project.org/package=s2) |
| [gdalcubes](https://gdalcubes.github.io/) | 对地观测数据立方体 | — | [CRAN](https://cran.r-project.org/package=gdalcubes) |
| [arrow + geoarrow](https://arrow.apache.org/docs/r/) | GeoParquet / 大数据 | — | [CRAN](https://cran.r-project.org/package=arrow) |
| [tidyterra](https://dieghernan.github.io/tidyterra/) | terra 对象的 ggplot2 支持 | — | [CRAN](https://cran.r-project.org/package=tidyterra) |

### 迁移指南：从 sp/raster 到 sf/terra

| 旧包 | 新包 | 主要差异 |
|---|---|---|
| `sp::SpatialPointsDataFrame` | `sf::st_as_sf()` | sf 使用带几何列的类 tibble 数据框 |
| `rgdal::readOGR()` | `sf::st_read()` | sf 自动检测格式，返回 sf 数据框 |
| `rgdal::writeOGR()` | `sf::st_write()` | sf 支持 GeoPackage、GeoJSON、Parquet 等 |
| `raster::raster()` | `terra::rast()` | terra 更快，使用 C++ 后端，更低内存 |
| `raster::stack()` | `terra::rast(c(...))` | terra 原生处理多波段 |
| `rgeos::gBuffer()` | `sf::st_buffer()` | sf 通过 s2 使用 GEOS 进行球面几何 |
| `sp::over()` | `sf::st_join()` | sf 使用 tidyverse 风格的连接 |

### 迁移说明

自 2024 年起，`rgdal`、`rgeos` 和 `maptools` 已从 CRAN 退役。如果你的代码使用这些包，请迁移到 `sf`（矢量）和 `terra`（栅格）。`sf` 包为大多数操作提供了直接替换方案。

---

## 可视化

R 拥有优秀的制图库，从图形语法地图到交互式 Web 地图。

| 包 | 用途 | 继任于 | CRAN |
|---|---|---|---|
| [tmap](https://r-tmap.github.io/tmap/) | 专题地图（静态 + 交互式） | — | [CRAN](https://cran.r-project.org/package=tmap) |
| [ggplot2](https://ggplot2.tidyverse.org/) + `geom_sf()` | 图形语法地图 | `ggmap`、`spplot` | [CRAN](https://cran.r-project.org/package=ggplot2) |
| [leaflet](https://rstudio.github.io/leaflet/) | 交互式 Web 地图 | — | [CRAN](https://cran.r-project.org/package=leaflet) |
| [mapview](https://r-spatial.github.io/mapview/) | 快速交互式查看 | — | [CRAN](https://cran.r-project.org/package=mapview) |
| [mapsf](https://riatelab.github.io/mapsf/) | 出版级专题地图 | `cartography` | [CRAN](https://cran.r-project.org/package=mapsf) |
| [rayshader](https://www.rayshader.com/) | 3D 地图和高程 | — | [CRAN](https://cran.r-project.org/package=rayshader) |
| [plotly](https://plotly-r.com/) | 交互式图表 + 地图 | — | [CRAN](https://cran.r-project.org/package=plotly) |
| [tidyterra](https://dieghernan.github.io/tidyterra/) | ggplot2 + terra 集成 | — | [CRAN](https://cran.r-project.org/package=tidyterra) |

### tidyterra：栅格的 ggplot2

tidyterra 桥接 terra SpatRaster 对象和 ggplot2，实现栅格数据的图形语法：

```r
library(tidyterra)
library(terra)
library(ggplot2)

dem <- rast("elevation.tif")
ggplot() +
  geom_spatraster(data = dem) +
  scale_fill_hypso_c() +
  theme_minimal()
```

### rayshader：3D 地形可视化

rayshader 将高程数据转换为 3D 渲染地图，支持山体阴影、水体检测和相机控制：

```r
library(rayshader)
library(terra)

dem <- rast("elevation.tif") |> as.matrix()
dem |>
  sphere_shade(texture = "desert") |>
  add_shadow(ray_shade(dem)) |>
  plot_3d(dem, zscale = 10, theta = -45, phi = 30)
render_snapshot("3d_map.png")
```

### 选择可视化包

- **快速探索：** `mapview`（一行代码的交互式地图）
- **出版级静态地图：** `tmap` (mode = "plot") 或 `mapsf`
- **图形语法集成：** `ggplot2 + geom_sf()`
- **交互式仪表盘：** `leaflet` 或 `tmap` (mode = "view")
- **3D 地形可视化：** `rayshader`

---

## 分析

R 拥有深厚的空间统计、点模式分析和地统计学生态系统。

| 包 | 用途 | 继任于 | CRAN |
|---|---|---|---|
| [spdep](https://r-spatial.github.io/spdep/) | 空间依赖与自相关 | — | [CRAN](https://cran.r-project.org/package=spdep) |
| [spatstat](https://spatstat.org/) | 点模式分析 | — | [CRAN](https://cran.r-project.org/package=spatstat) |
| [gstat](https://r-spatial.github.io/gstat/) | 地统计学（克里金、变异函数） | — | [CRAN](https://cran.r-project.org/package=gstat) |
| [spatialreg](https://r-spatial.github.io/spatialreg/) | 空间回归模型 | 旧 `spdep` 的一部分 | [CRAN](https://cran.r-project.org/package=spatialreg) |
| [GWmodel](https://cran.r-project.org/package=GWmodel) | 地理加权模型 | — | [CRAN](https://cran.r-project.org/package=GWmodel) |
| [rgeoda](https://geodacenter.github.io/rgeoda/) | R 中的 GeoDa 空间分析 | — | [CRAN](https://cran.r-project.org/package=rgeoda) |
| [osmdata](https://docs.ropensci.org/osmdata/) | 下载 OpenStreetMap 数据 | — | [CRAN](https://cran.r-project.org/package=osmdata) |
| [tidygeocoder](https://jessecambon.github.io/tidygeocoder/) | 地理编码 | `ggmap::geocode` | [CRAN](https://cran.r-project.org/package=tidygeocoder) |
| [accessibility](https://ipeagit.github.io/accessibility/) | 交通可达性指标 | — | [CRAN](https://cran.r-project.org/package=accessibility) |
| [stplanr](https://docs.ropensci.org/stplanr/) | 交通规划 | — | [CRAN](https://cran.r-project.org/package=stplanr) |
| [sfnetworks](https://luukvdmeer.github.io/sfnetworks/) | 整洁的空间网络 | — | [CRAN](https://cran.r-project.org/package=sfnetworks) |

### 应该使用哪个 R 空间分析包？

- **空间自相关（Moran's I、LISA）：** spdep
- **空间回归（滞后、误差、Durbin）：** spatialreg
- **地理加权回归：** GWmodel
- **点模式分析（K 函数、密度）：** spatstat
- **克里金和变异函数：** gstat
- **R 中的 GeoDa 风格分析：** rgeoda
- **网络分析（路径规划、中心性）：** sfnetworks、dodgr
- **交通可达性（等时圈、2SFCA）：** r5r、accessibility
- **下载 OSM 数据：** osmdata
- **地理编码：** tidygeocoder

---

## 环境搭建

### 安装核心包

```r
# 安装核心空间包
install.packages(c("sf", "terra", "stars", "tmap", "ggplot2", "leaflet", "mapview"))

# 安装分析包
install.packages(c("spdep", "spatstat", "gstat", "spatialreg", "GWmodel"))

# 安装数据获取包
install.packages(c("osmdata", "tidygeocoder", "gdalcubes"))
```

### 系统依赖

在 Linux 上，安装 R 空间包前需要系统库：

```bash
# Ubuntu/Debian
sudo apt-get install \
  libgdal-dev libgeos-dev libproj-dev \
  libudunits2-dev libsqlite3-dev
```

在 macOS 上使用 Homebrew：

```bash
brew install gdal geos proj
```

### Docker

```dockerfile
FROM rocker/geospatial:4.3
RUN install2.r --error \
  tmap mapview spdep spatstat gstat GWmodel rgeoda
```

`rocker/geospatial` 镜像预装了 `sf`、`terra`、`stars` 和系统依赖。

### 使用 renv 的可复现 R 环境

```r
# 在项目中初始化 renv
renv::init()

# 正常安装包
install.packages(c("sf", "terra", "tmap", "spdep"))

# 对当前包进行快照
renv::snapshot()

# 在另一台机器上恢复
renv::restore()
```

这会创建一个 `renv.lock` 文件，锁定精确的包版本以确保可复现性。

---

[返回数据分析](README.md) · [返回主 README](../README.md)
