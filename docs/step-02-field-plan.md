# Step 2 字段计划：共用字段、来源结构与正文骨架

- 状态：共用字段已落盘；类型专有字段逐类待定；不填写任何知识内容。
- 范围：只定 13 类 KU 的字段结构与正文骨架；真实文献在 Step 3 用工作流验证。
- 依据：
  - 现有 `.agents/skills/01-intake/ingest/references/knowledge-unit-field-contract.md` v2.0
  - 现有 `.agents/skills/01-intake/ingest/references/body-template.md` v4.0
  - `知识元分析/INFO-KU/知识元内容与字段详细说明.md`
  - `知识元分析/PNP-KU/按类型/00-通用规则与元数据.md`
  - `知识元分析/PNP-KU/knowledge-unit-writing-guide.md`

---

## 一、现有模型

### 1.1 机械必填 12 项

`title`、`name_en`、`type`、`sources`、`created`、`updated`、`confidence`、`consensus`、`source_count`、`last_verified`、`review_due`、`version`。

问题：

- 新建 KU 往往没有真实 `last_verified`、`review_due`，强制必填会逼出假日期。
- `confidence` / `consensus` 在证据不足时只能填默认值，容易把“未验证”伪装成“已判断”。
- `source_count` 可以从 `sources` 派生，不必人工维护。
- 与系统自己的“状态诚实”原则冲突。

### 1.2 现有正文六段

`## 描述`、`## 核心内容`、`## 在层级体系中的位置`、`## 相关知识元`、`## 验证状态`、`## 参考文献`。

问题：

- `## 核心内容` 是一大段，缺少“名称 / 基本信息 / 分条属性”的稳定位置。
- 证据只能写在 `## 参考文献`，难以逐条绑定到具体事实。
- 中英文描述没有固定双语位置。

### 1.3 现有类型专有字段

见 `knowledge-unit-field-contract.md` 第五节；13 类各有一组“优先字段”，但字段名存在别名和不一致（见第四节）。

---

## 二、两份分析文档的模型

### 2.1 PNP 的最小元数据（7 项）

`title`、`name_en`、`type`、`evidence_status`、`sources`、`created`、`updated`。

其余按实际情况启用：`sub_type`、`tags`、`confidence`、`consensus`、`verification_level`、`last_verified`、`review_due`、`source_count`、`version`、层级字段、relations。

### 2.2 PNP 的来源结构

```yaml
sources:
  - citation: "<来源书目>"
    location: "<章节 / 印刷页 / PDF 页 / 行段 / 网页小节>"
    sentence_summary: "<支持本卡事实的句意摘要>"
    original_quotes:          # 仅有原书直接出处时启用
      - source_span: "<摘录定位>"
        text: "<原语言摘录>"
    evidence_ref:
      doc_id: "<来源标识>"
      source_file: "<实际来源路径>"
      source_span: "<行段 / 印刷页 / PDF 页>"
```

### 2.3 PNP 的正文骨架

```text
## 内容
### 描述（中文 / English）
### 名称
### 基本信息
### 按类型选用的条目组
### 本章相关内容
## 关系与证据
### 身份与外部链接
### 关系记录
```

---

## 三、建议的共用字段

### 3.1 建议必填 7 项

```yaml
title: <中文名（English Name）>
name_en: <English Name>
type: person | family | institution | place | building | polity | civilization | work | publication | archive | term | procedure | event
evidence_status: unverified | source_backed | partially_verified | externally_verified | model_supported
sources: [<source-record>]
created: YYYY-MM-DD
updated: YYYY-MM-DD
```

### 3.2 条件字段

只在有真实内容时写入，不用空占位凑完整：

```yaml
sub_type:
tags: []
confidence: low | medium | high
consensus: tentative | disputed | confirmed
verification_level: L1 | L2 | L3 | L4 | L5 | L6 | L7
last_verified: YYYY-MM-DD
review_due: YYYY-MM-DD
source_count: <派生值>
version: <可选>
primary_domain:
secondary_domains: []
primary_dimension:
secondary_dimensions: []
primary_theme:
secondary_themes: []
role_in_theme:
topic_memberships: []
hierarchy_scope_note:
relations: []
weak_associations: []
```

### 3.3 来源记录（建议在现状上扩展）

保留现有 `citation`、`location`、`evidence_ref`，新增可选：

- `sentence_summary`
- `original_quotes[].source_span`
- `original_quotes[].text`
- `evidence_ref.source_span`

