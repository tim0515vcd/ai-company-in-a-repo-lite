# Setup

Estimate: about 10 minutes. Actual setup time varies.

## Prerequisites

- Git and a terminal on Linux, macOS, or Windows with WSL.
- Codex CLI and Claude Code installed and logged in. Follow the [Codex CLI documentation](https://developers.openai.com/codex/cli) and [Claude Code setup guide](https://docs.claude.com/en/docs/claude-code/setup).
- Your own plans for the AI tools. This repository does not include subscriptions or API access.

If `which codex claude` prints nothing although both tools are installed, they may be in `~/.local/bin`. Add that directory to your PATH for the current shell:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

## Start your project

Copy this repository folder to a new location for your project. In the copied folder, edit `tasks/board.md`: delete the example row and add a small real task, for example `T-001`.

If you are starting a fresh company repository from the copy, initialize git after editing the board so your first commit contains your task rather than only the example:

```bash
git init
git add .
git commit -m "Start project"
```

If you already cloned this repository, continue with its existing git history instead of initializing git again.

## Run an AI by hand

From the repository folder, give the AI a specific task and ask it to follow `AGENTS.md` and `tasks/board.md`.

```bash
codex exec --sandbox workspace-write "Handle T-001. Read AGENTS.md and tasks/board.md first, then complete only the assigned task."
```

```bash
claude -p "Handle T-001. Read AGENTS.md and tasks/board.md first, then complete only the assigned task." --permission-mode acceptEdits --output-format text
```

Review changes with `git status && git diff`. Check any URLs in the deliverable. Record decisions in `decisions/log.md`. The task owner or CEO sets a task to `done`; workers set it to `review`. Optionally copy `reports/daily/TEMPLATE.md` and fill it in by hand.

Accounts, payments, signing terms, publishing, and contacting people always require a human.
