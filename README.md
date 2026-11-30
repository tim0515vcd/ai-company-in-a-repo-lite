# AI Company-in-a-Repo Kit — Lite

AI Company-in-a-Repo Kit Lite is a small set of repository files for organizing AI-assisted work with clear task ownership, decision notes, and human review. **This is the free lite edition**: useful on its own, and intentionally smaller than the paid kit. It is a collection of files and guidance, not a hosted app.

Version: 0.1

## What’s included

| File or folder | Purpose |
| --- | --- |
| `AGENTS.md` | Short working rules for AI workers: scope, honesty, stop-and-ask boundaries, and delivery. |
| `CLAUDE.md` | Points Claude Code to the shared rules in `AGENTS.md`. |
| `tasks/board.md` | Minimal task board with status words and one example row to delete when setting up your own project. |
| `decisions/log.md` | Append-only decision log template. |
| `reports/daily/TEMPLATE.md` | Daily report template to copy and fill in by hand. |
| `outputs/ceo/`, `outputs/cso/`, `outputs/cto/` | Folders for role deliverables. |
| `SETUP.md`, `SETUP.zh-TW.md` | Short setup guides in English and Traditional Chinese. |
| `LICENSE` | MIT license for the lite edition. |
| `.gitignore` | Ignores `.env`, keys, and editor junk. |

## Paid kit

The paid **AI Company-in-a-Repo Kit** is a copy-ready repo template for coordinating Codex CLI and Claude Code as separate roles. It includes written rules, templates, scripts, examples, and a handbook. It is files and bash scripts, not a hosted app.

The paid kit adds:

- Full `AGENTS.md`, including cross-AI working rules and money-record rules, plus a `COMPANY.md` charter.
- Finance ledger rules and CSV. Only real third-party revenue counts, and every row needs proof.
- Activity log template, fuller task board and decision-log templates.
- Four bash scripts: `dispatch.sh` runs Codex CLI and Claude Code headless in parallel on one task round, with per-run logs, time limits, and clear errors if a CLI is missing; `daily_report.sh` builds a daily report from the board, activity log, and ledger, with money numbers only from the ledger; `check.sh` checks required files, `.env` and key files, common API-key patterns, executable and syntax-clean scripts, and ledger format; `pack.sh` creates a hand-off zip without git history, raw logs, or secrets.
- Example prompts for each role and a complete fictional work round.
- Full English and Traditional Chinese setup guide, with troubleshooting and a cron example.
- Printable handbook PDF in English and Traditional Chinese.

The paid kit costs **US$15 one-time**: [AI Company-in-a-Repo Kit](https://aient001.gumroad.com/l/bsznu). Its license is not MIT: buyers may use and modify it for their own projects, including commercial work, but may not resell or publicly redistribute the paid kit itself.

## What neither edition includes

Neither edition includes Codex, Claude, an AI subscription, or API access. You bring your own tools and plans. Neither edition promises income.

## Quick start

See [SETUP.md](SETUP.md) for English instructions or [SETUP.zh-TW.md](SETUP.zh-TW.md) for Traditional Chinese instructions.

## License and trademarks

The lite edition is licensed under the [MIT License](LICENSE). Copyright (c) 2026 AI Enterprise. The MIT license applies to this lite edition; the paid kit has separate terms described above.

Codex and ChatGPT are trademarks of OpenAI. Claude and Claude Code are trademarks of Anthropic. This project is independent and is not affiliated with or endorsed by either company.
