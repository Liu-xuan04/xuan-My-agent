# Step 3 — 环节 3：Build semantic units（第一篇）

- 来源：`2026-unknown-prehistory`（第1章 史前时代）
- 状态：完成本环节；未进入 candidates
- 结论：24 个 semantic units，全部反查 source block；未引入原文之外的内容

---

## 输入

- `03-processing/2026-unknown-prehistory/source-map.jsonl`
- 62 个 source blocks；145/145 行覆盖；6 个外链图片 `excluded_with_reason`
- 来源 canonical SHA-256：`sha256:540422c4…915591`

---

## 用到的规则

- `ingest/SKILL.md` 第 3 步 Build semantic units。
- 跨段、跨页、正文—图注关系压缩到同一 semantic unit，不拆成多套 continuity 文件。
- 每个 unit 必须反查 source block，并记录 `loss_notes` 与 `uncertainty`。
- 只处理文献实际出现的内容；文献没写的，不补、不推、不编。
- 图像外链未读取；图注单独作为 metadata，不据图注补推画面。

---

## 实际输出

- `03-processing/2026-unknown-prehistory/semantic-units.jsonl`
- 24 个 semantic units；ID 唯一；全部有 `source_block_refs`。
- 类型分布：

| semantic_type | 数量 |
|---|---:|
| historical_claim | 7 |
| artifact_description | 5 |
| technique_description | 3 |
| historiography | 2 |
| periodization | 2 |
| theory_comparison | 2 |
| theory | 1 |
| figure_metadata | 1 |
| bibliographic_record | 1 |

- source-map 中 42 个 block 已挂 semantic unit 引用；20 个未挂：
  - 7 个 heading
  - 6 个 image_link
  - 5 个 copyright
  - 2 个 paragraph：`prehistory-b002`（章节标题行）与 `prehistory-b052`（源文不完整句）
- `manifest.json` 已补 `semantic_units` 计数与 `stage = semantic_units`；未改 source_assets 或 input_fingerprint。

---

## 卡在哪 / 缺口

1. **源文本身有三处不完整句段**：
   - `prehistory-b006`（行 12-13）：句末停在“就像我”；
   - `prehistory-b013`（行 26-27）：段首从“统相区分”开始；
   - `prehistory-b052`（行 120-121）：句末停在“它们是根”。
   处置：在 source-map 的 `notes` 与对应 unit 的 `uncertainty` 中记录；**不补全**。
2. **6 个外链图片未读取**：图注已读，但图像内容未读；若某条论断必须依赖图像内容才成立，记“待核、不补造”，不新增环节、不下载。
3. **尚未做候选审查**：semantic units 只是压缩单元，不是 KU/claim/relation 候选；候选边界、类型映射和现有知识筛查留给环节 4。
4. **未做外部核验**：所有 summary 只压缩原文，未用 Wikipedia/Wikidata 或外部文献验证；原文中的“可能/认为/推测”保留为 uncertainty。
5. **没有新增类型或字段**：semantic_type 是处理层标签，不是 12 类 KU；未改动已定稿规则。
