# Step 3 — 环节 1：Register

- 状态：完成（两篇均已登记）
- 未做：Read and map、semantic units、candidates、write-back

---

## 输入

| 文件 | 原始路径 | 字节 |
|---|---|---|
| 第1章 史前时代 | `D:\MinerU_markdown_5第1章史前时代_2129110640160493568.md` | 25,077 |
| 第2章 早期文明 | `D:\MinerU_markdown_6第2章早期文明_2129110728077299712.md` | 55,634 |

---

## 用到的规则

- `ingest/SKILL.md` 第 1 步 Register。
- `02-sources/` 只追加，不改写、不删除。
- doc-id、citation、语言、source asset SHA-256；`fingerprint_mode = text_crlf_to_lf_v1`。
- compact-v4 manifest 记录 source_assets、processing_scope 与 input_fingerprint。
- 来源元数据缺失时如实标注，不编造作者、书名或出版年。

---

## 实际输出

| doc_id | 标题 | 源文件 | canonical SHA-256 |
|---|---|---|---|
| `2026-unknown-prehistory` | 第1章 史前时代 | `02-sources/2026-unknown-prehistory/source.md` | `sha256:540422c4409376dd1fbfe63d593340a79435ca557ea9fc756eae9bd715739591` |
| `2026-unknown-early-civilization` | 第2章 早期文明 | `02-sources/2026-unknown-early-civilization/source.md` | `sha256:3edb8c2442bcd622e15fa76db15b0a1903c7ce2095acea0206f833a93d102c02` |

- 两个 `manifest.json` 已写入；`source_assets_state` 校验均为 `registered`、`issues: []`。
- `02-sources/_catalog.md` 已登记两行。
- 未创建 `03-processing/` 任何语义工件。

---

## 卡在哪 / 缺口

1. 两篇 md 只有章节标题与正文，**没有作者、书名、出版年、出版社**等书目元数据。
   - 处置：citation 明确写“来源未载作者、书名、出版信息”；`document_metadata` 对应字段为 `null`；没有编造。
   - doc-id 的 `2026` 是接收/转换年，不是出版年；manifest 的 `received_at` 已写明 2026-12-05。
2. 图片是外链 CDN 地址，未下载为本地资产。
   - 处置：本环节只登记正文 md；图片资产未纳入 source_assets，等阅读阶段确认是否必须下载。
3. 两篇的 `doc-id` 使用 `unknown` 占位，后续若从真实文献补到作者/书名，可另建迁移映射；本环节不猜。