不要求每条来源都填 `original_quotes`；没有原书直接出处时不要造空引文。

### 3.4 正文骨架（建议采用 PNP 两段式）

```text
## 内容
### 描述（中文 / English）
### 名称
### 基本信息
### <类型专有条目组>
### 本章相关内容
## 关系与证据
### 身份与外部链接
### 关系记录
## 验证状态
## 参考文献
```

保留 `## 验证状态` 与 `## 参考文献`，因为现有验证契约和引用规则依赖它们。

---

## 四、字段命名冲突与建议

| 概念 | 现有/分析中的写法 | 建议 | 说明 |
|---|---|---|---|
| 活动/存续时期 | `active_period` / `period_active` | 统一用 `active_period`，`period_active` 作为历史别名 | institution、family、polity、civilization、building |
| 生卒 | `birth_death` / `birth_date` + `death_date` | 保留 `birth_death` 概要，新增可选 `birth_date`、`death_date` | 不丢旧字段；新卡可细分 |
| 媒介 | `medium` / `material_medium` | 统一用 `medium`，`material_medium` 作别名 | work |
| 步骤 | `steps` / `process_steps` | 统一用 `process_steps`，`steps` 作别名 | procedure |
| 事件日期 | `date` / `date_range` | 统一用 `date_range`，`date` 作别名 | event |
| 参与者 | `participants` / `key_participants` | 统一用 `participants`，`key_participants` 作别名 | event |
| 结果 | `result` / `outcome` | 统一用 `result`，`outcome` 作别名 | event |
| 专业领域 | `domain` / `primary_domain` | 保留两个：`domain` 是专业领域，`primary_domain` 是层级归属 | person / term |
| 原题名 | `title_original` / `name_original` | 文本类用 `title_original`，人名/机构/地名/家族用 `name_original` | 按对象身份区分 |

别名只用于读取历史数据，不在新卡里重复写两套。

---

## 五、13 类字段矩阵（只列分组，不定内容）

| 类型 | 字段分组 |
|---|---|
| `person` | 名称与身份；称号；基本信息（性别、生卒、出生/去世地、国籍/文化归属）；身份与职业；亲缘；家族归属；教育与师承；履历；作品；评价与研究 |
| `family` | 名称；基本信息（性质、起源地、活动期、主要地域）；起源与支系；成员；联姻；称号与继承；赞助；财产与收藏；沿革；评价与研究 |
| `institution` | 名称；基本信息（性质、成立/终止、职能、管辖）；地点；创设与组织；负责人；成员；活动与变更；赞助与收藏；评价与研究 |
| `place` | 名称；基本信息（性质、位置、坐标、空间范围）；分期与行政归属；历史角色；空间沿革；相关活动；评价与研究 |
| `building` | 名称；基本信息（类型、用途、建造起止、现存状态）；营建参与者；营建沿革；所有权；管理与使用；内部空间与作品 |
| `polity` | 名称；基本信息（政体类型、存续期、都城、疆域）；统治与组织；前身/继承；与人物、地点、机构、事件的关系；评价与研究 |
| `civilization` | 名称；基本信息（核心区域、存续期、主要特征）；关联政体/地点；前身/继承；物质文化与作品；评价与研究 |
| `work` | 题名；基本信息（类型、媒介、材质、技法、主题）；尺寸；创作者；委托与赞助；创作过程；版本与存世；所有权与流传；保管与存放；评价与研究 |
| `publication` | 出版类型；题名；责任者；出版项（出版者/地/年/版次）；语言；卷期页；DOI/ISBN/WorldCat；内容结构；核心论点；方法；概念贡献；影响；引用；书目边界 |
| `archive` | 题名；基本信息（文献类型、语言、载体、摘要）；责任者；通信对象；成文时间/地点；版本；出版（如适用）；保管；刊录与转引；相关研究 |
| `term` | 名称与词形；定义；适用范围与边界；释义史；概念辨析；来源实例；评价与研究 |
| `procedure` | 名称；目的与适用条件；输入/输出；参与角色；步骤；规则与例外；历史变化；实施案例；评价与研究 |
| `event` | 名称；基本信息（性质、起止、地点）；参与者与角色；背景与缘起；经过；结果与后续；相关对象；不同叙述与研究 |

字段的“必填/条件/可选”在逐类调试时再定；本表只保证分组不遗漏。

---

