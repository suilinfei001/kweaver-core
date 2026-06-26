# KWeaver Core 向量数据库替换预研文档

## 1. 背景与目标

### 1.1 项目现状
KWeaver Core 当前使用 **OpenSearch** 作为向量存储和全文搜索基础设施，主要用于：
- Agent 记忆存储 (agent-memory)
- 知识图谱索引 (bkn-backend, ontology-query)
- 向量语义搜索

### 1.2 替换原因
1. **向量搜索能力不足**：OpenSearch 的 KNN 插件虽支持向量搜索，但在：
   - 召回精度方面不如专业向量数据库
   - 性能优化空间有限
   - 部署复杂度较高

2. **Windows 部署困难**：OpenSearch 对 Windows 原生支持不友好

3. **资源消耗高**：OpenSearch 集群模式资源需求大

### 1.3 目标
将 OpenSearch 替换为更适合向量语义搜索的数据库，推荐：
- **开发/原型阶段**：Chroma（轻量、简单）
- **生产环境**：Qdrant（高性能、部署简便）

---

## 2. 影响范围分析

### 2.1 服务组件矩阵

| 服务 | 组件 | OpenSearch 用途 | 优先级 |
|------|------|----------------|--------|
| **bkn-backend** | Go | 知识网络索引、图数据存储 | **核心** |
| **ontology-query** | Go | 图查询、语义搜索 | **核心** |
| **agent-backend** | Go/Python | Agent 记忆向量存储 | **核心** |
| **vega-backend** | Go | 数据连接器索引 | 中 |
| **dataflow** | Go | 流程数据索引 | 低 |
| **agent-observability** | Go | 链路追踪存储 | 低 |

### 2.2 核心服务说明
如果只保留 **Agent + Ontology 核心能力**，需要改造的服务：
1. `bkn-backend` - BKN 建模、知识网络管理
2. `ontology-query` - 图查询、语义搜索
3. `agent-backend` (agent-factory + agent-memory) - Agent 工厂和记忆

---

## 3. 代码改动分析

### 3.1 bkn-backend

**目录**: `adp/bkn/bkn-backend/`

| 文件路径 | 改动类型 | 改动内容 |
|----------|----------|----------|
| `server/interfaces/opensearch_access.go` | 接口定义 | 定义向量存储接口 |
| `server/drivenadapters/opensearch/opensearch_access.go` | 适配器实现 | 实现 OpenSearch 适配器（保留） |
| `server/drivenadapters/qdrant/qdrant_access.go` | **新增** | 实现 Qdrant 适配器 |
| `server/common/setting.go` | 配置解析 | 添加向量库配置结构 |
| `server/config/bkn-backend-config.yaml` | 配置文件 | 添加 qdrant 配置项 |
| `server/logics/*/` | 业务逻辑 | 调用向量存储接口 |

**改动点详情**：
- `interfaces/opensearch_access.go` 中的 `OpenSearchAccess` 接口需要抽象为 `VectorStoreAccess`
- 核心方法包括：
  ```go
  type VectorStoreAccess interface {
      CreateIndex(ctx context.Context, indexName string, body any) error
      IndexExists(ctx context.Context, indexName string) (bool, error)
      InsertData(ctx context.Context, indexName string, docID string, data any) error
      BulkInsertData(ctx context.Context, indexName string, dataList []any) error
      SearchData(ctx context.Context, indexName string, query any) ([]Hit, error)
      DeleteData(ctx context.Context, indexName string, docID string) error
      DeleteByQuery(ctx context.Context, indexName string, query any) error
  }
  ```

### 3.2 ontology-query

**目录**: `adp/bkn/ontology-query/`

| 文件路径 | 改动类型 | 改动内容 |
|----------|----------|----------|
| `server/interfaces/opensearch_access.go` | 接口定义 | 抽象向量存储接口 |
| `server/drivenadapters/opensearch/opensearch_access.go` | 适配器实现 | OpenSearch 适配器 |
| `server/drivenadapters/qdrant/qdrant_access.go` | **新增** | Qdrant 适配器 |
| `server/common/setting.go` | 配置解析 | 添加向量库配置 |
| `server/config/ontology-query-config.yaml` | 配置文件 | 添加 qdrant 配置项 |

