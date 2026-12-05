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

**sub_type 受控值**：`painting | print | poster | calendar_poster | map | diagram | book_illustration | design_object | sculpture | photograph | other`。未列出的值非法。

- `painting`：绘画作品。
- `print`：版画或印刷图像（不含广告海报/月份牌）。
- `poster`：海报/广告招贴（不含月份牌）。
- `calendar_poster`：月份牌广告画。
- `map`：地图。
- `diagram`：图表/图解/信息图。
- `book_illustration`：书籍插图。
- `design_object`：设计对象/实物（器物、家具、纺织品等）。
- `sculpture`：雕塑。
- `photograph`：摄影作品。
- `other`：无法归入以上类别的有据作品。

**正文条目组（R=必填，C=条件，O=可选）**

- `### 题名`（R）
  - `title_zh`（R）：中文题名；与 `title` 一致。
  - `title_en`（R）：英文题名；与 `title` 中的英文名指向同一对象。
  - `title_original`（C）：原题名及语言。
  - `aliases`（O）：有据别题，逐条附证据。
  - `title_nature`（C）：原题/后拟/描述性暂题。
- `### 基本信息`（R）
  - `work_type`（C）：作品类型；与 `sub_type` 不重复时使用。
  - `medium`（C）：媒介。
  - `material`（C）：材质。
  - `technique`（C）：技法。
  - `subject`（C）：主题/题材。
  - `format`（C）：形制/版式/载体组织。
  - `date`（C）：逐条；每条写日期或明确精度、事件性质（创作/完成/发表等）、证据。
  - `year`（O）：年份概要；不得替代 `date` 的具体事件。
  - `dimensions`（C）：逐条；每条写数值、单位、测量对象（画面/载体/带框等）、证据。
  - `description`（C）：对象外观与内容的可核查描述。
- `### 版本与存世`（C）
  - 逐条：版本/版次/复制性质；完成状态；存世状态及观察日期；证据。
  - 与其他 work KU 的版本关系只在关系区。
- `### 视觉特征与图像资产`（C）
  - `visual_features`（C）：画面构成、图例、符号、布局等可观察特征。
  - `image_assets`（C）：真实图像文件/可引用链接、图注、版本、来源；没有资产不造路径。
- `### 评价与研究`（O）
  - 评价：评价者、时间、所评方面、内容、出处。
  - 研究文献：题名/作者/年份/相关性/已读状态/证据。

**关系区派生（不手填）**：创作者、委托/赞助、收藏/保管机构、所有权与流传、当前/历史存放地点、创作地点、原定安置地、版本关系、相关事件。只在 `## 关系与证据` 的关系记录中出现，不在内容条目组重复。

**值形式**：
- 题名：`中文（英文）`；原题名另列。
- 日期：ISO `YYYY-MM-DD`，或 `约<年份>`、`<年份>?`、`<年代>`；只有年份不得补成 1 月 1 日。
- 尺寸：`<数值> <单位>（<测量对象>）`；多个测量对象分条。
- 证据：`[S1，L338]`。
- 未知：`未核` / `未载` / `不适用`；不写 `待补` / `None`。

### publication

**判定**：对象已正式出版发行（有出版者、出版地、出版年并进入公开书目流通）归 `publication`；未出版/档案性文献归 `archive`。判定依据是对象本身是否“已刊行”，不是它是否被引用、刊录或转引。

**sub_type 受控值**：`book | edited_volume | book_chapter | journal_article | report | textbook | manifesto | other`。未列出的值非法。

- `book`：专著/单行本。
- `edited_volume`：编者卷/论文集。
- `book_chapter`：书中章节。
- `journal_article`：期刊论文。
- `report`：报告/研究报告。
- `textbook`：教材。
- `manifesto`：宣言/小册子。
- `other`：无法归入以上类别的有据出版物。

**正文条目组（R=必填，C=条件，O=可选）**

- `### 题名`（R）
  - `title_zh`（R）：中文题名；与 `title` 一致。
  - `title_en`（R）：英文题名；与 `title` 中的英文名指向同一对象。
  - `title_original`（C）：原题名及语言。
  - `aliases`（O）：有据别题，逐条附证据。
