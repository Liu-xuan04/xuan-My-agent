# Step 1 收尾报告

- 日期：2026-12-03
- 状态：**已完成（类型骨架）**；未进入 Step 2
- 范围：只做知识元类型的集合、定义与边界；字段、工作流、边界审查未展开

---

## 一、最终类型：13 类

| # | 类型 | 目录 | 一句话边界 |
|---|---|---|---|
| 1 | `person` | `persons/` | 具体的人 |
| 2 | `family` | `families/` | 有据家族/支系；同姓或受雇不证明成员 |
| 3 | `institution` | `institutions/` | 组织实体（政府机构、政党、公司、学校、博物馆） |
| 4 | `place` | `places/` | 自然地理与空间位置 |
| 5 | `building` | `buildings/` | 人工建造的建筑物/构筑物 |
| 6 | `polity` | `polities/` | 政治实体（国家、帝国、王国、王朝、城邦） |
| 7 | `civilization` | `civilizations/` | 文明/文化共同体 |
| 8 | `work` | `works/` | 作品/实物对象 |
| 9 | `publication` | `publications/` | 已出版、有书目身份的文本 |
| 10 | `archive` | `archives/` | 未出版档案、手稿、通信、档案系列/馆藏 |
| 11 | `term` | `terms/` | 概念、术语、理论 |
| 12 | `procedure` | `procedures/` | 方法、流程、操作、习惯 |
| 13 | `event` | `events/` | 特定时间/地点发生的事 |

结构节点仍为 4 类：`domain / dimension / theme / topic`。`claim` 属于断言与证据层，不是 KU；`cluster` 是发现候选，不是结构节点。

---

## 二、关键边界

- **place**：只收自然地理与空间位置；国家/政权/文明 → polity/civilization，建筑 → building。
- **institution**：组织；政府机构、政党、公司、学校、博物馆归此类；国家/王朝 → polity；家族 → family。
- **publication vs archive**：已出版、有书目身份 → publication；未出版档案、手稿、通信、档案系列/馆藏 → archive。读到刊录/转引不等于读到原件。
- **family**：亲缘/联姻群体；成员通过 relation 指向 person；个人财产与家族财产分开；联姻不合并两个家族。
- **claim / structure node**：不是 KU，不写入 units 目录。

---

## 三、本步决策

1. 保留原有 8 类，新增 5 类：`building`、`polity`、`civilization`、`family`、`archive`。
2. `place` 收窄为自然地理与空间位置。
3. `archive` 只收未出版/档案性文献；`publication` 保留，二者按主要身份分开。
4. `work` / `publication` 的边界、项目/工具/笔记/任务的落点，留到 Step 3 用真实实例再定。
5. 未创建任何知识元实例；字段是 Step 1 占位，Step 2 定稿。

---

## 四、落盘清单

### 类型与契约

- `01-domain/taxonomy-registry.md`
- `.agents/skills/01-intake/ingest/references/taxonomy.md`
- `.agents/skills/01-intake/ingest/references/knowledge-unit-field-contract.md`
- `.agents/skills/01-intake/ingest/references/body-template.md`
- `AGENTS.md`
- `.agents/skills/03-verification/verify/references/type-verification.md`
- `.agents/skills/06-growth/build-hierarchy/SKILL.md`
- `.agents/skills/09-display/knowledge-graph/SKILL.md`
- `.agents/skills/09-display/knowledge-graph/references/data-schema.md`
- `01-domain/workflow-overrides.md`
- `.agents/skills/01-intake/ingest/references/distillation-system-contract.md`
- `.agents/guards/apply-gates.md`

### 目录

13 个 KU 目录，新增：`families/`、`archives/`、`buildings/`、`polities/`、`civilizations/`。

### 脚本

类型清单、审计、验证器、翻译索引、enrich、关系索引、层级召回、主题写回、内容质量、图谱生成均已同步。关键入口：

- `scripts/audit_repo.py`
- `scripts/audit_rule_drift.py`
- `scripts/audit_unverified_queue.py`
- `scripts/build_knowledge_graph_data.py`
- `scripts/verify_collect_wikidata.py`
- `scripts/verify_collect_wikipedia.py`
- `scripts/build_relation_index.py`
- `scripts/build_translation_index.py`
- `scripts/build_enrich_inventory.py`
- `scripts/build_isolated_unit_ledger.py`
- `scripts/hierarchy_stress_test.py`
- `scripts/apply_topic_memberships.py`
- `scripts/plan_relation_candidates.py`
- `scripts/plan_verification_batch.py`
- `scripts/audit_content_quality.py`
- `scripts/audit_relation_consistency.py`

### 测试与输出

- `tests/test_current_taxonomy_routing.py`
- `tests/test_build_isolated_unit_ledger.py`
- `tests/test_build_enrich_inventory.py`
- `05-outputs/knowledge-graph-data.json`、`.js`
- `05-outputs/knowledge-graph-2d-data.json`、`.js`
- `05-outputs/knowledge-graph.html`、`knowledge-graph-2d.html`

### 记录

- `docs/step-01-ku-types.md`（初始分析）
- `docs/step-01-types-overview.md`（整体方案与决策）
- `docs/step-01-type-gaps.md`（PNP/INFO 对照）
- `docs/types/README.md`（逐类进度）
- `06-runtime/governance/system-upgrade-log.md`

---

## 五、验证结果（静态）

已验证：

- 13 个 KU 目录存在。
- `CURRENT_UNIT_TYPES` = 13，`CURRENT_UNIT_DIRECTORIES` = 13。
- `TYPE_MATCHER` = 13，`TYPE_ALIASES` = 13。
- `TYPE_COLORS` = 13，`TYPE_ZH` = 13（脚本与两份 HTML 均一致）。
- `BASE_UNIT_TYPES` = 13。
- 图谱 `by_type` = 13。
- `DIRECT_TYPES` 11 + `LLM_FIRST_TYPES` 2 = 13。
- 活跃文件中没有残留的 8/10/11/12 类计数。

**未验证**：

- 当前机器没有可用的 Python 解释器，`pytest` 没有实际运行。
- 需要在可用环境复跑：
  - `python -m pytest -q`
  - `python scripts/audit_repo.py --summary`
  - `python scripts/audit_rule_drift.py`
  - `python portable/run_tests.py`（如适用）

---

## 六、已知遗留

1. `05-outputs/` 两份 HTML 仍保留原项目的品牌、书名和统计数字，不是 My-Agent 的事实；输出阶段替换。
2. `05-outputs/knowledge-graph-2d-manifest.json` 原本就缺失，未在本步补造。
3. 知识库仍为空：没有 sources、units、claims、relations；`01-domain/index.md` 已写明“13 类已配置；尚无知识元实例”。
4. `archive` 的字段与 `publication` 的边界目前是定义级，Step 2 用字段契约落实，Step 3 用实例检验。

---

## 七、下一步

Step 1 到此收尾。进入 **Step 2：知识元内容与字段** 时，建议从以下顺序开始：

1. 先定 13 类共用的最小字段与来源结构；
2. 再逐类定类型专有字段；
3. 重点先处理 `publication` / `archive`、`family` / `person` / `institution` 的字段边界；
4. 最后再回到 `work` / `publication` 与项目/工具/笔记/任务的落点。
