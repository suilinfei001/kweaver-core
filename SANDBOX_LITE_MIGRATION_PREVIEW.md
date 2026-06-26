# KWeaver Core 沙箱精简改造预研文档

## 版本历史

| 版本 | 日期 | 说明 |
|------|------|------|
| 1.0 | 2026-06-23 | 初始版本 |

---

## 1. 背景与目标

### 1.1 现状分析

当前 KWeaver Core 的 Sandbox 沙箱平台是一套**企业级云原生架构**，包含：

| 组件 | 说明 | K8s 部署规模 |
|------|------|-------------|
| control-plane | 控制平面（API网关、调度器、会话管理） | 1-3 副本 + HPA |
| executor | 执行器（代码实际运行位置） | 每个会话一个实例 |
| MariaDB | 会话状态存储 | 主从集群 |
| MinIO | S3 兼容对象存储 | 独立集群 |
| sandbox-web | Web 管理界面 | 1-2 副本 |

**资源消耗**：控制平面 + 数据库 + 存储约需 **4-8核 CPU、8-16Gi 内存**

### 1.2 改造目标

将企业级沙箱改造为**PC端精简沙箱**，实现：

| 目标 | 说明 |
|------|------|
| 单机部署 | 移除多节点调度、K8s HPA |
| 轻量资源 | 内存占用从 8Gi 降至 2Gi |
| 简化存储 | 移除 MinIO，用本地文件系统替代 |
| 简化运维 | 移除多租户、Web管理界面 |

---

## 2. 当前架构详解

### 2.1 组件架构图

```
┌─────────────────────────────────────────────────────────────────┐
│                      Enterprise Sandbox (现状)                    │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │                    control-plane                          │   │
│  │  ┌─────────┐  ┌──────────┐  ┌───────────┐  ┌─────────┐  │   │
│  │  │ API     │  │Scheduler │  │ Session   │  │Template │  │   │
│  │  │ Gateway │  │(多节点)  │  │ Manager   │  │ Manager │  │   │
│  │  └────┬────┘  └────┬─────┘  └─────┬─────┘  └────┬────┘  │   │
│  │       └────────────┴──────────────┴──────────────┘       │   │
│  │                         │                                 │   │
│  │                    ┌─────┴─────┐                          │   │
│  │                    │Container  │                          │   │
│  │                    │Scheduler  │                          │   │
│  │                    │(K8s/Docker│                          │   │
│  │                    │Dual Mode) │                          │   │
│  │                    └─────┬─────┘                          │   │
│  └──────────────────────────┼────────────────────────────────┘   │
│                             │                                     │
│  ┌──────────────────────────┼────────────────────────────────┐   │
│  │                    Runtime Layer                           │   │
│  │   ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐      │   │
│  │   │Node A  │  │Node B  │  │Node C  │  │...     │      │   │
│  │   │┌─────┐│  │┌─────┐│  │┌─────┐│  │        │      │   │
│  │   ││Exec ││  ││Exec ││  ││Exec ││  │        │      │   │
│  │   │└─────┘│  │└─────┘│  │└─────┘│  │        │      │   │
│  │   └────────┘  └────────┘  └────────┘  └────────┘      │   │
│  └───────────────────────────────────────────────────────────┘   │
│                                                                  │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐     │
│  │  MariaDB    │  │   MinIO     │  │  sandbox-web        │     │
│  │  (集群)     │  │  (集群)     │  │  (管理界面)         │     │
│  └─────────────┘  └─────────────┘  └─────────────────────┘     │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

### 2.2 核心功能模块

#### 2.2.1 Control Plane

| 模块 | 职责 | 代码位置 |
|------|------|----------|
| API Gateway | REST API 暴露，健康检查 | `sandbox_control_plane/src/interfaces/rest/` |
| Scheduler | 多节点容器调度，资源分配 | `sandbox_control_plane/src/application/scheduler/` |
| Session Manager | 会话生命周期管理 | `sandbox_control_plane/src/application/session/` |
| Template Manager | 执行环境模板管理 | `sandbox_control_plane/src/application/template/` |
| Container Runtime | Docker/K8s 双模式运行时抽象 | `sandbox_control_plane/src/infrastructure/container_runtime/` |

#### 2.2.2 Executor

| 模块 | 职责 | 代码位置 |
|------|------|----------|
| Isolation | Bubblewrap/sandbox-exec 进程隔离 | `runtime/executor/src/infrastructure/isolation/` |
| Code Runner | 代码实际执行 | `runtime/executor/src/application/code_runner/` |
| Heartbeat | 心跳上报 | `runtime/executor/src/application/heartbeat/` |

#### 2.2.3 存储层

| 组件 | 用途 | 数据量 |
|------|------|--------|
| MariaDB | 会话状态、执行记录、模板配置 | ~100MB/万会话 |
| MinIO | workspace 文件存储、session archive | 取决于用户使用 |

---

## 3. 精简沙箱架构设计

### 3.1 目标架构图

```
┌─────────────────────────────────────────────────────────────────┐
│                      Lite Sandbox (改造后)                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │                    lite-control-plane                     │   │
│  │  ┌─────────┐  ┌──────────┐  ┌───────────┐               │   │
│  │  │ API     │  │ Local    │  │ Session   │               │   │
│  │  │ Gateway │  │ Scheduler│  │ Manager   │               │   │
│  │  └─────────┘  └──────────┘  └───────────┘               │   │
│  │                         │                                 │   │
│  │                    ┌─────┴─────┐                          │   │
│  │                    │Docker     │                          │   │
│  │                    │Runtime    │                          │   │
│  │                    │(仅本地)   │                          │   │
│  │                    └─────┬─────┘                          │   │
│  └──────────────────────────┼────────────────────────────────┘   │
│                             │                                     │
│  ┌──────────────────────────┼────────────────────────────────┐   │
│  │                    Runtime Layer                           │   │
│  │   ┌─────────┐  ┌─────────┐  ┌─────────┐                   │   │
│  │   │ Exec-1 │  │ Exec-2 │  │ Exec-N │  (按需创建/销毁)   │   │
│  │   │(容器)  │  │(容器)  │  │(容器)  │                   │   │
│  │   └────────┘  └────────┘  └────────┘                   │   │
│  └───────────────────────────────────────────────────────────┘   │
│                                                                  │
│  ┌─────────────┐  ┌─────────────────────────────────────────┐   │
│  │  SQLite     │  │  本地文件系统                            │   │
│  │  (嵌入式)   │  │  /data/sandbox-workspace                 │   │
│  │  (~10MB)    │  │  (workspace + archives)                │   │
│  └─────────────┘  └─────────────────────────────────────────┘   │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

