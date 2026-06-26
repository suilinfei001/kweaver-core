# KWeaver Core Docker Compose 部署改造预研文档

## 1. 背景与目标

### 1.1 现状分析
KWeaver Core 当前采用 **Kubernetes + Helm** 部署架构，包含 20+ 微服务：
- 使用 Helm Chart 管理所有服务
- 通过 Ingress Controller 实现外部访问
- 使用 Kubernetes Service 进行服务发现
- 使用 PVC 进行持久化存储

### 1.2 改造目标
将部署方式从 K8s 迁移到 **Docker Compose**，实现：
- 简化的本地开发体验
- Windows 桌面应用可行性
- 降低部署复杂度和资源需求
- 更适合小规模团队使用

---

## 2. 当前架构分析

### 2.1 K8s 部署服务清单 (v0.8.0)

| 服务 | Chart | 端口 | 用途 | 优先级 |
|------|-------|------|------|--------|
| **bkn-backend** | bkn-backend | 13014 | 知识网络后端 | **核心** |
| **ontology-query** | ontology-query | 13018 | 本体查询 | **核心** |
| **agent-backend** | agent-backend | 30777/78/90 | Agent工厂/执行器/记忆 | **核心** |
| **agent-retrieval** | agent-retrieval | 30779 | Agent检索 | **核心** |
| **agent-operator-integration** | agent-operator-integration | 9000 | Agent操作符集成 | **核心** |
| vega-backend | vega-backend | 13014 | 数据后端 | 中 |
| dataflow | dataflow | 8680 | 数据流程 | 中 |
| doc-convert | doc-convert | 3000/9998 | 文档转换 | 低 |
| coderunner | coderunner | 8680 | 代码运行 | 低 |
| sandbox | sandbox | 8000 | 沙箱环境 | 低 |
| mf-model-api | mf-model-api | 9898 | 模型API | 中 |
| mf-model-manager | mf-model-manager | 9898 | 模型管理 | 中 |
| oss-gateway-backend | oss-gateway-backend | 9000 | OSS网关 | 低 |
| agent-observability | agent-observability | 13031 | 可观测性 | 低 |
| kafka-connect | kafka-connect | 8083 | Kafka连接 | 低 |

### 2.2 基础设施依赖

| 服务 | K8s Service | Docker Compose 等效 | 优先级 |
|------|-------------|-------------------|--------|
| MariaDB | mariadb-*.resource.svc.cluster.local | mariadb | **必须** |
| OpenSearch/Qdrant | opensearch-*.resource.svc.cluster.local | qdrant | **必须** |
| Redis | proton-redis-*.resource.svc.cluster.local | redis | **必须** |
| Kafka/NSQ | kafka-headless.resource.svc.cluster.local | kafka/nats | 可选 |

### 2.3 现有 Docker Compose 资源

| 路径 | 状态 | 说明 |
|------|------|------|
| `decision-agent/deploy/docker-compose/docker-compose.yaml` | ✅ 完整 | agent-backend + MariaDB + Redis |
| `infra/sandbox/deploy/docker-compose/docker-compose.yml` | ✅ 完整 | sandbox + MariaDB + MinIO |
| `adp/dataflow/flow-automation/docker-compose.yml` | ⚠️ 部分 | dataflow 基础服务 |

---

## 3. 可行性评估

### 3.1 有利因素

1. **Dockerfile 已存在**
   - bkn-backend: `adp/bkn/bkn-backend/docker/Dockerfile` ✅
   - ontology-query: `adp/bkn/ontology-query/docker/Dockerfile` ✅
   - agent-backend: `decision-agent/agent-backend/deploy/docker/Dockerfile` ✅
   - agent-retrieval: `adp/context-loader/agent-retrieval/docker/Dockerfile` ✅
   - agent-operator-integration: `adp/execution-factory/operator-integration/docker/Dockerfile` ✅

2. **配置通过环境变量注入**
   - Helm values 中的 `depServices` 配置可映射为环境变量
   - 现有 docker-compose 示范了环境变量配置模式

3. **已有的成功案例**
   - decision-agent 的 docker-compose 完整可用
   - 证明了 Go + Python 混合架构的容器化可行性

### 3.2 技术挑战

