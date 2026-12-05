# 系统升级记录

## 工作流复刻初始化

- 原工作流按字节复刻，来源及哈希见 workflow-copy-manifest.json。
- 新增空数据目录与复用说明，不复制源项目知识和历史验收结果。
- 未执行新领域语义适配，未初始化 Git，未启用或验证客户端 Hook。
- 复制与回归验证结果见交付文件夹的 validation-report.json。
- 新项目正式运行后在本文件追加其自身升级记录。

## 2026-12-03 — 知识元类型调整（Step 1）

- 新增 `building`（建筑）、`polity`（政治实体）、`civilization`（文明）、`family`（家族）与 `archive`（文献与档案）五类 KU，目录为 `04-knowledge/units/buildings/`、`polities/`、`civilizations/`、`families/`、`archives/`。
- `place` 收窄为自然地理与空间位置；建筑、国家、政权、文明从 `place` 迁出，避免同一对象两份 KU。
- `archive` 只收未出版/档案性文献；已出版的 `publication` 保留，二者按主要身份分开。
- 同步类型注册表、taxonomy、字段契约、正文模板、AGENTS、领域索引、验证契约、脚本类型清单、验证器、翻译索引、enrich、关系索引、层级召回、图谱配色与测试断言。
- 未新增任何 building / polity / civilization / family / archive 实例；字段仍为 Step 1 占位，Step 2 定稿。
- 当前环境没有可用 Python 解释器，未能实际运行 pytest；测试需在可用环境复跑。
- Step 1 类型骨架已收尾，收尾报告见 `docs/step-01-closeout.md`。

## 2026-12-03 — Step 2 共用字段契约

- 机械必填字段由 12 项精简为 7 项：`title`、`name_en`、`type`、`evidence_status`、`sources`、`created`、`updated`。
- `confidence`、`consensus`、`verification_level`、`last_verified`、`review_due`、`source_count`、`version` 改为条件字段；没有真实判断或事件时留空。
- `sources` 增加可选 `sentence_summary`、`original_quotes`、`evidence_ref.source_span`。
- 正文改为 PNP 两段式：`## 内容` + `## 关系与证据`，后接验证状态与参考文献。
- 同步 `audit_repo.py` 的 `REQUIRED_FIELDS` 与 `verification_schema_check`，以及 `audit_content_quality.py` 的描述区块检查。
- 未创建任何知识元实例；未运行 pytest（当前环境没有可用 Python）。

### person 字段定稿

- 类型专有字段只进正文条目组，frontmatter 不新增类型字段。
- `sub_type` 受控值：`designer | scholar | artist | engineer | architect | philosopher | explorer | other`。
- 亲缘、家族归属、教育与师承、任职机构、代表作品、著作、影响/受影响、称号授予者只在关系区。
- 新增值形式：`中文（英文）`、ISO/明确精度日期、`[S1，L338]`、`未核/未载/不适用`。
- `scripts/audit_repo.py` 新增 person `sub_type` 校验；`body-template.md`、`taxonomy.md`、字段契约同步。

### work 字段定稿

- `sub_type` 受控值：`painting | print | poster | calendar_poster | map | diagram | book_illustration | design_object | sculpture | photograph | other`。
- 创作者、委托/赞助、收藏/保管机构、所有权与流传、当前/历史存放地点、创作地点、原定安置地、版本关系、相关事件只在关系区。
- 尺寸按“数值 + 单位 + 测量对象”逐条记录；`year` 只作概要，不替代 `date`。
- `scripts/audit_repo.py` 新增 work `sub_type` 校验；`body-template.md`、`taxonomy.md`、字段契约同步。

### publication / archive 字段定稿

