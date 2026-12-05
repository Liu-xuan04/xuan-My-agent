# Step 2 — family 字段定稿

- 状态：已定稿（只定结构；无实例、无示例值）
- 约束：沿用已定稿的共用层与 §5.3 sub_type 通用规则；人物/机构关联只在关系区。
- 格式：与 person、work、publication、archive、procedure、term、place、institution、event 九份定稿一致。

---

## 一、判定：institution / family 完整一问

**该集体是靠亲缘/联姻维系，还是有组织职能？**

- 靠亲缘/联姻维系 → `family`。
- 有组织职能 → `institution`。

**接口闭合**：institution 定稿时留下的 family 接口已在本项闭合；不再保留 family 待对齐标记。

**event 侧确认**：第 8 项已闭合 procedure/event 接口，本轮不重复、不回退。

---

## 二、与已定稿类型的边界

- **与 person**：单个自然人 vs 靠亲缘维系的集体；成员是 `person`，不在 family 正文中重复建卡。
- **与 event**：家族本身 vs 家族成员参与的一次性发生；一次性发生不因涉及家族成员就落成 `family`。
- **与 place**：亲缘集体 vs 祖籍地/所在地；地点归 `place`，family 只在关系区引用。
- **与 work / publication**：族谱、家训等凝固文本归 `work` / `publication`，不落成 `family`。
- **与 polity / civilization**：均为集体族；polity 侧已定稿，civilization 侧待第 12 项对齐；本节不替 civilization 定字段。

---

## 三、frontmatter

family 只使用公共字段与 `sub_type`：

```yaml
title: <中文名（English Name）>
name_en: <English Name>
type: family
evidence_status: <受控值>
sources: [<source-record>]
created: <YYYY-MM-DD>
updated: <YYYY-MM-DD>
sub_type: <受控值>
```

不新增 `family_type`、`origin_note`、`active_period` 等 frontmatter 字段。

---

## 四、sub_type 受控清单

```text
lineage | branch | other
```

| 值 | 界定 |
|---|---|
| `lineage` | 有据世系/家族整体 |
| `branch` | 家族支系 |
| `other` | 无法归入以上类别的有据亲缘/联姻集体 |

未列出的值非法；不借用其他类型名；不以具体家族名或姓氏作为 sub_type；`other` 按 §5.3 处理。

---

## 五、正文条目组

R=必填，C=条件，O=可选。

### 5.1 `### 名称`（R）

| 字段 | 口径 |
|---|---|
| `name_zh` | R；中文名，与 `title` 一致 |
| `name_en` | R；英文名，与 `title` 中的英文名指向同一对象 |
| `name_original` | C；原语名及语言 |
| `aliases` | O；有据别名，逐条附证据 |
| `historical_names` | O；历史名称，逐条写名称、适用时间、范围、语言、证据 |

### 5.2 `### 基本信息`（R）

| 字段 | 口径 |
|---|---|
| `family_type` | C；家族/支系性质；不与 `sub_type` 重复时使用 |
| `origin_note` | C；来源中的祖籍/起源地描述；可解析到 `place` 的引用只在关系区 |
| `active_period` | C；最早有据活动至终止时间；说明日期含义 |

### 5.3 `### 起源与支系`（C）

- 起源叙述及性质（史料记载/传说/研究判断）；每条写所指对象、时期、依据。
- 上级家族/支系的引用只在关系区。

### 5.4 `### 成员与联姻`（C）

- 成员角色：只写一般角色定义（角色名称、职责/身份、时期、证据）；具体 `person` 只在关系区。
- 联姻：时间；双方角色；相关家族；证据；具体 `person` / `family` 引用只在关系区。

### 5.5 `### 称号与继承`（C）

- 称号；持有角色；适用时期；继承前后对象；继承方式；证据。
- 具体 `person` / `family` 引用只在关系区。

### 5.6 `### 赞助与财产`（C）

- 赞助/财产/收藏：时间；行动者角色；对象类型；行为；证据。
- 具体 `person` / `institution` / `work` / `place` 引用只在关系区；个人财产与家族财产分开。

### 5.7 `### 家族沿革`（C）

- 迁徙、分支、继承等按时间逐条；已在专门列表详记者仅引用。
- 具体 `event` / `place` 引用只在关系区。

### 5.8 `### 评价与研究`（O）

- 评价：评价者、时间、所评方面、内容、出处。
- 研究文献：题名/作者/年份/相关性/已读状态/证据。

---

## 六、关系区派生（不手填）

- 成员（person）
- 联姻（person/family）
- 上级/支系（family）
- 祖籍/所在地（place）
- 财产/收藏（work/institution/place）
- 赞助（person/institution/work）
- 相关事件（event）
- 统治/归属关系（polity，已定稿）
- 文明归属关系（civilization，待第 12 项对齐）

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
| `body-template.md` | 重写 `### family`：institution/family 完整一问、与 person/event/place/work/publication 边界、polity/civilization 待对齐、名称/基本信息/起源与支系/成员与联姻/称号与继承/赞助与财产/家族沿革/评价研究条目组、关系区派生、值形式；institution 段移除 family 待对齐标记；event 关系区改用类型名 |
| `knowledge-unit-field-contract.md` | 5.1 family sub_type 标为已定；5.2 family 定义 |
| `taxonomy.md` | family 段改为完整一问 + 边界 + sub_type 指针 + 关系区规则；institution 段移除 family 待对齐标记；event 关系区改用类型名；移除旧 YAML 字段块 |
| `scripts/audit_repo.py` | 新增 `VALID_SUB_TYPES["family"]` |
| `docs/step-02-institution.md` | 移除 family 待对齐标记 |
| `docs/step-02-event.md` | 关系区改用类型名 |
| `docs/step-02-family.md` | 新建 family 字段定稿说明 |

未改动：任何知识元实例、示例卡、frontmatter 类型字段、共用层、person/event/place/work/publication 字段。

---

## 九、未完成

- `pytest` 已跑：245 passed, 5 skipped（缺原项目结构节点；具体测试名与原因随本轮回报）。
- polity 侧已定稿；civilization 侧待第 12 项。
- 其余 3 类的 sub_type 与条目组口径仍待逐类定稿。
