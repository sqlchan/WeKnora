# WeKnora 部署与知识库问答分析记录

> 记录日期：2026-12-25  
> 部署对象：`10.33.57.61`（内网主机，SSH 端口 `55555`）  
> 部署目录：`/opt/WeKnora`  
> 问答分析对象：会话 `c7d13da0-fbe0-4887-b6da-eaf691d04090`（《撞倒闯红灯行人责任判定》）  
> 说明：本记录保留部署配置、排查结论和流程分析，**不保存 SSH 密码、应用登录密码、数据库密码、Redis 密码、JWT/AES/签名密钥或任何模型 API Key**。状态、耗时和日志均反映当时实测，其中问答数据对应 `2026-12-21 17:32` 的快照。

> 后续深度核验：查询全链路及最终提示词见[查询阶段深度记录](./weknora-query-deep-dive-2026-12-25.md)，入库摘要/问题生成见[入库阶段深度记录](./weknora-ingestion-deep-dive-2026-12-25.md)。三份文档以最新两篇的实测为准。

---

## 1. 部署摘要

| 项目 | 内容 |
|---|---|
| 源码版本 | 本地仓库 `E:\ai\code\git\WeKnora`，分支 `main`，提交 `3b7f18c988802a65b27a2dbecc6df4bb3122e087` |
| 部署方式 | Docker Compose；使用 `git archive HEAD` 导出的源码上传到 `/opt/WeKnora` |
| 镜像版本 | `WEKNORA_VERSION=main`；app、docreader、ui 三个镜像的 `org.opencontainers.image.revision` 均与源码提交 `3b7f18c…` 一致 |
| 运行服务 | `WeKnora-frontend`、`WeKnora-app`、`WeKnora-docreader`、`WeKnora-postgres`、`WeKnora-redis`，另有一次性初始化容器 `weknora-docreader-auth-init-1` |
| Web 界面 | http://10.33.57.61:28130 |
| 后端 API | http://10.33.57.61:28131 （`/health` 返回 `{"status":"ok"}`） |
| 数据卷 | `weknora_postgres-data`、`weknora_data-files`、`weknora_docreader-auth` |
| 数据库迁移 | 启动时自动从版本 `0` 迁移到 `147` |

### 1.1 为什么固定为 `main`，而不是 `latest`

首次部署时 `WEKNORA_VERSION=latest` 拉到的 `v0.9.1` 镜像是 2026-11-24 构建的旧版本。它缺少当前源码所需的 `/app/docreader/init_token.py`，导致 `docreader-auth-init` 退出码 2。随后核对镜像标签：

- `wechatopenai/weknora-app:main`：revision `3b7f18c…`，与源码一致；
- `wechatopenai/weknora-ui:main`：revision `3b7f18c…`；
- `wechatopenai/weknora-docreader:main`：revision `3b7f18c…`，包含 token 初始化脚本。

最终统一改用 `main` 镜像，`docreader-auth-init` 正常退出（状态码 0，属于一次性任务），其余服务通过健康检查。之后不要在该部署上随意把 `.env` 改回 `latest` 并 `docker compose pull`，否则可能再次造成镜像与源码不匹配。

### 1.2 镜像离线导入

部署时目标主机不能直接访问 Docker Hub/GitHub，且原先的出口代理不可用。采用的方案是：

1. 在可联网的本地机器上直接从可访问的镜像缓存获取所需 `linux/amd64` 镜像层，并校验层 SHA-256；
2. 组装为 Docker 可加载的 tar，上传到目标主机并核对 tar 的 SHA-256；
3. 在目标主机 `docker load`，再给镜像打上 Compose 所需的标准标签；
4. 加载完成后清理临时 tar。

最终使用的镜像均为官方镜像内容的缓存副本，标签与 revision：

| Compose 镜像 | 说明 |
|---|---|
| `wechatopenai/weknora-ui:main` | 前端，revision `3b7f18c…` |
| `wechatopenai/weknora-app:main` | 后端，revision `3b7f18c…` |
| `wechatopenai/weknora-docreader:main` | 文档解析服务，revision `3b7f18c…` |
| `paradedb/paradedb:v0.25.11-pg17` | PostgreSQL + ParadeDB 扩展 |
| `redis:7.0-alpine` | 队列/缓存 |