### 3.2 精简改造矩阵

| 原组件 | 改造后 | 改动类型 | 说明 |
|--------|--------|----------|------|
| control-plane | lite-control-plane | 改造 | 移除多节点调度、K8s支持 |
| Scheduler | LocalScheduler | 改造 | 简化为单机器本地队列 |
| Container Runtime | DockerRuntime (only) | 改造 | 移除 K8s Runtime |
| executor | lite-executor | 改造 | 基本不变，主要修改配置 |
| MariaDB | SQLite | 替换 | 嵌入式数据库 |
| MinIO | LocalFS | 替换 | 本地文件系统 |
| sandbox-web | 移除 | 删除 | 可嵌入主应用 UI |

### 3.3 保留的 API 接口

| 接口 | 方法 | 用途 | 保留 |
|------|------|------|------|
| `/api/v1/sessions` | POST | 创建会话 | ✅ |
| `/api/v1/sessions/{id}` | GET | 获取会话 | ✅ |
| `/api/v1/sessions/{id}/execute` | POST | 执行代码 | ✅ |
| `/api/v1/sessions/{id}` | DELETE | 删除会话 | ✅ |
| `/api/v1/executions/{id}/result` | GET | 获取执行结果 | ✅ |
| `/api/v1/templates` | GET | 列出模板 | ✅ |
| `/api/v1/health` | GET | 健康检查 | ✅ |

---

## 4. 详细改造方案

### 4.1 Control Plane 精简

#### 4.1.1 移除的模块

| 模块 | 文件/目录 | 移除原因 |
|------|-----------|----------|
| K8s Runtime | `infrastructure/container_runtime/k8s/` | 仅支持 Docker |
| 多节点调度 | `application/scheduler/multi_node/` | 单机无需调度 |
| 热池管理 | `application/warm_pool/` | 资源有限，简化管理 |
| 多租户隔离 | `domain/tenant/` | 单用户场景 |
| 分布式 Session | `application/session/distributed/` | 单机存储即可 |

