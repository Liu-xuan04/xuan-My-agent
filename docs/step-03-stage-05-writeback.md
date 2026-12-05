# Step 3 — 环节 5：Typed write-back and closeout（第一篇）

- 来源：`2026-unknown-prehistory`（第1章 史前时代）
- 状态：typed write-back 完成；未声明整包完整校验通过
- 结论：35 个 approved 已写回；11 deferred、1 rejected、1 no_delta 保持原状

## 输入

- `candidate-ledger.jsonl`：48 个候选；approved 35、deferred 11、rejected 1、no_delta 1。
- `source-map.jsonl`：62 个 block，145/145 行。
- `semantic-units.jsonl`：24 个语义单元。
- 现有知识：空；无重复对象。

## 规则

- 只有 `approved` 写回；deferred / rejected / no_delta 不写 KU、不写证据。
- claim 保留候选阶段的 `attribution` 与 `certainty`，不升格为确定断言。
- 每条 KU、claim、relation 都绑定来源文件与具体行段，并记录 candidate decision 与 apply result。
- 关系只用受控谓词；`part_of` 的逆向 schema 存在不对称，本条显式关闭自动逆向，避免生成错误 `member_of`。
- `source_count` 由 `sources` 去重派生；`evidence_status` 按实际证据写 `source_backed`。
- 未发生真实外部核验，不写 `confidence`、`consensus`、`verification_level` 或 `last_verified`。

## 实际输出

### KU（19）

| 类型 | 数量 | 文件 |
|---|---:|---|
| term | 8 | `oldowan`, `acheulean`, `handaxe`, `mousterian`, `aurignacian`, `mode-5-microlith`, `three-age-system`, `stone-age-periodization` |
| procedure | 3 | `levallois-technique`, `polished-stone-adze`, `composite-bow` |
| place | 2 | `olduvai-gorge`, `st-acheul` |
| publication | 4 | `visual-arts-history`, `world-history-new-perspective`, `history-of-the-world`, `art-history` |
| person | 2 | `jurgensen-thomsen`, `daniel-wilson` |

- 全部 `evidence_status: source_backed`，`source_count: 1`。
- 每张卡有 `## 内容`、`## 关系与证据`、`## 验证状态`、`## 参考文献`；来源记录含 `sentence_summary` 与 `evidence_ref.source_span`。

### Claim（13）

- 写入 `04-knowledge/quality/claim-registry.yml`。
- 全部有 `statement_zh`、`statement_en`、`claim_type`、`attribution`、`certainty`、来源 `doc_id` 与 `source_span`。
- `statement_en` 是忠实工作翻译；原文为中文。推测、争议、学者归属均原样保留。

### Relation（3 条显式）

| candidate | relation | 端点 | 依据 |
|---|---|---|---|
| `cand-prehistory-rel-oldowan-precedes-acheulean` | `predecessor_of` | 奥杜韦 → 阿舍利 | L40-L42 |
| `cand-prehistory-rel-mousterian-levallois` | `uses_procedure` | 莫斯特 → 勒瓦卢瓦 | L75-L76 |
| `cand-prehistory-rel-handaxe-part-of-acheulean` | `part_of` | 手斧 → 阿舍利 | L42-L44 |

- `relation-index.yml` 共 5 条：3 条 explicit，2 条自动逆向（`successor_of`、`procedure_used_by`）。
- `part_of` 显式设置 `bidirectional_required: false`；原因见“卡在哪”。

### 追踪与状态

- 35 个 approved 候选状态改为 `applied`，每条有 `apply_result.applied_ref`。
- 11 deferred、1 rejected、1 no_delta 未改状态，未进入 KU 或证据。
- `manifest.json` 记录 coverage、candidate_counts、apply_summary、output_hashes；`status = write_back_complete`，不是 `completed`。
- `summary.md` 如实写明完成/未完成范围；未声明 `semantic_acceptance`。

### 验证

- `validate_processing_package.py 03-processing/2026-unknown-prehistory`：`valid: true`，`issues: []`。
- `audit_relation_consistency.py`：broken target 0、invalid relation_type 0、missing inverse 0、weak evidence 0。
- `audit_repo.py --json`：7 个机械必需字段无缺失；type/sub_type 枚举无非法值；13 个 claim 全部有 source/span/statement_en；3 条 explicit relation 全部有证据。
- `pytest`：245 passed，5 skipped，16 subtests passed（最终结果见本轮提交记录）。

## 卡在哪

1. **`part_of` 逆向 schema 不对称**：`part_of → contains`，但 `contains → member_of`。若自动补全，会生成 `contains` 后反过来要求 `member_of`，形成缺 inverse。本次对 `part_of` 关闭自动逆向；schema 本身仍不对称。后续已在 `docs/step-03-workflow-closure.md` 定为工作流口径：默认 true，仅此类不对称时定向 false；未改受控词表。
2. **11 个 deferred 未写回**：Leakey 身份证据不足；5 个图注器物图像未读；Homo habilis/Neanderthals 无生物分类类型；史前/历史/文明无一般概念类型；Oldowan→Homo habilis 关系无目标类型与谓词。
3. **1 个 rejected**：图注对象视觉特征，图像未读，不补造。
4. **1 个 no_delta**：文献综述自述，不新建 KU；具体书目已另建 4 个 publication。
5. **未做外部核验**：所有证据为单一来源；没有 Wikipedia/Wikidata 或多来源确认。
6. **未建层级**：19 个 KU 均未挂 domain/dimension/theme/topic。
7. **未声明完整校验**：processing 包机械校验通过，不等于全库语义验收或发布门禁通过。
8. **源文不完整**：b052 句段不完整，未补全、未建候选。
