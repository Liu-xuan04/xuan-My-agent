# Step 2 收尾报告

- 日期：2026-12-05
- 状态：**已完成**
- 范围：12 类字段与正文骨架、接口闭合、继承残留清理
- 停止点：未开始 Step 3 工作流、未开始 Step 4 边界审查

---

## 一、“完成”的定义

本步“完成”指以下全部成立：

1. 12 类各有字段契约、正文条目组、sub_type 受控值、关系区口径与判定问题。
2. 所有类型接口闭合，活跃“待第 N 项对齐”标记为 0。
3. `sub_type` 受控值、定义、通用规则只在字段契约 §5.1–5.3；body-template/taxonomy 只引用。
4. `01-domain/` 不再保留继承的“信息可视化史与信息图表史”配置。
5. `05-outputs/` HTML 不再保留继承的品牌、书名与统计数字。
6. pytest 失败为 0；已知跳过按例外登记，不合成数据。
7. Step 3/4 未开始，未向用户索取真实文献。

---

## 二、12 类定稿清单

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

判定顺序与调试顺序分开：见 `docs/step-02-judgment-order.md`。接口闭合清单见 `docs/step-02-interface-closeout.md`。

---

## 三、共用层与规则真源

- 必填 7 项：`title`、`name_en`、`type`、`evidence_status`、`sources`、`created`、`updated`。
- 条件字段：`confidence`、`consensus`、`verification_level`、`last_verified`、`review_due`、`source_count`、`version`。
- 来源支持 `sentence_summary`、`original_quotes`、`evidence_ref.source_span`。
- 正文为 `## 内容` + `## 关系与证据` 两段式。
- `sub_type` 受控值、定义、通用划分规则只在 `knowledge-unit-field-contract.md` §5.1–5.3；body-template/taxonomy 只引用。

---

## 四、接口闭合

- 全部 10 个类型接口已闭合，place 的三个口（building / institution / polity）分别由第 10 / 7 / 11 项闭合。
- 活跃“待第 N 项对齐”标记：0。
- 清单见 `docs/step-02-interface-closeout.md`。

---

## 五、落盘清单

- 字段契约：`knowledge-unit-field-contract.md`（必填 7、条件字段、来源、值形式、sub_type 规则）。
- 正文模板：`body-template.md`（12 类条目组、判定、关系区、值形式）。
- 类型导航：`taxonomy.md`（类型边界、sub_type 指针）。
- 类型校验：`scripts/audit_repo.py`（12 类 `VALID_SUB_TYPES`、必填字段）。
- 逐类定稿：`docs/step-02-*.md`。
- 收尾与接口：`docs/step-02-closeout.md`、`docs/step-02-interface-closeout.md`、`docs/step-02-judgment-order.md`。
- 领域清理：`01-domain/index.md`、`domain-registry.md`、`dimension-registry.md`、`workflow-overrides.md`、`taxonomy-registry.md` 结构节点行。
- 输出清理：`05-outputs/knowledge-graph.html`、`knowledge-graph-2d.html`。

---

## 六、验证结果

- pytest：**245 passed, 5 skipped, 16 subtests passed**；失败 0。
- 5 项跳过按例外登记，见第七节。
- 活跃待对齐标记：0。
- `01-domain/` 无继承领域配置；`05-outputs/` HTML 无继承品牌、书名与统计数字。

---

## 七、遗留项处置

### A. 本阶段正常为空、非欠账

以下条目是“尚未开始”而非“未完成欠账”，第三步起按文献填充：

| 条目 | 结论 |
|---|---|
| #1 pytest 5 项跳过 | 阶段性已知挂账；第三步有真实文献后回归。 |
| #2 无 KU/claim/relation/source 实例 | 正常为空；第三步起按文献填充。 |
| #6 运行层为空 | 正常为空；第三步起按文献填充。 |
| #7 未开始 Step 3/4 | 按计划停止；第三步起按文献推进。 |

**pytest 5 项例外登记**：

