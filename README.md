# 电商问数 shopkeeper-agent

一个面向电商数仓的自然语言问数 Agent：用户用中文提问，系统自动检索字段、指标和字段取值，交给大模型分步推理生成 SQL，查询数据仓库后把过程和结果流式返回前端。

## 简介

项目分两条主线：

- **元数据知识库构建**：从数仓中抽取表、字段、指标和字段真实取值，分别写入 MySQL（结构化元数据）、Qdrant（字段与指标向量）、Elasticsearch（字段取值全文索引）。
- **自然语言问数**：关键词抽取 → 字段、指标、取值三路并行召回 → 召回结果合并与上下文构建 → 信息过滤与补全 → SQL 生成、校验、修正、执行 → 结果流式返回。

技术栈：`FastAPI` + `LangGraph` + `LangChain` + `MySQL` + `Qdrant` + `Elasticsearch` + `TEI(Embedding)` + `React` + `Vite` + `Tailwind CSS`。

## 使用步骤

### 1. 准备环境

- Python `>= 3.14`
- `uv`
- Docker 与 Docker Compose
- Node.js 与 `pnpm`

### 2. 安装后端依赖

```bash
uv sync
```

### 3. 配置大模型 API Key

```bash
cp .env.example .env
```

把 `.env` 中的 `LLM_API_KEY` 替换成真实密钥：

```bash
LLM_API_KEY=your_real_api_key
```

默认配置使用兼容 OpenAI 接口的硅基流动服务，如需更换模型平台，修改 `conf/app_config.yaml` 中的 `model_name` 和 `base_url`：

```yaml
llm:
    model_name: Pro/zai-org/GLM-5.1
    api_key: ${oc.env:LLM_API_KEY}
    base_url: https://api.siliconflow.cn/v1
```

### 4. 准备 Embedding 模型

项目通过 `TEI` 加载 `BAAI/bge-large-zh-v1.5`。模型文件体积较大，需要先下载到 Docker 挂载目录：

```bash
uv run hf download BAAI/bge-large-zh-v1.5 --local-dir docker/embedding/bge-large-zh-v1.5
```

手动下载时，解压到 `docker/embedding/bge-large-zh-v1.5` 目录下即可。

### 5. 启动 Docker 基础服务

```bash
docker compose -f docker/docker-compose.yaml up -d
```

| 服务          | 端口   |
| ------------- | ------ |
| MySQL         | `3306` |
| Elasticsearch | `9200` |
| Kibana        | `5601` |
| Qdrant        | `6333` |
| Embedding     | `8081` |

`docker/mysql/meta.sql` 和 `docker/mysql/dw.sql` 会在 MySQL 容器首次启动时自动初始化元数据库和示例数仓。默认数据库账号为 `shopkeeper`，密码见 `docker/docker-compose.yaml` 与 `conf/app_config.yaml`，两边需保持一致。

### 6. 构建元数据知识库

```bash
uv run python -m app.scripts.build_meta_knowledge -c conf/meta_config.yaml
```

这一步会把表字段元数据写入 MySQL，把字段和指标向量写入 Qdrant，并把字段真实取值写入 Elasticsearch。

### 7. 启动后端

```bash
uv run fastapi dev main.py
```

接口地址：`POST http://127.0.0.1:8000/api/query`

请求示例：

```json
{
    "query": "统计华北地区的销售总额"
}
```

SSE 消息类型：`progress`（节点执行进度）、`result`（最终查询结果）、`error`（异常消息）。

### 8. 启动前端

```bash
cd frontend
pnpm install
pnpm dev
```

前端默认通过 Vite 代理把 `/api` 转发到 `http://127.0.0.1:8000`。需要修改后端地址时：

```bash
cd frontend
cp .env.example .env
```

```bash
VITE_DEV_PROXY_TARGET=http://127.0.0.1:8000
```