| 挑战项 | K8s 方案 | Docker Compose 方案 | 复杂度 |
|--------|----------|---------------------|--------|
| **服务发现** | K8s DNS (bkn-backend-svc) | docker-compose network (bkn-backend) | 低 |
| **外部访问** | Ingress Controller | nginx-proxy / Caddy | 中 |
| **健康检查** | Readiness/Liveness Probe | healthcheck | 低 |
| **配置管理** | ConfigMap/Secret | env_file / 直接环境变量 | 低 |
| **持久化存储** | PVC | named volumes | 低 |
| **水平扩展** | HPA | 有限支持（replicas） | 中 |
| **服务依赖启动顺序** | depends_on + condition | depends_on + condition | 低 |
| **日志收集** | DaemonSet | logging driver | 中 |
| **监控** | Prometheus Operator | prometheus/pushgateway | 中 |

### 3.3 关键依赖服务替代方案

| K8s 依赖 | Docker Compose 替代 | 说明 |
|----------|---------------------|------|
| Ingress Controller | nginx-proxy + Caddy | 自动 SSL 和反向代理 |
| K8s Secret | .env 文件 | 敏感信息管理 |
| ClusterIP Service | docker-compose network | 自动 DNS 解析 |
| PVC | named volumes | 持久化存储 |
| ConfigMap | 环境变量 | 配置注入 |

### 3.4 可行性结论

**✅ 可行性：高**

- 核心技术路径已验证（decision-agent 案例）
- 所有核心服务均有 Dockerfile
- Docker Compose 能够满足单节点部署需求
- 可与 OpenSearch→Qdrant 替换同步进行

---

## 4. 服务分类与裁剪策略

### 4.1 最小化核心部署（推荐）

**目标**：仅保留 Agent + Ontology 核心能力

| 服务 | 保留 | Docker 端口 | 依赖服务 |
|------|------|-------------|----------|
| bkn-backend | ✅ | 13014 | MariaDB, Qdrant, Redis |
| ontology-query | ✅ | 13018 | MariaDB, Qdrant, bkn-backend |
| agent-backend | ✅ | 30777/78/90 | MariaDB, Redis, Qdrant |
| agent-retrieval | ✅ | 30779 | bkn-backend, agent-backend |
| agent-operator-integration | ✅ | 9000 | agent-backend |

**可完全移除的服务**：
- vega-* (数据连接相关)
- dataflow / flow-automation
- sandbox
- mf-model-*
- oss-gateway-backend
- kafka-connect
- agent-observability
- doc-convert / coderunner

**资源需求**：
- CPU: 4-6 核
- 内存: 16-24 Gi
- 磁盘: 20+ Gi

### 4.2 扩展部署（可选）

在核心部署基础上添加：

| 服务 | Docker 端口 | 用途 |
|------|-------------|------|
| vega-backend | 13014 | 数据后端能力 |
| mf-model-api | 9898 | 模型API（需LLM后端） |
| mf-model-manager | 9899 | 模型管理 |

---

## 5. Docker Compose 架构设计

### 5.1 目录结构

```
deploy/docker-compose/
├── docker-compose.yml          # 主编排文件
├── docker-compose.override.yml # 开发环境覆盖
├── .env                         # 环境变量配置
├── configs/
│   ├── bkn-backend.env
│   ├── ontology-query.env
│   ├── agent-backend.env
│   └── ...
├── init-scripts/
│   ├── 01-init-db.sql
│   └── 02-init-schema.sql
└── nginx/
    └── nginx.conf              # 反向代理配置
```

### 5.2 网络设计

```yaml
networks:
  kweaver-network:
    driver: bridge
    ipam:
      config:
        - subnet: 172.28.0.0/16
```

### 5.3 服务拓扑

```
┌─────────────────────────────────────────────────────────────┐
│                     docker-compose network                  │
│                                                              │
│  ┌─────────────┐                                            │
│  │   Nginx     │ ◄── External Access (80/443)               │
│  │   (Proxy)   │                                            │
│  └──────┬──────┘                                            │
│         │                                                    │
│  ┌──────┴──────────────────────────────────────────┐        │
│  │              Core Services                        │        │
│  │                                                    │        │
│  │  ┌───────────┐  ┌────────────┐  ┌─────────────┐  │        │
│  │  │bkn-backend│  │ontology-   │  │  agent-     │  │        │
│  │  │   :13014  │──│query:13018 │  │  backend    │  │        │
│  │  └─────┬─────┘  └──────┬─────┘  │  :30777/78  │  │        │
│  │        │               │        │  /90        │  │        │
│  │        │               │        └──────┬──────┘  │        │
│  │        │               │               │         │        │
│  │        │               │        ┌──────┴──────┐  │        │
│  │        │               │        │agent-retrieval│        │
│  │        │               │        │   :30779    │  │        │
│  │        │               │        └─────────────┘  │        │
│  │        │               │                         │        │
│  └────────┼───────────────┼─────────────────────────┘        │
│           │               │                                   │
│  ┌────────┴───────────────┴────────┐                          │
│  │       Infrastructure            │                          │
│  │                                  │                          │
│  │  ┌─────────┐ ┌─────────┐ ┌────┐ │                          │
│  │  │ MariaDB │ │  Redis  │ │Qdrant│ │                          │
│  │  │  :3306  │ │  :6379  │ │:6333│ │                          │
│  │  └─────────┘ └─────────┘ └────┘ │                          │
│  └──────────────────────────────────┘                          │
└──────────────────────────────────────────────────────────────┘
```

