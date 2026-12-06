# LX-agent

我的知识蒸馏系统。以 `D:/知识蒸馏/Copys/knowledge-distillation-workflow`（v5.3.0）为参考，重新分析、逐层裁剪后保留在这里。

当前版本：v5.3.0

## 原则

- 不原样照搬：每个机制都要回答“为什么需要 / 为什么不要”。
- 先分析、再决定、再落盘；决策记录在 `docs/`。
- 每一步都有产出和验收标准，见 [ROADMAP.md](ROADMAP.md)。
- 原项目里的“信息可视化史”假设（原 8 类知识元、A–E 维度、33 个主题）不自动继承。

## 当前状态

- **四步建设已全部完成并结案**：①知识元类型 → ②具体内容与字段 → ③工作流 → ④边界审查与发现；四步串行，每步均有收尾报告。
- 12 类知识元字段规则已定稿。规则唯一真源为 `.agents/skills/01-intake/ingest/references/knowledge-unit-field-contract.md`；独立判定顺序表见 `docs/step-02-judgment-order.md`，待对齐口归零清单见 `docs/step-02-interface-closeout.md`。
- 第三步用两篇真实文献（`02-sources/2026-unknown-prehistory`、`02-sources/2026-unknown-early-civilization`）跑通五环节并完成类型化写回；逐环节记录、规则缺口清单与收尾见 `docs/step-03-*.md`。
- 第四步交出 `docs/step-04-boundary-review.md`、`docs/step-04-discovery-candidates.md` 与 `docs/step-04-closeout.md`。因暂不补文献，发现清单是「候选 + 未攒够说明 + 续跑顺序」，不是新类型清单。
- 人侧验收口径下仍有未补项（关系 / 证据 / 门禁三层契约、文化与观念两类、结构推理、语义门禁）；按「能独立使用就不补」登记为**已知差距**，不回流第二步、不新增类型。
- 客户端：Claude Code + Codex。`AGENTS.md` 为权威总纲，`CLAUDE.md` 仅作适配引用，`.agents/skills/` 是唯一 Skill 根。
- 校验：pytest 通过（5 项跳过按已登记例外处理），机械校验与关系一致性审计无问题。

四步收尾凭据：`docs/step-01-closeout.md`、`docs/step-02-closeout.md`、`docs/step-03-closeout.md`、`docs/step-04-closeout.md`。

## 目录约定

```text
LX-agent/
├── docs/          分析与决策记录（四步）
├── AGENTS.md      Agent 宪法（权威总纲）
├── .agents/       路由、guards、18 个 skills
├── .codex/        Codex 客户端门禁（hooks.json）
├── 01-domain/     领域配置（不预设，等知识元涌现）
├── 02-sources/    只读来源（只追加）
├── 03-processing/ 摄入处理包
├── scripts/       机械执行器
├── tests/         回归测试
├── 04-knowledge/  知识本体
├── 05-outputs/    输出
└── 06-runtime/    运行状态
```

目录按机制按需启用；`01-domain/` 不预设领域结构，输出层与运行态只随真实数据填充，不预先造内容。