### 3.3 agent-backend (agent-factory)

**目录**: `decision-agent/agent-backend/agent-factory/`

| 文件路径 | 改动类型 | 改动内容 |
|----------|----------|----------|
| `src/infra/cmp/opensearchcmp/` 整个目录 | 适配器 | 需要重构为插件化架构 |
| `src/port/driven/ivectorstore/` | 接口定义 | **新增** 向量存储接口 |
| `src/drivenadapter/vectorstore/` | 适配器实现 | **新增** Qdrant 适配器 |

**改动点详情**：
- `src/infra/cmp/opensearchcmp/client.go` - OpenSearch 客户端初始化
- `src/infra/cmp/opensearchcmp/search.go` - 搜索实现
- `src/infra/cmp/opensearchcmp/create.go` - 创建索引

### 3.4 agent-backend (agent-memory)

**目录**: `decision-agent/agent-backend/agent-memory/`

| 文件路径 | 改动类型 | 改动内容 |
|----------|----------|----------|
| `mem0/vector_stores/opensearch.py` | 适配器 | 需要添加 Qdrant 支持 |
| `mem0/vector_stores/qdrant.py` | **新增** | Qdrant 向量存储实现 |
| `mem0/configs/vector_stores/` | 配置 | 添加 qdrant 配置类 |
| `src/config/config.yaml` | 配置文件 | 添加 qdrant 连接配置 |
| `requirements.txt` | 依赖 | 添加 qdrant client |

**改动点详情**：
- `mem0/vector_stores/base.py` 中的 `VectorStoreBase` 接口
- 核心方法：
  ```python
  class VectorStoreBase:
      def create_index(self) -> None
      def insert(self, vectors: List, payloads: List[Dict], ids: List[str]) -> None
      def search(self, query: str, vectors: List, top_k: int = 5, filters: Dict = None) -> List[Dict]
      def delete(self, ids: List[str]) -> None
  ```

### 3.5 vega-backend（如果保留）

**目录**: `adp/vega/vega-backend/`

| 文件路径 | 改动类型 | 改动内容 |
|----------|----------|----------|
| `server/logics/connectors/local/index/opensearch/` 目录 | 适配器 | 重构为向量存储接口 |
| `server/worker/build_handler_embedding.go` | 业务逻辑 | 向量构建处理 |

### 3.6 dataflow（如果保留）

**目录**: `adp/dataflow/`

| 文件路径 | 改动类型 | 改动内容 |
|----------|----------|----------|
| `flow-automation/drivenadapters/opensearch.go` | 适配器 | 重构 |
| `flow-stream-data-pipeline/server/pipeline-worker/drivenadapters/opensearch_access.go` | 适配器 | 重构 |

---

## 4. 配置改动

### 4.1 配置文件结构

**bkn-backend-config.yaml**:
```yaml
depServices:
  vectorStore:
    type: qdrant  # qdrant, chroma, opensearch
    host: localhost
    port: 6333
    grpcPort: 6334
    apiKey: ""  # 可选
```

**agent-memory config.yaml**:
```yaml
vector_store:
  provider: qdrant  # qdrant, chroma, opensearch
  qdrant:
    host: localhost
    port: 6333
    grpc_port: 6334
    collection_name: agent_memory
```

### 4.2 Helm Values 改动

**bkn-backend/values.yaml**:
```yaml
depServices:
  opensearch:
    host: opensearch-master
    port: 9200
  vectorStore:
    enabled: true
    type: qdrant
    host: qdrant-service
    port: 6333
```

---

## 5. 依赖改动

### 5.1 Go 依赖 (bkn-backend, ontology-query, agent-factory)

**新增**:
```go
github.com/qdrant/go-client/v2 v2.0.0
```

**保留** (如需兼容 OpenSearch):
```go
github.com/opensearch-project/opensearch-go/v2 v2.0.0
```

### 5.2 Python 依赖 (agent-memory)

**新增**:
```
qdrant-client>=1.7.0
chromadb>=0.4.0
```

**修改 requirements.txt**:
```txt
# 注释掉
# opensearch-py>=2.0.0

# 添加
qdrant-client>=1.7.0
chromadb>=0.4.0
```

