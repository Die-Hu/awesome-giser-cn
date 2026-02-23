# 遥感提示词

> 用于卫星影像分类、光谱指数计算、变化检测、预处理和 Google Earth Engine 代码生成的提示词模板。

> **快速推荐**
> - :trophy: **最实用**：[监督分类工作流](#提示词-1--监督分类工作流) -- 包含精度评估的端到端分类
> - :rocket: **最省时**：[GEE 时间序列动画](#提示词-4--gee-时间序列动画) -- 几分钟内生成时变动画 GIF
> - :new: **最前沿**：[SAM 地理空间分割](#提示词-4--segment-anything-model-sam-用于地理空间) -- 使用基础模型进行零样本要素提取

---

## 目录

- [影像分类](#影像分类)
- [NDVI 与指数计算](#ndvi-与指数计算)
- [变化检测](#变化检测)
- [云掩膜与预处理](#云掩膜与预处理)
- [Google Earth Engine](#google-earth-engine)
- [基础模型与深度学习](#基础模型与深度学习)

---

## 影像分类

### 提示词 1 -- 监督分类工作流

**上下文：** 你有一幅多光谱卫星影像和地面真实训练样本，想要进行土地覆盖类型分类。

**模板：**

```
I have a [sensor, e.g., Sentinel-2 / Landsat 8] multispectral image covering [study area].
Bands available: [list bands, e.g., B2 Blue, B3 Green, B4 Red, B8 NIR, B11 SWIR1, B12 SWIR2].
I also have training samples in a [format, e.g., GeoPackage] with a "class" column containing
these land cover types: [list classes, e.g., Water, Forest, Cropland, Urban, Bare Soil].

Write a Python script using Rasterio (1.3+) and Scikit-learn (1.3+) to:
1. Load the image bands and stack them into a multiband array
2. Extract pixel values at training sample locations
3. Split into train/test (70/30) with stratification
4. Train a Random Forest classifier with hyperparameter tuning (GridSearchCV)
5. Classify the full image
6. Generate accuracy metrics: overall accuracy, kappa, per-class F1, confusion matrix
7. Export the classified raster as a GeoTIFF with a color table
8. Export the confusion matrix as a CSV

Include comments explaining each step for a GIS analyst learning ML.
```

**需要自定义的变量：**
- 传感器和波段列表
- 训练样本格式和类别名称
- 分类器（Random Forest、SVM、XGBoost）
- 训练/测试分割比例

**预期输出格式：** 完整的 Python 脚本，包含精度报告和分类 GeoTIFF 输出。

---

### 提示词 2 -- 非监督分类（聚类）

**上下文：** 你没有训练数据，想要探索影像中自然的光谱聚类。

**模板：**

```
I have a [sensor] image with bands [list bands]. I want to perform unsupervised classification
to identify [N, e.g., 5-10] spectral clusters.

Write a Python script that:
1. Loads and stacks the bands
2. Masks NoData and cloud pixels (using [mask band/file] if available)
3. Samples [percentage]% of pixels for efficiency
4. Runs K-Means clustering with the elbow method to suggest optimal K
5. Classifies all pixels using the chosen K
6. Exports the clustered raster
7. Creates a quick visualization with distinct colors per cluster

Suggest how I should manually interpret and label each cluster afterward.
```

**需要自定义的变量：**
- 传感器和波段
- 聚类数量或测试范围
- 掩膜方法
- 采样百分比

**预期输出格式：** Python 脚本加上聚类解释指导。

---

### 提示词 3 -- 深度学习分割设置

**上下文：** 你想使用预训练深度学习模型（如 U-Net）进行土地覆盖语义分割。

**模板：**

```
I want to perform semantic segmentation on [sensor] imagery for [task, e.g., building footprint extraction].
Image resolution: [X] meters. Study area size: approximately [W] x [H] km.

Using TorchGeo (0.5+) and PyTorch (2.0+) (or Raster Vision 0.21+), write a Python workflow that:
1. Tiles the input image into [size, e.g., 256x256] patches with [overlap]% overlap
2. Loads a pre-trained [model, e.g., U-Net with ResNet50 backbone] from TorchGeo
3. Runs inference on all patches (GPU if available, CPU fallback)
4. Merges predictions back into a single raster, handling overlap via averaging
5. Applies a confidence threshold of [X] and converts to vector polygons
6. Exports both the prediction raster and the vector result

List the hardware requirements and expected processing time.
```

**需要自定义的变量：**
- 传感器、分辨率、研究区域大小
- 任务（建筑物、道路、树木等）
- 模型架构和骨干网络
- 瓦片大小和重叠

**预期输出格式：** Python 脚本，包含环境设置说明和硬件指导。

---

## NDVI 与指数计算

### 提示词 1 -- 多指数计算

**上下文：** 你需要从单幅卫星影像计算多个光谱指数用于环境监测。

**模板：**

```
I have a [sensor, e.g., Sentinel-2 Level-2A] image. Write a Python script using Rasterio (1.3+) and NumPy (1.24+) to calculate
the following indices and save each as a separate single-band GeoTIFF:

1. NDVI (Normalized Difference Vegetation Index): (NIR - Red) / (NIR + Red)
2. NDWI (Normalized Difference Water Index): (Green - NIR) / (Green + NIR)
3. NDBI (Normalized Difference Built-up Index): (SWIR1 - NIR) / (SWIR1 + NIR)
4. EVI (Enhanced Vegetation Index): 2.5 * (NIR - Red) / (NIR + 6*Red - 7.5*Blue + 1)

Band mapping for [sensor]:
- Blue: [band], Green: [band], Red: [band], NIR: [band], SWIR1: [band]

Requirements:
- Handle division by zero (output NoData)
- Preserve the original CRS and transform
- Set output dtype to float32
- Add descriptive band names in metadata
- Create a composite false-color visualization (NIR-Red-Green) as a PNG
```

**需要自定义的变量：**
- 传感器和波段映射
- 需要计算的指数
- 输出格式偏好

**预期输出格式：** Python 脚本，生成各个指数 GeoTIFF 和一个合成 PNG。

---

### 提示词 2 -- 时间序列 NDVI 分析

**上下文：** 你有一组跨时间的影像，想分析植被物候。

**模板：**

```
I have [N] [sensor] images from [date range] covering [study area].
They are stored as individual GeoTIFFs in [directory].

Write a Python script to:
1. Calculate NDVI for each image
2. Stack all NDVI rasters into a time series (handle slight alignment differences)
3. For each pixel, compute: mean, max, min, standard deviation, date of max NDVI
4. Generate a time series plot for [N] sample points at coordinates [list]
5. Export the summary statistics as multi-band GeoTIFF
6. Identify pixels where NDVI dropped below [threshold] (potential deforestation/drought)

Use xarray (2024.1+) and rioxarray (0.15+) for efficient handling.
```

**需要自定义的变量：**
- 影像数量、日期范围、传感器
- 样本点坐标
- 异常检测阈值

**预期输出格式：** Python 脚本，包含时间序列图和多波段汇总栅格。

---

## 变化检测

### 提示词 1 -- 双时相变化检测

**上下文：** 你有两幅不同日期的影像，想识别变化区域。

**模板：**

```
I have two [sensor] images of [study area]:
- Before: [date], file: [path]
- After: [date], file: [path]

Both are atmospherically corrected (Level-2A) with CRS [EPSG code].

Write a Python script to perform change detection using:
1. Image differencing (NDVI difference)
2. Change Vector Analysis (CVA) using [bands]
3. Threshold determination using Otsu's method
4. Classification of change into: [categories, e.g., vegetation loss, vegetation gain, urban expansion, no change]
5. Accuracy assessment if reference data is available at [path]

Output:
- Change magnitude raster
- Change classification raster
- Change statistics table (area per category in hectares)
- Before/after/change RGB composite visualization
```

**需要自定义的变量：**
- 传感器和日期
- 关注的变化类别
- 阈值方法（Otsu、手动、统计）
- 参考数据可用性

**预期输出格式：** Python 脚本，包含分类变化栅格和面积统计。

---

### 提示词 2 -- 多时相趋势分析

**上下文：** 你想检测多年的长期趋势（如森林砍伐、城市化）。

**模板：**

```
I have annual [index, e.g., NDVI / NDBI] composites from [start year] to [end year]
for [study area], stored as [format] files.

Write a Python script that:
1. Loads all annual composites into an xarray DataArray with a time dimension
2. For each pixel, fits a linear regression (value ~ year)
3. Extracts the slope, intercept, R-squared, and p-value per pixel
4. Classifies significant trends (p < 0.05): increasing, decreasing, stable
5. Calculates total absolute change over the period
6. Exports trend classification raster and slope raster
7. Creates a map showing significant trends with appropriate color scheme

Handle NoData values and ensure at least [N] valid observations per pixel for reliable trend fitting.
```

**需要自定义的变量：**
- 指数类型、日期范围
- 显著性阈值
- 最小有效观测次数

**预期输出格式：** Python 脚本，包含趋势栅格和可视化。

---

## 云掩膜与预处理

### 提示词 1 -- Sentinel-2 云掩膜

**上下文：** 你下载了 Sentinel-2 影像，需要在分析前应用云和阴影掩膜。

**模板：**

```
I have a Sentinel-2 Level-2A product downloaded from [source, e.g., Copernicus Data Space].
The .SAFE directory is at [path].

Write a Python script to:
1. Read the SCL (Scene Classification Layer) band
2. Create a cloud mask that excludes: cloud high probability, cloud medium probability,
   thin cirrus, cloud shadows, and snow/ice (SCL classes 3, 8, 9, 10, 11)
3. Apply the mask to all 10m and 20m bands
4. Resample 20m bands to 10m using bilinear interpolation
5. Stack all masked bands into a single multi-band GeoTIFF
6. Report the percentage of valid (non-masked) pixels

If the cloud cover exceeds [threshold]%, warn the user and suggest downloading a different date.
```

**需要自定义的变量：**
- 产品路径
- 需要掩膜的 SCL 类别
- 重采样方法
- 云覆盖阈值

**预期输出格式：** Python 脚本，生成去云多波段影像栈。

---

### 提示词 2 -- Landsat Collection 2 预处理

**上下文：** 你需要预处理 Landsat Collection 2 Level-2 数据，包括缩放、掩膜和裁剪。

**模板：**

```
I have Landsat [8/9] Collection 2 Level-2 Science Products for [study area].
Files are in [directory] with the standard USGS naming convention.

Write a Python script to:
1. Parse the metadata (MTL.json) for acquisition date, cloud cover, sun elevation
2. Apply the Collection 2 scale factors (multiply by 0.0000275, add -0.2 for SR bands)
3. Apply QA_PIXEL bit mask to remove cloud, cloud shadow, cirrus, snow
4. Clip to study area boundary from [boundary file]
5. Calculate surface reflectance for bands [list]
6. Export as a clipped, masked, properly scaled GeoTIFF

Handle the thermal bands separately (scale factor: 0.00341802, add 149.0 for Kelvin).
```

**需要自定义的变量：**
- Landsat 版本（8 或 9）
- 目录路径
- 边界文件
- 感兴趣的波段

**预期输出格式：** Python 脚本，包含元数据解析和缩放/掩膜输出。

---

## Google Earth Engine

### 提示词 1 -- GEE NDVI 时间序列

**上下文：** 你想使用 Google Earth Engine 的 JavaScript API 为某区域生成月度 NDVI 时间序列。

**模板：**

```
Write a Google Earth Engine JavaScript script for the Code Editor to:

1. Define a study area using [method: coordinates / asset / drawn geometry]
   - If coordinates: var roi = ee.Geometry.Rectangle([xmin, ymin, xmax, ymax]);
   - If asset: var roi = ee.FeatureCollection('[asset path]');
   Coordinates: [lon, lat] or Asset ID: [path]

2. Filter the [Sentinel-2 SR (COPERNICUS/S2_SR_HARMONIZED) / Landsat 8/9 C2 SR] collection:
   - Date range: [start date] to [end date]
   - Bounds: .filterBounds(roi)
   - Cloud filter: .filter(ee.Filter.lt('CLOUDY_PIXEL_PERCENTAGE', [threshold, e.g., 20]))

3. Apply cloud masking:
   - For Sentinel-2: use the SCL band — mask classes 3 (cloud shadow), 8, 9 (cloud), 10 (cirrus), 11 (snow)
   - Write a reusable maskS2clouds(image) function that returns image.updateMask(mask)

4. Calculate NDVI for each image using .map():
   - Sentinel-2: NDVI = (B8 - B4) / (B8 + B4)
   - Add as a band named 'NDVI' using .addBands() and .rename()

5. Create monthly median composites:
   - Use ee.List.sequence(1, 12) and .map() to generate monthly composites
   - Each composite = collection.filter(ee.Filter.calendarRange(month, month, 'month')).median()
   - Combine into an ee.ImageCollection

6. Generate a time series chart:
   - Use ui.Chart.image.seriesByRegion() or ui.Chart.image.series()
   - X-axis: date, Y-axis: mean NDVI
   - Set chart options: title, axis labels, line color, legend

7. Export monthly composites to Google Drive:
   - Use Export.image.toDrive() in a loop
   - Set scale: [resolution, e.g., 10] meters, CRS: [EPSG code], region: roi
   - File name pattern: 'NDVI_[YYYY]_[MM]'

Add to the Map: roi boundary (red outline), latest NDVI composite (palette: ['brown','yellow','green']), chart to console.
Set Map.centerObject(roi, [zoom level]).
```

**需要自定义的变量：**
- 研究区域定义方式
- 传感器和日期范围
- 合成周期（月度、季节、年度）
- 导出目的地（Drive、Asset、Cloud Storage）

**预期输出格式：** 可直接粘贴到 Code Editor 的 GEE JavaScript 代码。

---

### 提示词 2 -- GEE 土地覆盖分类

**上下文：** 你想使用 GEE 内置分类器和训练数据进行土地覆盖分类。

**模板：**

```
Write a Google Earth Engine JavaScript script to:
1. Load [sensor, e.g., Sentinel-2] imagery for [year] over [study area]
2. Create a cloud-free annual median composite
3. Calculate and add spectral indices: NDVI, NDWI, NDBI
4. Use training points from [source: GEE asset / manually defined FeatureCollection]
   Classes: [list classes with numeric codes]
5. Sample the composite at training point locations
6. Train a [classifier: smileRandomForest / smileCart / libsvm] with [N] trees
7. Classify the composite
8. Assess accuracy using a [split: random 70/30 / separate validation set]
9. Print the confusion matrix, overall accuracy, and kappa
10. Export the classified image to Drive at [resolution] meters

Visualize with this palette: [list hex colors per class].
```

**需要自定义的变量：**
- 传感器、年份、研究区域
- 训练数据来源和类别定义
- 分类器和参数
- 导出分辨率
- 配色方案

**预期输出格式：** GEE JavaScript 代码，包含分类、精度评估和导出。

---

### 提示词 3 -- GEE 自动洪水制图

**上下文：** 你需要一个使用 SAR 数据（Sentinel-1）的快速洪水制图脚本，用于灾害响应。

**模板：**

```
Write a Google Earth Engine JavaScript script for rapid flood mapping:

1. Define the area of interest: [coordinates or country/region name]
2. Define the flood event date: [date]
3. Load Sentinel-1 GRD (VV polarization, IW mode, descending orbit)
4. Create a pre-event composite: [date - 30 days] to [date - 5 days]
5. Create a during-event image: [date] to [date + 5 days]
6. Apply speckle filtering (focal median, radius 50m)
7. Detect floods using change detection: VV_before - VV_during > [threshold, e.g., 3 dB]
8. Mask out permanent water using JRC Global Surface Water (occurrence > 50%)
9. Mask out terrain shadow using SRTM DEM (slope > 15 degrees)
10. Calculate flooded area in km²
11. Export the flood extent as a vector (GeoJSON) and raster

Add layers to the Map: pre-event, during-event, flood extent (blue), permanent water (cyan).
```

**需要自定义的变量：**
- 感兴趣区域
- 事件日期
- dB 阈值
- 永久水体和坡度阈值

**预期输出格式：** 用于洪水事件快速部署的 GEE JavaScript 代码。

---

### 提示词 4 -- GEE 时间序列动画

**上下文：** 你想直接从 Google Earth Engine 创建一个动画 GIF，展示景观随时间的变化（城市扩张、森林砍伐、季节性植被变化）。

**模板：**

```
Write a Google Earth Engine JavaScript script that generates a time-series animation (video/GIF):

Study area: [coordinates or asset ID]
Time period: [start year] to [end year]
Temporal step: [monthly / seasonal / annual]
Sensor: [Sentinel-2 / Landsat 8/9 / MODIS]

Script should:
1. Define the study area and center the map
2. Build an ImageCollection with one composite per time step:
   - For monthly: median composite per calendar month across the date range
   - For annual: median composite per year
   - Apply cloud masking before compositing
3. For each composite, create a visualization image:
   - Option A: True color RGB (e.g., B4/B3/B2 for Sentinel-2, scaled to [min, max])
   - Option B: False color (NIR/Red/Green) or single-index (NDVI with palette)
4. Add text annotations to each frame:
   - Use ee.Image.paint() or text overlay showing the date/year
   - Add a title bar at the top: "[Study Area] — [Variable] [Date]"
5. Export as video using Export.video.toDrive():
   - framesPerSecond: [fps, e.g., 4]
   - dimensions: [width, e.g., 1920]
   - region: roi
   - CRS: EPSG:3857 (for web display) or [EPSG code]
6. Also display the animation inline using ui.Thumbnail():
   - var animation = ui.Thumbnail({
       image: collection,
       params: {dimensions: 512, framesPerSecond: 2, region: roi},
       style: {position: 'bottom-right'}
     });
   - Add to the map or a side panel

Include a helper function to add timestamp text to each frame.
```

**需要自定义的变量：**
- 研究区域、时间段、传感器
- 可视化类型（真彩色、假彩色、指数）
- 帧率、尺寸、导出设置
- 文字标注内容

**预期输出格式：** GEE JavaScript 代码，生成内联动画预览并导出视频到 Google Drive。

---

### 提示词 5 -- Sentinel-2 深度学习超分辨率

**上下文：** 你想使用深度学习超分辨率模型增强 Sentinel-2 20m 波段（如红边、SWIR）到 10m 分辨率，或使用 10m 波段进行全色锐化。

**模板：**

```
Write a Python workflow to perform super-resolution on Sentinel-2 imagery, enhancing 20m bands to 10m.

Input: Sentinel-2 Level-2A product at [path]
Bands to super-resolve: B5 (Red Edge 1, 20m), B6 (Red Edge 2, 20m), B7 (Red Edge 3, 20m),
                         B8A (NIR narrow, 20m), B11 (SWIR1, 20m), B12 (SWIR2, 20m)
Reference 10m bands: B2 (Blue), B3 (Green), B4 (Red), B8 (NIR)

Approach — implement TWO methods and compare:

Method 1: Classical pan-sharpening (Brovey or Gram-Schmidt)
- Use Rasterio (1.3+) and NumPy (1.24+)
- Upsample 20m bands to 10m using bilinear interpolation
- Apply pan-sharpening using B8 (10m NIR) as the panchromatic reference
- Preserve spectral fidelity as much as possible

Method 2: Deep learning super-resolution
- Use the opensr-test or SR4RS framework (or a pre-trained ESPCN/EDSR model from TorchGeo)
- Load the pre-trained model weights (provide download instructions)
- Tile the image into patches, run inference, merge with overlap handling
- GPU recommended; include CPU fallback with batch size of 1

For both methods:
1. Read input bands using Rasterio, handle CRS and transform
2. Produce super-resolved output at 10m for all target bands
3. Stack all bands (original 10m + super-resolved) into a single multi-band GeoTIFF
4. Validate by:
   - Comparing spectral statistics (mean, std) of original vs super-resolved
   - Computing PSNR and SSIM against the original (downsampled from predicted)
   - Visual comparison: side-by-side PNG of a sample region
5. Export the final 10m all-band composite

List required packages with versions and estimated processing time per tile.
```

**需要自定义的变量：**
- 输入产品路径
- 需要超分辨率的波段
- 超分辨率模型选择
- 验证指标
- 硬件（GPU/CPU）

**预期输出格式：** Python 脚本，包含两种方法、验证指标和对比可视化。

---

## 基础模型与深度学习

### 提示词 4 -- Segment Anything Model (SAM) 用于地理空间

**上下文：** 你想使用 Meta 的 Segment Anything Model (SAM) 或其地理空间变体（Geo-SAM、SAM-Geo）对卫星/航空影像中的要素进行零样本或提示引导分割，无需训练自定义模型。

**模板：**

```
Write a Python workflow to segment [target features, e.g., "building footprints" / "agricultural fields" /
"water bodies" / "solar panels"] from [imagery type, e.g., "high-resolution aerial orthophoto at 0.3m" /
"Sentinel-2 10m RGB"] using the Segment Anything Model.

Image details:
- Path: [path to GeoTIFF]
- Resolution: [X] meters
- Bands: [list, e.g., RGB or RGB+NIR]
- CRS: [EPSG code]
- Approximate area: [W x H km]

Use the samgeo library (segment-geospatial 0.11+) which wraps SAM for geospatial data:

Part 1 — Automatic mask generation (no prompts):
1. Install: pip install segment-geospatial
2. Load the image and initialize SamGeo with model_type="vit_h" (or "vit_l" for faster inference)
3. Download the SAM checkpoint weights automatically
4. Run sam.generate(source=[image], output=[output.tif]) to generate all masks
5. Convert masks to vector polygons: sam.tiff_to_gpkg(output=[output.gpkg])
6. Filter polygons by:
   - Minimum area: [threshold] m² (remove tiny fragments)
   - Maximum area: [threshold] m² (remove background)
   - Compactness ratio (Polsby-Popper or convexity) to filter by shape

Part 2 — Prompted segmentation (point or box prompts):
1. Load the image in SamGeo
2. Provide point prompts from a GeoDataFrame of [source, e.g., "building centroids"]:
   - point_coords = [[lon1, lat1], [lon2, lat2], ...]
   - point_labels = [1, 1, ...] (1 = foreground)
3. Or provide bounding box prompts from [source, e.g., "detection results"]:
   - boxes = [[xmin, ymin, xmax, ymax], ...]
4. Run segmentation and export results as GeoPackage

Part 3 — Post-processing:
1. Merge overlapping polygons
2. Smooth boundaries (Douglas-Peucker or Visvalingam simplification, tolerance: [value] m)
3. Remove holes smaller than [threshold] m²
4. Calculate attributes: area_m2, perimeter_m, compactness
5. Optionally classify segments using mean spectral values per segment (object-based classification)
6. Export final result as GeoPackage with CRS preserved

Include hardware requirements, expected processing time, and memory usage estimates.
For very large images (>10,000 x 10,000 px), implement a tiling strategy with overlap.
```

**需要自定义的变量：**
- 目标要素和影像类型
- SAM 模型变体（vit_h、vit_l、vit_b 或 SAM2）
- 点/框提示来源
- 过滤阈值（面积、紧凑度）
- 后处理参数

**预期输出格式：** Python 脚本，包含自动和提示引导分割、后处理和矢量导出。

---

[返回 AI 提示词](README.md) · [返回主 README](../README.md)
