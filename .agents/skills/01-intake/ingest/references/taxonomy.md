# 知识元类型分类体系（Knowledge Unit Taxonomy）

> 完整定义以 `AGENTS.md` 与 `01-domain/` 为准。类型生命周期、新类型候选和晋升条件详见 `01-domain/taxonomy-registry.md`。
> 字段契约以 `knowledge-unit-field-contract.md` 为准，正文结构以 `body-template.md` 为准；本文只保留类型定义、命名与边界，不承担字段权威。

## 文件命名规范

知识元文件命名遵循以下规则（**必须严格遵守**）：

### 命名原则
英文优先、描述性、短横线分隔、目录自洽

### 各类型命名规则

```
# person（人物）：英文姓名转写（小写、短横线）
<firstname-lastname>.md
规则：文件名为 slug，不放中文名、拼音或类型后缀；中文名与英文名写在 title/name 字段。

# family（家族）：英文家族名
<english-family-name>.md
规则：有据家族/支系；不以同姓或受雇推定成员；成员通过 relation 指向 person，不写成家族正文的附属条目。

# work（作品）：作品英文名 + 年份后缀（YYYY 或 YYYY-YYYY）
<work-title-dashed>-<year>.md
例：`<work-title>-<year>.md`
规则：所有有日期的作品必须带年份后缀；无日期的抽象作品可省略

# publication（著作）：书名/文章名（无冗余后缀）
<title-dashed>.md
例：`<title>.md`
规则：目录已标识类型，文件名不得再带 -publication、-book、-article 等冗余后缀。只收已出版、有书目身份的文本。

# archive（文献与档案）：英文题名
<title-dashed>.md
规则：只收未出版档案、手稿、通信、档案系列/馆藏记录；已出版书刊、论文、报告归 publication。原件、抄本、版本、刊录和转引必须分清。

# term（术语）：概念/术语定义
<english-term-dashed>.md
例：`<english-term-dashed>.md`
规则：抽象概念、通用类别名、理论标签。回答"这个术语是什么意思"。
与 procedure 的区别：term 描述"是什么"，procedure 描述"怎么做"。

# procedure（规程）：具体操作方法
<english-gerund-dashed>.md
例：`<action-slug>.md`
规则：文件名优先使用动词/动作形式（mapping 非 map, engraving 非 engrave）。
包含明确操作步骤的技术方法。抽象类别名归入 term。

# event（事件）：单一历史发生项
<event-description-dashed>.md
例：`<event-description>-<year>.md`
规则：含日期的前置；可定位到特定时间、地点、参与者。
大型历史过程/运动谱系/案例组 → topic/theme/cluster。

# institution（机构）：组织实体
<english-name-dashed>.md
例：`<english-name-dashed>.md`
规则：博物馆、图书馆、档案馆、学校、报社、出版社等。区别于 place（自然地理/空间位置）与 polity（政治实体）。

# polity（政治实体）：英文政体名
<english-polity-name>.md
规则：国家、帝国、王国、王朝、城邦等政治实体。区别于 place（自然地理/空间位置）与 institution（组织实体）。

# civilization（文明）：英文文明名
<english-civilization-name>.md
规则：以文化/文明共同体为主的历史实体。区别于 polity（具体政权）与 place（空间位置）。

# claim（断言）：不作为知识元目录
claim 存储在 quality/claim-registry.yml 索引中。
回答"A 关于 B 说了什么"。旧 claims/ 目录的条目迁移时逐条判断归属。

# place（地点）：英文地名
<english-place-name-dashed>.md
例：`<place-slug>.md`
规则：只收自然地理与空间位置；国家、政权、文明归 polity / civilization；建筑归 building。
不得与上级地点重复（如已有 `<place-slug>.md`，不得新建 `<place-slug>-city.md`）

# building（建筑）：英文建筑名
<english-building-name>.md
规则：人工建造的建筑物/构筑物（建筑、桥梁、塔、纪念碑等）。区别于 place（自然地理/空间位置）、institution（组织）与 work（其他作品/实物）。
```

### 命名禁忌（必须遵守）

