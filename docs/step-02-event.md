# Step 2 — event 字段定稿

- 状态：已定稿（只定结构；无实例、无示例值）
- 约束：沿用已定稿的共用层与 §5.3 sub_type 通用规则；人物/机构关联只在关系区。
- 格式：与 person、work、publication、archive、procedure、term、place、institution 八份定稿一致。

---

## 一、判定：procedure / event 完整一问

**该对象是可重复执行、有固定步骤与角色的操作，还是一次具体发生？**

- 可重复执行、有固定步骤与角色 → `procedure`。
- 一次具体发生（有可定位的时间/地点/参与者，且不可重复为同一发生）→ `event`。

**接口闭合**：procedure 定稿时留下的 event 接口已在本项闭合；不再保留任何待对齐标记。

---

## 二、与已定稿类型的边界

- **与 work**：凝固成文本/实物 vs 一次性发生；事件不因被记录成文本/实物而归 `work`。
- **与 place**：位置/空间 vs 在某地发生的事；**一次性发生不因发生在某地就落成 `place`**。
- **与 institution**：有组织职能的集体 vs 该集体参与的发生；**一次性发生不因由某机构主办/参与就落成 `institution`**。
- **与 procedure**：完整一问见上；可重复操作归 `procedure`，一次具体发生归 `event`。
- **`experiment` 边界**：只收一次具体实验/试验；可重复的实验方法/流程归 `procedure`。

---

## 三、frontmatter

event 只使用公共字段与 `sub_type`：

```yaml
title: <中文名（English Name）>
name_en: <English Name>
type: event
evidence_status: <受控值>
sources: [<source-record>]
created: <YYYY-MM-DD>
updated: <YYYY-MM-DD>
sub_type: <受控值>
```

不新增 `event_type`、`start_date`、`end_date` 等 frontmatter 字段。

---

## 四、sub_type 受控清单

```text
assembly | ceremony | exhibition | performance | incident | experiment | discovery | other
```

| 值 | 界定 |
|---|---|
| `assembly` | 集会/会议/聚集 |
| `ceremony` | 仪式/典礼 |
| `exhibition` | 展览/展示 |
| `performance` | 演出/表演 |
| `incident` | 事故/冲突/突发事件 |
| `experiment` | 实验/试验 |
| `discovery` | 发现/首次确认 |
| `other` | 无法归入以上类别的有据一次发生 |

未列出的值非法；不借用其他类型名；不以具体事件名作为 sub_type。

---

## 五、正文条目组

R=必填，C=条件，O=可选。

### 5.1 `### 名称`（R）

| 字段 | 口径 |
|---|---|
| `name_zh` | R；中文名，与 `title` 一致 |
| `name_en` | R；英文名，与 `title` 中的英文名指向同一对象 |
| `name_original` | C；原称/原语名及语言 |
| `aliases` | O；有据别称，逐条附证据 |
| `name_nature` | C；原称/别称/描述性命名 |

### 5.2 `### 基本信息`（R）

| 字段 | 口径 |
|---|---|
| `event_type` | C；事件性质；不与 `sub_type` 重复时使用 |
| `start_date` | C；开始时间或明确精度 |
| `end_date` | C；结束时间或明确精度 |
| `date_range` | O；时间范围概要；不得替代具体阶段 |
| `location_note` | C；来源中的地点描述；可解析到 place KU 的引用只在关系区 |
| `description` | C；事件内容的可核查描述 |

### 5.3 `### 参与者与角色`（C）

- 只写一般参与角色定义：角色名称、职责、参与阶段、证据。
- 具体人物/机构/家族只在关系区。

### 5.4 `### 背景与缘起`（C）

- 条件；相关先行事件；来源归因。
- 事实背景与因果解释分开；具体事件引用只在关系区。

### 5.5 `### 经过`（C）

- 逐条：时间/阶段；行动者角色；行动；地点描述；直接结果；证据。
- 具体人物/机构/地点引用只在关系区。

### 5.6 `### 结果与后续`（C）

- 实际结果；发生时间；涉及对象；来源解释的后续影响及其判断主体。
- 即时结果与后续影响分开。

### 5.7 `### 评价与研究`（O）

- 评价：评价者、时间、所评方面、内容、出处。
- 不同叙述：各来源叙述的主体和范围；异文值保留，裁决理由留工作包。
- 研究文献：题名/作者/年份/相关性/已读状态/证据。

---

## 六、关系区派生（不手填）

- 参与者（person/institution/family）
- 发生地点（place）
- 涉及的作品（work）、出版物（publication）、规程（procedure）
- 先行/并置/后续事件（event）
- 结果涉及的人物（person）、机构（institution）、地点（place）

---

## 七、值形式

- 名称：`中文（英文）`；原称另列。
- 日期：ISO `YYYY-MM-DD`，或 `约<年份>`、`<年份>?`、`<年代>`；只有年份不得补成 1 月 1 日。
- 证据：`[S1，L338]`。
- 未知：`未核` / `未载` / `不适用`；不写 `待补` / `None`。
- 多值/多阶段：逐条，不合并。

---

## 八、改动清单

| 文件 | 改动 |
|---|---|
| `body-template.md` | 重写 `### event`：procedure/event 完整一问、与 work/place/institution 边界、名称/基本信息/参与者与角色/背景与缘起/经过/结果与后续/评价研究条目组、关系区派生、值形式；procedure 段移除待对齐标记 |
| `knowledge-unit-field-contract.md` | 5.1 event sub_type 标为已定；5.2 event 定义 |
| `taxonomy.md` | event 段改为完整一问 + 与 work/place/institution 边界 + sub_type 指针 + 关系区规则；procedure 段移除待对齐标记；移除旧 YAML 字段块 |
| `scripts/audit_repo.py` | 新增 `VALID_SUB_TYPES["event"]` |
| `docs/step-02-procedure.md` | 移除 procedure 的 event 待对齐标记，注明 event 已定稿 |
| `docs/step-02-event.md` | 新建 event 字段定稿说明 |

未改动：任何知识元实例、示例卡、frontmatter 类型字段、共用层、work/place/institution/procedure 字段。

---

## 九、未完成

- `pytest` 已跑：245 passed, 5 skipped（缺原项目结构节点；具体测试名与原因随本轮回报）。
- 其余 4 类的 sub_type 与条目组口径仍待逐类定稿。
