# API Reference

交互式文档:启动后端后访问 **http://localhost:8000/docs**(Swagger)。以下为全量端点速览。

## documents — 文档接入

| 方法 | 路径 | 说明 |
|---|---|---|
| POST | `/api/documents` | 上传文档(multipart,支持 txt / md / pdf / docx) |
| GET | `/api/documents` | 文档列表 |
| GET | `/api/documents/{id}` | 文档详情(含分块、抽取统计) |
| POST | `/api/documents/{id}/process` | 触发 LLM 本体归纳 + 实例抽取 |
| DELETE | `/api/documents/{id}` | 删除文档(级联清理产物) |

## ontology — 本体管理

| 方法 | 路径 | 说明 |
|---|---|---|
| GET | `/api/ontology/object-types` | 对象类型列表(含属性 JSONB 定义、provenance) |
| POST | `/api/ontology/object-types` | 人工创建对象类型(provenance=human) |
| PATCH | `/api/ontology/object-types/{type_id}` | 修改对象类型 |
| GET | `/api/ontology/link-types` | 关系类型列表 |
| POST | `/api/ontology/link-types` | 人工创建关系类型 |

## objects — 图谱查询

| 方法 | 路径 | 说明 |
|---|---|---|
| GET | `/api/objects` | 对象列表,支持 `type` / `q` / 分页过滤 |
| GET | `/api/objects/graph` | 全图(nodes + edges),前端图可视化数据源 |
| GET | `/api/objects/{object_id}` | 对象详情 + 邻居 |

## review — 审核队列

| 方法 | 路径 | 说明 |
|---|---|---|
| GET | `/api/review/queue` | 待审实体队列(provenance=llm) |
| POST | `/api/review/{entity}/{entity_id}/approve` | 审核通过,徽章升级 `llm → llm_approved` |
| POST | `/api/review/{entity}/{entity_id}/reject` | 驳回 |

`entity` 取值:`object_type` / `link_type` / `object` / `link`。

## search — 全文检索

| 方法 | 路径 | 说明 |
|---|---|---|
| GET | `/api/search?q=关键词` | ILIKE/pg_trgm 全文搜索,命中 objects 及其来源 chunk |

## 系统

| 方法 | 路径 | 说明 |
|---|---|---|
| GET | `/api/health` | 健康检查 |

## 给 AI 应用的消费方式

- **REST**:以上端点即知识层 API,RAG/Agent 可直接调用(按 provenance 过滤可信度)
- **MCP**:MCP endpoint 在路上(见 Issues),把图谱查询暴露为 LLM 工具
