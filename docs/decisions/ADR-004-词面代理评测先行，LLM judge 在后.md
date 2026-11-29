# ADR-004: 词面代理评测先行，LLM judge 在后

- 状态: 已采纳
- 日期: 2026-11-29（沉淀自既有设计与实现）

## 背景

skill 触发质量需要门禁，但 LLM judge 需校准才可信。

## 决策

先上离线确定性路由代理评测（56 用例/28 skill，≥85% 门禁）；误路由记入 confusion。

## 理由

零成本、可复现、CI 可跑；为 judge 阶段积累 badcase。

## 演进

接 eval-pipeline 的 LLM judge（κ≥0.7 校准后）评输出质量，代理评测保留为快筛。
