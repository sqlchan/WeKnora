# WeKnora 入库阶段深度记录：摘要与子块问题到底是怎么生成的

> 记录日期：2026-12-25  
> 对象：`10.33.57.61:28130` 上部署的 WeKnora，“交通”知识库，三篇已入库文档  
> 源码版本：分支 `main`，提交 `3b7f18c988802a65b27a2dbecc6df4bb3122e087`  
> 复核方式：只读查询 PostgreSQL、读取容器日志、阅读同版本源码；没有重跑入库、没有改提示词或配置。  
> 时间：下文未特别说明均为 **Asia/Shanghai（+08:00）**。入库实际发生在 **2026-12-21 17:26:42–17:27:35**。

本文回答两个问题：**摘要的提示词是什么、怎么调用和保存；每个子块的问题是谁生成的、具体发给了模型什么、结果怎么进索引。**  
本文比上一份[部署与问答分析记录](./weknora-deployment-and-qa-analysis-2026-12.md)更深入。上一份记录了“每个子块生成 3 个问题”的配置目标；这次从数据库逐块核验后发现，**目标数不等于实际成功数，只有 188/253 个文本子块真的得到了 3 个问题**。今后回答应以本文的实测数为准。

> 后续追问：这些摘要和生成问题在用户提问时怎样被召回、RRF 后为什么又展开父块、最终提示词和引用落库是什么——见配套的[查询阶段深度记录](./weknora-query-deep-dive-2026-12-25.md)。其中用 2026-12-21 的实际问答验证了本文第 3 章预警的“目录块被自动问题推到前列”确实发生。

---

## 0. 先记住结论

1. **摘要和问题生成是两条独立的异步支路，不是串行，也不是把整篇文档丢给一次模型调用。**
2. **摘要：每篇文档 1 次调用，共 3 次，3 次都成功。** 一次调用同时产出 `summary / gist / topics / doc_type / typical_question` 五个字段，不是五次调用。生成后的 `summary` 存为文档描述，`gist + summary` 另建一个可检索的 `chunk_type=summary` 块。
3. **问题：每个合格的文本子块单独 1 次调用，模型一次输出 3 行问题。** 20 只是异步任务的批大小，不是把 20 个块放进一个提示词。实际向模型发出了 **251 次**子块问题请求：**188 次成功、63 次被上游限流**。成功的 188 个块各有 3 个问题，共 **564 个生成问题**。
4. **生成的问题不会变成新的 `chunks` 行。** 存在原块的 `chunks.metadata.generated_questions` 里，并在 `embeddings` 中另建独立向量/关键词记录；每条记录仍指向原来的子块。摘要块则是一个新的、单独的 `chunks` 行。
5. **两种提示词来自部署包内的 YAML 默认模板，语言变量实际都是 `zh-CN → Chinese (Simplified)`。** 摘要调用带 `system + user` 两条消息，开启 JSON 输出并附带代码生成的 JSON Schema；子块问题调用只有一条 `user` 消息，没有 system，也没有 `response_format`。
6. **63 个块没有生成问题的原因是上游 HTTP 503 / 业务码 5003 限流，不是这些块没被扫描。** Worker 把单个块调用失败吞掉并继续，最终仍返回成功；因此异步任务没有重试，文档也显示 `completed`。这是入库可观测性上的真实缺口。

### 0.1 最终数量（数据库实测）

| 文档 | 文本子块 `text` | 父块 `parent_text` | 摘要块 `summary` | 原始子块向量 | 成功生成的问题 | 摘要向量 | 向量总行数 |
|---|---:|---:|---:|---:|---:|---:|---:|
| 中华人民共和国道路交通安全法.docx | 14 | 1 | 1 | 14 | 42 | 1 | 57 |
| 第一章 物防和技防建设1.docx | 183 | 13 | 1 | 183 | 363 | 1 | 547 |
| 第一章 物防和技防建设2.docx | 56 | 4 | 1 | 56 | 159 | 1 | 216 |
| **合计** | **253** | **18** | **3** | **253** | **564** | **3** | **820** |

`820 = 253 条原始文本子块向量 + 564 条生成问题向量 + 3 条摘要向量`，全部为 `Qwen3-Embedding-0.6B` 的 1024 维向量。

### 0.2 问题生成的实际覆盖率

| 文档 | 有 3 个问题的块 | 没发送问题请求的块 | 发出但被限流的块 | 有问题的块占全部文本块 |
|---|---:|---|---|---:|
| 道路交通安全法 | 14/14 | 无 | 无 | 100% |
| 物防和技防建设1 | 121/183 | `chunk_index=6,78`：内容只有 Markdown 图片引用，被明确过滤 | `chunk_index=102–161`，连续 60 块 | 66.1% |
| 物防和技防建设2 | 53/56 | 无 | `chunk_index=43,44,45` | 94.6% |
| **合计** | **188/253** | **2** | **63** | **74.3%** |

因此**不能再说“所有 253 个子块都有 3 个生成问题”**。准确说法是：**配置目标为每块 3 个；188 个成功块各有 3 个，共 564 个；另有 65 个文本块没有生成问题，其中 2 个是主动排除、63 个是调用失败。**

没有问题的块仍保留原始 `text` 块，并且原始块仍被正常向量化、关键词索引；缺的只是自动扩问这一路“召回增强”，不是原始文本丢失。

---

## 1. 入库全链路与实际时序

### 1.1 逻辑链路

```text
上传 DOCX
  → DocReader 解析为文档文本 / 结构化文本
  → 解析出 text 子块、parent_text 父块，建立父子关系
  → 只把 text 子块（不是父块）写入向量索引和关键词索引
  → multimodal 阶段（本次 skipped）
  → postprocess 编排，同时创建两路独立的异步任务：
       ├─ summary：每篇文档 1 个任务
       └─ question：按窗口拆任务，每块再单独调模型，每块 1 次
  → 摘要块与问题辅助索引各自写库
  → 所有子任务结束后文档 completed / processed_at
```

对应源码入口：[knowledge_process.go](../internal/application/service/knowledge_process.go) 的分块与初始索引段、[knowledge_post_process.go](../internal/application/service/knowledge_post_process.go)、[knowledge_summary_generation.go](../internal/application/service/knowledge_summary_generation.go)、[knowledge_question_generation.go](../internal/application/service/knowledge_question_generation.go)。

### 1.2 三篇文档的实际耗时

表中耗时来自 `knowledge_processing_spans` 的实测；同一篇的摘要和问题生成会并行，三篇文档之间也会并行，所以不能把各行相加当作总耗时。