---

## 6. 配置映射方案

### 6.1 Helm Values → Docker Compose 环境变量

**K8s ConfigMap (depServices)**:
```yaml
depServices:
  rds:
    host: mariadb-mariadb-master.resource.svc.cluster.local.
    port: 3330
    user: root
    password: ""
  opensearch:
    host: opensearch-master.resource.svc.cluster.local.
    port: 9200
```

**Docker Compose 环境变量**:
```yaml
services:
  bkn-backend:
    environment:
      - DB_HOST=mariadb
      - DB_PORT=3306
      - DB_USER=root
      - DB_PASSWORD=secret
      - OPENSEARCH_HOST=qdrant  # 替换为 qdrant
      - OPENSEARCH_PORT=6333
```

### 6.2 服务发现映射

| K8s DNS | Docker Compose DNS |
|---------|-------------------|
| bkn-backend-svc.dip.svc.cluster.local | bkn-backend |
| ontology-query-svc.dip.svc.cluster.local | ontology-query |
| mariadb-mariadb-master.resource.svc.cluster.local | mariadb |
| opensearch-master.resource.svc.cluster.local | qdrant |
| proton-redis-proton-redis-sentinel.resource.svc.cluster.local | redis |

### 6.3 启动顺序管理

```yaml
services:
  bkn-backend:
    depends_on:
      mariadb:
        condition: service_healthy
      qdrant:
        condition: service_healthy
      redis:
        condition: service_healthy

  ontology-query:
    depends_on:
      bkn-backend:
        condition: service_started
      mariadb:
        condition: service_healthy
      qdrant:
        condition: service_healthy

  agent-backend:
    depends_on:
      mariadb:
        condition: service_healthy
      redis:
        condition: service_healthy
```

---

## 7. 工作量估算

### 7.1 分阶段工作量

#### 阶段一：基础设施准备（3-5天）

| 任务 | 工作量 | 说明 |
|------|--------|------|
| 规划目录结构 | 0.5天 | docker-compose 目录组织 |
| 创建基础网络和卷 | 0.5天 | docker-compose.yml 骨架 |
| 编写 .env 模板 | 1天 | 环境变量配置模板 |
| MariaDB 服务配置 | 1天 | 初始化脚本和配置 |
| Redis 服务配置 | 0.5天 | 持久化和配置 |
| Qdrant 服务配置 | 1天 | 替代 OpenSearch |

#### 阶段二：核心服务迁移（8-12天）

| 任务 | 工作量 | 说明 |
|------|--------|------|
| bkn-backend | 2-3天 | 配置迁移、健康检查、依赖 |
| ontology-query | 2-3天 | 配置迁移、依赖处理 |
| agent-backend | 3-4天 | Go/Python 混合架构 |
| agent-retrieval | 1-2天 | 配置和依赖 |
| agent-operator-integration | 1天 | 配置和依赖 |

#### 阶段三：代理和网关（2-3天）

| 任务 | 工作量 | 说明 |
|------|--------|------|
| Nginx 反向代理 | 1天 | 路径路由和 SSL |
| Caddy 自动 HTTPS | 1天 | 可选方案 |
| 前端 Web UI | 1天 | 集成测试 |

#### 阶段四：测试与文档（3-5天）

| 任务 | 工作量 | 说明 |
|------|--------|------|
| 集成测试 | 2天 | 各服务联调 |
| 启动脚本 | 1天 | 一键启动脚本 |
| 文档编写 | 1-2天 | 部署文档 |

### 7.2 总工作量估算

| 方案 | 范围 | 工作量 |
|------|------|--------|
| **最小化核心部署** | bkn + ontology + agent-core | **17-25 人天** |
| **完整核心部署** | + agent-retrieval + agent-op-int | **20-28 人天** |
| **扩展部署** | + vega-backend | +5-8 人天 |

