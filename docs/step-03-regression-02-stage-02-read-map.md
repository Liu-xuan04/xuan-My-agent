# 第二篇回归 · 环节 2：Read and map

- 来源：`2026-unknown-early-civilization`
- 状态：完成

## 输入

- `source.md` 全文 368 行。
- 12 个章节标题、11 个外链图片、图注、版权行、参考文献。

## 用到的规则

- 逐段阅读正文、标题、图注、表格、脚注、参考文献和必要图片。
- 每个 block 记录 span、类型、read status、continuity 与排除理由。
- 外链图片未读时标 `excluded_with_reason`，不得据图注补推画面。

## 实际输出

- `source-map.jsonl`：143 个 block；368/368 行无缺口覆盖。
- 132 个 read；11 个 image_link `excluded_with_reason`；0 unread。
- 102 个 block 有 `candidate_refs`；41 个 block 有具体 `no_candidate_reason`。
- 类型包含 heading、paragraph、caption、copyright、image_link、reference、title/metadata。

## 卡在哪

- 11 个外链图片全部未下载/未读取；图注可读，图像内容不可读。
- 跨图分隔的船体段落（b47→b50）只保留文字连续性，没有补图。
- 参考文献区跨行条目按原文行段记录，未合并改写。