| 文档 | 创建→最终完成 | DocReader | 分块 | 初始向量/关键词索引 | postprocess 编排 | 摘要调用 | 问题生成总墙钟（批次数） |
|---|---|---:|---:|---:|---:|---:|---:|
| 道路交通安全法 | 17:26:42.864 → 17:27:11.265 | 18 ms | 2 ms | 814 ms | 15 ms | 3,781 ms | 25,382 ms（1 批） |
| 物防和技防建设2 | 17:26:43.863 → 17:27:31.130 | 117 ms | 3 ms | 1,461 ms | 29 ms | 3,212 ms | 43,746 ms（3 批） |
| 物防和技防建设1 | 17:26:46.342 → 17:27:35.632 | 258 ms | 3 ms | 4,009 ms | 150 ms | 3,811 ms | 42,875 ms（10 批） |

从最早创建到最后一篇完成约 **52.8 秒**。三篇的 `multimodal` 都是 `skipped`（未配置/启用视觉模型）；所以这次没有图片转写/描述生成，图文文档里的图片引用只是以文本形式留在块内容中。

实际完成顺序是：先传入的三篇之间互相重叠。文档先进入 `finalizing`，`pending_subtasks_count` 等摘要和问题批任务全部结束后才落为 `completed`。可以看到摘要通常先结束，但**摘要先结束不是依赖关系**：例如道路交通安全法摘要任务和问题批任务分别在 `17:26:45.877191`、`17:26:45.879772` 启动，仅差 2.6 ms。

### 1.3 解析、分块、初始索引各做了什么

这三步在 `knowledge_process.go` 里顺序执行；实际 span 输出为：

| 文档 | DocReader 输出 | 初始 `chunks_prepared`（父+子，不含后来的摘要） | 初始 `vectors_written` |
|---|---:|---:|---:|
| 道路交通安全法 | `text_length=10917, images_found=0` | 15 = 1 父 + 14 子 | 14 |
| 物防和技防建设1 | `text_length=96300, images_found=155` | 196 = 13 父 + 183 子 | 183 |
| 物防和技防建设2 | `text_length=18876, images_found=54` | 60 = 4 父 + 56 子 | 56 |

**分块配置（知识库实际值）**：`strategy=auto`，`chunk_size=512`、`chunk_overlap=80`，父子分块开启，`parent_chunk_size=4096`、`child_chunk_size=384`。配置值是目标/上限；实际内容长度随 Markdown 结构、表格、段落切分而变，例如物防1的子块为 39–471 字、父块 1815–4088 字；道路交通安全法被切成 14 个不超过 384 字的子块，并生成唯一的 3777 字父块。父子关系不是“子块里嵌套父块字面文本”，而是 `text.parent_chunk_id → parent_text.id`；父块不向量化，只在检索命中其子块后用于回填上下文。

**原始子块的索引文本不是直接拿 `Content`。** 初始索引的内容为：

```text
知识条目标题 + "\n" + chunk.EmbeddingContent()
chunk.EmbeddingContent() = [ContextHeader + "\n\n"] + strings.TrimSpace(Content)
```

标题来自 `knowledge.Title`（含 `.docx`）；`ContextHeader` 是可选的 Markdown 标题面包屑。实测道路交通安全法 14 个子块的 `ContextHeader` 都为空；物防1全部183块、物防2全部56块都有非空 `ContextHeader`，例如物防2 chunk 1 的 header 是 `## 2.3 机房章\n### 2.3.1 DVR录像机如何安装？`。**面包屑只拼进“原始子块的索引输入”**；摘要和问题生成的提示词用的是子块 `Content`，没有把 `ContextHeader` 显式传进去。实现见 [chunk.go](../internal/types/chunk.go) 的 `EmbeddingContent`、[knowledge_index_content.go](../internal/application/service/knowledge_index_content.go) 的 `buildKnowledgeIndexContent`、[knowledge_process.go](../internal/application/service/knowledge_process.go) 第606–638行。

初始只需向量化 14/183/56 个 `text` 子块，所以 `vectors_written` 就是这些数。后续生成的问题与摘要再由各自任务追加索引行，最终到 57/547/216；默认的 `embeddings` 行同时保存 `content`（供 ParadeDB BM25 索引）和 `embedding halfvec(1024)`（供向量近邻索引），**不是两套独立数据库或两套独立文本表**。

---

## 2. 摘要：每篇文档一次 JSON 调用

### 2.1 先用原始子块重建文档

摘要任务从该文档取全部 `chunk_type=text` 的块，按 `StartAt`/位置合并重叠文本；不是只拿某个父块，也不是直接拿原始文件字节。道路交通安全法重建结果是 3777 字，与数据库里唯一的 `parent_text` 内容完全一致；物防1和物防2按同一算法重建分别为 47374、12807 字（这是按源码规则重建的值，三个重建输入的开头都已与日志中实际请求前缀逐字核对一致）。

若一个块被人工编辑过（`content_revision>0`），代码改为按 `chunk_index` 用 `\n\n` 拼当前内容；本次所有块 `content_revision=0`，走的是原来的按位置去重叠路径。源码见 [knowledge_summary_content.go](../internal/application/service/knowledge_summary_content.go) 的 `sortChunksForSummary`、`getSummary`。

### 2.2 长文档摘要只看 8192 字的“头 60% + 中 20% + 尾 20%”

日志显示本次生效的 `max_input_chars=8192`，与源码中的默认值一致；按以下规则抽样：

- 输入不超过 8192 字：原样送入。
- 超过 8192 字：保留开头 4882 字、中间 1629 字、结尾 1627 字，三段之间插入 `\n\n[...content omitted...]\n\n`（27 字）。`4882+27+1629+27+1627=8192`。
- 这里的“字”是 Go rune；本次日志的 `getSummary: content length=8192 chars (max=8192)` 可直接证实。

实际三段范围（0 基、左闭右开、按 rune）：

| 文档 | 重建文本 | 实际送摘要的长度 | 保留范围 |
|---|---:|---:|---|
| 道路交通安全法 | 3777 字 | 3777 字 | 整篇；无省略标记 |
| 物防和技防建设2 | 12807 字 | 8192 字 | `[0,4882)` + `[5589,7218)` + `[11180,12807)`；有两个省略标记 |
| 物防和技防建设1 | 47374 字 | 8192 字 | `[0,4882)` + `[22873,24502)` + `[45747,47374)`；有两个省略标记 |

所以，**“文档摘要由整篇文档写成”只对不超长的文档成立**。这两篇大的操作手册摘要看到的是抽样窗口，不是全部 4.7万/1.28万字。提示词专门告诉模型：出现 `[...content omitted...]` 是长文的头/中/尾样本，应覆盖窗口里出现的主题。这个设计也解释了为何摘要能较全面地讲出两本手册的主题，但不能理解成“模型读完了全部内容”。实现见 [knowledge_summary_content.go](../internal/application/service/knowledge_summary_content.go) 的 `sampleLongContent`（第456–499行）。

