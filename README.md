# Synchronice

讓你每一台電腦上的 Claude 都有同一組工具（skill、plugin、MCP）的 Claude skill。

裝好後，用一句話請 Claude 盤點各台電腦、找出差異、補裝缺少的工具，並確認真的能用。

## 目錄

1. [它會做什麼](#它會做什麼)
2. [安裝前準備](#安裝前準備)
3. [安裝](#安裝)
4. [確認安裝成功](#確認安裝成功)
5. [使用方式](#使用方式)
6. [多台電腦怎麼操作](#多台電腦怎麼操作)
7. [安全設計](#安全設計)
8. [更新與移除](#更新與移除)
9. [常見問題](#常見問題)
10. [限制與測試狀態](#限制與測試狀態)

## 它會做什麼

| 步驟 | 內容 | 會不會改動電腦 |
| - | - | - |
| 1. 定範圍 | 確認有哪些電腦、要以哪份工具清單為準 | 不會 |
| 2. 盤點 | 列出每台的 skill、plugin、MCP、版本與狀態 | 不會 |
| 3. 比對 | 做成對照表，標出缺少、版本不同或無法連線的項目 | 不會 |
| 4. 補裝 | 先備份設定，再安裝缺少的工具 | 會 |
| 5. 驗證 | 重新盤點，並實際執行每個新裝的工具 | 可能產生測試檔 |
| 6. 記錄 | 整理結果，供下次當基準 | 依你的要求 |

只要求「盤點」時，做到第 3 步就會停。

## 安裝前準備

- 每台電腦都要有 Claude Code：可用 Claude Desktop 的 Code 分頁，或在終端機執行 `claude`。盤點與補裝會用到 `claude` 指令，所以終端機也要能執行它。
- 盤點腳本適用於 Windows，使用系統內建的 Windows PowerShell 5.1。

在終端機確認版本：

```powershell
claude --version
```

想讓帳號裡的 skill 自動同步到終端機的 Claude Code，需要 2.1.273 以上，並用 claude.ai 帳號登入。版本太舊時執行 `claude update`。

## 安裝

擇一即可。有多台電腦時建議用方法 A，只要裝一次。

### 方法 A：裝到 claude.ai 帳號

1. 下載 [synchronice.zip](https://github.com/waysolve-tw/Synchronice/raw/main/synchronice.zip)，不要解壓縮。
2. 到 claude.ai 的 **Settings > Capabilities**，確認「Code execution and file creation」已開啟（新版介面的名稱是「Create and edit files」）。
3. 依你看到的介面上傳：
   - 側邊欄有 **Plugins**：點 **Plugins > Add > Upload plugin**，選擇剛下載的 ZIP。
   - 側邊欄有 **Customize**：點 **Customize > Skills > + > Create skill > Upload a skill**，選擇剛下載的 ZIP。
4. 確認 `synchronice` 的開關已開啟。
5. 在每台電腦的終端機執行 `claude`，輸入 `/login`，用同一個 claude.ai 帳號登入，然後關閉並重開 Claude Code。

### 方法 B：只裝在一台電腦的 Claude Code

**Windows**：在 PowerShell 貼上：

```powershell
$d = "$HOME\.claude\skills\synchronice"
New-Item -ItemType Directory -Force $d | Out-Null
Invoke-WebRequest -UseBasicParsing "https://raw.githubusercontent.com/waysolve-tw/Synchronice/main/skills/synchronice/SKILL.md" -OutFile "$d\SKILL.md"
```

**macOS 或 Linux**：在終端機貼上：

```bash
mkdir -p ~/.claude/skills/synchronice
curl -fsSL https://raw.githubusercontent.com/waysolve-tw/Synchronice/main/skills/synchronice/SKILL.md -o ~/.claude/skills/synchronice/SKILL.md
```

其他電腦要各做一次。用這個方法安裝的 skill，一般聊天、Cowork 和雲端對話都用不到。

## 確認安裝成功

1. 在終端機執行 `claude`，輸入 `/skills`，清單中應該有 `synchronice`。
2. 沒看到時，輸入 `/reload-skills`，或重開 Claude Code。

## 使用方式

在 Claude Code 開新對話，直接說你要做什麼，或先輸入 `/synchronice` 再接著說。

**只想看現況，不要改動**

> 盤點這台電腦的 skill、plugin 和 MCP，不要安裝任何東西

**讓所有電腦一致**

> 盤點我的兩台電腦，以工具比較多的那台為準，把另一台缺少的補裝起來

**設定新電腦**

> 這是新電腦，照這份清單安裝同一組工具：（貼上另一台的盤點結果）

**新增一個工具到每台電腦**

> 把 <工具名稱或 GitHub 網址> 裝到我所有的電腦，並驗證能用

盤點輸出的格式如下（內容為範例）：

```text
[host] MY-PC / Claude Code 2.1.357 (Claude Code)
[plugins]
example-plugin@example-marketplace 1.0.0 user enabled=True
[personal skills]
example-skill
[account skills synced to this computer]
[mcp user scope]
example-server
[mcp local scope: only that folder]
[mcp status]
example-server => Connected
```

- `user` 表示這台電腦的所有專案都能用。
- `[mcp local scope]` 底下的項目只有該資料夾能用。
- `Connected` 只表示連得上，不表示每個功能都正常。

## 多台電腦怎麼操作

Claude 只能操作目前連得到的電腦，不會自動找到其他台。

1. 在第一台電腦的 Claude Code 說「盤點這台電腦」。
2. 到第二台做同樣的事。
3. 把第一台的結果貼到第二台的對話，說「照這份清單補裝缺少的工具」。
4. 完成後，在第二台再盤點一次，確認結果一致。

如果你的 Claude 對話能透過 Remote Control 等功能連到其他電腦，可以直接請它依序處理每一台。

## 安全設計

- 盤點只輸出名稱、版本、範圍與狀態，不會印出啟動參數、環境變數或 API key。
- 補裝前會先備份 Claude 的設定檔。備份可能含有金鑰，不要上傳或分享。
- 移除、降版和撤銷金鑰前，都會先問你。
- 不會在電腦之間複製金鑰。需要金鑰的工具，由你在該台電腦自己輸入。

這些是寫給 Claude 的指示，不是系統層級的限制。Claude 要求執行指令時，仍請先看過再允許。

## 更新與移除

| | 方法 A（帳號） | 方法 B（單台電腦） |
| - | - | - |
| 更新 | 下載新的 ZIP 重新上傳 | 重新執行安裝指令 |
| 移除 | 在帳號的 skill 清單關閉或刪除 `synchronice` | 刪除 `~/.claude/skills/synchronice` 資料夾 |

移除這個 skill，不會移除它先前幫你安裝的工具。

## 常見問題

**上傳 ZIP 失敗**
請直接上傳下載的 `synchronice.zip`。ZIP 的最上層必須是 `synchronice` 資料夾，不能只壓縮 `SKILL.md`。

**帳號裡有這個 skill，但電腦的 Claude Code 看不到**
更新 Claude Code，執行 `claude` 並輸入 `/login`，再重開。版本太舊或登入過期都會讓同步失效。

**輸入 `/synchronice` 沒有反應，或出現兩個同名項目**
可能同時用了方法 A 和 B。留一個就好，或輸入帳號版的完整名稱 `/anthropic-skills:synchronice`。

**工具裝好了，但對話裡用不到**
重開 Claude Desktop，再開新對話。仍然沒有時，請 Claude 檢查它是不是只裝在某個專案。

**MCP 顯示 `Not checked`**
通常是還沒信任該資料夾。在那個資料夾執行 `claude`，選擇信任後再查一次。

**網頁或手機上的 Claude 用不到某些工具**
需要本機程式的工具只能在裝有它的電腦上使用。

## 限制與測試狀態

- 盤點腳本已在 Windows PowerShell 5.1 搭配 Claude Code 2.1.357 測試。
- macOS 與 Linux 沒有附盤點腳本，由 Claude 自行執行同樣的檢查，尚未測試。
- 補裝流程依實際安裝經驗整理，尚未用這個 skill 從頭跑過。
- Claude 的介面與指令會更新，與本文不同時，以[官方說明](https://support.claude.com/en/articles/12512180-use-skills-in-claude)為準。

## 檔案結構

```text
Synchronice/
├── README.md
├── synchronice.zip          # 方法 A 上傳用，內容與下方資料夾相同
└── skills/
    └── synchronice/
        └── SKILL.md         # skill 本體
```
