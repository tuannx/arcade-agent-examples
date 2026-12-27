# Autoharness for maintainers

> **Onboard via your AI agent:** Feed [`https://github-atlas.com/onboard.md`](https://github-atlas.com/onboard.md) into Claude Code, Codex, Cursor, or ChatGPT — it reads the site and routes you straight to the right architecture review, language pack, or Action.

Run this on your repo first:

```yaml
# .github/workflows/arch-drift.yml
- uses: arcade-agent/arcade-agent/actions/analyze@v0.4.2
```

Or locally in 2 minutes:

```bash
pip install "arcade-agent[languages]"
arcade analyze . --report report.html
```

## Latest runs — numbers first

| Repo | Entities | Time | Latest PR verdict |
|---|---|---|---|
| [Django](https://tuannx.github.io/django/) | 10,881 | 6.3s | django/django#18036 — SAFE FEATURE |
| [React](https://tuannx.github.io/react/) | 7,861 | 8.4s | facebook/react#37187 — SAFE, -19,239 lines |
| [Vue](https://tuannx.github.io/core/) | 1,630 | 1.4s | vuejs/core#15633 — 5 SHIFTS |
| [SkillEvaluator](https://tuannx.github.io/arcade-agent-examples/reports/skillevaluator.html) | 3,339 | 1.8s | pinned tuannx/SkillEvaluator@f32c884 |

Each number links to a fork Pages with the full report. Report is the product.

Latest OSS evaluations (Neon, AWS JDBC Wrapper, CloudNativePG): [docs/oss-evaluations-2026-11.md](docs/oss-evaluations-2026-11.md)


## What the harness does daily

1. Scan upstream PRs: >500 lines, >20 files, >15 comments
2. Run `changelog_architecture` base vs head in 2-8 minutes
3. Publish ADHD report to the fork Pages — 5 lines to read
4. Mention upstream as `facebook/react#37187` in this repo only
5. Maintainer decides. No bot comments upstream.

## Try a scenario in 1 command

```bash
make synthetic  # 0.2s, 2 smells → 0
make all        # all scenarios, reports in docs/reports/
```

## For maintainers

1. Add the workflow above — 2 minutes, no code change
2. Next PR gets 1 comment: verdict, 3 numbers, 1 thing to look at
3. Remove the workflow to opt out. No lock-in.

MIT · [arcade-agent](https://github.com/arcade-agent/arcade-agent)

## Explore 463-Repo Comparison & Micro-Labs

[![Change Atlas](https://github-atlas.com/badge/openai/codex.svg)](https://github-atlas.com/compare.html?utm_source=github)

Compare architecture health, DX/AX, and supply-chain trust signals across **8 major OSS categories (463 repos)** on **[Change Atlas Ecosystem Compare](https://github-atlas.com/compare.html?utm_source=github)**, inspect the **[24-axis Language Matrix](https://github-atlas.com/insights.html?view=languages&utm_source=github)**, or browse low-answer agent Q&A patterns at **[Change Atlas Q&A](https://github-atlas.com/qa.html?utm_source=github)**. Companion MCP configs: [`AIKitLLC/github-atlas`](https://github.com/AIKitLLC/github-atlas).