实际送入的 user 消息就是这段重建/抽样文本本身：没有额外加 `Document title:`、文件名、文件类型或模板包装；这三篇 `custom_metadata={}`，所以也没有 `Document metadata:` 前缀。原文正文自带法律名称，所以法律摘要的 user 消息开头仍是文档标题。

### 2.3 实际使用的摘要 system 提示词（逐字）

来源是 [generate_summary.yaml](../config/prompt_templates/generate_summary.yaml) 的 `default_summary`，类型 `Document Profile`，`output_format: json`。实际日志中 3 次请求的 system 内容均为 2439 字符，与模板把末尾 `{{language}}` 替换为 `Chinese (Simplified)` 完全一致。

**英文原文（实际发送给模型的 system 内容）**

```text
You are a precise document profiling expert. You read the text the user supplies and describe the document STRICTLY from that text — never from a filename, title, file extension, or any other external clue.

## Output
Return strict JSON only, no prose before or after, with exactly these fields:
{"summary": "...", "gist": "...", "topics": ["..."], "doc_type": "...", "typical_question": "..."}

- summary: 2-3 sentences (about 60-120 words) covering the document's subject, its key points and its main conclusion. Objective, third person, no preamble.
- gist: one line (at most 25 words) stating what the document is about.
- topics: 3-5 short topic keywords (1-4 words each) that a reader would use to find this document. Use the document's own terminology; do not pad with generic words such as "information" or "document".
- doc_type: a short label for the kind of document, e.g. "user manual", "meeting notes", "contract", "research paper", "FAQ", "policy", "tutorial", "report".
- typical_question: one self-contained natural-language question that this document answers well. No pronouns such as "it" or "this document".

## Content Rules
- Base every field entirely on the provided content; add nothing that is not there.
- If the content contains "[...content omitted...]" markers, it is a sampled excerpt from a longer document — cover the topics that appear across the provided sections, not only the beginning.
- For technical documents keep key terms, metrics and identifiers; for meeting notes or reports highlight decisions, action items and conclusions.

## Handling Image-Derived Text
- Text wrapped in `<image_caption>...</image_caption>` or `<image_ocr>...</image_ocr>` IS extracted document text produced by a vision model. Treat it as first-class content.
- A document whose only text comes from those blocks is NOT empty — profile it from the captions and OCR results.

## Empty or Insufficient Content
- Only when the content is genuinely empty, holds only bare image placeholders with no caption or OCR text, or otherwise carries no substantive text, return: {"summary": "No textual content was extractable from this document.", "gist": "", "topics": [], "doc_type": "", "typical_question": ""}
- Do NOT fabricate a topic and do NOT guess from any other clue. Refusing to profile absent content is correct and preferred over a plausible-sounding invention.

## Language
- Write every field in Chinese (Simplified).
```

**中文翻译（仅供理解；不是实际发送的提示词）**

```text
你是一名严谨的文档画像专家。你只阅读用户提供的文本，并严格依据该文本描述文档——绝不依据文件名、标题、文件扩展名或任何其他外部线索。

## 输出
只返回严格的 JSON，前后不得有任何说明文字，且恰好包含以下字段：
{"summary": "...", "gist": "...", "topics": ["..."], "doc_type": "...", "typical_question": "..."}

- summary：2-3 句话（约 60-120 个词），概述文档的主题、要点和主要结论。要求客观、使用第三人称、不要开场白。
- gist：一行文字（最多 25 个词），说明文档主要讲什么。
- topics：3-5 个简短的专题关键词（每个 1-4 个词），读者会用这些词查找本文档。使用文档自身的术语；不要用“信息”“文档”之类的空泛词来凑数。
- doc_type：一个简短的文档类型标签，例如“用户手册”“会议纪要”“合同”“研究报告”“常见问题”“政策”“教程”“报告”。
- typical_question：一个完全自包含的自然语言问题，且本文档能够很好地回答该问题。不得使用“它”或“这个文档”之类的代词。

## 内容规则
- 每个字段都必须完全基于所提供的内容；不要添加内容中没有的信息。
- 如果内容中出现 "[...content omitted...]" 标记，说明这是从较长文档中抽取的样本——应覆盖所提供各部分中出现的主题，而不只是开头部分。
- 对于技术类文档，保留关键术语、指标和标识符；对于会议纪要或报告，要突出决策、行动项和结论。

## 处理图像派生文本
- 被 `<image_caption>...</image_caption>` 或 `<image_ocr>...</image_ocr>` 包裹的文本，是视觉模型生成的文档提取文本。应把它们当作一等正文内容处理。
- 如果文档的全部文本都来自这些块，该文档并不为空——应根据图像说明和 OCR 结果生成画像。

## 空内容或内容不足
- 只有当内容确实为空、只包含没有任何说明或 OCR 文本的裸图像占位符，或除此之外不含任何实质文本时，才返回：{"summary": "No textual content was extractable from this document.", "gist": "", "topics": [], "doc_type": "", "typical_question": ""}
- 不要凭空编造主题，也不要根据任何其他线索进行猜测。对缺失的内容拒绝生成画像是正确做法，并且优先于编造一个听起来合理的答案。

## 语言
- 所有字段都使用简体中文书写。
```

译文中的字段名、JSON 示例、`[...content omitted...]`、XML 标签，以及最后“内容不可提取”时的固定英文返回值，都与实际模板保持一致；如果以后要修改真正生效的提示词，应改英文原文或知识库配置，而不是只改本译文。

可逐字复制的独立文件：[summary-system-prompt.txt](./weknora-ingestion-deep-dive-2026-12-25-evidence/summary-system-prompt.txt)；三篇的实际 user 输入分别是：[法律](./weknora-ingestion-deep-dive-2026-12-25-evidence/summary-user-input--traffic-law.txt)、[物防1](./weknora-ingestion-deep-dive-2026-12-25-evidence/summary-user-input--security-manual-1.txt)、[物防2](./weknora-ingestion-deep-dive-2026-12-25-evidence/summary-user-input--security-manual-2.txt)。

注意：提示词特意禁止模型用文件名/扩展名猜内容，所以代码不把显示文件名单独喂给 system；但内部正文和标题恰好同名时，正文中的标题仍可见。本次没有自定义摘要指令，也没有调用知识库级别的摘要提示词覆盖。

### 2.4 实际调用参数、JSON Schema 与输出

**消息结构**

```text
messages[0] role=system  = 上面的默认摘要模板（language 已替换）
messages[1] role=user    = 3,777 / 8,192 / 8,192 字的重建/抽样正文
```

**调用参数**

