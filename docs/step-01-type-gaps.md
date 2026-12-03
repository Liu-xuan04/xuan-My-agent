# Step 1 补充分析：知识元类型缺口

> 来源：`知识元分析/INFO-KU` 与 `知识元分析/PNP-KU`。
> 状态：对照完成，决策已确认；`family` 与 `archive` 已加入类型骨架。
> 范围：只判断“是否需要新增类型”，字段与工作流留给 Step 2/3。

---

## 一、两套分析的基本情况

| 分析包 | 类型数 | 规模 | 类型清单 |
|---|---:|---:|---|
| INFO-KU | 8 | 1,665 KU | person / institution / place / work / publication / term / procedure / event |
| PNP-KU | 9 | 3,367 KU | person / family / institution / place / work / archive / term / procedure / event |

两套不是同一口径：

- INFO-KU 沿用 COPYS 的 8 类，没有 family / archive。
- PNP-KU 增加了 **family（家族）** 和 **archive（文献与档案）**；同时把政治实体并入 `institution`，把建筑空间并入 `place`。

---

## 二、与 My-Agent 现有 11 类对照

| PNP-KU 类型 | My-Agent 对应 | 结论 |
|---|---|---|
| `person` | `person` | 已覆盖 |
| `family` | 无 | **缺口：建议新增** |
| `institution`（含政治实体） | `institution` + `polity` + `civilization` | 已覆盖，且我们拆得更细 |
| `place`（含建筑空间） | `place` + `building` | 已覆盖，且我们拆得更细 |
| `work` | `work` | 已覆盖 |
| `archive`（档案与学术文献） | `publication` 部分覆盖 | **部分缺口：需要定边界** |
| `term` | `term` | 已覆盖 |
| `procedure` | `procedure` | 已覆盖 |
| `event` | `event` | 已覆盖 |

结论：**只有 `family` 和 `archive` 是 PNP-KU 有、My-Agent 没有的；其他差异是我们已经拆得更细，不需要回头合并。**

---

## 三、`family`（家族）：建议新增

PNP-KU 的边界（原文）：

> 有据家族／支系；不以同姓或受雇推定成员。
> 不预设始祖、完整族谱或世代连续性；同姓不证明同族，联姻不合并两个家族。个人财产、个人委托不自动成为家族集体所有或赞助。家户雇员不因服务关系成为家族成员。

为什么需要一个独立类型：

- `person` 只能表示个人，不能表示“家族作为一个整体”。
- `institution` 是组织实体；家族是亲缘/联姻群体，不是机构。
- `polity` 是政治实体；王朝/统治家族可以同时有 family 和 polity 两份 KU，用 relation 连接，不合并。
- PNP-KU 已有 98 条家族知识元，说明这不是纸面假设。

建议目录与 type：

```text
04-knowledge/units/families/    type: family
```

建议边界：

- 收：有据家族、支系、联姻群体。
- 不收：仅同姓、仅受雇、无证据的族谱传说。
- 成员：用 relation 指向 `person`，不把成员写成家族正文的附属字段。
- 家族财产、收藏、赞助：与个人财产分开；有争议时保留来源归属。

---

## 四、`archive`（文献与档案）：需要先定边界

PNP-KU 的边界（原文）：

> 档案及学术文献；区分原件、抄本、版本、刊录及转引。未出版不妨碍登记。原件、抄本、刊本、转引分清，读刊引不等于读手稿。
> 不因查到一条书目就创建新的文献卡；按任务及同一性判断，已有 archive 只引用。

它同时覆盖：

- 未出版档案：手稿、通信、档案系列、馆藏记录。
- 已出版学术文献：专著、论文等（示例里就有一本已出版的书）。

My-Agent 现有 `publication` 覆盖“有书目身份的文本”，但缺少：

- 保管机构、馆藏/档案系列、索书号、卷册、叶码；
- 原件/抄本/版本/刊录/转引的区分；
- 通信对象、成文地点、寄发时间等档案字段。

### 三个方案

**方案 A（推荐）：保留 `publication`，新增 `archive`**

- `publication`：已出版、有书目身份的文本（书、论文、报告）。
- `archive`：未出版或档案性文献、手稿、通信、档案系列/馆藏；也可收“以档案身份保存的已出版文献”。
- 边界：以对象的主要身份归类，一个对象只建一份 KU；已出版书目优先 `publication`，档案原件/馆藏优先 `archive`。
- 代价：新增 1 类，需同步脚本、测试、UI；但保留现有 publication 数据与字段。

**方案 B：把 `publication` 并入 `archive`（PNP 口径）**

- 只保留一个“文献与档案”类型，类型数减少。
- 代价：`publication` 会被废弃或迁移，现有字段、路径、脚本、测试、图谱都要改；对已有数据不友好。

**方案 C：不新增，用 `publication` 的 `sub_type: archive` 吸收**

- 改动最小。
- 代价：档案的保管、版本、原件/抄本/转引等字段只能塞进 publication，边界会变糊。

---

## 五、其他类型：不需要新增

- PNP 的 `institution` 包含政治实体：我们已有 `polity` / `civilization`，更细。
- PNP 的 `place` 包含建筑空间：我们已有 `building`，更细。
- INFO-KU 的 8 类没有 family / archive，不能据此否定 PNP 的扩展；两套是不同阶段的口径。
- 没有发现第 10 种独立语义角色需要新增。

---

## 六、决策结果（2026-12-03）

1. **新增 `family`**：目录 `04-knowledge/units/families/`，中文名“家族”。
2. **新增 `archive`**：目录 `04-knowledge/units/archives/`，中文名“文献与档案”。
3. **`archive` 边界采用方案 A**：只收未出版/档案性文献（手稿、通信、档案系列、馆藏记录）；已出版书刊、论文、报告仍归 `publication`。
4. `publication` 保留，不合并。

类型总数由 11 增至 13；字段仍为 Step 1 占位，Step 2 定稿。
