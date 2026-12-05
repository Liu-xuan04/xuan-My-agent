# 第二篇回归 · 环节 1：Register

- 来源：`2026-unknown-early-civilization`（第2章 早期文明）
- 状态：完成

## 输入

- 用户提供的 MinerU markdown：第2章 早期文明。
- 已存在的 `02-sources/2026-unknown-early-civilization/source.md`。

## 用到的规则

- 来源只读；`doc_id` 使用 `YYYY-author-keyword`。
- `fingerprint_mode = text_crlf_to_lf_v1`；逐文件 SHA-256。
- `source_assets` 与 `processing_scope.assets` 分开；本包 scope 为 full asset。

## 实际输出

- `source.md`：368 行、55,634 bytes。
- SHA-256：`sha256:3edb8c2442bcd622e15fa76db15b0a1903c7ce2095acea0206f833a93d102c02`。
- `manifest.json` 补齐 `processing_profile: compact-v4`、`processing_scope.mode: full_asset`、`stage: typed_write_back`、`status: processed`。
- `_catalog.md` 已有该 doc_id。

## 卡在哪

- 来源未载作者、书名、出版信息；citation 只能写“第2章 早期文明. MinerU 转换稿, 2026.”。
- 未做外部书目核验；未补造页码、出版社、版次。