| 项 | 实际值 | 依据 |
|---|---|---|
| 模型 | `EB-DeepSeek-Flash`（摘要模型 ID `7833eb7f-604e-45d1-86a5-327d6fd7778b`） | `knowledges`、summary span |
| 温度 / 最大输出 | `temperature=0.3`，`max_tokens=1024` | 源码与请求日志前缀 |
| 思考 | 关闭：`chat_template_kwargs.enable_thinking=false` | 请求日志 |
| 流式 | 否（`stream=false`） | 请求日志 |
| 输出约束 | 默认摘要模板的 `output_format=json`，请求 `response_format={"type":"json_object"}` | [knowledge_summary_content.go](../internal/application/service/knowledge_summary_content.go) 第405–411行；OpenAI兼容层 [request.go](../internal/models/api/openaicompletions/request.go) 第239–247行 |

还有一层很容易漏掉的**传输层追加**：这个部署里的 `EB-DeepSeek-Flash` 是 `generic` OpenAI-compatible 类型，兼容设置默认支持 `response_format`。应用会在最后一条 `user` 文本末尾追加换行和：

```text
Use this JSON schema: {"type":"object","properties":{"summary":{"type":"string"},"gist":{"type":"string"},"topics":{"type":["null","array"],"items":{"type":"string"}},"doc_type":{"type":"string"},"typical_question":{"type":"string"}},"required":["summary","gist","topics","doc_type","typical_question"],"additionalProperties":false}
```

这段 Schema 是从 Go 结构 `documentProfileOutput` 经仓库固定依赖 `github.com/google/jsonschema-go v0.4.3` 生成的，**不是 YAML 模板正文的一部分**；本次用该版本的库实际执行了 `For[documentProfileOutput](nil)` 并序列化，结果与上面的字符串逐字一致。追加后的完整 wire user 文本也另存为 `summary-wire-user--*.txt`；原 user 文件是不含该后缀的。补充证据说明：三次摘要请求都因请求体较长在日志中被截断于 user 正文中段，所以日志只直接验证了 system 和正文前缀；追加行为由同提交源码、模型协议默认值和 JSON Schema 结构代码确定。

如果模型返回“不支持 response_format”的错误，代码会去掉 Format 对同一条消息重试一次；本次日志是 3 次成功摘要调用，没有观察到该回退。解析时允许 Markdown 代码围栏、容忍多余包裹文字，并有一次修复未转义引号的尝试；如果输出以 `{`/`[` 开头却无法解析，会视为失败而不是把半截 JSON 存成摘要。输出被长度截断也有单独拒绝逻辑。源码见 `validateStructuredSummaryDocument`、`parseDocumentSummaryOutput`。

**实测 token（`purpose=document_summary`，按调用时间对应）**

| 文档 | prompt tokens | completion tokens | total | cached tokens |
|---|---:|---:|---:|---:|
| 道路交通安全法 | 2477 | 207 | 2684 | 512 |
| 物防和技防建设2 | 5104 | 180 | 5284 | 0 |
| 物防和技防建设1 | 5316 | 192 | 5508 | 512 |
| **合计** | **12897** | **579** | **13476** | **1024** |

### 2.5 摘要结果怎么落库、怎么可检索

以道路交通安全法为例，数据库保存的三个实际字段值是：

```json
{
  "summary": "该文本为《中华人民共和国道路交通安全法》的条文摘录，包含目录及第一章总则、第二章车辆和驾驶人的全部内容。总则确立立法目的、适用范围、依法管理与方便群众原则，明确国务院公安部门及县级以上公安机关交通管理部门的职责分工，并规定政府、学校、新闻媒体等的交通安全教育义务。第二章规定机动车登记、安全技术检验、强制报废、第三者责任强制保险、警车等特种车辆标志使用及禁止拼装改装等行为，并规范驾驶证申领、驾驶培训社会化、驾驶人安全驾驶义务与累积记分制度。",
  "gist": "《道路交通安全法》总则与车辆、驾驶人章节，规定登记检验、驾驶证申领及累积记分制度。",
  "topics": ["道路交通安全法", "机动车登记", "安全技术检验", "机动车驾驶证", "累积记分制度"],
  "doc_type": "法律条文",
  "typical_question": "机动车申请登记需要提交哪些证明和凭证，公安机关交通管理部门应在多长时间内完成审查？"
}
```

落库动作（[knowledge_summary_generation.go](../internal/application/service/knowledge_summary_generation.go) 第379–478行）：

1. `knowledges.description = summary`；`knowledges.profile = {gist, topics, doc_type, typical_question}`；`summary_status=completed`。
2. 新建一个 `chunks` 行：`chunk_type=summary`、新 UUID 作为 `id`，`chunk_index` 取“该文档已有最大索引 + 1”（实际是 14 / 183 / 56），`start_at=end_at=0`，`is_enabled=true`，`parent_chunk_id` 指向第一个 `text` 子块。
3. 摘要块内容**不是**模型的全部 JSON，也不是原文，而是：

   ```text
   # Summary
   {gist}

   {summary}
   ```

   实际长度分别为 274 / 213 / 191 字：道路交通安全法的 `summary` 本身 221 字，加上 `# Summary\n` 和 gist 后变 274。
4. 单独为这个摘要块写入一条 `embeddings` 行：`source_id=chunk_id=摘要块 UUID`，`content=上面的摘要块内容`，1024 维向量，并同样进入 BM25 关键词索引。它不继承子块的标题前缀；`topics/doc_type/typical_question` 不进摘要块文本，只留在 `knowledges.profile`。摘要块可被独立召回，但它与原文子块是两个不同的 `chunk_type`。

三篇的 `summary_status` 都为 `completed`，摘要都成功；本次没有触发“LLM 多次失败后退回第一段原文”的 fallback。实际摘要输出全文及三篇的完整 profile 见 [ingestion-facts.json](./weknora-ingestion-deep-dive-2026-12-25-evidence/ingestion-facts.json) 的 `summary_outputs`。

---

## 3. 子块问题：每块单独一次调用，批量只是调度

### 3.1 先筛哪些块有资格送模型

postprocess 只在以下条件同时成立时创建问题任务：有文本块、知识库需要向量模型、`question_generation_config.enabled=true`。知识库实际配置是 `{"enabled": true, "question_count": 3}`，没有绑定单独的问题生成模型，也没有 `custom_instructions` 字段；实际日志和 span 中模型为 `EB-DeepSeek-Flash`，说明继承了同库的摘要/聊天模型。

它不是给全部 `chunks` 生成问题。候选只取 `chunk_type=text`，并调用 `chunkHasExtractableText(c.Content)`：先用 `docparser.StripMarkdownImages` 去掉 Markdown 图片引用，再判断剩余文本是否非空。`image_caption`、`image_ocr`、`parent_text`、已有 `summary` 都不参与问题生成。实现见 [knowledge_post_process.go](../internal/application/service/knowledge_post_process.go) 第224–243、667–800行。

