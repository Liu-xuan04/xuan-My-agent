# Step 2 — place 字段定稿

- 状态：已定稿（只定结构；无实例、无示例值）
- 约束：沿用已定稿的共用层，不另起一套；人物/机构关联只在关系区。
- 格式：与 person、work、publication、archive、procedure、term 六份定稿一致。

---

## 一、判定问题与三向边界

判定写在 place 侧：

> **该对象是否作为“一处位置/空间”被谈论？**

- **是** → `place`。
- 作为一栋有形的建造物被谈论 → `building`。building 侧已定稿；完整一问见 `step-02-building.md`。
- 作为有组织职能的集体被谈论 → `institution`。institution 侧已定稿；完整一问见 `step-02-institution.md`。
- 作为有管辖范围的政治主体被谈论 → `polity`。polity 侧已定稿；完整一问见 `step-02-polity.md`。

以上三向只写在 place 侧；不替 building / institution / polity 定字段，也不单方面把边界定死。

---

## 二、frontmatter

place 只使用公共字段与 `sub_type`：

```yaml
title: <中文地名（English Name）>
name_en: <English Name>
type: place
evidence_status: <受控值>
sources: [<source-record>]
created: <YYYY-MM-DD>
updated: <YYYY-MM-DD>
sub_type: <受控值>
```

不新增 `coordinates`、`spatial_scope`、`administrative_context` 等 frontmatter 字段。

---

## 三、sub_type 受控清单

```text
geographical_region | city | archaeological_site | natural_feature | other
```

| 值 | 界定 |
|---|---|
| `geographical_region` | 地理区域/地区 |
| `city` | 城市/城镇 |
| `archaeological_site` | 考古遗址/遗址区 |
| `natural_feature` | 自然地貌（山脉、河流、湖泊等） |
| `other` | 无法归入以上类别的有据位置/空间 |

未列出的值非法。

> `city` 作为聚落/空间归 `place`；城市国家/城邦作为政治主体归 `polity` 的 `city_state`。

---

## 四、正文条目组

R=必填，C=条件，O=可选。

### 4.1 `### 名称`（R）

| 字段 | 口径 |
|---|---|
| `name_zh` | R；中文地名，与 `title` 一致 |
| `name_en` | R；英文地名，与 `title` 中的英文名指向同一对象 |
| `name_original` | C；原语地名及语言 |
| `historical_names` | O；历史名称，逐条写名称、适用时间、范围、语言、证据 |
| `aliases` | O；有据别名，逐条附证据 |

### 4.2 `### 基本信息`（R）

| 字段 | 口径 |
|---|---|
| `place_type` | C；位置/空间性质 |
| `country` | C；适用年代的国家/政治归属；实际政体引用只在关系区 |
| `coordinates` | C；坐标或空间数据；无可靠坐标不补造 |
| `spatial_scope` | C；本卡采用的空间范围与定义来源 |
| `administrative_context` | C；行政/统计分类体系及其时期 |

### 4.3 `### 分期与行政归属`（C）

逐条：时间；行政/政治归属对象；归属层级或性质；证据。

具体 polity / institution 引用只在关系区。

### 4.4 `### 历史角色`（C）

逐条：时间；城市/地区的功能或地位；关联政体/机构；证据。

具体对象引用只在关系区。

### 4.5 `### 空间沿革`（C）

逐条：建置、范围变动、功能变化；时间；证据。

### 4.6 `### 相关活动`（C）

逐条：活动时间；参与者；具体场所；证据。

具体人物/机构/事件引用只在关系区。

### 4.7 `### 评价与研究`（O）

- 评价：评价者、时间、所评方面、内容、出处。
- 研究文献：题名/作者/年份/相关性/已读状态/证据。

---

## 五、关系区派生（不手填）

- 关联人物/机构/政体/事件/作品
- 上下级、相邻或路线等地-地关系

---

## 六、值形式

- 地名：`中文（英文）`；原语地名另列。
- 坐标：`<纬度>, <经度>`，注明坐标参考系与精度/来源；没有可靠坐标写 `未核`，不补造。
- 日期：ISO `YYYY-MM-DD`，或 `约<年份>`、`<年份>?`、`<年代>`；只有年份不得补成 1 月 1 日。
- 证据：`[S1，L338]`。
- 未知：`未核` / `未载` / `不适用`；不写 `待补` / `None`。
- 多值：逐条，不合并。

---

## 七、改动清单

| 文件 | 改动 |
|---|---|
| `body-template.md` | 重写 `### place`：place 侧判定、building/institution/polity 三向待对齐、名称/基本信息/分期与行政归属/历史角色/空间沿革/相关活动/评价研究条目组、关系区派生、值形式 |
| `knowledge-unit-field-contract.md` | 5.1 place sub_type 标为已定；5.2 place 定义 |
| `taxonomy.md` | place 段改为 place 侧判定 + 三向待对齐 + sub_type 指针 + 关系区规则；移除旧 YAML 字段块 |
| `scripts/audit_repo.py` | 新增 `VALID_SUB_TYPES["place"]` |
| `docs/step-02-place.md` | 新建 place 字段定稿说明 |

未改动：任何知识元实例、示例卡、frontmatter 类型字段、共用层、building/institution/polity/event 字段。

---

## 八、未完成

- `pytest` 已跑：245 passed, 5 skipped（缺原项目结构节点）。
- building 侧已定稿；institution 侧已定稿；polity 侧已定稿。
- 其余 6 类的 sub_type 与条目组口径仍待逐类定稿。
