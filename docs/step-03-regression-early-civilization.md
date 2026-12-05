# Step 3 — 第二篇五环节回归：2026-unknown-early-civilization

- 来源：`02-sources/2026-unknown-early-civilization/source.md`（第2章 早期文明）
- 范围：按第一篇的 Register → Read and map → Semantic units → Candidates → Typed write-back 五环节完整回归。
- 结论：五环节均跑通；写回 19 KU、23 claim、2 relation；发现 9 项两篇对不上的规则缺口。

---

## 环节 1：Register

### 输入

- 用户提供的 MinerU markdown：第2章 早期文明。
- 已存在的 `02-sources/2026-unknown-early-civilization/` 目录与 `source.md`。

### 规则

- `doc_id` 使用 `YYYY-author-keyword`；来源只读、不改写。
- `manifest.json.fingerprint_mode = text_crlf_to_lf_v1`；逐文件记录 SHA-256。
- `source_assets` 与 `processing_scope.assets` 分开记录；本包 scope 为 full asset。

### 实际输出

- `source.md`：368 行，55,634 bytes，UTF-8。
- SHA-256：`sha256:3edb8c2442bcd622e15fa76db15b0a1903c7ce2095acea0206f833a93d102c02`。
- `manifest.json` 补齐 `processing_profile: compact-v4`、`processing_scope.mode: full_asset`、`stage: typed_write_back`、`status: processed`、coverage 与 candidate_counts。
- `_catalog.md` 已登记该 doc_id。

### 卡在哪

- 来源未载作者、书名、出版信息；citation 只能写“第2章 早期文明. MinerU 转换稿, 2026.”，不能补造书目。
- 页码、出版社、版次均未载；未做外部书目核验。

---

## 环节 2：Read and map

### 输入

- `source.md` 全文 368 行。
- 12 个章节标题、11 个外链图片、图注、版权行、参考文献。

### 规则

- 逐段阅读正文、标题、图注、表格、脚注、参考文献和必要图片。
- 每个 block 记录 span、类型、read status、continuity 与排除理由。
- 外链图片未读时标 `excluded_with_reason`，不能据图注补推画面。

### 实际输出

- `source-map.jsonl`：143 个 block；368/368 行无缺口覆盖。
- 132 个 read；11 个 image_link `excluded_with_reason`；0 unread。
- 102 个 block 有 candidate_refs；41 个 block 有具体 `no_candidate_reason`。
- 典型 block 类型：heading、paragraph、caption、copyright、image_link、reference、title/metadata。

### 卡在哪

- 11 个外链图片全部未下载/未读取；图注可读，图像内容不可读。
- 部分图注与正文跨图分隔（如船体段落 b47→b50），只保留文字连续性，没有补图。
- 参考文献区存在跨行条目（Beale 的题名跨 b137/b138），按原文行段记录，未合并改写。

---

## 环节 3：Build semantic units

### 输入

- `source-map.jsonl` 的 143 个 block。
- 已读正文、图注、参考文献。

### 规则

- 跨段、跨图、正文—图注关系压缩为同一 semantic unit。
- 每个 unit 反查 source block，并记录 loss note 与 uncertainty。
- 只压缩原文；不补写文献没有的内容。

### 实际输出

- `semantic-units.jsonl`：24 个 unit，全部有 `source_block_refs`。
- 类型分布：historical_claim 11、artifact_description 5、technique_description 4、historiography 1、bibliographic_record 3。
- 覆盖主题：文明概念与美索不达米亚、奥贝德/乌鲁克、文字与印章、货币/轮车、腓尼基、埃及、爱琴海、印度河、中国新石器至商周、其他早期文化、参考文献。
- 不确定性保留：陶轮/犁/铁器起源、夏朝争议、印度河印章功能、非洲冶铁来源、岩画/文字关系等均保留“可能/认为/争议”。

### 卡在哪

- 原文大量使用“文化”“文明”“朝代”“民族”等集合词，语义单元只能保留原词，不能强行映射到 12 类 KU。
- 图片内容未读，图注只能作为文字证据；视觉特征不进入 unit。
- 参考文献的综述段落与书目条目分开压缩，避免把作者自述写成事实。

---

## 环节 4：Build and decide candidates

### 输入

- 24 个 semantic units。
- 143 个 source blocks。
- 现有知识：第一篇已写回 19 KU、13 claim、3 显式 relation。

### 规则

- 每个 semantic_type 说明落点或为什么不落。
- 每个候选记录 `knowledge_match`；现有同名对象标 `existing_target`，不重复建卡。
- 候选在本环节完成 `approved / deferred / no_delta` 裁决；不把未决对象硬塞进 12 类。
- claim 保留归属与不确定性。

### 实际输出

- `candidate-ledger.jsonl`：57 个候选。
  - unit 32：approved 19、deferred 10、no_delta 3。
  - claim 23：approved 23。
  - relation 2：approved 2。
- 映射结果：
  - civilization 3：苏美尔、埃及、印度河流域。
  - place 4：美索不达米亚、苏美尔、埃及、摩亨佐达罗。
  - building 1：吉萨大金字塔。
  - work 3：奥贝德碗、苏美尔圆柱印章、青铜鼎。
  - term 3：楔形文字、埃及象形文字、甲骨文。
  - procedure 2：快轮制陶、范铸法。
  - person 2：居鲁士大帝、Sarah Allan。
  - publication 1：《考工记》。
