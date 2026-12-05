# Step 2 — publication / archive 字段定稿

- 状态：已定稿（只定结构；无实例、无示例值）
- 约束：沿用已定稿的共用层（必填 7 项、来源含句意摘要与原书摘录、正文 PNP 两段式），不另起一套。
- 格式：与 person、work 两份定稿一致。

---

## 一、判定问题（先把两类分开）

判定时只回答一个问题：

> **该文本对象本身是否已经正式出版发行——即存在可引用的出版者、出版地与出版年，并进入公开书目流通？**

- **是** → `publication`。
- **否**（手稿、未刊通信、档案原件/系列、馆藏记录）→ `archive`。

判定依据是对象本身是否“已刊行”，不是它是否被引用、刊录或转引：

- 未刊档案即使后来被刊录到某书（`published_in`），对象本身仍是 `archive`，不是 `publication`。
- 已出版的书、期刊论文、报告、书章 → `publication`，不因它有馆藏/档案身份而改判。
- 读刊录/转引不等于读到原件。

---

## 二、frontmatter

两类都只使用公共字段与 `sub_type`，不新增类型专有 frontmatter 字段。

```yaml
title: <中文题名（English Title）>
name_en: <English Title>
type: publication | archive
evidence_status: <受控值>
sources: [<source-record>]
created: <YYYY-MM-DD>
updated: <YYYY-MM-DD>
sub_type: <受控值>
```

---

## 三、publication

### sub_type 受控清单

```text
book | edited_volume | book_chapter | journal_article | report | textbook | manifesto | other
```

| 值 | 界定 |
|---|---|
| `book` | 专著/单行本 |
| `edited_volume` | 编者卷/论文集 |
| `book_chapter` | 书中章节 |
| `journal_article` | 期刊论文 |
| `report` | 报告/研究报告 |
| `textbook` | 教材 |
| `manifesto` | 宣言/小册子 |
| `other` | 无法归入以上类别的有据出版物 |

### 正文条目组

R=必填，C=条件，O=可选。

- `### 题名`（R）：`title_zh`（R）、`title_en`（R）、`title_original`（C）、`aliases`（O）。
- `### 出版信息`（R）：`publication_type`（C）、`language`（C）、`publisher`（C，著录字符串）、`publication_place`（C）、`publication_year`（C）、`edition`（C）、`volume_issue`（C）、`pages`（C）、`doi`/`isbn`/`worldcat`/`archive_url`（C，只填确有标识）。
- `### 内容与方法`（C）：`contents`、`core_arguments`、`methodology`、`key_concepts_introduced`。
- `### 影响与引用`（O）：`impact`、`citation_count`。
- `### 评价与研究`（O）。

### 关系区派生（不手填）

作者、编者、译者、出版者机构、相关作品/知识元（`related_ku`）、引用关系。

---

## 四、archive

### sub_type 受控清单

```text
manuscript | correspondence | archival_series | collection_record | other
```

| 值 | 界定 |
|---|---|
| `manuscript` | 手稿 |
| `correspondence` | 通信/信函 |
| `archival_series` | 档案系列/卷宗 |
| `collection_record` | 馆藏/编目记录 |
| `other` | 无法归入以上类别的有据档案性文献 |

### 正文条目组

R=必填，C=条件，O=可选。

- `### 题名`（R）：`title_zh`（R）、`title_en`（R）、`title_original`（C）、`aliases`（O）、`title_nature`（C，原题/自拟题）。
- `### 基本信息`（R）：`document_type`（C）、`language`（C）、`carrier`（C）、`summary`（C）。
- `### 成文`（C）：`date_created`、`place_created`。
- `### 版本与保管`（C）：`version`、`custodian`（著录字符串）、`collection`、`call_number`、`volume_folio`。
- `### 刊录与转引`（C）：`transcription_status`、`published_in`。
- `### 评价与研究`（O）。

### 关系区派生（不手填）

责任者（作者/编者/译者/抄写者）、通信对象（发信人/收信人/抄送人）、保管机构、相关实体、相关研究文献。

---

## 五、值形式（两类通用）

- 题名：`中文（英文）`；原题名另列。
- 日期：ISO `YYYY-MM-DD`，或 `约<年份>`、`<年份>?`、`<年代>`；只有年份不得补成 1 月 1 日。
- 证据：`[S1，L338]`。
- 未知：`未核` / `未载` / `不适用`；不写 `待补` / `None`。
- 多值：逐条，不合并。

---

## 六、改动清单

| 文件 | 改动 |
|---|---|
| `body-template.md` | 重写 `### publication` 与 `### archive`：判定问题、sub_type 受控值与定义、条目组、关系区派生、值形式 |
| `knowledge-unit-field-contract.md` | 5.1 publication、archive 两行 sub_type 标为已定 |
| `taxonomy.md` | publication、archive 两段改为判定 + sub_type + body-template 指针；移除 YAML 字段块与 `author`/`creator`/`recipients`/`custodian` 等内容字段 |
| `scripts/audit_repo.py` | 新增 `VALID_SUB_TYPES["publication"]`、`VALID_SUB_TYPES["archive"]` |
| `docs/step-02-publication-archive.md` | 新建定稿说明 |

未改动：任何知识元实例、示例卡、frontmatter 类型字段、共用层。

---

## 七、未完成

- `pytest` 未运行：当前环境没有可用 Python。
- 其余 10 类的 sub_type 与条目组口径仍待逐类定稿。
