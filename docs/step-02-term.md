# Step 2 — term 字段定稿

- 状态：已定稿（只定结构；无实例、无示例值）
- 约束：沿用已定稿的共用层，不另起一套；人物/机构关联只在关系区。
- 格式：与 person、work、publication、archive、procedure 五份定稿一致。

---

## 一、判定问题与先后

判定时按以下顺序问：

1. **一个词或名称可下定义，且可归入 term 的受控子类？** 是 → `term`。
2. **若不是概念，是否可重复执行、有步骤与角色？** 是 → `procedure`。
3. **既不是概念也不是操作，而是凝固成文本或实物的成果？** 是 → `work`。

同一技术可以拆成三张卡：

- `term`：技法/名称及其定义；
- `procedure`：该技法的操作步骤；
- `work`：记载或呈现该技法的文本/实物。

三者用关系连接，不复制同一内容。

---

## 二、painting_technique 的处理

**决定：从 procedure 的 sub_type 中移除。**

理由：

- 具体技法名称是“可下定义的一个词/名称”，归 `term`（`technique_name`）。
- 操作步骤是“可重复的操作”，归 `procedure`；procedure 的 sub_type 只分类操作种类，不编码具体技法名。
- 保留 `painting_technique` 会把 term 层的命名混进 procedure 层的操作分类。

因此 procedure 的受控值不再包含具体技法类；具体技法名由 term 承接。

---

## 三、frontmatter

term 只使用公共字段与 `sub_type`：

```yaml
title: <中文名（English Name）>
name_en: <English Name>
type: term
evidence_status: <受控值>
sources: [<source-record>]
created: <YYYY-MM-DD>
updated: <YYYY-MM-DD>
sub_type: <受控值>
```

不新增 `definition`、`scope_note`、`term_original` 等 frontmatter 字段。

---

## 四、sub_type 受控清单

```text
technique_name | design_principle | theoretical_framework | methodology | classification | other
```

| 值 | 界定 |
|---|---|
| `technique_name` | 技法/工艺名称（名称本身，不是操作步骤） |
| `design_principle` | 设计原则 |
| `theoretical_framework` | 理论框架 |
| `methodology` | 方法论/方法体系名称 |
| `classification` | 分类/类型名称 |
| `other` | 无法归入以上类别的有据术语 |

未列出的值非法。

---

## 五、正文条目组

R=必填，C=条件，O=可选。

### 5.1 `### 名称`（R）

| 字段 | 口径 |
|---|---|
| `term_zh` | R；中文名，与 `title` 一致 |
| `term_en` | R；英文名，与 `title` 中的英文名指向同一对象 |
| `term_original` | C；原语词形及语言 |
| `variants` | O；词形变体，逐条附证据 |
| `abbreviations` | O；缩略语 |
| `aliases` | O；有据异名，逐条附证据 |

### 5.2 `### 定义`（R）

| 字段 | 口径 |
|---|---|
| `definition` | C；定义与必要特征；不得用单件实例代替概念 |
| `scope_note` | C；适用范围、排除项与边界情况 |
| `exclusions` | C；明确不适用的对象或用法 |
| `period_region` | C；必要的时代/地域限定 |
| `characteristics` | C；常见特征；与定义所必需的条件区分 |

### 5.3 `### 释义史`（C）

- 分来源释义：定义者/来源、定义内容、时间、语境、证据。
- `historical_usage`：历史用法；时间、使用者、文献/活动语境、具体含义、证据。

### 5.4 `### 概念辨析`（C）

- 与容易混淆的概念/对象有何区别；相同点、差别、可否替换及条件；证据。
- 正式的上位/下位/相关术语关系只在关系区。

### 5.5 `### 来源实例`（C）

- 来源对象；具体用例；章页/段落；所体现的含义。
- 具体作品/事件/人物/机构的引用只在关系区。

### 5.6 `### 评价与研究`（O）

- 评价：评价者、时间、所评方面、内容、出处。
- 研究文献：题名/作者/年份/相关性/已读状态/证据。

---

## 六、关系区派生（不手填）

- 提出者/机构
- 上位/下位/相关术语
- 来源实例中的具体对象

---

## 七、待定对象（不建卡）

有一类对象：**一般概念**，以及**需要多个词才能说清的主张 / 思想整体**。

- 一般概念不是 `term` 的 sub_type；它既不是一个可归入 term 受控子类的专门名称，也不该硬塞进 `term`、`procedure`、`work`、`claim` 或其他现有类型。
- **不新增类型。**
- **暂不建卡**：Step 3 文献出现时，只在来源/工作包中记录来源定位、原词/原文与简短描述，不创建 KU、不拆成其他类型。
- 留到 Step 4 边界审查时统一处理；若届时需要建卡，先走类型候选/边界流程，不在 Step 2 决定。
- 已在 `04-knowledge/structure/taxonomy/type-candidates.md` 登记为“待定对象（非类型候选）”。

---

## 八、值形式

- 名称：`中文（英文）`；原语词形另列。
- 日期：ISO `YYYY-MM-DD`，或 `约<年份>`、`<年份>?`、`<年代>`；只有年份不得补成 1 月 1 日。
- 证据：`[S1，L338]`。
- 未知：`未核` / `未载` / `不适用`；不写 `待补` / `None`。
- 多值：逐条，不合并。

---

## 九、改动清单

| 文件 | 改动 |
|---|---|
| `body-template.md` | 重写 `### term`：term/procedure/work 判定与先后、技术拆分、名称/定义/释义史/概念辨析/来源实例/评价研究条目组、关系区派生、值形式 |
| `knowledge-unit-field-contract.md` | 5.1 term sub_type 标为已定；5.2 term 定义 |
| `taxonomy.md` | term 段改为判定/先后 + 技术拆分 + sub_type 指针 + 关系区规则；移除旧 YAML 字段块 |
| `scripts/audit_repo.py` | 新增 `VALID_SUB_TYPES["term"]` |
| `04-knowledge/structure/taxonomy/type-candidates.md` | 登记“一般概念/多词主张/思想整体”为待定对象（非类型候选） |
| `docs/step-02-term.md` | 新建 term 字段定稿说明 |

未改动：任何知识元实例、示例卡、frontmatter 类型字段、共用层、event 字段。

---

## 十、未完成

- `pytest` 已跑：245 passed, 5 skipped（缺原项目结构节点）。
- 其余 8 类的 sub_type 与条目组口径仍待逐类定稿。
