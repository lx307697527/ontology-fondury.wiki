# Getting Started

## 前置要求

- Docker + Docker Compose(推荐路径)
- 或本地开发:Python 3.12、Node.js 20+、PostgreSQL 16

## 一键启动(Docker)

```bash
cp backend/.env.example backend/.env   # 编辑填入 LLM_API_KEY / LLM_BASE_URL / LLM_MODEL
docker compose up --build
```

| 服务 | 地址 |
|---|---|
| PostgreSQL | `localhost:5432`(fondry/fondry) |
| API | http://localhost:8000(Swagger 文档 `/docs`) |
| Web | http://localhost:3000 |

## 本地裸跑后端

```bash
cd backend
pip install -e ".[dev]"
uvicorn app.main:app --reload
```

## 本地裸跑前端

```bash
cd frontend
npm install
npm run dev        # http://localhost:3000,默认代理 API 到 :8000
```

## 环境变量

| 变量 | 说明 | 示例 |
|---|---|---|
| `DATABASE_URL` | PostgreSQL 连接串(docker compose 内已含默认值) | `postgresql+psycopg://fondry:fondry@localhost:5432/fondry` |
| `LLM_BASE_URL` | 任意 OpenAI 兼容服务 | `https://api.deepseek.com/v1` |
| `LLM_API_KEY` | LLM 服务密钥 | `sk-xxx` |
| `LLM_MODEL` | 模型名 | `deepseek-chat` / `glm-4.7` / `gpt-4o-mini` |

> DeepSeek / GLM / Qwen 等 OpenAI 兼容服务均可,改 `LLM_BASE_URL` + `LLM_MODEL` 即可切换。

## 5 分钟试用

```bash
# 1. 上传文档
curl -F "file=@规章制度.docx" http://localhost:8000/api/documents

# 2. 触发 LLM 归纳 + 抽取(拿上一步返回的 id)
curl -X POST http://localhost:8000/api/documents/1/process

# 3. 查看本体草案 → 审核
curl http://localhost:8000/api/ontology/object-types
curl -X POST http://localhost:8000/api/review/object_type/1/approve -H 'Content-Type: application/json' -d '{"note": "ok"}'

# 4. 拿图谱
curl http://localhost:8000/api/objects/graph
```

打开 http://localhost:3000 即可图浏览。

## 常见问题

- **`process` 报 LLM 超时/鉴权失败**:检查 `backend/.env` 的 `LLM_API_KEY` / `LLM_BASE_URL`;每次调用记录在 `extraction_runs` 表,先看错误信息。
- **中文分块质量差**:分块逻辑在 `backend/app/services/parsing.py`,当前按段落启发式,改进见 Issue(评估集)。
- **想重跑抽取**:删除文档(`DELETE /api/documents/{id}`)级联清理其产物,重新上传即可。
