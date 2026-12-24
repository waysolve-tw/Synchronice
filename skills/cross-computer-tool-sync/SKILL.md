---
name: cross-computer-tool-sync
description: 讓多台電腦的 Claude 擁有同一組 skill、plugin 與 MCP：盤點、比對、補裝、驗證。用於「同步工具到所有電腦」、「盤點兩台電腦的 skill 和 MCP」、「新電腦裝同一組工具」、"sync my Claude tools across computers"。
---

# 跨電腦工具同步

目標：每台電腦都有同一組工具，而且實際驗證過能用。依序做：定範圍、盤點、比對、補裝、驗證、記錄。

只要求盤點時，做到比對就停，不要安裝。要求同步或安裝時，可直接補裝缺少的項目。移除、降版、撤銷金鑰一律先問。

## 1. 定範圍

- 列出目標電腦，並用 hostname 確認目前操作的是哪一台。連不到的電腦要明講，不可當成已同步。
- 決定基準清單：優先用使用者指定的清單或先前的紀錄；沒有時，用各台工具的聯集，並說明這個假設。
- 每個項目記下：名稱、類型、官方來源、版本、scope、執行環境需求。
- 透過遠端工作階段操作另一台時，把完整步驟與下方的安全規則一起交給它，因為它看不到這裡的對話。

## 2. 盤點（唯讀）

安全規則：
- 只輸出名稱、版本、scope 與狀態。不要輸出 env、args、headers、permissions 或整份設定檔。
- 不要直接顯示 `claude mcp list` 或 `claude mcp get` 的原始輸出。前者會印出啟動參數，後者還會印出環境變數，兩者都可能含金鑰。
- 意外看到明文金鑰時，不要複述內容，只告知使用者位置，並建議撤銷後重發。

Windows 用 Windows PowerShell 5.1（`powershell.exe`）執行：

```powershell
$c = if ($env:CLAUDE_CONFIG_DIR) { $env:CLAUDE_CONFIG_DIR } else { Join-Path $HOME '.claude' }
$j = if ($env:CLAUDE_CONFIG_DIR) { Join-Path $c '.claude.json' } else { Join-Path $HOME '.claude.json' }
"[host] $(hostname) / Claude Code $(claude --version)"
"[plugins]"
claude plugin list --json | ConvertFrom-Json | ForEach-Object { $_ } |
  ForEach-Object { "$($_.id) $($_.version) $($_.scope) enabled=$($_.enabled)" }
"[personal skills]"
Get-ChildItem (Join-Path $c 'skills') -Directory -ErrorAction SilentlyContinue |
  Where-Object Name -ne 'synced' | ForEach-Object Name
"[account skills synced to this computer]"
Get-ChildItem (Join-Path $c 'skills\synced') -Directory -ErrorAction SilentlyContinue | ForEach-Object Name
Add-Type -AssemblyName System.Web.Extensions
$s = New-Object System.Web.Script.Serialization.JavaScriptSerializer
$s.MaxJsonLength = [int]::MaxValue
try { $d = $s.DeserializeObject([IO.File]::ReadAllText($j)) } catch { $d = $null; "PARSE_FAILED: .claude.json" }
if ($d) {
  "[mcp user scope]"
  if ($d['mcpServers']) { $d['mcpServers'].Keys }
  "[mcp local scope: only that folder]"
  if ($d['projects']) { foreach ($p in $d['projects'].Keys) {
    $m = $d['projects'][$p]['mcpServers']
    if ($m -and $m.Count) { "$p => $($m.Keys -join ', ')" }
  } }
}
"[mcp status]"
claude mcp list 2>$null | ForEach-Object {
  if ($_ -match '^(.+?): ') {
    $n = $Matches[1]
    $st = 'Unknown'
    foreach ($k in 'Failed to connect','Needs authentication','Pending approval','Not checked','Connected') {
      if ($_ -like "*$k*") { $st = $k; break }
    }
    "$n => $st"
  }
}
```

macOS 與 Linux 做同樣的檢查，同樣只印名稱。

另外檢查：
- Claude Desktop 的 MCP 與擴充套件和 Claude Code 分開管理。有裝置資訊工具時用它查，否則請使用者看 Claude Desktop 的設定頁。
- 基準清單中的獨立 CLI 是否能執行，以及版本。
- 專案資料夾中的 `.mcp.json`、`.claude/skills` 與 `.claude/settings*.json`，找出只在該專案有效或在該專案被停用的項目。

