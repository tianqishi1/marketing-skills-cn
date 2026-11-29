# Changelog

All notable changes to this project will be documented in this file.
The format is based on [Keep a Changelog](https://keepachangelog.com/), and this project adheres to [Semantic Versioning](https://semver.org/).
Tags must equal `.claude-plugin/plugin.json` version (enforced by CI).

## [1.0.1] - 2026-11-30

### Added

- AI-native boundary system: `AGENTS.md` (mission / hard limits / risk tiers / change workflow / traps / verification) + `docs/decisions/` ADR sediment.
- `scripts/check_agents_md.py` attention-budget check wired into CI.
- Ask-first layer in `AGENTS.md` (deps / CI & release config / eval baselines require human approval first).
- `docs/specs/` one-page requirement spec template (mandatory for L2 changes).
- `docs/badcases/` human-correction backflow entry point (trigger-routing and skill-output quality).
- `ROADMAP.md` and this changelog.

## [1.0.0] - 2026-11-27

First tagged release.

### Added

- 28 China-marketing agent skills (Codex / Claude Code compatible): Ocean Engine / Qianchuan, Tencent Ads, Kuaishou, Baidu, Xiaohongshu, e-commerce ads, content generation, KOL seeding, livestream, WeCom private-domain ops, Baidu SEO, social search, domestic AI-search visibility (GEO), Advertising-Law compliance.
- Zero MCP dependencies: every skill ships a data contract (platform export CSV/Excel), workflow, thresholds, output templates and hard constraints.
- `install.ps1` for Codex / Claude Code skill directories; `scripts/validate_repo.py` structural validation.
- Trigger-routing eval gate in CI: 56 cases / 28 skills, >=85% accuracy and full coverage required.
- Release workflow: tag push auto-packages skills zip (tag must equal plugin.json version).
