# 第二篇回归 · 环节 4：Build and decide candidates

- 来源：`2026-unknown-early-civilization`
- 状态：完成

## 输入

- 24 个 semantic units。
- 143 个 source blocks。
- 现有知识：第一篇已写回 19 KU、13 claim、3 显式 relation。

## 用到的规则

- 每个 semantic_type 说明落点或为什么不落。
- 每个候选记录 `knowledge_match`；现有同名对象标 `existing_target`，不重复建卡。
- 候选在本环节完成 `approved / deferred / no_delta` 裁决；不把未决对象硬塞进 12 类。
- claim 保留归属与不确定性。

## 实际输出

- `candidate-ledger.jsonl`：57 个候选。
- unit 32：approved 19、deferred 10、no_delta 3。
- claim 23：approved 23。
- relation 2：approved 2。
- 已批准 unit：civilization 3、place 4、building 1、work 3、term 3、procedure 2、person 2、publication 1。
- 3 部与第一篇重复的书：`existing_target` + `no_delta`。
- 10 个 deferred：奥贝德文化、乌鲁克文化、吕底亚金币、腓尼基人、埃及王朝、商周王朝、纸莎草纸、线性文字 A/B、《死亡之书》、“文明”一般概念。
- 所有 block 有候选或具体 `no_candidate_reason`；无静默跳过。

## 卡在哪

- 考古文化、族群/文化集体、王朝没有 12 类落点；全部 deferred，不新增类型。
- 吕底亚金币图像未读，deferred；《死亡之书》多版本身份未决。
- 现有 publication 匹配只做 `no_delta`，未把第二篇来源追加到第一篇 KU 的 `sources`。
- 部分“首个/最早”表述在 `factual_claim` 与 `contested_claim` 之间需要逐条裁决。