### 1.3 网络覆盖配置

共享宿主机已存在 46 个 Docker bridge 子网，默认地址池耗尽，直接 `docker compose up` 报错：

```text
could not find an available, non-overlapping IPv4 address pool
```

因此在 `/opt/WeKnora/docker-compose.override.yml` 为两个网络指定了不与现有子网冲突的地址：

```yaml
services: {}
networks:
  docreader-network:
    driver: bridge
    ipam:
      driver: default
      config:
        - subnet: 172.34.251.0/24
  WeKnora-network:
    driver: bridge
    ipam:
      driver: default
      config:
        - subnet: 172.34.252.0/24
```

该文件是部署专用配置，不属于上游 Compose 文件；排障时需保留。

### 1.4 `.env` 中值得记录的配置

`.env` 位于 `/opt/WeKnora/.env`，权限 `600`。以下只记录非敏感配置：

```dotenv
WEKNORA_VERSION=main
FRONTEND_PORT=28130
APP_PORT=28131
LOG_LEVEL=info
APP_EXTERNAL_URL=http://10.33.57.61:28130
FRONTEND_BASE_URL=http://10.33.57.61:28130
```

部署时生成了独立的随机值并写入以下敏感变量，不在本记录中保存：

- `DB_PASSWORD`
- `REDIS_PASSWORD`
- `JWT_SECRET`
- `SYSTEM_AES_KEY`
- `SYSTEM_SIGNING_KEY`

### 1.5 模型配置与 SSRF 白名单

在界面中配置了两个远程模型：

| 模型 | 类型 | Base URL | 说明 |
|---|---|---|---|
| `EB-DeepSeek-Flash` | KnowledgeQA（对话） | `http://lanz.hikvision.com/v3/openai/model` | 也用于摘要、标题生成 |
| `Qwen3-Embedding-0.6B` | Embedding | `http://lanz.hikvision.com/v3/maas/openai/model` | 1024 维 |

首次保存模型时报错：

```text
SSRF validation failed: hostname lanz.hikvision.com resolves to restricted IP 10.1.67.211: private IP address
```

原因：`lanz.hikvision.com` 是可信内网模型服务，但解析到 `10.1.67.x` 私有地址，被 SSRF 防护拦截。

修复：在 `/opt/WeKnora/.env` 增加：

```dotenv
SSRF_WHITELIST_EXTRA=searxng,qdrant,milvus,weaviate,doris-fe,doris-be,minio,lanz.hikvision.com
```

注意：自定义 `SSRF_WHITELIST_EXTRA` 会覆盖 Compose 默认值，因此必须保留内置服务名，再追加可信模型域名。修改后通过 `docker compose up -d --pull never --no-build` 重建受影响容器。已在 app 容器内确认：

- 环境变量生效；
- 应用日志显示 `SSRF whitelist applied (0 primary entries, extra=true)`；
- 容器可解析并访问 `lanz.hikvision.com`（HTTP 返回 302，来自 OpenResty）。

### 1.6 常用运维命令

```bash
cd /opt/WeKnora
docker compose ps -a
docker compose logs --tail=100 app
docker compose logs --tail=100 docreader
# 修改 .env 或 override 后，用本地已导入镜像重建，避免尝试联网拉取
docker compose up -d --pull never --no-build
curl http://127.0.0.1:28131/health
curl -I http://127.0.0.1:28130/
```

当时验证结果：前端首页 HTTP 200，后端 `/health` HTTP 200；`frontend`、`app`、`docreader`、`postgres` 运行正常，`app` 与 `docreader` 为 healthy；通过前端代理调用 `/api/v1/auth/login`、`/api/v1/auth/register` 返回正常的参数校验 400，说明代理到后端链路正常。

---

## 2. 知识库与问答实例

### 2.1 “交通”知识库配置