```
1. 禁止使用 doc-id 前缀
   ❌ <doc-id>-<name>.md
   ✅ <name>.md

2. 禁止在 publications 目录使用 -publication 后缀
   ❌ <title>-publication.md
   ✅ <title>.md

3. 禁止使用中文拼音
   ❌ <pinyin>.md、<CamelCase>.md

4. 禁止使用空格（用短横线 - 代替）
   ❌ <First Last>.md
   ✅ <first-last>.md

5. 禁止使用特殊字符（只允许 a-z、0-9、连字符 -）
   ❌ <中文名>.md、<special_char>.md

6. 禁止 type 值使用复数形式
   ❌ type: persons / works / techniques
   ✅ type: person / work / procedure

7. 禁止在 works 目录的文件名中包含 -work/-product 后缀
   （目录已表明类型）

8. 禁止在 procedures 目录的文件名中包含 -procedure/-method 后缀
   （目录已表明类型；动作型名称应优先使用 gerund）

9. 禁止在 places 目录的文件名中包含 -place/-location 后缀
   （目录已表明类型）
```

> `type` 的复数形式只用于目录名（`persons/` 等），不用于 frontmatter 的 `type` 值。

### 同名区分规则

当同一概念出现在多个类型目录时，按以下规则区分：

| 类型组合 | 规则 | 示例 |
|---------|------|------|
| term + procedure 同名 | 从对象本体区分：术语名保留 noun，操作过程用 action/gerund | `<term-slug>.md` (term) + `<action-slug>.md` (procedure) |
| term + place 同名 | place 用全地名或历史名消歧 | `<place-slug>.md` (place) |
| 同一 type 内同名 | 必须为不同实体 | `<slug-a>.md` vs `<slug-b>.md` |

### 年份后缀规则（works/events）

```
强制添加年份后缀：
  ✅ <work-title>-<year>.md
  ✅ <event-description>-<year>.md
  ✅ <event-description>-<start>-<end>.md

可省略年份（仅限无具体日期的抽象作品）：
  ✅ <work-title>.md（无具体年代）

年份格式：
  - 精确年份：-<year>
  - 年代范围：-<start>-<end>（不超过4位数字则用连字符分隔）
  - 世纪描述：<ordinal>-century-<slug>.md（用序数词非数字）
```

## 类型总览

```
Knowledge Units（13 类）
│
├── Person             ── 可被指认为个人的行动者（设计师/学者/艺术家/工程师/哲学家）
├── Family             ── 有据家族/支系（不以同姓或受雇推定成员）
├── Institution        ── 具有组织结构、制度目标的实体（博物馆/图书馆/学校/报社）
├── Place              ── 自然地理与空间位置（区域/城市/遗迹）
├── Building           ── 人工建造的建筑物/构筑物（建筑/桥梁/塔/纪念碑）
├── Polity             ── 政治实体（国家/帝国/王国/王朝/城邦）
├── Civilization       ── 文明/文化共同体（以文化共同体为主的历史实体）
├── Work               ── 可被观看/分析/复制的视觉与物质对象
├── Publication        ── 已出版、具有书目身份的文本（专著/论文/宣言/报告）
├── Archive            ── 未出版档案/手稿/通信/档案系列（已出版文本归 publication）
├── Term               ── 稳定术语、概念名称、设计原则、分类名称
├── Procedure          ── 可被执行/复用/传授的操作性知识（工艺/方法/流程）
└── Event              ── 特定时间/地点/参与者的历史发生项

Structure Nodes（4 类）
│
├── Domain             ── 总问题域（Level 1，不是 A–E 维度）
├── Dimension          ── 分析维度（对应 hierarchy L2）
├── Theme              ── Level 3 稳定问题群（A.1/B.2 等代码）
└── Topic              ── Level 4 可研究问题
```

Cluster 是发现候选，不是 structure node，也不写入 `04-knowledge/structure/`。

### 废弃类型映射

以下旧类型已完成迁移，不再作为当前 Knowledge Unit 类型：

| 旧 type | 新 type | 迁移日期 |
|---------|---------|---------|
| `concept` | `term` 或 `claim` | 2026-05-08 |
| `technique` | `procedure` 或 `term` | 2026-05-08 |
| `case` | `event` 或 `topic`/`theme`；Cluster 仅作 discovery candidate | 2026-05-08 |
| `idea` | `claim` 或 `term` | 2026-05-08 |

完整映射记录见 `06-runtime/governance/taxonomy-migration-map.json`。

---

## Person（人物）

- `sub_type` 受控值见字段契约 §5.1–5.3；未列出的值非法。
- 正文条目组与必填/条件/可选口径见 `body-template.md` 的 person 段。
- 亲缘、家族归属、教育与师承、任职机构、代表作品、著作、影响/受影响只在关系区，不写入内容条目组。
- 类型专有信息不进 frontmatter；frontmatter 只使用公共字段与 `sub_type`。