## 3. 比對

做一張表：每列一個工具，每欄一台電腦，標示「版本／缺少／版本不同／已停用／scope 不對／連線失敗」。

同時標明每個工具在哪裡能用，不要把「裝好了」說成「所有對話都能用」：

| 裝在哪裡 | 能用的範圍 |
| - | - |
| `~/.claude/skills` 的個人 skill | 這台電腦的所有 Claude Code 專案；Cowork 與雲端對話不能用 |
| claude.ai 帳號啟用的 skill | 帳號內的對話；Claude Code 以同一 claude.ai 帳號登入時會在背景下載，用 API key 登入則不會。以盤點結果為準 |
| user scope 的 plugin 與 MCP | 這台電腦的所有 Claude Code 專案，每台都要裝 |
| local 或 project scope 的 MCP | 只有該專案 |
| claude.ai connector | 帳號內的對話；用同一帳號登入的 Claude Code 也能用 |

帳號層級能解決的就用帳號層級，少裝幾次。純文字的 skill 適合上傳到帳號；需要本機程式的工具則每台安裝。產品行為會變，與實測不符時以實測和官方文件為準。

## 4. 補裝

1. 先備份 `~/.claude/settings.json` 與 `~/.claude.json`，檔名加日期。備份也可能含金鑰，不可上傳或提交到 git。
2. 到官方 README 確認安裝指令、最新版本與執行環境需求，不要憑記憶。確認套件名稱與來源 repo 相符，避免裝到仿冒套件。
3. 一律裝在 user scope，各台裝同一版本：
   - Plugin：`claude plugin marketplace add <owner/repo>`，再 `claude plugin install <plugin>@<marketplace> --scope user`
   - MCP：`claude mcp add --scope user <name> -- <command> [args]`。不加 `--scope user` 時預設是 local，只有目前資料夾能用。
   - Skill：依官方方式裝到 `~/.claude/skills/<name>/`
   - 工具自帶安裝程式時，先跑 dry-run，確認會改哪些檔案。
4. 需要金鑰的工具，請使用者在該台電腦自行輸入。不要在電腦之間複製金鑰或整份設定檔。
5. 只補缺少的項目，不重裝或移除其他工具。

常見的坑：
- 同一個 plugin 在不同 marketplace 的版本可能不同，安裝前先比對。
- 系統的 Node 或 Python 太舊時，不要動系統版本。另外裝一份給該工具專用，並記下位置，提醒使用者不可刪除。
- 在 Windows 上，從 Claude Desktop 啟動的程序寫入 AppData，可能被導向應用程式的私有空間，導致其他程式找不到。工具要裝在家目錄下、AppData 以外的位置。
- npm 可能擋下套件的安裝腳本。安裝看似成功但功能不完整時，檢查安裝輸出，並回報哪個功能沒測。
- 帳號的 skill 沒有同步到某台電腦時，先更新 Claude Code，再請使用者執行 `claude` 並輸入 `/login`。版本太舊或登入過期都會讓同步失效。
- 放在 `~/.agents/skills` 的 skill，Claude Code 不會讀取，盤點時不可算成已安裝。
- MCP 顯示「Not checked」時，通常是該資料夾還沒按「信任」，不是安裝失敗。
- `claude mcp add-from-claude-desktop` 只支援 macOS 與 WSL，原生 Windows 要逐一新增。

## 5. 驗證

每台都要做：
1. 重跑盤點，確認版本、scope 與啟用狀態符合基準。
2. 在一個與現有專案無關的資料夾再查一次 plugin 與 MCP，確認不是只在某個專案有效。
3. 每個新裝的工具實際跑一次最小功能。「Connected」只代表連得上，不代表功能正常。
4. 請使用者重開 Claude Desktop 並開新對話，因為已開啟的對話可能不會載入新工具。

## 6. 回報與記錄

- 先說結論：哪幾台已一致，哪幾台還沒。
- 附上比對表，列出失敗、略過、沒測的項目，以及使用者要做的事。
- 有專案記憶或筆記時，記下每台的工具、版本、安裝位置、備份位置與日期，供下次當基準。不要記錄金鑰。