#### 4.1.2 改造的模块

**Scheduler → LocalScheduler**

```python
# 改造前：多节点调度
class Scheduler:
    def schedule(self, request: ScheduleRequest) -> NodeSelection:
        # 1. 从多节点中选择最优节点
        # 2. 考虑亲和性、负载均衡
        # 3. 返回节点信息
        nodes = self.node_registry.get_active_nodes()
        return self.affinity_scheduler.select(nodes, request)

# 改造后：本地调度
class LocalScheduler:
    def schedule(self, request: ScheduleRequest) -> LocalContainer:
        # 1. 检查当前容器数量
        # 2. 如未达上限，创建新容器
        # 3. 返回本地容器信息
        if self.container_pool.count() < self.max_containers:
            container = self.docker_client.create_container()
            return container
        else:
            raise NoCapacityError("Max containers reached")
```

**Container Runtime → Docker-only**

```python
# 改造前：双模式
class ContainerRuntime(ABC):
    def create_container(self, config: ContainerConfig) -> Container:
        if self.mode == "docker":
            return self._create_docker_container(config)
        elif self.mode == "k8s":
            return self._create_k8s_pod(config)

# 改造后：仅 Docker
class DockerRuntime:
    def __init__(self, docker_socket: str = "/var/run/docker.sock"):
        self.client = docker.from_env()

    def create_container(self, config: ContainerConfig) -> Container:
        return self.client.containers.run(
            image=config.template_id,
            command=config.command,
            detach=True,
            mem_limit=config.memory_limit,
            cpu_period=config.cpu_quota,
            volumes={
                self.workspace_path: {"bind": "/workspace", "mode": "rw"}
            }
        )
```

### 4.2 数据库替换

#### 4.2.1 MariaDB → SQLite

**改造前配置**：
```bash
DATABASE_URL=mysql+aiomysql://root:password@mariadb:3306/sandbox
```

**改造后配置**：
```bash
DATABASE_URL=sqlite:///data/sandbox.db
```

**数据层改造**：

```python
# 改造前：使用 SQLAlchemy + MySQL
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker

engine = create_engine("mysql+aiomysql://...")
SessionLocal = sessionmaker(bind=engine)

# 改造后：使用 SQLAlchemy + SQLite
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker

engine = create_engine("sqlite:///data/sandbox.db", connect_args={"check_same_thread": False})
SessionLocal = sessionmaker(bind=engine)
```

**需修改的模型**：

| 模型 | 改动 |
|------|------|
| Session | 基本不变 |
| Execution | 基本不变 |
| Template | 基本不变 |
| Node (移除) | 删除，节点管理不再需要 |
| Tenant (移除) | 删除，多租户支持移除 |

### 4.3 存储替换

#### 4.3.1 MinIO → 本地文件系统

**改造前**：所有文件存储在 MinIO (S3)
```python
# 上传文件
s3_client.upload_fileobj(
    Fileobj=file_stream,
    Bucket="sandbox-workspace",
    Key=f"sessions/{session_id}/archive.tar.gz"
)
```

**改造后**：使用本地文件系统
```python
import os
from pathlib import Path

WORKSPACE_DIR = Path("/data/sandbox-workspace")

def save_workspace(session_id: str, data: bytes):
    workspace_path = WORKSPACE_DIR / session_id
    workspace_path.mkdir(parents=True, exist_ok=True)
    (workspace_path / "archive.tar.gz").write_bytes(data)

def load_workspace(session_id: str) -> bytes:
    workspace_path = WORKSPACE_DIR / session_id
    return (workspace_path / "archive.tar.gz").read_bytes()
```

**目录结构**：
```
/data/sandbox-workspace/
├── sessions/
│   ├── {session_id_1}/
│   │   ├── workspace/      # 会话工作目录
│   │   └── archive.tar.gz  # 归档文件
│   └── {session_id_2}/
└── templates/             # 模板缓存
```

### 4.4 Executor 改造

Executor 改动较小，主要调整配置和依赖。

#### 4.4.1 配置简化

