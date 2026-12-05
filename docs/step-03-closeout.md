# Step 3 收尾报告

- 日期：2026-12-05
- 状态：**已完成（工作流调试）**
- 范围：两篇真实文献的五环节摄入、候选裁决、typed write-back 与规则缺口登记
- 停止点：未进入第四步；未做边界审查或知识发现；9 条缺口等待口径

---

## 一、第三步“完成”的定义

本步“完成”指以下全部成立：

1. 两篇来源均已登记，来源文件只读，SHA-256 与 `text_crlf_to_lf_v1` 指纹可核。
2. 两篇均跑完 Register → Read and map → Semantic units → Candidates → Typed write-back 五个环节。
3. 两篇 source-map 均逐行无缺口覆盖，`unread_blocks = 0`，每个 block 有候选或具体 `no_candidate_reason`。
4. 两篇 semantic units 均反查 source block；候选均完成现有知识筛查与 `approved / deferred / no_delta` 裁决。
5. 只写回 approved；deferred、rejected、no_delta 保留在 candidate ledger，未为了包完整而捎带。
6. 写回对象均有来源行段、candidate decision 与 apply result；claim 保留归属与不确定性。
7. 两包 `validate_processing_package.py` 均 `valid: true`；`summary.md` 如实写明完成/未完成，未声明整包完整校验通过。
8. pytest 失败为 0；5 项跳过按已登记例外处理。
9. 两篇对不上的 9 条规则缺口已登记为“待裁决”，本步不做结论。

“完成”不等于 9 条缺口已解决，也不等于全库 `semantic_acceptance` 或发布门禁通过。

---

## 二、两篇文献的五环节产出

### 第一篇：`2026-unknown-prehistory`

| 环节 | 产出 |
|---|---|
| 1 Register | `source.md` 145 行 / 25,077 bytes；SHA-256 `sha256:540422c4…915591`；manifest 登记 compact-v4 / full asset |
| 2 Read and map | 62 个 block；145/145 行；56 read、6 个外链图片 `excluded_with_reason`；0 unread |
| 3 Semantic units | 24 个 unit；historical_claim 7、artifact_description 5、technique_description 3、historiography 2、periodization 2、theory_comparison 2、其他 3 |
| 4 Candidates | 48 个：approved 35、deferred 11、rejected 1、no_delta 1 |
| 5 Typed write-back | 19 KU、13 claim、3 显式 relation；35 个 applied；`relation-index` 5 条（3 explicit + 2 inverse） |

### 第二篇：`2026-unknown-early-civilization`

| 环节 | 产出 |
|---|---|
| 1 Register | `source.md` 368 行 / 55,634 bytes；SHA-256 `sha256:3edb8c24…02c02`；manifest 登记 compact-v4 / full asset |
| 2 Read and map | 143 个 block；368/368 行；132 read、11 个外链图片 `excluded_with_reason`；0 unread |
| 3 Semantic units | 24 个 unit；historical_claim 11、artifact_description 5、technique_description 4、historiography 1、bibliographic_record 3 |
| 4 Candidates | 57 个：approved 44、deferred 10、no_delta 3（3 部书与第一篇重复） |
| 5 Typed write-back | 19 KU、23 claim、2 显式 relation；44 个 applied；`relation-index` 共 9 条（5 explicit + 4 inverse） |

逐站记录：

- 第一篇：`docs/step-03-stage-01-register.md` 至 `docs/step-03-stage-05-writeback.md`。
- 第二篇：`docs/step-03-regression-02-stage-01-register.md` 至 `docs/step-03-regression-02-stage-05-writeback.md`。
- 汇总：`docs/step-03-regression-early-civilization.md`。

---

## 三、9 条规则缺口

正式清单：`docs/step-03-rule-gaps.md`。

- 全部 9 条状态为 **待裁决**。
- #1 考古文化、#3 族群/文化集体：已归入 `04-knowledge/structure/taxonomy/type-candidates.md` 的待定对象；只登记，不补、不新增类型。
- #2 #4 #5 #6 #9：只描述现象与涉及规则位置；未改任何已定稿边界、子类枚举或判定。
- #7 #8：只登记两篇处理差异；未改 relation schema、审计或写回流程。
- 本步不对 9 条做结论；不启动边界审查或知识发现。

---

## 四、`bidirectional_required: false` 与机械校验

- 第一篇：`terms/handaxe.md` 的 `part_of` 关系显式设置 `bidirectional_required: false`；因此 `part_of` 没有生成自动 `contains` 逆向。
- 第二篇：未使用 `bidirectional_required: false`；2 条 `located_at` 均按默认规则双向补全。
- 两篇并不完全一致：第一篇有 1 条定向关闭逆向，第二篇完全走默认。
- `audit_relation_consistency.py` 的 `missing inverse: 0` 是在第一篇这 1 条定向设置下成立，**不能理解为 schema 已无缺口，也不能说是完全没有放松规则**。第二篇的 0 是默认规则下的 0。
- 该差异已登记为 #7，本步不改 schema。若后续要求“全 0 必须完全由默认规则产生”，需要先裁决 #7。

---

## 五、三笔账

### 1. pytest

- **245 passed, 5 skipped, 16 subtests passed**；失败 0。
- 5 项跳过仍按已登记例外处理：依赖原项目 B.2/C.6 主题与议题结构节点；不合成数据、不补造节点。

### 2. 提交与推送

- 上一轮工作已提交并推送：`6a847b4 Step 3: 写回第一篇并回归第二篇五环节` → `origin/main`。
- 本轮收尾改动提交并推送后，以 `git log -1 --oneline` 为准。

### 3. 规则真源

- 字段、类型、sub_type、来源结构与正文边界以 `.agents/skills/01-intake/ingest/references/knowledge-unit-field-contract.md` 为唯一真源。
- 本轮未修改该文件；未修改 `relation-types.yml`、`body-template.md`、`taxonomy.md`、`AGENTS.md` 或任何已定稿枚举。

---

## 六、落盘清单

- 处理包：`03-processing/2026-unknown-prehistory/`、`03-processing/2026-unknown-early-civilization/`。
- 知识对象：`04-knowledge/units/**`（38 个 KU）；`04-knowledge/quality/claim-registry.yml`（36 个 claim）；`04-knowledge/quality/relation-index.yml`（9 条 relation）。
- 收尾与缺口：`docs/step-03-closeout.md`、`docs/step-03-rule-gaps.md`。
- 逐站记录：第一篇 5 份、第二篇 5 份。
- 待定对象：`04-knowledge/structure/taxonomy/type-candidates.md`（新增 #1 #3 登记）。

---

## 七、本步遗留项

1. 9 条规则缺口全部待裁决；本步不处置。
2. 第一篇 11 deferred、1 rejected、1 no_delta；第二篇 10 deferred、3 no_delta，均保留在 ledger。
3. 17 个外链图片（第一篇 6、第二篇 11）未读取；未据图注补写视觉特征。
4. 未做外部事实核验；38 个 KU 全部为单一来源。
5. 未建立 domain / dimension / theme / topic 层级。
6. 两包均未声明 `semantic_acceptance`；未声称全库完整校验或发布门禁通过。
7. 第一篇 `b052` 句段不完整；第二篇来源缺作者、书名、出版信息。
8. pytest 5 项跳过仍为已登记例外。

---

## 八、停止点

- 第三步到此为止。
- 未自行开始第四步；未补类型；未修订已定稿规则；未做边界审查或知识发现。
- 9 条缺口如何处置，等待用户口径。
