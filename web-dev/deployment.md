# 部署

将 GIS 应用从开发环境部署到生产环境涉及容器化、基础设施选择、CI/CD 管线和监控。本指南涵盖从简单 Docker 设置到可扩展云架构的部署策略。

> **快速推荐**
> - **最便宜部署:** PMTiles 放在 Cloudflare R2 + 前端放在 Vercel/Netlify
> - **全栈本地开发:** Docker Compose（PostGIS + Martin + 前端）
> - **生产小团队:** Docker Compose 部署在 $20/月 VPS 上
> - **大规模生产:** Kubernetes 配合托管 PostGIS（RDS/Cloud SQL）
> - **Serverless 栅格:** Lambda + TiTiler + S3 COG

---

## Docker GIS 技术栈

Docker 通过将每个服务与其依赖打包在一起，简化了 GIS 技术栈的部署。

### 常用 GIS Docker 镜像

| 镜像 | 用途 | 基础 |
|------|------|------|
| `postgis/postgis` | PostgreSQL + PostGIS | Debian |
| `kartoza/geoserver` | GeoServer 含插件 | Ubuntu |
| `ghcr.io/maplibre/martin` | Martin 瓦片服务器 | Alpine |
| `pramsey/pg_tileserv` | pg_tileserv | Alpine |
| `pelias/api` | Pelias 地理编码 API | Node |
| `osrm/osrm-backend` | OSRM 路由引擎 | Debian |

### Docker Compose 示例

```yaml
version: '3.8'
services:
  postgis:
    image: postgis/postgis:16-3.4
    environment:
      POSTGRES_DB: gisdb
      POSTGRES_USER: gisuser
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - pgdata:/var/lib/postgresql/data
    ports:
      - "5432:5432"

  martin:
    image: ghcr.io/maplibre/martin
    environment:
      DATABASE_URL: postgresql://gisuser:${DB_PASSWORD}@postgis/gisdb
    ports:
      - "3000:3000"
    depends_on:
      - postgis

  frontend:
    build: ./frontend
    ports:
      - "8080:80"

volumes:
  pgdata:
```

### 完整 Docker Compose: PostGIS + Martin + 前端 + GeoServer

```yaml
version: '3.8'
services:
  postgis:
    image: postgis/postgis:16-3.4
    environment:
      POSTGRES_DB: gisdb
      POSTGRES_USER: gisuser
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - pgdata:/var/lib/postgresql/data
    ports:
      - "5432:5432"

  martin:
    image: ghcr.io/maplibre/martin
    environment:
      DATABASE_URL: postgresql://gisuser:${DB_PASSWORD}@postgis/gisdb
    ports:
      - "3000:3000"
    depends_on:
      - postgis

  geoserver:
    image: kartoza/geoserver:2.24.1
    environment:
      GEOSERVER_ADMIN_PASSWORD: ${GS_PASSWORD}
    ports:
      - "8080:8080"
    volumes:
      - gs_data:/opt/geoserver/data_dir

  osrm:
    image: osrm/osrm-backend
    command: osrm-routed --algorithm mld /data/map.osrm
    volumes:
      - ./osrm-data:/data
    ports:
      - "5001:5000"

  frontend:
    build: ./frontend
    ports:
      - "80:80"
    depends_on:
      - martin

volumes:
  pgdata:
  gs_data:
```

---

## Kubernetes / 云部署

适用于需要高可用和自动扩展的生产工作负载。

### 架构

```
┌─────────────────────────────────────────────┐
│  Kubernetes 集群                             │
│                                             │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐ │
│  │ 前端     │  │  瓦片    │  │  API     │ │
│  │ Deployment│  │  服务器  │  │  服务器  │ │
│  │ (3 pods) │  │ (3 pods) │  │ (3 pods) │ │
│  └─────┬─────┘  └─────┬────┘  └─────┬────┘ │
│        │              │             │       │
│  ┌─────▼──────────────▼─────────────▼────┐  │
│  │          Ingress / 负载均衡器          │  │
│  └───────────────────────────────────────┘  │
│                                             │
│  ┌──────────────────┐  ┌────────────────┐  │
│  │ PostGIS StatefulSet│  │  Redis 缓存   │  │
│  │ (主+副本)         │  │  (3 pods)     │  │
│  └──────────────────┘  └────────────────┘  │
└─────────────────────────────────────────────┘
```

### 云服务商选项