- `### 出版信息`（R）
  - `publication_type`（C）：出版类型；不与 `sub_type` 重复时使用。
  - `language`（C）：出版物语言，不等于知识元撰写语言。
  - `publisher`（C）：出版者名称（著录字符串）；出版者作为机构 KU 的关联只在关系区。
  - `publication_place`（C）：出版地，绑定具体版本。
  - `publication_year`（C）：出版年份或系列时段；逐条区分版次。
  - `edition`（C）：版次/系列层与单卷层身份。
  - `volume_issue`（C）：卷、期、年度著录。
  - `pages`（C）：页码/图版数及单位；系列不强行给单一页数。
  - `doi`、`isbn`、`worldcat`、`archive_url`（C）：只填确有标识；无标识不补造。
- `### 内容与方法`（C）
  - `contents`（C）：内容结构、章节或所含图版。
  - `core_arguments`（C）：作者明确论点；图集不必虚构总论点。
  - `methodology`（C）：研究/编制/图形表达方法；注明作者自述或读者分析。
  - `key_concepts_introduced`（C）：来源可证明的概念贡献；相关术语不等于首次提出。
- `### 影响与引用`（O）
  - `impact`（O）：接收、传播与研究影响，保留具名证言及时间。
  - `citation_count`（O）：指定平台、日期、口径下的引用数。
- `### 评价与研究`（O）
  - 评价：评价者、时间、所评方面、内容、出处。
  - 研究文献：题名/作者/年份/相关性/已读状态/证据。

**关系区派生（不手填）**：作者、编者、译者、出版者机构、相关作品/知识元（`related_ku`）、引用关系。只在 `## 关系与证据` 的关系记录中出现，不在内容条目组重复。

**值形式**：
- 题名：`中文（英文）`；原题名另列。
- 日期：ISO `YYYY-MM-DD`，或 `约<年份>`、`<年份>?`、`<年代>`；只有年份不得补成 1 月 1 日。
- 证据：`[S1，L338]`。
- 未知：`未核` / `未载` / `不适用`；不写 `待补` / `None`。

### archive

**判定**：对象未出版/属档案性文献（手稿、通信、档案系列、馆藏记录）归 `archive`；即使内容后来被刊录，对象本身仍不是 `publication`。读刊录/转引不等于读到原件。

**sub_type 受控值**：`manuscript | correspondence | archival_series | collection_record | other`。未列出的值非法。

- `manuscript`：手稿。
- `correspondence`：通信/信函。
- `archival_series`：档案系列/卷宗。
- `collection_record`：馆藏/编目记录。
- `other`：无法归入以上类别的有据档案性文献。

**正文条目组（R=必填，C=条件，O=可选）**

- `### 题名`（R）
  - `title_zh`（R）：中文题名；未刊文献可用描述性题名；与 `title` 一致。
  - `title_en`（R）：英文题名；书信/未刊文献可用双语描述性题名。
  - `title_original`（C）：原题名及语言。
  - `aliases`（O）：有据别题，逐条附证据。
  - `title_nature`（C）：原题/自拟题。
- `### 基本信息`（R）
  - `document_type`（C）：文献类型；不与 `sub_type` 重复时使用。
  - `language`（C）：语言。
  - `carrier`（C）：载体。
  - `summary`（C）：内容摘要与涉及对象；对象实体引用只在关系区。
- `### 成文`（C）
  - `date_created`（C）：成文时间；逐条区分成文/签署/寄发。
  - `place_created`（C）：成文/寄发地点。
- `### 版本与保管`（C）
  - `version`（C）：原件/抄本/版本/版次；与其他版本关系只在关系区。
  - `custodian`（C）：保管机构名称（著录字符串）；机构 KU 关联只在关系区。
  - `collection`（C）：档案系列/馆藏。
  - `call_number`（C）：索书号/档号。
  - `volume_folio`（C）：卷册/叶码/页码。
- `### 刊录与转引`（C）
  - `transcription_status`（C）：原件/抄本/刊录/转引。
  - `published_in`（C）：刊录文献引用；刊录不等于读到原件。
- `### 评价与研究`（O）
  - 研究文献：题名/作者/年份/相关性/已读状态/证据。

**关系区派生（不手填）**：责任者（作者/编者/译者/抄写者）、通信对象（发信人/收信人/抄送人）、保管机构、相关实体、相关研究文献。只在 `## 关系与证据` 的关系记录中出现，不在内容条目组重复。

**值形式**：
- 题名：`中文（英文）`；原题名另列。
- 日期：ISO `YYYY-MM-DD`，或 `约<年份>`、`<年份>?`、`<年代>`；只有年份不得补成 1 月 1 日。
- 证据：`[S1，L338]`。
- 未知：`未核` / `未载` / `不适用`；不写 `待补` / `None`。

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
