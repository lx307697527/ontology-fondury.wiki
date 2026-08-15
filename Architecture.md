# Architecture

## 总览

```
文档(txt/md/pdf/docx) → 解析分块 → LLM 本体归纳 ─┬→ object_types ─→ objects
                                                └→ link_types   ─→ links
                                                        ↓
                            图可视化 / REST API / MCP tools ← 审核队列(来源徽章)
```

- **后端**:Python 3.12 + FastAPI + SQLAlchemy 2 + PostgreSQL 16(JSONB 存动态属性 + ILIKE/pg_trgm 全文搜索)
- **LLM**:OpenAI 兼容协议(base_url 可配,兼容 DeepSeek / GLM / Qwen),结构化 JSON 输出
- **前端**:Next.js 15 + TypeScript + Cytoscape.js
- **部署**:docker-compose(db + api + web)

## 数据模型(核心架构决策)

```
documents ──< chunks ──< (LLM 抽取) ──┬── object_types ──< objects
                                      └── link_types  ──< links (source→target objects)
extraction_runs(每次 LLM 调用的审计)   audit_logs(所有人工操作)
```

| 表 | 职责 |
|---|---|
| `documents` / `chunks` | 上传的原文档与解析分块,是所有抽取的**来源追溯锚点** |
| `object_types` | 本体对象类型;`properties` 用 JSONB 存属性定义(name/display_name/dtype/description),Palantir 式动态 schema |
| `link_types` | 本体关系类型,约束 source/target 的 object type |
| `objects` / `links` | 图谱实例;按 `(object_type_id, title_key)` / `(link_type_id, source, target)` 去重唯一 |
| `extraction_runs` | 每次 LLM 调用的审计记录(模型、提示词版本、耗时、产出计数) |
| `audit_logs` | 所有人工操作(审核、编辑)的审计日志 |

关键设计决策:

1. **不用 RDF/OWL 做内核**——采用 Palantir Foundry 三原语的简化版(Object Type / Link Type;Action Type 留 Phase 2),绑定活数据、带置信度与来源追溯。
2. **动态 schema**:object type 的属性定义存 JSONB,LLM 归纳新类型无需 DDL 变更。
3. **去重合并**:objects 按 `(object_type_id, title_key)` 合并,links 按三元组唯一约束;实体对齐算法(Phase 2+)只做 title 归一化。

## LLM 管线(services/)

三个阶段,均由 `POST /api/documents/{id}/process` 触发:

1. **解析分块**(`parsing.py`):txt / md / pdf / docx → 纯文本 → 语义分块
2. **本体归纳**(`pipeline.py`,schema induction):从文档块提出 object types + link types 草案,`provenance=llm`
3. **实例抽取**(`pipeline.py`):按已定义本体(优先已审核类型)从块中抽取对象与关系,带 `confidence` 与 `source_chunk` 溯源

每次 LLM 调用写入 `extraction_runs`,提示词版本化(v1/v2…)以支持质量回归。

## Provenance 徽章与治理

所有 LLM 产物带三态徽章:

| 徽章 | 含义 |
|---|---|
| `llm` | LLM 生成,未经人工确认 |
| `llm_approved` | LLM 生成,人工审核通过 |
| `human` | 人工创建 |

- 审核队列 `GET /api/review/queue` 汇总待审实体;approve 后徽章 `llm → llm_approved`
- 消费侧(图浏览 / API / MCP)可按徽章过滤可信度——治理是产品护城河,不只是合规装饰

## 目录结构

```
backend/
  app/api/        documents / ontology / objects / review / search 五组路由
  app/services/   llm.py(OpenAI 兼容客户端)、parsing.py(解析分块)、pipeline.py(归纳+抽取管线)
  app/models.py   7 张核心表
frontend/
  app/            Next.js 15 页面
  components/     GraphExplorer(Cytoscape.js 图浏览)
templates/        行业本体模板 YAML(见 Industry Templates)
docs/             PLAN.md(一个月执行计划)、BRAINSTORM.md(垂直行业战略)
```