```yaml
# 改造前 (executor/config.py)
executor:
  heartbeat_interval: 10s
  heartbeat_url: "http://control-plane:8000/api/v1/internal/heartbeat"
  callback_url: "http://control-plane:8000/api/v1/internal/executions/{id}/result"
  storage_backend: "s3"  # MinIO

# 改造后
executor:
  heartbeat_interval: 30s  # 延长，减少资源
  heartbeat_url: "http://localhost:8000/api/v1/internal/heartbeat"
  callback_url: "http://localhost:8000/api/v1/internal/executions/{id}/result"
  storage_backend: "local"  # 本地文件系统
```

#### 4.4.2 保留的能力

| 能力 | 说明 | 状态 |
|------|------|------|
| 多语言执行 | Python, JavaScript, Go, etc. | ✅ 保留 |
| Bubblewrap 隔离 | Linux 进程级隔离 | ✅ 保留 |
| 代码执行超时 | 控制最大执行时间 | ✅ 保留 |
| 内存/CPU 限制 | 资源配额 | ✅ 保留 |
| Workspace 持久化 | 文件保存 | ✅ 保留 |
| Lambda Handler | 函数入口规范 | ✅ 保留 |

---

## 5. Docker Compose 集成

### 5.1 精简沙箱 docker-compose

```yaml
version: '3.8'

services:
  # ... 其他核心服务 (bkn-backend, ontology-query, agent-backend) ...

  lite-sandbox:
    build:
      context: ./infra/sandbox
      dockerfile: sandbox_control_plane/Dockerfile
    container_name: kweaver-lite-sandbox
    ports:
      - "8000:8000"
    volumes:
      # Docker socket 用于创建容器
      - /var/run/docker.sock:/var/run/docker.sock
      # 本地存储
      - sandbox_workspace:/data
    environment:
      - ENVIRONMENT=production
      - DEBUG=false
      # 数据库：使用嵌入式 SQLite
      - DATABASE_URL=sqlite:///data/sandbox.db
      # Docker Runtime
      - RUNTIME_MODE=docker
      - DOCKER_HOST=unix:///var/run/docker.sock
      # 沙箱配置
      - DEFAULT_TIMEOUT=300
      - MAX_TIMEOUT=3600
      - DEFAULT_CPU=1
      - DEFAULT_MEMORY=512Mi
      - DEFAULT_DISK=1Gi
      - DISABLE_BWRAP=false
      # 工作空间
      - WORKSPACE_DIR=/data/workspace
      # 模板配置
      - TEMPLATE_IMAGE_TAG=v1.0
      - DEFAULT_TEMPLATE_IMAGE=sandbox-template-python-basic
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/api/v1/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 30s
    restart: unless-stopped
    networks:
      - kweaver-network
    deploy:
      resources:
        limits:
          cpus: '1.0'
          memory: 1G

  lite-executor:
    image: ${SANDBOX_EXECUTOR_IMAGE:-sandbox-executor:latest}
    container_name: kweaver-lite-executor
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - sandbox_workspace:/workspace
    environment:
      - EXECUTOR_PORT=8080
      - CONTROL_PLANE_URL=http://lite-sandbox:8000
      - DOCKER_HOST=unix:///var/run/docker.sock
      - WORKSPACE_DIR=/workspace
      - DEFAULT_TIMEOUT=300
      - DISABLE_BWRAP=false
    privileged: true  # Windows Docker Desktop 需要
    networks:
      - kweaver-network
    deploy:
      resources:
        limits:
          cpus: '1.0'
          memory: 1G
    restart: unless-stopped

volumes:
  sandbox_workspace:
    driver: local

networks:
  kweaver-network:
    driver: bridge
```

### 5.2 启动顺序

```yaml
services:
  lite-sandbox:
    depends_on:
      mariadb (核心服务):
        condition: service_healthy
    # SQLite 会自动创建，无需等待
```

---

## 6. 资源消耗对比

### 6.1 资源对比表

