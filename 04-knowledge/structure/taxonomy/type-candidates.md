# 类型候选观察队列

本文件只记录“现有知识元类型无法清晰表达”的类型候选，不表示类型已晋升。

## 已晋升为正式类型（非候选）

- `building`（建筑）：2026-12-03 从 `place` 分离，正式类型。
- `polity`（政治实体）：2026-12-03 从 `place` 分离，正式类型。
- `civilization`（文明）：2026-12-03 从 `place` 分离，正式类型。
- `family`（家族）：2026-12-03 依据 PNP-KU 分析新增，正式类型。
- `archive`（文献与档案）：2026-12-03 依据 PNP-KU 分析新增；只收未出版/档案性文献，已出版文本仍归 `publication`。

## 待定对象（非类型候选）

- **一般概念／多词主张／思想整体**：一般概念不是 `term` 的 sub_type；需要多个词才能说清的主张或思想整体，也不归入现有类型。暂不建卡；只记录来源定位、原词/原文与简短描述；不新增类型、不写回。这不是新类型候选。
- **生物分类单元／物种**：`Homo habilis`、`Homo sapiens`、`Neanderthals` 等在本篇文献出现，但 12 类无生物分类单元类型；不硬塞 `person` 或 `term`；暂不建卡，只记录待定。

## 当前候选

尚未登记类型候选。本环节不预设、不编造候选。

## 登记格式（有候选时使用）

```yaml
- candidate: <候选类型名>
  status: candidate | needs_evidence | ready_for_review | approved | rejected
  observed_in: [<来源或实例位置>]
  existing_type_gap: <为什么现有类型无法表达>
  boundary: <与现有类型的边界>
  counterexamples: [<反例或不适用的对象>]
  migration_impact: <若晋升，需改动的目录、字段、脚本、测试>
```

## 晋升条件

- 现有类型无法清晰表达其语义角色。
- 在多个独立来源或实例中反复出现，不是一次性分类困难。
- 有明确边界、反例和迁移影响说明。
- 通过 `evolve-hierarchy`、边界测试与状态诚实门槛。

权威规则见 `01-domain/taxonomy-registry.md` 与 `01-domain/workflow-overrides.md`。
