# Step 2 — person 字段定稿

- 状态：已定稿（只定结构；无实例、无示例值）
- 约束：frontmatter 不加类型字段；类型专有信息只进正文条目组；关系型字段只在关系区。

---

## 一、frontmatter

person 只使用公共字段与 `sub_type`：

```yaml
title: <中文名（English Name）>
name_en: <English Name>
type: person
evidence_status: <受控值>
sources: [<source-record>]
created: <YYYY-MM-DD>
updated: <YYYY-MM-DD>
sub_type: <受控值>
```

不新增 `birth_date`、`death_date`、`nationality`、`occupation` 等 frontmatter 字段。

---

## 二、sub_type 受控清单

```text
designer | scholar | artist | engineer | architect | philosopher | explorer | other
```

- 未列出的值非法。
- `other` 只用于无法归入前七类的有据身份，不是自由文本。

---

## 三、正文条目组

R=必填，C=条件，O=可选。

### 3.1 `### 名称`（R）

| 字段 | 口径 |
|---|---|
| `name_zh` | R；中文名，与 `title` 一致 |
| `name_en` | R；英文名，与 `title` 中的英文名指向同一对象 |
| `name_original` | C；原语姓名及语言 |
| `aliases` | O；有据异名，逐条附证据 |
| `titles` | O；称号/头衔，逐条写名称、性质、适用时间、证据；授予者只在关系区 |

### 3.2 `### 基本信息`（R）

| 字段 | 口径 |
|---|---|
| `gender` | C；有来源才写，不推定 |
| `birth_death` | O；生卒概要，不得替代 `birth_date` / `death_date` |
| `birth_date` | C；ISO 日期或明确精度 |
| `death_date` | C；ISO 日期或明确精度 |
| `birthplace` | C |
| `deathplace` | C |
| `nationality` | C；国籍、政治归属、文化背景分开 |
| `cultural_affiliation` | C |
| `occupation` | C；逐条写身份/职业、时期、证据 |
| `period` | C；历史时期，不得替代精确日期 |

### 3.3 `### 职业与生平履历`（C）

逐条记录：时间/起止；活动类型；内容；地点；证据。

机构、师承、亲缘、作品关系不在本组手填；只在 `## 关系与证据` 的关系记录中出现。

### 3.4 `### 评价与研究`（O）

- 评价：评价者、时间、所评方面、内容、出处。
- 研究文献：题名/作者/年份/相关性/已读状态/证据。

---

## 四、关系区派生（不手填）

以下字段不在内容条目组出现，只在 `## 关系与证据` 的关系记录中填写：

- 亲缘
- 家族归属
- 教育与师承
- 任职机构（`associated_institutions`）
- 代表作品（`representative_works`）
- 著作
- 影响 / 受影响
- 称号授予者

---

## 五、值形式

- 人名：`中文（英文）`；原文名另列。
- 日期：ISO `YYYY-MM-DD`，或 `约<年份>`、`<年份>?`、`<年代>`；只有年份不得补成 1 月 1 日。
- 证据：`[S1，L338]`。
- 未知：`未核` / `未载` / `不适用`；不写 `待补` / `None`。
- 多值：逐条，不合并。

---

## 六、改动清单

| 文件 | 改动 |
|---|---|
| `body-template.md` | 重写 `### person` 段：sub_type 受控值；名称/基本信息/职业履历/评价研究条目组；关系区派生清单；值形式 |
| `knowledge-unit-field-contract.md` | 第五节改为“类型专有内容与 sub_type”；person sub_type 受控值；新增值形式与证据格式 |
| `taxonomy.md` | person 段改为 sub_type 受控值 + body-template 指针；移除 person 类型 YAML 字段块；移除具体人名示例 |
| `scripts/audit_repo.py` | 新增 `VALID_SUB_TYPES["person"]` 与 `invalid_sub_type` 检查 |

未改动：任何知识元实例、示例卡、frontmatter 类型字段。

---

## 七、未完成

- `pytest` 未运行：当前环境没有可用 Python。
- 其余 12 类的 sub_type 与条目组口径仍待逐类定稿。
