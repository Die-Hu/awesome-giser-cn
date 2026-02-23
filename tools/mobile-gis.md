# 移动端 GIS

用于智能手机和平板电脑上野外数据采集、GPS 导航和测量的移动应用。

> **快速推荐**
> - :trophy: **最先进**：[QField 3.x](https://qfield.org) --- QGIS 用户的最佳移动 GIS；完整离线支持，3.0 版新增 iOS 支持，云同步
> - :moneybag: **最佳免费选择**：[KoBoToolbox](https://www.kobotoolbox.org) --- 人道主义和研究用途完全免费；强大的表单构建器，支持地理功能
> - :zap: **最快上手**：[Mergin Maps](https://merginmaps.com) --- 安装应用、打开共享项目、5 分钟内开始采集数据

## 对比表

| 工具 | 类型 | 费用 | 平台 | 离线 | 后端 | 最新版本 | 最适合 |
|------|------|------|------|------|------|---------|--------|
| QField | 野外采集 | 免费 | Android、iOS | 是 | QFieldCloud / QGIS | 3.4 | QGIS 用户、结构化野外调查 |
| Mergin Maps | 野外采集 | 免费增值 | Android、iOS | 是 | Mergin Cloud / QGIS | 2024.x | 团队协作、差异同步 |
| SW Maps | 野外采集 | 免费 | Android | 是 | 独立运行 | 4.x | 轻量级 GIS 野外制图 |
| ArcGIS Field Maps | 野外采集 | 订阅制 | Android、iOS | 是 | ArcGIS Online/Enterprise | 2024.x | Esri 生态系统、企业 |
| KoBoToolbox | 调查/表单 | 免费 | Android、iOS（Web） | 是 | KoBoToolbox 服务器 | 2024 | 人道主义、研究调查 |
| ODK Collect | 调查/表单 | 免费 | Android | 是 | ODK Central | 2024.x | 人道主义、自定义表单逻辑 |
| Epicollect5 | 调查/表单 | 免费 | Android、iOS | 是 | Epicollect5 服务器 | 5.x | 小型研究项目、公民科学 |

## 野外采集

专为在野外采集和编辑空间数据而设计的应用，具有基于地图的界面。

### QField

QGIS 的移动端伴侣，允许在移动设备上直接使用 QGIS 项目。QField **3.x** 带来了 iOS 支持、重新设计的草图工具、改进的相机和传感器集成，以及通过 QFieldCloud 进行的基于云的项目管理。

- **当前版本**：3.4
- **平台**：Android、iOS（自 QField 3.0 起）
- **离线**：完整离线功能，支持本地底图、矢量图层和栅格瓦片
- **同步**：QFieldCloud 用于项目同步、冲突解决和团队管理
- **功能**：带精度指示器的 GPS 追踪、带地理标记的相机集成、带约束和默认值的属性表单、地图草图绘制、条码/二维码扫描、Sketcher 工具、通过蓝牙连接外部 GNSS 接收器
- **工作流**：在 QGIS 桌面端设计项目（样式、表单、关联），使用 QFieldSync 插件打包，部署到 QField 进行野外工作，通过 QFieldCloud 同步回变更
- **3.x 新特性**：iOS 原生支持、基于云的项目管理、更新的草图工具、改进的导航和位置追踪、NFC 标签读取、更好的关联和值映射处理
- **链接**：[qfield.org](https://qfield.org) | [QFieldCloud](https://qfield.cloud)

### Mergin Maps

协作式野外数据采集平台，与 QGIS 无缝集成。Mergin Maps（前身为 Lutra Consulting 的 Input 应用）提供最佳的差异同步系统，用于基于团队的野外工作。

- **当前版本**：2024.x
- **平台**：Android、iOS
- **离线**：完整离线支持，差异同步（仅同步变更的要素，而非整个数据集）
- **同步**：Mergin Maps Cloud，自动冲突解决；可用自托管社区版
- **功能**：带地理标记的照片拍摄、草图绘制、属性表单、GPS 追踪、线/面要素的流式数字化、外部 GNSS 支持
- **免费层级**：100 MB 存储，个人 1 个项目
- **付费计划**：团队版每月 29 欧元起（5 GB 存储，不限项目数）
- **链接**：[merginmaps.com](https://merginmaps.com) | [GitHub](https://github.com/MerginMaps)

### SW Maps

轻量级 GIS 野外制图应用，支持外部 GPS 接收器和常见 GIS 格式。

- **当前版本**：4.x
- **平台**：Android
- **离线**：离线底图（MBTiles、TPK）和矢量图层
- **功能**：支持 Shapefile、KML、GeoJSON、GeoPackage；支持外部 GNSS 接收器（蓝牙和 USB）；实时 NTRIP 改正；多坐标系显示
- **费用**：免费，含可选专业功能
- **链接**：[Play Store](https://play.google.com/store/apps/details?id=np.com.softwel.swmaps)

### ArcGIS Field Maps

Esri 的统一野外数据采集应用，替代 Collector 和 Explorer。

- **当前版本**：2024.x
- **平台**：Android、iOS
- **离线**：离线区域和地图包，重新连接时自动同步
- **同步**：与 ArcGIS Online 或 Enterprise 实时同步
- **功能**：带条件可见性的智能表单、用于劳动力管理的位置追踪、支持楼层感知地图的室内制图、增强现实测量、高精度 GNSS 集成
- **要求**：ArcGIS Online 或 Enterprise 订阅（Creator 及以上许可）
- **链接**：[esri.com/en-us/arcgis/products/arcgis-field-maps](https://www.esri.com/en-us/arcgis/products/arcgis-field-maps/overview)

## 调查与表单采集

### KoBoToolbox

免费开源的野外数据采集工具，广泛应用于人道主义、发展和学术研究领域。原生支持地理问题（GPS 点、线、面）。

- **当前版本**：2024
- **平台**：Android（KoboCollect）、iOS/Web（Enketo Web 表单）
- **离线**：KoboCollect 完整离线支持；Enketo Web 表单可通过 Service Worker 离线工作
- **功能**：拖放式表单构建器、GPS 点/轨迹/多边形问题、照片/音频/视频采集、跳转逻辑和验证、级联选择列表、重复组、多语言表单
- **后端**：免费托管服务器位于 kobo.humanitarianresponse.info（联合国 OCHA）或 kf.kobotoolbox.org；可自托管
- **数据导出**：CSV、XLS、KML、GeoJSON、SPSS；REST API 用于编程访问
- **费用**：人道主义和研究用途完全免费；大规模商业使用有企业计划
- **链接**：[kobotoolbox.org](https://www.kobotoolbox.org) | [GitHub](https://github.com/kobotoolbox)

### ODK Collect

Open Data Kit -- 基础性的开源移动数据采集平台。KoBoToolbox 基于 ODK 标准（XLSForm/XForm）构建。

- **当前版本**：2024.x
- **平台**：Android
- **离线**：完整离线支持
- **后端**：ODK Central（自托管或云端）；兼容 ODK 标准的服务器
- **功能**：XLSForm 标准用于表单设计，GPS、照片、音频、条码等。支持复杂表单逻辑、多语言和加密提交
- **链接**：[getodk.org](https://getodk.org) | [ODK Central](https://docs.getodk.org/central-intro/)

## 导航

适用于 GIS 野外工作的 GPS 导航和户外制图应用。

| 应用 | 平台 | 离线地图 | 自定义图层 | 费用 | 说明 |
|------|------|---------|-----------|------|------|
| OsmAnd | Android、iOS | 是（OSM） | GPX、KML、GeoJSON | 免费 / 付费 | 最佳基于 OSM 的导航 |
| Locus Map | Android | 是（OSM、自定义） | SHP、GPX、KML、MBTiles | 免费 / 付费 | 功能丰富的户外导航 |
| Avenza Maps | Android、iOS | 是（GeoPDF、GeoTIFF） | 自定义地理参考地图 | 免费 / 付费 | 最适合自定义纸质地图数字化 |
| Gaia GPS | Android、iOS | 是（多提供商） | GPX、KML | 订阅（$40/年） | 徒步、野外导航 |
| OruxMaps | Android | 是（多提供商） | GPX、KML、GeoTIFF | 免费 | 高度可定制、离线路径规划 |

## 测量工具

专用于土地测量、GNSS 数据采集和精密测量的工具。

| 工具 | 平台 | GNSS 支持 | RTK | 导出格式 | 费用 |
|------|------|----------|-----|---------|------|
| Emlid Flow | Android、iOS | Emlid Reach RS3/RX | 是（NTRIP） | CSV、GeoJSON、DXF、SHP、RINEX | 免费（需 Emlid 硬件） |
| Lefebure NTRIP Client | Android | 外部接收器 | 是（NTRIP 中继） | NMEA | 免费 |
| GPS Test | Android | 内置 GPS/GLONASS/Galileo | 否 | 不适用 | 免费 |
| MapIt GIS | Android | 内置 + 外部 | 通过 NTRIP | SHP、KML、DXF、CSV | 免费 / 付费 |
| Field Genius | Android | 多种接收器（Topcon、Leica 等） | 是 | DXF、CSV、测量格式 | 付费 |
| Tersus Survey | Android、iOS | Tersus GNSS 接收器 | 是 | CSV、DXF、SHP | 免费（需 Tersus 硬件） |

## 移动端 GIS 野外工作技巧

- **离线准备**：出发前务必下载底图和项目数据。使用 MBTiles 或 GeoPackage 作为离线底图。部署前在离线环境下测试项目。
- **电池管理**：GPS 使用会快速消耗电量。携带移动电源（推荐 10,000+ mAh）。降低屏幕亮度，关闭不使用的应用。
- **外部 GNSS**：如需亚米级精度，使用外部蓝牙 GNSS 接收器（如 Emlid Reach RS3、Bad Elf Flex、Trimble R2）。QField、Mergin Maps 和 SW Maps 均支持外部接收器。
- **数据备份**：定期将数据同步到云端；不要仅依赖设备存储。QFieldCloud 和 Mergin Cloud 提供自动同步和冲突解决。
- **表单设计**：预配置属性表单，包含下拉列表、默认值和约束条件，以减少野外输入错误。QField 和 Mergin Maps 均遵循 QGIS 表单配置。
- **坐标系统**：确认项目坐标系与 GPS 接收器输出一致。大多数移动应用默认使用 WGS 84（EPSG:4326）。
- **防水保护**：在潮湿环境下使用防水手机壳或三防平板。电容触控笔在大多数触摸屏上即使戴着手套也能使用。
- **照片记录**：启用相机拍照的地理标记。在每个调查点的四个方向拍照以提供背景信息。
