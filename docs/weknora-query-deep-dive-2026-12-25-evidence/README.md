# 查询阶段深度报告证据说明

对应报告：[WeKnora 查询阶段深度记录](../weknora-query-deep-dive-2026-12-25.md)。采集日期 2026-12-25（Asia/Shanghai），源码提交 `3b7f18c988802a65b27a2dbecc6df4bb3122e087`。

## 哪些是原始观测

- `rewrite-request.json`、`rewrite-system-prompt.txt`、`rewrite-user-message.txt`：从 2026-12-21 17:32 实际请求日志中的 rewrite JSON 块原样解码；请求体日志完整，没有截断。
- `query-pipeline-trace.txt`：从同一次实际请求的容器日志抽出 108 行关键管线/用量/诊断记录（去掉 ANSI 颜色和认证等无关行），保留时间、阶段耗时、topN、候选数、跳过原因与 usage。
- `answer-system-prompt.txt`：从同一实际请求的 `messages[0].content` 原样解码；完整，5,653 字符。
- `answer-user-prompt-captured-prefix.txt`：从该请求日志 `messages[1].content` 原样解码到应用日志截断处，2,473 字符 / 5,555 UTF-8 字节。
- 应用日志对单字段有长度限制，不能直接取得完整 answer user。日志在解码 2,473 字符后出现 `... (truncated, total 20920 chars)`。
- `db-*.json`：2026-12-25 用 psql 只读查询得到的配置/索引快照，已把 psql 提示行去掉并保持 JSON 字段含义；未做数据库写入。
- `bm25-replay-top50.json`：2026-12-25 仅针对 PostgreSQL 做了一次只读 BM25 重放。原始 50 行的最高/最低分与实际请求日志完全一致（7.1136403 / 2.4939537）；它不冒充原始日志，报告把它明确标作重放。
- `answer-final-content.txt`：数据库/会话接口保存的最终助手内容，包含系统展开后的两个公开 `<kb ... />` 标签。

## 哪些是按同版本代码重建

- `answer-user-prompt-reconstructed.txt` 与 `answer-model-context-reconstructed.xml`：从数据库取该知识条目的 14 个 text 子块，同版本 `modelcontext` 渲染规则生成 `<retrieval>` 证据块，再替换持久化旧模板中的 `<documents>...</context>`。重建结果的前 2,473 字符与日志直接捕获前缀**逐字一致**；重建 5,855 字符 / 13,825 字节。完整 prompt 的尾部不是直接抓到的网络包，报告中已单列这一限制。
- `retrieval-and-citation-facts.json`：汇总日志、最终消息与只读重放后的推导。向量名次来自实际 RRF 分数按源码公式反推；第 9–10 条的分数未由日志打印，是匹配已观测顺序与公式得到的推导值。报告中逐项标注。
- `anchor-generated-question-index-rows.json`：实际数据库点查的锚点块索引行；`runtime_matched_content` 来自保存的检索引用，证明该块此次由“标题 + 生成问题”文本命中。
- `effective-settings.json`：报告用的有效设置摘要；原始值见 `db-tenant-and-agent-config.json`、`db-session-snapshot.json`、`db-models-and-kb.json` 与日志。

## 使用限制

- 没有重新发送问答请求，没有更改知识库、提示词、模型、租户配置或索引；只做了只读 SQL 与容器日志读取。
- 持久化 `messages.rendered_content` 是替换 `<retrieval>` 之前的旧模板（4,256 字符），不能当作实际送入模型的完整 user prompt；真正调用路径在内存中替换，数据库保留旧值。两种内容均在本目录保留，便于核对。
- 问答时使用的历史 `sessions` 列可能与 agent 覆盖后的有效值不同；报告使用实际日志值判断本次行为。
