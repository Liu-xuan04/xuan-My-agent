# 第二篇回归 · 环节 5：Typed write-back and closeout

- 来源：`2026-unknown-early-civilization`
- 状态：完成；未声明整包完整校验通过

## 输入

- 57 个候选；approved 44。
- 第一篇已存在的 claims 与 KUs。

## 用到的规则

- 只写回 approved；deferred/no_delta 保持原状。
- claim 原样保留 `attribution` 与 `certainty`；relation 用受控谓词并逐条写依据。
- 每条写回可反查 candidate、decision、evidence 与 apply result。
- summary 如实写完成/未完成；不声称整包完整校验通过。

## 实际输出

- KU 19：civilization 3、place 4、building 1、work 3、term 3、procedure 2、person 2、publication 1。
- claim 23：追加到 `04-knowledge/quality/claim-registry.yml`。
- relation 2 条显式：苏美尔 `located_at` 美索不达米亚；吉萨大金字塔 `located_at` 埃及。
- `relation-index.yml` 总数 9：5 条 explicit，4 条自动逆向。
- 44 个 approved 状态改为 `applied`，均有 `apply_result.applied_ref`。
- `manifest.json`：`status: write_back_complete`，未声明 `semantic_acceptance`；`output_hashes` 与四个逻辑文件一致。
- `summary.md`：44 applied、10 deferred、3 no_delta；未声称完整校验通过。

## 卡在哪

- 3 个 existing publication 只记 `no_delta`；第二篇来源未加入第一篇 KU 的 `sources`，`source_count` 仍为 1。
- 10 个 deferred 未写回；其中考古文化、族群、王朝、材料/文字系统等是类型缺口。
- 未做外部核验；未建层级；未声明全库语义验收或发布门禁通过。
