# Step 3 — 环节 2：Read and map（第一篇）

- 来源：`2026-unknown-prehistory`（第1章 史前时代）
- 状态：完成本环节；未进入 semantic units / candidates
- 结论：145 行全部纳入 span，覆盖率 100%；未读块 0

---

## 输入

- `02-sources/2026-unknown-prehistory/source.md`
- 行数：145
- 字节：25,077
- canonical SHA-256：`sha256:540422c4409376dd1fbfe63d593340a79435ca557ea9fc756eae9bd715739591`

---

## 用到的规则

- `ingest/SKILL.md` 第 2 步 Read and map。
- Agent 逐段阅读正文、标题、图注、版权行、参考文献。
- 每个 source block 记录 span、类型、read status、连续性、排除理由。
- 所有 scope 资产的行跨度并集必须覆盖全文；`unread = 0` 才能进入下一环节。
- 图片外链没有本地图像资产时，如实标为 `excluded_with_reason`，不假装读过图像内容。

---

## 实际输出

- `03-processing/2026-unknown-prehistory/source-map.jsonl`
- 62 个 source blocks，145/145 行覆盖，内部缺口 0。
- 类型分布：

| block_type | 数量 | read 状态 |
|---|---:|---|
| heading | 7 | read |
| paragraph | 31 | read |
| caption | 5 | read |
| copyright | 5 | read |
| reference | 8 | read |
| image_link | 6 | excluded_with_reason |

- read 块：56；excluded_with_reason 块：6；unread：0。
- 6 个 image link 的排除理由：仅有外部 CDN URL，本环节未下载/未读取图像内容；图注已单独读取。
- 每个 block 已记录 `semantic_unit_refs: []`、`candidate_refs: []`、`no_candidate_reason: "candidate review deferred to stage 4"`。
- `manifest.json` 已补 `processing_profile = compact-v4`、`processing_scope.mode = full_asset`、本环节 coverage 计数；未改 source_assets 或 input_fingerprint。

---

## 卡在哪 / 缺口

1. **图片内容未读**：6 个图片是外链，未下载；图注已读，但图像本身未做视觉读取。若后续语义单元需要图像内容，必须下载并另行记录，不可根据图注补推画面。
2. **尚未做候选审查**：所有 block 的 `candidate_refs` 为空，`no_candidate_reason` 暂写“deferred to stage 4”；这不是最终候选结论。
3. **尚未通过完整 processing 包校验**：`semantic-units.jsonl`、`candidate-ledger.jsonl`、`summary.md` 还不存在；本环节只验证 source-map 覆盖率，不能声称 compact-v4 包已完成。
4. **参考文献区**已纳入 span 并逐段读取；未从参考文献反推正文未写的内容。
