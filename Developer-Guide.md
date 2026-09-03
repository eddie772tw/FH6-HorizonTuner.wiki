# Developer Guide：開發者指南

本頁是給想從 source build、維護功能或建立自訂 HUD 的開發者。Wiki 內容以目前 `main` 的可觀察行為為準；若 source、Release artifact 與文件不一致，請先確認版本與 commit，再提出修正。

## Repository 導覽

```text
backend/                 FastAPI、telemetry、session、tuning、MCP、設定與匯出
frontend/                React/Tauri UI、Dashboard、Tuning、HUD、Settings
hud_overlay/             內建 HUD package 與共用 telemetry/media 元件
docs/                    校準、MCP、portable HUD、release 與開發交接文件
src-tauri/                Tauri shell、sidecar、更新與 Windows release 整合
.github/workflows/        CI、測試、installer/portable 與 updater artifacts
ref/FH6-HorizonTuner.wiki/  GitHub Wiki 的獨立 Git repository
```

主要 UI 入口分成 Full 與 Lite 兩條產品路徑：Full 提供 Telemetry、Tuning、Car Parameters、HUD Overlay、Settings；Telemetry 內含 Live/Dashboard、Post-Race Analysis 與 Drag Test。Lite 保留 Dashboard、HUD Overlay 與 Settings 的輕量路徑。

## 資料與功能邊界

- UDP Data Out 是 telemetry 的輸入邊界；backend 解析後供 Dashboard、HUD、recording、analysis 與診斷使用。
- WebSocket 是即時 UI/HUD 更新通道；歷史 session、capture 與 drag data 則走有界 HTTP 查詢。
- SQLite/使用者資料目錄保存設定、race sessions、tuning captures、car parameters 與 drag records。
- Tuning solver 產生建議，不代表已向遊戲寫入設定；實際套用與路測仍在遊戲內完成。
- MCP 是 localhost read-only 對外查詢邊界，不應新增遊戲控制、任意 SQL 或第二個 UDP receiver。
- HUD package 以 `/hud/` 內建與 `/hud_user/` 使用者覆蓋分層；package 不能依賴 launcher 的固定 style 清單。

## 本機開發

請先閱讀 Repository 根目錄的 README、`.agents/AGENTS.md` 與 `.agents/rules/workspace.md`，再依目前 package manager 與 workflow 使用安裝/測試指令。常用的低風險檢查包括：

```powershell
# Frontend syntax/type/test checks（依 package scripts 為準）
pnpm --dir frontend install --frozen-lockfile
pnpm --dir frontend run build

# Python compile/import-level checks
python -m compileall backend

# Markdown whitespace check
git diff --check
```

實際 CI 仍可能包含 Python tests、Node tests、Tauri build、artifact pairing 與 updater signature 檢查；本機完成單一命令不代表完整 release readiness。變更 runtime、release 或 deployment 行為時，應以對應的 workflow 與審查規則為準。

## 自訂 HUD 開發提示

最小 package 至少需要：

```text
hud_overlay/my-hud/
  index.html
  assets/
```

建議提供 `author.json`，並使用既有 shared telemetry contract。不要把 `shared`、`assets`、`telemetry`、`common`、`fonts`、`css` 或 `js` 當作 style ID。HUD 的細節請依序閱讀 [[HUD 開發指引|HUD-Overlay-Development]]、[[HUD Shared Core|HUD-Shared-Core]]、[[HUD Telemetry Cards|HUD-Telemetry-Cards]] 與 [[HUD 樣式參考|HUD-Style-Reference]]；需要逐行對照時再看 source 中的 `hud_overlay/HUD_DEVELOPMENT_GUIDE.md`。

## 文件維護原則

- GitHub Wiki 適合 onboarding、操作流程、故障排除與使用者導向的長文；精確的 API/程式契約仍應保留在 source/docs。
- 版本敏感資訊（port、artifact 名稱、工具數量、內建 style）要在更新 main 功能時一起檢查。
- calibration priors、community evidence 與 in-game capture 必須標示信心層級；未驗證資料不可寫成確定的遊戲常數。
- Wiki 頁面使用 GitHub Wiki 原生頁面連結；新增/改名頁面後要同步檢查 `_Sidebar.md` 與所有反向連結。
- 中文是主要說明語言；English 與日本語摘要至少應保留安裝、核心功能與限制，避免不同語系形成互相矛盾的承諾。
- HUD 文件採「總覽 → 開發指引 → Shared Core / Telemetry Cards → Style Reference」分層；共用契約變更時要同步檢查下游樣式與這四頁。

## Wiki 的 Git 工作流

Wiki 是獨立 repository，位於：

```text
ref/FH6-HorizonTuner.wiki
```

在該資料夾內直接使用既有 Git 方法：

```powershell
git status
git pull --ff-only origin master
git diff --check
git add Home.md _Sidebar.md _Footer.md *.md
git commit -m "docs: update wiki"
git push origin master
```

Wiki live site 只呈現其預設分支；本專案目前使用 `master`。若要批次更新，先確認 dirty worktree 與其他協作者的 ownership，避免覆蓋未提交內容。主 Repo 的 branch、PR 與 Wiki repo 的 commit 是兩套 Git 狀態，請分開回報。

## English

The repository is split into backend, frontend/Tauri UI, HUD packages, docs, and release workflows. UDP telemetry enters through the backend, while WebSocket serves live UI/HUD updates and bounded HTTP queries serve history. Tuning solvers produce recommendations only; MCP is localhost read-only; the Wiki is a separate Git repository under `ref/FH6-HorizonTuner.wiki` on `master`. Validate docs links and version-sensitive claims when `main` changes.

## 日本語

Repository は backend、frontend/Tauri UI、HUD package、docs、release workflow に分かれています。UDP telemetry は backend に入り、WebSocket は live UI/HUD、履歴は範囲付き HTTP query が扱います。Tuning solver は提案のみで、MCP は localhost read-only です。Wiki は `ref/FH6-HorizonTuner.wiki` の独立 Git repository で、`master` を公開ブランチとして管理します。
