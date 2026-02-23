# 数据分析提示词

> 用于地理空间数据清洗、查询、统计分析和格式转换的提示词模板。复制模板，填写 `[变量]`，然后粘贴到你选择的 AI 工具中。

> **快速推荐**
> - :trophy: **最实用**：[修复几何错误](#提示词-1--修复几何错误) -- 每个 GIS 分析师每周都会遇到无效几何
> - :rocket: **最省时**：[GeoParquet + DuckDB](#提示词-3--geoparquet--duckdb) -- 无需加载到内存，几秒内查询数百万要素
> - :new: **最前沿**：[数据质量验证](#提示词-4--数据质量验证) -- 自动化 QA 流水线，在错误传播前捕获它们

---

## 目录

- [数据清洗与预处理](#数据清洗与预处理)
- [空间连接与查询](#空间连接与查询)
- [统计分析](#统计分析)
- [数据格式转换](#数据格式转换)
- [数据质量与验证](#数据质量与验证)

---

## 数据清洗与预处理

### 提示词 1 -- 修复几何错误

**上下文：** 你有一个 shapefile 或 GeoJSON 文件，其中包含无效几何（自相交、空几何、重复顶点），导致操作失败。

**模板：**

```
I have a [shapefile/GeoJSON/GeoPackage] containing [number] features representing [feature type, e.g., building footprints].
The file has the following geometry issues: [describe issues — e.g., self-intersections, null geometries, tiny sliver polygons].
The CRS is [EPSG code].

Write a Python script using GeoPandas (0.14+) and Shapely (2.0+) to:
1. Load the file
2. Report how many features have invalid geometries
3. Attempt to fix geometries using buffer(0) and make_valid
4. Remove any features that remain invalid after fixing
5. Remove duplicate geometries
6. Save the cleaned result to [output format]

Include logging so I can see how many features were fixed vs removed.
```

**需要自定义的变量：**
- 文件格式和路径
- 要素类型和数量
- 观察到的具体几何问题
- EPSG 代码
- 输出格式

**预期输出格式：** 完整的 Python 脚本，包含导入、日志记录和 `main()` 函数。

---

### 提示词 2 -- 标准化属性表

**上下文：** 你从多个来源收到的数据存在列名不一致、编码混乱和字符串值凌乱的问题。

**模板：**

```
I have a GeoDataFrame with these columns: [list columns].
The data has these problems:
- Column [A] has mixed case strings (e.g., "Beijing", "BEIJING", "beijing")
- Column [B] has dates in inconsistent formats (e.g., "2024-01-15", "01/15/2024", "Jan 15, 2024")
- Column [C] has numeric values stored as strings with commas (e.g., "1,234.56")
- Some rows have trailing whitespace in text fields
- Encoding issues in column [D] (Chinese/Japanese characters garbled)

Write a GeoPandas (0.14+) cleaning script that standardizes all columns, with a summary report of changes made.
```

**需要自定义的变量：**
- 列名和类型
- 具体的数据质量问题
- 目标标准化规则（如全部小写、ISO 日期格式）

**预期输出格式：** Python 脚本，包含 `clean_geodataframe()` 函数，返回清洗后的 GDF 和变更统计字典。

---

### 提示词 3 -- 检测和处理空间数据中的异常值

**上下文：** 你的点数据集可能包含 GPS 错误、坐标输入错误或落在预期研究区域之外的要素。

**模板：**

```
I have a point dataset of [feature type] in [study area] with CRS [EPSG code].
I suspect some points are erroneous because:
- Some coordinates may be outside [country/region] boundaries
- Some points may be GPS errors (coordinates swapped, wrong hemisphere)
- Some attribute values in column [X] are unrealistic (expected range: [min]-[max])

Write a Python script that:
1. Clips points to a bounding box of [study area extent]
2. Flags points with swapped lat/lon
3. Identifies statistical outliers in column [X] using IQR method
4. Produces a summary and exports flagged vs clean datasets
```

**需要自定义的变量：**
- 要素类型、研究区域、CRS
- 边界框坐标或边界文件
- 属性列和预期范围

**预期输出格式：** Python 脚本，输出两个 GeoPackage 图层（清洁数据和标记数据）以及文字摘要。

---

## 空间连接与查询

### 提示词 1 -- 基于邻近度的空间连接（PostGIS）

**上下文：** 你需要从一个表中找到距另一个表中要素指定距离内的要素。

**模板：**

```
Write a PostGIS query to find all [target features, e.g., schools] within [distance, e.g., 500 meters]
of [source features, e.g., flood zones].

Table details:
- Table A: [table name], geometry column: [geom column], SRID: [SRID], key columns: [list]
- Table B: [table name], geometry column: [geom column], SRID: [SRID], key columns: [list]

Requirements:
- Use ST_DWithin for performance (not ST_Distance < X)
- Include the actual distance in the result
- Handle CRS transformation if SRIDs differ
- Return: [list desired output columns]
- Order by distance ascending
```

**需要自定义的变量：**
- 目标和源要素类型
- 距离和单位
- 表名、几何列、SRID
- 期望的输出列

**预期输出格式：** 单个优化的 PostGIS SQL 查询，带有解释每个子句的注释。

---

### 提示词 2 -- 点在多边形聚合

**上下文：** 你想统计或汇总多边形边界内的点要素（如每个行政区的事件数量）。

**模板：**

```
I have two GeoPandas GeoDataFrames:
- `points_gdf`: [description, e.g., crime incidents] with columns [list columns]
- `polygons_gdf`: [description, e.g., police districts] with columns [list columns]

Both use CRS [EPSG code].

Write a Python script that:
1. Performs a spatial join (points in polygons)
2. Counts points per polygon
3. Calculates the [mean/sum/median] of column [X] per polygon
4. Calculates point density (count / polygon area in km²)
5. Joins results back to the polygon GeoDataFrame
6. Exports to [format] with a choropleth-ready column
```

**需要自定义的变量：**
- 点和多边形描述
- 用于聚合的列名
- 聚合函数（计数、均值、求和等）
- 输出格式

**预期输出格式：** Python 脚本，包含连接、聚合和导出函数。

---

### 提示词 3 -- 最近邻查找

**上下文：** 对于数据集 A 中的每个要素，找到数据集 B 中最近的要素并报告距离。

**模板：**

```
Write a Python script using GeoPandas (0.14+) and SciPy (1.11+) (or scikit-learn 1.3+ BallTree) to perform
a nearest-neighbor spatial join:

- For each point in `gdf_a` ([description]), find the nearest feature in `gdf_b` ([description])
- Both are in CRS [EPSG code]
- Return: all columns from gdf_a, the matched ID from gdf_b, and distance in [meters/km]
- Handle large datasets efficiently (gdf_a has [N] rows, gdf_b has [M] rows)

If the CRS is geographic (lat/lon), use haversine distance. If projected, use Euclidean.
```

**需要自定义的变量：**
- 两个数据集的描述和大小
- CRS 和距离单位
- 需要保留的列

**预期输出格式：** Python 脚本，使用 BallTree 提高效率，对大型数据集带有进度报告。

---

## 统计分析

### 提示词 1 -- 空间自相关报告

**上下文：** 你想测试某个变量是否表现出空间聚集性，并识别热点/冷点。

**模板：**

```
I have a polygon GeoDataFrame of [geographic units, e.g., census tracts] with a numeric column
"[variable name]" representing [description, e.g., median household income].
CRS: [EPSG code]. Number of features: [N].

Write a Python script using PySAL (libpysal 4.9+ and esda 2.5+) to:
1. Construct a spatial weights matrix (Queen contiguity)
2. Calculate Global Moran's I with significance testing (999 permutations)
3. Calculate Local Moran's I (LISA) for each feature
4. Classify features into HH, HL, LH, LL, and Not Significant clusters (p < 0.05)
5. Add the LISA cluster classification as a new column
6. Export the result and print a summary report

Interpret the results in plain language suitable for a non-technical stakeholder.
```

**需要自定义的变量：**
- 地理单元和变量
- 权重类型（Queen、Rook、KNN、距离带）
- 显著性阈值
- 置换次数

**预期输出格式：** Python 脚本加上打印的解释段落。

---

### 提示词 2 -- 推荐合适的统计检验

**上下文：** 你不确定应该对研究问题应用哪种空间统计方法。

**模板：**

```
I am studying [research question, e.g., "whether air pollution levels cluster near highways"].
My data:
- Dependent variable: [name, type, distribution]
- Independent variables: [list with types]
- Spatial unit: [points / polygons / raster cells]
- Sample size: [N]
- Study area: [description]
- CRS: [EPSG code]

Suggest the most appropriate spatial statistical tests or models, explaining:
1. Why each is suitable for my data
2. Assumptions I need to check
3. Python or R libraries to implement each
4. How to interpret the results
5. Common pitfalls to avoid

Rank the options from simplest to most rigorous.
```

**需要自定义的变量：**
- 研究问题
- 数据特征
- 可用软件

**预期输出格式：** 3-5 种方法的排序列表，包含理由、实现指导和解读说明。

---

## 数据格式转换

### 提示词 1 -- 批量格式转换

**上下文：** 你需要将一批文件从一种地理空间格式转换为另一种，同时保留 CRS 和属性。

**模板：**

```
Write a Python script to batch-convert all [source format, e.g., .shp] files in a directory
to [target format, e.g., GeoPackage] with the following requirements:

- Source directory: [path]
- Output directory: [path]
- Preserve the original CRS (do NOT reproject)
- Preserve all attribute columns and data types
- Handle encoding issues (source files may use [encoding, e.g., GBK/Shift_JIS])
- Log each file: success/failure, feature count, file size
- Skip files that already have a converted counterpart (idempotent)

Use [GDAL/OGR 3.8+ | GeoPandas 0.14+ with pyogrio engine | Fiona 1.9+] as the conversion engine.
```

**需要自定义的变量：**
- 源格式和目标格式
- 目录路径
- 编码
- 首选库

**预期输出格式：** 独立 Python 脚本，带有 CLI 参数、日志记录和错误处理。

---

### 提示词 2 -- CRS 转换与验证

**上下文：** 你需要将数据从一个 CRS 重投影到另一个，并确信转换是正确的。

**模板：**

```
I need to reproject a [format] file from [source CRS, e.g., EPSG:4326] to [target CRS, e.g., EPSG:32650].

Write a Python script using pyproj (3.6+) and GeoPandas (0.14+) that:
1. Loads the file and confirms the source CRS
2. Reprojects to the target CRS using the most accurate transformation pipeline available
3. Validates the result by:
   - Comparing bounding boxes (transformed source vs result)
   - Spot-checking 5 random features' coordinates
   - Ensuring no NaN/Inf coordinates after transformation
4. Reports the transformation pipeline used (PROJ string)
5. Saves the reprojected file

If the source CRS is undefined, prompt the user to specify it rather than guessing.
```

**需要自定义的变量：**
- 文件格式
- 源 CRS 和目标 CRS
- 精度要求

**预期输出格式：** Python 脚本，验证报告打印到控制台。

---

### 提示词 3 -- GeoParquet + DuckDB

**上下文：** 你有大型地理空间数据集（数百万行），需要快速分析查询而无需将所有数据加载到内存中。GeoParquet + DuckDB 是现代高性能技术栈。

**模板：**

```
I have a [describe dataset, e.g., "building footprints dataset with 12 million polygons"] stored as
[current format, e.g., "a set of Shapefiles / a GeoPackage / CSV with WKT geometry"].
I want to convert it to GeoParquet and run analytical queries using DuckDB.

Part 1 — Convert to GeoParquet:
Write a Python script using GeoPandas (0.14+) with the pyarrow (14.0+) engine to:
1. Read the source data in chunks (to handle large files without running out of memory)
2. Write to GeoParquet format with:
   - Geometry column encoded as WKB (GeoParquet 1.0 spec)
   - Proper CRS metadata (PROJJSON) embedded in the file
   - Snappy compression for a balance of speed and size
   - Row group size of 100,000 for efficient predicate pushdown
3. Report: input row count, output file size, compression ratio

Part 2 — Query with DuckDB:
Write a Python script using DuckDB (1.1+) with the spatial extension to:
1. Install and load the spatial extension: INSTALL spatial; LOAD spatial;
2. Read the GeoParquet file directly (no conversion needed)
3. Run these example queries:
   a. Count features per [category column]
   b. Filter features within a bounding box [xmin, ymin, xmax, ymax] using ST_Within
   c. Calculate total area by [group column] using ST_Area
   d. Find the [N] nearest features to a point [lon, lat] using ST_Distance
   e. Spatial join with a second GeoParquet file [describe] using ST_Intersects
4. Export query results to GeoJSON and CSV

Part 3 — GeoPandas comparison:
Show the equivalent GeoPandas code for query (b) and compare execution time
on a dataset of [N] rows (use %%timeit or time.perf_counter).
```

**需要自定义的变量：**
- 数据集描述和当前格式
- 目标查询和空间操作
- 分类列和分组列
- 空间查询的边界框和点坐标

**预期输出格式：** 两个 Python 脚本（转换 + 查询），包含 DuckDB SQL 和性能对比说明。

---

## 数据质量与验证

### 提示词 4 -- 数据质量验证

**上下文：** 你需要一个自动化 QA 流水线，在传入的地理空间数据进入分析工作流之前，根据规范进行检查。这可以防止"垃圾进，垃圾出"的问题。

**模板：**

```
Write a Python data quality validation script using GeoPandas (0.14+), Shapely (2.0+), and
optionally Great Expectations (0.18+) or Pandera (0.18+) for a [format, e.g., GeoPackage] dataset.

The dataset represents [description, e.g., "parcel boundaries for a city cadastre"].
CRS should be [EPSG code].

Implement these validation checks:

SCHEMA CHECKS:
- Required columns exist: [list columns with expected dtypes]
- No unexpected columns (warn but don't fail)
- Column [A] is unique (primary key)
- Column [B] has no null values
- Column [C] values are in allowed set: [list allowed values]
- Column [D] is numeric and within range [min, max]

GEOMETRY CHECKS:
- No null geometries
- All geometries are valid (use Shapely 2.0 is_valid)
- All geometries are [expected type: Polygon / MultiPolygon / etc.]
- No empty geometries (is_empty)
- All features fall within [study area bounding box or reference boundary file]
- Minimum area threshold: [value] m² (remove dust polygons)
- No self-intersections

TOPOLOGY CHECKS (optional):
- No overlapping polygons within the dataset
- No gaps between adjacent polygons (tolerance: [value] m)
- No duplicate geometries

CROSS-REFERENCE CHECKS (optional):
- All values in column [X] exist in reference table [describe]
- Spatial coverage: dataset covers at least [percentage]% of the reference boundary

Output:
- Print a summary table: check name, status (PASS/FAIL/WARN), count of issues, sample IDs
- Export a GeoPackage with failed features tagged by which check they failed
- Return exit code 0 for all-pass, 1 for any-fail (CI/CD compatible)
- Generate a JSON report for machine-readable consumption

Make the script configurable via a YAML file so validation rules can be changed without editing code.
```

**需要自定义的变量：**
- 数据集格式和描述
- 预期 CRS
- 列名、类型和约束
- 几何类型和空间边界
- 拓扑要求
- 交叉检查的参考数据集

**预期输出格式：** Python CLI 脚本，带有 YAML 配置、详细报告和 CI/CD 兼容的退出代码。

---

[返回 AI 提示词](README.md) · [返回主 README](../README.md)
