# AGENTS.md — marketing-skills-cn 仓库边界（对任何在此仓库工作的 AI agent 强制生效）

## 0. 使命与非目标

国内营销 skill 生态（Codex / Claude Code 通用）：流程型 skill + 数据契约 + 合规内嵌。
非目标：不做 MCP 连接器；不代投广告；不臆造平台数据；不做全网爬虫。

## 1. 硬约束（不可协商）

1. **零 MCP 依赖**：数据契约 = 平台后台导出 CSV/Excel 或粘贴数据；禁止引入爬虫/私有 API 依赖。
2. skill 必须流程型：数据契约 → 流程 → 阈值/checklist → 输出模板 → 约束；禁止空泛描述。
3. 内容生成类必须内嵌广告法/互联网广告管理办法红线；系统检查走 ad-compliance-cn。
4. 阈值是经验值：必须要求用户用自有账户历史校准；输出必带置信度与数据缺口；禁止臆造数据。
5. **description 是路由契约**：触发词改动必须重跑 eval_triggers 门禁；误路由是 badcase 不是噪声。
6. 平台事实注明口径时间；以用户后台实际为准。

## 2. 风险分层（人参与边界）

| 层 | 变更类型 | 门禁 | 人 |
|---|---|---|---|
| L0 | 话术/模板/文案微调 | validate+routing+lint 全绿 | 自动合并 |
| L1 | 新 skill、流程/阈值结构变更 | 全绿+≥2 条新触发用例 | 审数据契约与用例 |
| L2 | 删合规红线、放宽门禁阈值、**本文件** | — | 必须人审 |

## 2.5 Ask-first（先问人，再动手）

以下变更无论层级，必须先问人并获同意再动手：新增依赖（运行时/开发）；DB schema/迁移；
CI/发布配置；评测基线/阈值/judge 校准种子；新增外部写操作；放宽硬约束或修改本文件。
L2 变更还必须先填 `docs/specs/TEMPLATE.md`（一页纸规格，人写意图与验收，批准后才动代码）。

## 3. 变更流程（每次迭代必须走）

1. 读本文件 → 目标 skill 的 SKILL.md 全文。
2. 检索 `docs/decisions/` 相关 ADR + `evals/report.json` confusion 列表（历史误路由）。
3. 提案 = skill 变更 + CASES 新增用例同一提交。
4. 跑门禁（§6）。
5. 按 §2 路由。
6. 回写：新决策→ADR；平台口径变化→更新 SKILL.md 并注明时间；误路由→修 description 触发词。

## 4. 沉淀地图

- `docs/decisions/`：生态设计决策。
- `docs/evaluation.md`：适用性评估（按需检索）。
- `evals/report.json`：路由基线与 confusion badcase（每次迭代对照）。
- 各 SKILL.md：该 skill 的行为边界（跑评测验证，不靠记忆）。
- `docs/specs/`：一页纸需求规格（L2 强制；人写意图+验收，agent 写实现+回归）。
- `docs/badcases/`：人工纠正 → 候选评测用例回流（模板见 docs/badcases/TEMPLATE.md）。

## 5. 坑（已知误导点）

- SKILL.md 读用 `utf-8-sig`、写用 `utf-8`；BOM 会成为正文内容。
- frontmatter.name 必须与目录名一致（小写-连字符 ≤64 字符）；validate_repo 强制。
- eval_triggers 是**词面代理评测**：语义改写漏检是已知局限（confusion 列表）；

  禁止为追 100% 放宽门禁或把用例改成照抄 description。

- tag 必须等于 plugin.json version（release CI 强制）；许可是 MIT（徽章/manifest 一致）。
- 安装脚本 install.ps1 语法被 CI 检查；改它要过 pwsh parse。

## 6. 验证命令

```bash
python scripts/validate_repo.py
python scripts/eval_triggers.py --gate     # ≥85% 且 28/28 覆盖
npx -y markdownlint-cli2 "**/*.md"
python scripts/check_agents_md.py
```
