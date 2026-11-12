# Developer Guide：開發者指南

本頁對照原始碼 Tag [v1.8.4](https://github.com/eddie772tw/FH6-HorizonTuner/tree/v1.8.4)（runtime `11.45.26`）。v1.8.4 使用 Rust backend、MCP 與 Agent CLI，產品執行不需要 Python；Python 僅保留給選用維護／發行工具。未來 main 的改動請另外核對，不將未發布 PR 當成 release 功能。

## Repository 導覽

```text
backend-rust/            正式 Rust runtime；sidecar、telemetry、session、tuning、MCP、設定與匯出
backend/                 車庫資源及既有開發資料路徑；沒有 Python server
frontend/                React/Tauri UI、Dashboard、Tuning、HUD、Settings
hud_overlay/             內建 HUD package 與共用 telemetry/media 元件
docs/                    校準、MCP、portable HUD、release 與開發交接文件
frontend/src-tauri/       Tauri shell、sidecar、更新與 Windows release 整合
.github/workflows/        CI、測試、installer/portable 與 updater artifacts
companion/               Android Companion Beta（另行 source build）
```

共享 AppShell 管理工作區與應用程式選單。Full 提供 Live、Tune、Sessions、HUD；Lite 提供 Live、HUD。Linux Full 不提供 HUD；Settings、Appearance、Diagnostics、About 在應用程式選單。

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

# Rust backend contracts
cargo test --locked --manifest-path backend-rust/Cargo.toml
cargo test --locked --manifest-path backend-rust/Cargo.toml --no-default-features

# Markdown whitespace check
git diff --check
```

v1.8.4 使用 Rust backend、MCP 與 Agent CLI，產品執行不需要 Python；Python 僅保留給選用維護／發行工具。Windows 保留原生 WASAPI/GSMTC 與 HUD；Linux x86_64 Full no-HUD AppImage 依 Release 流程發布。macOS 不支援。精確建置方式與平台限制見 [開發指南](https://github.com/eddie772tw/FH6-HorizonTuner/blob/v1.8.4/docs/guides/development.md) 與 [跨平台發行指南](https://github.com/eddie772tw/FH6-HorizonTuner/blob/v1.8.4/docs/guides/cross-platform-release.md)。單一本機命令不代表完整 release readiness。

正式調校公式、資格、readiness 與診斷由 Rust 擁有。前端只做流程、輸入草稿與顯示轉換；凍結的 TypeScript 模型是測試參考，不是 production fallback。桌面、MCP `calculate_tuning_workflow` 與 CLI `solve workflow` 共用 owner。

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

Wiki 是獨立 repository，可在自選的乾淨目錄 clone：

```sh
git clone https://github.com/eddie772tw/FH6-HorizonTuner.wiki.git
cd FH6-HorizonTuner.wiki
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

v1.8.4 uses Rust for the backend, MCP and Agent CLI; Python is optional maintenance tooling. Rust owns production tuning decisions; frozen TypeScript models are test references only. Windows supports Full/Lite and HUD. Linux x86_64 Full no-HUD AppImage follows the separate Release publication flow; macOS is unsupported. Wiki commits live in the separate .wiki.git repository on master.

## 日本語

v1.8.4 の backend、MCP、Agent CLI は Rust です。Python は任意の保守ツールのみです。調整判断の owner は Rust で、凍結 TypeScript モデルはテスト参照です。Windows Full/Lite と Linux x86_64 Full no-HUD の公開状態は Releases で確認し、macOS は非対応です。Wiki は別の .wiki.git の master で管理します。
