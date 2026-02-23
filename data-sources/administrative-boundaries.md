# 行政区划

权威和社区来源的边界数据集，涵盖各级别的国家、区域和行政区划。

> **快速推荐**
> - **前沿方案**: [geoBoundaries](https://www.geoboundaries.org) -- 最全面的开放许可全球边界数据集（CC BY 4.0）
> - **最佳免费**: [GADM v4.1](https://gadm.org) -- 最深的行政区划层级（最多 5 级），广泛用于研究
> - **最快上手**: [Natural Earth](https://naturalearthdata.com) -- 即时下载，多比例尺，公有领域

## 全球数据集

覆盖多级行政区划的全球行政边界数据集。

| 数据集 | 覆盖范围 | 层级 | 格式 | 许可证 | URL | 标签 |
|--------|----------|------|------|--------|-----|------|
| GADM v4.1 | 全球 | 0-5（国家到村级） | SHP、GPKG、GeoJSON、KMZ、R (sp/sf) | 仅非商业用途 | [gadm.org](https://gadm.org) | 免费 / 实用 |
| Natural Earth | 全球 | 0-1（国家、省/州） | SHP、GeoJSON、GeoPackage | 公有领域 | [naturalearthdata.com](https://naturalearthdata.com) | 免费 / 实用 |
| geoBoundaries v6 | 全球 | 0-5（因国家而异） | SHP、GeoJSON | CC BY 4.0（开放） | [geoboundaries.org](https://www.geoboundaries.org) | 免费 / 前沿 |
| Overture Maps Divisions | 全球 | 行政层级体系 | GeoParquet | 多种（ODbL 为基础） | [overturemaps.org](https://overturemaps.org) | 免费 / 前沿 |
| OpenStreetMap Boundaries | 全球 | 不定（admin_level 2-11） | PBF、GeoJSON | ODbL | [osm-boundaries.com](https://osm-boundaries.com) | 免费 |
| UN SALB（联合国二级行政边界） | 全球 | 0-2 | SHP | 非商业免费 | [salb.un.org](https://salb.un.org) | 免费 |
| LSIB（美国国务院大比例尺国际边界） | 全球 | 0（仅国家） | SHP | 公有领域 | [geonode.state.gov](https://geonode.state.gov) | 免费 |
| World Bank Boundaries | 全球 | 0-2 | SHP、GeoJSON | CC BY 4.0 | [datacatalog.worldbank.org](https://datacatalog.worldbank.org) | 免费 |
| OCHA 行政边界 (CODs) | 人道主义重点（180+ 国家） | 0-4 | SHP、GeoJSON | 多种 (HDX) | [data.humdata.org](https://data.humdata.org) | 免费 / 实用 |
| FAO GAUL（via GEE） | 全球 | 0-2 | FeatureCollection | 开放 | [GEE Catalog](https://developers.google.com/earth-engine/datasets/catalog/FAO_GAUL_2015_level0) | 免费 |

## 各国专用门户

提供权威边界数据的国家测绘机构和统计部门。

| 国家 | 机构 | 可用层级 | 格式 | 许可证 | URL |
|------|------|----------|------|--------|-----|
| 美国 | US Census Bureau | 州、县、普查区、街区组、街区 | SHP、GeoJSON、KML | 公有领域 | [census.gov/geographies](https://www.census.gov/geographies) |
| 英国 | ONS / Ordnance Survey | 国家、区域、地方当局、选区、LSOA、MSOA | GeoPackage、SHP、GeoJSON | OGL v3 | [geoportal.statistics.gov.uk](https://geoportal.statistics.gov.uk) |
| 加拿大 | Statistics Canada | 省、普查区、CSD、DA | SHP、GeoJSON | Open Government License | [statcan.gc.ca](https://www12.statcan.gc.ca) |
| 澳大利亚 | ABS | 州、SA4、SA3、SA2、SA1、LGA | SHP、GeoJSON、GeoPackage | CC BY 4.0 | [abs.gov.au](https://www.abs.gov.au) |
| 中国 | NGCC / 自然资源部 | 省、市、县 | SHP | 政府许可 | [ngcc.cn](https://www.ngcc.cn)、[webmap.cn](https://www.webmap.cn) |
| 印度 | Survey of India | 邦、区、塔鲁卡、村 | SHP | 政府（受限） | [surveyofindia.gov.in](https://surveyofindia.gov.in) |
| 日本 | GSI（国土地理院） | 都道府县、市区町村 | SHP、GeoJSON、Vector Tiles | CC BY 4.0 | [gsi.go.jp](https://www.gsi.go.jp) |
| 德国 | BKG（联邦制图局） | 联邦州、县、市镇 | SHP、GML、GeoPackage | dl-de/by-2-0 | [gdz.bkg.bund.de](https://gdz.bkg.bund.de) |
| 法国 | IGN (Admin Express) | 大区、省、市镇 | SHP、GeoJSON、GeoPackage | Open License 2.0 | [ign.fr](https://www.ign.fr) |
| 巴西 | IBGE | 州、市、普查区 | SHP、GeoJSON | 免费 | [ibge.gov.br](https://www.ibge.gov.br) |
| 韩国 | KOSTAT / NGII | 道、市/郡、邑/面/洞 | SHP | 政府 | [kostat.go.kr](https://kostat.go.kr) |
| 墨西哥 | INEGI | 州、市、地方 | SHP | 免费 | [inegi.org.mx](https://www.inegi.org.mx) |

## 标准与格式

处理行政区划数据时的常用标准、编码体系和最佳实践。

- **ISO 3166**: 国家代码（3166-1 alpha-2/3）和行政区划代码（3166-2）的国际标准。用于唯一标识。
- **HASC 编码**: 跨国多级行政区划的层级编码。
- **NUTS**: 欧盟/欧统局使用的地域统计单元命名法（NUTS 0-3 级）。欧盟空间分析的标准。
- **GeoJSON-T**: 用于边界变更追踪的时间扩展 -- 适用于历史分析。
- **拓扑**: 使用 TopoJSON 或带拓扑规则的 GeoPackage 处理共享边界，以减小文件大小并确保一致性。
- **综合取舍**: 根据地图比例尺选择合适的简化级别。使用 Mapshaper (`mapshaper.org`) 进行交互式简化。
- **坐标参考系**: 确保边界数据与项目 CRS 一致。行政边界通常使用 WGS-84 (EPSG:4326)。
- **GeoParquet**: 对于大型边界数据集，GeoParquet 提供快速分析查询。Overture Maps Divisions 已使用此格式。
- **STAC 用于边界数据**: 部分提供商（如 Microsoft Planetary Computer）通过 STAC 目录提供边界数据，支持程序化发现。