| 测试 | 原因 |
|---|---|
| `test_build_relation_index.py::BuildRelationIndexTests::test_theme_code_resolves_through_materialized_theme_frontmatter` | 依赖原项目 B.2 主题及议题结构节点 |
| `test_build_relation_index.py::BuildRelationIndexTests::test_existing_structure_path_is_accepted` | 依赖原项目议题结构节点 |
| `test_build_relation_index.py::BuildRelationIndexTests::test_hierarchy_relations_use_structure_root_targets` | 依赖原项目主题/议题结构节点 |
| `test_plan_relation_candidates.py::PlanRelationCandidatesTests::test_theme_code_resolves_through_frontmatter` | 依赖原项目 C.6 主题及议题结构节点 |
| `test_plan_relation_candidates.py::PlanRelationCandidatesTests::test_existing_topic_path_is_resolved` | 依赖原项目议题结构节点 |

**处置**：标为“第二步阶段性已知挂账，第三步有真实文献后回归”。不合成数据、不补造节点。

### B. 已留痕、待第四步

| 条目 | 结论 |
|---|---|
| #3 待定对象 | 一般概念/多词主张/思想整体已登记在 `04-knowledge/structure/taxonomy/type-candidates.md`；暂不建卡，留到 Step 4。不新增类型。 |

### C. 第三步开工前必须清掉的继承残留（本轮已清）

| 条目 | 处置 |
|---|---|
| #4 `01-domain/` 继承的信息可视化史配置 | 已清：`index.md`、`domain-registry.md`、`dimension-registry.md`、`workflow-overrides.md` 改为“未设定”；`taxonomy-registry.md` 结构节点行改为“当前未设定”。没有改写成另一套预设，也没有做“通用个人知识库”适配。 |
| #5 `05-outputs/` HTML 继承内容 | 已清：两份 HTML 移除品牌、书名、作者、统计数字与三书区块，替换为中性空状态；没有填入新的示例数字。`knowledge-graph-2d-manifest.json` 缺失仅登记，不补造。 |

---

## 八、累积小修收口

| 事项 | 结论 |
|---|---|
| building “不可移动、可进入”与 bridge/tower/monument/fortification 不自洽 | 补说明：“可进入”只适用于 `enclosed_structure`；其余子类以“不可移动、可指认的建造物”判定，不要求可进入。**未改判定本身。** |
| §5.3 是否回溯对齐 procedure/term/place 三套旧枚举 | 已在 §5.3 记录对齐结论：三者各自单轴，不强行同名；`procedure` 的 `manufacturing` 定义为操作种类，`term` 已无 `concept`，`place` 为空间对象轴。现有值保留，不需要回溯改名。 |
| term 的 concept | 已从 term sub_type 撤掉；一般概念归待定对象，不新增类型。 |
| event 的 `experiment` 边界 | 已注明：只收一次具体实验/试验；可重复的实验方法/流程归 `procedure`。 |
| “规程”别称 | 中文类型名统一为“规程”；“程序/流程/工艺”是描述词，不是类型别名。 |
| event “受影响对象”范围 | 已改为具体关系：涉及的作品（work）、出版物（publication）、规程（procedure）；先行/并置/后续事件（event）；结果涉及的人物（person）、机构（institution）、地点（place）。 |
| 关系谓词跨类型同义 | 已复核：building 的“所属政体/所属文明”改为“政体归属关系/文明归属关系”，与 polity/civilization/family 的用法对齐；“所属机构”与“制度机构”语义不同（所有权 vs 构成），不作同义合并；“内部作品”与“物质文化/作品”语义不同，不合并。 |
| building 关系区万能兜底 | 已改为具体关系名：设计者/建造者/委托者/赞助者、所有者/管理者/使用者、所在地、内部作品、建造/落成/损毁事件、所属机构、政体归属关系、文明归属关系。 |
| place 的 `city` 层级 | 已注明：`city` 作为聚落/空间归 `place`；城市国家/城邦作为政治主体归 `polity` 的 `city_state`。 |

---

## 九、停止点

- Step 3 工作流：未开始。
- Step 4 边界审查与知识发现：未开始。
- 本轮未向用户索取真实文献，未合成数据，未新增类型。
