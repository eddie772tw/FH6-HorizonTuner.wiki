# FH6-HorizonTuner Wiki

FH6-HorizonTuner 是《極限競速：地平線 6》的即時遙測分析、車輛調校、賽車 HUD 與賽後資料分析工具。

本 Wiki 以繁體中文為主要說明語言，並在各頁提供 English / 日本語的重點摘要。完整的程式碼、測試、技術研究與開發規範仍以 [GitHub Repository](https://github.com/eddie772tw/FH6-HorizonTuner) 為準。

> 文件基準：2026-11-12，v1.8.4 原始碼 Tag，runtime `11.45.26`。Tag 發布不等於安裝檔與 OTA 已發布；下載資產以 [GitHub Releases](https://github.com/eddie772tw/FH6-HorizonTuner/releases) 為準。完整變更見 [[v1.8.4 Release Note|Release-Notes-v1.8.4]]。
> 產品使用 Rust backend、MCP 與 Agent CLI，不需要 Python；Python 僅用於選用維護／發行工具。

## v1.8.4 更新重點

- 新增 NFS Underground 2、四款 Toyota 儀表及六款獨立轉速表；主儀表選單另有三款預設隱藏的 WIP。
- HUD 設定分為主儀表、遙測卡片、一般、音響系統與輔助儀表；九款音響及五款輔助表頭可與主儀表並存。
- 修正 R34 MFD 版面與獨立顯示開關、HUD 重啟狀態，以及即時圖表的標記與裁切。
- 強化齒比重分配、底盤與驅動形式的邊界處理；延續 v1.8.3 的終傳比平衡功能。
- Companion 新增主開關及 USB／ADB 控制；USB 預設關閉，手動掃描，停用主功能後既有 LAN 連線會被拒絕或中止。
- Windows Full／Lite 與 Linux x86_64 Full no-HUD 的產物依 Release 流程發布；Android Companion 仍為 Beta，正式簽章 APK 與裝置驗收另行處理。
- EV 真實車種端到端驗收與 CVT solver／ratio preview 的限制維持不變。

## 從這裡開始

- [[Onboarding：先了解工具與使用路徑|Onboarding]]
- [[Get Started：下載、設定與第一次啟動|Getting-Started]]
- [[即時遙測 Dashboard|Telemetry-Dashboard]]
- [[Telemetry、啟動與連線排錯|Troubleshooting]]

## 功能導覽

| 功能 | 可以做什麼 |
| --- | --- |
| 即時遙測 | 60Hz UDP Data Out、速度、轉速、檔位、動力、踏板、G-Force、四輪胎溫/滑移、懸吊 |
| 車輛調校 | 四階段 Road、Drift、Rally、Cross Country、Drag 調校流程，包含齒比、底盤、胎壓/定位與 telemetry closed-loop calibration |
| 賽後分析 | Race Analysis V2、自訂路線、Session/Lap、heatmap、Lap Delta、MoTeC CSV 與實驗性 LD/LDX |
| 彈射測試 | 0–100 km/h、0–200 km/h、400 m 測試與歷史結果保存 |
| HUD Overlay | Windows 內建 HUD、可調整元件/縮放/位置/色彩，以及不需重建程式的自訂 HUD package |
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

This Wiki targets source tag v1.8.4, runtime 11.45.26, checked on 2026-11-12. Tag publication is separate from downloadable assets and OTA. It covers the Rust-only runtime, four-stage tuning workflow, Race Analysis V2, new HUDs and themes, and Windows / Linux Full no-HUD downloads. Android Companion remains a source-build Beta. EV native in-game acceptance is not established; CVT is an evidence foundation with no applicable gearing recommendation or ratio preview. Future main-only changes are not release features.

## 日本語

本 Wiki は 2026-11-12 時点の v1.8.4 ソース Tag（runtime 11.45.26）を基準とします。インストーラーと OTA の公開状況は Releases を確認してください。Rust runtime、4 段階調整、Race Analysis V2、新 HUD／テーマ、Windows と Linux Full no-HUD に対応します。Android Companion はソースビルドの Beta です。EV の実車エンドツーエンド検証完了は確認されておらず、CVT は証拠の資格判定までで、適用可能なギア推奨値や ratio preview はありません。未公開の main 変更とは区別します。

## 其他入口

- [Repository](https://github.com/eddie772tw/FH6-HorizonTuner)
- [Releases](https://github.com/eddie772tw/FH6-HorizonTuner/releases)
- [Issues](https://github.com/eddie772tw/FH6-HorizonTuner/issues)
- [安全性政策 / Security Policy](https://github.com/eddie772tw/FH6-HorizonTuner/blob/main/SECURITY.md)
- [巴哈姆特討論串 / Forum](https://forum.gamer.com.tw/Co.php?bsn=07697&sn=27644)
