# 学术写作提示词

> 用于文献综述、方法论章节、结果描述、图注、研究区域图和回复审稿人的 GIS 相关研究提示词模板。

> **快速推荐**
> - :trophy: **最实用**：[完整方法论草稿](#提示词-1--完整方法论草稿) -- 一次生成期刊级方法章节
> - :rocket: **最省时**：[将方法论笔记转换为正式章节](#提示词-3--将方法论笔记转换为正式章节) -- 将凌乱的要点转化为精炼的学术文章
> - :new: **最前沿**：[从空间分析结果生成 LaTeX 表格](#提示词-3--从空间分析结果生成-latex-表格) -- 直接从统计输出生成出版级表格

---

## 目录

- [文献综述](#文献综述)
- [方法论章节](#方法论章节)
- [结果描述](#结果描述)
- [图注](#图注)
- [研究区域图](#研究区域图)
- [回复审稿人](#回复审稿人)

---

## 文献综述

### 提示词 1 -- 主题文献综述

**上下文：** 你正在撰写论文的背景章节，需要总结特定 GIS 方法或应用领域的研究现状。

**模板：**

```
Summarize the key methodologies for [GIS topic, e.g., "urban heat island mapping using remote sensing"]
published between [start year] and [end year].

Structure the summary as:
1. Evolution of approaches (earliest to most recent)
2. Data sources commonly used (satellite sensors, ground stations, etc.)
3. Methods and algorithms (group by category: statistical, ML, physics-based)
4. Spatial and temporal scales studied
5. Key findings and consensus in the field
6. Identified research gaps and open questions
7. How my proposed approach ([brief description]) fits into the landscape

Style: academic, third person, suitable for a journal article in [target journal, e.g., Remote Sensing of Environment].
Length: approximately [N] words.
Do NOT fabricate references — instead, indicate where citations should go with [CITE] placeholders.
```

**需要自定义的变量：**
- GIS 主题
- 日期范围
- 你提出的方法
- 目标期刊和字数

**预期输出格式：** 结构化的文献综述草稿，带有 `[CITE]` 占位符标示需要插入引用的位置。

---

### 提示词 2 -- 方法对比表

**上下文：** 你想为文献综述或方法论论证制作一个简洁的现有方法对比表。

**模板：**

```
Create an academic comparison table of methods for [task, e.g., "land use / land cover classification"].

Columns:
| Method | Data Requirements | Accuracy Range | Computational Cost | Strengths | Limitations | Representative Studies [CITE] |

Include these methods:
1. [Method A, e.g., Maximum Likelihood Classification]
2. [Method B, e.g., Random Forest]
3. [Method C, e.g., Support Vector Machine]
4. [Method D, e.g., U-Net / Deep Learning]
5. [Method E, e.g., Object-Based Image Analysis (OBIA)]

Fill in realistic values based on general knowledge of the field.
Mark any uncertain entries with [VERIFY].
Use academic tone suitable for a peer-reviewed journal.
```

**需要自定义的变量：**
- 任务/应用
- 需要对比的方法
- 表格列

**预期输出格式：** 可纳入手稿的 Markdown 表格（可能需要转换为 LaTeX）。

---

### 提示词 3 -- 识别研究空白

**上下文：** 你已阅读了一批文献，需要帮助阐明哪些方面尚未被研究。

**模板：**

```
Based on the following summary of existing research on [topic]:

[Paste your notes or a brief paragraph summarizing what has been done]

Help me identify and articulate:
1. Methodological gaps (what techniques haven't been tried or combined?)
2. Spatial gaps (what regions or scales are understudied?)
3. Temporal gaps (what time periods or temporal resolutions are missing?)
4. Data gaps (what data sources could add value but haven't been used?)
5. Application gaps (what practical applications remain unexplored?)

For each gap, write 1-2 sentences in academic style that could serve as justification for my study.
Frame them as motivations, not criticisms of prior work.
```

**需要自定义的变量：**
- 主题
- 已有研究摘要
- 你的研究重点

**预期输出格式：** 带编号的差距列表，配有学术措辞的论证句。

---

## 方法论章节

### 提示词 1 -- 完整方法论草稿

**上下文：** 你需要撰写 GIS 研究论文的方法论章节。

**模板：**

```
Write a methodology section for a study using [method, e.g., "geographically weighted regression (GWR)"]
to analyze [data, e.g., "the spatial relationship between PM2.5 concentration and land use variables"].

Study details:
- Study area: [name, extent, why chosen]
- Time period: [dates]
- Dependent variable: [name, source, resolution, unit]
- Independent variables: [list with sources and resolutions]
- Sample size / spatial units: [N, type]
- Software: [e.g., R with GWmodel package / Python with mgwr]
- CRS: [EPSG code]

Section structure:
1. Study area description (1 paragraph)
2. Data acquisition and preprocessing (1-2 paragraphs per data source)
3. Analytical method description with mathematical formulation
4. Model specification and variable selection procedure
5. Validation approach (cross-validation, AICc comparison, residual analysis)
6. Software and computational environment

Style: passive voice, past tense, suitable for [journal].
Include the key equation(s) in LaTeX math notation.
Use [CITE] placeholders for methodological references.
```

**需要自定义的变量：**
- 方法和应用
- 研究细节（区域、变量、软件）
- 目标期刊
- 数学细节程度

**预期输出格式：** 方法论章节草稿（1,500-2,500 词），包含 LaTeX 公式和 `[CITE]` 占位符。

---

### 提示词 2 -- 描述处理工作流

**上下文：** 你需要足够清晰地描述一个多步骤数据处理流水线以确保可重复性。

**模板：**

```
Write a clear, reproducible description of the following GIS processing workflow for the methodology section:

Steps:
1. [Step: e.g., "Download Sentinel-2 L2A imagery from Copernicus Data Space for June-August 2024"]
2. [Step: e.g., "Apply cloud masking using SCL band, discard scenes with >20% cloud cover"]
3. [Step: e.g., "Calculate monthly median composites"]
4. [Step: e.g., "Compute NDVI, NDWI, NDBI indices"]
5. [Step: e.g., "Perform supervised classification using Random Forest (500 trees)"]
6. [Step: e.g., "Validate using stratified random sample of 500 points"]

For each step, include:
- Input and output data
- Tools/functions used (with version numbers where applicable)
- Key parameter values
- Justification for choices (e.g., why median composite instead of mean)

Write in academic past tense. Keep it concise but complete enough for replication.
```

**需要自定义的变量：**
- 工作流步骤及参数
- 工具和版本
- 论证细节

**预期输出格式：** 适合期刊论文的系统化工作流描述。

---

### 提示词 3 -- 将方法论笔记转换为正式章节

**上下文：** 你有粗略的笔记、要点或意识流式的分析描述，需要将其转换为结构规范、可投稿的方法论章节。

**模板：**

```
Convert the following rough methodology notes into a formal methods section suitable for
submission to [journal name, e.g., "International Journal of Geographical Information Science"].

My rough notes:
"""
[Paste your notes here — these can be messy bullet points, lab notebook entries,
code comments, or informal descriptions. Example:
- downloaded sentinel2 images from copernicus for summer 2023 and 2024
- used sen2cor for atmospheric correction but some were already L2A
- made NDVI for each date, used the SCL band to mask clouds
- did RF classification with 6 classes, used 500 trees
- training data from field survey (GPS points, 200 total) plus some from google earth
- accuracy was 87.3% overall, kappa 0.84
- water class was best (98%), urban-rural mix was worst (72%)
- used QGIS and python with sklearn and rasterio]
"""

Transform these notes into formal academic prose following these rules:
1. Structure: Study Area -> Data Acquisition -> Preprocessing -> Analysis Method -> Validation
2. Voice: passive, past tense ("Sentinel-2 Level-2A imagery was acquired...")
3. Be specific: add detail I probably know but didn't write down:
   - Full sensor name and spatial resolution
   - Band designations used for each index
   - Software versions (ask me to verify if uncertain — use [VERSION?] placeholder)
   - Mathematical formulations for any indices or algorithms
4. Add [CITE] placeholders where methodological references are needed
5. Add [VERIFY] flags where you are inferring details I didn't explicitly state
6. Length: [N] words, or scale proportionally to the detail in my notes
7. Include proper technical terminology (do not simplify for a general audience)
8. End with a paragraph on reproducibility: software, hardware, code availability

Do NOT fabricate specific numbers or results. If I didn't mention a value, use [?] placeholder.
```

**需要自定义的变量：**
- 你的粗略笔记（主要输入）
- 目标期刊
- 期望长度
- 推断细节与标记的程度

**预期输出格式：** 正式的方法论章节，带有 [CITE]、[VERIFY] 和 [?] 占位符。

---

## 结果描述

### 提示词 1 -- 描述空间格局

**上下文：** 你有分析结果（地图、统计数据），需要用学术文章描述空间格局。

**模板：**

```
Describe the spatial patterns shown in [analysis results, e.g., "a LISA cluster map of median income
across 500 census tracts in [city]"].

Results data:
- High-High clusters: [N] tracts, primarily in [locations]
- Low-Low clusters: [N] tracts, primarily in [locations]
- High-Low outliers: [N] tracts
- Low-High outliers: [N] tracts
- Not significant: [N] tracts
- Global Moran's I: [value], p-value: [value]

Write 2-3 paragraphs that:
1. Report the global statistic and its significance
2. Describe the spatial distribution of clusters (use geographic directions: northern, central, etc.)
3. Highlight notable patterns (e.g., clusters aligned with specific features like rivers, highways)
4. Compare to expected patterns based on prior literature [CITE]
5. Note any surprising or anomalous findings

Tone: objective, academic, third person past tense.
Avoid interpreting causation — save that for the Discussion section.
```

**需要自定义的变量：**
- 分析类型和结果数据
- 地理背景
- 需要强调的显著格局

**预期输出格式：** 2-3 段结果描述，带有 `[CITE]` 占位符。

---

### 提示词 2 -- 精度评估报告

**上下文：** 你运行了分类或模型，需要规范地报告精度指标。

**模板：**

```
Write the accuracy assessment subsection of a Results section based on these metrics:

Classification type: [e.g., land cover classification, 6 classes]
Validation method: [e.g., stratified random sampling, 500 points, independent from training data]

Confusion matrix:
[paste matrix or describe]

Derived metrics:
- Overall accuracy: [value]%
- Kappa coefficient: [value]
- Per-class Producer's accuracy: [list]
- Per-class User's accuracy: [list]
- F1 scores: [list]

Write the subsection to:
1. State the validation approach and sample size
2. Report overall accuracy and kappa with interpretation (Landis & Koch scale)
3. Present the confusion matrix reference (as Table [N])
4. Discuss which classes performed well and which had confusion
5. Identify the most common misclassification pairs and suggest reasons
6. Compare accuracy to similar studies [CITE]

Keep it concise — 1.5 to 2 paragraphs plus a reference to the confusion matrix table.
```

**需要自定义的变量：**
- 分类类型和类别数
- 验证方法
- 指标值
- 关注的混淆对

**预期输出格式：** 精度评估段落加上建议的表格标题。

---

## 图注

### 提示词 1 -- 地图图注

**上下文：** 你需要为期刊手稿中的地图图片写一个描述性图注。

**模板：**

```
Write a figure caption for a [map type, e.g., "choropleth map"] showing [variable, e.g., "NDVI change
from 2010 to 2023"] in [study area].

Figure details:
- Map extent: [description]
- Classification: [N] classes using [method, e.g., natural breaks]
- Color scheme: [description, e.g., diverging red-white-green]
- Inset/overview map: [yes/no]
- Scale bar and north arrow: [included]
- Projection: [name]
- Data source: [source and date]
- Sub-figures: [a, b, c descriptions if applicable]

Caption requirements:
- Start with "Figure [N]." or "Fig. [N]."
- First sentence: describe what the map shows
- Second sentence: note the classification method and color scheme
- Third sentence: highlight the key pattern visible
- Final sentence: data source and date (if journal requires it in caption)
- Length: 2-4 sentences, under 75 words
```

**需要自定义的变量：**
- 地图类型和变量
- 图片细节
- 期刊图注格式要求

**预期输出格式：** 单段图注。

---

### 提示词 2 -- 多面板图注

**上下文：** 你有一个包含多个面板（子图 a、b、c 等）的组合图。

**模板：**

```
Write a caption for a multi-panel figure:

- (a): [description, e.g., "True-color Sentinel-2 composite of the study area, acquired 2024-07-15"]
- (b): [description, e.g., "NDVI map derived from the same image, classified into 5 categories"]
- (c): [description, e.g., "Land cover classification result showing 6 classes"]
- (d): [description, e.g., "Accuracy assessment confusion matrix"]

Overall figure purpose: [e.g., "showing the complete workflow from raw imagery to classified output"]

Follow [journal, e.g., ISPRS Journal] caption style:
- Main caption describing the overall figure
- Sub-captions in parentheses for each panel
- Include data source
```

**需要自定义的变量：**
- 各面板描述
- 整体目的
- 期刊样式

**预期输出格式：** 结构化图注，包含主文本和子面板描述。

---

### 提示词 3 -- 从空间分析结果生成 LaTeX 表格

**上下文：** 你有空间分析结果（精度指标、回归系数、分区统计等），需要将其格式化为期刊手稿的出版级 LaTeX 表格。

**模板：**

```
Generate a LaTeX table from the following spatial analysis results:

Table type: [accuracy assessment / regression coefficients / zonal statistics / method comparison / descriptive statistics]

Data:
[Paste your results in any format — CSV, plain text, Python dict, JSON, console output. Example:
class,PA,UA,F1
Water,0.98,0.97,0.975
Forest,0.91,0.89,0.900
Cropland,0.85,0.88,0.865
Urban,0.82,0.79,0.805
Bare Soil,0.78,0.81,0.795]

LaTeX requirements:
- Package: booktabs (use \toprule, \midrule, \bottomrule — no vertical lines)
- Table environment: table with [placement, e.g., htbp]
- Caption: "[compose a descriptive caption based on the data]"
- Label: \label{tab:[table_id]}
- Column formatting:
  - Text columns: left-aligned (l)
  - Numeric columns: right-aligned with consistent decimal places (use siunitx S column type if appropriate)
  - Highlight the best value per column in bold
- Add a table note below (using \footnotesize or threeparttable) explaining abbreviations:
  PA = Producer's Accuracy, UA = User's Accuracy, etc.
- If the table is wide, use \resizebox{\textwidth}{!}{...} or rotate to landscape
- If the table has many rows, suggest splitting into sub-tables or using longtable

Also provide:
1. The raw LaTeX code ready for copy-paste into a .tex file
2. A Markdown version of the same table (for the paper draft in Markdown)
3. A Python snippet using pandas DataFrame.to_latex() that generates the same table programmatically,
   so I can regenerate it when results change

For regression results, include significance stars: * p<0.05, ** p<0.01, *** p<0.001
```

**需要自定义的变量：**
- 表格类型和数据
- 可用 LaTeX 包
- 标题和标签
- 列格式偏好
- 显著性标记（如适用）

**预期输出格式：** LaTeX 表格代码、Markdown 等效版本和 pandas-to-LaTeX 的 Python 代码片段。

---

## 研究区域图

### 提示词 1 -- 带制图元素的研究区域图

**上下文：** 你需要为期刊论文创建一张研究区域图（通常是图 1），包含规范的制图元素：概览插图、比例尺、指北针、标注和整洁的样式。

**模板：**

```
Write a Python script to create a publication-quality study area map using
[matplotlib + cartopy (0.22+) / GeoPandas (0.14+) plot / contextily (1.5+) for basemap tiles].

Study area details:
- Boundary file: [path to shapefile/GeoPackage of study area boundary]
- CRS: [EPSG code]
- Location: [description, e.g., "Chengdu, Sichuan Province, China"]
- Context: [what is studied here, for the caption]

Map elements:
1. Main map panel:
   - Study area boundary: filled semi-transparent ([color, e.g., light blue, alpha=0.3])
     with solid border ([color], linewidth [width])
   - Basemap: [option: contextily OpenStreetMap tiles / natural earth features / none]
   - Key features labeled: [list, e.g., "major rivers", "district names", "city center"]
   - CRS for display: [projected CRS for the main map, e.g., UTM]

2. Overview inset map (top-right or bottom-left corner):
   - Show the country/region with the study area highlighted as a small red rectangle/polygon
   - Use Natural Earth 1:110m country boundaries (via cartopy or a shapefile)
   - Scale: much smaller than main map, just for geographic context
   - Minimal styling: country outlines, study area marker

3. Scale bar:
   - Position: [bottom-left / bottom-right]
   - Length: [auto-calculated appropriate round number, e.g., 5 km / 10 km / 50 km]
   - Style: alternating black-and-white boxes (cartographic standard)

4. North arrow:
   - Position: [top-right / top-left]
   - Style: simple arrow with "N" label

5. Labels:
   - Feature labels from [column name] in [font, e.g., "DejaVu Sans", size 8]
   - Title (optional): "[study area name]"
   - Coordinate grid or graticule with labels on axes

6. Legend (if applicable):
   - Items: [list, e.g., study boundary, sampling points, rivers]

Export settings:
- DPI: [300 for print / 150 for draft]
- Format: [PDF (vector) / PNG / TIFF]
- Size: [width x height inches, e.g., 7 x 5 for single-column, 3.5 x 3 for half-column]
- Background: white

The output should be camera-ready for journal submission with no manual editing needed.
```

**需要自定义的变量：**
- 边界文件路径和 CRS
- 位置和地理背景
- 底图来源
- 需要包含的制图元素
- 导出格式和 DPI

**预期输出格式：** Python 脚本，生成出版级研究区域图 PDF/PNG。

---

## 回复审稿人

### 提示词 1 -- 针对具体评审意见的回复草稿

**上下文：** 你收到了同行评审意见，需要针对审稿人的具体评论撰写专业回复。

**模板：**

```
Draft a response to this reviewer comment from a peer-reviewed GIS journal:

Reviewer comment:
"[Paste the reviewer's comment exactly]"

Context about my paper:
- Topic: [brief topic]
- The reviewer is questioning: [your interpretation of what they are asking]
- I [agree / partially agree / disagree] with this comment

If I agree:
- Changes I plan to make: [describe revisions]
- New analysis or content to add: [if any]

If I partially agree or disagree:
- My reasoning: [explain why]
- Evidence supporting my position: [cite data, literature]
- Compromise I am willing to make: [if any]

Write the response in a professional, respectful, constructive tone.
Structure:
1. Thank the reviewer for the observation
2. Address the specific point (agree, explain, or justify with evidence)
3. State exactly what was changed in the manuscript (with line/section references as "[Section X]")
4. If a new analysis was added, briefly summarize the result

Length: [brief / moderate / detailed] — match the complexity of the comment.
```

**需要自定义的变量：**
- 审稿人评论文本
- 你的论文主题和立场
- 计划的修改

**预期输出格式：** 专业的审稿人回复段落。

---

### 提示词 2 -- 系统性回复信

**上下文：** 你有多位审稿人的评审意见，需要生成一封完整的回复文件。

**模板：**

```
I received reviews from [N] reviewers for my paper "[paper title]" submitted to [journal].

Here are all the comments:

Reviewer 1:
1. "[Comment 1]"
2. "[Comment 2]"
[...]

Reviewer 2:
1. "[Comment 1]"
2. "[Comment 2]"
[...]

Editor:
1. "[Comment 1]"
[...]

For each comment, I will provide my action: [AGREE: description of change] or [REBUT: reasoning].

Generate a complete response letter with:
- Opening paragraph thanking the editor and reviewers
- Comments organized by reviewer, each with:
  - The original comment (quoted in italics)
  - Our response (starting with "Response:")
  - Changes made (starting with "Changes:" with manuscript locations)
- Closing paragraph summarizing key improvements
- Professional, grateful tone throughout — even for comments I disagree with

Format: Markdown suitable for conversion to PDF (use headers, bold, italics).
```

**需要自定义的变量：**
- 审稿人评论
- 你对每条的处理（同意/反驳）
- 期刊和论文标题

**预期输出格式：** 完整的审稿回复信，Markdown 格式。

---

[返回 AI 提示词](README.md) · [返回主 README](../README.md)
