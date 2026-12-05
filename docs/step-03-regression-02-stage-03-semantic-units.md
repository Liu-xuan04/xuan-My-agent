# 第二篇回归 · 环节 3：Build semantic units

- 来源：`2026-unknown-early-civilization`
- 状态：完成

## 输入

- `source-map.jsonl` 的 143 个 block。
- 已读正文、图注、参考文献。

## 用到的规则

- 跨段、跨图、正文—图注关系压缩为同一 semantic unit。
- 每个 unit 反查 source block，并记录 loss note 与 uncertainty。
- 只压缩原文；不补写文献没有的内容。

## 实际输出

- `semantic-units.jsonl`：24 个 unit，全部有 `source_block_refs`。
- 类型分布：historical_claim 11、artifact_description 5、technique_description 4、historiography 1、bibliographic_record 3。
- 覆盖：文明概念与美索不达米亚、奥贝德/乌鲁克、文字与印章、货币/轮车、腓尼基、埃及、爱琴海、印度河、中国新石器至商周、其他早期文化、参考文献。
- 陶轮/犁/铁器起源、夏朝争议、印度河印章功能、非洲冶铁来源等不确定性均保留。

## 卡在哪

- 原文大量使用“文化/文明/朝代/民族”等集合词，semantic unit 只能保留原词，不能强行映射到 12 类 KU。
- 图片内容未读，图注只作文字证据；视觉特征不进入 unit。
- 参考文献的综述段落与书目条目分开压缩，避免把作者自述写成事实。
