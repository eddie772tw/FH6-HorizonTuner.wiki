# Settings、資料與儲存

Settings 從應用程式選單開啟；Appearance、Diagnostics 與 About 也位於該選單。變更會自動保存；開始調校或測試前，建議先確認語言、單位、telemetry port 與錄製選項。

## Language

目前應用程式提供動態語系載入，包含：

- 繁體中文 `zh-tw`。
- English `en-us`。
- 日本語 `ja-jp`。

Wiki 以中文為主；應用程式則可從 Settings → Language 切換。若切換後有少數新字串尚未翻譯，功能本身仍可使用，請將顯示問題回報至 Issues。

## Game Unit Settings

可分別設定：

- 一般單位：Metric 或 Imperial。
- Power：hp、kW 或 PS。
- Spring rate：kgf/mm 或 lbs/in。

一般單位會影響速度、重量、溫度、胎壓、高度、力量與扭力等顯示；Power 和 Spring rate 可以獨立於一般單位設定。單位切換不會修改遊戲內調校設定，只改變輸入/顯示轉換。

## Telemetry Receiver

- `Telemetry Port` 預設 `8000`。
- 這是接收 Forza UDP Data Out 的 port。
- 所有 network adapters 與 loopback 的接收行為受 backend 設計管理。
- 遊戲 Data Out port 必須和這裡一致。

## Telemetry UDP Forwarding

開啟後，backend 會把收到的 raw binary datagram 轉發到指定的 IPv4 host/UDP port。預設目標為 `127.0.0.1:5300`。這是給 SimHub 或其他外部儀表的 passthrough，不會把外部工具變成 Horizon Tuner 的主要 receiver。

只有在真的需要外部工具時才開啟，並確認對方使用相容的 Forza telemetry parser。

## Recording

- `Dyno Recording`：在全油門加速期間收集/更新引擎輸出曲線。
- `Race Recording`：在競賽或行駛期間記錄懸吊、抓地與其他 Session 資料，供 [[賽後分析|Post-Race-Analysis]] 使用。

若要做 tuning capture，請使用 Developer Tuning View 的 capture 工具與完整 metadata；不要把普通 race session 當成 calibration evidence。

## Discord Rich Presence

Settings 會顯示 Discord Rich Presence 狀態卡。若環境中沒有可用 Discord client 或權限不足，這只會影響 Presence 顯示，不會影響 UDP telemetry、HUD 或 tuning 主流程。

## Developer Options

`Use Developer Tuning View` 會將 Tuning 分頁切換到實驗性 input/output view。它適合：

- 檢視模型輸入與輸出。
- 開啟 tuning telemetry capture。
- 收集帶有車輛、改裝、路面、天候與輔助設定的 A/B 測試資料。

開啟此模式後，所有輸出仍須在遊戲內驗證；它不是比正式工作流更高的保證等級；CVT 會回到正式 workflow 的限制。

## MCP Server

MCP 設定卡可以：

- 開啟/關閉 localhost read-only MCP Server。
- 顯示目前 MCP endpoint。
- 複製 endpoint URL。

完整設定見 [[MCP Integration|MCP-Integration]]。若 Release Build 使用 dynamic port，請以設定卡顯示的 URL 為準。

## Companion 與 USB／ADB

Companion 主開關預設開啟，USB／ADB 預設關閉。使用 LAN QR 配對不需要啟用 USB；QR 內包含實際 LAN port，不要把 localhost MCP port 當成 LAN 入口。

需要 USB 時，先開啟 Companion 與 USB 開關，再手動重新整理裝置、完成 Android USB 偵錯授權並連線。設定頁不會自動掃描裝置；停止 ADB 按鈕可主動停止伺服器。關閉主開關後，既有 LAN HTTP 存取被拒絕、WebSocket 中止；關閉 USB 或主功能時，後端會嘗試清理曾啟用的 ADB。Windows 實際行程清理與裝置體驗仍需原生驗證。

Android 仍為 Beta，PR #648 的原生頁面與儀表快取尚未合併，不屬於 v1.8.4。詳見 [Companion 指南](https://github.com/eddie772tw/FH6-HorizonTuner/blob/v1.8.4/companion/README.md)。

## Updates

Tauri Release Build 支援：

- 啟動時背景檢查（可在設定中關閉自動檢查）。
- 應用程式選單 → Settings 的更新區塊手動檢查。
- Full 與 Lite 各自使用相符的更新 manifest。
- Ed25519 signature 驗證與 sidecar lifecycle 保護。

請優先從 GitHub Releases 取得正式版本。不要自行替換 updater public key 或使用不明來源的更新檔。

## Theme

Theme 功能提供：

- 日/夜 appearance mode。
- Halfmoon：Default、Modern、Elegant。
- Swiss：Swiss Technical、Editorial、Contrast。
- Rhine：Rhine Lab。
- 11 組色彩 preset 與 Primary／Secondary／Accent 的色票、HEX 輸入。
- 自訂 accent color。
- HUD/GUI 可用的自訂 CSS 編輯入口，以及 theme JSON 匯入/匯出。

主題設定會同步到本機 local storage/backend；只改變顯示樣式，不會改變 telemetry、tuning 計算或儲存格式。自訂 CSS 請先在可恢復的 theme JSON 或版本控制中備份。

## 使用者資料位置

在可攜版中，以下資料優先儲存在 EXE 同級資料目錄：

```text
settings.json
sessions/
tunings/
car_params/
lang/
hud_overlay/
logs/
```

若目錄不可寫，Release Build 會使用 AppData fallback。刪除或搬移 EXE 前，請先備份需要保留的設定、Session、tuning 與自訂 HUD。

Linux 使用 Tauri app_data_dir，不寫入唯讀 AppImage mount。請依 [跨平台指南](https://github.com/eddie772tw/FH6-HorizonTuner/blob/v1.8.4/docs/guides/cross-platform-release.md) 找到資料目錄。Windows 的 EXE／AppData 說明不適用於 Linux。

## English

Settings controls language, Metric/Imperial display units, power and spring units, the UDP telemetry port, optional raw packet forwarding, Dyno/Race Recording, Discord Rich Presence, Developer Tuning View, MCP, OTA update checks, and appearance themes. On Windows, release data uses the writable executable directory or AppData fallback; Linux uses Tauri app_data_dir. Appearance groups Halfmoon, Swiss and Rhine cores.

## 日本語

Settings では言語、Metric/Imperial、出力とスプリング単位、UDP テレメトリーポート、raw packet 転送、Dyno/Race Recording、Discord Rich Presence、Developer Tuning View、MCP、更新確認、テーマを設定できます。Windows のデータは EXE の隣、書込み不可なら AppData に保存します。Linux は Tauri app_data_dir を使用します。外観は Halfmoon／Swiss／Rhine に分類されます。
