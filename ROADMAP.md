# Roadmap

定位：技能生态入口（流量旗舰）。**平台口径纠错优先**——这是本仓库的核心价值。
版本遵循 SemVer；tag 必须等于 `.claude-plugin/plugin.json` version（CI 强制）；发布见 [CHANGELOG](CHANGELOG.md)。

## v1.1.0（下一步）

- [ ] eval-pipeline LLM judge 评 skill 输出质量试点（首批 3 个 skill，κ>=0.7 校准后才信）
- [ ] 平台事实刷新巡检（千川/万相台/聚光等 2026 现行口径，以用户后台实际为准）
- [ ] 触发路由用例 56 → 80（confusion 列表驱动，误路由当 badcase 修 description）

## v1.2.0

- [ ] 更多平台覆盖（视频号/B站等）与 skill 组合模式
- [ ] skill 输出质量门禁常态化（替代纯词面代理评测）

## 已完成

- [x] v1.0.0：28 个国内营销 skill（零 MCP 依赖，数据契约/流程/阈值/输出模板/硬约束）、install.ps1（Codex/Claude Code）、validate_repo、触发路由评测门禁（56 用例/28 skill，>=85%）、CI、release workflow 自动打包
- [x] AI-native 边界系统：AGENTS.md + ADR + 注意力预算检查；需求规格模板与 badcase 回流入口
- [x] v1.0.1：边界三件套 + ROADMAP/CHANGELOG 文档发布（无 skill 内容变更）

反馈与 badcase：[docs/badcases/](docs/badcases/)；决策记录：[docs/decisions/](docs/decisions/)；需求入口：[docs/specs/](docs/specs/)。
