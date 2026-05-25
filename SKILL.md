---
name: opencode-lazy-packs
description: OpenCode 懶人包全集 — 環境建置、MCP 串接、技能安裝，說「安裝懶人包」「opencode 懶人包」時載入
---

# OpenCode 懶人包 — AI Agent 自動安裝入口

當使用者給你這個 repo 網址並說要安裝時，請依以下流程執行：

## 步驟一：認識可用懶人包

這個目錄下有 9 個懶人包：

| 編號 | 檔案 | 說明 | 前置需求 |
|------|------|------|---------|
| 00 | `懶人包/00-環境建置.md` | 安裝 Node.js、OpenCode、Git、GitHub CLI、uv | 無 |
| 01 | `懶人包/01-連接-NotebookLM.md` | 連接 NotebookLM MCP | #00 |
| 02 | `懶人包/02-連接-GitHub.md` | 連接 GitHub CLI + 驗證 push | #00 |
| 03 | `懶人包/03-建立第二大腦-Obsidian.md` | 連接 Obsidian MCPVault | 有 Obsidian vault |
| 04 | `懶人包/04-第二大腦設定指南.md` | 建立第二大腦三層結構 | #03 |
| 05 | `懶人包/05-連接-Firebase.md` | 連接 Firebase MCP | #00 |
| 06 | `懶人包/06-安裝瀏覽器控制.md` | 安裝 Playwright + open-computer-use | #00 |
| 07 | `懶人包/07-開工收工初始化技能.md` | 安裝開工/收工/初始化技能 | #03 |
| 08 | `懶人包/08-生圖.md` | 安裝 draw 生圖技能（gpt-image-2）| OpenAI API Key |

## 步驟二：讓使用者選擇

列出上表給使用者看，然後問：

```
以上是這份懶人包的所有項目。

你可以：
- 輸入「全部」→ 一次安裝全部
- 輸入編號組合 → 例如「00, 01, 03」只裝這三個
- 若有已安裝的項目 → 告訴我跳過

你要安裝哪些？
```

## 步驟三：依序安裝

對使用者選取的每個項目，讀取對應的 MD 檔內容並依照步驟執行。

## 步驟四：安裝後驗證

每安裝完一個，依照該懶人包內的「完成回報格式」回報結果。全部完成後列出總表。

## 補充說明

- `00-環境建置` 幾乎是所有 pack 的前置，建議優先安裝
- 已安裝的工具（如 Node.js、Git 等）安裝時會自動跳過
- 目錄 `scripts/draw.py` 為生圖腳本，安裝懶人包 #08 時會用到
- 技能檔安裝路徑：`~/.config/opencode/skills/<名稱>/SKILL.md`
