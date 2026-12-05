# Step 2 — polity 字段定稿

- 状态：已定稿（只定结构；无实例、无示例值）
- 约束：沿用已定稿的共用层与 §5.3 sub_type 通用规则；人物/机构关联只在关系区。
- 格式：与 person、work、publication、archive、procedure、term、place、institution、event、family、building 十一份定稿一致。

---

## 一、判定：两处接口同时闭合

### 1.1 place / polity 完整一问

**该对象是作为一处位置/空间被谈论，还是作为有管辖范围的政治主体被谈论？**

- 作为一处位置/空间被谈论 → `place`。
- 作为有管辖范围的政治主体被谈论 → `polity`。

### 1.2 institution / polity 完整一问

**该对象是有组织职能的集体，还是有管辖范围的政治主体？**

- 有组织职能的集体 → `institution`。
- 有管辖范围的政治主体 → `polity`。

**接口闭合**：place 与 institution 留下的 polity 接口均在本项闭合；不再保留 polity 待对齐标记。

---

## 二、与已定稿类型的边界

- **与 place**：领土/疆域是位置范围，不是政体本身；具体领土/地点只在关系区引用。
- **与 institution**：政府机关是有组织职能的集体，政体是有管辖范围的主体。
- **与 family**：王朝/王室是亲缘集体，政权不是；统治家族关系只在关系区。
- **与 person**：君主是单个自然人，政权不是。
- **与 event**：政权的建立/覆灭是一次性发生；政权本身不是 `event`。
- **与 civilization**：同属集体族；**civilization 侧待第 12 项对齐**；本节不替它定字段。

---

## 三、frontmatter

polity 只使用公共字段与 `sub_type`：

```yaml
title: <中文名（English Name）>
name_en: <English Name>
type: polity
evidence_status: <受控值>
sources: [<source-record>]
created: <YYYY-MM-DD>
updated: <YYYY-MM-DD>
sub_type: <受控值>
```

不新增 `polity_type`、`active_period`、`capital_note` 等 frontmatter 字段。

---

## 四、sub_type 受控清单

```text
state | empire | kingdom | city_state | republic | federation | confederation | other
```

| 值 | 界定 |
|---|---|
| `state` | 一般国家形态 |
| `empire` | 帝国 |
| `kingdom` | 王国 |
| `city_state` | 城邦 |
| `republic` | 共和国 |
| `federation` | 联邦 |
| `confederation` | 邦联 |
| `other` | 无法归入以上类别的有据政治主体 |

未列出的值非法；不借用其他类型名；不以具体政体名或朝代名作为 sub_type。

**王朝/王室不作为 polity 的 sub_type**：它们作为亲缘集体归 `family`；其统治的政权归 `polity`，两者用关系连接。

---

## 五、正文条目组

R=必填，C=条件，O=可选。

### 5.1 `### 名称`（R）

| 字段 | 口径 |
|---|---|
| `official_name` | C；正式名称及语言 |
| `name_zh` | R；中文名，与 `title` 一致 |
| `name_en` | R；英文名，与 `title` 中的英文名指向同一对象 |
| `name_original` | C；原语名及语言 |
| `aliases` | O；有据别名，逐条附证据 |
| `historical_names` | O；历史名称，逐条写名称、适用时间、范围、语言、证据 |

### 5.2 `### 基本信息`（R）

| 字段 | 口径 |
|---|---|
| `polity_type` | C；政体性质；不与 `sub_type` 重复时使用 |
| `active_period` | C；存续时期；说明日期含义 |
| `capital_note` | C；来源中的首都/统治中心描述；可解析到 `place` 的引用只在关系区 |
| `territory_note` | C；来源中的疆域/领土描述；可解析到 `place` 的引用只在关系区 |
| `jurisdiction_note` | C；有据管辖范围/职能边界；具体 `institution` / `polity` 引用只在关系区 |

### 5.3 `### 统治与组织`（C）

- 统治角色：只写一般角色定义（角色名称、职责、时期、证据）；具体 `person` / `family` 只在关系区。
- 统治结构：制度/组织形式的可核查描述；具体 `institution` 引用只在关系区。

### 5.4 `### 前身与继承`（C）

- 过渡时间；过渡类型（建立/合并/拆分/继承等）；内容；证据。
- 具体 `polity` 前身/继承引用、建立/覆灭 `event` 引用只在关系区。

### 5.5 `### 评价与研究`（O）

- 评价：评价者、时间、所评方面、内容、出处。
- 研究文献：题名/作者/年份/相关性/已读状态/证据。

---

## 六、关系区派生（不手填，用具体关系名）

- 统治者（person）
- 统治家族（family）
- 政府机关（institution）
- 首都（place）
- 疆域（place）
- 前身/继承（polity）
- 建立/覆灭事件（event）
- 关联文明（civilization，待第 12 项对齐）

不使用“相关 …”这类没有具体关系名的万能兜底。

---

## 七、值形式

- 名称：`中文（英文）`；原语名另列。
- 日期：ISO `YYYY-MM-DD`，或 `约<年份>`、`<年份>?`、`<年代>`；只有年份不得补成 1 月 1 日。
- 证据：`[S1，L338]`。
- 未知：`未核` / `未载` / `不适用`；不写 `待补` / `None`。
- 多值：逐条，不合并。

---

## 八、改动清单

| 文件 | 改动 |
|---|---|
| `body-template.md` | 重写 `### polity`：place/polity 与 institution/polity 两个完整一问；与 place/institution/family/person/event 边界；civilization 待对齐；名称/基本信息/统治与组织/前身与继承/评价研究条目组；关系区具体关系名；值形式；place/institution/family 段移除 polity 待对齐标记 |
| `knowledge-unit-field-contract.md` | 5.1 polity sub_type 标为已定；5.2 polity 定义；王朝/王室归 family、疆域归 place 的说明 |
| `taxonomy.md` | polity 段改为两个完整一问 + 边界 + sub_type 指针 + 关系区规则；place/institution/family 段移除 polity 待对齐标记；移除旧 YAML 字段块 |
| `scripts/audit_repo.py` | 新增 `VALID_SUB_TYPES["polity"]` |
| `docs/step-02-place.md` | 移除 polity 待对齐标记 |
| `docs/step-02-institution.md` | 移除 polity 待对齐标记 |
| `docs/step-02-family.md` | family 关系区 polity 标注改为已对齐；移除 polity 待对齐标记 |
| `docs/step-02-building.md` | 移除 polity 待对齐标记 |
| `docs/step-02-polity.md` | 新建 polity 字段定稿说明 |

未改动：任何知识元实例、示例卡、frontmatter 类型字段、共用层、place/institution/family/person/event 字段。

---

## 九、未完成

- `pytest` 已跑：245 passed, 5 skipped（缺原项目结构节点；具体测试名与原因随本轮回报）。
- civilization 侧待第 12 项对齐。
- 剩余 1 类的 sub_type 与条目组口径仍待定稿。
