# 2026-unknown-prehistory — compact-v4 处理摘要

- 来源：`02-sources/2026-unknown-prehistory/source.md`（第1章 史前时代）
- 处理日期：2026-12-05
- 当前状态：typed write-back 已完成；本包未声明完整校验通过

## 完成范围

- 覆盖：62 个 source block，145/145 行；56 个 read，6 个外链图片 `excluded_with_reason`；`unread_blocks = 0`。
- 语义单元：24 个，全部反查 source block。
- 候选：48 个；35 个 approved 已写回，11 个 deferred、1 个 rejected、1 个 no_delta 保持原状。
- 写回：19 个 KU、13 个 claim、3 个显式 relation。
- 关系索引由 `scripts/build_relation_index.py` 生成；3 条显式关系，另有 2 条按受控 schema 自动补全的逆向关系。

## 写回结果

| 对象 | 数量 | 位置 |
|---|---:|---|
| KU | 19 | `04-knowledge/units/{terms,procedures,places,publications,persons}/` |
| claim | 13 | `04-knowledge/quality/claim-registry.yml` |
| 显式 relation | 3 | 相关 KU frontmatter；投影在 `04-knowledge/quality/relation-index.yml` |

- KU 类型：term 8、procedure 3、place 2、publication 4、person 2。
- 所有 KU 使用 `evidence_status: source_backed`，`source_count: 1`；未写 `confidence`、`consensus`、`verification_level` 或外部核验状态。
- 所有 claim 保留候选阶段的 `attribution` 与 `certainty`；`statement_en` 为忠实工作翻译，原文为中文。
- 每条 KU、claim、relation 均可反查到 candidate、decision、来源行段和 apply 结果。

## 显式关系

| 关系 | 端点 | 依据 |
|---|---|---|
| `predecessor_of` | 奥杜韦文化 → 阿舍利文化 | 文本称阿舍利在奥杜韦工具制造衰落时期传播（L40-L42） |
| `uses_procedure` | 莫斯特文化 → 勒瓦卢瓦技术 | 文本称莫斯特类型由勒瓦卢瓦技术制作（L75-L76） |
| `part_of` | 手斧 → 阿舍利文化 | 文本称手斧是阿舍利工具中按形状划分的类型（L42-L44） |

## 未完成 / 未声明

- 11 个 deferred、1 个 rejected、1 个 no_delta 未写回；原因保留在 candidate ledger。
- 6 个外链图片未下载/未读取；未据图注补写视觉特征。
- 未做外部事实核验；未使用 Wikipedia、Wikidata 或其他外部文献。
- 未建立 domain / dimension / theme / topic 层级；19 个 KU 的层级字段仍为空。
- 未完成全库的完整语义验收或发布门禁；本摘要只说明本包 typed write-back 的实际结果。
- 本包 `semantic_acceptance` 未声明；`status` 不是 `completed`。

## 未解决项

- 生物分类单元（Homo habilis、Homo sapiens、Neanderthals）无 12 类落点，仍待定。
- 一般概念（史前/历史/文明）仍待定。
- 图注器物 work 候选因图像未读 deferred。
- Leakey 因身份证据不足 deferred。
- `b052` 源文句段不完整，未补全。