| 配置 | 值 |
|---|---|
| 知识库 ID | `c8f5c37f-9b10-49a9-86d4-2e681c814172` |
| 名称/类型 | 交通 / `document` |
| 嵌入模型 | `2f16c2dc-3a8e-4668-866c-72fcb35739cf`（Qwen3-Embedding-0.6B） |
| 摘要模型 | `7833eb7f-604e-45d1-86a5-327d6fd7778b`（EB-DeepSeek-Flash） |
| 重排模型 | 未配置（`rerank_model_id` 为空） |
| 父块大小 | 4096 |
| 子块大小 | 384 |
| 重叠 | 80 |
| 父子分块 | 开启（`enable_parent_child=true`） |
| 分块策略 | `auto` |
| 索引策略 | `vector_enabled=true`、`keyword_enabled=true`、`wiki_enabled=false`、`graph_enabled=false` |
| 自动生成问题 | 开启，目标每块 3 个；实测188/253个文本块成功获得问题，详见[入库深度记录](./weknora-ingestion-deep-dive-2026-12-25.md) |
| 信息抽取/画像 | 关闭 |
| 多模态 | 未启用视觉模型；该次文档图文处理跳过 |

### 2.2 入库和检索机制

入库链路（实际处理 span）：

```text
上传 DOCX
  → DocReader 解析
  → 父子分块
  → 子块向量化
  → 关键词索引
  → 生成摘要、扩展问题
  → 解析完成、启用
```

查询链路：

```text
LoadHistory
  → MemoryRecall（本次跳过）
  → QueryUnderstand（问题改写 + 意图分类）
  → SearchParallel：向量召回 + BM25 关键词召回
  → RRF 融合
  → Rerank（未配置模型，跳过）
  → Merge：子块命中 → 父块上下文，折叠同一父块
  → FilterTopK
  → IntoChatMessage
  → ChatCompletionStream
```

三篇文档均已 `parse_status=completed`、`enable_status=enabled`，摘要状态均为 `completed`：

| 文档 | 父块 `parent_text` | 文本子块 `text` | 摘要 `summary` | 向量记录数 |
|---|---:|---:|---:|---:|
| 中华人民共和国道路交通安全法.docx | 1 | 14 | 1 | 57 |
| 第一章 物防和技防建设1.docx | 13 | 183 | 1 | 547 |
| 第一章 物防和技防建设2.docx | 4 | 56 | 1 | 216 |
| **合计** | **18** | **253** | **3** | **820** |

法律文档的 57 条向量记录构成：

```text
14 个文本子块 × (1 条原文 + 3 条生成问题) = 56 条
+ 1 条摘要向量 = 57 条
```

父块 `parent_text` 不作为向量检索对象，只用于命中子块后的上下文回填。全部向量维度为 1024。

> **2026-12-25 复核修正**：上面是最终索引行的准确统计，但“每块3个问题”只是配置目标，不是全部块的实况。`chunks.metadata.generated_questions` 逐块核验结果为：188个文本块各有3个问题，共564个；另65个块没有生成问题，其中2个纯图片块被主动过滤，63个块因上游HTTP 503限流失败且未被异步任务重试。820条向量的完整分解为253条原文 + 564条成功生成问题 + 3条摘要。提示词全文、失效原因、逐批统计见[入库阶段深度记录](./weknora-ingestion-deep-dive-2026-12-25.md)。

---

## 3. 指定会话的实际问答流程

### 3.1 会话与配置

- 会话标题：撞倒闯红灯行人责任判定
- 用户问题：`开车撞倒闯红灯的人怎么判`
- 时间：2026-12-21 17:32:37（Asia/Shanghai）
- 请求 ID：`zNtiRsYCP3RD`
- 智能体：`builtin-quick-answer`（快速问答，`agent_enabled=false`，不是 ReAct/自主 Agent）
- 知识库：只选择“交通”
- 联网搜索：关闭
- 首轮无历史；记忆召回因 workspace disabled 跳过

### 3.2 实际时间线和关键数据

