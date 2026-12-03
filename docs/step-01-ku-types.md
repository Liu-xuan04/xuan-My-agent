# Step 1 — 知识元类型调试

> 范围：只处理“类型”。字段细节留给 Step 2，工作流留给 Step 3，边界发现留给 Step 4。
> 约束：18 个 Skill 全部保留；本步不造实例；实例由你在 Step 3 提供。
> 基线：`My-Agent/` 已原样复制 COPYS；除本文件、README 和 ROADMAP 外，未改任何语义文件。
>
> **后续更新（2026-12-03）**：类型已调整为 13 类（新增 `building`、`polity`、`civilization`、`family`、`archive`），以 [step-01-types-overview.md](step-01-types-overview.md) 第十一节和 [step-01-type-gaps.md](step-01-type-gaps.md) 为准；本文保留为初始分析记录。

---

## 一、结论先说

1. 现行模型是 **8 类知识元（KU）+ 4 类结构节点（structure node）+ 断言/证据层**。
2. 对“通用个人知识库”来说，8 类基本够用，**建议先原样保留**。
3. 但 COPYS 内部对类型的说明有 **4 处互相矛盾**，必须先统一口径；否则 Step 2 的字段会继续分叉。
4. 改类型不是改一份文档：8 类被写死在脚本、测试、验证器和图谱配色里，任何增删都要同步这些位置。

---

## 二、现行类型模型（事实）

### 2.1 三层对象

| 层 | 内容 | 存放位置 |
|---|---|---|
| Layer 3 结构节点 | domain / dimension / theme / topic | `04-knowledge/structure/` |
| Layer 2a 知识元 | person / institution / place / work / publication / term / procedure / event | `04-knowledge/units/` |
| Layer 2b 断言与证据 | claim / source / citation / evidence | `04-knowledge/quality/` |

