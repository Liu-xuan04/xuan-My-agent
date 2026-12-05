# My-Agent

我的知识蒸馏系统。以 `../Copys/knowledge-distillation-workflow`（v5.3.0）为参考，重新分析、逐层裁剪后保留在这里。

当前版本：v5.3.0

## 原则

- 不原样照搬：每个机制都要回答“为什么需要 / 为什么不要”。
- 先分析、再决定、再落盘；决策记录在 `docs/`。
- 每一步都有产出和验收标准，见 [ROADMAP.md](ROADMAP.md)。
- 原项目里的“信息可视化史”假设（原 8 类知识元、A–E 维度、33 个主题）不自动继承。

## 当前状态

- 阶段：Step 2 已完成（12 类字段全部定稿；未开始 Step 3/4）
- 已复制：COPYS 的 Agent 层、18 个 Skill、脚本、测试、适配层
- 领域：通用个人知识库；客户端：Claude Code + Codex
- 字段计划：`docs/step-02-field-plan.md`；person、work、publication、archive、procedure、term、place、institution、event、family、building、polity 已定稿，下一步 civilization

## 目录约定

```text
My-Agent/
├── docs/          分析与决策记录（四步）
├── AGENTS.md      Agent 宪法（基线已复制，按四步调整）
├── .agents/       路由、guards、18 个 skills
├── 01-domain/     领域配置（类型已调整）
├── scripts/       机械执行器
├── tests/         回归测试
├── 04-knowledge/  知识本体
├── 05-outputs/    输出
└── 06-runtime/    运行状态
```

不是所有目录都会出现：用不上的机制直接不建，不留空壳。