| 阶段 | 实际情况 |
|---|---|
| 收到请求 | 17:32:37.471；实际总耗时约 **8.11 秒** |
| QueryUnderstand | 17:32:37.496 → 38.647，约 **1.15 秒**；调用 EB-DeepSeek-Flash，`temperature=0.3`、`max_tokens=150`、关闭 thinking、非流式；输入 2364 tokens、输出 26 tokens，总 2390 |
| 改写/意图原始结果 | `{"rewrite_query":"开车撞倒闯红灯的人怎么判","intent":"kb_search","image_description":""}` |
| 查询向量 | 调用 Qwen3-Embedding-0.6B；向量 1024 维；耗时约 240 ms |
| 双路召回 | 日志 `embedding_top_k=10`、`vector_threshold=0.5`、`keyword_threshold=0.3`；底层向量 topK=50、关键词 topK=50。向量返回 50 条（分数约 0.6671～0.5496），关键词返回 50 条（约 7.1136～2.4940） |
| 融合 | RRF 融合后 40 个去重候选，取前 10；10 条全部来自《中华人民共和国道路交通安全法.docx》 |
| 重排 | **跳过**：`empty_model_id` |
| 合并 | 10 个子块全部指向同一父块 `e4df0dca-da5b-4a14-9d25-c08869c678a4`（3777 字）；合并后 **1 条**。日志 `chunk_merge duration_ms=12` |
| 最终引用分 | `0.8919749080683539`，这是归一化 RRF 融合分，不是余弦相似度/正确率 |
| 生成 | 流式调用 EB-DeepSeek-Flash，首字 TTFB **3404 ms**，首内容 chunk 17:32:40.876；约 17:32:45.48 正常停止。`prompt_tokens=3725`、`completion_tokens=503`、`total_tokens=4228`、缓存命中 256 |
| 会话标题 | 异步用同一模型生成，额外消耗 384 tokens |
| 引用 | 最终 `knowledge_references` 1 条，却对应 10 个子块命中折叠后的父块；UI 的“1 条引用结果”不等于只召回 1 条 |

### 3.3 为什么结果显示只有 1 条引用

法律文档 3777 字，不超过父块 4096 字，整个已上传正文形成一个 `parent_text`。10 个命中子块同属该父块，合并阶段按父块折叠，所以 UI 的 `knowledge_references` 只有 1 条，内容为完整 3777 字父块。

合并组件会为父块附加引用来源，模型实际看到按 `chunk_index` 排序的子块句柄，可用 `<ref id="chunk://N"/>` 指向具体子块。持久化的知识引用中 `sub_chunk_id` 列出的是进入前 10 的 10 个子块。父块折叠逻辑见 `internal/application/service/chat_pipeline/filter_top_k.go`；引用来源展开见 `citation_sources.go`。

### 3.4 QueryUnderstand 具体拆解

相关实现：`internal/application/service/chat_pipeline/query_understand.go`。

1. 进入阶段先执行 `RewriteQuery = 原 Query`，保证模型失败时仍可用原问题。
2. `EnableRewrite=true`，且有图片时即使关闭改写也会调用视觉模型；本次无图片。
3. 历史由 LoadHistory 带入，本次 `history_rounds=0`。有历史时会格式化成 `User question` / `Assistant answer` 对。
4. 文本模型选择：优先 `QueryUnderstandModelID`；本次未配置，使用会话的 `EB-DeepSeek-Flash`。带图片时优先视觉模型或 VLLM；本次无图片。
5. System prompt 实际约 9265 字符，要求模型一并完成：
   - Task 1：基于历史消解指代、补全省略，保留实体、关键词、语言、格式和原意，不生成“请搜索知识库”类元指令；
   - Task 2：在 9 个意图中按优先级选一个；
   - Task 3：有图片时输出详细画面描述与完整 OCR；无图片时输出空串；
   - 仅输出 JSON：`{"rewrite_query":"string","intent":"string","image_description":"string"}`。
6. User prompt 本次仅包含：日期 `2026-12-21 Monday`、原问题、`<no_image_attached />`、`<no_document_attached />`；历史为空。
7. 调用参数：Temperature 0.3，max_tokens 150（有图片时 2048），thinking=false，非流式；用量记录 purpose=`query_rewrite`。
8. 解析：严格 JSON → 容忍 Markdown/多余文字的 `{...}` 截取 → 截断 JSON 的字符串字段抢救（截断的 rewrite/intent 不接受，部分 image_description 可接受）→ 失败则保留原问题、Intent 空、走检索回退。
9. 意图归一化：小写、`-`/空格转 `_`；只接受 9 个合法值；未知值变成空字符串，`NeedsKBRetrieval()` 将空值按需要检索处理。
10. 本次模型原始输出与解析一致：`rewrite_query` 原样、`intent=kb_search`、`image_description=""`；严格 JSON 一次解析成功，耗时 1151 ms。

