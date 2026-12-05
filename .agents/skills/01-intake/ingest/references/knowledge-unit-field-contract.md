# Knowledge Unit 字段与存储契约 v2.0

本文件是 `04-knowledge/units/**/*.md` 的唯一字段与 frontmatter 存储权威。13 类 KU 为 `person`、`family`、`institution`、`place`、`building`、`polity`、`civilization`、`work`、`publication`、`archive`、`term`、`procedure`、`event`；structure node、claim 和 Cluster 不使用 KU `type`。

## 一、机械必需字段

以下 7 项与 `scripts/audit_repo.py` 的 `REQUIRED_FIELDS` 一致，缺失属于结构错误：

```yaml
title: 中文名（English Name）
name_en: English Name
type: person | family | institution | place | building | polity | civilization | work | publication | archive | term | procedure | event
evidence_status: unverified | source_backed | partially_verified | externally_verified | model_supported
sources:
  - <source-record>
created: YYYY-MM-DD
updated: YYYY-MM-DD
```

`confidence`、`consensus`、`verification_level`、`last_verified`、`review_due`、`source_count`、`version` 是条件字段：

- 只有真实判断或真实事件发生后才写，不用默认值填充。
- `verification_level` 仅在 `consensus` 为 `confirmed` 或 `disputed` 时要求存在；`tentative` 或未写 `consensus` 时不强制。
- `source_count` 由 `sources` 去重派生，不人工猜测。

`primary_domain`、`primary_dimension`、`primary_theme` 与 `topic_memberships` 是五级层级的目标字段，但历史未回填属于研究债务，不冒充 P0 schema error。

## 二、可选字段组

可选字段只在有真实内容时写入；不得用空占位制造“完整”。空数组在 schema 明确允许集合值时合法。

```yaml
sub_type:
tags: []
disambiguation:
doc_id:

name_original:
language_original:
script_original:
name_latinized:
name_ascii:
name_zh:
aliases: []
authority_sources: []
translation_status:
translation_note:

confidence: low | medium | high
consensus: tentative | disputed | confirmed
verification_level: L1 | L2 | L3 | L4 | L5 | L6 | L7
verification_methods: []
last_verified: YYYY-MM-DD
review_due: YYYY-MM-DD
source_count: <由 sources 去重派生>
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
related: []              # 只作历史兼容，不是正式 relation 权威
conflicts: []            # 只作历史兼容；现行冲突记录在 work package
```

层级值与 membership role 见 `hierarchy-field.md`；正式 relation 类型见 `relation-types.md`。验证状态的晋级与写回只遵循 `.agents/skills/03-verification/verify/SKILL.md`，本文件不建立第二套状态裁决。

## 三、来源结构

`sources` 是来源绑定列表。若写 `source_count`，必须等于实际去重后绑定的条目数，不使用增量猜测：

```yaml
sources:
  - citation: "Chicago 17th 可引用条目"
    location: "chapter / page / figure / source span"
    sentence_summary: "该来源支持本卡事实的句意摘要（可选）"
    original_quotes:            # 仅有原书直接出处时启用
      - source_span: "这条摘录的实际行段"
        text: |-
          <原语言摘录；保持真实句界与断行>
    evidence_ref:
      doc_id: "<doc-id>"
      source_file: "02-sources/<doc-id>/<source-file>"
      chapter_id: "<chapter-id>"
      chunk_id: null
      source_span: "行段 / 印刷页 / PDF 页（可选）"
```

- `evidence_ref.doc_id` 必须对应真实来源目录。
- `evidence_ref.source_file` 只能写真实存在的仓库路径，不得假设固定 `original.md`。
- 无法精确定位时不写伪路径，使用 `source_file_status: needs_precise_source_file` 并记录原因。
- citation 格式见 `citation.md`；文件路径不是来源主标识。

**已有对象追加来源（existing_target / no_delta）**：

- 同一对象在新来源中再次出现时，不新建 KU；候选记 `knowledge_match.status: existing_target`，目标写入 `target_refs`。
- 来源身份以 `(doc_id, source_file)` 去重；同一来源的不同行段不重复增加 `source_count`。
- 若新来源身份不在现有 `sources` 中，向已有 KU 追加一条 source record（citation、location、sentence_summary、evidence_ref），并重新计算 `source_count`；不覆盖、不删除原来源。
- 若新来源身份已存在，不追加、`source_count` 不变；`no_delta` 只表示知识增量无变化，不表示来源未重复。
- 该口径只定义 future write-back；不授权回填、补造或改写已有来源记录。

## 四、名称与身份

- `name_en` 优先取自原始来源或可审查权威来源；不得只根据 slug 静默推断。
- 来源确无英文名时，可由 Agent 明确转写，并在 `translation_note` 或工作包 decision 中记录依据与不确定性。
- `type` 是对象类别，不是唯一性依据；同一现实对象不得因类型标签差异重复建档。
- 文件命名、同名消歧和类型判断见 `taxonomy.md`。