| 组件 | Enterprise (原) | Lite (改造后) | 节省 |
|------|----------------|---------------|------|
| **Control Plane** | | | |
| CPU | 500m-2核 | 200m-500m | ~75% |
| 内存 | 512Mi-2Gi | 256Mi-512Mi | ~75% |
| **Database** | | | |
| MariaDB | 500m / 512Mi | - | 完全移除 |
| SQLite | - | 0 / ~50Mi | 新增 |
| **Storage** | | | |
| MinIO | 500m / 512Mi | - | 完全移除 |
| LocalFS | - | 0 / 0 | 新增 |
| **Executor** | | | |
| 基础开销 | 500m / 256Mi | 500m / 256Mi | 相同 |
| 每个实例 | 500m-1核 / 512Mi-1Gi | 500m-1核 / 512Mi-1Gi | 相同 |
| **总计（不含Executor实例）** | | | |
| CPU | ~2核 | ~1.5核 | 25% |
| 内存 | ~2.5Gi | ~1Gi | **~60%** |

### 6.2 用户感知资源

| 指标 | Enterprise | Lite | 说明 |
|------|------------|------|------|
| 冷启动时间 | 10-30s | 5-15s | 移除 K8s 调度开销 |
| 容器启动时间 | 2-5s | 2-5s | 相同 |
| 空闲内存 | 4-8Gi | 1.5-2.5Gi | **大幅降低** |

---

## 7. 工作量估算

### 7.1 改造任务分解

#### Phase 1: Control Plane 精简 (5-7 人天)

| 任务 | 工作量 | 说明 |
|------|--------|------|
| 移除 K8s Runtime | 1天 | 删除 k8s 相关代码 |
| 改造 Scheduler | 1.5天 | 实现 LocalScheduler |
| 移除多租户模块 | 0.5天 | 删除 tenant 相关代码 |
| 简化 Container Runtime | 1天 | Docker-only 实现 |
| 配置简化 | 0.5天 | 环境变量调整 |
| 测试 | 1.5天 | 功能回归测试 |

#### Phase 2: 存储替换 (2-3 人天)

| 任务 | 工作量 | 说明 |
|------|--------|------|
| SQLite 适配 | 1天 | 数据库迁移和适配 |
| 本地文件系统适配 | 1天 | 替换 MinIO SDK |
| 数据迁移脚本 | 0.5天 | 如有历史数据 |
| 测试 | 0.5天 | 存储功能验证 |

#### Phase 3: Executor 适配 (1-2 人天)

| 任务 | 工作量 | 说明 |
|------|--------|------|
| 配置调整 | 0.5天 | 环境变量修改 |
| 本地存储支持 | 0.5天 | 适配本地 workspace |
| 测试 | 0.5天 | 执行功能验证 |

#### Phase 4: Docker Compose 集成 (1-2 人天)

| 任务 | 工作量 | 说明 |
|------|--------|------|
| 编写 docker-compose | 0.5天 | 整合所有服务 |
| 启动脚本 | 0.5天 | 一键启动 |
| 文档更新 | 0.5天 | 部署文档 |

#### Phase 5: 集成测试 (2-3 人天)

| 任务 | 工作量 | 说明 |
|------|--------|------|
| 端到端测试 | 1天 | 完整流程验证 |
| 性能基准测试 | 0.5天 | 资源消耗验证 |
| 文档完善 | 0.5天 | 整理改造文档 |

### 7.2 总工作量

| 阶段 | 工作量 |
|------|--------|
| Phase 1: Control Plane 精简 | 5-7 人天 |
| Phase 2: 存储替换 | 2-3 人天 |
| Phase 3: Executor 适配 | 1-2 人天 |
| Phase 4: Docker Compose 集成 | 1-2 人天 |
| Phase 5: 集成测试 | 2-3 人天 |
| **总计** | **11-17 人天** |

---

## 8. 风险与注意事项

### 8.1 技术风险

| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| SQLite 并发限制 | 中 | 单用户场景并发有限，使用 WAL 模式 |
| Docker-in-Docker on Windows | 中 | 需要 privileged 模式或调整 Docker Desktop 配置 |
| 容器资源隔离 | 低 | 保留 Bubblewrap 隔离 |
| 文件系统性能 | 低 | SSD 存储，确保 /data 在 SSD 上 |

### 8.2 功能限制

| 限制项 | 说明 | 用户影响 |
|--------|------|----------|
| 单机限制 | 最多 5-10 个并发会话 | 普通用户足够 |
| 无热池 | 每次创建新容器 | 冷启动 2-5 秒 |
| 无多租户 | 仅支持单用户 | 个人使用场景无影响 |
| 无 Web UI | 需要集成到主应用 | 可用 API 替代 |

