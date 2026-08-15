# ontology-fondury

> Palantir 收几百万让人手工建的 ontology,我们让 LLM 一天建出来。

LLM 原生的企业知识图谱平台:上传企业文档 → LLM 自动归纳本体(object types / link types)并抽取实例构建图谱 → 通过图浏览、REST API、MCP 工具供人与 AI 应用消费。所有 LLM 产物带来源徽章(`llm` / `llm_approved` / `human`),人工审核升级可信度——治理与可信是护城河。

```
文档(txt/md/pdf/docx) → 解析分块 → LLM 本体归纳 ─┬→ object_types ─→ objects
                                                └→ link_types   ─→ links
                                                        ↓
                            图可视化 / REST API / MCP tools ← 审核队列(来源徽章)
```

## 快速开始

```bash
cp backend/.env.example backend/.env   # 填 LLM_API_KEY / LLM_BASE_URL / LLM_MODEL
docker compose up --build              # db :5432, api :8000, web :3000
# API 文档: http://localhost:8000/docs
```

详见 [Getting Started](Getting-Started)。

## 试用流程(5 分钟)

1. `POST /api/documents` 上传一份企业文档(如产品说明、规章制度)
2. `POST /api/documents/{id}/process` 触发 LLM 归纳 + 抽取
3. `GET /api/ontology/object-types` 看本体草案 → `POST /api/review/object_type/{id}/approve` 审核
4. `GET /api/objects/graph` 拿图谱在前端可视化,或让 AI 应用走 REST/MCP 查询

完整接口说明见 [API Reference](API-Reference)。

## 文档导航

| 页面 | 内容 |
|---|---|
| [Architecture](Architecture) | 数据模型、LLM 管线、provenance 徽章机制、关键设计决策 |
| [Getting Started](Getting-Started) | 环境搭建、Docker / 本地开发、环境变量、常见问题 |
| [API Reference](API-Reference) | REST API 全量端点与调用示例 |
| [Roadmap](Roadmap) | 周里程碑(W1-W4)、范围 IN/CUT、Phase 2 规划、Issue 跟踪 |
| [Industry Templates](Industry-Templates) | 行业本体模板机制、本体工程原则、垂直行业战略 |

## 当前状态

项目处于 **W1 骨架完成** 阶段:数据模型与核心 API 已就绪,LLM 管线可跑通,前端为最小图浏览。待办任务全部以 [Issues](https://github.com/lx307697527/ontology-fondury/issues) 跟踪,按 W1-W4 里程碑分组。