| 服务商 | 托管数据库 | 对象存储 | CDN | 计算 |
|--------|-----------|---------|-----|------|
| AWS | RDS for PostgreSQL | S3 | CloudFront | ECS / EKS |
| GCP | Cloud SQL | GCS | Cloud CDN | GKE / Cloud Run |
| Azure | Azure Database | Blob Storage | Azure CDN | AKS / Container Apps |

### Terraform 示例（AWS RDS + ECS）

```hcl
resource "aws_db_instance" "postgis" {
  engine               = "postgres"
  engine_version       = "16"
  instance_class       = "db.t3.medium"
  allocated_storage    = 100
  db_name              = "gisdb"
  username             = var.db_user
  password             = var.db_password
  publicly_accessible  = false
}

resource "aws_ecs_service" "martin" {
  name            = "martin-tiles"
  cluster         = aws_ecs_cluster.main.id
  task_definition = aws_ecs_task_definition.martin.arn
  desired_count   = 2
  launch_type     = "FARGATE"
}
```

---

## Serverless GIS

Serverless 架构最小化基础设施管理，空闲时可缩容到零。

### Lambda + S3 COG

使用 Serverless 计算从 S3 上的云优化 GeoTIFF 提供栅格数据。

```
客户端  ──▶  API Gateway  ──▶  Lambda (TiTiler)  ──▶  S3 (COG 文件)
```

- **优点**: 缩容到零，按请求付费，无需服务器管理
- **缺点**: 冷启动，执行时间限制，调试复杂

### Cloud Functions + GeoParquet

从云存储上的 GeoParquet 文件处理矢量数据。

### Serverless 用例

| 用例 | 架构 | 成本模型 |
|------|------|---------|
| 栅格瓦片服务 | Lambda + S3 COG + TiTiler | 低（按请求付费） |
| 矢量瓦片服务 | CDN + PMTiles | 极低（存储 + CDN） |
| 地理编码 API | Cloud Function + Pelias | 低-中等 |
| 地理处理任务 | Step Functions + Lambda | 不定 |

### PMTiles 部署到 Cloudflare R2（最便宜方案）

Cloudflare R2 提供免费出站流量，非常适合全球 PMTiles 服务。

**设置步骤:**
1. 在 Cloudflare 面板中创建 R2 存储桶
2. 上传 `.pmtiles` 文件
3. 设置 CORS 头: `Access-Control-Allow-Origin: *`
4. 启用公共访问或使用 Worker 进行自定义路由
5. 在 MapLibre 中使用 PMTiles JS 库通过 range request 读取瓦片

**成本:** 大多数用例免费（10 GB 免费存储，无出站费用）。

### Vercel/Netlify 前端 + CDN 瓦片

将前端（Next.js, Vite, SvelteKit）部署到 Vercel 或 Netlify。从 R2/S3 提供瓦片。

```
前端 (Vercel)  -->  瓦片源 (R2/S3 PMTiles)
     |                       |
     v                       v
  Next.js 应用          Range requests
  SSR/SSG              无需服务器
  API 路由             全球 CDN
```

---

## 静态地图托管

最简单、最便宜的部署方式：预生成瓦片并托管在静态基础设施上。

### PMTiles + CDN

PMTiles 是一种单文件瓦片归档格式，支持 HTTP range request，非常适合静态托管。

```
┌──────────┐     Range Requests     ┌──────────┐
│  浏览器   │  ───────────────────▶  │  CDN /   │
│ (MapLibre │                        │  S3      │
│  + pmtiles│                        │ (.pmtiles│
│  protocol)│  ◀───────────────────  │  文件)   │
└──────────┘     瓦片字节           └──────────┘
```

**步骤:**
1. 使用 tippecanoe 生成 PMTiles: `tippecanoe -o tiles.pmtiles input.geojson`
2. 上传到 S3 / GCS / R2 并设置 CORS 头
3. 在 MapLibre 中使用 pmtiles 协议指向 PMTiles URL

- **优点**: 无服务器，无数据库，极其便宜，通过 CDN 全球加速
- **缺点**: 仅静态数据，更新时需重新生成

### 静态托管服务商

| 服务商 | 免费层 | 最佳适用 |
|--------|-------|---------|
| Cloudflare R2 | 10 GB 存储，免费出站 | PMTiles，静态资源 |
| AWS S3 + CloudFront | 5 GB 存储 | 功能齐全的 CDN |
| GitHub Pages | 1 GB 存储 | 小型演示，原型 |
| Netlify / Vercel | 100 GB 带宽 | 前端 + PMTiles |


