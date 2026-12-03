# 知识元类型分类体系（Knowledge Unit Taxonomy）

> 完整定义以 `AGENTS.md` 与 `01-domain/` 为准。类型生命周期、新类型候选和晋升条件详见 `01-domain/taxonomy-registry.md`。

## 文件命名规范

知识元文件命名遵循以下规则（**必须严格遵守**）：

### 命名原则
英文优先、描述性、短横线分隔、目录自洽

### 各类型命名规则

```
# person（人物）：英文姓名转写（小写、短横线）
<firstname-lastname>.md
例：adam-dant.md、charles-joseph-minard.md、jacques-bertin.md

# family（家族）：英文家族名
<english-family-name>.md
规则：有据家族/支系；不以同姓或受雇推定成员；成员通过 relation 指向 person，不写成家族正文的附属条目。

# work（作品）：作品英文名 + 年份后缀（YYYY 或 YYYY-YYYY）
<work-title-dashed>-<year>.md
例：alluvial-valley-mississippi-maps-1944.md、durer-human-proportion-1528.md
规则：所有有日期的作品必须带年份后缀；无日期的抽象作品可省略

# publication（著作）：书名/文章名（无冗余后缀）
<title-dashed>.md
例：durer-four-books-human-proportion.md、semiology-of-graphics.md
规则：目录已标识类型，文件名不得再带 -publication、-book、-article 等冗余后缀。只收已出版、有书目身份的文本。

# archive（文献与档案）：英文题名
<title-dashed>.md
规则：只收未出版档案、手稿、通信、档案系列/馆藏记录；已出版书刊、论文、报告归 publication。原件、抄本、版本、刊录和转引必须分清。

# term（术语）：概念/术语定义
<english-term-dashed>.md
例：choropleth-map.md、information-visualization.md、data-ink-ratio.md
规则：抽象概念、通用类别名、理论标签。回答"这个术语是什么意思"。
与 procedure 的区别：term 描述"是什么"，procedure 描述"怎么做"。

# procedure（规程）：具体操作方法
<english-gerund-dashed>.md
例：choropleth-mapping.md、wood-engraving.md、transparent-paper-superimposition.md
规则：文件名优先使用动词/动作形式（mapping 非 map, engraving 非 engrave）。
包含明确操作步骤的技术方法。抽象类别名归入 term。

# event（事件）：单一历史发生项
<event-description-dashed>.md
例：1854-broad-street-cholera-outbreak.md、hull-house-mapping-project-1895.md
规则：含日期的前置；可定位到特定时间、地点、参与者。
大型历史过程/运动谱系/案例组 → topic/theme/cluster。

# institution（机构）：组织实体
<english-name-dashed>.md
例：british-library.md、metropolitan-museum-of-art.md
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
例：london.md
规则：只收自然地理与空间位置；国家、政权、文明归 polity / civilization；建筑归 building。
不得与上级地点重复（如已有 london.md，不得新建 london-city.md）

# building（建筑）：英文建筑名
<english-building-name>.md
规则：人工建造的建筑物/构筑物（建筑、桥梁、塔、纪念碑等）。区别于 place（自然地理/空间位置）、institution（组织）与 work（其他作品/实物）。
```

### 命名禁忌（必须遵守）

```
1. 禁止使用 doc-id 前缀
   ❌ 2019-rendgen-charles-joseph-minard.md
   ✅ charles-joseph-minard.md

2. 禁止在 publications 目录使用 -publication 后缀
   ❌ hooke-micrographia-publication.md
   ✅ hooke-micrographia.md

3. 禁止使用中文拼音
   ❌ zhongguo.md、RendgenSandra.md

4. 禁止使用空格（用短横线 - 代替）
   ❌ Charles Joseph Minard.md
   ✅ charles-joseph-minard.md

5. 禁止使用特殊字符（只允许 a-z、0-9、连字符 -）
   ❌ 亚伯拉罕·林肯.md、data-vis.md

6. 禁止 type 值使用复数形式
   ❌ type: persons / works / techniques
   ✅ type: person / work / procedure

7. 禁止在 works 目录的文件名中包含 -work/-product 后缀
   （目录已表明类型）

8. 禁止在 procedures 目录的文件名中包含 -procedure/-method 后缀
   （目录已表明类型；动作型名称应优先使用 gerund，如 `choropleth-mapping.md`）

9. 禁止在 places 目录的文件名中包含 -place/-location 后缀
   （目录已表明类型）
```

### 同名区分规则

当同一概念出现在多个类型目录时，按以下规则区分：

