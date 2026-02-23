# 研究工具

GIS 研究工作流各阶段的精选工具集——从发现相关论文到分享可重复的结果。本指南涵盖文献检索、参考文献管理、协作平台、数据共享和可重复性工具。

> **快速推荐**
> - **AI 文献检索:** Elicit 或 Consensus（从论文中回答问题）
> - **论文发现图谱:** Connected Papers 或 Research Rabbit（可视化探索）
> - **引文搜索 + API:** Semantic Scholar（免费 API，TLDR 摘要）
> - **参考文献管理:** Zotero + Better BibTeX（免费，LaTeX 原生）
> - **带 DOI 的数据存档:** Zenodo（免费，GitHub 集成）

---

## 文献发现

高效查找相关论文是优秀研究的基础。这些工具帮助你发现、追踪和探索 GIS 文献。

| 工具 | 网址 | 用途 | 费用 |
|------|------|------|------|
| Google Scholar | https://scholar.google.com | 广泛学术搜索，引文追踪 | 免费 |
| Semantic Scholar | https://www.semanticscholar.org | AI 搜索，引文上下文，TLDR | 免费 |
| Connected Papers | https://www.connectedpapers.com | 相关论文的可视化图谱 | 免费（有限） |
| Lens.org | https://www.lens.org | 学术搜索，专利搜索，开放元数据 | 免费 |
| Web of Science | https://www.webofscience.com | 引文索引，期刊影响因子 | 机构订阅 |
| Scopus | https://www.scopus.com | 引文数据库，作者档案 | 机构订阅 |
| Dimensions | https://www.dimensions.ai | 基金+论文+专利关联 | 免费（有限） |
| ResearchRabbit | https://www.researchrabbit.ai | AI 辅助论文发现，提醒 | 免费 |
| [Elicit](https://elicit.com) | https://elicit.com | AI 研究助手，从论文中提取观点 | 免费（有限） |
| [Consensus](https://consensus.app) | https://consensus.app | AI 从学术论文中回答问题 | 免费（有限） |
| [Semantic Scholar API](https://api.semanticscholar.org/) | https://api.semanticscholar.org | 编程访问 2 亿+论文 | 免费 |

### AI 研究工具

- **Elicit**: 提出研究问题，获得从论文中综合的答案和引用。适用于文献综述："城市热岛检测使用了哪些方法？"
- **Consensus**: 类似 Elicit，但聚焦于寻找科学共识。适用于："NDVI 与地表温度是否相关？"
- **Semantic Scholar API**: 构建自定义文献分析管线。按关键词、作者、会议、引用次数查询。

```python
# Semantic Scholar API 示例
import requests
resp = requests.get("https://api.semanticscholar.org/graph/v1/paper/search",
    params={"query": "GIS spatial autocorrelation urban", "limit": 10,
            "fields": "title,year,citationCount,tldr"})
papers = resp.json()["data"]
```

### GIS 研究者的 Zotero 插件

| 插件 | 用途 | 安装方式 |
|---|---|---|
| [Better BibTeX](https://retorque.re/zotero-better-bibtex/) | 自动生成引用键，导出 .bib | Zotero 插件 |
| [Zotero PDF Translate](https://github.com/windingwind/zotero-pdf-translate) | 应用内翻译论文（适用于非英文论文） | Zotero 插件 |
| [ZotFile](http://zotfile.com/) | 自动重命名和组织 PDF 文件 | Zotero 插件 |
| [Zotero Connector](https://www.zotero.org/download/connectors) | 一键从浏览器保存论文 | 浏览器扩展 |
| [Zotero GPT](https://github.com/MuiseDestiny/zotero-gpt) | Zotero 内 AI 论文分析 | Zotero 插件 |

### GIS 文献检索技巧

- 将地理术语与方法术语结合（如 "spatial autocorrelation" + "urban heat island"）
- 使用 Semantic Scholar 的 "TLDR" 功能快速扫描相关性
- 为关键研究主题设置 Google Scholar 提醒
- 使用 Connected Papers 找到某子领域的开创性论文和最新发展

### 搜索策略示例

| 研究主题 | 搜索词 | 推荐期刊 |
|---|---|---|
| 城市热岛 | "urban heat island" AND ("land surface temperature" OR LST) AND (GIS OR remote sensing) | RSE, Sustainable Cities |
| 土地利用变化 | "land use change" AND ("change detection" OR "post-classification") AND Sentinel-2 | ISPRS, RSE, JAG |
| 空间可达性 | "spatial accessibility" AND ("two-step floating catchment" OR isochrone) AND health | IJGIS, Health & Place |
| 深度学习+遥感 | "deep learning" AND ("semantic segmentation" OR "object detection") AND "remote sensing" | TGRS, ISPRS, RSE |

---

## 参考文献管理

高效组织、标注和引用参考文献。

| 工具 | 费用 | 最佳特性 | LaTeX 支持 | 浏览器扩展 |
|------|------|---------|-----------|-----------|
| Zotero | 免费 | 群组库，Better BibTeX，开源 | 优秀（通过 Better BibTeX） | 是 |
| Mendeley | 免费 | PDF 标注，社交发现 | 良好 | 是 |
| Paperpile | $2.99/月（学术版） | Google Docs 原生集成 | 良好 | 是 |
| EndNote | $249.95（机构版） | 最大的期刊样式库 | 良好 | 是 |
| JabRef | 免费 | BibTeX 原生，开源 | 原生 | 否 |

### 推荐设置: Zotero + Better BibTeX

1. 安装 Zotero (https://www.zotero.org)
2. 安装 Better BibTeX 插件 (https://retorque.re/zotero-better-bibtex/)
3. 安装浏览器 Zotero Connector
4. 配置引用键格式（如 `auth.lower + year`）
5. 设置自动导出 `.bib` 文件到项目目录
6. 按项目或论文章节组织集合

### 构建 GIS 参考文献库

- 创建集合：方法、研究区域背景、数据来源、比较论文
- 按方法论标记论文：`remote-sensing`、`machine-learning`、`spatial-statistics` 等
- 使用 Zotero 的"相关"功能链接比较类似方法的论文
- 与实验室或合著者共享群组库


---

## 协作

合著论文、管理项目和共享工作的工具。

| 工具 | 用途 | 费用 | 最佳适用 |
|------|------|------|---------|
| Overleaf | 协作 LaTeX 编辑 | 免费（有限），$15/月（标准版） | LaTeX 论文，实时协作 |
| GitHub | 版本控制，问题追踪 | 免费 | 代码+论文（LaTeX），开放科学 |
| OSF（开放科学框架） | 项目管理，预注册 | 免费 | 全项目生命周期，预印本 |
| Google Docs | 实时协作写作 | 免费 | 早期草稿，非 LaTeX 工作流 |
| HackMD / CodiMD | 协作 Markdown 编辑 | 免费 / 自托管 | 会议笔记，快速草稿 |
| Notion | 项目 Wiki，任务追踪 | 免费（个人版） | 实验室管理，项目规划 |

### GitHub 用于学术论文

使用 Git 进行论文写作提供版本控制、协作工具和可重复性：

```
my-paper/
  ├── paper/
  │   ├── main.tex
  │   ├── figures/
  │   └── references.bib
  ├── code/
  │   ├── analysis.py
  │   └── figures.py
  ├── data/
  │   └── README.md  (数据获取说明)
  ├── environment.yml
  └── README.md
```

### GitHub Actions LaTeX 编译

```yaml
name: Build LaTeX Paper
on: [push]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Compile LaTeX
        uses: xu-cheng/latex-action@v3
        with:
          root_file: paper/main.tex
      - name: Upload PDF
        uses: actions/upload-artifact@v4
        with:
          name: paper
          path: paper/main.pdf
```

---

## 数据共享

使你的研究数据可获取越来越被期刊和资助机构要求。

| 平台 | 用途 | 费用 | DOI | 存储限制 |
|------|------|------|-----|---------|
| Zenodo | 通用研究数据，链接 GitHub | 免费 | 是 | 每个数据集 50 GB |
| Figshare | 图表、数据集、媒体 | 免费（5 GB 私有） | 是 | 每个文件 20 GB（公开） |
| Dryad | 生物多样性和生态数据 | 每次提交 $150 | 是 | 无限制（合理范围） |
| Pangaea | 地球和环境科学 | 免费 | 是 | 无严格限制 |
| HydroShare | 水文数据和模型 | 免费 | 是 | 无严格限制 |
| OpenTopography | LiDAR 点云数据 | 免费 | 是 | 专用 |

### 数据共享最佳实践

- 使用标准格式：GeoPackage, GeoJSON, GeoTIFF, GeoParquet
- 包含元数据（CRS, 属性描述, 来源）
- 提供 README 说明数据结构和获取方式
- 选择宽松许可（推荐 CC BY 4.0）
- 在论文的数据可用性声明中链接数据 DOI

### 数据共享检查清单

- [ ] 数据采用标准开放格式（GeoPackage, GeoJSON, GeoTIFF, GeoParquet）
- [ ] 包含元数据（CRS, 属性描述, 单位, 来源）
- [ ] README.md 描述结构和使用方法
- [ ] 指定许可（推荐 CC BY 4.0）
- [ ] 分配 DOI（Zenodo, Figshare）
- [ ] 从论文的数据可用性声明中链接

---

## 可重复性

确保他人能重复你的结果是良好科学的基石。这些工具帮助你创建可重复的计算环境。

| 工具 | 用途 | 复杂度 | 最佳适用 |
|------|------|-------|---------|
| Binder (mybinder.org) | 在云端运行 Jupyter notebook | 低 | 演示，简单分析 |
| Docker | 容器化可重复环境 | 中等 | 复杂多工具工作流 |
| conda / mamba | Python/R 环境管理 | 低 | Python/R GIS 分析 |
| renv (R) | R 包环境管理 | 低 | 基于 R 的分析 |
| Poetry (Python) | Python 依赖管理 | 低 | Python 项目 |
| CyberGIS-Jupyter | 云端 GIS Jupyter 环境 | 低 | 大规模空间分析 |
| Whole Tale | 可重复研究包 | 低 | 完整论文+代码+数据包 |

### 可重复 GIS 分析工作流

1. **环境**: 在 `environment.yml`（conda）或 `Dockerfile` 中定义依赖
2. **数据**: 在 Zenodo/Figshare 上托管数据并获取 DOI，或提供下载脚本
3. **代码**: 使用 Git 版本控制，逻辑组织脚本
4. **工作流**: 使用 Makefile、Snakemake 或 Jupyter notebook 定义执行顺序
5. **测试**: 验证完整管线能在干净环境中从头运行
6. **分享**: 在 GitHub/GitLab 上发布代码，从论文中链接，添加 Binder 徽章

### GIS 研究 `environment.yml` 示例

```yaml
name: gis-research
channels:
  - conda-forge
dependencies:
  - python=3.11
  - geopandas
  - rasterio
  - shapely
  - pyproj
  - matplotlib
  - scikit-learn
  - jupyter
  - contextily
```

### GIS 研究 Dockerfile

```dockerfile
FROM quay.io/jupyter/scipy-notebook:latest
RUN pip install geopandas rasterio shapely pyproj \
    folium contextily pysal scikit-learn xarray rioxarray
```

### Binder 配置

在 GitHub 仓库中添加 `binder/environment.yml`，然后访问 `https://mybinder.org/v2/gh/username/repo/main` 启动。

---

## 工具比较总结

| 工具 | 用途 | 费用 | 集成 | 最佳适用 |
|------|------|------|------|---------|
| Google Scholar | 文献搜索 | 免费 | 提醒，库 | 广泛发现 |
| Semantic Scholar | AI 搜索 | 免费 | API，提醒 | 聚焦发现 |
| Connected Papers | 可视化论文图谱 | 免费（有限） | 导出 | 探索子领域 |
| Zotero | 参考文献管理 | 免费 | LaTeX, Word, Docs | 大多数研究者 |
| Overleaf | LaTeX 协作 | 免费/付费 | Git, Zotero | 合著论文 |
| GitHub | 代码+论文版本控制 | 免费 | CI/CD, Zenodo | 开放科学 |
| Zenodo | 数据/代码存档 | 免费 | GitHub, DOI | 数据共享 |
| Docker | 可重复环境 | 免费 | CI/CD, Binder | 复杂工作流 |
| Binder | 云端 notebook | 免费 | GitHub, Zenodo | 快速演示 |
| CyberGIS | 云端 GIS 计算 | 免费 | JupyterHub | 大规模分析 |

### 集成研究工作流

```
发现论文（Semantic Scholar, Elicit）
    |
    v
保存到 Zotero（浏览器连接器）
    |
    v
阅读和标注 PDF（Zotero 内置阅读器）
    |
    v
撰写论文（Overleaf 或 VS Code + LaTeX）
    |
    v
引用参考文献（Better BibTeX 自动导出 .bib）
    |
    v
分享代码（GitHub）+ 存档数据（Zenodo）
    |
    v
投稿期刊 + 发布预印本（EarthArXiv）
```