**为什么改写没变化：** 首轮无历史、无指代和省略，原问题语义完整。提示词强调保留原意和表达方式，不要求把“闯红灯”等口语词扩写成法言法语，也不生成多个查询或 HyDE。因此“原样返回”符合当前提示词设计，但本次没有产生额外检索收益，却花了约 1.15 秒和 2390 tokens。

可优化方向：首轮且问题已自包含时跳过改写；为检索单独配置更快的小模型；或在检索专用改写中加入领域同义词/法律术语规范化，但不替换最终给用户的原问题。

### 3.5 意图路由总表

判定入口：`internal/types/chat_manage.go` 的 `NeedsRetrieval()`；默认模板：`config/prompt_templates/intent_prompts.yaml`。

| 意图 | 检索 | 处理/提示词 |
|---|---|---|
| `kb_search` | 是 | 默认 RAG，走知识库检索 |
| `clarification` | 是 | 与 `kb_search` 一样检索；当前没有单独反问/澄清模板 |
| 空字符串/未知 | 是（安全回退） | 同 `kb_search`；改写关闭、模型失败、解析失败也会落到这里 |
| `web_search` + 联网开启 | 是 | 进入普通 Search：KB 搜索和 web 搜索并发；有 KB 目标时仍会查 KB |
| `web_search` + 联网关闭 | 否 | 使用联网不可用模板：告知当前无法联网、可为通用知识但提示可能过期，并建议启用联网或查外部来源 |
| `greeting` | 否 | 专用问候模板：简短自然问候/感谢/告别，可简介能力 |
| `chitchat` | 否 | 专用闲聊模板：通用知识自然回答，可建议更具体地使用知识库 |
| `follow_up` | 否 | 专用追问模板：基于已有对话历史，不重新检索；改写结果用于把追问变自包含 |
| `summarize` | 否 | 专用摘要模板：基于历史总结当前对话；涉及知识库/文档应归 `kb_search` |
| `image_only` | 否 | 专用图片模板：仅分析本轮图片；非视觉模型使用 QueryUnderstand 生成的图片描述/OCR |
| `doc_only` | 否 | 专用文档模板：仅分析本轮附件文档，附件正文注入用户消息 |

非检索分支的具体动作：

1. QueryUnderstand 在 `!NeedsRetrieval()` 时调用 `applyIntentPromptOverride`：优先智能体级 `intent_prompts[intent]`，其次全局默认模板，写入 `SystemPromptOverride`。
2. SearchParallel、实体抽取、rerank、merge、filter-top-k、数据分析都跳过。
3. `IntoChatMessage` 走 `no-search`：以清洗后的 `RewriteQuery` 为当前问题，按需附加图片描述、引用上下文、附件；不生成检索上下文、不产生知识引用。
4. 最终仍正常调用对话模型。`prepareMessagesWithHistory` 用 SystemPromptOverride 替换默认 RAG 系统提示词，并追加统一的数据边界、输出规则；保留历史和可用图片。
5. 本次部署的内置快速问答没有配置 agent 级意图提示词覆盖；`enable_rewrite=true`，无专门 QueryUnderstand 模型。

---

## 4. 关键发现

### 4.1 根因一：上传的法律文档本身不完整

原始文件 `/opt/docker/volumes/weknora_data-files/_data/10000/93b8cdfd-af42-4025-bedb-bb1bec8e10e7/1797845202866696251.docx`：

- 89 个非空段落，总正文约 3600 字；
- 正文仅到 **第二十四条** 结束；
- 目录列出了第三至第八章标题，但第三至八章只有标题，没有正文；
- 原始 DOCX 正文及全部入库 chunks / embeddings 中均检索不到“闯红灯”；
- 文档摘要也明确写着“包含目录及第一章总则、第二章车辆和驾驶人的全部内容”，说明模型/摘要知道它是摘录。

所以模型在回答结尾说“本次检索材料未包含第四章、第五章、第七章”是正确识别资料缺失，不是检索漏召回。**首要修复是上传完整法律及配套司法解释。**

### 4.2 根因二：模型补充了知识库外的法律结论

最终回答中只有两个行内引用：

