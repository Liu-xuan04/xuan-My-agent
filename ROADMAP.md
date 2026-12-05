# 调试路线图（按你的四步）

> 约束：18 个 Skill 全部保留；Step 1–2 不造实例，实例由你在 Step 3 提供；每一步只改当前步骤负责的层。

## Step 1 — 知识元类型（已收尾，2026-12-03）

- 目标：确认“哪些对象算一类知识元”，以及类型之间的边界。
- 不碰：字段细节（Step 2）、工作流（Step 3）、边界发现（Step 4）。
- 产出：`docs/step-01-ku-types.md`、`docs/step-01-types-overview.md`、10 类类型骨架。
- 结果：新增 `building`、`polity`、`civilization`、`family`、`archive`；`place` 只留自然地理/空间位置；共 13 类。
- 收尾报告：[docs/step-01-closeout.md](docs/step-01-closeout.md)。
- 完成标准：类型清单唯一、类型边界可判定、跨文件矛盾有处理结论。

## Step 2 — 知识元内容与字段（已完成，12 类，2026-12-05）

- 目标：每类知识元具体写什么；frontmatter 必填/选填；正文模板。
- 前提：Step 1 类型定稿后再动。
- 已定：必填 7 项、来源增加句意摘要/原书摘录、正文采用 PNP 两段式；见 [docs/step-02-field-plan.md](docs/step-02-field-plan.md)。
- 逐类进度：12 类全部定稿，见 `docs/step-02-*.md`；接口闭合见 `docs/step-02-interface-closeout.md`；判定顺序见 `docs/step-02-judgment-order.md`；遗留项见 `docs/step-02-closeout.md`。
- 停止点：未开始 Step 3 工作流与 Step 4 边界审查。
- 产出：字段契约、正文模板、校验规则；其余类型逐类定稿中。

## Step 3 — 工作流

- 目标：摄入 → 候选 → 写回 → 验证 → 输出的实际流程。
- 说明：你会在这里提供真实实例；用实例反推流程是否顺手。
- 产出：定制版 `pipeline` 与 Skill 调整。

## Step 4 — 边界审查与发现

- 目标：什么该收、什么不该收；系统边界、类型候选、越界处理。
- 产出：边界清单 + 候选观察队列。
