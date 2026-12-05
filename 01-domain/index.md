# 领域配置总入口

本目录保存可替换的领域配置。通用规则仍以 `AGENTS.md` 为权威；本目录不预设任何具体领域。

## 一、当前状态

- **领域配置**：未初始化。
- **Domain / Dimension / Theme / Topic**：均未设定；第三步产出真实知识元后，再按材料确定。
- **hierarchy 版本**：未设定；不预设。
- **知识元类型**：13 类已配置；尚无知识元实例。
- **知识规模**：0；以实际摄入后的扫描为准。

## 二、配置文件

| 文件 | 职责 |
|---|---|
| `taxonomy-registry.md` | 知识元类型体系：13 类基础类型、候选类型、晋升/合并/弃用规则 |
| `domain-registry.md` | Level 1 Domain：当前未设定，保留演化规则 |
| `dimension-registry.md` | Level 2 维度：当前未设定，保留演化规则 |
| `workflow-overrides.md` | 领域覆盖：当前未设定 |
| `naming-conventions.md` | 通用命名规则 |

## 三、候选观察队列

| 文件 | 职责 |
|---|---|
| `04-knowledge/structure/taxonomy/type-candidates.md` | 类型候选观察队列 |

## 四、执行约束

1. 不直接新增正式类型；新类型先进入类型候选观察队列。
2. 不预设 Domain / Dimension / Theme / Topic；第三步产出真实知识元后再按材料确定。
3. 能作为 `sub_type` 解决的问题，不晋升为新 `type`。
4. 类型晋升必须通过 `evolve-hierarchy`、系统审查与状态诚实门槛。
5. 若通用 Skill 与领域配置出现可复现冲突，按 `AGENTS.md` 优先级解释并触发 `system-upgrade`。

## 五、状态快照入口

以下命令只用于生成辅助状态快照，不是领域配置、知识裁决或工作流完成标准：

```bash
python scripts/audit_repo.py
```

语义阅读、类型判断、层级演化和关系裁决仍由 Agent / Skill Contract 处理。
