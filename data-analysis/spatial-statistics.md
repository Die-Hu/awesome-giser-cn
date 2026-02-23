# 空间统计

> GIS 中常用空间统计方法指南，从探索性分析到高级空间回归。涵盖概念、工具和各方法的适用场景。

> **快速推荐**
> - **学习用 GUI：** GeoDa（免费、交互式、优秀教程）
> - **Python：** PySAL (esda + spreg + mgwr)
> - **R：** spdep + spatialreg + spatstat
> - **空间自相关：** Moran's I（全局）+ LISA（局部）
> - **插值：** 普通克里金，使用 gstat (R) 或 pykrige (Python)

---

## 目录

- [探索性空间数据分析 (ESDA)](#探索性空间数据分析-esda)
- [点模式分析](#点模式分析)
- [空间自相关](#空间自相关)
- [地统计学](#地统计学)
- [空间回归](#空间回归)
- [工具对比](#工具对比)

---

## 探索性空间数据分析 (ESDA)

ESDA 是 EDA（探索性数据分析）的空间版本。它帮助你在应用正式模型之前理解数据的空间分布。

### 关键技术

| 技术 | 揭示内容 | 适用时机 |
|---|---|---|
| 分级统计图 | 变量的空间分布 | 任何面数据的第一次查看 |
| 箱线图地图 | 识别空间异常值 | 在空间上下文中查找异常高/低值 |
| 变形地图 | 相对于地理的量级 | 传达人口加权的模式 |
| 空间直方图 | 按位置的频率分布 | 比较子区域间的分布 |
| Moran 散点图 | 空间自相关结构 | 可视化值与其邻域的关系 |

### 工作流

1. 映射原始变量（分级统计图）
2. 检查直方图和描述性统计
3. 构建空间权重（见空间自相关部分）
4. 创建 Moran 散点图评估空间依赖性
5. 映射空间滞后与原始变量对比
6. 在属性空间和地理空间中识别异常值

### PySAL 中的 ESDA 示例

```python
import geopandas as gpd
from libpysal.weights import Queen
from esda.moran import Moran, Moran_Local

gdf = gpd.read_file("census_tracts.gpkg")
w = Queen.from_dataframe(gdf)
w.transform = 'r'  # 行标准化权重

# 全局 Moran's I
mi = Moran(gdf["income"], w)
print(f"Moran's I: {mi.I:.4f}, p 值: {mi.p_sim:.4f}")

# 局部 Moran's I (LISA)
lisa = Moran_Local(gdf["income"], w)
gdf["lisa_cluster"] = lisa.q  # 1=HH, 2=LH, 3=LL, 4=HL
gdf["lisa_sig"] = lisa.p_sim < 0.05
```

---

## 点模式分析

点模式分析检验一组事件（点）是否表现出聚集、离散或随机性，以及在什么空间尺度上。

### 方法

| 方法 | 回答的问题 | 假设 | 工具 |
|---|---|---|---|
| **样方分析** | 密度在研究区域内是否均匀？ | 均质研究区域 | `spatstat` (R)、`pointpats` (Python) |
| **最近邻指数 (NNI)** | 点是否比 CSR 预期更近（或更远）？ | 完全空间随机 (CSR) 作为零假设 | GeoDa、`pointpats`、`spatstat` |
| **Ripley's K 函数** | 在什么距离上出现聚集（或离散）？ | 各向同性、平稳过程 | `spatstat`、`pointpats` |
| **L 函数** | K 函数的稳定化版本（更易解释） | 同 K 函数 | `spatstat`、`pointpats` |
| **G 函数** | 最近邻距离分布 | CSR 零假设 | `spatstat`、`pointpats` |
| **核密度估计 (KDE)** | 强度面是什么样的？ | 带宽选择很重要 | QGIS、ArcGIS、`scipy`、`spatstat` |
| **DBSCAN** | 空间聚类是什么？ | 最小点数和距离参数 | `scikit-learn`、`hdbscan` |

### 关键概念

- **完全空间随机 (CSR)：** 大多数点模式检验的零假设。点独立且均匀分布。
- **一阶效应：** 研究区域内强度（密度）的变化。
- **二阶效应：** 点之间的交互作用（吸引 = 聚集，排斥 = 离散）。
- **边缘校正：** 研究区域边界附近的点可能使结果产生偏差。使用边界、保护区或环形校正。

### R 中的点模式分析示例

```r
library(spatstat)

# 从坐标创建点模式
pp <- ppp(x, y, window = owin(c(xmin, xmax), c(ymin, ymax)))

# 使用 Clark-Evans 最近邻指数检验 CSR
clarkevans.test(pp, correction = "guard")

# Ripley's K 函数 + 蒙特卡洛包络
k_env <- envelope(pp, Kest, nsim = 99)
plot(k_env, main = "Ripley's K 函数")

# 核密度估计
dens <- density(pp, sigma = bw.diggle)
plot(dens, main = "核密度估计")
```

---

## 空间自相关

空间自相关衡量邻近观测值具有相似（或不同）值的程度。它是空间统计中最基本的概念之一。

### 全局度量

| 度量 | 检验内容 | 范围 | 解释 |
|---|---|---|---|
| **Moran's I** | 值的整体空间聚集 | -1 到 +1 | +1 = 完全聚集，0 = 随机，-1 = 完全离散 |
| **Geary's C** | 类似 Moran's I，对局部变化更敏感 | 0 到 2+ | <1 = 正自相关，1 = 随机，>1 = 负自相关 |
| **Getis-Ord General G** | 高值或低值的聚集 | 取决于上下文 | 高 G = 热点聚集，低 G = 冷点聚集 |

### 局部度量 (LISA)

| 度量 | 识别内容 | 输出 |
|---|---|---|
| **局部 Moran's I** | 局部聚类和空间异常值 | HH（热点）、LL（冷点）、HL（高异常值）、LH（低异常值） |
| **Getis-Ord Gi\*** | 统计显著的热点和冷点 | 每个要素的 Z 分数和 p 值 |
| **局部 Geary** | 局部空间关联（支持多变量） | 聚类分类 |

### 空间权重

空间自相关检验的结果取决于你如何定义"邻居"。常见空间权重：

| 权重类型 | 定义 | 最适合 |
|---|---|---|
| Queen 邻接 | 共享边界或顶点 | 规则多边形（人口普查区、网格单元） |
| Rook 邻接 | 共享边界（不含顶点） | 规则网格 |
| K 近邻 (KNN) | 按质心距离的 K 个最近要素 | 不规则多边形、点 |
| 距离带 | 距离阈值内的所有要素 | 点，当存在有意义的距离时 |
| 反距离 | 权重随距离递减 | 连续空间过程 |
| 核函数 | 平滑距离衰减函数 | 回归、平滑 |

### 空间权重对比

- **Queen 邻接**：人口普查类多边形最常用。多边形的邻居包括所有共享边界或角顶点的单元。通常每个单元产生 5-8 个邻居。
- **Rook 邻接**：更严格——只计算共享边。产生更少邻居（通常 4-6 个）。最适合规则网格。
- **KNN (k=5 或 k=8)**：基于质心距离的固定数量邻居。适用于不规则几何和点数据。确保每个观测值具有相同数量的邻居。
- **距离带**：阈值距离内的所有要素。选择阈值确保每个单元至少有一个邻居（使用 `libpysal.weights.min_threshold_distance()`）。

---

## 地统计学

地统计学使用变异函数建模空间连续性，并通过克里金进行空间预测（插值）。

### 关键概念

| 概念 | 描述 |
|---|---|
| **区域化变量** | 在空间上连续变化的变量（如土壤 pH、温度） |
| **变异函数（半变异函数）** | 描述空间相似性如何随距离递减的函数 |
| **块金值** | 距离为 0 时的变异函数值（测量误差 + 微尺度变异） |
| **基台值** | 变异函数的平台值（总方差） |
| **变程** | 变异函数达到基台值的距离（空间相关距离） |

### 克里金方法

| 方法 | 适用时机 | 假设 |
|---|---|---|
| **普通克里金** | 插值单个变量，均值未知 | 二阶平稳 |
| **简单克里金** | 均值已知且恒定 | 严格平稳 |
| **泛克里金** | 变量有空间趋势 | 趋势需建模（多项式、外部漂移） |
| **指示克里金** | 估计超过阈值的概率 | 数据的二值化转换 |
| **协同克里金** | 多个相关变量 | 交叉变异函数模型 |
| **回归克里金** | 回归与残差克里金结合 | 所有位置都有预测变量 |

### 变异函数模型

| 模型 | 形状 | 适用场景 |
|---|---|---|
| 球面 | S 形曲线 | 最常用；通用 |
| 指数 | 渐近逼近基台值 | 相关性逐渐衰减的过程 |
| 高斯 | 原点附近平滑 | 非常平滑的空间过程 |
| Matern | 灵活平滑参数 | 需要控制平滑度时 |

### R 中的克里金示例

```r
library(gstat)
library(sf)

# 计算经验变异函数
v <- variogram(zinc ~ 1, data = meuse_sf)

# 拟合变异函数模型
v_fit <- fit.variogram(v, vgm(psill = 1, model = "Sph", range = 900, nugget = 0.1))
plot(v, v_fit, main = "拟合变异函数")

# 普通克里金
kriged <- krige(zinc ~ 1, meuse_sf, newdata = grid_sf, model = v_fit)
plot(kriged["var1.pred"], main = "克里金预测")
```

### 变异函数解剖

```
半方差
    |
    |          ........ 基台值（总方差）
    |        .
    |      .   <-- 变程（相关距离）
    |    .
    |  .
    |.
    +-- 块金值（测量误差 + 微尺度变异）
    +---------------------------------- 距离（滞后）
```

---

## 空间回归

当你的数据表现出空间自相关时，标准 OLS 回归违反了独立性假设。空间回归模型明确考虑空间结构。

### 何时使用空间回归

1. 运行 OLS 回归
2. 对残差检验空间自相关（残差的 Moran's I）
3. 如果存在显著空间自相关，选择空间模型
4. 使用拉格朗日乘数 (LM) 诊断在滞后和误差模型间选择

### 模型类型

| 模型 | 缩写 | 建模内容 | 适用时机 |
|---|---|---|---|
| **空间滞后 (SAR)** | SLM | 因变量中的空间依赖 | 一个区域的结果影响邻域（扩散） |
| **空间误差 (SEM)** | SEM | 误差项中的空间自相关 | 遗漏变量具有空间结构 |
| **空间 Durbin (SDM)** | SDM | 因变量和自变量的滞后 | 溢出效应和局部效应都重要 |
| **GWR** | GWR | 空间变化的系数 | 关系在空间上变化 |
| **MGWR** | MGWR | 多尺度 GWR（每个变量不同带宽） | 不同过程在不同尺度上运作 |

### 诊断工作流

```
OLS 回归
    |
    +--> 检验残差（Moran's I）
           |
           +--> 不显著 --> 使用 OLS（无需空间模型）
           |
           +--> 显著 --> 运行 LM 诊断
                                   |
                                   +--> LM-Lag 显著，LM-Error 不显著 --> 空间滞后 (SLM)
                                   |
                                   +--> LM-Error 显著，LM-Lag 不显著 --> 空间误差 (SEM)
                                   |
                                   +--> 两者都显著 --> 比较稳健 LM 检验
                                   |                           |
                                   |                           +--> 稳健 LM-Lag 显著 --> SLM
                                   |                           +--> 稳健 LM-Error 显著 --> SEM
                                   |                           +--> 两者都显著 --> SDM
                                   |
                                   +--> 怀疑关系变化 --> GWR / MGWR
```

### PySAL 中的空间回归示例

```python
from spreg import ML_Lag, ML_Error, OLS
from libpysal.weights import Queen
import numpy as np

w = Queen.from_dataframe(gdf)
w.transform = 'r'

y = gdf[["house_price"]].values
X = gdf[["sqft", "distance_cbd", "green_pct"]].values

# 步骤 1：运行 OLS 并检查残差自相关
ols = OLS(y, X, w=w, spat_diag=True, name_y="price", name_x=["sqft","dist","green"])
# 在 ols.summary 中检查 LM-Lag 和 LM-Error 的 p 值

# 步骤 2：根据诊断结果拟合空间滞后或误差模型
lag = ML_Lag(y, X, w=w, name_y="price", name_x=["sqft","dist","green"])
print(lag.summary)
```

---

## 工具对比

三大空间统计工具的并排对比。

| 功能 | Python (PySAL) | R (spdep / spatialreg) | GeoDa (GUI) |
|---|---|---|---|
| **空间权重** | `libpysal.weights` | `spdep::nb2listw()` | 权重管理器 GUI |
| **全局 Moran's I** | `esda.Moran()` | `spdep::moran.test()` | Space > Univariate Moran's I |
| **LISA** | `esda.Moran_Local()` | `spdep::localmoran()` | Space > Univariate Local Moran's I |
| **Getis-Ord Gi\*** | `esda.G_Local()` | `spdep::localG()` | Space > Getis-Ord Statistics |
| **空间滞后模型** | `spreg.ML_Lag()` | `spatialreg::lagsarlm()` | Regression > Spatial Lag |
| **空间误差模型** | `spreg.ML_Error()` | `spatialreg::errorsarlm()` | Regression > Spatial Error |
| **GWR** | `mgwr.GWR()` | `GWmodel::gwr.basic()` | 未内置（使用 GWR4 软件） |
| **克里金** | `pykrige` / `gstools` | `gstat::krige()` | 未内置 |
| **点模式** | `pointpats` | `spatstat` | 有限 |
| **变异函数** | `gstools.Variogram()` | `gstat::variogram()` | 未内置 |
| **学习曲线** | 中等（需要 Python 技能） | 中等（需要 R 技能） | 低（基于 GUI） |
| **可复现性** | 高（脚本） | 高（脚本） | 低（手动步骤） |
| **可扩展性** | 好（Dask 集成） | 中等 | 有限（桌面端） |

### 性能说明

对于大数据集（10 万+ 要素）：
- **PySAL**：支持稀疏权重矩阵；KNN 权重扩展性好。计划中有 Dask 集成。
- **R spdep**：大权重矩阵消耗内存大；考虑使用 `spdep::nb2listw(style="W")` 配合稀疏表示。
- **GeoDa**：受限于可用 RAM；在现代机器上可处理约 5 万个多边形。
- **大数据替代方案**：使用 DuckDB Spatial 进行聚合，然后用 PySAL/R 对汇总数据进行统计建模。

### 建议

- **初学者或探索性工作：** 从 GeoDa 直观的 GUI 开始，然后过渡到 PySAL 或 R。
- **Python 工作流：** PySAL 与 GeoPandas 和 Scikit-learn 无缝集成。
- **R 工作流：** spdep/spatialreg 与 tidyverse 和 ggplot2 集成。
- **发表：** R 或 Python 用于可复现的脚本；GeoDa 用于快速探索。

---

[返回数据分析](README.md) · [返回主 README](../README.md)