## 六、待你决定

1. 共用必填字段采用哪种口径？
   - A. 精简 7 项（推荐）：`title`、`name_en`、`type`、`evidence_status`、`sources`、`created`、`updated`。
   - B. 折中 9 项：在 A 上增加 `confidence`、`consensus`。
   - C. 维持现状 12 项：保留 `last_verified`、`review_due`、`version`、`source_count`。
2. 来源记录是否增加 `sentence_summary` 与 `original_quotes`？
3. 正文是否采用 PNP 的“内容 + 关系与证据”两段式？

确认后我再改 `knowledge-unit-field-contract.md`、`body-template.md`、`audit_repo.py` 与相关测试；仍然不填任何真实内容。

---

## 七、决策结果（2026-12-03）

用户确认：

1. **共用必填字段采用精简 7 项**：`title`、`name_en`、`type`、`evidence_status`、`sources`、`created`、`updated`。
2. **来源记录增加** `sentence_summary`、`original_quotes` 与 `evidence_ref.source_span`，均为可选。
3. **正文采用 PNP 两段式**：`## 内容` + `## 关系与证据`，后接 `## 验证状态` 与 `## 参考文献`。

已落盘：

- `knowledge-unit-field-contract.md`：必填 7 项、条件字段、来源结构、正文边界、状态诚实。
- `body-template.md` v5.0：两段式通用模板 + 13 类条目组提示。
- `scripts/audit_repo.py`：`REQUIRED_FIELDS` 改为 7 项，`verification_level` 仅在 `consensus` 为 `confirmed/disputed` 时要求。

未做：

- 类型专有字段的逐类定稿（下一步）。
- `pytest` 未运行：当前机器没有可用 Python 解释器。
- 未创建任何知识元实例或示例内容。

---

## 八、逐类进度

调试顺序：person → work → publication/archive → procedure → term → place → institution → event → family → building → polity → civilization。

| # | 类型 | 状态 | 文档 |
|---|---|---|---|
| 1 | person | 已定稿 | [step-02-person.md](step-02-person.md) |
| 2 | work | 已定稿 | [step-02-work.md](step-02-work.md) |
| 3a | publication | 已定稿 | [step-02-publication-archive.md](step-02-publication-archive.md) |
| 3b | archive | 已定稿 | [step-02-publication-archive.md](step-02-publication-archive.md) |
| 4 | procedure | 已定稿 | [step-02-procedure.md](step-02-procedure.md) |
| 5 | term | 已定稿 | [step-02-term.md](step-02-term.md) |
| 6 | place | 已定稿 | [step-02-place.md](step-02-place.md) |
| 7 | institution | 已定稿 | [step-02-institution.md](step-02-institution.md) |
| 8 | event | 已定稿 | [step-02-event.md](step-02-event.md) |
| 9 | family | 已定稿 | [step-02-family.md](step-02-family.md) |
| 10 | building | 已定稿 | [step-02-building.md](step-02-building.md) |
| 11 | polity | 已定稿 | [step-02-polity.md](step-02-polity.md) |
| 12 | civilization | 已定稿 | [step-02-civilization.md](step-02-civilization.md) |

## 九、sub_type 权威

- `sub_type` 受控值、定义与通用划分规则只在 `knowledge-unit-field-contract.md` §5.1–5.3 定义。
- `body-template.md` 与 `taxonomy.md` 只描述正文条目组/类型边界，不重复 sub_type 清单。
- 具体技法名称归 `term`；`procedure` 的 sub_type 只分类操作种类，不编码具体技法名。
- `term` 不再包含 `concept`；一般概念/多词主张/思想整体登记为待定对象，不新增类型。
- 三套现有风格：`procedure` 是操作种类轴，`term` 是命名术语种类轴，`place` 是空间对象种类轴。它们不需要强行统一成同名/同风格；只要求每类内部单轴、可界定、无跨类借名。
- `procedure` 的 `manufacturing` 定义为“制造/生产类操作”，不是行业主题；`term` 已无 `concept`；`place` 按空间对象种类。三套现有值保留，不需要改名。

## 十、第二步完成

- 12 类全部定稿。
- 全部接口闭合清单见 [step-02-interface-closeout.md](step-02-interface-closeout.md)。
- 独立判定顺序见 [step-02-judgment-order.md](step-02-judgment-order.md)。
- 遗留项与停止点见 [step-02-closeout.md](step-02-closeout.md)。
