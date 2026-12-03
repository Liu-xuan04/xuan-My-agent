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