---

## 家族（Family）

- 判定（institution / family 完整一问）：该集体是靠亲缘/联姻维系，还是有组织职能？靠亲缘/联姻 → `family`；有组织职能 → `institution`。
- 与 person：单个自然人 vs 亲缘集体；成员是 `person`。
- 与 event：家族本身 vs 家族成员参与的一次性发生；一次性发生不因涉及成员就落成 `family`。
- 与 place：亲缘集体 vs 祖籍地/所在地；地点归 `place`，只在关系区引用。
- 与 work / publication：族谱、家训等凝固文本归 `work` / `publication`，不落成 `family`。
- 与 polity：统治/归属关系（已定稿）；与 civilization：文明归属关系（已定稿）；完整一问见 civilization 段。
- `sub_type` 受控值见字段契约 §5.1–5.3；未列出的值非法；不借用其他类型名；不以具体家族名或姓氏作为 sub_type。
- 正文条目组与必填/条件/可选口径见 `body-template.md` 的 family 段。
- 成员（person）、联姻（person/family）、上级/支系（family）、祖籍/所在地（place）、财产/收藏（work/institution/place）、赞助（person/institution/work）、家族参与事件（event）、统治/归属关系（polity）、文明归属关系（civilization）只在关系区。
- 类型专有信息不进 frontmatter；frontmatter 只使用公共字段与 `sub_type`。

---

## Institution（机构）

- 判定（institution 侧）：作为有组织职能的集体被谈论 → `institution`；作为靠亲缘维系的集体 → `family`（family 侧已定稿；完整一问见 family 段）；作为有管辖范围的政治主体 → `polity`（polity 侧已定稿；完整一问见 polity 段）；作为长时段的文明整体 → `civilization`（civilization 侧已定稿；完整一问见 civilization 段）。
- 与 place 已定稿的边界：集体本身归 `institution`，位置/空间归 `place`；具体地点只在关系区引用。
- 以上三向只写在 institution 侧；不替 family / polity / civilization 定字段，也不单方面把边界定死。
- `sub_type` 受控值见字段契约 §5.1–5.3；未列出的值非法；不得借用其他类型名。
- 正文条目组与必填/条件/可选口径见 `body-template.md` 的 institution 段。
- 关联人物/机构、上级/隶属/下属/前身/继承机构、所在地/活动地点、收藏、出版物、相关事件/作品只在关系区。
- 类型专有信息不进 frontmatter；frontmatter 只使用公共字段与 `sub_type`。

---

## Term（术语）

- 判定（term / procedure / work）：一个词或名称可下定义，且可归入 term 的受控子类 → `term`；可重复的操作 → `procedure`；凝固成文本或实物 → `work`。
- 先后：先判断是否可下定义且可归入 term 受控子类；若不是，再判断是否可重复操作；若既不是概念也不是操作，而是凝固成文本/实物的成果，归 `work`。
- 一般概念、多词主张、思想整体不归 `term`，按待定对象处理；不新增类型、不建卡。
- 同一技术可拆成 `term`（名称/定义）+ `procedure`（操作步骤）+ `work`（文本/实物），用关系连接，不复制。
- `sub_type` 受控值见字段契约 §5.1–5.3；未列出的值非法。
- 正文条目组与必填/条件/可选口径见 `body-template.md` 的 term 段。
- 提出者/机构、上位/下位/相关术语、来源实例中的具体对象只在关系区，不写入内容条目组。
- 类型专有信息不进 frontmatter；frontmatter 只使用公共字段与 `sub_type`。

---

## Procedure（规程）

- 判定（procedure vs event）：可重复执行、具有相对固定步骤与角色 → `procedure`；一次具体发生 → `event`。event 侧已定稿；完整一问与边界见 event 段。
- 与 work / term 区分：凝固成文本或实物的是 `work`；可重复的操作、步骤、角色是 `procedure`；可下定义的概念/名称是 `term`。
- `sub_type` 受控值见字段契约 §5.1–5.3；未列出的值非法。具体技法名称归 `term`，操作步骤归 `procedure`。
- 正文条目组与必填/条件/可选口径见 `body-template.md` 的 procedure 段。
- 提出者/发展者、实践者、相关人物/机构、示例作品、前身/后续 procedure、实施案例中的具体参与者/机构/作品只在关系区。
- 类型专有信息不进 frontmatter；frontmatter 只使用公共字段与 `sub_type`。

