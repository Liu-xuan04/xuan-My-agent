# Step 2 — procedure 字段定稿

- 状态：已定稿（只定结构；无实例、无示例值）
- 约束：沿用已定稿的共用层，不另起一套；人物/机构关联只在关系区。
- 格式：与 person、work、publication、archive 四份定稿一致。

---

## 一、判定问题（procedure vs event）

判定时只回答一个问题：

> **该对象是否可重复执行，并具有相对固定的步骤与角色？**

- **是** → `procedure`。
- **否**（一次具体发生）→ `event`。

**event 侧已定稿**：完整一问与边界见 `step-02-event.md`。

> 中文类型名统一为“规程”；“程序/流程/工艺”是描述词，不是类型别名。

---

## 二、与 work、term 的区分

| 类型 | 界定 |
|---|---|
| `work` | 凝固成文本或实物的成果 |
| `procedure` | 可重复的操作、步骤、角色 |
| `term` | 可下定义的概念/名称 |

同一技术可以同时有 `term`（定义）与 `procedure`（操作），用关系连接，不复制同一内容。

---

## 三、frontmatter

procedure 只使用公共字段与 `sub_type`：

```yaml
title: <中文名（English Name）>
name_en: <English Name>
type: procedure
evidence_status: <受控值>
sources: [<source-record>]
created: <YYYY-MM-DD>
updated: <YYYY-MM-DD>
sub_type: <受控值>
```

不新增 `purpose`、`conditions`、`inputs`、`outputs` 等 frontmatter 字段。

---

## 四、sub_type 受控清单

```text
manufacturing | design_method | workflow | analytical_method | other
```

| 值 | 界定 |
|---|---|
| `manufacturing` | 制造/生产类操作 |
| `design_method` | 设计方法 |
| `workflow` | 工作流程/程序 |
| `analytical_method` | 分析/研究方法 |
| `other` | 无法归入以上类别的有据操作知识 |

未列出的值非法。

> `painting_technique` 已移除：具体技法名称归 `term`（`technique_name`），操作步骤归 `procedure` 的通用 sub_type。procedure 的 sub_type 只分类操作种类，不编码具体技法名。

---

## 五、正文条目组

R=必填，C=条件，O=可选。

### 5.1 `### 名称`（R）

| 字段 | 口径 |
|---|---|
| `name_zh` | R；中文名，与 `title` 一致 |
| `name_en` | R；英文名，与 `title` 中的英文名指向同一对象 |
| `name_original` | C；原语称谓及语言 |
| `aliases` | O；有据别名，逐条附证据 |

### 5.2 `### 基本信息`（R）

| 字段 | 口径 |
|---|---|
| `purpose` | C；目的 |
| `conditions` | C；适用条件 |
| `scope` | C；适用范围/不适用范围 |
| `inputs` | C；所需材料、信息或前提 |
| `materials_used` | C；材料与工具 |
| `outputs` | C；预期产出 |
| `operating_mechanism` | C；输入经操作产生结果的机制 |
| `constraints` | C；限制、参数范围与失败条件 |

### 5.3 `### 参与角色`（C）

只写一般角色定义：角色名称、职责、参与环节、证据。

具体人物/机构只在关系区，不在本组手填。

### 5.4 `### 步骤`（C）

逐条记录：顺序；触发条件；行动；执行角色（一般角色名）；输入；输出/后续环节；证据。

`step_attribution`（C）：区分历史作者规定的程序与基于来源整理的方法分解。

### 5.5 `### 规则与例外`（C）

规则/条件；适用情境；允许的变体/例外；`quality_checks`（方法本身的检查）；证据。

### 5.6 `### 历史变化`（C）

时间；改变的环节/规则；地域或制度语境；证据。

### 5.7 `### 实施案例`（C）

时间；地点；实施过程；实际结果；证据。

实际参与者、机构、作品只在关系区。

### 5.8 `### 评价与研究`（O）

- 评价：评价者、时间、所评方面、内容、出处。
- 研究文献：题名/作者/年份/相关性/已读状态/证据。

---

## 六、关系区派生（不手填）

- 提出者/发展者
- 实践者
- 相关人物/机构
- 示例作品
- 前身/后续 procedure
- 实施案例中的具体参与者/机构/作品

---

## 七、值形式

- 名称：`中文（英文）`；原语称谓另列。
- 日期：ISO `YYYY-MM-DD`，或 `约<年份>`、`<年份>?`、`<年代>`；只有年份不得补成 1 月 1 日。
- 证据：`[S1，L338]`。
- 未知：`未核` / `未载` / `不适用`；不写 `待补` / `None`。
- 多值/多步骤：逐条，不合并。

---

## 八、改动清单

| 文件 | 改动 |
|---|---|
| `body-template.md` | 重写 `### procedure`：procedure/event 判定问题（event 侧已定稿）、work/term 区分、名称/基本信息/参与角色/步骤/规则与例外/历史变化/实施案例/评价研究条目组、关系区派生、值形式；sub_type 指向字段契约 |
| `knowledge-unit-field-contract.md` | 5.1 procedure sub_type 受控值；5.2 定义 |
| `taxonomy.md` | procedure 段改为判定 + work/term 区分 + sub_type + body-template 指针；移除旧 YAML 字段块与 `developed_by`/`predecessor_procedures`/`successor_procedures` 等内容字段 |
| `scripts/audit_repo.py` | 新增 `VALID_SUB_TYPES["procedure"]` |
| `docs/step-02-procedure.md` | 新建 procedure 字段定稿说明 |

未改动：任何知识元实例、示例卡、frontmatter 类型字段、共用层、event 字段。

---

## 九、未完成

- `pytest` 未运行：当前环境没有可用 Python。
- event 侧已定稿；完整判定与字段见 `step-02-event.md`。
- 其余 9 类的 sub_type 与条目组口径仍待逐类定稿。
