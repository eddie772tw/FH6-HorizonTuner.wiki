# Post-Race Analysis：賽後分析與 MoTeC

Post-Race Analysis 會使用 Race Recording 產生的 telemetry Session，將一次行駛拆成可選擇的 Session、Lap 與圖表資料，並提供 MoTeC i2 的匯出與橋接功能。

## Race Analysis V2：錄製與自訂路線

Full 的 Sessions 工作區管理賽事資料，常規賽事保留自動／手動錄製。計時賽及漫遊先選擇或建立自訂路線，再「武裝路線」。啟用時已在起點內，必須先離開再進入；下一次有效起點穿越才開始錄製，武裝開關隨即解除。

- 起終點從目前車輛的有效 PositionX/Y/Z 捕捉，半徑 5–50 公尺。這是可設定範圍，不是跨車種／車速都已實車校準的結果。
- 計時賽：離開後再次穿越同一起點才閉合一圈；通過起點不自動停止。手動停止排除未閉合尾圈。
- 漫遊：起終點都必須有效，通過終點自動停止；手動停止或中途斷流會保留為不完整旅程。
- 錄製期間不能切換模式或重新武裝。沒有完整圈時，有效圈數與樣本數為零，圈速保持未知。
- 高速穿越使用相鄰有效位置的線段判定；超過三秒的資料間隔、時間倒退或缺失車輛身份不會補造穿越。
- 路線以 UUID 關聯；匯入不相容、已存在或同批重複 UUID 時整批拒絕，不覆寫既有路線。

修剪只決定分析範圍，不刪除原始樣本。可分別切換原始顯示與原始匯出；預設分析只使用有效圈窗口。Session 保存當次路線座標、半徑、名稱與模式快照。

## 車況 Debrief

Session Health Debrief 將資料整理成可讀的車況摘要，例如：

- 總樣本與有效資料狀態。
- 速度與動態範圍。
- 四輪胎溫/抓地相關狀態。
- 懸吊行程與可能的觸底事件。
- 可供回顧的 session health / vehicle dynamics 指標。

Debrief 是對已錄資料的摘要，不是取代駕駛者對路線、輔助設定與車況的判斷。

## GPS Track Heatmap

Track Map 可以依指標查看路線資料，包括：

- Speed。
- Throttle。
- Brake。
- Grip Slip。
- Suspension。

用途是把「在哪裡發生問題」與「當時車輛狀態」放在同一張路線圖上。若資料沒有有效位置或樣本不足，地圖可能無法形成完整路線。

## Lap Delta

選擇 Primary Lap 和 Compare Lap 後，可以查看兩圈在路線進度上的差異。它適合回答：

- 哪一段開始失去時間。
- 候選調校在哪些路段較快或較慢。
- 速度、煞車、油門與抓地差異是否集中在特定彎道。

比較前請確認兩圈的路線、方向、天氣與測試條件具備可比性。

## MoTeC 與匯出

- 已錄製 Session 可匯出 41 通道 CSV，下載 XML workspace template；Windows 可嘗試在本機 MoTeC viewer 開啟。
- CSV 匯入只提供本地預覽與圈次分析，不建立保存的 Session。匯入預覽時匯出與本機 MoTeC 開啟停用；可以在 MoTeC 直接開原始 CSV。
- 原生 `.ld` + `.ldx` ZIP 為實驗性：已有格式、通道、60Hz 重取樣與 Beacon 窗口的本地測試，尚未完成真實 MoTeC i2 開檔及通道核對。
- 預設匯出只使用完整有效區段；沒有有效樣本會報錯，須明確選擇原始匯出。LD 不會跨有效圈間的資料空洞插值，可改用 CSV 或檢查原始資料。
- MoTeC viewer 是外部程式；未安裝時仍可使用檔案匯出。Linux 不提供本機 MoTeC 啟動。

完整來源與單位限制見 [v1.8.4 賽事分析指南](https://github.com/eddie772tw/FH6-HorizonTuner/blob/v1.8.4/docs/guides/race-analysis.md)。本地測試不代表所有高速穿越場景、車種或 MoTeC 實機相容性通過。

## Session 管理提醒

- 重要原始 Session 建議先複製備份，再做刪除或重新匯入。
- Session 的比較結果受路線、天候、交通、駕駛與改裝條件影響。
- 不要把一圈的最佳值直接宣稱成車輛的固定性能。

## English

Race Analysis V2 adds custom time-trial and free-roam routes. Arm the route, then cross a valid start; completed laps and route snapshots are preserved while raw samples remain intact. Default analysis/exports use valid windows. CSV imports are local previews, not saved sessions, and cannot be re-exported or launched in MoTeC from the app. Recorded sessions support 41-channel CSV and XML templates. Native LD/LDX ZIP export is experimental and has not passed real MoTeC i2 opening/channel validation. Local MoTeC launch is Windows-only.

## 日本語

Race Analysis V2 は計時走行と漫遊のカスタムルートに対応します。武装後に有効な起点を通過すると記録を開始し、完全な周回のみを標準分析／出力に使います。元サンプルは削除しません。CSV の読込みはローカルプレビューで、保存 Session にはならず再出力や MoTeC 起動は無効です。記録 Session は 41 チャンネル CSV と XML template に対応します。LD/LDX ZIP は実験機能で、実際の MoTeC i2 検証は未完了です。
