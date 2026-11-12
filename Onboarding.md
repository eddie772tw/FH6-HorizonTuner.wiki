# Onboarding：先了解工具與使用路徑

本頁先回答「FH6-HorizonTuner 是什麼、我應該從哪裡開始、使用前需要準備什麼」。具體按鈕與設定值請接著閱讀 [[Get Started|Getting-Started]]。

## 這個工具解決什麼問題？

FH6-HorizonTuner 以遊戲提供的 Data Out UDP telemetry 為資料來源，將即時車輛狀態送到桌面介面與透明 HUD。它同時提供：

- 即時駕駛儀表與四輪動態資訊。
- 以車輛參數為輸入的四階段調校工作台。
- 0–100、0–200、400 m 彈射測試。
- Session / Lap 錄製、賽後車況摘要、GPS 路線與圈速差異。
- MoTeC i2 CSV / template / 本機開啟橋接。
- 可自訂的 HUD 套件與音訊/媒體狀態整合。
- localhost read-only MCP，讓 AI 工具讀取目前 telemetry、Session、車輛資料與調校契約。

它不注入遊戲、不修改遊戲記憶體，也不代替遊戲內的調校操作。工具產出的調校建議仍需在遊戲中套用並實際測試。

## 先選擇你的使用路徑

| 你的目的 | 建議路徑 |
| --- | --- |
| 只想看速度、RPM、胎溫和 G-Force | 安裝 Full 或 Lite → [Get Started](Getting-Started) → [Telemetry Dashboard](Telemetry-Dashboard) |
| 想使用透明賽車儀表 | Full 或 Lite → [HUD Overlay](HUD-Overlay) |
| 想計算齒比、懸吊、胎壓與定位 | Full → [車輛參數](Car-Parameters) → [調校工作台](Tuning-Workbench) |
| 想測試直線加速 | Full → [Drag Test](Drag-Test) |
| 想比較跑圈與匯出資料 | Full → [賽後分析](Post-Race-Analysis) |
| 想讓 AI 查詢本機遙測 | 啟用 MCP → [MCP 整合](MCP-Integration) |

Lite 版本只提供 Telemetry Dashboard、HUD Overlay 與 Settings；完整調校、車輛參數、Drag Test 與賽後分析請使用 Full 版本。

Full 的入口是 Live、Tune、Sessions、HUD；Lite 是 Live、HUD。Settings、Appearance、Diagnostics 與 About 由應用程式選單開啟。Linux Full 不提供 HUD。

## 使用前的最小條件

1. Windows Full/Lite，或 Linux x86_64 Full no-HUD；請從 Releases 選擇已有產物的版本。
2. 遊戲能正常啟用 Data Out telemetry。
3. 遊戲與工具在同一台電腦時，使用 `127.0.0.1`；雙設備時，使用執行工具電腦的區域網路 IP。
4. 遊戲 Data Out UDP port 與工具 Telemetry Port 必須一致，預設都是 `8000`。
5. 若使用 MCP，工具必須正在執行且 Settings 中的 MCP Server 必須開啟。

## 資料流概念

```text
Forza Horizon Data Out
        │ UDP 8000
        ▼
FH6-HorizonTuner backend
        │ REST / WebSocket / local MCP
        ├── Full/Lite Dashboard
        ├── HUD Overlay
        ├── Recording / Analysis / Drag Test
        └── MCP clients
```

遊戲 UDP `8000` 與 backend HTTP/WebSocket `8001` 是兩個不同通道。不要把 `http://127.0.0.1:8001` 填入遊戲 Data Out，也不要把 UDP `8000` 當成 MCP URL。

## 第一次成功的判定

第一次啟動不必立刻調整所有功能。先確認：

- 應用程式能開啟。
- Navigation 的 Data Out health 狀態不再顯示 disconnected。
- Telemetry Dashboard 有速度、RPM 或檔位等非零資料。
- Windows 版本若使用 HUD，確認 Overlay 可以啟動且能看到數值更新。
- Settings 的實際 backend port 與你要使用的 MCP URL 一致。

如果這些條件沒有達成，先看 [[排錯頁|Troubleshooting]]，不要先修改 tuning 公式或匯入資料。

## 資料與隱私提醒

- Windows 的 Session、tuning、設定與自訂 HUD 可儲存在可寫的執行檔旁，否則使用 AppData fallback。Linux 使用 Tauri app_data_dir；刪除程式前先備份。
- 支援包可能包含診斷資料。分享前請檢查檔案內容，不要公開私人路徑、帳號或其他敏感資料。
- MCP 只綁定 localhost 使用情境；不要自行將 endpoint 暴露到公網。

## English

FH6-HorizonTuner reads Forza Data Out UDP telemetry and provides dashboards, a four-stage tuning workflow, HUD overlays, drag testing, session analysis, MoTeC integration, and a localhost read-only MCP server. Use Windows Full for all workspaces; Lite has Live/HUD plus shared app settings. Linux Full has no HUD. Begin with [[Get Started|Getting-Started]].

## 日本語

FH6-HorizonTuner は Forza の Data Out UDP テレメトリーを読み取り、ダッシュボード、4 段階チューニング、HUD、ドラッグテスト、走行分析、MoTeC 連携、ローカル read-only MCP を提供します。Windows の全機能は Full、Linux Full は HUD 非対応です。まず [[Get Started|Getting-Started]] を確認してください。
