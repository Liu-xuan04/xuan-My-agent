# 2026-unknown-early-civilization — compact-v4 处理摘要

- 来源：`02-sources/2026-unknown-early-civilization/source.md`（第2章 早期文明）
- 处理日期：2026-12-05
- 当前状态：五环节回归完成，typed write-back 已完成；本包未声明完整校验通过

## 完成范围

- 覆盖：143 个 source block，368/368 行；132 个 read，11 个外链图片 `excluded_with_reason`；`unread_blocks = 0`。
- 语义单元：24 个，全部反查 source block。
- 候选：57 个；44 个 approved 已写回，10 个 deferred、3 个 no_delta 保持原状。
- 写回：19 个 KU、23 个 claim、2 个显式 relation。
- 关系索引由 `scripts/build_relation_index.py` 生成；2 条显式关系，另有 2 条按受控 schema 自动补全的逆向关系。

## 写回结果

| 对象 | 数量 | 位置 |
|---|---:|---|
| KU | 19 | `04-knowledge/units/{civilizations,places,buildings,works,terms,procedures,persons,publications}/` |
| claim | 23 | `04-knowledge/quality/claim-registry.yml` |
| 显式 relation | 2 | 相关 KU frontmatter；投影在 `04-knowledge/quality/relation-index.yml` |

- KU 类型：civilization 3、place 4、building 1、work 3、term 3、procedure 2、person 2、publication 1。
- 所有 KU 使用 `evidence_status: source_backed`，`source_count: 1`；未写 `confidence`、`consensus`、`verification_level` 或外部核验状态。
- 所有 claim 保留候选阶段的 `attribution` 与 `certainty`；`statement_en` 为忠实工作翻译，原文为中文。
- 每条 KU、claim、relation 均可反查到 candidate、decision、来源行段和 apply 结果。

## 显式关系

| 关系 | 端点 | 依据 |
|---|---|---|
| `located_at` | 苏美尔 → 美索不达米亚 | 文本称苏美尔位于美索不达米亚南部（L13） |
| `located_at` | 吉萨大金字塔 → 埃及 | 文本称吉萨大金字塔在埃及（L132-L146） |

## 与第一篇的匹配结果

- `The Visual Arts: A History, 4th ed.`、`World History: A New Perspective`、`Art History` 三项书目已存在于第一篇；本包以 `existing_target` 记为 `no_delta`，没有重复建卡。
- 其余对象按现有知识筛查记为 `novel`；未发现 `potential_conflict`。

## 未完成 / 未声明

- 10 个 deferred、3 个 no_delta 未写回；原因保留在 candidate ledger。
- 11 个外链图片未下载/未读取；未据图注补写视觉特征。
- 未做外部事实核验；未使用 Wikipedia、Wikidata 或其他外部文献。
- 未建立 domain / dimension / theme / topic 层级；19 个 KU 的层级字段仍为空。
- 未完成全库的完整语义验收或发布门禁；本摘要只说明本包五环节回归与 typed write-back 的实际结果。
- 本包 `semantic_acceptance` 未声明；`status` 不是 `completed`。

## 未解决项

- 考古文化（奥贝德、乌鲁克）无 12 类落点。
- 族群/文化集体（腓尼基人）无 12 类落点。
- 王朝/王室在 `family` 与 `polity` 之间的边界未决。
- 纸莎草纸、线性文字 A/B、一般概念“文明”等仍待定。
- 吕底亚金币因图像未读 deferred；《死亡之书》多版本身份未决。