| 类型组合 | 规则 | 示例 |
|---------|------|------|
| term + procedure 同名 | 从对象本体区分：术语名保留 noun，操作过程用 action/gerund | `choropleth-map.md` (term) + `choropleth-mapping.md` (procedure) |
| term + place 同名 | place 用全地名或历史名消歧 | `paris.md` (place) |
| 同一 type 内同名 | 必须为不同实体 | `copper-engraving.md` (19c报纸) vs `copperplate-engraving.md` (早期科学) |

### 年份后缀规则（works/events）

```
强制添加年份后缀：
  ✅ minard-napoleon-march-1869.md
  ✅ nightingale-rose-diagram-1858.md
  ✅ cholera-epidemics-coverage-1849-1854.md

可省略年份（仅限无具体日期的抽象作品）：
  ✅ graphic-method.md（无具体年代）
  ✅ forma-urbis-romae.md（古代作品无确切日期）

年份格式：
  - 精确年份：-1858
  - 年代范围：-1849-1854（不超过4位数字则用连字符分隔）
  - 世纪描述：19th-century-national-statistics-movement.md（用序数词非数字）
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

```yaml
sub_type: designer | scholar | artist | engineer | architect | philosopher | explorer | other
name_en: <标准英文名>
birth_death: <生卒年>
nationality: <国籍/文化背景>
period: <所属历史时期>
domain: [<专业领域>]
major_contributions:
  - <主要贡献1>
  - <主要贡献2>
key_works: [<代表作品链接>]
key_publications: [<代表著作链接>]
influences: [<影响了谁>]
influenced_by: [<受谁影响>]
```

---

## 家族（Family）

> 字段为 Step 1 占位，Step 2 再定稿；只写来源支持的字段，不留空占位。

```yaml
sub_type: lineage | branch | other
name_en: <标准英文名>
name_original: <原语言名>
language_original: <ISO 639-1>
origin_place: <起源地点>
active_period: <最早有据活动—终止时间>
main_regions: []
branches: []
members: []
marriages: []
titles_inheritance: []
patronage: []
property_collections: []
history: []
```

> 家族是亲缘/联姻群体，不是 institution。成员通过 relation 指向 person；家族财产、收藏与个人财产分开；同姓或受雇不自动证明成员身份。

---

## Institution（机构）

```yaml
sub_type: museum | library | archive | school | university | publisher | newspaper | research_institute | government_agency | other
name_en: <标准英文名>
name_original: <原语言名>
language_original: <ISO 639-1>
name_zh: <中文名>
location: <国家/城市>
period_active: <存续时期>
associated_persons: []
associated_works: []
associated_publications: []
```

---

## Term（术语）

```yaml
sub_type: concept_name | design_principle | theoretical_framework | methodology | classification | other
name_en: <标准英文名>
term_original: <原文术语>
term_original_language: <ISO 639-1>
term_zh: <中文学术译名>
academic_translation_status: confirmed | provisional | disputed | machine_suggested
proposed_by:
  - ../units/persons/<person-id>.md
definition: >
  <核心定义（可多行）>
domain: [<适用领域>]
related_terms: [<相关术语>]
```

---

## Procedure（规程）

```yaml
sub_type: manufacturing | design_method | process | workflow | analytical_method | other
name_en: <英文名（优先使用 gerund 形式）>
period_developed: <发展时期>
developed_by: [<发明者>]
materials_used: [<所需材料/工具>]
process_steps:
  - step: 1
    description: <步骤描述>
    tools: [<所需工具>]
significance: <技术意义>
predecessor_procedures: [<前身工艺>]
successor_procedures: [<后续/替代工艺>]
```

---

## Event（事件）

```yaml
sub_type: historical_occurrence | movement | exhibition | discovery | experiment | other
name_en: <标准英文名>
date_range: <时间范围或精确日期>
location:
  - <地点描述>
key_participants:
  - ../units/persons/<person-id>.md
cause: >
  <起因/背景（可多行）>
process: >
  <过程要点（可多行）>
outcome: >
  <结果/影响（可多行）>
```

---

## 作品（Work）

> 注意：works 的 `## 核心内容` **不使用 yaml code block**，而是用**粗体键值对列表**：

```markdown
## 核心内容

- **name_en**: <英文名>
- **creator**: [<创作者链接>]
- **date**: <年代/时期>
- **material_medium**: <材料/媒介>
- **dimensions**: <尺寸（如适用）>
- **current_location**: <现存位置>
- **cultural_context**: <文化背景>
- **academic_significance**:
  - <学术意义要点1>
  - <学术意义要点2>
- **design_analysis**: <设计分析要点>
```

---

## 著作（Publication）

