# Step 2 — civilization 字段定稿

- 状态：已定稿（只定结构；无实例、无示例值）
- 约束：沿用已定稿的共用层与 §5.3 sub_type 通用规则；人物/机构关联只在关系区。
- 格式：与其余十一份定稿一致。

---

## 一、判定：三处接口同时闭合

### 1.1 institution / civilization 完整一问

**该对象是有组织职能的集体，还是长时段的文明整体？**

- 有组织职能的集体 → `institution`。
- 长时段的文明整体 → `civilization`。

### 1.2 family / civilization 完整一问

**该对象是靠亲缘维系的集体，还是长时段的文明整体？**

- 靠亲缘维系的集体 → `family`。
- 长时段的文明整体 → `civilization`。

### 1.3 polity / civilization 完整一问

**该对象是有管辖范围的政治主体，还是跨政权的长时段文明整体？**

- 有管辖范围的政治主体 → `polity`。
- 跨政权的长时段文明整体 → `civilization`。

**接口闭合**：institution、family、polity 留下的 civilization 接口均在本项闭合；不再保留任何 civilization 待对齐标记。

---

## 二、与已定稿类型的边界

- **与 institution**：有组织职能的集体 vs 长时段的文明整体。
- **与 polity**：有管辖范围的政治主体 vs 跨政权的长时段整体。
- **与 family**：亲缘集体 vs 文明整体。
- **与 place**：文明涉及的地域范围是位置，不是文明本身；具体地域只在关系区引用。
- **与 event**：一次性发生不是文明整体。
- **与 work / publication**：关于文明的著述是凝固文本，不是文明本身。
- **“文化”**：不是 civilization 的 sub_type 或别名；一般概念/多词主张/思想整体按待定对象处理，不建卡。

---

## 三、frontmatter

civilization 只使用公共字段与 `sub_type`：

```yaml
title: <中文名（English Name）>
name_en: <English Name>
type: civilization
evidence_status: <受控值>
sources: [<source-record>]
created: <YYYY-MM-DD>
updated: <YYYY-MM-DD>
sub_type: <受控值>
```

不新增 `civilization_type`、`active_period`、`core_region_note` 等 frontmatter 字段。

---

## 四、sub_type 受控清单

```text
civilizational_complex | civilizational_tradition | civilizational_network | other
```

| 值 | 界定 |
|---|---|
| `civilizational_complex` | 以共同制度、物质特征与互动方式构成的长时段整体 |
| `civilizational_tradition` | 以延续的传统/谱系为主的长时段整体 |
| `civilizational_network` | 以互动/交流网络为主的长时段整体 |
| `other` | 无法归入以上类别的有据文明整体 |

未列出的值非法；不借用其他类型名；不以具体文明名、文化名、朝代名或考古学文化名作为 sub_type；`other` 按 §5.3 处理。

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
| `civilization_type` | C；文明整体性质；不与 `sub_type` 重复时使用 |
| `active_period` | C；存续时期；说明日期含义 |
| `core_region_note` | C；来源中的核心区域描述；可解析到 `place` 的引用只在关系区 |
| `key_features` | C；制度、物质与互动方式等可核查特征 |
| `description` | C；文明整体的可核查描述 |

### 5.3 `### 形成与延续`（C）

- 逐条：时间/阶段；形成、延续、转型的过程；证据。
- 具体 `event` / `polity` / `place` 引用只在关系区。

### 5.4 `### 文明互动`（C）

- 逐条：时间；互动类型；对侧角色；证据。
- 具体 `polity` / `place` / `civilization` 引用只在关系区。

### 5.5 `### 物质文化与作品`（C）

- 物质文化/作品类型与特征；证据。
- 具体 `work` 引用只在关系区。

### 5.6 `### 评价与研究`（O）

- 评价：评价者、时间、所评方面、内容、出处。
- 研究文献：题名/作者/年份/相关性/已读状态/证据。

---

## 六、关系区派生（不手填，用具体关系名）

- 政体归属关系（polity）
- 核心地域（place）
- 文明互动关系（civilization）
- 前身/继承文明（civilization）
- 物质文化/作品（work）
- 记载文献（publication）
- 形成/延续事件（event）
- 统治/影响家族（family）
- 制度机构（institution）

不使用“相关 / 关联 …”这类没有具体关系名的兜底。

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
| `body-template.md` | 重写 `### civilization`：institution/family/polity 三个完整一问；与 place/event/work/publication 边界；名称/基本信息/形成与延续/文明互动/物质文化与作品/评价研究条目组；关系区具体关系名；值形式；institution/family/polity 段移除 civilization 待对齐标记；building 关系区改为具体关系名 |
| `knowledge-unit-field-contract.md` | 5.1 civilization sub_type 标为已定；5.2 civilization 定义；culture 不是子类/别名的说明 |
| `taxonomy.md` | civilization 段改为三个完整一问 + 边界 + sub_type 指针 + 关系区规则；institution/family/polity 段移除 civilization 待对齐标记；building 关系区改为具体关系名；移除旧 YAML 字段块 |
| `scripts/audit_repo.py` | 新增 `VALID_SUB_TYPES["civilization"]` |
| `docs/step-02-institution.md`、`step-02-family.md`、`step-02-polity.md`、`step-02-building.md` | 移除 civilization 待对齐标记；building 关系区改为具体关系名 |
| `docs/step-02-civilization.md` | 新建 civilization 字段定稿说明 |
| `docs/step-02-interface-closeout.md` | 新建全部待对齐口的闭合清单 |

未改动：任何知识元实例、示例卡、frontmatter 类型字段、共用层、其他类型字段。

---

## 九、第二步完成

至此 12 类全部定稿。剩余事项见 `docs/step-02-interface-closeout.md` 与本轮回报。