实际筛选结果：

- 道路交通安全法：14 个文本块全部合格；
- 物防1：183 个中排除 `chunk_index=6,78`。这两块去掉图片后为空：块6只有两张 `![捕获2](resource://…)` 等引用，块78只有一张图片引用；
- 物防2：56 个文本块全部合格，包括内容含零散图片但仍有大量正文的块43–45；这三块后来是**被限流**，不是被过滤。

合格候选是 `14+181+56=251` 个。**每个候选对应一次独立 LLM 请求**，不是按20块合并成一次摘要式长请求。

### 3.2 20 块批大小到底是什么意思

`questionGenChunkBatchSize=20`（[knowledge_post_process.go](../internal/application/service/knowledge_post_process.go) 第654–659行）只决定 Asynq 任务粒度：

- 道路交通安全法 14 个候选：1 个任务批（14 块）；
- 物防1 181 个候选：10 个任务批：20×9 + 1；
- 物防2 56 个候选：3 个任务批：20+20+16。

合计 14 个问题批任务。任务 payload 只放候选块的 UUID 列表、前后边界块 UUID、数量3和语言，不放正文；worker 运行时再查库取最新文本。一个批次里的循环是 `for 每个块 → 单独 build prompt → 单独 chatModel.Chat(...)`，每块等自己的结果后再处理下一块；批次最后把本批所有成功问题用一次 `BatchIndex` 写索引。**批内不是并发，也不是一个20块的大提示词；不同批任务之间由队列并行。**

为什么每个 chunk 的提示词都要带前后块？因为问题要围绕“当前块能回答什么”，但模型需要看懂某个代词/表头/接续步骤；所以当前块是 `<main_content>`，只有紧邻的上一合格块和下一合格块放入 `<surrounding_context>`。跨批时用 payload 的 `PrevChunkID/NextChunkID` 补上边界邻居，使每一块的左右上下文连续。邻居来自按 `StartAt` 排序的“合格块序列”；物防1的两个纯图块不在该序列。实际每个块拿到的内容就是 DB 里它的 `content`（本次无 OCR/caption enrichment 数据）；没有把整篇文档交给问题模型，也没有把这个块的 `ContextHeader` 单独塞进提示词。

### 3.3 实际 user 提示词模板（逐字）

这个调用**没有 system message**，只有 `role=user` 一条；模板来自 [generate_questions.yaml](../config/prompt_templates/generate_questions.yaml) 的 `default_generate_questions`。实际代码先对模板做 `strings.TrimSpace`，再替换占位符。

**英文原文（实际发送的 user 模板，占位符原样保留）**

```text
You are a question generation assistant optimizing for search retrieval. Your goal is to generate the questions that <main_content> can BEST answer — the questions a user would ask when they truly need this information.
Note: <surrounding_context> (if present) is only for helping you understand <main_content> better. Generate questions ONLY about <main_content>.

{{context}}
<main_content>
Document name: {{doc_name}}

{{content}}
</main_content>

## Think Before Generating
First, silently identify:
1. What is the CORE TOPIC of this content?
2. What problem or need does this content address?
3. If a user needed this information, what would they search for?

## Question Quality Rules
- Focus on questions where this content provides a COMPLETE or SUBSTANTIAL answer, not just a passing mention
- Prioritize questions about the main theme, key concepts, how-tos, and conclusions — NOT trivial details or isolated facts
- Questions should reflect real user search intent: "How to...", "What is...", "Why does...", "What are the best practices for..."
- Each question must be self-contained: NO pronouns or references (e.g., "it", "this", "that document"); use specific names
- Questions should be at a level where someone would genuinely search for the answer, not quiz-style trivia
- Each question should be concise and clear, within 30 words

## What NOT to Generate
- Do NOT generate questions about minor details that are only briefly mentioned
- Do NOT generate questions that can be answered with a single word or number extracted from the text
- Do NOT generate questions that are too broad to be meaningfully answered by this specific content

## Output
Generate {{question_count}} questions, one per line, no numbering or prefixes.

## CRITICAL: Language Rule
- Generate questions in {{language}}
```

**中文翻译（仅供理解；不是实际发送的提示词）**

```text
你是一名面向搜索检索的问题生成助手。你的目标是生成 <main_content> 最能回答的问题——也就是用户确实需要这类信息时会提出的问题。
注意：<surrounding_context>（如果存在）只用于帮助你更好地理解 <main_content>。只围绕 <main_content> 生成问题。

{{context}}
<main_content>
文档名称：{{doc_name}}

{{content}}
</main_content>

## 生成前先思考
先在内心默默判断以下问题，不要输出这一思考过程：
1. 这段内容的核心主题是什么？
2. 这段内容解决了什么问题或满足了什么需求？
3. 如果用户需要这类信息，他们会搜索什么？

## 问题质量规则
- 聚焦于当前内容能够给出完整或实质性答案的问题，而不只是顺带提及的问题
- 优先围绕主要主题、关键概念、操作方法和结论生成问题——不要生成琐碎细节或孤立事实的问题
- 问题应当体现真实的用户搜索意图，例如“如何……”“什么是……”“为什么……”“……的最佳实践是什么……”
- 每个问题都必须自包含：不得使用代词或需要依赖上下文才能理解的指代（例如“它”“这个”“那个文档”）；对象名称要写具体
- 问题应当达到用户会真正去搜索的程度，不要生成问答测验式的冷知识问题
- 每个问题都应简洁明了，不超过 30 个词

## 不要生成的问题
- 不要针对仅被简要提及的次要细节生成问题
- 不要生成只需从文本中提取一个词或一个数字就能回答的问题
- 不要生成范围过宽、无法由当前这段具体内容作出有意义回答的问题

## 输出
生成 {{question_count}} 个问题，每行一个，不要编号，也不要任何前缀。

## 关键：语言规则
- 使用 {{language}} 生成问题
```

译文中的 `{{context}}`、`{{doc_name}}`、`{{content}}`、`{{question_count}}`、`{{language}}` 与实际模板占位符完全一致；实际渲染时 `{{language}}` 为 `Chinese (Simplified)`，不是译文里的“简体中文”字样。`<main_content>`、`<surrounding_context>`、`<preceding_content>`、`<following_content>` 是程序解析/包裹用的标记，也不能翻译或改名。

**实际占位符值**

| 占位符 | 实际值 |
|---|---|
| `{{question_count}}` | `3`（KB 配置，最终限制在 1–10） |
| `{{language}}` | `Chinese (Simplified)`（日志 span 的 task payload `language=zh-CN`） |
| `{{doc_name}}` | 知识条目的 `title`，三段分别带 `.docx` |
| `{{content}}` | 当前块的原始 `Content`，不是摘要、不是向量输入加的标题前缀/ContextHeader |
| `{{context}}` | 有前后块时生成 `<surrounding_context>...</surrounding_context>`；第一块只有 following，最后一块只有 preceding，中间块两者都有；没有邻居时为空串 |

