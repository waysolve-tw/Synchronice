# Synchronice

`cross-computer-tool-sync`：讓多台電腦的 Claude 擁有同一組 skill、plugin 與 MCP 的 Claude skill。流程是定範圍、盤點、比對、補裝、驗證、記錄。

盤點只輸出名稱、版本、scope 與狀態，不會印出啟動參數、環境變數或 API key。

## 安裝

擇一即可：

- **claude.ai 帳號**：下載 `skills/cross-computer-tool-sync/SKILL.md`，在 claude.ai 的 Customize > Skills 上傳。
- **只裝在一台電腦的 Claude Code**：把 `skills/cross-computer-tool-sync` 資料夾複製到 `~/.claude/skills/`。

## 使用

開新對話，輸入例如：

- 盤點兩台電腦的 skill 和 MCP
- 把工具同步到所有電腦

## 測試狀態

- 盤點腳本已在 Windows PowerShell 5.1 搭配 Claude Code 2.1.357 測試。
- macOS 與 Linux 沒有附腳本，也沒有測試。
- 補裝流程依實際安裝經驗整理，尚未用這個 skill 從頭跑過。
