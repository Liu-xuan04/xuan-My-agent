# Step 2 — work 字段定稿

- 状态：已定稿（只定结构；无实例、无示例值）
- 约束：frontmatter 不加类型字段；类型专有信息只进正文条目组；创作者、委托、收藏等关系型字段只在关系区。

---

## 一、frontmatter

work 只使用公共字段与 `sub_type`：

```yaml
title: <中文题名（English Title）>
name_en: <English Title>
type: work
evidence_status: <受控值>
sources: [<source-record>]
created: <YYYY-MM-DD>
updated: <YYYY-MM-DD>
sub_type: <受控值>
```

不新增 `title_original`、`medium`、`material`、`dimensions` 等 frontmatter 字段。

---

## 二、sub_type 受控清单

```text
painting | print | poster | calendar_poster | map | diagram | book_illustration | design_object | sculpture | photograph | other
```

定义：

| 值 | 界定 |
|---|---|
| `painting` | 绘画作品 |
| `print` | 版画或印刷图像；不含广告海报/月份牌 |
| `poster` | 海报/广告招贴；不含月份牌 |
| `calendar_poster` | 月份牌广告画 |
| `map` | 地图 |
| `diagram` | 图表/图解/信息图 |
| `book_illustration` | 书籍插图 |
| `design_object` | 设计对象/实物（器物、家具、纺织品等） |
| `sculpture` | 雕塑 |
| `photograph` | 摄影作品 |
| `other` | 无法归入以上类别的有据作品；不是自由文本 |

未列出的值非法。

---

## 三、正文条目组

R=必填，C=条件，O=可选。

### 3.1 `### 题名`（R）

| 字段 | 口径 |
|---|---|
| `title_zh` | R；中文题名，与 `title` 一致 |
| `title_en` | R；英文题名，与 `title` 中的英文名指向同一对象 |
| `title_original` | C；原题名及语言 |
| `aliases` | O；有据别题，逐条附证据 |
| `title_nature` | C；原题/后拟/描述性暂题 |

### 3.2 `### 基本信息`（R）

| 字段 | 口径 |
|---|---|
| `work_type` | C；作品类型；不与 `sub_type` 重复时使用 |
| `medium` | C；媒介 |
| `material` | C；材质 |
| `technique` | C；技法 |
| `subject` | C；主题/题材 |
| `format` | C；形制/版式/载体组织 |
| `date` | C；逐条写日期或明确精度、事件性质（创作/完成/发表等）、证据 |
| `year` | O；年份概要，不得替代 `date` 的具体事件 |
| `dimensions` | C；逐条写数值、单位、测量对象、证据 |
| `description` | C；对象外观与内容的可核查描述 |

### 3.3 `### 版本与存世`（C）

逐条记录：版本/版次/复制性质；完成状态；存世状态及观察日期；证据。

与其他 work KU 的版本关系只在关系区。

### 3.4 `### 视觉特征与图像资产`（C）

| 字段 | 口径 |
|---|---|
| `visual_features` | C；画面构成、图例、符号、布局等可观察特征 |
| `image_assets` | C；真实图像文件/可引用链接、图注、版本、来源；无资产不造路径 |

### 3.5 `### 评价与研究`（O）

- 评价：评价者、时间、所评方面、内容、出处。
- 研究文献：题名/作者/年份/相关性/已读状态/证据。

---

## 四、关系区派生（不手填）

以下内容只在 `## 关系与证据` 的关系记录中出现：

- 创作者
- 委托/赞助
- 收藏/保管机构
- 所有权与流传
- 当前/历史存放地点
- 创作地点
- 原定安置地
- 版本关系
- 相关事件

---

## 五、值形式

- 题名：`中文（英文）`；原题名另列。
- 日期：ISO `YYYY-MM-DD`，或 `约<年份>`、`<年份>?`、`<年代>`；只有年份不得补成 1 月 1 日。
- 尺寸：`<数值> <单位>（<测量对象>）`；多个测量对象分条。
- 证据：`[S1，L338]`。
- 未知：`未核` / `未载` / `不适用`；不写 `待补` / `None`。
- 多值：逐条，不合并。

---

## 六、改动清单

| 文件 | 改动 |
|---|---|
| `body-template.md` | 重写 `### work` 段：sub_type 受控值与定义；题名/基本信息/版本与存世/视觉特征与图像资产/评价研究条目组；关系区派生清单；值形式 |
| `knowledge-unit-field-contract.md` | 5.1 work sub_type 受控值 |
| `taxonomy.md` | work 段改为 sub_type + body-template 指针；移除旧 `## 核心内容` 字段块与 `creator`/`collection`/`current_location` 等关系字段 |
| `scripts/audit_repo.py` | 新增 `VALID_SUB_TYPES["work"]` |
| `docs/step-02-work.md` | 新建 work 字段定稿说明 |

未改动：任何知识元实例、示例卡、frontmatter 类型字段。

---

## 七、未完成

- `pytest` 未运行：当前环境没有可用 Python。
- 其余 11 类的 sub_type 与条目组口径仍待逐类定稿。