## 五、类型专有内容与 sub_type

类型专有字段只写在正文条目组，不进入 frontmatter；frontmatter 只使用公共字段与 `sub_type`。正文条目组、必填/条件/可选口径见 `body-template.md`。

### 5.1 sub_type 受控清单

未列出的值非法；每类只列已能确定界定的值。尚未定稿的类型标“待定”，不表示可自由填写。

| type | sub_type 受控值 | 状态 |
|---|---|---|
| person | designer / scholar / artist / engineer / architect / philosopher / explorer / other | 已定 |
| family | lineage / branch / other | 已定 |
| institution | cultural_institution / educational_institution / research_institution / publishing_institution / government_agency / religious_institution / business_enterprise / association / other | 已定 |
| place | geographical_region / city / archaeological_site / natural_feature / other | 已定 |
| building | enclosed_structure / bridge / tower / monument / fortification / other | 已定 |
| polity | state / empire / kingdom / city_state / republic / federation / confederation / other | 已定 |
| civilization | civilizational_complex / civilizational_tradition / civilizational_network / other | 已定 |
| work | painting / print / poster / calendar_poster / map / diagram / book_illustration / design_object / sculpture / photograph / other | 已定 |
| publication | book / edited_volume / book_chapter / journal_article / report / textbook / manifesto / other | 已定 |
| archive | manuscript / correspondence / archival_series / collection_record / other | 已定 |
| term | technique_name / design_principle / theoretical_framework / methodology / classification / other | 已定 |
| procedure | manufacturing / design_method / workflow / analytical_method / other | 已定 |
| event | assembly / ceremony / exhibition / performance / incident / experiment / discovery / other | 已定 |

### 5.2 sub_type 定义

未列出的值非法；未定稿类型不得自由填写 `sub_type`。

- **person**：`designer` 设计师；`scholar` 学者；`artist` 艺术家；`engineer` 工程师；`architect` 建筑师；`philosopher` 哲学家；`explorer` 探险家；`other` 无法归入前七类的有据身份。
- **institution**：`cultural_institution` 文化/收藏/展陈类机构；`educational_institution` 教育机构；`research_institution` 研究机构；`publishing_institution` 出版/报刊机构；`government_agency` 政府/行政机构；`religious_institution` 宗教机构；`business_enterprise` 企业/商业组织；`association` 社团/协会/非营利组织；`other` 无法归入以上类别的有据组织。
- **family**：`lineage` 有据世系/家族整体；`branch` 家族支系；`other` 无法归入以上类别的有据亲缘/联姻集体。同姓或受雇不自动证明成员身份；家族财产、收藏与个人财产分开。
- **building**：`enclosed_structure` 有内部空间、可进入的建造物；`bridge` 桥梁；`tower` 塔/塔状构筑物；`monument` 纪念碑/纪念性构筑物；`fortification` 防御工事/城墙/堡垒；`other` 无法归入以上类别的有据建造物。遗址/遗址区归 `place` 的 `archaeological_site`，不作为 building 的 sub_type。
- **polity**：`state` 一般国家形态；`empire` 帝国；`kingdom` 王国；`city_state` 城邦；`republic` 共和国；`federation` 联邦；`confederation` 邦联；`other` 无法归入以上类别的有据政治主体。王朝/王室作为亲缘集体归 `family`，不作为 polity 的 sub_type；疆域/领土作为位置范围归 `place`。
- **civilization**：`civilizational_complex` 以共同制度、物质特征与互动方式构成的长时段整体；`civilizational_tradition` 以延续的传统/谱系为主的长时段整体；`civilizational_network` 以互动/交流网络为主的长时段整体；`other` 无法归入以上类别的有据文明整体。“文化”不作为 civilization 的 sub_type 或别名；一般概念/多词主张/思想整体按待定对象处理。
- **work**：`painting` 绘画；`print` 版画/印刷图像；`poster` 海报/广告招贴；`calendar_poster` 月份牌广告画；`map` 地图；`diagram` 图表/图解/信息图；`book_illustration` 书籍插图；`design_object` 设计对象/实物；`sculpture` 雕塑；`photograph` 摄影作品；`other` 无法归入以上类别的有据作品。
- **publication**：`book` 专著/单行本；`edited_volume` 编者卷/论文集；`book_chapter` 书中章节；`journal_article` 期刊论文；`report` 报告；`textbook` 教材；`manifesto` 宣言/小册子；`other` 无法归入以上类别的有据出版物。
- **archive**：`manuscript` 手稿；`correspondence` 通信/信函；`archival_series` 档案系列/卷宗；`collection_record` 馆藏/编目记录；`other` 无法归入以上类别的有据档案性文献。
- **place**：`geographical_region` 地理区域/地区；`city` 城市/城镇；`archaeological_site` 考古遗址/遗址区；`natural_feature` 自然地貌（山脉、河流、湖泊等）；`other` 无法归入以上类别的有据位置/空间。
- **event**：`assembly` 集会/会议/聚集；`ceremony` 仪式/典礼；`exhibition` 展览/展示；`performance` 演出/表演；`incident` 事故/冲突/突发事件；`experiment` 实验/试验；`discovery` 发现/首次确认；`other` 无法归入以上类别的有据一次发生。
- **procedure**：`manufacturing` 制造/生产类操作；`design_method` 设计方法；`workflow` 工作流程/程序；`analytical_method` 分析/研究方法；`other` 无法归入以上类别的有据操作知识。具体技法名称归 `term`，操作步骤归 `procedure`；不得把具体技法名写成 procedure 的 sub_type。
- **term**：`technique_name` 技法/工艺名称（名称本身，不是操作步骤）；`design_principle` 设计原则；`theoretical_framework` 理论框架；`methodology` 方法论/方法体系名称；`classification` 分类/类型名称；`other` 无法归入以上类别的有据术语。一般概念、多词主张、思想整体不归 `term`，按待定对象处理。