- `existing_target` + `no_delta` 3：第一篇已有的 Honour/Fleming、Ponting、Stokstad 三部书，未重复建卡。
- deferred 10：奥贝德文化、乌鲁克文化、吕底亚金币、腓尼基人、埃及王朝、商周王朝、纸莎草纸、线性文字 A/B、《死亡之书》、“文明”一般概念。
- 所有 block 有候选或具体 `no_candidate_reason`；无静默跳过。

### 卡在哪

- 考古文化、族群/文化集体、王朝没有 12 类落点；全部 deferred，不新增类型。
- 吕底亚金币图像未读，deferred；《死亡之书》多版本身份未决。
- 现有 publication 匹配只做了 `no_delta`，没有把第二篇来源追加到第一篇 KU 的 `sources`；当时未定义 existing_target 的 source merge。后续已在 `docs/step-03-workflow-closure.md` 定规则；本轮未回填。
- 部分“首个/最早”表述在原文中带争议，claim_type 在 `factual_claim` 与 `contested_claim` 之间需要逐条裁决。

---

## 环节 5：Typed write-back and closeout

### 输入

- 57 个候选；approved 44。
- 第一篇已存在的 claims 与 KUs。

### 规则

- 只写回 approved；deferred/no_delta 保持原状。
- claim 原样保留 attribution/certainty；relation 用受控谓词并逐条写依据。
- 每条写回可反查 candidate、decision、evidence 与 apply result。
- summary 如实写完成/未完成；不声称整包完整校验通过。

### 实际输出

- KU 19：civilization 3、place 4、building 1、work 3、term 3、procedure 2、person 2、publication 1。
- claim 23：追加到 `04-knowledge/quality/claim-registry.yml`；全部有 source/doc_id/span/statement_en。
- relation 2 条显式：
  - 苏美尔 `located_at` 美索不达米亚；
  - 吉萨大金字塔 `located_at` 埃及。
- `relation-index.yml` 总数 9：5 条 explicit，4 条自动逆向。
- 44 个 approved 候选状态改为 `applied`，全部有 `apply_result.applied_ref`。
- `manifest.json`：`status: write_back_complete`，未声明 `semantic_acceptance`；`output_hashes` 与四个逻辑文件一致。
- `summary.md`：写明 44 applied、10 deferred、3 no_delta，以及未完成项。

### 卡在哪

- 3 个 existing publication 只记 `no_delta`；第二篇来源未加入第一篇 KU 的 `sources`，`source_count` 仍为 1。缺少“已有对象追加来源”的写回规则。
- 10 个 deferred 没有 KU/证据；其中考古文化、族群、王朝、材料/文字系统等是类型缺口。
- 未做外部核验；未建层级；未声明全库语义验收或发布门禁通过。
- `part_of` 逆向 schema 不对称的问题在本篇未触发；第一篇已用 `bidirectional_required: false` 规避。后续已在 `docs/step-03-workflow-closure.md` 统一口径：默认 true，仅在 schema 不对称时定向 false；第二篇无需例外。

---

## 两篇对不上的规则缺口清单

| # | 缺口 | 第一篇表现 | 第二篇表现 | 影响 |
|---|---|---|---|---|
| 1 | 考古文化无类型 | 未出现 | 奥贝德、乌鲁克、仰韶、龙山、二里头、奥尔梅克、绳文等反复出现 | 只能 deferred；无法建文化序列 |
| 2 | 王朝/王室的 family-polity 边界未决 | 未出现 | 埃及王朝、商朝、周朝反复出现 | 王朝无法稳定落 family 或 polity |
| 3 | 族群/文化集体无类型 | 未出现 | 腓尼基人、苏美尔人、阿卡德人、亚述人等 | 只能 deferred |
| 4 | term 对“文字系统/材料”的边界未定 | 只有工具/分期术语 | 楔形文字、象形文字、甲骨文可落 term；线性文字 A/B、纸莎草纸边界不清 | 同类对象裁决不一致 |
| 5 | work 的 `design_object` 过载 | 图注器物 deferred | 碗、印章、鼎、钱币、家具都可能塞进 design_object | 子类无法区分器类 |
| 6 | 古代传世文本 publication/archive 边界 | 只有现代出版物 | 《考工记》《死亡之书》 | 传世文本与档案/出版物的界线不清 |
| 7 | `part_of` 逆向 schema 不对称 | handaxe→Acheulean 触发风险 | 未触发 | 自动逆向可能生成 missing inverse |
| 8 | existing_target 的 source merge 未定义 | 无 | 3 部书与第一篇重复 | 无法把第二篇证据追加到已有 KU |
| 9 | city / archaeological_site 粒度未定 | St. Acheul 用 geographical_region | 摩亨佐达罗用 archaeological_site；乌鲁克兼城市/文化 | 同类聚落可能落不同 place 子类 |

后续收口（2026-12-05）：#7 #8 已在 `docs/step-03-workflow-closure.md` 定为工作流口径；#1–#6、#9 仍待裁决。本表保留回归当时的判断。

## 一致之处

- 两篇都坚持“只写 approved、不硬塞 12 类、图像未读不补造、claim 保留归属与不确定性”。
- 两篇都用 `source_count = len(sources)`、`evidence_status: source_backed`，没有虚填 confidence/consensus。
- 两篇都把 deferred/rejected/no_delta 留在 candidate ledger，不为了包完整而写回。
- 两篇的 compact-v4 机械校验均通过；均未声明 `semantic_acceptance` 或完整发布门禁通过。
