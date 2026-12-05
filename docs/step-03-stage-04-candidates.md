# Step 3 — 环节 4：Build and decide candidates（第一篇）

- 来源：`2026-unknown-prehistory`（第1章 史前时代）
- 状态：完成候选决策；未写 KU 文件
- 结论：48 个候选，全部完成 `approved / deferred / rejected / no_delta` 裁决；未新增类型

---

## 输入

- `03-processing/2026-unknown-prehistory/semantic-units.jsonl`（24 个 semantic units）
- `03-processing/2026-unknown-prehistory/source-map.jsonl`（62 个 block，145/145 行）
- 现有知识：空；无 KU、claim、relation 可匹配

---

## 用到的规则

- `ingest/SKILL.md` 第 4 步 Build and decide candidates。
- 统一 candidate envelope：`origin_type / origin_ref / candidate_type / payload / evidence_refs / state / decision`。
- `candidate_type` 只取 `unit / claim / relation`；12 类 KU 名称放入 `payload.proposed_type`，不混用。
- 每个候选记录 `knowledge_match`；本库为空，全部为 `novel`、`target_refs: []`。
- 原文的“可能/认为/推测/争议”保留在 claim 的 `attribution` 与 `certainty` 中，不升格为确定事实。
- 映射不上或 12 类装不下的对象：`deferred` 或 `rejected`，记待定，不硬塞、不新增类型。

---

## 一、semantic_type → 12 类映射依据

| semantic_type | 候选类型 | 12 类落点 / 处理 | 映射依据 |
|---|---|---|---|
| `historical_claim` | `claim` | 不落 12 类 KU；作为 claim 候选 | 内容是断言/解释，不是单一实体 |
| `artifact_description` | `unit` | 命名工具传统/器物类型 → `term`；图注中的具体器物 → `work` | 一般类型是分类名称；具体图注对象是可观看触摸的造物 |
| `technique_description` | `unit` | `procedure` | 可重复的操作/工序，不是单件物 |
| `periodization` | `unit` | `term` | 命名的时间分类体系 |
| `theory` / `theory_comparison` | `claim` | 不落 12 类 KU | 理论主张/比较，不是实体 |
| `historiography` | `unit` / `claim` / `person` / `publication` | 按内容拆：分类体系 → `term`；人物 → `person`；书目 → `publication`；解释性叙述 → `claim` | 同一 unit 内混合多种语义角色 |
| `figure_metadata` | `unit` | 图注对象 → `work`（deferred）；视觉特征 → rejected | 图注可给对象名/年代/地点；图像未读，不能支持视觉特征 |
| `bibliographic_record` | `unit` | 具体书目 → `publication`；综述本身 → `no_delta` | 书目条目是可建档文本；综述是来源自述 |

---

## 二、候选输出

- `03-processing/2026-unknown-prehistory/candidate-ledger.jsonl`
- **48 个候选**：

| candidate_type | approved | deferred | rejected | no_delta | 合计 |
|---|---:|---:|---:|---:|---:|
| unit | 19 | 10 | 1 | 1 | 31 |
| claim | 13 | 0 | 0 | 0 | 13 |
| relation | 3 | 1 | 0 | 0 | 4 |
| **合计** | **35** | **11** | **1** | **1** | **48** |

---

## 三、裁决依据

### approved（35）

- 19 个 unit：
  - `term`：Oldowan、Acheulean、Mousterian、Aurignacian、Mode 5、三时代体系、石器时代分期、手斧；
  - `procedure`：Levallois 技术、磨制石器/扁斧装柄、复合工具/弓装接；
  - `place`：Olduvai Gorge、St. Acheul；
  - `publication`：Honour/Fleming、Ponting、Roberts、Stokstad；
  - `person`：Thomsen、Daniel Wilson（有姓名、生卒年与角色）。
- 13 个 claim：每条都保留 `attribution` 与 `certainty`，例如作者论点、学者争议、推测、考古推断。
- 3 个 relation：Oldowan → Acheulean（`predecessor_of`）；Mousterian → Levallois（`uses_procedure`）；手斧 → Acheulean（`part_of`）。

### deferred（11）

| 候选 | 原因 |
|---|---|
| Louis Leakey（person） | 仅姓名与发现者角色；缺生卒/国籍等身份证据；不补造 |
| 5 个图注器物（work） | 仅有图注；图像未读，视觉特征与细部待核；不补造 |
| Homo habilis（unit） | 12 类无生物分类单元；不硬塞 person/term；记待定 |
| Neanderthals（unit） | 同上 |
| 史前/历史（unit） | 一般概念；term 的受控子类不含 concept；记待定 |
| 文明（unit） | 一般概念；term 的受控子类不含 concept；记待定 |
| Oldowan → Homo habilis（relation） | 目标为生物分类单元，12 类无对应；受控关系表无合适谓词；不硬塞 |

### rejected（1）

- 图注对象的“视觉特征”候选：图像未读，图注不足以支持视觉特征 KU；不补造。

### no_delta（1）

- 文献综述/著作列表本身：是来源自述，不新建 KU；具体书目已另建 4 个 `publication` 候选。

---

## 四、20 个未挂 semantic unit 的 block 结论

| block 类别 | 数量 | 结论 |
|---|---:|---|
| heading | 7 | **有意不挂**：结构标题，不单独产生语义单元 |
| image_link | 6 | **有意不挂**：外链图片未下载/未读；图注另有 metadata unit |
| copyright | 5 | **有意不挂**：版权/元数据行，不产生知识候选 |
| paragraph `b002` | 1 | **有意不挂**：章节标题行 |
| paragraph `b052` | 1 | **待核**：源文句段不完整（“它们是根”）；不补全、不建候选 |

source-map 现已记录 42 个 block 的 `candidate_refs`；20 个无候选的 block 均有具体 `no_candidate_reason`；`blocks_without_candidate_review = 0`。

---

## 五、卡在哪 / 缺口

1. **生物分类单元缺口**：`Homo habilis`、`Homo sapiens`、`Neanderthals` 在文献中出现，但 12 类没有生物分类单元类型；已记入 `type-candidates.md` 待定，不新增类型。
2. **一般概念缺口**：`史前/历史/文明` 是一般概念，term 的受控子类不含 `concept`；已记待定，不硬塞 term。
3. **关系谓词缺口**：Oldowan 与 Homo habilis 的关联没有合适受控关系谓词；该 relation 候选 deferred。
4. **图像内容缺口**：6 个外链图片未读，5 个图注器物 work 候选 deferred；没有据图注补写视觉特征。
5. **人物证据缺口**：Leakey 仅有姓名/角色，person 候选 deferred；不补造生卒、国籍。
6. **源文不完整**：b052 句段不完整，未补全、未建候选。
7. **未外部核验**：所有 claim 保留原文语气与归属；未用 Wikipedia/Wikidata 或外部文献改写。
8. **未写 KU 文件**：本环节只做候选决策，没有 typed write-back。

详细 ledger：`03-processing/2026-unknown-prehistory/candidate-ledger.jsonl`。