- 以“是否已正式出版发行”作为唯一判定问题分开两类：已刊 → publication；未刊/档案性 → archive。
- publication `sub_type`：`book | edited_volume | book_chapter | journal_article | report | textbook | manifesto | other`。
- archive `sub_type`：`manuscript | correspondence | archival_series | collection_record | other`。
- 作者、编者、译者、出版者机构、通信对象、保管机构、相关实体等只在关系区。
- 未刊档案即使被刊录（`published_in`）仍是 archive；读刊录不等于读到原件。
- `scripts/audit_repo.py` 新增 publication、archive `sub_type` 校验；`body-template.md`、`taxonomy.md`、字段契约同步。

### procedure 字段定稿

- 判定问题：可重复执行、具有相对固定步骤与角色 → procedure；一次具体发生 → event。event 侧待第 8 项对齐。
- 与 work / term 区分：凝固成文本/实物的是 work；可重复操作是 procedure；可下定义的是 term。
- `sub_type`：`manufacturing | design_method | workflow | analytical_method | painting_technique | other`。
- 参与角色只写一般角色定义；提出者/发展者、实践者、示例作品、前身/后续 procedure、实施案例中的具体人物/机构/作品只在关系区。
- `scripts/audit_repo.py` 新增 procedure `sub_type` 校验；`body-template.md`、`taxonomy.md`、字段契约同步。

### term 字段定稿

- 判定/先后：可下定义 → term；可重复操作 → procedure；凝固成文本/实物 → work。
- 具体技法名称归 term（`technique_name`）；procedure 的 sub_type 不含具体技法名，已移除 `painting_technique`。
- `sub_type`：`concept | technique_name | design_principle | theoretical_framework | methodology | classification | other`。
- 提出者/机构、上位/下位/相关术语、来源实例中的具体对象只在关系区。
- 多词主张/思想整体登记为“待定对象（非类型候选）”，暂不建卡，留到 Step 4。
- `scripts/audit_repo.py` 新增 term `sub_type` 校验；`body-template.md`、`taxonomy.md`、字段契约同步。

### place 字段定稿

- place 侧判定：作为一处位置/空间被谈论 → place；building/institution/polity 三向分别待第 10/7/11 项对齐。
- `sub_type`：`geographical_region | city | archaeological_site | natural_feature | other`。
- 关联人物/机构/政体/事件/作品；上下级、相邻、路线等地-地关系只在关系区。
- 坐标只写可靠值与参考系/精度；无可靠坐标写 `未核`，不补造。
- `scripts/audit_repo.py` 新增 place `sub_type` 校验；`body-template.md`、`taxonomy.md`、字段契约同步。

### institution 字段定稿

- institution 侧判定：有组织职能的集体 → institution；family/polity/civilization 三向分别待第 9/11/12 项对齐。
- 与 place 已定稿的边界：集体本身归 institution，位置/空间归 place。
- `sub_type`：`cultural_institution | educational_institution | research_institution | publishing_institution | government_agency | religious_institution | business_enterprise | association | other`；不借用其他类型名。
- 关联人物/机构、上级/隶属/下属/前身/继承机构、所在地/活动地点、收藏、出版物、相关事件/作品只在关系区。
- `scripts/audit_repo.py` 新增 institution `sub_type` 校验；`body-template.md`、`taxonomy.md`、字段契约同步。

### event 字段定稿

- procedure/event 完整一问闭合：可重复执行、有固定步骤与角色 → procedure；一次具体发生 → event。
- 与 work/place/institution 边界：事件不因被记录成文本/实物、发生在某地、或由某机构主办/参与而改归其他类型。
- `sub_type`：`assembly | ceremony | exhibition | performance | incident | experiment | discovery | other`。
- 参与者（人物/机构/家族）、发生地点、相关作品/出版物/规程、相关事件、受影响对象只在关系区。
- 移除 procedure 的 event 待对齐标记；`scripts/audit_repo.py` 新增 event `sub_type` 校验。

### family 字段定稿