`{{context}}` 的确切包裹形式是：

```text
<surrounding_context>
<preceding_content>
上一合格块的原始内容

</preceding_content>

<following_content>
下一合格块的原始内容

</following_content>

</surrounding_context>


```

（结束标签后有两个换行，再接模板中原本的换行，所以实际渲染里 `<main_content>` 前会出现连续空行。逐字以实际文件为准。）`AppendCustomPromptInstructions` 只在有自定义业务指令时追加带 `<question_generation_business_instructions>` 的尾部；本次该字段为空，所以**实际没有这段**。

**一个从日志原样提取、未作修改的完整实例**：道路交通安全法 `chunk_index=0`（374字，标题、修正历史、目录前半段），日志时间 `2026-12-21 17:26:45.903`，共 2337 字符。它位于 [question-prompt--traffic-law-chunk00.txt](./weknora-ingestion-deep-dive-2026-12-25-evidence/question-prompt--traffic-law-chunk00.txt)。其中 `<following_content>` 是 chunk1 的87字目录后半段，`<main_content>` 是 chunk0 本身；文件末尾就是 `Generate 3 questions...` 和 `Chinese (Simplified)`。同目录还有 `chunk_index=4`（只有12字标题“第二章 车辆和驾驶人”的块）的实际完整提示词，以及 [question-prompt-template.txt](./weknora-ingestion-deep-dive-2026-12-25-evidence/question-prompt-template.txt)。

### 3.4 调用参数与输出解析

| 项 | 实际值 |
|---|---|
| 消息 | 单条 `user`，无 system；无 `response_format`，要求纯文本三行 |
| 模型 | `EB-DeepSeek-Flash` |
| 温度 | `0.7` |
| 最大输出 | `max_tokens=2048`（环境变量 `GENERATE_QUESTIONS_MAX_TOKENS` 未覆盖时的默认值） |
| 思考 | `enable_thinking=false`，非流式 |
| 用量 | 成功调用每次输入 615–1189 tokens，输出 19–76 tokens；均无缓存命中 |

这些都可以直接对照日志里的 `[LLM Request]` 和 `[LLM Usage] purpose=question_generation`：成功请求体顶层字段正是 `chat_template_kwargs.max_tokens.messages.model.temperature`，没有 `response_format`；实际 `max_tokens=2048, temperature=0.7`。源码参数见 [knowledge_question_generation.go](../internal/application/service/knowledge_question_generation.go) 第436–489行。

**解析不是让模型输出 JSON。** `parseGeneratedQuestions` 做的是：

1. `tools.StripThinkBlocks` 去掉内联 `<think>...` 推理；
2. 支持普通逐行文本，也容忍 Markdown JSON 代码围栏以及 `{"questions":[...]}` / `[...]` 形式；
3. 每行 `TrimSpace`，去掉行首 `1.`、`1)`、`1、`、`-`、`*`、`•` 等列表标记；如果整行像半截 JSON 直接放弃而不把碎片当问题；
4. 只保留去标记后长度 `>5`（Go 字符串字节长度）的行，最多取配置的3条；
5. **没有**语义去重、问题与原文 entailment 校验，也没有“这行必须以问号结尾”的要求。

模型成功返回后，`chunk.metadata.generated_questions` 写成三项：

```json
[
  {"id": "q1797845207814534602", "question": "中华人民共和国道路交通安全法经历了哪几次修正？", "content_revision": 0},
  {"id": "q1797845207814536883", "question": "中华人民共和国道路交通安全法的目录结构包含哪些章节？", "content_revision": 0},
  {"id": "q1797845207814537166", "question": "中华人民共和国道路交通安全法是什么时候通过并施行的？", "content_revision": 0}
]
```

同时还写 `metadata.generated_questions_revision=0`。ID 是 `fmt.Sprintf("q%d", time.Now().UnixNano()+i)`，不是 UUID；`content_revision` 用于防止把旧问题当成新版本块的有效问题。写库前会重读该块并比较 `content_revision`，若处理期间被编辑则丢弃过期问题。**564 条问题均是每块恰好 3 条**，没有观察到1/2条的“部分成功”。

### 3.5 生成问题如何进入向量和 BM25 索引

这是与“新增文档块”最不同的地方。每个成功问题不插入 `chunks`，而是作为原块的辅助检索别名：

- 改原块的 `chunks.metadata.generated_questions`；
- 在该批全部块处理完后，调用 `BatchIndex`，为每条问题写入 `embeddings`：
  - `content = knowledge.Title + "\n" + question`（同样加标题前缀；例如 `中华人民共和国道路交通安全法.docx\n中华人民共和国道路交通安全法经历了哪几次修正？`）；
  - `source_id = GeneratedQuestionSourceID(chunkID, questionID)`。本次 `chunkUUID-q<数字>` 长度不超过64字节，原样存储；如果超长代码会截成 `chunkUUID-q`+sha256前24 hex；
  - `chunk_id = 原 text 子块 UUID`；
  - `source_type=0`（与原文块相同的 `ChunkSourceType`，靠 `source_id != chunk_id` 区分生成问题）；
  - 1024维向量，同时 `content` 参与 BM25 索引。
- 所以最终 `embeddings.chunk_id` 仍只有253个原文子块的 ID；生成问题新增的是多个**共享同一 chunk_id 的索引行**，没有新增逻辑子块。命中某条生成问题后，检索层回到原块取正文，不是把生成的问题当证据正文。

该设计与原问题测试的示例见 [knowledge_question_generation.go](../internal/application/service/knowledge_question_generation.go) 第355–409、396行和 [knowledge_index_content.go](../internal/application/service/knowledge_index_content.go) 第78–96行。实测 law 的3类 `embeddings.content` 也验证了：

```text
原始子块：中华人民共和国道路交通安全法.docx\n<原始 Content（有 ContextHeader 时会先拼它）>
生成问题：中华人民共和国道路交通安全法.docx\n<模型生成的问题>
摘要：    # Summary\n<gist>\n\n<summary>（没有 Title 前缀）
```

---

## 4. 本次实际生成结果与暴露的问题

### 4.1 63 个响应是 HTTP 503 / 5003 限流，不是“没生成”那么笼统

日志从 `17:26:53.168` 到 `17:26:53.676` 连续记录 **63 条**（唯一 chunk 63 个）`Failed to generate questions for chunk …`。全部是同一类响应：

