# InsightSQL

**面向分析场景的自然语言数据分析助手** · Python · FastAPI · MySQL · LLM · Schema Linking

InsightSQL 将业务问题转化为可审阅、可执行的 SQL，并把查询结果整理成分析摘要。项目聚焦 Text-to-SQL 的工程链路：从数据结构检索、指标语义理解、多表 Join 推理，到查询权限控制、执行反馈和报告生成。

## 产品能力

- **自然语言查询**：通过 REST API 或内置 Web 界面提问，支持同步响应和 SSE 流式输出。
- **Schema Linking**：按问题召回候选数据表与字段，并推理关联路径，减少大 Schema 下的无关上下文。
- **指标语义检索**：结合业务指标定义、依赖关系与 SQL 模板，为问题补充业务口径。
- **多步分析 Agent**：把复杂问题拆分为有依赖关系的查询步骤，执行、重试并汇总为 Markdown 报告。
- **查询安全**：校验 SQL、应用角色与区域约束，并对敏感结果做脱敏。
- **运行诊断**：记录查询耗时与执行信息，对数据库错误分类，并支持慢查询诊断。

## 架构

```text
Web UI / API Client
        │ REST / SSE
        ▼
FastAPI ── Query Parser ── Agent Planner (optional)
                             │
               Schema Linking + Indicator Retrieval
                             │
                      Prompt Builder → LLM
                             │ SQL
               Security → MySQL → Result Formatter
                             │
                    Analysis Report
```

核心模块：`api_service.py` 提供服务入口；`main.py` 编排单轮查询；`schema_linker.py` 组织表、字段和 Join 检索；`agent_planner.py` 处理多步分析；`security.py` 与 `database.py` 负责安全执行；`report_generator.py` 生成报告。

## 快速启动

要求 Python 3.12+、[uv](https://docs.astral.sh/uv/) 和可访问的 MySQL 8 数据库，以及兼容 OpenAI API 的模型服务。

```powershell
cd chatbi_mvp
uv sync
Copy-Item .env.example .env
```

编辑 `.env`，填写模型密钥、数据库连接和业务配置。启动 API 与内置页面：

```powershell
uv run uvicorn api_service:app --reload
```

访问 `http://127.0.0.1:8000` 使用界面，`http://127.0.0.1:8000/docs` 查看 API 文档。MySQL 示例服务可通过 `docker compose up -d` 启动；首次使用需导入自己的业务表结构和样例数据。

## 配置

在 `.env` 中配置以下变量（密钥仅放本地环境，不要提交）：

| 变量 | 用途 | 示例 |
|---|---|---|
| `OPENAI_API_KEY` | 模型服务密钥 | `your-key` |
| `OPENAI_BASE_URL` | OpenAI 兼容 API 地址 | `https://api.openai.com/v1` |
| `LLM_MODEL` | SQL 生成模型 | `gpt-4` |
| `DB_HOST` / `DB_PORT` | MySQL 地址 | `127.0.0.1` / `3307` |
| `DB_USER` / `DB_PASSWORD` | MySQL 凭据 | 本地配置 |
| `DB_NAME` | 业务数据库 | `chatbi_mvp` |
| `FEATURE_SCHEMA_LINKING` | 启用 Schema Linking | `true` |
| `FEATURE_INDICATOR_RAG` | 启用指标检索 | `true` |

完整默认值见 `config.py`。本地 MySQL 的 Compose 示例把宿主机 `3307` 映射到容器 `3306`。

## API 示例

```http
POST /api/v1/query
Content-Type: application/json

{"question":"统计近三个月各地区的销售额","source_id":"mysql_main"}
```

流式端点 `POST /api/v1/query/stream` 通过 SSE 推送 SQL、查询结果和错误事件；`GET /health` 可用于健康检查。

## Agent 示例

```powershell
uv run python agent_planner.py "分析近半年的利润变化情况"
```

使用 `--plan-only` 仅查看分析计划。Agent 可以配置失败重试、失败跳过策略和中间结果存储后端，适合拆解趋势、对比和归因类问题。

## 验证

```powershell
uv run pytest -q
```

测试覆盖 SQL 安全策略、运行时装配、API 参数合并、数据库异常分类、查询计划与报告回退逻辑。完整端到端查询还需要有效的模型服务凭据和已准备好的业务数据库。

## 技术栈

Python 3.12 · FastAPI · Pydantic · MySQL / PyMySQL · OpenAI-compatible LLM · ChromaDB · LangChain · pytest · uv

## 简历项目描述

**InsightSQL｜自然语言数据分析平台**：基于 FastAPI 与 MySQL 构建 Text-to-SQL 分析服务，实现 Schema Linking（表/字段召回与 Join 路径推理）、业务指标语义检索及 Plan-and-Execute 多步分析 Agent；设计只读 SQL 安全校验、区域级数据约束与敏感字段脱敏机制，支持 SSE 流式查询、错误分类和结构化报告输出。
