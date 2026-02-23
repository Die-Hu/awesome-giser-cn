# GIS 机器学习

> 将机器学习应用于地理空间问题的实用指南，从传统监督分类到基于 Transformer 的深度学习。涵盖框架、预训练模型、空间特征工程和集成模式。

> **快速推荐**
> - **遥感深度学习入门：** TorchGeo（PyTorch 数据集 + 模型）
> - **零样本分割：** samgeo（SAM 地理空间版）
> - **对地观测基础模型：** Prithvi (IBM/NASA) 或 Clay Foundation Model
> - **传统 ML 基线：** scikit-learn + XGBoost + 空间交叉验证
> - **LLM + 空间推理：** Claude / GPT-4 用于空间分析代码生成

---

## 目录

- [监督分类](#监督分类)
- [遥感深度学习](#遥感深度学习)
- [空间特征工程](#空间特征工程)
- [GIS 自动机器学习](#gis-自动机器学习)
- [预训练模型与数据集](#预训练模型与数据集)
- [对地观测基础模型](#对地观测基础模型)
- [LLM 地理人工智能](#llm-地理人工智能)
- [框架对比](#框架对比)

---

## 监督分类

用于土地覆盖分类、目标检测和空间预测的传统机器学习方法。

### 常用算法

| 算法 | 优势 | 劣势 | 最适合 |
|---|---|---|---|
| **随机森林** | 稳健、抗噪声、可输出特征重要性 | 特征高度相关时可能过拟合 | 土地覆盖分类、通用场景 |
| **梯度提升 (XGBoost / LightGBM)** | 高精度、处理不平衡数据 | 训练较慢、超参数较多 | 表格空间预测、竞赛获胜方案 |
| **支持向量机 (SVM)** | 高维空间有效、小样本表现好 | 大数据集慢、对参数敏感 | 小训练集、高光谱数据 |
| **k 近邻 (KNN)** | 简单、无训练阶段 | 预测慢、对无关特征敏感 | 快速基线、小数据集 |
| **逻辑回归** | 可解释、快速、概率输出 | 假设线性决策边界 | 二分类、可解释模型 |

### 空间分类工作流

1. **定义类别** — 创建清晰、穷尽、互斥的分类体系
2. **收集训练数据** — 实地调查、影像判读、已有地图
3. **提取特征** — 光谱波段、指数、纹理、DEM 衍生物、距离特征
4. **数据分割** — 空间分层分割（非随机！）以避免空间自相关泄漏
5. **训练模型** — 使用交叉验证（推荐空间 CV）
6. **调参** — 网格搜索或贝叶斯优化
7. **预测** — 将模型应用到全范围
8. **验证** — 混淆矩阵、总体精度、Kappa、逐类指标
9. **后处理** — 众数滤波、最小制图单元、手动修正

### 重要提示：空间交叉验证

标准 k 折交叉验证会因邻近样本的相关性而给出过于乐观的精度估计。请使用空间 CV：

| 方法 | 工作原理 | 库 |
|---|---|---|
| 空间块 CV | 将研究区域分成空间块，整块留出 | `scikit-learn` + 自定义、`mlr3` (R) |
| 缓冲留一法 | 排除测试点缓冲距离内的点 | 自定义实现 |
| 留位置法 | 留出整个空间聚类 | scikit-learn 的 `GroupKFold` |

### 空间块交叉验证示例

```python
from sklearn.model_selection import GroupKFold
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import accuracy_score
import numpy as np

# 将每个样本分配到空间块（例如网格单元 ID）
# block_ids 可通过将坐标除以网格大小计算
block_ids = (X[:, 0] // grid_size).astype(int) * 1000 + \
            (X[:, 1] // grid_size).astype(int)

gkf = GroupKFold(n_splits=5)
scores = []
for train_idx, test_idx in gkf.split(X, y, groups=block_ids):
    clf = RandomForestClassifier(n_estimators=100, random_state=42)
    clf.fit(X[train_idx], y[train_idx])
    scores.append(accuracy_score(y[test_idx], clf.predict(X[test_idx])))

print(f"空间 CV 精度: {np.mean(scores):.3f} +/- {np.std(scores):.3f}")
```

---

## 遥感深度学习

深度学习已经变革了遥感分析，实现了像素级分割、目标检测和超分辨率。

### 架构

| 架构 | 任务 | 输入 | 核心特点 |
|---|---|---|---|
| **U-Net** | 语义分割 | 影像块 | 带跳跃连接的编码器-解码器；遥感标准 |
| **DeepLab v3+** | 语义分割 | 影像块 | 空洞卷积、多尺度上下文 |
| **Mask R-CNN** | 实例分割 | 完整影像 | 检测和分割单个对象 |
| **YOLO (v8+)** | 目标检测 | 完整影像 | 实时检测、边界框 |
| **Vision Transformer (ViT)** | 分类 / 分割 | 影像块 | 自注意力、捕获全局上下文 |
| **Swin Transformer** | 分割 / 检测 | 影像块 | 移动窗口、层级特征 |
| **SatMAE / Prithvi** | 基础模型（预训练） | 多光谱块 | 卫星数据自监督预训练 |
| **SAM / SAM 2** | 零样本分割 | 任意影像 | 基于提示的分割，可通过 samgeo 微调用于遥感 |

### 遥感训练注意事项

- **块大小：** 通常为 256x256 或 512x512 像素。更大的块捕获更多上下文但需要更多 GPU 内存。
- **数据增强：** 随机翻转、旋转、亮度/对比度调整。注意几何增强可能破坏地理方位。
- **类别不平衡：** 遥感中常见（例如 90% 非建筑、10% 建筑）。使用加权损失、焦点损失或过采样。
- **多光谱输入：** 标准预训练骨干网络期望 3 通道 RGB。为更多波段适配输入卷积或使用遥感专用预训练模型。
- **迁移学习：** 从 ImageNet 权重（RGB）或遥感专用权重（SatlasPretrain、SSL4EO）开始以加速收敛。

### SAM 地理空间版 (samgeo)

[samgeo](https://samgeo.gishub.org/) 包将 Meta 的 Segment Anything Model 适配到地理空间应用：

```python
from samgeo import SamGeo

sam = SamGeo(model_type="vit_h", checkpoint="sam_vit_h_4b8939.pth")

# 对卫星影像自动生成掩模
sam.generate("satellite.tif", output="masks.tif")

# 交互式：通过点或边界框提示
sam.predict("satellite.tif", point_coords=[[lon, lat]],
            point_labels=[1], output="building.tif")
```

### 选择架构

- **像素级分类（土地覆盖）：** U-Net 或 DeepLab v3+
- **目标检测（建筑物、车辆）：** YOLO v8+ 或 Mask R-CNN
- **交互式标注 / 零样本：** 通过 samgeo 使用 SAM
- **多任务预训练骨干：** Prithvi、SatlasPretrain 或 Clay
- **全局上下文 / 大块：** Vision Transformer 或 Swin Transformer

---

## 空间特征工程

特征工程对传统 ML 和作为深度学习辅助输入都至关重要。空间特征捕获非空间模型遗漏的地理上下文。

### 特征类别

| 类别 | 示例 | 计算方法 |
|---|---|---|
| **光谱指数** | NDVI、NDWI、NDBI、EVI、SAVI | 波段运算（Rasterio、GEE） |
| **纹理特征** | GLCM（对比度、熵、均匀性、相关性） | `scikit-image`、`rasterstats`、Orfeo ToolBox |
| **地形特征** | 坡度、坡向、曲率、TPI、TRI、TWI | DEM 衍生物（GDAL、`richdem`、`WhiteboxTools`） |
| **距离特征** | 到道路、水体、城市边缘的距离 | 欧氏距离栅格（`scipy.ndimage`、GDAL） |
| **上下文特征** | 邻域统计（NxN 窗口的均值、标准差） | 焦点统计（Rasterio、`scipy.ndimage`） |
| **时间特征** | 物候指标（返青日期、最大 NDVI、振幅） | 时间序列分析（xarray、TIMESAT） |
| **对象特征** | 形状（面积、周长、紧凑度）、逐对象分区统计 | OBIA 分割 + `rasterstats` |
| **网络特征** | 到最近节点的距离、网络中心性 | `osmnx`、`networkx` |
| **空间滞后** | 邻域要素值（加权平均） | 空间权重（`PySAL`、`spdep`） |

### 提示

- **避免数据泄漏：** 不要使用测试集区域的信息计算空间特征。
- **共线性：** 光谱指数通常与其源波段相关。使用特征重要性或 VIF 进行选择。
- **尺度很重要：** 3x3 纹理窗口与 21x21 窗口捕获不同信息。测试多个尺度。
- **特征选择：** 使用随机森林特征重要性、置换重要性或递归特征消除。

### 示例：计算 NDVI 和纹理特征

```python
import rasterio
import numpy as np
from skimage.feature import graycomatrix, graycoprops

# 从 Sentinel-2 计算 NDVI（波段 4 = 红色，波段 8 = 近红外）
with rasterio.open("sentinel2.tif") as src:
    red = src.read(4).astype(float)
    nir = src.read(8).astype(float)
    ndvi = (nir - red) / (nir + red + 1e-10)

# GLCM 纹理特征
gray = ((ndvi - ndvi.min()) / (ndvi.max() - ndvi.min()) * 255).astype(np.uint8)
glcm = graycomatrix(gray, distances=[1], angles=[0], levels=256, symmetric=True)
contrast = graycoprops(glcm, 'contrast')[0, 0]
homogeneity = graycoprops(glcm, 'homogeneity')[0, 0]
```

---

## GIS 自动机器学习

AutoML 工具可以自动化超参数调优、特征选择和模型选择，节省重复实验时间。

| 工具 | 类型 | GIS 集成 | 说明 |
|---|---|---|---|
| [AutoGluon](https://auto.gluon.ai/) | 表格 + 影像 AutoML | 与提取的空间特征结合使用 | 表格数据强，基于集成 |
| [FLAML](https://microsoft.github.io/FLAML/) | 轻量 AutoML | 与 scikit-learn 空间管线结合使用 | 快速、低资源消耗 |
| [Optuna](https://optuna.org/) | 超参数优化 | 封装任意 GIS ML 管线 | 贝叶斯优化、剪枝 |
| [H2O AutoML](https://docs.h2o.ai/h2o/latest-stable/h2o-docs/automl.html) | 全功能 AutoML 平台 | 导出模型用于空间预测 | 排行榜方式 |
| [Auto-sklearn](https://automl.github.io/auto-sklearn/) | 基于 Sklearn 的 AutoML | 直接替换 sklearn | 元学习热启动 |

### GIS 注意事项

- 在 AutoML 管线中始终使用**空间交叉验证**；默认的随机 CV 会高估精度。
- 确保**空间特征**包含在输入中；AutoML 无法仅从坐标中发明空间上下文。
- **可解释性：** 使用 SHAP 或 LIME 理解哪些特征在空间上驱动预测。
- **大规模预测：** AutoML 可能产生推理较慢的集成模型；对于大面积预测考虑模型蒸馏。

### 示例：Optuna + 空间 CV 管线

```python
import optuna
from sklearn.ensemble import GradientBoostingClassifier
from sklearn.model_selection import GroupKFold, cross_val_score

def objective(trial):
    params = {
        'n_estimators': trial.suggest_int('n_estimators', 50, 500),
        'max_depth': trial.suggest_int('max_depth', 3, 10),
        'learning_rate': trial.suggest_float('learning_rate', 0.01, 0.3, log=True),
        'subsample': trial.suggest_float('subsample', 0.5, 1.0),
    }
    clf = GradientBoostingClassifier(**params, random_state=42)
    gkf = GroupKFold(n_splits=5)
    scores = cross_val_score(clf, X, y, cv=gkf, groups=block_ids, scoring='f1_macro')
    return scores.mean()

study = optuna.create_study(direction='maximize')
study.optimize(objective, n_trials=50)
print(f"最佳参数: {study.best_params}")
```

---

## 预训练模型与数据集

预训练模型和基准数据集可以加速开发并提供强基线。

### 预训练模型

| 模型 | 任务 | 数据 | 获取方式 |
|---|---|---|---|
| [TorchGeo 模型](https://torchgeo.readthedocs.io/) | 分类、分割 | 多传感器 | PyTorch，pip 安装 |
| [Prithvi (IBM/NASA)](https://huggingface.co/ibm-nasa-geospatial) | 对地观测基础模型 | HLS (Landsat + Sentinel-2) | Hugging Face |
| [SatlasPretrain](https://github.com/allenai/satlas) | 多任务遥感骨干 | Sentinel-2、NAIP | GitHub |
| [SSL4EO](https://github.com/zhu-xlab/SSL4EO-S12) | 自监督遥感骨干 | Sentinel-1/2 | GitHub |
| [Segment Anything (SAM)](https://segment-anything.com/) | 零样本分割 | 通用影像 | Meta、Hugging Face |
| [Clay Foundation](https://clay.earth/) | 对地观测基础模型 | 多传感器 | 开源 |
| [Raster Vision](https://docs.rastervision.io/) | 遥感 ML 管线 | 可配置 | pip 安装 |

### 基准性能（近似值）

| 模型 | 数据集 | 任务 | 指标 | 分数 |
|---|---|---|---|---|
| Prithvi-100M | HLS Burn Scars | 分割 | mIoU | 0.65 |
| SatlasPretrain (Swin-B) | BigEarthNet | 多标签 | mAP | 0.87 |
| TorchGeo (ResNet-50) | EuroSAT | 分类 | 精度 | 0.98 |
| U-Net (ImageNet 初始化) | SpaceNet 2 | 建筑物提取 | F1 | 0.82 |
| SAM (ViT-H, 零样本) | 通用遥感 | 分割 | mIoU | 0.55-0.70 |
| Clay v1 | 多任务对地观测 | 多种 | 有竞争力 | 见论文 |

分数为近似值，取决于微调和评估设置。

---

## 对地观测基础模型

基础模型是大规模预训练模型，可以用最少的标注数据微调用于多种下游任务。

| 模型 | 组织 | 预训练数据 | 架构 | 获取方式 |
|---|---|---|---|---|
| [Prithvi](https://huggingface.co/ibm-nasa-geospatial) | IBM + NASA | HLS (Harmonized Landsat-Sentinel) | 基于 ViT 的 MAE | Hugging Face，开放权重 |
| [Clay](https://clay.earth/) | Clay Foundation | 多传感器 EO (S1、S2、Landsat、NAIP、DEM) | ViT 编码器 | 开源 (GitHub) |
| [SatlasPretrain](https://github.com/allenai/satlas) | Allen AI | Sentinel-2、NAIP | Swin Transformer | GitHub，开放 |
| [SSL4EO](https://github.com/zhu-xlab/SSL4EO-S12) | 慕尼黑工大 | Sentinel-1/2 | ResNet/ViT | GitHub，开放 |
| [GFM (通用基础模型)](https://github.com/mmendiet/GFM) | 多方 | 多种遥感源 | ViT | GitHub |

### 使用 Prithvi 进行微调

```python
from transformers import AutoModel
import torch

model = AutoModel.from_pretrained("ibm-nasa-geospatial/Prithvi-100M")
# 添加任务特定头（例如分割解码器）
# 在你的标注数据集上微调
```

### 使用 Clay Foundation Model

```python
# Clay 使用在多传感器数据上预训练的 ViT 编码器
# 微调用于：分类、分割、变化检测、相似性搜索
# 参见：https://clay.earth/docs 获取 API 和微调指南
```

---

## LLM 地理人工智能

大语言模型（Claude、GPT-4 等）正越来越多地用于空间推理和 GIS 代码生成。

### 使用场景

| 使用场景 | 描述 | 示例 |
|---|---|---|
| **代码生成** | 从自然语言生成 Python/R 空间分析脚本 | "写一个 GeoPandas 脚本查找河流 500 米内的所有建筑物" |
| **空间推理** | 回答关于地理关系的问题 | "哪些社区到新医院最方便？" |
| **数据解释** | 解释分析结果中的空间模式 | "解释这个 Moran's I 散点图" |
| **方法设计** | 建议合适的分析方法 | "5 个标准的土地适宜性分析应该用什么方法？" |
| **文献综合** | 总结论文中的空间分析方法 | "比较 GWR 和 MGWR 在房价分析中的应用" |

### GIS + LLM 最佳实践

- 在提示中**明确 CRS、单位和坐标系统**
- **提供数据结构**（列名、几何类型）用于代码生成
- **验证生成的代码**——LLM 可能产生看似合理但不正确的空间逻辑
- **用于原型设计**，然后用领域专业知识验证
- **结合工具使用**——LLM 可以调用空间分析 API 获得有依据的回答

### 基准数据集

| 数据集 | 任务 | 覆盖范围 | 大小 | 获取方式 |
|---|---|---|---|---|
| [EuroSAT](https://github.com/phelber/EuroSAT) | 场景分类（10 类） | 欧洲 | 27,000 块 | GitHub |
| [BigEarthNet](https://bigearth.net/) | 多标签分类 | 欧洲 | 590,326 块 | 下载 |
| [SpaceNet](https://spacenet.ai/) | 建筑物/道路提取 | 全球城市 | 因挑战而异 | AWS |
| [LandCover.ai](https://landcover.ai/) | 分割（4 类） | 波兰 | 41 幅影像 | 下载 |
| [xView](http://xviewdataset.org/) | 目标检测（60 类） | 全球 | 100 万目标 | 下载 |
| [So2Sat LCZ42](https://mediatum.ub.tum.de/1454690) | 局地气候带分类 | 全球城市 | 400,000+ 块 | 下载 |
| [DOTA](https://captain-whu.github.io/DOTA/) | 旋转目标检测 | 航空影像 | 188,282 目标 | 下载 |
| [fMoW (Functional Map of the World)](https://github.com/fMoW/dataset) | 时序分类（63 类） | 全球 | 100 万+ 影像 | 下载 |
| [SEN12MS](https://mediatum.ub.tum.de/1474000) | 多模态（SAR + 光学） | 全球 | 180,662 块 | 下载 |

### 数据集详情

| 数据集 | 大小 (GB) | 分辨率 | 传感器 |
|---|---|---|---|
| EuroSAT | 2.0 | 10m | Sentinel-2 |
| BigEarthNet | 66 | 10/20/60m | Sentinel-2 |
| SpaceNet | 每个挑战 5-50 | 0.3-0.5m | WorldView、GeoEye |
| LandCover.ai | 2.2 | 0.25-0.5m | 航空 |
| xView | 20 | 0.3m | WorldView-3 |
| So2Sat LCZ42 | 48 | 10m (S2)、10m (S1) | Sentinel-1/2 |
| DOTA | 20 | 多种 (0.1-1m) | 航空 / 卫星 |
| fMoW | 35 | 0.3-1m | 多种 VHR |
| SEN12MS | 100 | 10m | Sentinel-1/2 |

---

## 框架对比

| 框架 | 类型 | GIS 集成 | GPU 支持 | 最适合 |
|---|---|---|---|---|
| [TorchGeo](https://torchgeo.readthedocs.io/) | 遥感 PyTorch 数据集 + 模型 | 原生（读取 GeoTIFF、处理 CRS） | 是 | 端到端遥感深度学习 |
| [Raster Vision](https://docs.rastervision.io/) | ML 管线框架 | 原生（栅格 + 矢量 I/O） | 是 | 可配置的遥感 ML 管线 |
| [Segment Anything (SAM)](https://segment-anything.com/) | 零样本分割 | 通过 GeoJSON 提示 | 是 | 交互式分割、微调 |
| [scikit-learn](https://scikit-learn.org/) | 传统 ML | 通过 GeoPandas 特征 | 仅 CPU | 表格空间特征、基线 |
| [XGBoost](https://xgboost.readthedocs.io/) | 梯度提升 | 通过表格特征 | 可选 GPU | 高精度表格预测 |
| [TensorFlow / Keras](https://www.tensorflow.org/) | 深度学习 | 通过 tf.data 管线 | 是 | 偏好 TF 生态系统时 |
| [PyTorch](https://pytorch.org/) | 深度学习 | 通过 TorchGeo 或自定义 | 是 | 研究、灵活性 |
| [ONNX Runtime](https://onnxruntime.ai/) | 模型推理 | 从任意框架导出 | 是 | 快速推理、边缘部署 |

### 选择框架

- **遥感 ML 新手：** 从 TorchGeo 开始（预构建的数据集、数据加载器和模型）。
- **表格特征的传统 ML：** scikit-learn + XGBoost。
- **生产管线：** Raster Vision（配置驱动、可复现）。
- **交互式标注：** 使用 GIS 提示的 SAM。
- **边缘/嵌入式部署：** 导出为 ONNX，使用 ONNX Runtime 运行。

### TorchGeo 最新功能

TorchGeo (v0.6+) 包含：
- **预训练权重**：基于遥感数据的 ResNet、Swin 和 ViT
- **内置数据集**：自动下载（EuroSAT、BigEarthNet、SpaceNet 等）
- **地理感知数据加载**：处理 CRS、分辨率和空间索引
- **集成** PyTorch Lightning 训练循环
- **非地理数据集**：用于场景分类基准

```python
import torchgeo.datasets as datasets
from torchgeo.trainers import ClassificationTask

dataset = datasets.EuroSAT(root="data/", download=True)
task = ClassificationTask(model="resnet50", weights="sentinel2", num_classes=10)
```

---

[返回数据分析](README.md) · [返回主 README](../README.md)