---

## 6. 迁移策略

### 6.1 阶段一：接口抽象（2-3天）
1. 在 `interfaces/` 中定义 `VectorStoreAccess` 接口
2. 修改现有 `OpenSearchAccess` 实现为实现该接口
3. 在各服务中引入接口依赖而非具体实现

### 6.2 阶段二：Qdrant 适配器开发（3-5天）
1. 实现 Qdrant 向量存储适配器
2. 完成 CRUD 操作实现
3. 实现向量相似度搜索

### 6.3 阶段三：配置与部署（1-2天）
1. 添加 Qdrant 配置解析
2. 更新 docker-compose 和 Helm values
3. 编写 Qdrant 启动脚本

### 6.4 阶段四：测试与验证（2-3天）
1. 单元测试适配器
2. 集成测试
3. 向量搜索召回率验证

### 6.5 阶段五：可选 Chroma 支持（1-2天）
1. 实现 Chroma 适配器
2. 添加配置开关

---

## 7. 资源需求估算

### 7.1 Qdrant 资源需求

| 规模 | 向量维度 | 向量数量 | 内存需求 | CPU |
|------|----------|----------|----------|-----|
| 开发/原型 | 768/1024 | <100k | 2-4 Gi | 2核 |
| 小规模生产 | 768/1024 | 100k-1M | 8-16 Gi | 4核 |
| 中等规模 | 768/1024 | 1M-10M | 32-64 Gi | 8核 |

### 7.2 Chroma 资源需求（开发用）

| 规模 | 向量维度 | 向量数量 | 内存需求 |
|------|----------|----------|----------|
| 开发/原型 | 768 | <10k | 512Mi-1Gi |

---

## 8. 风险与注意事项

### 8.1 数据迁移
- OpenSearch 到 Qdrant 的数据格式转换
- 建议：编写迁移脚本，验证迁移前后召回率

### 8.2 API 兼容
- OpenSearch 和 Qdrant 的查询语法不同
- 需要重新适配查询 DSL

### 8.3 Windows 兼容性
- Qdrant 提供 Windows 二进制，可直接运行
- Chroma 是 Python 库，依赖 Python 环境

---

## 9. 推荐实施路径

### 9.1 最小化改动方案（保留核心功能）

**目标服务**：
- bkn-backend
- ontology-query
- agent-backend (agent-factory + agent-memory)

**不需要改动的服务**：
- vega-backend（数据连接）
- dataflow（流程自动化）
- sandbox（沙箱环境）
- mf-model-*（模型工厂）

**预估工作量**：
- 接口抽象：3-5天
- Qdrant 适配器：3-5天
- 配置与部署：2-3天
- 测试验证：2-3天
- **总计：约 15-20 人天**

### 9.2 完整替换方案

**包括上述所有服务**：
- **总计：约 30-40 人天**

---

## 10. 附录

### 10.1 Qdrant 客户端示例

**Go**:
```go
import "github.com/qdrant/go-client/v2/qdrant"

client, err := qdrant.NewClient(&qdrant.Config{
    Host: "localhost",
    Port: 6333,
})

// 搜索
searchResult, err := client.Search(ctx, &qdrant.SearchPoints{
    CollectionName: "my_collection",
    Vector:         vector,
    Limit:          10,
})
```

**Python**:
```python
from qdrant_client import QdrantClient

client = QdrantClient(host="localhost", port=6333)

# 搜索
results = client.search(
    collection_name="my_collection",
    query_vector=vector,
    limit=10
)
```

### 10.2 Chroma 客户端示例

**Python**:
```python
import chromadb

client = chromadb.Client()

collection = client.create_collection("my_collection")

# 添加向量
collection.add(
    embeddings=[vector],
    documents=["text"],
    ids=["id1"]
)

# 搜索
results = collection.query(
    query_embeddings=[vector],
    n_results=10
)
```

---

## 11. 参考资料

- [Qdrant 官方文档](https://qdrant.tech/documentation/)
- [Chroma 官方文档](https://docs.trychroma.com/)
- [向量数据库对比](https://github.com/qdrant/vector-db-benchmark)

---

*文档版本: 1.0*
*创建日期: 2026-06-23*
