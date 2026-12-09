# event-radar-data

`event-radar` 项目的公开不可篡改事件数据归档仓库（与代码仓库分离）。

## 目录结构（按天分片、只追加纯文本 JSONL）
- `data/l0/YYYY/YYYY-MM-DD.jsonl`：不可变原始索引（标题、简短摘录、规范原链、`published_at` + `captured_at` 双时间戳与原文 SHA-256 指纹）
- `data/l1/YYYY/YYYY-MM-DD.jsonl`：实时冻存的客观结构化事实标签（含 `extracted_at`、`model_version`、`schema_version`）
- `data/l2/`：事后行情脉冲对照验证表

> 约定：本公开仓库不保存第三方媒体的整篇长文原文，不提交二进制 `.sqlite` 文件与任何密钥凭据。