1. “行人应当遵守交通信号、闯红灯本身存在过错”后引用 `a1e3972b-d0e2-4b39-a2c2-c5771f5a818c`。实际该块是 `chunk_index=0`，仅含法律名称、修正历史和目录，不含上述文字；属**引用错配**。
2. “驾驶人应当遵守法律法规、按操作规范安全驾驶、文明驾驶”后引用 `0b6bf393-f558-4d82-bed6-a3027ea14c8f`。该块为 `chunk_index=12`，包含第二十二条原文，引用有效。

其余责任划分、交通肇事罪“1 死/3 重伤且主全责”、交强险/商业险赔偿等结论没有引用，且在已入库资料中找不到依据，是模型依赖参数知识补写。对法律问答而言是高优先级风险：回答口吻确定，但并非都有知识库证据。

### 4.3 根因三：无重排、整篇单父块、目录被生成问题放大

- 重排模型为空，日志 `Rerank skip reason="empty_model_id"`，直接使用 RRF 顺序。
- 3777 字全文小于 4096 字父块上限，只有一个父块，所有 10 个命中被折叠成 1。
- 目录型/纯标题子块也生成了 3 个扩展问题：
  - `chunk_index=1`，正文仅 87 字（目录后半段），生成问题包括“第五章交通事故处理主要规定了哪些内容？”“第六章执法监督包括哪些监督机制？”等，但该块无实质正文；
  - `chunk_index=4`，正文仅 12 字（“第二章 车辆和驾驶人”标题），也生成 3 个关于第二章内容的问题；
  - 这些合成问题被向量化后可被召回，导致目录/标题块排名靠前：本次目录块排名第 2（0.8846），12 字标题块也进入前 10。

这会让“命中第五章/第二章相关问题”的假象出现，实际打开只有标题或目录。

### 4.4 其他观察

- 一次提问实际有至少 3 次模型消耗：问题理解（2390 tokens）、最终回答（4228 tokens）、异步标题（384 tokens）。
- `agent_duration_ms` 字段为 0，不代表未耗时；实际耗时看请求日志 latency/TTFB。
- 助手回答保存后日志显示 `Skipping message index ... chat history config not set`，回答不会反向进入知识库。
- `knowledge_references` 持久化 1 条并不表示只检索 1 条。

---

## 5. 改进建议（按优先级）

1. **P0 — 补齐资料**：上传完整现行《道路交通安全法》以及需要的实施条例、司法解释等；可替换旧文档后重建。重新询问并核对能检索到第四章、第五章、第七章具体条款及“闯红灯”相关条文。
2. **P0 — 防范无依据法律结论**：降低生成温度（本次 0.7），明确要求仅依据检索证据、不确定就说明缺少依据；将知识库结论与模型常识分开；增加引用核验，特别是禁止用目录/标题块支撑实体结论。
3. **P1 — 治理自动生成问题**：对目录、纯标题、过短、低信息密度块禁用生成问题；或只允许问题从该块正文可直接回答的内容生成。该法律文档的可考虑关闭自动问题。
4. **P1 — 改善分块与父子块策略**：法律文本按章/条结构分块，考虑缩小父块到适当粒度，避免整篇只有一个父块，降低同父块命中折叠后的信息多样性损失。
5. **P1 — 配置重排模型**：当前阶段完全被跳过；配置可用 reranker 可改善排序精度，但不能补出未上传的法条。
6. **P2 — 优化 QueryUnderstand 成本/收益**：首轮自包含问题可跳过改写；或单独配置轻量 `query_understand_model_id`；若要让口语问题更好对齐法条术语，可增加受控的检索专用同义词/术语规范化，同时保留最终回答使用原始问题。
7. **P2 — 运维**：固定 `WEKNORA_VERSION=main` 与当前源码 revision；保留 override 中显式网络；升级前核对镜像 revision 与源码、备份数据库卷和加密密钥；不要把 `.env` 或任何凭据提交到仓库。

---

## 6. 证据索引与复核方法

### 6.1 代码位置