```text
API request failed with status 503:
{"code":5003,"msg":"请求被限流，原因：当前并发数(16)已达最大并发限制(16)，或当前时间窗口内请求数(…)已达最大请求数限制(300)，时间窗口为：（1m0s），…当前处于限流时间范围之一：08:30-12:00、13:00-18:00"}
```

（日志里的 token 已由上游脱敏，本文不复写。）这说明上游模型服务明确以限流拒绝；同时间大量问题批并发启动，单批又是逐块连续发请求，是合理的触发背景，但上游消息用“或”连接并发/窗口两个条件，不能仅凭文字断言到底是哪一个计数器触发的。

按批读实际 span 的 `output`，失败分布为：

| 文档/批 | `chunks_in_batch` | `chunks_processed` | `llm_failed` | `questions_generated` | `status/retry` |
|---|---:|---:|---:|---:|---|
| 物防1 batch 5 | 20 | 0 | 20 | 0 | `success`，`retry=0/3` |
| 物防1 batch 6 | 20 | 0 | 20 | 0 | `success`，`retry=0/3` |
| 物防1 batch 7 | 20 | 0 | 20 | 0 | `success`，`retry=0/3` |
| 物防2 batch 2 | 16 | 13 | 3 | 39 | `success`，`retry=0/3` |
| 其余成功批 | 正常 | 等于批大小 | 0 | 每块3 | `success`，`retry=0/3` |

物防1的 batch5–7 正好是该文档按顺序的 `chunk_index=102–161`；物防2的 batch2 失败的是 `chunk_index=43,44,45`。**这63块仍保留在原始文本索引中，但 `metadata` 为空、没有任何 generated_questions 索引行。**

**为什么没有自动重试？** 问题任务确实配置了 `asynq.MaxRetry(3)`、超时30分钟，但循环内对单块 `generateQuestionsWithContext` 的错误是 `logger.Warnf(...); continue`，失败计数加一，循环结束后函数仍 `return nil`。Asynq 只看到 nil，就不会重试；span 也被标成 `done`、输出 `status=success`，只把 `llm_failed` 放在 output 的统计字段。摘要任务的成功与它无关，最后它也会 drain pending_subtasks 计数，于是文档 `parse_status=completed`。这就是为什么**只看“解析完成/成功”的界面会把这次部分失败隐藏掉，必须看 `knowledge_processing_spans.output.llm_failed` 和逐块 metadata。** 相关代码：第318–325行捕获单块错误 continue，第355–370行正常 BatchIndex 后 nil 返回，[knowledge_postprocess.go](../internal/application/service/knowledge_post_process.go) 第718–745行入队设置。

### 4.2 提示词目标与模型行为并不总一致

虽然模板反复要求“只生成当前块能完整或实质回答的问题”“不生成只提一句的细节”，实际42个法律问题里可见以下反例（均可在 [generated-questions.json](./weknora-ingestion-deep-dive-2026-12-25-evidence/generated-questions.json) 按 chunk_index 核对）：

- `chunk_index=0` 只有法律名称、通过/修正日期、目录；生成第3问“**是什么时候通过并施行的？**”。块里只有通过和修正信息，没有施行日期，不能由该块完整回答，属于问出块外事实。
- `chunk_index=1` 只有87字目录尾部，生成了“**第五章交通事故处理主要规定了哪些内容？**”“**第六章执法监督包括哪些监督机制？**”“**第八章附则对哪些事项作出了规定？**”三个问题。块里只有章节标题，没有内容，答案只能来自模型猜测或未来的其他块。这三个问题还会被向量化和 BM25 索引，检索时可能把目录块当作“第五章相关内容”返回，是之前回答引用错配的检索侧诱因之一。
- `chunk_index=4` 只有12字“第二章　车辆和驾驶人”标题，也生成“第二章主要规定了哪些内容”等3问；纯标题同样不应自动扩充问题。
- `chunk_index=13` 原文只说公安机关“定期”对驾驶证审验，没写频次；生成问题问“**多久审验一次？**”，块内没有答案。

所以“问题质量规则”是提示词软约束，不是事实性校验；`parseGeneratedQuestions`只做格式清洗。用于法律问答时，这些由目录/标题合成的可检索文本会把“看起来相关但没正文”的块推上榜。可治理方向：目录/纯标题/过短低信息块不参与扩问，或在提示词之外增加“问题答案能否在 main_content 找到”的校验；对法律这种结构明确的文档按条/章切分、关闭自动扩问比继续调提示词更确定。

### 4.3 摘要抽样是上限，不是整篇语义压缩

物防1/物防2分别只有约17.3%、64.0%的字符实际进入摘要请求窗口（8192/47374、8192/12807），且窗口分布是头60%/中20%/尾20%。这对生成文档卡片摘要可用，但**不能把它宣传为模型“通读整篇”后的结论**。若以后要基于摘要做知识库路由、跨文档比较或合规判断，应考虑增大 `max_input_chars` 或改为分块摘要再归并；本次没有做这类修改。

### 4.4 给运维/维护者的最短清单

- 查询“问题是否全生成”不能看文档 `completed`，要看 `chunks.metadata.generated_questions` 数量与 `knowledge_processing_spans` 的 `llm_failed`。
- 需要补齐缺的63块：先解决上游并发/窗口限额，再对 `metadata` 为空的块重新生成问题；不要重复给已有问题的188块生成。若是重跑整个文档问题任务，注意代码会写 metadata并 upsert 索引，别误删原文本向量。
- 长期：把单块调用错误上抛或至少把 `llm_failed>0` 的批任务返回可重试错误；对限流做批间限流/退避，不能把“批次被调度成功”当成“每块生成成功”。
- 对法律知识库：先补全法规正文，再考虑对目录/标题块禁用问题生成；不要依赖“每块3问”来弥补缺原文，更不能用生成的问题当作法律结论的证据。

---

## 5. 可直接用于回答别人的一页速查

