# FH6-HorizonTuner Wiki

FH6-HorizonTuner 是《極限競速：地平線 6》的即時遙測分析、車輛調校、賽車 HUD 與賽後資料分析工具。

本 Wiki 以繁體中文為主要說明語言，並在各頁提供 English / 日本語的重點摘要。完整的程式碼、測試、技術研究與開發規範仍以 [GitHub Repository](https://github.com/eddie772tw/FH6-HorizonTuner) 為準。

> 文件對照：`main` `ec7d769`；已發布的 v1.6.1 tag 指向 `2426238830a776717ca23173677adc26f4bae074`，包含 Rust backend / MCP Beta。
> 狀態：Rust backend 已隨 v1.6.1 Beta 發布。[PR #443](https://github.com/eddie772tw/FH6-HorizonTuner/pull/443) 仍為 OPEN、未合併或發布；該 PR 補強 Rust 原生媒體與功能契約、加入 Rust Agent CLI，並移除剩餘 Python backend runtime。PR 內容不代表已發布功能。

## 從這裡開始

- [[Onboarding：先了解工具與使用路徑|Onboarding]]
- [[Get Started：下載、設定與第一次啟動|Getting-Started]]
- [[即時遙測 Dashboard|Telemetry-Dashboard]]
- [[Telemetry、啟動與連線排錯|Troubleshooting]]

## 功能導覽

| 功能 | 可以做什麼 |
| --- | --- |
| 即時遙測 | 60Hz UDP Data Out、速度、轉速、檔位、動力、踏板、G-Force、四輪胎溫/滑移、懸吊與 Live Map |
| 車輛調校 | 五步驟 Road、Drift、Rally、Drag 調校流程，包含齒比、底盤、胎壓/定位與 telemetry closed-loop calibration |
| 賽後分析 | Session、Lap、GPS track heatmap、Lap Delta、車況 Debrief 與 MoTeC i2 橋接 |
| 彈射測試 | 0–100 km/h、0–200 km/h、400 m 測試與歷史結果保存 |
| HUD Overlay | 內建 HUD、可調整元件/縮放/位置/色彩，以及不需重建程式的自訂 HUD package |
| 車輛參數 | 車重、配重、動力、變速箱、輪胎、懸吊可調範圍、空力與 Dyno profile |
| 設定與診斷 | 語言、單位、遙測轉發、錄製、Discord Rich Presence、MCP、OTA 更新、日誌與支援包 |
| MCP | localhost、read-only Streamable HTTP MCP，供 Codex、Claude、Cursor、Cline 等查詢即時與歷史資料 |

## 建議閱讀順序

1. 新使用者：[[Onboarding|Onboarding]] → [[Get Started|Getting-Started]] → [[遙測 Dashboard|Telemetry-Dashboard]]。
2. 想調校車輛：先完成 [[車輛參數|Car-Parameters]]，再閱讀 [[調校工作台|Tuning-Workbench]]。
3. 想使用 HUD：閱讀 [[HUD Overlay|HUD-Overlay]]；要開發或維護則接著看 [[HUD 樣式參考|HUD-Style-Reference]]、[[HUD Shared Core|HUD-Shared-Core]] 與 [[HUD Telemetry Cards|HUD-Telemetry-Cards]]。
4. 想分析跑圈：先開啟錄製，再閱讀 [[賽後分析與 MoTeC|Post-Race-Analysis]]。
5. 想接 AI 工具：閱讀 [[MCP 整合|MCP-Integration]]。

## 重要限制

- 遙測必須由遊戲 Data Out 傳送到本機或指定的 Horizon Tuner 主機；啟動程式本身不會注入遊戲或讀取遊戲記憶體。
- `8000` 是遊戲 UDP telemetry port；`8001` 是開發模式與 Release Build 優先使用的 HTTP/WebSocket port，兩者不可混用。
- Release Build 若 `8001` 被占用，會切換到動態 HTTP port；實際端口請以 Settings、MCP 卡片或 `logs/web_port.txt` 為準。
- 調校結果是計算器建議與可校準模型，不應視為未經實機驗證的絕對 FH6 真值。
- MCP 是 localhost read-only 介面，不會控制遊戲、寫入調校值或建立第二個 UDP listener。

## English

FH6-HorizonTuner is a Forza Horizon 6 telemetry dashboard, tuning workbench, racing HUD overlay, drag-test recorder, and post-race analysis tool. The published v1.6.1 (tag commit `2426238830a776717ca23173677adc26f4bae074`) includes Rust backend / MCP Beta. PR #443 remains open and unreleased; it hardens Rust native media and feature contracts, adds the Rust Agent CLI, and removes the remaining Python backend runtime. The Wiki follows `main` at `ec7d769`; PR-only changes are not released features.

## 日本語

FH6-HorizonTuner は Forza Horizon 6 向けのテレメトリーダッシュボード、チューニングワークベンチ、レーシング HUD、ドラッグテスト、走行後分析ツールです。v1.6.1 には Rust backend / MCP Beta が含まれます。PR #443 は未マージ・未リリースで、Rust の補強、Agent CLI 追加、残存 Python backend runtime の削除を行います。まず [[Onboarding|Onboarding]] と [[Get Started|Getting-Started]] を確認してください。

## 其他入口

- [Repository](https://github.com/eddie772tw/FH6-HorizonTuner)
- [Releases](https://github.com/eddie772tw/FH6-HorizonTuner/releases)
- [Issues](https://github.com/eddie772tw/FH6-HorizonTuner/issues)
- [安全性政策 / Security Policy](https://github.com/eddie772tw/FH6-HorizonTuner/blob/main/SECURITY.md)
- [巴哈姆特討論串 / Forum](https://forum.gamer.com.tw/Co.php?bsn=07697&sn=27644)