| 主题 | 路径 |
|---|---|
| QueryUnderstand 主流程 | `internal/application/service/chat_pipeline/query_understand.go` |
| QueryUnderstand 解析/归一化/提示词覆盖测试 | `internal/application/service/chat_pipeline/query_understand_test.go` |
| 意图枚举与 NeedsRetrieval 规则 | `internal/types/chat_manage.go` |
| 意图专用提示词默认模板 | `config/prompt_templates/intent_prompts.yaml` |
| 改写/意图分类默认提示词 | `config/prompt_templates/rewrite.yaml` 及 `internal/config/config.go` 的模板回填 |
| 非检索消息构造 | `internal/application/service/chat_pipeline/into_chat_message.go` |
| 系统提示词覆盖、历史消息 | `internal/application/service/chat_pipeline/common.go` |
| 搜索（KB + web 并发） | `internal/application/service/chat_pipeline/search.go`、`search_parallel.go` |
| 父块折叠 | `internal/application/service/chat_pipeline/filter_top_k.go` |
| 引用来源展开 | `internal/application/service/chat_pipeline/citation_sources.go`、`references.go` |

### 6.2 本次采集的数据库证据（只读查询）

- `sessions`：`c7d13da0-fbe0-4887-b6da-eaf691d04090`；`agent_config.agent_id=builtin-quick-answer`、`knowledge_base_ids=[交通]`、`web_search_enabled=false`、`enable_rewrite=true`、`rerank_model_id=null`。
- `messages`：用户消息 `5b028d76-8b38-42b9-ad1c-e39d25cbd793`；助手消息 `dcfb6930-6476-403d-9965-f985222d62a6`；同一 request_id `zNtiRsYCP3RD`。
- `messages.knowledge_references[0]`：`id=75e26cdd-d01d-4ad0-904b-e947ca104772`，`score≈0.892`，内容为父块 3777 字，`parent_chunk_id=e4df0dca-da5b-4a14-9d25-c08869c678a4`，`sub_chunk_id` 列 10 个命中子块。
- `messages.agent_steps[0].tool_calls`：`query_understand` 1150 ms、`knowledge_search` 650 ms；`knowledge_search` 返回结果计数 1、doc_count=1、candidate_count=0（注意 candidate_count 与实际日志 40 个融合候选语义不同，以日志为准）。
- `chunks`：法律文档 1 个 `parent_text`（3777 字）、14 个 `text`、1 个 `summary`；`embeddings`：法律文档 57 条，所有文档 820 条，维度 1024。
- `models`：`EB-DeepSeek-Flash`（KnowledgeQA）和 `Qwen3-Embedding-0.6B`（Embedding），均 active。

### 6.3 日志定位示例

应用日志当时可按以下窗口提取（需在目标主机执行）：

```bash
docker logs WeKnora-app \
  --since '2026-12-21T17:32:30+08:00' \
  --until '2026-12-21T17:33:15+08:00' > /tmp/weknora-chat-app.log 2>&1
```

重点检索词/事件：`request_id=zNtiRsYCP3RD`、`stage=QueryUnderstand action=output`、`stage=Search action=plan`、`diagnostics.retrieval`、`stage=Rerank action=skip`、`stage=Merge action=parent_resolve`、`action=final_score`、`TTFB:first_answer_chunk`、`[LLM Usage]`。

数据库临时导出可只取脱敏后的会话字段，例如：

```sql
-- 会话
SELECT id, title, agent_config, enable_rewrite, rerank_model_id,
       embedding_top_k, keyword_threshold, vector_threshold, rerank_threshold
FROM sessions WHERE id = 'c7d13da0-fbe0-4887-b6da-eaf691d04090';

-- 消息元数据（content 可能较长，可按需截断）
SELECT id, role, is_completed, model_id, request_id, created_at,
       length(content) AS content_len, usage
FROM messages
WHERE session_id = 'c7d13da0-fbe0-4887-b6da-eaf691d04090'
ORDER BY created_at;

-- 法律文档分块统计
SELECT chunk_type, count(*), min(length(content)), max(length(content))
FROM chunks
WHERE knowledge_id = '93b8cdfd-af42-4025-bedb-bb1bec8e10e7'
  AND deleted_at IS NULL
GROUP BY chunk_type;
```

查询时请使用只读方式并注意数据库凭据管理；不要把完整 `.env`、模型 API Key、token 或日志中可能出现的认证头复制进文档/工单。
