# 設定指南

時間估計：約 10 分鐘。實際設定時間會因情況而異。

## 事前準備

- Git，以及 Linux、macOS 或 Windows（搭配 WSL）上的終端機。
- 已安裝並登入 Codex CLI 和 Claude Code。請參閱 [Codex CLI 說明文件](https://developers.openai.com/codex/cli)及 [Claude Code 設定指南](https://docs.claude.com/en/docs/claude-code/setup)。
- 自行準備 AI 工具所需的方案。本儲存庫不包含訂閱或 API 存取權。

如果 `which codex claude` 沒有輸出，但兩個工具都已安裝，它們可能位於 `~/.local/bin`。在目前的終端機工作階段將該目錄加入 PATH：

```bash
export PATH="$HOME/.local/bin:$PATH"
```

## 開始你的專案

將此儲存庫資料夾複製到新位置，作為你的專案資料夾。在複製後的資料夾中編輯 `tasks/board.md`：刪除範例列，並加入一項小型且實際的任務，例如 `T-001`。

如果你要從這份複本建立全新的公司儲存庫，請在編輯任務看板後初始化 git，讓第一個提交包含你的任務，而不只是範例：

```bash
git init
git add .
git commit -m "Start project"
```

如果你已經用 git clone 取得這個儲存庫，請沿用既有的 git 歷史記錄，不要再次執行 git init。

## 手動執行 AI

在儲存庫資料夾中，指定清楚的任務，並要求 AI 遵循 `AGENTS.md` 和 `tasks/board.md`。

```bash
codex exec --sandbox workspace-write "Handle T-001. Read AGENTS.md and tasks/board.md first, then complete only the assigned task."
```

```bash
claude -p "Handle T-001. Read AGENTS.md and tasks/board.md first, then complete only the assigned task." --permission-mode acceptEdits --output-format text
```

使用 `git status && git diff` 檢查變更，並檢查交付內容中的網址。將決策記錄在 `decisions/log.md`。由任務負責人或 CEO 將任務設為 `done`；工作者則設為 `review`。你也可以複製 `reports/daily/TEMPLATE.md`，手動填寫每日日報。

帳戶、付款、簽署條款、發布內容及聯絡他人，始終都必須由人類處理。