- institution/family 完整一问闭合：靠亲缘/联姻维系 → family；有组织职能 → institution。
- 与 person/event/place/work/publication 边界：family 是亲缘集体；一次性发生、地点、族谱/家训等凝固文本不落成 family。
- `sub_type`：`lineage | branch | other`；不借用其他类型名，不以具体家族名或姓氏作 sub_type。
- 关系区统一用类型名：成员（person）、联姻（person/family）、上级/支系（family）、祖籍/所在地（place）、财产/收藏（work/institution/place）、赞助（person/institution/work）、相关事件（event）。
- event 关系区同步改用类型名；institution 的 family 待对齐标记已移除；`scripts/audit_repo.py` 新增 family `sub_type` 校验。

### building 字段定稿

- place/building 完整一问闭合：作为位置/空间被谈论 → place；作为有形的建造物被谈论 → building。
- 遗址归侧：`archaeological_site` 留在 place，不归 building；一个对象只建一份 KU，不改 place 已定稿的 sub_type。
- 与 work/institution/event/place 边界：可移动造物、集体、一次性发生、所在位置均不落成 building。
- `sub_type`：`enclosed_structure | bridge | tower | monument | fortification | other`；不借用其他类型名。
- 关系区统一用类型名：设计者/建造者/委托者/赞助者、所有者/管理者/使用者、所在地、相关 work/event/institution/polity/civilization。
- `scripts/audit_repo.py` 新增 building `sub_type` 校验；place 的 building 待对齐标记已移除，institution 已定稿状态同步。

### polity 字段定稿

- place/polity 与 institution/polity 两个完整一问同时闭合。
- 边界：疆域归 place；政府机关归 institution；王朝/王室归 family；君主归 person；建立/覆灭归 event。
- `sub_type`：`state | empire | kingdom | city_state | republic | federation | confederation | other`；王朝/王室不作为 polity 的 sub_type。
- 关系区用具体关系名：统治者（person）、统治家族（family）、政府机关（institution）、首都/疆域（place）、前身/继承（polity）、建立/覆灭事件（event）、关联文明（civilization，待第 12 项对齐）。
- place/institution/family/building 的 polity 待对齐标记已移除；family 关系区 polity 标注改为已对齐；`scripts/audit_repo.py` 新增 polity `sub_type` 校验。

### civilization 字段定稿

- institution/family/polity 三处 civilization 接口同时闭合：有组织职能的集体 → institution；亲缘集体 → family；有管辖范围的政治主体 → polity；长时段/跨政权文明整体 → civilization。
- 边界：地域归 place；一次性发生归 event；关于文明的著述归 work/publication；“文化”不是 civilization 的 sub_type 或别名。
- `sub_type`：`civilizational_complex | civilizational_tradition | civilizational_network | other`；不借用其他类型名，不以具体文明/文化/朝代/考古学文化名作 sub_type。
- 关系区用具体关系名：政体归属关系（polity）、核心地域（place）、文明互动关系（civilization）、前身/继承文明（civilization）、物质文化/作品（work）、记载文献（publication）、形成/延续事件（event）、统治/影响家族（family）、制度机构（institution）。
- building 关系区末条“相关 work/event/institution/polity/civilization”万能兜底改为具体关系名。
- 全部待对齐口闭合；`docs/step-02-interface-closeout.md` 记录清单。
- Step 2 12 类字段全部定稿；未开始 Step 3/4。

### Step 2 收尾

- 接口归零：全部 10 个类型接口闭合，place 的 building/institution/polity 三口分别由第 10/7/11 项闭合；活跃待对齐标记 0。
- `01-domain/` 继承的信息可视化史配置已清为“未设定”，不预设领域，不改写成另一套预设。
- `05-outputs/` 两份 HTML 的品牌、书名、作者与统计数字已清为中性的空状态；不填新的示例数字；2d manifest 缺失仅登记。
- pytest 5 项跳过按例外登记为“第二步阶段性已知挂账，第三步有真实文献后回归”；不合成数据。
- 累积小修：building 可进入说明、event experiment 边界、规程别称、event 受影响对象范围、关系谓词同义复核、building 关系兜底、place city 层级。
- 收尾文档：`docs/step-02-closeout.md`、`docs/step-02-interface-closeout.md`、`docs/step-02-judgment-order.md`。

