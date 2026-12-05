# Step 3 — 现有工作流盘点

> 依据：`.agents/pipeline.md`、`ingest/SKILL.md` 与技能注册表。
> 本文件只描述“现在有什么”，不预设流程，不新增环节。

---

## 一、总体结构

现有系统不是固定线性流水线，而是 **Agent + Skill Contract + Event Routing + State Honesty**；按事件进入相关 Skill。

三条循环：

```text
生产循环：source -> semantic processing -> candidate decision -> typed write-back -> knowledge
成长循环：knowledge/output/external signal -> discovery -> candidate -> typed write-back
治理循环：targeted check -> risk gate -> final closeout
```

Step 3 本轮使用的是**生产循环**；成长与治理循环暂不展开。

---

## 二、五类事件路由

| 输入事件 | 主 Skill | 主要产物 | 下一路由 |
|---|---|---|---|
| 新来源或未处理来源包 | `ingest` | 覆盖证明、semantic units、candidate ledger | 验证、晋升或 defer |
| 已有 KU 需要补足、验证或冲突裁决 | `enrich` / `verify` / `reconcile` | evidence、decision、apply plan | 类型化写回 |
| 库内变化、外部研究或输出产生新信号 | `synthesize` / `retrospect` | discovery candidates | 证据绑定或 defer |
| 查询、写作和展示请求 | `query` / `compose` | output bundle + metadata | file-back 候选或结束 |
| 当前状态、规则、架构或发布收尾 | `inspector` / `system-review` / `system-upgrade` | 定向检查、审查结论、必要投影 | 完成或明确 blocked |

---

## 三、ingest 的五个环节（本轮要跑的）

| # | 环节 | 输入 | 用到的规则 | 产出 |
|---|---|---|---|---|
| 1 | Register | 新来源文件 | 来源只读；doc-id、citation、语言、资产 hash；compact-v4 manifest；`fingerprint_mode = text_crlf_to_lf_v1` | `02-sources/<doc-id>/`、`manifest.json` |
| 2 | Read and map | 已登记来源 | Agent 逐段完整阅读；每块记录 span、类型、read status、连续性、排除理由；覆盖率必须 100% | `03-processing/<doc-id>/source-map.jsonl` |
| 3 | Build semantic units | source map | 跨页/跨段/正文—图注压缩；每 unit 反查 block；记录 loss note 与 uncertainty | `semantic-units.jsonl` |
| 4 | Build and decide candidates | semantic units + 现有知识 | 统一候选 envelope；检索现有 KU/claim/relation；`knowledge_match` 区分 novel/existing/duplicate/conflict/undetermined；完整 reconcile 只在冲突信号时触发 | `candidate-ledger.jsonl` |
| 5 | Typed write-back and closeout | approved 候选 | 仅 approved 写回；evidence 交 verify；冲突交 reconcile；theme/hierarchy 交 growth；summary/manifest/semantic_acceptance | KU/claim/relation/evidence/structure 或 defer/reject/no_delta；`summary.md`、`manifest.json` |

---

## 四、当前状态

- 12 类字段规则已定稿。
- 18 个 Skill 保留。
- 两篇来源已登记：
  - `2026-unknown-prehistory`
  - `2026-unknown-early-civilization`
- 尚无 `source-map.jsonl`、`semantic-units.jsonl`、`candidate-ledger.jsonl`、KU、claim、relation、evidence 实例。
- `01-domain/` 未预设领域结构；`05-outputs/` HTML 已清空继承内容。

---

## 五、本轮调试顺序

1. 用第一篇 `2026-unknown-prehistory` 逐环节跑：Register（已完成）→ Read and map → Semantic units → Candidates → Typed write-back/closeout。
2. 用第二篇 `2026-unknown-early-civilization` 回归同一流程。
3. 两篇对不上的地方记为规则缺口；字段缺口或装不下的对象记入待定，不改已定稿 12 类、不新增类型。
4. 不做边界审查或知识发现。