### 7.3 与向量库替换的协同

如果同时进行 OpenSearch → Qdrant 替换：
- 可减少 3-5 天工作量（Qdrant 配置更简单）
- **协同总工作量：约 20-25 人天**

---

## 8. 迁移步骤

### 8.1 第一步：创建目录结构

```bash
mkdir -p deploy/docker-compose/{configs,init-scripts,nginx}
```

### 8.2 第二步：编写 docker-compose.yml

```yaml
version: '3.8'

services:
  # Infrastructure
  mariadb:
    image: mariadb:10.6
    container_name: kweaver-mariadb
    restart: unless-stopped
    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD:-root123456}
      MYSQL_DATABASE: ${MYSQL_DATABASE:-adp}
      MYSQL_USER: ${MYSQL_USER:-kweaver}
      MYSQL_PASSWORD: ${MYSQL_PASSWORD:-kweaver123}
    ports:
      - "${MARIADB_PORT:-3306}:3306"
    volumes:
      - mariadb_data:/var/lib/mysql
      - ./init-scripts:/docker-entrypoint-initdb.d
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - kweaver-network

  redis:
    image: redis:7-alpine
    container_name: kweaver-redis
    restart: unless-stopped
    command: redis-server --appendonly yes --requirepass ${REDIS_PASSWORD:-redis123}
    ports:
      - "${REDIS_PORT:-6379}:6379"
    volumes:
      - redis_data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "-a", "redis123", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - kweaver-network

  qdrant:
    image: qdrant/qdrant:latest
    container_name: kweaver-qdrant
    restart: unless-stopped
    ports:
      - "${QDRANT_PORT:-6333}:6333"
      - "${QDRANT_GRPC_PORT:-6334}:6334"
    volumes:
      - qdrant_data:/qdrant/storage
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:6333/health"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - kweaver-network

  # Core Services
  bkn-backend:
    build:
      context: ../../
      dockerfile: adp/bkn/bkn-backend/docker/Dockerfile
    container_name: kweaver-bkn-backend
    restart: unless-stopped
    depends_on:
      mariadb:
        condition: service_healthy
      qdrant:
        condition: service_healthy
    ports:
      - "${BKN_BACKEND_PORT:-13014}:13014"
    environment:
      - DB_HOST=mariadb
      - DB_PORT=3306
      - DB_USER=kweaver
      - DB_PASSWORD=kweaver123
      - DB_DATABASE=adp
      - QDRANT_HOST=qdrant
      - QDRANT_PORT=6333
      - REDIS_HOST=redis
      - REDIS_PORT=6379
      - REDIS_PASSWORD=redis123
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:13014/health"]
      interval: 30s
      timeout: 10s
      retries: 3
    networks:
      - kweaver-network

  # ... more services

networks:
  kweaver-network:
    driver: bridge

volumes:
  mariadb_data:
  redis_data:
  qdrant_data:
```

### 8.3 第三步：编写 .env 文件

```bash
# Database
MYSQL_ROOT_PASSWORD=root123456
MYSQL_DATABASE=adp
MYSQL_USER=kweaver
MYSQL_PASSWORD=kweaver123
MARIADB_PORT=3306

# Redis
REDIS_PASSWORD=redis123
REDIS_PORT=6379

# Qdrant (Vector Store)
QDRANT_PORT=6333
QDRANT_GRPC_PORT=6334

# Services
BKN_BACKEND_PORT=13014
ONTOLOGY_QUERY_PORT=13018
AGENT_FACTORY_PORT=30777
AGENT_EXECUTOR_PORT=30778
AGENT_MEMORY_PORT=30790
AGENT_RETRIEVAL_PORT=30779
AGENT_OPERATOR_PORT=9000
```

### 8.4 第四步：编写启动脚本

```bash
#!/bin/bash
# deploy.sh - KWeaver Core Docker Compose 启动脚本

set -e

# 加载环境变量
[ -f .env ] && export $(cat .env | grep -v '^#' | xargs)

# 启动服务
docker-compose up -d

# 等待服务健康
echo "等待服务启动..."
sleep 10

# 检查服务状态
docker-compose ps

echo "部署完成！"
echo "访问地址: http://localhost:13014"
```

---

## 9. Windows 桌面化方案

### 9.1 方案对比

| 方案 | 复杂度 | 用户体验 | 技术可行性 |
|------|--------|----------|-----------|
| **Docker Desktop** | 低 | 需安装 Docker Desktop | ✅ |
| **Electron 封装** | 中 | 好 | ✅ |
| **虚拟机镜像** | 中 | 一般 | ✅ |
| **WSL2 + Docker** | 低 | 需配置 WSL | ✅ |

