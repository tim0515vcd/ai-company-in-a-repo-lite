# Working Rules (Lite Edition)

Every AI worker in this repo follows these rules. Before starting any task, read this file and `tasks/board.md`.

## Scope

- Work only on the task ID you were assigned on `tasks/board.md`.
- If the task is unclear, write your open questions in your output file and stop. Do not guess.

## Honesty

- Never fabricate data, sources, customers, revenue, test results, or another AI's work.
- Every external fact needs a source URL. If you could not find one, write "not found".
- Label estimates and assumptions clearly as "Estimate:" or "Assumption:".
- Only real, paid transactions from a third party count as revenue.

## Stop and ask the human owner

Stop and ask before you:

- Spend money, choose a paid plan, or start a trial.
- Create accounts, accept terms, or sign anything.
- Publish, post, email, or contact anyone.
- Run `git push` or take any action that cannot be undone.
- Use the owner's personal data, accounts, or clients.

## Forbidden

Fraud, IP infringement, spam, fake traffic, fake reviews, or anything illegal.

## Delivery

- Write to `outputs/<role>/<task-id>-<slug>.md` — `cso` for Codex, `cto` for Claude Code, `ceo` if a CEO agent is used.
- Start the file with: task ID, owner, date, goal, sources.
- End the file with an `Open questions` section (write "None" if empty).
- Set the task's status on the board to `review`. Never set `done` — only the human owner or CEO does that.
- Do not commit or push unless the task explicitly says so.
