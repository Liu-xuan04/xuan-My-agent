# Step 2 收尾报告

- 日期：2026-12-05
- 状态：**已完成（12 类字段全部定稿）**
- 停止点：未开始 Step 3 工作流、未开始 Step 4 边界审查

---

## 一、12 类定稿

| # | 类型 | 状态 | 定稿文档 |
|---|---|---|---|
| 1 | person | 已定稿 | `docs/step-02-person.md` |
| 2 | work | 已定稿 | `docs/step-02-work.md` |
| 3a | publication | 已定稿 | `docs/step-02-publication-archive.md` |
| 3b | archive | 已定稿 | `docs/step-02-publication-archive.md` |
| 4 | procedure | 已定稿 | `docs/step-02-procedure.md` |
| 5 | term | 已定稿 | `docs/step-02-term.md` |
| 6 | place | 已定稿 | `docs/step-02-place.md` |
| 7 | institution | 已定稿 | `docs/step-02-institution.md` |
| 8 | event | 已定稿 | `docs/step-02-event.md` |
| 9 | family | 已定稿 | `docs/step-02-family.md` |
| 10 | building | 已定稿 | `docs/step-02-building.md` |
| 11 | polity | 已定稿 | `docs/step-02-polity.md` |
| 12 | civilization | 已定稿 | `docs/step-02-civilization.md` |

---

## 二、共用层

- 必填 7 项：`title`、`name_en`、`type`、`evidence_status`、`sources`、`created`、`updated`。
- `confidence`、`consensus`、`verification_level`、`last_verified`、`review_due`、`source_count`、`version` 为条件字段。
- `sources` 支持 `sentence_summary`、`original_quotes`、`evidence_ref.source_span`。
- 正文采用 PNP 两段式：`## 内容` + `## 关系与证据`，后接验证状态与参考文献。
- `sub_type` 受控值、定义、通用规则只在字段契约 §5.1–5.3；body-template/taxonomy 只引用。

---

## 三、接口闭合

全部待对齐口已闭合，活跃标记为 0。清单见 `docs/step-02-interface-closeout.md`。

---

## 四、遗留项

### 1. pytest 的 5 项跳过（非失败）

| 测试 | 原因 |
|---|---|
| `test_build_relation_index.py::BuildRelationIndexTests::test_theme_code_resolves_through_materialized_theme_frontmatter` | 缺原项目主题 B.2 的 materialized 文件 |
| `test_build_relation_index.py::BuildRelationIndexTests::test_existing_structure_path_is_accepted` | 缺原项目议题文件 |
| `test_build_relation_index.py::BuildRelationIndexTests::test_hierarchy_relations_use_structure_root_targets` | 缺 materialized 主题/议题 |
| `test_plan_relation_candidates.py::PlanRelationCandidatesTests::test_theme_code_resolves_through_frontmatter` | 缺原项目主题 C.6 |
| `test_plan_relation_candidates.py::PlanRelationCandidatesTests::test_existing_topic_path_is_resolved` | 缺原项目议题文件 |

本阶段不补原项目结构节点，也不合成数据；这些跳过是显式的，不是静默忽略。

### 2. 没有真实知识内容

- 12 类只有字段规则与正文骨架，没有 KU、claim、relation、source 实例。
- 真实文献与实例留到 Step 3 的工作流调试。

### 3. 待定对象

- “一般概念 / 多词主张 / 思想整体”仍登记在 `04-knowledge/structure/taxonomy/type-candidates.md`，暂不建卡，留到 Step 4。
- 没有新增类型。

### 4. 领域配置仍是原项目口径

- `01-domain/` 仍保留“信息可视化史与信息图表史”的 domain/dimension/hierarchy 配置。
- 通用个人知识库的领域适配未在本步展开，需在 Step 3 或后续按真实文献调整。

### 5. 输出层仍是继承模板

- `05-outputs/` 的 HTML 仍保留原项目品牌、书名与统计数字，不是 My-Agent 的事实。
- `05-outputs/knowledge-graph-2d-manifest.json` 原本就缺失，未在本步补造。

### 6. 运行层为空

- `02-sources/`、`04-knowledge/units/`、`06-runtime/state/` 尚无真实摄入、知识元或健康状态。

---

## 五、停止点

- Step 3 工作流：未开始。
- Step 4 边界审查与知识发现：未开始。
- 本轮没有向用户索取真实文献，也没有做知识发现。