来源：[AGENTS.md:37-47](../AGENTS.md#L37-L47)、[taxonomy-registry.md:7-11](../01-domain/taxonomy-registry.md#L7-L11)。

`claim` 不是知识元类型；`Cluster` 只是发现候选，不是结构节点。见 [AGENTS.md:49-54](../AGENTS.md#L49-L54)、[taxonomy-registry.md:35-36](../01-domain/taxonomy-registry.md#L35-L36)。

### 2.2 八类知识元

| type | 目录 | 原文定义 | 通用个人库适配 |
|---|---|---|---|
| `person` | `persons/` | 自然人行动者 | 直接可用 |
| `institution` | `institutions/` | 组织实体（博物馆/图书馆/学校/报社/出版社） | 直接可用，可泛指组织 |
| `place` | `places/` | 地理坐标点 | 直接可用 |
| `work` | `works/` | 视觉/物质/设计对象 | **唯一明显绑定原领域的类型** |
| `publication` | `publications/` | 书目身份文本 | 直接可用 |
| `term` | `terms/` | 稳定术语/概念名称/设计原则 | 直接可用 |
| `procedure` | `procedures/` | 可操作知识/流程/工艺 | 直接可用 |
| `event` | `events/` | 单一历史发生项 | 直接可用 |

来源：[taxonomy-registry.md:15-24](../01-domain/taxonomy-registry.md#L15-L24)。

### 2.3 类型边界（现行规则）

| 边界 | 规则 | 来源 |
|---|---|---|
| KU vs 结构节点 | 能自然容纳多个 KU 的对象是结构节点，不是 KU | [AGENTS.md:49-51](../AGENTS.md#L49-L51) |
| claim vs KU | claim 回答“A 关于 B 说了什么”，不是 KU | [taxonomy.md:52-54](../.agents/skills/01-intake/ingest/references/taxonomy.md#L52-L54) |
| term vs procedure | term 描述“是什么”，procedure 描述“怎么做” | [taxonomy.md:31-34](../.agents/skills/01-intake/ingest/references/taxonomy.md#L31-L34) |
| work vs publication | work 是视觉/物质对象，publication 是书目文本 | [taxonomy-registry.md:20-21](../01-domain/taxonomy-registry.md#L20-L21) |
| institution vs place | institution 是组织，place 是地理坐标点 | [taxonomy.md:50](../.agents/skills/01-intake/ingest/references/taxonomy.md#L50) |
| event vs topic/theme | 单一发生项是 event；大型过程/运动/案例组归 topic/theme | [taxonomy.md:45](../.agents/skills/01-intake/ingest/references/taxonomy.md#L45) |

### 2.4 已废弃类型

`concept` → `term`；`technique` → `procedure` 或 `term`；`case` → `event` 或 topic；`idea` → `claim` 或 `term`。禁止恢复 `ideas/`、`propositions/`、`arguments/`、`concepts/`、`techniques/`、`cases/`。见 [taxonomy-registry.md:49-60](../01-domain/taxonomy-registry.md#L49-L60)、[AGENTS.md:53-54](../AGENTS.md#L53-L54)。

---

## 三、类型被写死在哪里（改类型的真实成本）

| 位置 | 内容 |
|---|---|
| [taxonomy-registry.md](../01-domain/taxonomy-registry.md) | 类型注册表与生命周期 |
| [taxonomy.md](../.agents/skills/01-intake/ingest/references/taxonomy.md) | 类型总览、命名规则、字段提示 |
| [knowledge-unit-field-contract.md](../.agents/skills/01-intake/ingest/references/knowledge-unit-field-contract.md) | 8 类字段契约 |
| [body-template.md](../.agents/skills/01-intake/ingest/references/body-template.md) | 8 类正文模板 |
| [audit_repo.py:35-63](../scripts/audit_repo.py#L35-L63) | `BASE_UNIT_TYPES`、`TYPE_DIR_MAP` |
| [audit_rule_drift.py:29-31](../scripts/audit_rule_drift.py#L29-L31) | `CURRENT_UNIT_TYPES` |
| [build_knowledge_graph_data.py:17-36](../scripts/build_knowledge_graph_data.py#L17-L36) | `TYPE_COLORS`、`TYPE_ZH` |
| [verify_collect_wikidata.py:451](../scripts/verify_collect_wikidata.py#L451) | `TYPE_MATCHER` |
| [verify_collect_wikipedia.py:39](../scripts/verify_collect_wikipedia.py#L39) | `TYPE_ALIASES` |
| [build_translation_index.py:14](../scripts/build_translation_index.py#L14) | 5 类翻译索引范围 |
| [build_enrich_inventory.py:17](../scripts/build_enrich_inventory.py#L17) | `UNIT_DIRS` |
| [test_current_taxonomy_routing.py:13-31](../tests/test_current_taxonomy_routing.py#L13-L31) | 8 类断言 |
| [09-display/.../data-schema.md](../.agents/skills/09-display/knowledge-graph/references/data-schema.md) | 图谱数据 schema |
| [06-growth/build-hierarchy/SKILL.md](../.agents/skills/06-growth/build-hierarchy/SKILL.md) | 层级构建 |

**含义**：增删或重命名一个类型，至少涉及“注册表 + 字段契约 + 正文模板 + 审计脚本 + 验证器 + 图谱配色 + 测试”。这不是 Step 1 里改一行定义就能完成的。

---

## 四、发现的问题（只列证据）

### 4.1 结构节点数量矛盾

- 权威注册表说 **4 类**：`domain / dimension / theme / topic`，Cluster 不是结构节点。[taxonomy-registry.md:26-36](../01-domain/taxonomy-registry.md#L26-L36)
- 参考文件 `taxonomy.md` 的“类型总览”却写成 **5 类**，把 `Cluster` 也列进结构节点。[taxonomy.md:139-146](../.agents/skills/01-intake/ingest/references/taxonomy.md#L139-L146)

### 4.2 Theme / Topic 层级矛盾

- 权威定义：Theme 是 Level 3，Topic 是 Level 4。[hierarchy-field.md:5-13](../.agents/skills/01-intake/ingest/references/hierarchy-field.md#L5-L13)、[AGENTS.md:52](../AGENTS.md#L52)
- 参考文件 `taxonomy.md` 却写成：Topic 对应 L3，Theme 是“跨材料涌现主题”。[taxonomy.md:143-144](../.agents/skills/01-intake/ingest/references/taxonomy.md#L143-L144)

### 4.3 Domain / Dimension 混写

- `taxonomy.md` 把 Domain 解释成“总问题域（A–E 五大维度）”。[taxonomy.md:141](../.agents/skills/01-intake/ingest/references/taxonomy.md#L141)
- 权威定义：Domain 是 Level 1；A–E 是 Level 2 维度，不是五个 Domain。[domain-registry.md:7-8](../01-domain/domain-registry.md#L7-L8)、[dimension-registry.md:15-21](../01-domain/dimension-registry.md#L15-L21)、[workflow-overrides.md:7-9](../01-domain/workflow-overrides.md#L7-L9)

### 4.4 Cluster 身份矛盾

- 规则反复强调 Cluster 不是结构节点、不得物化。[AGENTS.md:18](../AGENTS.md#L18)、[taxonomy-registry.md:35-36](../01-domain/taxonomy-registry.md#L35-L36)
- `taxonomy.md` 的类型总览仍把它列为 Structure Node 之一。[taxonomy.md:145](../.agents/skills/01-intake/ingest/references/taxonomy.md#L145)

### 4.5 类型候选队列文件缺失

- `01-domain/index.md` 声明 `04-knowledge/structure/taxonomy/type-candidates.md` 是“类型候选观察队列”。[index.md:27](../01-domain/index.md#L27)
- 但该目录实际只有 `.gitkeep`，文件不存在。

### 4.6 字段清单分叉（留给 Step 2）

- `taxonomy.md` 中 person / work / publication 的字段，与 `knowledge-unit-field-contract.md` 的类型专有字段不完全一致。例如 person 一边有 `domain`，另一边是 `occupation`、`contribution_scope` 等。[taxonomy.md:165-179](../.agents/skills/01-intake/ingest/references/taxonomy.md#L165-L179)、[knowledge-unit-field-contract.md:101-110](../.agents/skills/01-intake/ingest/references/knowledge-unit-field-contract.md#L101-L110)
- 这属于 Step 2 的字段调试范围，Step 1 只记录、不裁决。

---

## 五、对“通用个人知识库”的适配判断

1. **7 类基本领域中立**：person、institution、place、publication、term、procedure、event 的定义不依赖信息可视化史。
2. **`work` 是唯一明显绑定原领域的类型**：现行定义是“视觉/物质/设计对象”。个人知识库里常见的“项目成果、文档、产品、数据集”是否算 `work`，需要你决定。
3. **现在不新增类型**：系统自己的原则是“发现优先于预设”，新类型必须来自反复出现的结构性需求。[taxonomy-registry.md:7-10](../01-domain/taxonomy-registry.md#L7-L10)
4. **现在不合并 `work` 与 `publication`**：两者边界是“对象 vs 书目文本”，在没有实例前合并会丢掉区分度；Step 3 的真实实例可以检验这个边界是否值得保留。

---

## 六、本步建议（三选一）

### 方案 A（推荐）：8 类原样保留，先统一文档口径

- 类型名、目录、定义全部不动。
- 只修 `taxonomy.md` 的 4 处类型级矛盾，让“类型”只有一个说法。
- `work` 的边界留到 Step 3，用真实实例检验。
- 代价最小；不触碰脚本、测试和 UI。

### 方案 B：保留 8 类，泛化 `work` 的定义

- 类型名和目录不动，只把 `work` 的定义从“视觉/物质/设计对象”放宽为“可单独指认的产出物”。
- 影响：`taxonomy-registry.md`、`taxonomy.md`、字段契约的文字需要同步；脚本不受影响。
- 风险：在 Step 3 实例到来前，边界仍是纸面定义。

### 方案 C：合并 `work` 与 `publication`，变成 7 类

- 改动最大：注册表、字段契约、模板、审计脚本、验证器、图谱配色、测试全部要改。
- 在没有实例验证前，不建议。

---

## 七、待你决定

1. 类型方案：你选择先把现有类型逐条列出、逐条调试，不预设 A/B/C。下一步从 8 类清单开始。
2. ~~文档矛盾~~ 已处理：已按 `taxonomy-registry.md` / `hierarchy-field.md` 修正 `taxonomy.md` 的 4 处。
3. ~~候选队列~~ 已处理：已创建空队列，未登记候选。

---

## 八、Step 1 验收标准

- [ ] 类型清单唯一：8 类（或你确认后的数量）。
- [ ] 类型边界可判定：term/procedure、work/publication、institution/place、event/topic 各有明确规则。
- [ ] 跨文件矛盾有处理结论：修、记录或延后。
- [ ] 没有新增类型、没有编造实例。
- [ ] 如果改了类型，已列出受影响的脚本、测试和 UI 位置。

---

## 九、处理记录（2026-12-03）

- 已修 [taxonomy.md:139-147](../.agents/skills/01-intake/ingest/references/taxonomy.md#L139-L147) 的类型总览：
  - 结构节点 `5 类` → `4 类`，移除 Cluster；
  - `Theme` → Level 3，`Topic` → Level 4；
  - `Domain` 不再写成“A–E 五大维度”；
  - Cluster 明确为发现候选，不是 structure node。
- 已创建 [type-candidates.md](../04-knowledge/structure/taxonomy/type-candidates.md) 空队列，未登记候选。
- 未改类型名、目录、脚本、测试；类型是否调整待逐类调试。