---

## Event（事件）

- 判定（procedure / event 完整一问）：该对象是可重复执行、有固定步骤与角色的操作，还是一次具体发生？可重复 → `procedure`；一次具体发生 → `event`。
- 与 work：凝固成文本/实物 vs 一次性发生；事件不因被记录成文本/实物而归 `work`。
- 与 place：位置/空间 vs 在某地发生的事；一次性发生不因发生在某地就落成 `place`。
- 与 institution：有组织职能的集体 vs 该集体参与的发生；一次性发生不因由某机构主办/参与就落成 `institution`。
- `sub_type` 的 `experiment` 只收一次具体实验/试验；可重复的实验方法/流程归 `procedure`。
- `sub_type` 受控值见字段契约 §5.1–5.3；未列出的值非法；不借用其他类型名。
- 正文条目组与必填/条件/可选口径见 `body-template.md` 的 event 段。
- 参与者（person/institution/family）、发生地点（place）、涉及的作品（work）、出版物（publication）、规程（procedure）、先行/并置/后续事件（event）、结果涉及的人物（person）、机构（institution）、地点（place）只在关系区。
- 类型专有信息不进 frontmatter；frontmatter 只使用公共字段与 `sub_type`。

---

## 作品（Work）

- `sub_type` 受控值见字段契约 §5.1–5.3；未列出的值非法。
- 正文条目组与必填/条件/可选口径见 `body-template.md` 的 work 段。
- 创作者、委托/赞助、收藏/保管机构、所有权与流传、当前/历史存放地点、创作地点、原定安置地、版本关系、相关事件只在关系区，不写入内容条目组。
- 类型专有信息不进 frontmatter；frontmatter 只使用公共字段与 `sub_type`。

---

## 著作（Publication）

- 判定：对象已正式出版发行（有出版者、出版地、出版年并进入公开书目流通）归 `publication`；未出版/档案性文献归 `archive`。
- `sub_type` 受控值见字段契约 §5.1–5.3；未列出的值非法。
- 正文条目组与必填/条件/可选口径见 `body-template.md` 的 publication 段。
- 作者、编者、译者、出版者机构、相关作品/知识元只在关系区，不写入内容条目组。
- 类型专有信息不进 frontmatter；frontmatter 只使用公共字段与 `sub_type`。

---

## 文献与档案（Archive）

- 判定：对象未出版/属档案性文献（手稿、通信、档案系列、馆藏记录）归 `archive`；即使内容后来被刊录，对象本身仍不是 `publication`。
- `sub_type` 受控值见字段契约 §5.1–5.3；未列出的值非法。
- 正文条目组与必填/条件/可选口径见 `body-template.md` 的 archive 段。
- 责任者、通信对象、保管机构、相关实体、相关研究文献只在关系区，不写入内容条目组。
- 类型专有信息不进 frontmatter；frontmatter 只使用公共字段与 `sub_type`。

---

## 地点（Place）

- 判定（place 侧）：作为一处位置/空间被谈论 → `place`；作为一栋有形的建造物被谈论 → `building`（building 侧已定稿；完整一问见 building 段）；作为有组织职能的集体被谈论 → `institution`（institution 侧已定稿；完整一问见 institution 段）；作为有管辖范围的政治主体被谈论 → `polity`（polity 侧已定稿；完整一问见 polity 段）。
- 以上三向只写在 place 侧；不替 building / institution / polity 定字段，也不单方面把边界定死。
- `city` 作为聚落/空间归 `place`；城市国家/城邦作为政治主体归 `polity` 的 `city_state`。
- `sub_type` 受控值见字段契约 §5.1–5.3；未列出的值非法。
- 正文条目组与必填/条件/可选口径见 `body-template.md` 的 place 段。
- 关联人物/机构/政体/事件/作品；上下级、相邻、路线等地-地关系只在关系区。
- 类型专有信息不进 frontmatter；frontmatter 只使用公共字段与 `sub_type`。

---

## 建筑（Building）

