# Step 2 — building 字段定稿

- 状态：已定稿（只定结构；无实例、无示例值）
- 约束：沿用已定稿的共用层与 §5.3 sub_type 通用规则；人物/机构关联只在关系区。
- 格式：与 person、work、publication、archive、procedure、term、place、institution、event、family 十份定稿一致。

---

## 一、判定：place / building 完整一问

**该对象是作为一处位置/空间被谈论，还是作为一栋有形的建造物被谈论？**

- 作为一处位置/空间被谈论 → `place`。
- 作为一栋有形的建造物被谈论 → `building`。

**接口闭合**：place 定稿时留下的 building 接口已在本项闭合；不再保留 building 待对齐标记。

---

## 二、遗址的归侧

place 的 sub_type 保留 `archaeological_site`，building 不收它。

判定：

- 遗址/遗址区作为地点/空间被谈论 → `place` 的 `archaeological_site`。
- `building` 只收作为有形的建造物被谈论的对象。
- 一个对象只建一份 KU，不在 place 与 building 两边重复。
- 此条不修改 place 已定稿的 sub_type。

---

## 三、与已定稿类型的边界

- **与 work**：不可移动、可指认的建造物 vs 可移动、可观看触摸的造物。
- “可进入”只适用于 `enclosed_structure`；`bridge` / `tower` / `monument` / `fortification` 以“不可移动、可指认的建造物”判定，不要求可进入。
- **与 institution**：建造物本身 vs 设在其中的集体。
- **与 event**：建造物 vs 建造/落成/损毁这类一次性发生。
- **与 place**：建造物 vs 它所在的位置/空间；具体地点只在关系区引用。

---

## 四、frontmatter

building 只使用公共字段与 `sub_type`：

```yaml
title: <中文名（English Name）>
name_en: <English Name>
type: building
evidence_status: <受控值>
sources: [<source-record>]
created: <YYYY-MM-DD>
updated: <YYYY-MM-DD>
sub_type: <受控值>
```

不新增 `structure_type`、`use`、`construction_start` 等 frontmatter 字段。

---

## 五、sub_type 受控清单

```text
enclosed_structure | bridge | tower | monument | fortification | other
```

| 值 | 界定 |
|---|---|
| `enclosed_structure` | 有内部空间、可进入的建造物 |
| `bridge` | 桥梁 |
| `tower` | 塔/塔状构筑物 |
| `monument` | 纪念碑/纪念性构筑物 |
| `fortification` | 防御工事/城墙/堡垒 |
| `other` | 无法归入以上类别的有据建造物 |

未列出的值非法；不借用其他类型名；不以具体建筑名作为 sub_type；`other` 按 §5.3 处理。

---

## 六、正文条目组

R=必填，C=条件，O=可选。

### 6.1 `### 名称`（R）

| 字段 | 口径 |
|---|---|
| `name_zh` | R；中文名，与 `title` 一致 |
| `name_en` | R；英文名，与 `title` 中的英文名指向同一对象 |
| `name_original` | C；原语名及语言 |
| `aliases` | O；有据别名，逐条附证据 |
| `historical_names` | O；历史名称，逐条写名称、适用时间、范围、语言、证据 |

### 6.2 `### 基本信息`（R）

| 字段 | 口径 |
|---|---|
| `structure_type` | C；建造物性质；不与 `sub_type` 重复时使用 |
| `use` | C；用途 |
| `construction_start` | C；建造开始时间或明确精度 |
| `construction_end` | C；建造完成时间或明确精度 |
| `current_status` | C；现存/毁坏/遗址等状态及观察/来源日期 |
| `location_note` | C；来源中的地点描述；可解析到 `place` 的引用只在关系区 |

### 6.3 `### 营建参与者与沿革`（C）

- 营建角色：只写一般角色定义（角色名称、职责、参与时间、范围、证据）；具体 `person` / `institution` 只在关系区。
- 沿革：时间；新建/扩建/改建/修复/毁损；具体部位；证据；具体 `event` 引用只在关系区。

### 6.4 `### 所有权与管理`（C）

- 所有权：时间；所有者角色；权利范围；取得/转移方式；证据。
- 管理与使用：时间；管理者/使用者角色；用途；范围；证据。
- 具体 `person` / `institution` / `place` 引用只在关系区。

### 6.5 `### 内部空间与作品`（C）

- 空间/部位：名称、位置、形制、证据。
- 具体 `work` 引用只在关系区；空间归 building，独立作品归 work。

### 6.6 `### 评价与研究`（O）

- 评价：评价者、时间、所评方面、内容、出处。
- 研究文献：题名/作者/年份/相关性/已读状态/证据。

---

## 七、关系区派生（不手填）

- 设计者/建造者/委托者/赞助者（person/institution）
- 所有者/管理者/使用者（person/institution）
- 所在地（place）
- 内部作品（work）
- 建造/落成/损毁事件（event）
- 所属机构（institution）
- 政体归属关系（polity）
- 文明归属关系（civilization）

---

## 八、值形式

- 名称：`中文（英文）`；原语名另列。
- 日期：ISO `YYYY-MM-DD`，或 `约<年份>`、`<年份>?`、`<年代>`；只有年份不得补成 1 月 1 日。
- 证据：`[S1，L338]`。
- 未知：`未核` / `未载` / `不适用`；不写 `待补` / `None`。
- 多值：逐条，不合并。

---

## 九、改动清单

| 文件 | 改动 |
|---|---|
| `body-template.md` | 重写 `### building`：place/building 完整一问；遗址归侧；与 work/institution/event/place 边界；名称/基本信息/营建参与者与沿革/所有权与管理/内部空间与作品/评价研究条目组；关系区派生；值形式；place 段移除 building 待对齐标记 |
| `knowledge-unit-field-contract.md` | 5.1 building sub_type 标为已定；5.2 building 定义；遗址归 place 的说明 |
| `taxonomy.md` | building 段改为完整一问 + 遗址归侧 + 边界 + sub_type 指针 + 关系区规则；place 段移除 building 待对齐标记并同步 institution 已定稿状态；移除旧 YAML 字段块 |
| `scripts/audit_repo.py` | 新增 `VALID_SUB_TYPES["building"]` |
| `docs/step-02-place.md` | 移除 building 待对齐标记，同步 institution 已定稿状态 |
| `docs/step-02-building.md` | 新建 building 字段定稿说明 |

未改动：任何知识元实例、示例卡、frontmatter 类型字段、共用层、work/institution/event/place 字段、place 已定稿的 sub_type。

---

## 十、未完成

- `pytest` 已跑：245 passed, 5 skipped（缺原项目结构节点；具体测试名与原因随本轮回报）。
- 其余 2 类的 sub_type 与条目组口径仍待逐类定稿。

---

## 十一、未完成类型

- polity 侧已定稿。
- civilization 侧已定稿。
