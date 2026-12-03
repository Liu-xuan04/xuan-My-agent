# 知识元正文模板 v5.0

> 适用 13 类 KU：person / family / institution / place / building / polity / civilization / work / publication / archive / term / procedure / event。
> 正文采用“内容 + 关系与证据”两段式。字段名是结构占位，值必须来自真实来源；没有来源就不填，不造示例。
> 旧 ideas / concepts / techniques / cases 不再作为 KU 类型；claim 与 structure node 不写成 KU 正文。

---

## 一、通用结构

所有 KU 正文按以下顺序组织：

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

- `## 内容` 保存对象本身的知识：身份、属性、过程、关系语境与来源解释。
- `## 关系与证据` 保存可读的关系与身份入口；正式关系仍以 `relation-index.yml` 与 frontmatter `relations` 镜像为准。
- `## 验证状态` 与 frontmatter 不得冲突。
- `## 参考文献` 必须能对应 `sources` 中的条目与定位。

---

## 二、通用模板

```markdown
## 内容

### 描述

**中文：** <对象定义、范围、来源语境与必要限定。>
**English:** <与中文语义等价的描述，保留同样的限定。>

### 名称

| 字段 | 值 | 证据 |
|---|---|---|
| <名称字段> | <有据值> | S1，<章页/行段/网页位置> |

### 基本信息

| 字段 | 值 | 证据 |
|---|---|---|
| <属性字段> | <有据值与必要限定> | S1，<定位> |

### <类型专有条目组>

| 条目 | 时间/阶段 | 角色/内容 | 关联对象 | 证据 |
|---|---|---|---|---|
| <条目> | <时间或阶段> | <具体内容> | <KU 引用或文字> | S1，<定位> |

### 本章相关内容

<来源中的活动、条件、例外与作者论证；区分来源记载与外部补充。>

## 关系与证据

### 身份与外部链接

| 记录 | 标识/链接 | 状态与范围 |
|---|---|---|
| <权威记录> | <稳定标识与链接> | <身份/版本/馆藏/事实支持范围> |

### 关系记录

| 关系与方向 | 关联知识元 | 语境与证据 |
|---|---|---|
| <正式关系> | <KU 固定路径> | <时间、角色、范围与证据> |

## 验证状态

- **evidence_status**:
- **verification_level**:
- **last_verified**:
- **limits**:

## 参考文献

1. <Chicago 17th citation>
```

---

## 三、类型专有内容提示

以下是各类建议的条目组与字段名。它们规定需要审视的范围，不要求每张卡全部填满；没有来源支持的字段不写，也不要用空占位制造完整。

### person

**sub_type 受控值**：`designer | scholar | artist | engineer | architect | philosopher | explorer | other`。未列出的值非法；`other` 只用于无法归入前七类的有据身份。

**正文条目组（R=必填，C=条件，O=可选）**

- `### 名称`（R）
  - `name_zh`（R）：中文名；与 `title` 一致。
  - `name_en`（R）：英文名；与 `title` 中的英文名指向同一对象。
  - `name_original`（C）：原语姓名及语言。
  - `aliases`（O）：有据异名，逐条；每条附证据。
  - `titles`（O）：称号/头衔，逐条；每条写名称、性质、适用时间、证据；授予者只在关系区。
- `### 基本信息`（R）
  - `gender`（C）。
  - `birth_death`（O）：生卒概要；不得替代 `birth_date` / `death_date`。
  - `birth_date`（C）、`death_date`（C）：ISO 日期或明确精度。
  - `birthplace`（C）、`deathplace`（C）。
  - `nationality`（C）、`cultural_affiliation`（C）。
  - `occupation`（C）：逐条；每条写身份/职业、时期、证据。
  - `period`（C）：历史时期；不得替代精确日期。
- `### 职业与生平履历`（C）
  - 逐条：时间/起止；活动类型；内容；地点；证据。
  - 机构、师承、亲缘、作品关系只在关系区，不在本组手填。
- `### 评价与研究`（O）
  - 评价：评价者、时间、所评方面、内容、出处。
  - 研究文献：题名/作者/年份/相关性/已读状态/证据。

**关系区派生（不手填）**：亲缘、家族归属、教育与师承、任职机构、代表作品、著作、影响/受影响。只在 `## 关系与证据` 的关系记录中出现，不在内容条目组重复。

**值形式**：
- 人名：`中文（英文）`；原文名另列。
- 日期：ISO `YYYY-MM-DD`，或明确精度（`约<年份>`、`<年份>?`、`<年代>`）；只有年份不得补成 1 月 1 日。
- 证据：`[S1，L338]`。
- 未知：`未核` / `未载` / `不适用`；不写 `待补` / `None`。

### family