### 5.3 sub_type 通用划分规则

1. **划分维度**：按对象在所属 KU 类型内的语义角色/形态划分，不按主题、来源、年代、个案或研究项目划分。
2. **单一类内**：`sub_type` 只属于一个 KU 类型；不得用 `sub_type` 把 A 类对象塞进 B 类；同名值不得跨类借用，除非字段契约明确登记为共享值。
3. **不预设**：未列出的值非法；未定稿类型不得自由填写 `sub_type`。
4. **other**：只用于确有该类身份但无法归入已列值的对象；不承载其他类型、待定对象或多词主张；使用 `other` 时正文须写明归类理由；`other` 不构成新类型。
5. **枚举风格**：`procedure` 按操作种类划分（`manufacturing / design_method / workflow / analytical_method / other`）；`term` 按命名术语种类划分（`technique_name / design_principle / theoretical_framework / methodology / classification / other`）；`place` 按空间对象种类划分（`geographical_region / city / archaeological_site / natural_feature / other`）。三者不共享值；具体技法名归 `term`，操作步骤归 `procedure`。
6. **轴可不同，不强行同名**：不同 KU 类型的 `sub_type` 轴可以不同，不要求三套同名或同风格；只要求每类内部单轴、可界定。`procedure` 是操作种类轴，`term` 是命名术语种类轴，`place` 是空间对象种类轴。
7. **现有三套的对齐结论**：`procedure` 的 `manufacturing` 定义为“制造/生产类操作”，是操作种类而非行业主题；`term` 已无 `concept`；`place` 按空间对象种类。三套均单轴、无跨类借名，保留现有值，不需要改名。
8. **后续类型**：其余 7 组按同一规则定稿；新增值先改字段契约并同步代码/测试。

## 六、值形式与证据格式

- 日期：ISO `YYYY-MM-DD`；精度不明用 `约<年份>`、`<年份>?`、`<年代>`；只有年份不得补成 1 月 1 日。
- 人名：`中文（英文）`；原文名另列。
- 尺寸：`<数值> <单位>（<测量对象>）`；多个测量对象分条。
- 证据：`[S1，L338]`；`S1`、`S2` 是本卡 `sources` 的顺序号。
- 未知：只写 `未核` / `未载` / `不适用`；不写 `待补` / `None`。
- 多值：逐条，不合并成一个字段值。

## 七、文件与正文边界

1. 每个 KU 只有一组起止 `---` frontmatter，文件编码为 UTF-8。
2. 字段推荐顺序为身份 -> 分类 -> 来源 -> 层级 -> relation -> 生命周期 -> 验证；不得为了重排而制造无语义 diff。
3. 正文采用 `body-template.md` 的两段式：`## 内容`（描述、名称、基本信息、类型条目、本章相关内容）与 `## 关系与证据`（身份与外部链接、关系记录），后接 `## 验证状态` 与 `## 参考文献`；不残留第二段 YAML。
4. 正文与 frontmatter 的验证状态不得冲突；`## 相关知识元` 不能覆盖 relation index 的权威口径。
5. 字段、来源路径和 relation 涉及不同语义，不使用通用 normalize writer 猜测；正式修订先形成 exact change-set，再跑最近邻门禁。

## 八、状态诚实

无人工工作流下，新建 KU 不得直接写为 `confirmed` 或 `externally_verified`。`confidence`、`consensus`、`last_verified`、`review_due` 未发生真实判断或事件时留空，不用默认值填充。`evidence_status` 按实际证据写：有来源支持为 `source_backed`，没有则为 `unverified`；证据不足时保留 `needs_evidence`、`external_not_found`、`unresolved` 或 `deferred`。单一来源、QID 或脚本分数不得自动晋级。

## 九、验收

- 必需字段、枚举、type/目录与 source path 通过 `python scripts/audit_repo.py --summary`。
- `source_count` 与真实绑定来源一致。
- `required_field_missing` 不新增；推荐字段和类型专有内容缺口进入研究债务。
- 层级映射、relation mirror 和验证正文不与各自权威索引冲突。
