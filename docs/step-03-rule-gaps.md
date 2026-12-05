# Step 3 规则缺口清单

- 日期：2026-12-05
- 来源：`2026-unknown-prehistory` 与 `2026-unknown-early-civilization` 五环节回归
- 状态：**9 条全部登记；#7 #8 已定工作流口径；#1–#6、#9 待裁决**
- 边界：本清单只记录现象、位置与去向；#7 #8 只收工作流口径，未改 12 类判定、子类枚举或关系 schema；不做边界审查。

---

## 一、12 类装不下、只能暂不建卡

| # | 缺口 | 两篇表现 | 去向 | 现状 |
|---|---|---|---|---|
| 1 | 考古文化／史前文化没有 KU 类型 | 第二篇反复出现奥贝德、乌鲁克、仰韶、龙山、二里头、奥尔梅克、绳文等；第一篇未出现 | 已归入 `04-knowledge/structure/taxonomy/type-candidates.md` 的“待定对象（非类型候选）” | **待裁决**；只登记，不补、不新增类型 |
| 3 | 族群／文化集体没有 KU 类型 | 第二篇出现腓尼基人、苏美尔人、阿卡德人、亚述人等；第一篇未出现 | 已归入同文件的“待定对象（非类型候选）” | **待裁决**；只登记，不补、不新增类型 |

---

## 二、已定稿边界或子类别在真实文献下不够用

| # | 缺口 | 两篇表现 | 涉及规则位置 | 去向 | 现状 |
|---|---|---|---|---|---|
| 2 | 王朝/王室的 `family`–`polity` 边界未决 | 第二篇出现埃及王朝、商朝、周朝；第一篇未出现 | `knowledge-unit-field-contract.md` §5.1–5.2 的 `family` / `polity`；`body-template.md` 对应段；`docs/step-02-judgment-order.md` | 只登记，等待统一口径 | **待裁决** |
| 4 | `term` 对“文字系统/材料”的边界未定 | 第二篇：楔形文字、象形文字、甲骨文可落 `term`；线性文字 A/B、纸莎草纸边界不清。第一篇只有工具/分期术语 | `knowledge-unit-field-contract.md` §5.1–5.2 的 `term`；`body-template.md` 的 `term` 段 | 只登记，不修订枚举、不改判定 | **待裁决** |
| 5 | `work` 的 `design_object` 过载 | 第二篇：碗、印章、鼎、钱币、家具都可能塞进 `design_object`；第一篇图注器物因此 deferred | `knowledge-unit-field-contract.md` §5.1–5.2 的 `work`；`body-template.md` 的 `work` 段 | 只登记，不新增子类、不改枚举 | **待裁决** |
| 6 | 古代传世文本的 `publication`–`archive` 边界不清 | 第二篇《考工记》《死亡之书》：传世文本既非现代出版物，也不等同未刊档案；第一篇只有现代出版物 | `knowledge-unit-field-contract.md` 的 `publication` / `archive` 定义与 §5.1–5.2；`body-template.md` 对应段；`taxonomy.md` | 只登记，不替它们改判定 | **待裁决** |
| 9 | `place` 的 `city` / `archaeological_site` 粒度未定 | 第二篇摩亨佐达罗用 `archaeological_site`；乌鲁克兼城市/文化；第一篇圣阿舍利用 `geographical_region` | `knowledge-unit-field-contract.md` §5.1–5.2 的 `place`；`body-template.md` 的 `place` 段 | 只登记，不改子类枚举、不重判已写回对象 | **待裁决** |

---

## 三、流程与数据结构本身

| # | 缺口 | 第一篇处理 | 第二篇处理 | 涉及规则位置 | 去向 | 现状 |
|---|---|---|---|---|---|---|
| 7 | `part_of` 逆向 schema 不对称 | 手斧→阿舍利 `part_of` 显式设置 `bidirectional_required: false`，不生成自动逆向；`missing inverse` 为 0 | 未触发 `part_of`；2 条 `located_at` 正常双向补全，未使用 `bidirectional_required: false` | `.agents/skills/01-intake/ingest/references/relation-types.yml` 的 `inverse`；`relation-types.md`；`scripts/_relation_schema.py`；`scripts/audit_relation_consistency.py` | 保留定向开关；默认 true，只有 schema 不对称时允许 false；两篇按同一判定执行；详见 `docs/step-03-workflow-closure.md` | **已定（工作流口径）**；未改 schema/审计 |
| 8 | `existing_target` 的 source merge 未定义 | 无跨篇重复对象 | 第二篇 3 部书与第一篇重复，记为 `no_delta`；未把第二篇来源追加到第一篇 KU 的 `sources`，`source_count` 仍为 1 | `distillation-system-contract.md` §四（unit create/merge → ingest / reconcile exact change-set）；`knowledge-unit-field-contract.md` §3 `sources` / `source_count`；`ingest/SKILL.md` §4 `knowledge_match` | 按 `(doc_id, source_file)` 去重追加；新来源才增加 `source_count`；不回填；详见 `docs/step-03-workflow-closure.md` | **已定（工作流口径）**；只定规则，未回填 |

---

## 四、本步不做的处置

- #7 #8 只收工作流口径：未改 `relation-types.yml`、`_relation_schema.py`、12 类判定或子类枚举；未回填任何具体书目。
- 不为 #1 #3 新增 KU 类型或建卡。
- 不为 #2 #4 #5 #6 #9 修改任何已定稿边界、子类枚举或判定顺序。
- 不启动边界审查或知识发现；#1–#6、#9 如何处置等待用户口径。