### 9.2 推荐方案：Docker Desktop + Electron 前端

**架构**：
```
┌────────────────────────────────────────┐
│           Windows Desktop               │
│                                         │
│  ┌─────────────────────────────────┐   │
│  │      Electron App               │   │
│  │  ┌─────────────────────────┐   │   │
│  │  │   React Frontend         │   │   │
│  │  └─────────────────────────┘   │   │
│  │  ┌─────────────────────────┐   │   │
│  │  │   Nginx Reverse Proxy   │   │   │
│  │  └─────────────────────────┘   │   │
│  └─────────────────────────────────┘   │
│                                         │
│  ┌─────────────────────────────────┐   │
│  │      Docker Desktop             │   │
│  │  ┌─────────────────────────┐   │   │
│  │  │   docker-compose        │   │   │
│  │  │   (All Backend Services)│   │   │
│  │  └─────────────────────────┘   │   │
│  └─────────────────────────────────┘   │
└────────────────────────────────────────┘
```

### 9.3 Electron 打包步骤

1. 使用 `electron-builder` 打包
2. 启动时自动启动 Docker Desktop（检测）
3. 自动执行 `docker-compose up`
4. 内嵌 Web UI 作为前端

---

## 10. 风险与注意事项

### 10.1 已知风险

| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| Kafka 替换 | 部分服务依赖 Kafka | 使用 NSQ 或内嵌 Kafka |
| 大规模数据 | 向量数据量大时性能 | Qdrant 支持增量索引 |
| Windows 兼容 | Docker Desktop 资源占用 | 提供最低硬件要求 |
| 热更新 | 不支持滚动更新 | 整体重启 |
| 多节点部署 | 不支持 | 仅单节点 |

### 10.2 不适用于生产环境的场景

- 需要水平扩展的生产环境
- 多节点部署需求
- 细粒度容灾需求
- 需要 Kubernetes 特有的功能（如 HPA、PodDisruptionBudget）

### 10.3 适用场景

- ✅ 开发/测试环境
- ✅ 小规模部署（<10节点）
- ✅ POC 原型
- ✅ 桌面应用场景
- ✅ 团队内部使用

---

## 11. 结论与建议

### 11.1 可行性结论

**Docker Compose 部署方式完全可行**，且工作量适中。

### 11.2 推荐实施路径

1. **第一阶段**（推荐）：
   - 仅部署 Agent + Ontology 核心服务
   - 同步进行 OpenSearch → Qdrant 替换
   - 工作量：20-25 人天

2. **第二阶段**（可选）：
   - 按需添加扩展服务
   - 工作量：每服务 3-5 人天

### 11.3 最终交付物

```
deploy/docker-compose/
├── docker-compose.yml          # 主文件
├── docker-compose.dev.yml      # 开发覆盖
├── docker-compose.prod.yml     # 生产覆盖
├── .env.example                # 环境变量模板
├── init-scripts/               # 数据库初始化
├── nginx/                      # 反向代理配置
├── scripts/
│   ├── start.sh               # 启动脚本
│   ├── stop.sh                # 停止脚本
│   └── backup.sh              # 备份脚本
└── README.md                   # 部署文档
```

### 11.4 下一步行动

1. 确认是否同步进行 OpenSearch → Qdrant 替换
2. 确定最终需要保留的服务列表
3. 开始第一阶段实施

---

## 12. 附录

### 12.1 参考资料

- [Docker Compose 官方文档](https://docs.docker.com/compose/)
- [decision-agent docker-compose](file:///root/dev/kweaver-core/decision-agent/deploy/docker-compose/docker-compose.yaml)
- [Qdrant 官方文档](https://qdrant.tech/documentation/)

### 12.2 服务端口汇总

| 服务 | 端口 | 协议 |
|------|------|------|
| bkn-backend | 13014 | HTTP |
| ontology-query | 13018 | HTTP |
| agent-factory | 30777 | HTTP |
| agent-executor | 30778 | HTTP |
| agent-memory | 30790 | HTTP |
| agent-retrieval | 30779 | HTTP |
| agent-operator-integration | 9000 | HTTP |
| MariaDB | 3306 | MySQL |
| Redis | 6379 | Redis |
| Qdrant | 6333/6334 | HTTP/gRPC |

---

*文档版本: 1.0*
*创建日期: 2026-06-23*
*关联文档: OPENSEARCH_MIGRATION_PREVIEW.md*
