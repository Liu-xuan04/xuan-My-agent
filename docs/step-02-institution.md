# Step 2 — institution 字段定稿

- 状态：已定稿（只定结构；无实例、无示例值）
- 约束：沿用已定稿的共用层与 sub_type 通用规则；人物/机构关联只在关系区。
- 格式：与 person、work、publication、archive、procedure、term、place 七份定稿一致。

---

## 一、判定问题与四向边界

判定写在 institution 侧：

> **该对象是否作为“有组织职能的集体”被谈论？**

- **是** → `institution`。
- 作为靠亲缘维系的集体被谈论 → `family`。family 侧已定稿；完整一问见 `step-02-family.md`。
- 作为有管辖范围的政治主体被谈论 → `polity`。polity 侧已定稿；完整一问见 `step-02-polity.md`。
- 作为长时段的文明整体被谈论 → `civilization`。civilization 侧已定稿；完整一问见 `step-02-civilization.md`。
- 与 place 已定稿的边界：集体本身归 `institution`，它所在的位置/空间归 `place`；具体地点只在关系区引用。

以上三向只写在 institution 侧；不替 family / polity / civilization 定字段，也不单方面把边界定死。

---

## 二、frontmatter

institution 只使用公共字段与 `sub_type`：

```yaml
title: <中文名（English Name）>
name_en: <English Name>
type: institution
evidence_status: <受控值>
sources: [<source-record>]
created: <YYYY-MM-DD>
updated: <YYYY-MM-DD>
sub_type: <受控值>
```

不新增 `official_name`、`functions`、`active_period` 等 frontmatter 字段。

---

## 三、sub_type 受控清单

```text
cultural_institution | educational_institution | research_institution | publishing_institution | government_agency | religious_institution | business_enterprise | association | other
```

| 值 | 界定 |
|---|---|
| `cultural_institution` | 文化/收藏/展陈类机构 |
| `educational_institution` | 教育机构 |
| `research_institution` | 研究机构 |
| `publishing_institution` | 出版/报刊机构 |
| `government_agency` | 政府/行政机构 |
| `religious_institution` | 宗教机构 |
| `business_enterprise` | 企业/商业组织 |
| `association` | 社团/协会/非营利组织 |
| `other` | 无法归入以上类别的有据组织 |

未列出的值非法；不借用其他类型名（包括 `archive`）；不以具体机构名作为 sub_type。

---

## 四、正文条目组

R=必填，C=条件，O=可选。

### 4.1 `### 名称`（R）

| 字段 | 口径 |
|---|---|
| `official_name` | C；正式名称及语言 |
| `name_zh` | R；中文名，与 `title` 一致 |
| `name_en` | R；英文名，与 `title` 中的英文名指向同一对象 |
| `name_original` | C；原语名及语言 |
| `aliases` | O；有据别名，逐条附证据 |
| `historical_names` | O；历史名称，逐条写名称、适用时间、范围、语言、证据 |

### 4.2 `### 基本信息`（R）

| 字段 | 口径 |
|---|---|
| `institution_type` | C；组织性质；不与 `sub_type` 重复时使用 |
| `active_period` | C；存续/开放/活动时期；说明日期含义 |
| `founded` | C；成立年或已知开放年；不得与 `active_period` 冲突 |
| `ended` | C；终止/关闭年；无证据不补造 |
| `functions` | C；实际职能与服务 |
| `jurisdiction` | C；有据管辖范围/职能边界；具体 polity 引用只在关系区 |
| `access_conditions` | C；访问/使用条件及核对日期；无资料不补造 |

### 4.3 `### 组织与职能`（C）

- 组织变更：时间；变更类型（成立/合并/拆分/调整等）；内容；证据。
- 负责人/成员角色：只写一般角色定义（角色名称、职责、任期/时期、证据）；具体人物/机构只在关系区。
- 具体上级/隶属/下属/前身/继承机构引用只在关系区。

### 4.4 `### 活动与变更`（C）

- 逐条：时间；活动/变更类型；内容；证据。
- 具体人物/机构/地点/作品/出版物引用只在关系区。

### 4.5 `### 评价与研究`（O）

- 评价：评价者、时间、所评方面、内容、出处。
- 研究文献：题名/作者/年份/相关性/已读状态/证据。

---

## 五、关系区派生（不手填）

- 关联人物/机构
- 上级/隶属/下属/前身/继承机构
- 所在地/活动地点
- 收藏
- 出版物
- 相关事件/作品

---

## 六、值形式

- 名称：`中文（英文）`；原语名另列。
- 日期：ISO `YYYY-MM-DD`，或 `约<年份>`、`<年份>?`、`<年代>`；只有年份不得补成 1 月 1 日。
- 证据：`[S1，L338]`。
- 未知：`未核` / `未载` / `不适用`；不写 `待补` / `None`。
- 多值：逐条，不合并。

---

## 七、改动清单

| 文件 | 改动 |
|---|---|
| `body-template.md` | 重写 `### institution`：institution 侧判定、family/polity/civilization 三向待对齐、与 place 边界、名称/基本信息/组织与职能/活动与变更/评价研究条目组、关系区派生、值形式 |
| `knowledge-unit-field-contract.md` | 5.1 institution sub_type 标为已定；5.2 institution 定义 |
| `taxonomy.md` | institution 段改为 institution 侧判定 + 三向待对齐 + place 边界 + sub_type 指针 + 关系区规则；移除旧 YAML 字段块 |
| `scripts/audit_repo.py` | 新增 `VALID_SUB_TYPES["institution"]` |
| `docs/step-02-institution.md` | 新建 institution 字段定稿说明 |

未改动：任何知识元实例、示例卡、frontmatter 类型字段、共用层、family/polity/civilization 字段。

---

## 八、未完成

- `pytest` 已跑：245 passed, 5 skipped（缺原项目结构节点）。
- family 侧已定稿；polity 侧已定稿；civilization 侧已定稿。
- 其余 5 类的 sub_type 与条目组口径仍待逐类定稿。