### 8.3 Windows Docker Desktop 注意事项

```bash
# 1. 确保开启 Expose daemon on tcp://localhost:2375
# Docker Desktop -> Settings -> General

# 2. Windows 上需要 privileged 模式
services:
  lite-executor:
    privileged: true

# 3. 或者添加_cap_add
    cap_add:
      - SYS_ADMIN
```

---

## 9. 与其他改造的协同

### 9.1 整体改造依赖

```
KWeaver Core PC 端改造
│
├── 1. 向量库替换 (OPENSEARCH_MIGRATION_PREVIEW.md)
│   └── 独立进行，无依赖
│
├── 2. Docker Compose 部署 (DOCKER_COMPOSE_MIGRATION_PREVIEW.md)
│   └── 独立进行，无依赖
│
└── 3. 沙箱精简 (本文档)
    │
    └── 依赖于 #2 (Docker Compose 部署)
        - 沙箱作为 docker-compose 中的一个 service
```

### 9.2 协同工作量

如果同时进行三项改造：

| 改造项 | 单独工作量 | 协同后工作量 |
|--------|-----------|-------------|
| 向量库替换 | 15-20 人天 | 12-17 人天 |
| Docker Compose 部署 | 17-25 人天 | 15-20 人天 |
| 沙箱精简 | 11-17 人天 | 8-12 人天 |
| **总计** | **43-62 人天** | **35-49 人天** |

---

## 10. 结论与建议

### 10.1 可行性结论

**✅ 技术完全可行**

- Control Plane 的多节点调度、K8s 支持可以安全移除
- SQLite 替代 MariaDB 完全可行
- 本地文件系统替代 MinIO 完全可行
- Executor 基本无需改动

### 10.2 建议实施路径

**第一阶段**（推荐）：独立进行沙箱精简
- 工作量：11-17 人天
- 风险：低
- 交付：lite-sandbox 组件

**第二阶段**：与 Docker Compose 部署同步
- 工作量：额外 8-12 人天
- 交付：完整的 PC 端 AI 助手部署包

### 10.3 最终交付物

```
/data/sandbox-workspace/
├── lite-sandbox/
│   ├── control_plane/      # 精简后的控制平面
│   ├── executor/           # 轻量级执行器
│   ├── scripts/
│   │   ├── build.sh        # 构建镜像
│   │   └── start.sh        # 启动脚本
│   └── Dockerfile
│
├── lite-docker-compose.yml  # 精简沙箱编排
└── README.md                # 部署文档
```

---

## 11. 附录

### 11.1 API 兼容性

| API 端点 | Enterprise | Lite | 兼容性 |
|----------|------------|------|--------|
| `POST /api/v1/sessions` | ✅ | ✅ | 完全兼容 |
| `GET /api/v1/sessions/{id}` | ✅ | ✅ | 完全兼容 |
| `POST /api/v1/sessions/{id}/execute` | ✅ | ✅ | 完全兼容 |
| `DELETE /api/v1/sessions/{id}` | ✅ | ✅ | 完全兼容 |
| `GET /api/v1/templates` | ✅ | ✅ | 完全兼容 |
| `POST /api/v1/internal/sessions/{id}/heartbeat` | ✅ | ✅ | 完全兼容 |

### 11.2 环境变量对照

| 原环境变量 | Lite 环境变量 | 说明 |
|------------|--------------|------|
| `DATABASE_URL` (MySQL) | `DATABASE_URL=sqlite:///` | 数据库替换 |
| `RUNTIME_MODE` | `RUNTIME_MODE=docker` | 固定为 Docker |
| `MINIO_ENDPOINT` | (移除) | 使用本地文件系统 |
| `S3_BUCKET` | `WORKSPACE_DIR` | 本地路径 |
| `MULTI_NODE_ENABLED` | (移除) | 单机模式 |

### 11.3 参考资料

- [Sandbox Control Plane 架构](../design/architecture/overview.md)
- [Executor 架构](../../runtime/executor/docs/architecture.md)
- [Docker SDK for Python](https://docker-py.readthedocs.io/)

---

*文档版本: 1.0*
*创建日期: 2026-06-23*
*关联文档: OPENSEARCH_MIGRATION_PREVIEW.md, DOCKER_COMPOSE_MIGRATION_PREVIEW.md*
