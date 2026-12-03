# person（人物）— 类型调试单

> Step 1 / 第 1 类 · 状态：类型保留，字段待 Step 2
> 本单只调“类型与边界”；字段细节留到 Step 2。不造实例。

---

## 一、现行定义

| 项 | 内容 |
|---|---|
| `type` | `person` |
| 目录 | `04-knowledge/units/persons/` |
| 定义 | 自然人行动者；可被指认为个人的行动者 |
| 来源 | [taxonomy-registry.md:17](../../01-domain/taxonomy-registry.md#L17)、[taxonomy.md:130](../../.agents/skills/01-intake/ingest/references/taxonomy.md#L130) |

它是“一个具体的人”，不是组织、地点、概念、事件或断言。

---

## 二、边界：什么不是 person

| 相邻对象 | 应归 | 判断规则 | 来源 |
|---|---|---|---|
| 组织、机构、团体 | `institution` | 有组织结构/制度目标的实体 | [taxonomy.md:50](../../.agents/skills/01-intake/ingest/references/taxonomy.md#L50) |
| 地理坐标点 | `place` | 地点不是人 | [taxonomy-registry.md:19](../../01-domain/taxonomy-registry.md#L19) |
| 概念、术语、理论名 | `term` | 对象是概念而非个人 | [taxonomy.md:31-34](../../.agents/skills/01-intake/ingest/references/taxonomy.md#L31-L34) |
| 单一历史发生项 | `event` | 对象是“发生了什么”而非“谁” | [taxonomy.md:45](../../.agents/skills/01-intake/ingest/references/taxonomy.md#L45) |
| 作品、实物对象 | `work` | 对象是被创作/观看/分析的物 | [taxonomy-registry.md:20](../../01-domain/taxonomy-registry.md#L20) |
| 书籍、论文、报告 | `publication` | 对象是书目文本 | [taxonomy-registry.md:21](../../01-domain/taxonomy-registry.md#L21) |
| 某人说过的话、主张 | `claim` | 断言属于证据层，不是人 | [taxonomy.md:52-54](../../.agents/skills/01-intake/ingest/references/taxonomy.md#L52-L54) |
| 可容纳多个 KU 的主题/议题 | 结构节点 | 不是 KU | [AGENTS.md:49-51](../../AGENTS.md#L49-L51) |

**当前未定义的边界**（需要你定）：

1. **虚构人物**：现行定义是“自然人”，没有说明虚构角色算不算。
2. **非正式群体**：双人组合、临时团队、家族等，既不是典型“机构”，也不是“自然人”；现行类型里没有明确落点。
3. **匿名/身份不明的人**：没有可靠姓名时，是否允许建 `person`。

---

## 三、现行 sub_type

```text
designer | scholar | artist | engineer | architect | philosopher | explorer | other
```

来源：[taxonomy.md:167](../../.agents/skills/01-intake/ingest/references/taxonomy.md#L167)。

判断：

- 这组值明显偏“设计史/学术史”。
- **脚本没有硬编码这组值**（已检索 `scripts/`、`tests/`、`.agents/`）；改 `sub_type` 目前只动文档，不动代码。
- `other` 是兜底；如果不扩，通用个人库会大量落 `other`。
- 按系统自己的“发现优先于预设”原则，新增子类型应等 Step 3 的真实实例，而不是现在猜。

---

## 四、身份与命名（Step 2 细调，这里只登记）

### 4.1 机械必需字段（全类型通用）

`title`、`name_en`、`type`、`sources`、`created`、`updated`、`confidence`、`consensus`、`source_count`、`last_verified`、`review_due`、`version`。

来源：[knowledge-unit-field-contract.md:7-23](../../.agents/skills/01-intake/ingest/references/knowledge-unit-field-contract.md#L7-L23)、[audit_repo.py:67-82](../../scripts/audit_repo.py#L67-L82)。

### 4.2 person 专有字段

- 字段契约：`birth_death`、`nationality`、`occupation`、`contribution_scope`、`representative_works`、`associated_institutions`。[knowledge-unit-field-contract.md:103](../../.agents/skills/01-intake/ingest/references/knowledge-unit-field-contract.md#L103)
- 正文模板：`name_original`、`language_original`、`name_zh`、`birth_death`、`occupation`、`nationality`、`contribution_scope`、`representative_works`、`authority_sources`。[body-template.md:57-71](../../.agents/skills/01-intake/ingest/references/body-template.md#L57-L71)
- 身份/翻译字段：`name_original`、`language_original`、`script_original`、`name_latinized`、`name_ascii`、`name_zh`、`aliases`、`authority_sources`、`translation_status`、`translation_note`。[knowledge-unit-field-contract.md:37-46](../../.agents/skills/01-intake/ingest/references/knowledge-unit-field-contract.md#L37-L46)

**已知分叉**：`taxonomy.md` 的 person 字段还有 `domain`、`major_contributions`、`key_works`、`key_publications`、`influences`、`influenced_by`，与字段契约不完全一致。[taxonomy.md:165-179](../../.agents/skills/01-intake/ingest/references/taxonomy.md#L165-L179)
→ 这属于 Step 2，本步只记录。

### 4.3 命名规则

- 文件名：`<firstname-lastname>.md`，英文姓名转写，小写、短横线。
- 禁止中文文件名、禁止拼音、禁止空格和特殊字符。
- `name_en` 必须来自来源或可审查的权威来源，不能只从 slug 推断。
- 中文名放在 `title` 里，格式是“中文名（English Name）”。

来源：[taxonomy.md:14-16](../../.agents/skills/01-intake/ingest/references/taxonomy.md#L14-L16)、[taxonomy.md:62-81](../../.agents/skills/01-intake/ingest/references/taxonomy.md#L62-L81)、[knowledge-unit-field-contract.md:92-94](../../.agents/skills/01-intake/ingest/references/knowledge-unit-field-contract.md#L92-L94)。

**对中文个人库的摩擦**：规则要求英文转写且禁止拼音。中文人名如果只能用拼音 slug，会直接撞上这条禁令；如果坚持英文转写，又可能不是本人常用名。这一点需要你定。

---

## 五、验证与充实中的领域偏向

| 机制 | 行为 | 对通用个人库的影响 |
|---|---|---|
| Wikidata 验证 | 要求 `instance_of = Q5`（人类），职业命中一组“创作类”QID，并检查生卒年 | 只适合创作者/学者；科学家、企业家、联系人等非创作职业会低分。它只是验证信号，不是类型定义。[verify_collect_wikidata.py:278-315](../../scripts/verify_collect_wikidata.py#L278-L315) |
| LCNAF 收集 | 检查 occupation / activity_field | 偏图书馆规范档，适合公众人物，不适合私人联系人。[verify_collect_lcnaf.py:108-180](../../scripts/verify_collect_lcnaf.py#L108-L180) |
| 翻译索引 | persons 要求 `name_original`、`language_original`、`name_zh`、`translation_status` | 中文为主的知识库里，“原文名/中文名”的方向可能需要反过来。[build_translation_index.py:14](../../scripts/build_translation_index.py#L14) |
| enrich 优先级 | `person` 与 `publication`、`term` 一起获得 +1 优先级 | 中性，可保留。[build_enrich_inventory.py:44](../../scripts/build_enrich_inventory.py#L44) |
| 层级角色 | `key_person`（关键人物） | 通用，可保留。[hierarchy-field.md:71](../../.agents/skills/01-intake/ingest/references/hierarchy-field.md#L71) |
| 关系类型 | `associated_person`、`authored_by`、`created_by`、`influenced_by`、`member_of` 等 | 通用，可保留。[relation-types.yml:4-70](../../.agents/skills/01-intake/ingest/references/relation-types.yml#L4-L70) |

---

## 六、改 person 的代价

| 改动 | 代价 | 位置 |
|---|---|---|
| 改类型名/删类型 | 高 | `BASE_UNIT_TYPES`、`TYPE_DIR_MAP`、`CURRENT_UNIT_TYPES`、验证器、翻译索引、enrich、图谱配色、测试、schema |
| 改 `sub_type` 枚举 | 低（仅文档） | `taxonomy.md` 等 |
| 改 person 专有字段 | 中（文档 + 审计，不是机械必需） | 字段契约、正文模板、审计 |
| 改命名规则 | 中（文档 + 可能的审计） | `taxonomy.md`、`naming-conventions.md` |

类型名 `person` 被写死在：[audit_repo.py:35-63](../../scripts/audit_repo.py#L35-L63)、[audit_rule_drift.py:30](../../scripts/audit_rule_drift.py#L30)、[verify_collect_wikidata.py:452](../../scripts/verify_collect_wikidata.py#L452)、[verify_collect_wikipedia.py:40](../../scripts/verify_collect_wikipedia.py#L40)、[build_knowledge_graph_data.py:17-36](../../scripts/build_knowledge_graph_data.py#L17-L36)、[test_current_taxonomy_routing.py:13-17](../../tests/test_current_taxonomy_routing.py#L13-L17)、[data-schema.md:11](../../.agents/skills/09-display/knowledge-graph/references/data-schema.md#L11)。

---

## 七、适配“通用个人知识库”的判断

1. **类型名与目录建议保留**：`person` 足够通用，改名/删除的连锁改动大，收益低。
2. **范围需要你定**：真实自然人、虚构人物、非正式群体、匿名人物，四种情况现在没有完整答案。
3. **sub_type 不建议现在扩**：没有真实实例，扩出来的词表大概率是猜的；可先保留 `other` 兜底，Step 3 再按实际出现值收编。
4. **命名规则与中文优先有冲突**：这是 person 类最实际的摩擦点，建议在 Step 2 一起解决，但 Step 1 先决定“是否允许中文/拼音 slug”。

---

## 八、待你拍板

1. **收词范围**：只收真实自然人？还是也收虚构人物、非正式群体、匿名人物？
2. **sub_type**：保持现有 8 个？现在扩成通用词表？还是先开放、Step 3 再定？
3. **命名**：继续强制英文转写 slug？允许中文名/拼音 slug？还是改用稳定 ID？
4. **`name_en`**：是否始终必填？中文名能否作为唯一主名？

我的建议（供参考，不代替你决定）：

- 范围：先只收真实自然人；虚构人物和非正式群体留到 Step 4 边界审查，不现在加类型。
- sub_type：保留 8 个 + `other`，Step 3 再按实例收编。
- 命名：文件名继续用 slug，但允许中文/拼音 slug；`title` 里保留中文主名。
- `name_en`：有可靠英文名时必填；没有时允许用转写并写 `translation_note`。
