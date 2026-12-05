# Step 3 工作流收口：#7 #8

- 日期：2026-12-05
- 范围：只处理 #7 `part_of` 逆向开关与 #8 `existing_target` 来源计数。
- 边界：不碰 12 类定稿；不新增类型；不做边界审查或知识发现；不回填任何具体书目。

---

## 一、#7 `part_of` 逆向处理

### 决定

**保留 `bidirectional_required` 的定向开关，不一律走默认规则。**

统一口径：

1. 默认 `bidirectional_required = true`；显式关系按 `relation-types.yml` 的 inverse 映射自动补全。
2. 只有受控 inverse 映射本身不对称、按默认补全会产生语义错误的二次逆向时，才允许在显式关系上设 `false`。
3. `false` 只关闭该条关系的派生逆向；显式关系仍保留 `relation_source: explicit`、`review_status: evidence_backed_relation` 与证据。
4. 不在 KU 里静默使用 `false`；必须在 `note` 或 work package decision 中写明理由。

### 两篇现状

| 文献 | 关系 | 处理 |
|---|---|---|
| 第一篇 | 手斧 → 阿舍利 `part_of` | `bidirectional_required: false`；不生成 `contains` 逆向，避免 `contains → member_of` 的错误二次要求 |
| 第二篇 | 苏美尔 → 美索不达米亚 `located_at`；吉萨大金字塔 → 埃及 `located_at` | 未使用 `false`；默认双向补全，生成 `location_of` |

两篇现在遵循同一判定：**默认双向；只有 schema 不对称且无合适逆向时才定向关闭**。第二篇没有适用对象，因此没有 `false`，不是处理不一致。

### `missing_inverse` 仍为 0 的依据

- `scripts/build_relation_index.py` 的 `_should_build_inverse()`：`bidirectional_required is False` 时不生成逆向。
- `scripts/audit_relation_consistency.py` 的 `requires_inverse()`：同样在 `bidirectional_required is False` 时跳过 inverse 要求。
- 第一篇 `part_of` 的 `false` 只影响该条；其余 `predecessor_of`、`uses_procedure` 与第二篇两条 `located_at` 均默认 true，且各自 reverse 已存在。
- 本轮复核：`audit_relation_consistency.py` 输出 `missing inverse: 0`。

**说明**：这不是“schema 已无缺口”，也不是“完全没有放松规则”。它是把第一篇已有的定向开关提升为明确的工作流口径；#7 的 schema 不对称本身仍保留，未改 `relation-types.yml` 或 `_relation_schema.py`。

---

## 二、#8 `existing_target` 的 source_count

### 决定

同一对象在两篇中重复出现时：

1. 不新建 KU；候选记 `knowledge_match.status: existing_target`，目标写入 `target_refs`。
2. 来源身份以 `(doc_id, source_file)` 去重；同一来源的不同行段不重复增加 `source_count`。
3. 若新来源身份不在现有 `sources` 中：向已有 KU 追加一条 source record（citation、location、sentence_summary、evidence_ref），并重新计算 `source_count`。
4. 若新来源身份已存在：不追加，`source_count` 不变。
5. `no_delta` 只表示知识增量无变化，不表示来源重复；若候选带新来源，仍可追加来源并更新 `source_count`。
6. 新事实或冲突不走本规则：分别走 reconcile / exact change-set。

### 明确不做

- 不回填第二篇的 3 部重复书；不修改第一篇任何 KU 的 `sources` 或 `source_count`。
- 不补造 citation、页码、版次或书目信息。
- 不新增字段；只在 `knowledge-unit-field-contract.md` §3 写入上述口径。

### 例子（只写规则，不执行）

若第二篇再次引用 `World History: A New Perspective`：

- 现有 KU：`publications/world-history-new-perspective.md`；
- 现有来源身份：`(2026-unknown-prehistory, 02-sources/2026-unknown-prehistory/source.md)`；
- 新来源身份：`(2026-unknown-early-civilization, 02-sources/2026-unknown-early-civilization/source.md)`；
- 规则上应追加第二篇 source record，`source_count` 由 1 变 2；
- 本轮不执行该回填。

---

## 三、落点

- #7 工作流口径：`.agents/skills/01-intake/ingest/references/relation-types.md` §二。
- #8 字段口径：`.agents/skills/01-intake/ingest/references/knowledge-unit-field-contract.md` §三。
- 正式缺口状态：`docs/step-03-rule-gaps.md`。
- 未改：`relation-types.yml`、`_relation_schema.py`、`body-template.md`、`taxonomy.md`、12 类 sub_type 枚举、任何 KU/claim/relation 实例。

---

## 四、验证

- `pytest`：245 passed，5 skipped，16 subtests passed。
- 两个 compact-v4 包：`valid: true`，`issues: []`。
- `audit_relation_consistency.py`：broken target 0、invalid relation_type 0、missing inverse 0、weak evidence 0。
- 未做外部核验；未改任何具体书目。
