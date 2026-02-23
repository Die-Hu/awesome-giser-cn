# 写作模板

GIS 研究论文写作的实用模板和指南。本指南涵盖论文结构、方法论描述、研究区域模板、LaTeX 资源和参考文献管理工具，以优化你的写作流程。

> **快速推荐**
> - **Elsevier 期刊 (RSE, C&G):** elsarticle.cls ([Overleaf 模板](https://www.overleaf.com/latex/templates/elsevier-article/cdhrznpfvhnm))
> - **Taylor & Francis (IJGIS):** interact.cls
> - **IEEE (TGRS):** IEEEtran.cls ([Overleaf 模板](https://www.overleaf.com/latex/templates/ieee-conference-template/grfzhhkpxfmc))
> - **参考文献管理:** Zotero + Better BibTeX（免费、开源）
> - **协作写作:** Overleaf (LaTeX) 或 Google Docs（早期草稿）

---

## GIS 论文结构

### 实证/应用论文

| 章节 | 内容 | 典型篇幅 |
|------|------|---------|
| 摘要 | 问题、方法、关键发现、意义 | 150-300 词 |
| 引言 | 背景、研究空白、目标、贡献 | 1-2 页 |
| 相关工作/文献综述 | 相关先前研究、定位你的工作 | 1-2 页 |
| 研究区域 | 地理背景、为什么选择该区域 | 0.5-1 页 |
| 数据 | 数据来源、获取、预处理 | 0.5-1 页 |
| 方法论 | 方法、算法、工作流 | 2-4 页 |
| 结果 | 发现配合图表、表格、地图 | 2-3 页 |
| 讨论 | 解释、比较、局限性、启示 | 1-2 页 |
| 结论 | 总结、贡献、未来工作 | 0.5-1 页 |

### 方法/算法论文

| 章节 | 内容 |
|------|------|
| 摘要 | 问题、提出的方法、评估结果 |
| 引言 | 动机、现有方法的局限、贡献 |
| 相关工作 | 现有方法及其不足 |
| 提出的方法 | 算法描述、形式化表示、复杂度 |
| 实验设置 | 数据集、基准、评估指标 |
| 结果与分析 | 定量比较、消融研究 |
| 讨论 | 何时有效、何时无效、可扩展性 |
| 结论 | 总结、代码可用性、未来方向 |

### 综述/调查论文

| 章节 | 内容 |
|------|------|
| 摘要 | 范围、综述论文数量、关键发现 |
| 引言 | 为什么做这篇综述、范围和标准 |
| 综述方法论 | 搜索策略、纳入/排除标准 |
| 分类/分类体系 | 综述方法的分类 |
| 详细综述 | 按类别分析 |
| 讨论与趋势 | 开放挑战、新兴方向 |
| 结论 | 总结、建议 |

### 摘要结构示例（应用论文）

```
[1 句：背景和动机]
[1 句：研究空白或问题]
[1-2 句：本文做了什么/提出了什么]
[1-2 句：方法摘要]
[1-2 句：关键结果含数据]
[1 句：意义和启示]
```

---

## 方法论描述模板

### 空间分析方法论

```
空间分析使用 [软件/库]（版本 X.X）进行。
[要素类型]数据来自 [来源]，分辨率/比例尺为 [分辨率/比例尺]。
所有数据集重投影至 [CRS, 如 EPSG:4326 / UTM 第 XX 带]
以确保空间一致性。

[分析方法，如核密度估计/空间自相关/热点分析]
使用以下参数：
- [参数 1]: [值和理由]
- [参数 2]: [值和理由]

统计显著性使用 [方法] 在 [X%] 置信水平下评估。
```

### 遥感方法论

```
[传感器/卫星]影像采集时间为 [日期范围]，
来自 [数据源]。影像基于 [标准，如
云覆盖 < X%，特定季节] 选择。

预处理步骤包括：
1. [大气校正方法]
2. [几何校正/正射校正]
3. [云掩膜]

使用 [算法] 进行 [分类/分析方法]，
[训练数据描述]。精度评估使用
[方法，如混淆矩阵配合 X 个地面真实点]。

总体精度: [X%], Kappa 系数: [X.XX]。
```

### 机器学习方法论

```
使用 [框架]（版本 X.X）训练 [模型类型] 进行 [任务描述]。

输入特征包括：
- [特征集 1]: [描述和来源]
- [特征集 2]: [描述和来源]

数据集使用 [划分策略，如空间交叉验证
以避免空间自相关] 划分为训练集 ([X%])、
验证集 ([X%]) 和测试集 ([X%])。

超参数使用 [方法] 在以下搜索空间内调优：
- [参数 1]: [范围]
- [参数 2]: [范围]

模型性能使用 [指标: RMSE, F1, IoU 等] 评估。
```

### GIS Web 应用方法论

```
Web 地图应用使用 [框架，如
MapLibre GL JS / Leaflet] 作为前端，
[后端，如 PostGIS + FastAPI / GeoServer] 作为空间数据服务。

地理空间数据存储在 [数据库] 中，使用空间索引
(GiST) 以实现高效查询性能。矢量瓦片使用
[工具，如 Tippecanoe / Martin] 在缩放级别
[范围] 生成。

应用实现了 [关键功能，如空间查询、
地理处理、实时更新]，使用 [基础设施] 部署。
```

---

## 研究区域描述模板

```
研究区域位于 [地区/城市/国家]（约
[纬度]°N/S, [经度]°E/W），覆盖面积约 [X] 平方公里
（图 [N]）。

[自然地理描述：地形、海拔范围、气候、
土地覆盖类型等]

[人文地理描述：人口、城市化水平、
土地利用特征等]

选择该区域是因为 [理由：代表性、
数据可用性、政策相关性等]。
```


---

## 数据描述模板

```
| 数据集 | 来源 | 格式 | 分辨率/比例尺 | 时间段 | 获取方式 |
|--------|------|------|-------------|--------|---------|
| [名称] | [提供者] | [GeoTIFF/SHP/等] | [X m / 1:X] | [日期范围] | [URL/DOI] |
```

### 数据表示例

```
| 数据集 | 来源 | 格式 | 分辨率 | 时间段 | 获取方式 |
|--------|------|------|--------|--------|---------|
| Sentinel-2 L2A | Copernicus Hub | GeoTIFF | 10 m | 2023年6-8月 | https://scihub.copernicus.eu |
| SRTM DEM | USGS | GeoTIFF | 30 m | 2000 | https://earthexplorer.usgs.gov |
| OpenStreetMap 道路 | Geofabrik | Shapefile | 不适用 | 2024 提取 | https://download.geofabrik.de |
| 人口普查区 | US Census Bureau | Shapefile | 不适用 | 2020 | https://www.census.gov/geographies |
```

---

## GIS 期刊 LaTeX 模板

### 常用期刊模板

| 期刊 | 模板来源 | 格式 |
|------|---------|------|
| Elsevier 期刊 (RSE, C&G, JAG) | https://www.elsevier.com/researcher/author/policies-and-guidelines/latex-instructions | elsarticle.cls |
| Taylor & Francis (IJGIS, CaGIS) | https://www.tandf.co.uk/journals/authors/latex-templates/ | interact.cls |
| Springer (Geoinformatica) | https://www.springer.com/gp/livingreviews/latex-templates | svjour3.cls |
| ISPRS Archives | https://www.isprs.org/documents/orangebook/app5.aspx | isprs.cls |
| IEEE (TGRS, JSTARS) | https://template-selector.ieee.org/ | IEEEtran.cls |

### Overleaf 模板链接

- **Elsevier (elsarticle):** [Overleaf 模板](https://www.overleaf.com/latex/templates/elsevier-article/cdhrznpfvhnm)
- **Springer Nature:** [Overleaf 模板](https://www.overleaf.com/latex/templates/springer-nature-latex-template/gsvvftmrppwq)
- **IEEE:** [Overleaf 模板](https://www.overleaf.com/latex/templates/ieee-conference-template/grfzhhkpxfmc)
- **ISPRS Archives:** [Overleaf 模板](https://www.overleaf.com/latex/templates/isprs-annals-and-archives/tdbqjhgdswby)

### Elsevier GIS 论文骨架 (elsarticle.cls)

```latex
\documentclass[preprint,12pt]{elsarticle}
\usepackage{graphicx}
\usepackage{amsmath}
\usepackage{hyperref}
\usepackage{booktabs}  % 专业表格
\usepackage{siunitx}   % SI 单位

\journal{Computers \& Geosciences}

\begin{document}
\begin{frontmatter}
\title{A Spatial Analysis of Urban Heat Islands Using\\
Machine Learning and Sentinel-2 Imagery}

\author[inst1]{First Author\corref{cor1}}
\ead{first@university.edu}
\author[inst1]{Second Author}
\author[inst2]{Third Author}

\cortext[cor1]{Corresponding author}
\affiliation[inst1]{organization={Department of Geography, University Name},
  city={City}, country={Country}}
\affiliation[inst2]{organization={Institute of Remote Sensing},
  city={City}, country={Country}}

\begin{abstract}
% 150-300 词。结构：背景、空白、方法、结果、意义。
\end{abstract}

\begin{keyword}
GIS \sep remote sensing \sep urban heat island \sep machine learning \sep Sentinel-2
\end{keyword}
\end{frontmatter}

\section{Introduction}
\section{Study Area and Data}
\section{Methodology}
\section{Results}
\section{Discussion}
\section{Conclusions}

\section*{Data Availability}
The data and code used in this study are available at \url{https://doi.org/XX.XXXX/zenodo.XXXXXXX}.

\section*{CRediT Author Statement}
\textbf{First Author:} Conceptualization, Methodology, Software, Writing -- Original Draft.
\textbf{Second Author:} Data Curation, Validation, Writing -- Review \& Editing.

\bibliographystyle{elsarticle-harv}
\bibliography{references}
\end{document}
```

### IEEE GIS 论文骨架 (IEEEtran.cls)

```latex
\documentclass[journal]{IEEEtran}
\usepackage{graphicx}
\usepackage{amsmath}
\usepackage{booktabs}

\begin{document}
\title{Deep Learning for Building Extraction\\from High-Resolution Remote Sensing Images}
\author{First Author,~\IEEEmembership{Student Member,~IEEE,}
  and Second Author,~\IEEEmembership{Senior Member,~IEEE}
\thanks{Manuscript received Month DD, YYYY.}
\thanks{F. Author is with the Department of Geomatics, University, City (e-mail: first@uni.edu).}}

\maketitle

\begin{abstract}
% IEEE 150-250 词。
\end{abstract}

\begin{IEEEkeywords}
Building extraction, deep learning, remote sensing, semantic segmentation
\end{IEEEkeywords}

\section{Introduction}
\section{Related Work}
\section{Proposed Method}
\section{Experiments}
\subsection{Datasets}
\subsection{Evaluation Metrics}
\subsection{Results}
\section{Discussion}
\section{Conclusion}

\bibliographystyle{IEEEtran}
\bibliography{references}
\end{document}
```

---

## 图表格式指南

### 通用要求

- **分辨率**: 栅格图最低 300 DPI，矢量格式（PDF/SVG）更佳
- **宽度**: 单栏（~8.5 cm）或双栏（~17.5 cm）
- **字号**: 标签在打印尺寸下可读（最小 8-10 pt）
- **颜色**: 如果期刊黑白打印，确保灰度可读
- **文件格式**: PDF, EPS, 或高分辨率 PNG/TIFF

### 地图图表检查清单

- [ ] 标题或说明清楚描述地图内容
- [ ] 图例解释所有符号系统
- [ ] 比例尺标有适当单位
- [ ] 指北针（如果方向不明显）
- [ ] 标注坐标参考系
- [ ] 数据来源署名
- [ ] 附图/概览图显示研究区域位置

### 表格格式

- 仅使用水平线（大多数期刊不使用竖线）
- 数字列对齐小数点
- 在列标题中标注单位，而非单元格中
- 加粗或高亮关键结果
- 从正文中引用表格


---

## 参考文献管理

### 推荐工具

| 工具 | 费用 | 最佳特性 | 集成 |
|------|------|---------|------|
| Zotero | 免费 | 浏览器连接器，群组库 | Word, LibreOffice, Google Docs, LaTeX (Better BibTeX) |
| Mendeley | 免费 | PDF 标注，社交功能 | Word, LaTeX |
| Paperpile | $2.99/月（学术版） | Google Docs 集成 | Google Docs, Word, LaTeX |
| EndNote | $249.95（机构版） | 期刊样式库 | Word |
| JabRef | 免费 | BibTeX 原生，开源 | LaTeX |

### Zotero + Better BibTeX 工作流

1. 安装 Zotero 和 Better BibTeX 插件
2. 配置自动导出 `.bib` 文件到 LaTeX 项目目录
3. 使用 Zotero 浏览器连接器直接从期刊网站保存论文
4. 用集合按论文章节组织
5. 在 LaTeX 中使用 `\cite{citekey}` 配合自动生成的键

### GIS 参考文献集合

- 为实验室/研究组创建共享 Zotero 群组
- 按方法论标记参考文献（如 "spatial-autocorrelation", "deep-learning-RS"）
- 使用 Zotero 的"相关"选项卡链接比较方法的论文

### 推荐的 Zotero 集合结构

```
我的 GIS 研究/
  +-- 背景与理论/
  +-- 研究区域背景/
  +-- 方法论/
  |     +-- 空间分析方法/
  |     +-- 机器学习/
  |     +-- 遥感/
  +-- 数据来源/
  +-- 比较与基准/
  +-- 结果讨论/
  +-- 软件与工具/
```