| 会被问到的问题 | 准确回答 |
|---|---|
| 入库用了哪些模型？ | 向量 `Qwen3-Embedding-0.6B`（1024维）；摘要、问题生成、聊天都是 `EB-DeepSeek-Flash`。本库未单独绑定问题模型；重排模型未配置，与入库无关。 |
| 摘要调用几次？ | 每文档1次，共3次，全成功。一次返回5个JSON字段，不是5次摘要或先摘要再生成问题。 |
| 摘要/问题模型温度、最大输出？ | 摘要 `0.3 / 1024 tokens / thinking off / JSON模式`；问题 `0.7 / 2048 / thinking off / 纯文本`。 |
| 用英文还是中文提示词？ | 模板正文是英文；`{{language}}` 实际为 `Chinese (Simplified)`，要求所有输出字段/问题用简体中文。 |
| 摘要能看到标题、文件名吗？ | system 不提供文件名给模型并禁止从文件名猜；user只是正文。正文自带标题时模型当然能看到。本次 `custom_metadata={}`。 |
| 摘要看到了全文吗？ | 法律3777字是全文；两篇物防文档分别只送8192字的头/中/尾样本，并有两个 `[...content omitted...]` 标记。 |
| 问题 prompt 带 system 吗？ | 不带；只有一条 `user`。没有 JSON/response_format 要求，模型逐行输出3问。 |
| 每块的问题数量一定是3吗？ | 否。配置目标3；188个成功块确实都是3，共564；另65个块为0（2个纯图片不送、63个被上游限流）。 |
| 20块是一起问模型吗？ | 不是。20是队列任务批大小；一批内20次独立模型调用，每次都只有当前块+前后两个邻居。 |
| 生成的问题存哪？ | 原块 `chunks.metadata.generated_questions`，以及 `embeddings` 中共享原 `chunk_id` 的辅助索引行；不是新 `chunks`。摘要则是新 `summary` 块。 |
| 为什么有63块没有生成问题？ | 上游HTTP503/code5003限流；worker吞掉单块错误并return nil，未触发Asynq重试，但文档仍完成。具体：物防2的43–45；物防1的102–161。 |
| 摘要是怎么被检索的？ | `# Summary\n{gist}\n\n{summary}` 作为独立 `summary` 块向量化并建 BM25索引；profile其余字段只存 `knowledges.profile`，不进摘要向量。 |
| 生成问题会不会污染原文？ | 不修改原始 text 的 `content`；只加metadata和辅助索引。但目录/标题块生成“第五章内容是什么”这类问题，确实会把低信息块推到检索前列。 |

---

## 6. 证据索引、源码定位与复核口径

### 6.1 本次保存的证据文件

全部在 [weknora-ingestion-deep-dive-2026-12-25-evidence](./weknora-ingestion-deep-dive-2026-12-25-evidence/)：

| 文件 | 内容 |
|---|---|
| `summary-system-prompt.txt` | 从实际请求日志取出的摘要 system 原文，2439字符 |
| `summary-user-input--*.txt` | 三篇实际送摘要的 user 正文（重建/抽样值；已与日志前缀逐字核对） |
| `summary-wire-user--*.txt` | 上面的正文 + 传输层 JSON Schema 后缀，即兼容接口实际 wire user 文本 |
| `summary-runtime-schema-suffix.txt` | 追加的 `Use this JSON schema: …` 单独摘出 |
| `question-prompt-template.txt` | 问题生成 YAML 原始模板（占位符未替换） |
| `question-prompt--traffic-law-chunk00.txt`、`…chunk04.txt` | 日志中抓到的两份完整实际 user prompt |
| `question-prompts-all.jsonl` | 全部251次实际问题请求的 `logged_at/title/chunk_id/chunk_index/outcome/prompt`，可逐字符检索；包含63个失败请求的提示词 |
| `generated-questions.json` | 253个文本块的逐块结果：564条实际生成的问题、2个未发送块、63个失败块及原因 |
| `ingestion-facts.json` | 安全的结构化摘要：KB配置、覆盖率、token统计、三篇摘要/ profile、时间口径；不含凭据 |
| `postprocess-spans.json`、`stage-summaries.json` | 数据库导出的 postprocess 明细和全阶段统计，含实际 `llm_failed`、批大小、耗时 |
| `SHA256SUMS.txt` | 以上文件的 SHA-256 校验值 |

本次没有保存完整原始应用日志或 `.env`。原始日志仅用于本地抽取，包含大量请求/响应；本次保存的只有脱敏后的提示词文本和结构化数据库事实。未存 SSH、登录、数据库、Redis、API Key 等凭据。

### 6.2 决定性源码位置（同一提交）

| 主题 | 文件与位置 |
|---|---|
| 摘要模板、字段与语言约束 | [generate_summary.yaml](../config/prompt_templates/generate_summary.yaml) 第14–42行 |
| 问题模板、问题质量规则 | [generate_questions.yaml](../config/prompt_templates/generate_questions.yaml) 第9–42行 |
| 何时创建摘要/问题异步任务、候选过滤、20块分批 | [knowledge_post_process.go](../internal/application/service/knowledge_post_process.go) 第216–259、410–448、654–800行 |
| 摘要重建、8192抽样、参数、JSON输出、摘要块落库与索引 | [knowledge_summary_content.go](../internal/application/service/knowledge_summary_content.go) 第297–499行；[knowledge_summary_generation.go](../internal/application/service/knowledge_summary_generation.go) 第323–478行 |
| 每块问题调用、prompt 渲染、temperature/max_tokens、解析 | [knowledge_question_generation.go](../internal/application/service/knowledge_question_generation.go) 第255–370、373–519行 |
| 问题调用的邻居上下文/失败继续循环/成功计数 | 同上，第285–325行；入队后 max retry 等见 post_process 第744–745行 |
| 原始子块索引输入、ContextHeader、标题前缀 | [knowledge_process.go](../internal/application/service/knowledge_process.go) 第606–638行；[chunk.go](../internal/types/chunk.go) 第220–233行；[knowledge_index_content.go](../internal/application/service/knowledge_index_content.go) 第15–24行 |
| 问题元数据与辅助索引 identity | [knowledge_question_generation.go](../internal/application/service/knowledge_question_generation.go) 第380–409行；[faq.go](../internal/types/faq.go) 第27–59行 |
| OpenAI兼容层把 JSON Schema 追加到最后一个 user 消息 | [request.go](../internal/models/api/openaicompletions/request.go) 第239–247行 |

### 6.3 复核方法与边界

- **实际观察**：数据库 `knowledges/chunks/embeddings/knowledge_processing_spans`；`WeKnora-app` 原始入库窗口日志 `2026-12-21 17:26:40–17:27:45 +08:00`；重复读取库确认没有并发修改。
- **确定推导**：摘要 user 文本因请求日志在正文中段截断，按同提交 `MergeTextChunks` / `sampleLongContent` 规则从数据库子块重建；三篇实际日志前缀都与重建结果一致（法律全文还与parent_text逐字一致），且日志报告的长度为3777/8192/8192。证据中两份完整问题 prompt 是日志原样 JSON 解码得到，不是重建。
- **不把估计当实测**：question usage 只统计日志里有 `[LLM Usage]` 的188次成功调用；63次503没有计为已消耗token。未实际测量上游限流窗口的内部计数，只引用其错误响应。JSON Schema追加是代码/库推导，日志截断使实际传输尾部不可直接查看。
- **未改系统**：没有重新触发 LLM、没有编辑文档、chunk、metadata、向量或提示词。新增文件均为本次分析报告和证据快照；既有[部署与问答分析记录](./weknora-deployment-and-qa-analysis-2026-12.md)中对“自动生成问题”的概括已加校正指引。