---

## GIS 项目 CI/CD

### 管线阶段

```
代码提交  ──▶  检查/测试  ──▶  构建  ──▶  部署  ──▶  验证
                  │              │          │          │
              单元测试        Docker     暂存环境   冒烟测试
              代码检查        镜像       然后生产   瓦片检查
              类型检查        瓦片生成               API 健康
```

### GIS 特定 CI 检查

- 验证 GeoJSON 模式和几何有效性
- 对 PostGIS 测试数据库运行空间查询测试
- 检查瓦片生成输出（大小、缩放级别、覆盖范围）
- 验证数据源间的 CRS 一致性
- 检查地图样式（MapLibre 样式规范验证）

### GitHub Actions 工作流示例

```yaml
name: GIS CI/CD
on: [push]
jobs:
  test-and-deploy:
    runs-on: ubuntu-latest
    services:
      postgis:
        image: postgis/postgis:16-3.4
        env:
          POSTGRES_DB: testdb
          POSTGRES_PASSWORD: testpass
        ports:
          - 5432:5432
    steps:
      - uses: actions/checkout@v4
      - name: 运行空间测试
        run: |
          pip install geopandas pytest sqlalchemy geoalchemy2
          pytest tests/
      - name: 构建前端
        run: cd frontend && npm ci && npm run build
      - name: 部署到 Vercel
        if: github.ref == 'refs/heads/main'
        run: npx vercel --prod --token=${{ secrets.VERCEL_TOKEN }}
```

---

## 监控与可观测性

### 关键指标

| 指标 | 目标 | 工具 |
|------|------|------|
| 瓦片响应时间 (p95) | 缓存 < 200ms，未缓存 < 1s | Prometheus + Grafana |
| API 响应时间 (p95) | < 500ms | Prometheus + Grafana |
| 错误率 | < 1% | Sentry, Datadog |
| 数据库连接池使用率 | < 80% | pg_stat_activity |
| 瓦片缓存命中率 | > 90% | CDN 分析 |
| 前端 FPS | 交互时 > 30fps | 真实用户监控 |

### 日志

- 带请求元数据（bbox, zoom, layer）的结构化 JSON 日志
- PostGIS 慢查询日志（`log_min_duration_statement`）
- 带响应大小的瓦片服务器访问日志


---

## 成本优化技巧

- **使用 PMTiles + CDN** 替代运行瓦片服务器处理静态数据
- **正确调整容器大小**: PostGIS 需要内存；瓦片服务器需要 CPU
- **积极缓存**: 瓦片很少变化，设置长 Cache-Control 头
- **使用竞价/抢占实例** 用于批量地理处理
- **压缩一切**: COG 用 ZSTD，矢量瓦片用 gzip/brotli
- **缩容到零**: 对不频繁的工作负载使用 Serverless
- **监控出站流量**: CDN 出站成本可能出乎意料；使用 Cloudflare R2 免费出站

---

## 部署比较

| 方案 | 复杂度 | 成本 | 扩展性 | 最佳适用 |
|------|-------|------|-------|---------|
| Docker Compose（单服务器） | 低 | 低 | 有限 | 小团队，开发/暂存 |
| Kubernetes | 高 | 中-高 | 高 | 企业，多服务 |
| Serverless（Lambda + S3） | 中等 | 低-不定 | 自动 | 突发工作负载 |
| 静态（PMTiles + CDN） | 极低 | 极低 | 全球 | 静态瓦片数据集 |
| 托管服务（Mapbox, CARTO） | 低 | 高 | 高 | 快速上市 |

### 不同规模成本估算

| 方案 | 1K 用户/天 | 1 万用户/天 | 10 万用户/天 |
|---|---|---|---|
| Docker Compose (VPS) | $10-20/月 | $40-80/月 | 不推荐 |
| Kubernetes（云） | $100-200/月 | $200-500/月 | $500-2000/月 |
| Serverless (Lambda) | $5-15/月 | $30-100/月 | $200-800/月 |
| 静态（PMTiles + CDN） | $0-5/月 | $5-15/月 | $15-50/月 |
| 托管服务（Mapbox/CARTO） | $0-100/月 | $200-500/月 | $1000-5000/月 |