- 判定（place / building 完整一问）：作为一处位置/空间被谈论 → `place`；作为一栋有形的建造物被谈论 → `building`。
- 遗址的归侧：`archaeological_site` 留在 `place`，不归 `building`；一个对象只建一份 KU，不在两边重复。
- 与 work：不可移动、可指认的建造物 vs 可移动、可观看触摸的造物。
- “可进入”只适用于 `enclosed_structure`；`bridge` / `tower` / `monument` / `fortification` 以“不可移动、可指认的建造物”判定，不要求可进入。
- 与 institution：建造物本身 vs 设在其中的集体。
- 与 event：建造物 vs 建造/落成/损毁这类一次性发生。
- 与 place：建造物 vs 它所在的位置/空间；具体地点只在关系区引用。
- `sub_type` 受控值见字段契约 §5.1–5.3；未列出的值非法；不借用其他类型名；不以具体建筑名作为 sub_type。
- 正文条目组与必填/条件/可选口径见 `body-template.md` 的 building 段。
- 设计者/建造者/委托者/赞助者（person/institution）、所有者/管理者/使用者（person/institution）、所在地（place）、内部作品（work）、建造/落成/损毁事件（event）、所属机构（institution）、政体归属关系（polity）、文明归属关系（civilization）只在关系区。
- 类型专有信息不进 frontmatter；frontmatter 只使用公共字段与 `sub_type`。

---

## 政治实体（Polity）

- 判定（place / polity 完整一问）：作为一处位置/空间被谈论 → `place`；作为有管辖范围的政治主体被谈论 → `polity`。
- 判定（institution / polity 完整一问）：有组织职能的集体 → `institution`；有管辖范围的政治主体 → `polity`。
- 与 place：领土/疆域是位置范围，不是政体本身；具体领土/地点只在关系区引用。
- 与 institution：政府机关是有组织职能的集体，政体是有管辖范围的主体。
- 与 family：王朝/王室是亲缘集体，政权不是；统治家族关系只在关系区。
- 与 person：君主是单个自然人，政权不是。
- 与 event：政权的建立/覆灭是一次性发生；政权本身不是 event。
- 与 civilization：同属集体族；civilization 侧已定稿；完整一问见 civilization 段。
- `sub_type` 受控值见字段契约 §5.1–5.3；未列出的值非法；不借用其他类型名；不以具体政体名或朝代名作为 sub_type。
- 正文条目组与必填/条件/可选口径见 `body-template.md` 的 polity 段。
- 统治者（person）、统治家族（family）、政府机关（institution）、首都/疆域（place）、前身/继承（polity）、建立/覆灭事件（event）、文明归属关系（civilization，已定稿）只在关系区。
- 类型专有信息不进 frontmatter；frontmatter 只使用公共字段与 `sub_type`。

---

## 文明（Civilization）

- 判定（institution / civilization 完整一问）：有组织职能的集体 → `institution`；长时段的文明整体 → `civilization`。
- 判定（family / civilization 完整一问）：靠亲缘维系的集体 → `family`；长时段的文明整体 → `civilization`。
- 判定（polity / civilization 完整一问）：有管辖范围的政治主体 → `polity`；跨政权的长时段文明整体 → `civilization`。
- 与 place：文明涉及的地域范围是位置，不是文明本身；具体地域只在关系区引用。
- 与 event：一次性发生不是文明整体。
- 与 work / publication：关于文明的著述是凝固文本，不是文明本身。
- “文化”不是 civilization 的 sub_type 或别名；一般概念/多词主张/思想整体按待定对象处理，不建卡。
- `sub_type` 受控值见字段契约 §5.1–5.3；未列出的值非法；不借用其他类型名；不以具体文明名、文化名、朝代名或考古学文化名作为 sub_type。
- 正文条目组与必填/条件/可选口径见 `body-template.md` 的 civilization 段。
- 政体归属关系（polity）、核心地域（place）、文明互动关系（civilization）、前身/继承文明（civilization）、物质文化/作品（work）、记载文献（publication）、形成/延续事件（event）、统治/影响家族（family）、制度机构（institution）只在关系区。
- 类型专有信息不进 frontmatter；frontmatter 只使用公共字段与 `sub_type`。

---

## 通用规则

1. 正文结构以 `body-template.md` 为准；本文各类型下的 YAML 块只作字段提示，不是正文模板。
2. 链接路径使用相对路径，如 `../units/persons/<slug>.md`。
3. `evidence_ref.source_file` 必须写真实存在的来源路径，不得假定固定 `original.md`。
4. 时间、名单、多值等按来源精度保留，不补造。
5. 无 Wikipedia 页面不等于对象不存在；无结果只说明当前未命中。
