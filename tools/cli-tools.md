# 命令行工具

用于地理空间工作流中批处理、格式转换、数据变换和自动化的命令行实用工具。

> **快速推荐**
> - :trophy: **最先进**：[GDAL 3.9+](https://gdal.org) --- 万能瑞士军刀；几乎所有其他工具都基于它构建
> - :moneybag: **最佳免费选择**：[tippecanoe](https://github.com/felt/tippecanoe) --- 一流的矢量瓦片生成工具，现由 Felt 维护并支持 PMTiles 输出
> - :zap: **最快上手**：[Rasterio CLI](https://rasterio.readthedocs.io/) --- `pip install rasterio` 即可开始使用

## GDAL/OGR

基础性的地理空间库。GDAL 处理栅格数据，OGR 处理矢量数据。几乎所有 GIS 工具都基于 GDAL 构建。版本 **3.9+** 新增了原生 GeoParquet 读写、FlatGeobuf 流式传输、改进的 COG 创建以及基于 Arrow 的矢量数据批处理。

- **当前版本**：3.9（2024）/ 3.10（2025）
- **安装**：`conda install -c conda-forge gdal` 或 `brew install gdal`（macOS）或 `apt install gdal-bin`（Debian/Ubuntu）
- **链接**：[gdal.org](https://gdal.org) | [GDAL 速查表](https://github.com/dwtkns/gdal-cheat-sheet)

### GDAL 关键命令

```bash
# 获取栅格信息
gdalinfo input.tif

# 将栅格重投影到 EPSG:4326（WGS 84）
gdalwarp -t_srs EPSG:4326 input.tif output.tif

# 格式转换（如 ERDAS Imagine 转 GeoTIFF）
gdal_translate -of GTiff input.img output.tif

# 从多个瓦片构建虚拟栅格镶嵌
gdalbuildvrt mosaic.vrt *.tif

# --- 云优化 GeoTIFF（COG）创建 ---
# 基本 COG 创建
gdal_translate -of COG input.tif output_cog.tif

# 带 LZW 压缩和概览级别的 COG（推荐用于 Web 服务）
gdal_translate -of COG \
  -co COMPRESS=LZW \
  -co OVERVIEW_RESAMPLING=LANCZOS \
  -co BLOCKSIZE=512 \
  input.tif output_cog.tif

# 验证 COG
python -m cogeo_mosaic.utils validate output_cog.tif

# 按边界框裁剪栅格
gdalwarp -te 116.0 39.5 117.0 40.5 input.tif clipped.tif

# 使用矢量掩膜（Shapefile）裁剪栅格
gdalwarp -cutline boundary.shp -crop_to_cutline input.tif clipped.tif

# 合并多个栅格为一个
gdal_merge.py -o merged.tif input1.tif input2.tif

# 从 DEM 计算山体阴影
gdaldem hillshade dem.tif hillshade.tif -z 2 -az 315 -alt 45

# 从 DEM 计算坡度（单位：度）
gdaldem slope dem.tif slope.tif

# 栅格计算器：从波段计算 NDVI
gdal_calc.py -A nir.tif -B red.tif --outfile ndvi.tif \
  --calc="(A.astype(float)-B)/(A.astype(float)+B)" --type=Float32

# 栅格矢量化
gdal_polygonize.py classified.tif -f "GPKG" output.gpkg

# 将 NetCDF 转换为 GeoTIFF（特定子数据集）
gdal_translate NETCDF:"climate.nc":temperature output.tif

# 直接从 S3 读取栅格（通过 /vsicurl/ 访问 COG）
gdalinfo /vsicurl/https://example.com/data/imagery.tif
```

### OGR 关键命令（ogr2ogr）

```bash
# 获取矢量文件信息（摘要）
ogrinfo -al -so input.shp

# --- 格式转换 ---

# Shapefile 转 GeoJSON
ogr2ogr -f GeoJSON output.geojson input.shp

# GeoJSON 转 GeoPackage
ogr2ogr -f GPKG output.gpkg input.geojson

# Shapefile 转 GeoPackage（含重投影）
ogr2ogr -f GPKG -t_srs EPSG:4326 output.gpkg input.shp

# GeoJSON 转 FlatGeobuf（适合 Web 流式传输）
ogr2ogr -f FlatGeobuf output.fgb input.geojson

# 带经纬度列的 CSV 转 GeoPackage
ogr2ogr -f GPKG output.gpkg input.csv \
  -oo X_POSSIBLE_NAMES=longitude -oo Y_POSSIBLE_NAMES=latitude \
  -a_srs EPSG:4326

# GeoPackage 转 GeoParquet（GDAL 3.9+）
ogr2ogr -f Parquet output.parquet input.gpkg

# --- 对文件执行 SQL 查询 ---

# 使用 SQL 过滤要素
ogr2ogr -sql "SELECT * FROM input WHERE pop > 100000" output.gpkg input.gpkg

# 空间查询：选择边界框内的要素
ogr2ogr -spat 116.0 39.5 117.0 40.5 output.gpkg input.gpkg

# 使用 SQL 连接两个图层
ogr2ogr -sql "SELECT a.*, b.pop FROM layer1 a LEFT JOIN layer2 b ON a.id = b.id" \
  output.gpkg input.gpkg

# --- 裁剪与变换 ---

# 使用边界多边形裁剪矢量
ogr2ogr -clipsrc boundary.shp output.shp input.shp

# 矢量数据重投影
ogr2ogr -t_srs EPSG:3857 output.gpkg input.gpkg

# --- PostGIS 导入/导出 ---

# 将 Shapefile 导入 PostGIS
ogr2ogr -f PostgreSQL PG:"host=localhost dbname=mydb user=postgres" input.shp

# 将 PostGIS 表导出为 GeoJSON
ogr2ogr -f GeoJSON output.geojson \
  PG:"host=localhost dbname=mydb" -sql "SELECT * FROM cities"

# --- 性能优化技巧 ---

# 使用配置选项加速大文件操作
ogr2ogr -f GPKG output.gpkg input.geojson \
  --config OGR_SQLITE_SYNCHRONOUS OFF \
  --config OGR_SQLITE_CACHE 1024

# 直接从远程 URL 读取（HTTP/S3）
ogr2ogr -f GPKG local.gpkg /vsicurl/https://example.com/data.geojson
```

## Rasterio CLI

基于 Python 的栅格数据操作命令行工具，构建于 GDAL 之上，但提供更 Pythonic 的接口。属于 Mapbox/Rasterio 生态系统的一部分。

- **安装**：`pip install rasterio`（包含 `rio` CLI）
- **链接**：[rasterio.readthedocs.io](https://rasterio.readthedocs.io/)

```bash
# 获取栅格信息（JSON 输出）
rio info input.tif --indent 2

# 重投影到 EPSG:4326
rio warp input.tif output.tif --dst-crs EPSG:4326

# 按边界框裁剪
rio clip input.tif output.tif --bounds 116.0 39.5 117.0 40.5

# 计算 NDVI（波段 4 = NIR，波段 3 = Red）
rio calc "(- (read 1 4) (read 1 3)) / (+ (read 1 4) (read 1 3))" input.tif -o ndvi.tif

# 合并多个栅格
rio merge tile1.tif tile2.tif tile3.tif -o merged.tif

# 创建栅格概览（金字塔）
rio overview input.tif --resampling lanczos 2 4 8 16

# --- rio-cogeo：云优化 GeoTIFF 工具 ---
# 安装：pip install rio-cogeo

# 验证文件是否为有效 COG
rio cogeo validate input.tif

# 创建 Web 优化的 COG
rio cogeo create input.tif output_cog.tif --web-optimized --overview-level 5

# 使用指定压缩方式创建 COG
rio cogeo create input.tif output_cog.tif -p lzw --overview-resampling lanczos
```

## Fiona

Python 矢量数据命令行工具，是 Rasterio 的矢量对应工具。提供 `fio` 命令用于读取、转换和过滤矢量要素。

- **安装**：`pip install fiona`
- **链接**：[fiona.readthedocs.io](https://fiona.readthedocs.io/)

```bash
# 查看矢量文件元数据
fio info input.shp --indent 2

# 格式转换（基于管道的方式）
fio cat input.shp | fio load -f GeoJSON output.geojson

# 使用表达式过滤要素
fio cat input.shp --where "population > 50000" | fio load output.geojson

# 获取要素数量
fio cat input.shp | wc -l

# 在一个管道中重投影并转换
fio cat input.shp --dst-crs EPSG:4326 | fio load -f GPKG output.gpkg

# 输出 schema 信息
fio info input.shp --layer layername
```

## tippecanoe

从 GeoJSON 数据创建矢量瓦片集的工具。最初由 Mapbox 开发，现由 **Felt** 维护，新增了 **PMTiles** 输出支持 -- 一种单文件、云优化的矢量瓦片格式。

- **当前版本**：2.x（Felt 分支）
- **安装**：`brew install tippecanoe`（macOS）或从源码编译
- **链接**：[github.com/felt/tippecanoe](https://github.com/felt/tippecanoe)

```bash
# 从 GeoJSON 创建 MBTiles（自动缩放范围）
tippecanoe -o output.mbtiles -zg --drop-densest-as-needed input.geojson

# 创建 PMTiles（单文件云原生矢量瓦片）
tippecanoe -o output.pmtiles -zg --drop-densest-as-needed input.geojson

# 指定缩放范围（最小 2，最大 14）
tippecanoe -o output.pmtiles -Z2 -z14 input.geojson

# 在所有缩放级别保留所有要素（输出较大）
tippecanoe -o output.pmtiles -zg --no-feature-limit --no-tile-size-limit input.geojson

# 在一个瓦片集中包含多个图层
tippecanoe -o output.pmtiles \
  -L buildings:buildings.geojson \
  -L roads:roads.geojson \
  -L pois:pois.geojson

# 使用指定图层名称生成瓦片
tippecanoe -o output.pmtiles -l my_layer -zg input.geojson

# 低缩放级别合并（简化）要素，高缩放级别保留细节
tippecanoe -o output.pmtiles -zg \
  --coalesce-densest-as-needed \
  --extend-zooms-if-still-dropping \
  input.geojson
```

### PMTiles 工作流

PMTiles 是一种用于瓦片数据的单文件归档格式。可从任何静态主机（S3、CloudFlare R2、GitHub Pages）提供服务，无需瓦片服务器。

```bash
# 1. 从 GeoJSON 创建 PMTiles
tippecanoe -o buildings.pmtiles -zg --drop-densest-as-needed buildings.geojson

# 2. 上传到 S3（或任何静态主机）
aws s3 cp buildings.pmtiles s3://my-bucket/tiles/buildings.pmtiles \
  --content-type application/vnd.pmtiles

# 3. 使用 MapLibre GL JS 提供服务（客户端范围请求）
# 无需瓦片服务器 -- 浏览器直接从文件读取字节范围。
```

## PDAL（点数据抽象库）

点云（LiDAR）数据的 GDAL 等价工具。PDAL 以基于管线的架构读写 LAS、LAZ、EPT、COPC 等多种格式。

- **安装**：`conda install -c conda-forge pdal` 或 `brew install pdal`
- **链接**：[pdal.io](https://pdal.io)

```bash
# 获取 LAS 文件信息
pdal info input.las

# 将 LAS 转换为 LAZ（压缩）
pdal translate input.las output.laz

# 创建 COPC（云优化点云）文件
pdal translate input.las output.copc.laz --writers.copc.forward=all

# 管线：读取、过滤地面点、写入
cat <<'EOF' > ground_pipeline.json
{
  "pipeline": [
    "input.las",
    {
      "type": "filters.smrf",
      "comment": "简单形态学过滤器用于地面分类"
    },
    {
      "type": "filters.range",
      "limits": "Classification[2:2]",
      "comment": "仅保留地面点（类别 2）"
    },
    "ground_only.las"
  ]
}
EOF
pdal pipeline ground_pipeline.json

# 管线：读取、重投影、抽稀、写入
cat <<'EOF' > reproject_pipeline.json
{
  "pipeline": [
    "input.las",
    {
      "type": "filters.reprojection",
      "in_srs": "EPSG:32633",
      "out_srs": "EPSG:4326"
    },
    {
      "type": "filters.sample",
      "radius": 1.0,
      "comment": "抽稀至每 1 米半径约 1 个点"
    },
    "output_thinned.laz"
  ]
}
EOF
pdal pipeline reproject_pipeline.json

# 从点云生成 DEM（栅格）
pdal translate input.las dem.tif \
  --writers.gdal.resolution=1.0 \
  --writers.gdal.output_type=mean

# 合并多个 LAS 文件
pdal merge file1.las file2.las file3.las merged.las

# 使用 HAG 过滤器计算地面以上高度
cat <<'EOF' > hag_pipeline.json
{
  "pipeline": [
    "classified.las",
    { "type": "filters.hag_nn" },
    {
      "type": "filters.range",
      "limits": "HeightAboveGround[2:]",
      "comment": "仅保留地面以上 >= 2m 的点（植被/建筑物）"
    },
    "above_ground.las"
  ]
}
EOF
pdal pipeline hag_pipeline.json
```

## 其他命令行工具

| 工具 | 用途 | 安装 | 语言 | 说明 |
|------|------|------|------|------|
| `mapshaper` | 矢量简化、格式转换、融合 | `npm install -g mapshaper` | JavaScript | 出色的拓扑感知简化 |
| `geojson-merge` | 合并 GeoJSON 文件 | `npm install -g geojson-merge` | JavaScript | 简单的合并工具 |
| `togeojson` | KML/GPX 转 GeoJSON | `npm install -g @mapbox/togeojson` | JavaScript | Mapbox 工具链的一部分 |
| `csvkit` | CSV 处理、对 CSV 执行 SQL | `pip install csvkit` | Python | 适用于地理编码准备和数据清洗 |
| `sqlite-utils` | SQLite/SpatiaLite 操作 | `pip install sqlite-utils` | Python | 创建、查询和管理空间 SQLite 数据库 |
| `pdal` | 点云（LiDAR）处理 | `conda install -c conda-forge pdal` | C++ | 基于管线；LAS、LAZ、COPC、EPT 格式 |
| `las2las` | LAS/LAZ 文件转换和过滤 | LAStools 的一部分 | C++ | 非商业用途免费 |
| `proj` | 坐标变换 | `apt install proj-bin` | C | `cs2cs` 用于批量坐标变换 |
| `osmium` | OpenStreetMap 数据处理 | `apt install osmium-tool` | C++ | 过滤、合并、提取 OSM PBF/XML 文件 |
| `rio-cogeo` | COG 创建和验证 | `pip install rio-cogeo` | Python | 基于 Rasterio 的专用 COG 工具 |
| `stac-cli` | 浏览和搜索 STAC 目录 | `pip install pystac-client[cli]` | Python | 查询 Earth Search、Planetary Computer 等 |
| `duckdb` | 对空间文件执行 SQL 分析 | `brew install duckdb` 或 `pip install duckdb` | C++ | 原生读取 GeoParquet、GeoJSON、Shapefile |
| `pmtiles` | 检查和服务 PMTiles 档案 | `go install github.com/protomaps/go-pmtiles` | Go | PMTiles 生态的 CLI 工具 |

## 推荐工作流

### Shapefile 转 Web 就绪矢量瓦片

```bash
# 1. 将 Shapefile 转换为 GeoJSON（重投影到 WGS 84）
ogr2ogr -f GeoJSON -t_srs EPSG:4326 buildings.geojson buildings.shp

# 2. 需要时进行简化（mapshaper）
mapshaper buildings.geojson -simplify 50% -o simplified.geojson

# 3. 生成 PMTiles
tippecanoe -o buildings.pmtiles -zg --drop-densest-as-needed simplified.geojson

# 4. 上传到静态托管
aws s3 cp buildings.pmtiles s3://my-bucket/tiles/
```

### 卫星影像转云优化 GeoTIFF

```bash
# 1. 镶嵌各个场景
gdalbuildvrt mosaic.vrt scene_*.tif

# 2. 重投影到 Web 墨卡托
gdalwarp -t_srs EPSG:3857 -r bilinear mosaic.vrt reprojected.tif

# 3. 创建带压缩的 COG
gdal_translate -of COG -co COMPRESS=DEFLATE -co BLOCKSIZE=512 reprojected.tif final_cog.tif

# 4. 验证
rio cogeo validate final_cog.tif
```

### LiDAR 转 DEM

```bash
# 1. 分类地面点
pdal translate input.laz classified.laz --filter smrf

# 2. 提取仅地面点并生成 DEM
pdal translate classified.laz dem.tif \
  --readers.las.filename=classified.laz \
  --writers.gdal.resolution=0.5 \
  --writers.gdal.output_type=idw

# 3. 生成山体阴影用于可视化
gdaldem hillshade dem.tif hillshade.tif -z 2 -az 315 -alt 45

# 4. 打包为 COG
gdal_translate -of COG -co COMPRESS=LZW dem.tif dem_cog.tif
```