```yaml
sub_type: monograph | journal_article | manifesto | report | textbook | edited_volume
name_en: <标准英文书名/文章名>
author:
  - ../units/persons/<author-id>.md
year: <出版年>
publisher: <出版机构>
language: <原始语言>
doi: <DOI（如有）>
isbn: <ISBN（书籍）>
journal: <期刊名（论文）>
volume_issue: <卷期>
pages: <页码>
core_arguments:
  - <核心论点1>
  - <核心论点2>
methodology: <研究方法>
key_concepts_introduced:
  - <本著作首次提出/定义的概念>
impact: >
  <学界影响（可多行）>
citation_count: <引用数（来自 Google Scholar）>
related_ku:
  - ../units/<type>/<name>.md
apa_citation: >
  <完整 APA 7th 格式引用字符串>
chicago_citation: >
  <完整 Chicago 17th 格式引用字符串>
```

---

## 文献与档案（Archive）

> 字段为 Step 1 占位，Step 2 再定稿；只写来源支持的字段，不留空占位。

```yaml
sub_type: manuscript | correspondence | archival_series | collection_record | other
name_en: <English title>
title_original: <原题名>
language: <语言>
carrier: <载体>
creator: []
recipients: []
date_created: <成文时间>
place_created: <成文地点>
version: <原件/抄本/版本>
custodian: <保管机构>
collection: <档案系列/馆藏>
call_number: <索书号>
volume_folio: <卷册/叶码/页码>
transcription_status: <原件/抄本/刊录/转引>
published_in: <刊录文献（如适用）>
related_studies: []
```

> archive 只收未出版/档案性文献；已出版书刊、论文、报告归 publication。原件、抄本、版本、刊录和转引必须分清；读刊引不等于读手稿。

---

## 地点（Place）

```yaml
sub_type: archaeological_site | city | geographical_region | other
name_en: <标准英文名>
location_coords: <地理位置（国家/地区）>
period_active: <活跃/存续时期>
associated_persons: []
associated_cases: []
academic_significance: >
  <学术意义（可多行）>
```

> 注意：places 的 yaml block **内仍保留 sources 字段**（因为 places 通常没有独立的引用文献）。

---

## 建筑（Building）

> 字段为 Step 1 占位，Step 2 再定稿；只写来源支持的字段，不留空占位。

```yaml
sub_type: architectural_work | bridge | tower | monument | other
name_en: <标准英文名>
name_original: <原语言名>
language_original: <ISO 639-1>
location:
  - <地点/坐标>
architect: []
completed_year: <建成/存续时期>
style: <风格/类型>
materials: []
dimensions: <尺度/规模>
current_status: <现存/毁坏/遗址>
associated_institutions: []
associated_events: []
image_assets: []
```

> 建筑是人工建造的实体结构与空间形态；自然地点归 `place`，组织归 `institution`，其他作品/实物归 `work`。建筑落成、毁坏等发生项归 `event`。

---

## 政治实体（Polity）

> 字段为 Step 1 占位，Step 2 再定稿；只写来源支持的字段，不留空占位。

```yaml
sub_type: state | empire | kingdom | dynasty | city_state | other
name_en: <标准英文名>
name_original: <原语言名>
language_original: <ISO 639-1>
period_active: <存续时期>
capital: <首都/统治中心>
territory: <疆域范围（文字描述）>
ruling_persons: []
associated_places: []
associated_events: []
predecessor_polities: []
successor_polities: []
```

> `place` 只收自然地理与空间位置；国家、政权、文明不写入 `places/`。疆域与地理位置用字段或 relation 表达，不另建一份 place KU。

---

## 文明（Civilization）

> 字段为 Step 1 占位，Step 2 再定稿；只写来源支持的字段，不留空占位。

```yaml
name_en: <标准英文名>
name_original: <原语言名>
language_original: <ISO 639-1>
period_active: <存续时期>
core_region: <核心区域>
associated_polities: []
associated_places: []
key_features: []
predecessor_civilizations: []
successor_civilizations: []
```

> 文明与政治实体分开建档：文明是文化/文明共同体，polity 是具体政权。一个对象以主要身份归类，另一面用 relation 表达，不复制 KU。
> “文明”作为一般概念归 `term`；具体文明共同体归 `civilization`。

---

## 通用规则

1. **`## 核心内容` 中的 yaml block 不包含 sources 字段**（sources 在 frontmatter 的 `sources:` 字段中声明）
2. **yaml block 中的链接路径**使用相对路径，如 `../units/persons/adam-dant.md`
3. **`evidence_ref.source_file` 字段**（推荐）：记录 `02-sources/<doc-id>/...` 下真实存在的来源文件；不得假定固定 `original.md` 路径
4. **多行文本**在 yaml 中使用 `>` 或 `|` 折叠标量
5. **列表项**在 yaml 中使用 `-` 前缀
6. **validation 状态**：对于无 Wikipedia 页面的主题，使用 `[UNVERIFIED (no wiki page)]`