- 名称：`name_zh`、`name_en`、`name_original`、`aliases`、历史名称（逐条）。
- 基本信息：`family_type`、`origin_place`、`active_period`、`main_regions`。
- 条目组：起源与支系；成员；联姻；称号与继承；赞助；财产与收藏；家族沿革；评价与研究。

### institution

- 名称：`official_name`、`name_zh`、`name_en`、`name_original`、`aliases`。
- 基本信息：`institution_type`、`active_period`、`founded`、`ended`、`functions`、`jurisdiction`、`location`。
- 条目组：上级/隶属机构；负责人；成员；活动与变更；收藏与出版；评价与研究。

### place

- 名称：`name_zh`、`name_en`、`name_original`、`historical_names`、`aliases`。
- 基本信息：`place_type`、`country`、`coordinates`、`spatial_scope`、`administrative_context`。
- 条目组：分期与行政归属；历史角色；空间沿革；相关活动；评价与研究。

### building

- 名称：`name_zh`、`name_en`、`name_original`、`aliases`、`historical_names`。
- 基本信息：`building_type`、`use`、`construction_start`、`construction_end`、`current_status`、`location`。
- 条目组：营建参与者；营建沿革；所有权；管理与使用；内部空间与作品；评价与研究。

### polity

- 名称：`official_name`、`name_zh`、`name_en`、`name_original`、`aliases`。
- 基本信息：`polity_type`、`active_period`、`capital`、`territory`。
- 条目组：统治者与统治结构；前身/继承；与地点、机构、人物、事件的关系；评价与研究。

### civilization

- 名称：`name_zh`、`name_en`、`name_original`、`aliases`。
- 基本信息：`core_region`、`active_period`、`key_features`。
- 条目组：关联政体/地点；前身/继承文明；物质文化与作品；评价与研究。

### work

- 名称：`title_zh`、`title_en`、`title_original`、`aliases`、题名性质。
- 基本信息：`work_type`、`medium`、`material`、`technique`、`subject`、`dimensions`、`format`。
- 条目组：创作者；委托与赞助；创作过程；版本与存世；所有权与流传；保管与存放；视觉特征与图像资产；评价与研究。

### publication

- 名称：`title_zh`、`title_en`、`title_original`、`aliases`。
- 基本信息：`publication_type`、`language`、`publisher`、`publication_place`、`publication_year`、`edition`、`volume_issue`、`pages`、`doi`、`isbn`、`worldcat`、`archive_url`。
- 条目组：作者/编者/译者；内容结构；核心论点；方法；概念贡献；影响；引用；书目边界。

### archive

- 名称：`title_zh`、`title_en`、`title_original`、`aliases`、题名性质。
- 基本信息：`document_type`、`language`、`carrier`、`summary`、`related_entities`。
- 条目组：责任者（作者/编者/译者/抄写者）；通信对象；成文时间与地点；版本；出版（如适用）；保管；刊录与转引；相关研究。

### term

- 名称：`term_zh`、`term_en`、`term_original`、`variants`、`abbreviations`。
- 基本信息：`definition`、`scope_note`、`exclusions`、`period_region`。
- 条目组：分来源释义；历史用法；概念辨析；来源实例；上位/下位/相关术语；评价与研究。

### procedure

- 名称：`name_zh`、`name_en`、`name_original`、`aliases`。
- 基本信息：`purpose`、`conditions`、`scope`、`inputs`、`outputs`、`constraints`。
- 条目组：参与角色；步骤；规则与例外；历史变化；实施案例；示例作品；评价与研究。

### event

- 名称：`name_zh`、`name_en`、`name_original`、`aliases`、名称性质。
- 基本信息：`event_type`、`start_date`、`end_date`、`date_range`、`location`、`description`。
- 条目组：参与者与角色；背景与缘起；经过与阶段；结果与后续；相关对象；不同叙述与研究。

---

## 四、通用规则与易错清单

1. 所有字段值必须有来源支持；没有来源就不写，不用空占位制造“完整”。
2. 多值、多次活动、多个版本分别成条；不把多个事实压成一个合并字段。
3. 时间保留精度：只有年份就不补月日；约年、范围、历法与不确定性照实保留。
4. 分清未知、未查、资料未载、不适用和待补；不把“暂无”写成知识。
5. `## 关系与证据` 是兼容展示；正式关系以 relation index 为准，不能凭正文链接升级。
6. 不写第二段 YAML；不把 claim、structure node 或 cluster 写成 KU 正文。
7. 正文验证状态不得与 frontmatter 冲突；单一身份命中不得写成完整验证。
8. 来源解释、研究分析与待证判断要区分归属；不把作者观点写成已确认事实。
9. 类型专有字段是提示，不是删除白名单；有证据的原字段不能因模板未列而删除。
10. 不因 Wikipedia / Wikidata 无结果删除或否定对象；无结果只能说明当前未命中。
11. `S1`、`S2` 是本卡 `sources` 的顺序编号，不是项目阶段编号。
