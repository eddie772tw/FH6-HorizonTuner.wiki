# Post-Race Analysis：賽後分析與 MoTeC

Post-Race Analysis 會使用 Race Recording 產生的 telemetry Session，將一次行駛拆成可選擇的 Session、Lap 與圖表資料，並提供 MoTeC i2 的匯出與橋接功能。

## 錄製與選擇 Session

1. 在 Settings 開啟 Race Recording。
2. 進入遊戲並行駛；backend 會依目前錄製狀態保存遙測樣本。
3. 回到 Telemetry → Post-Race Analysis。
4. 選擇 `Current / Latest Session` 或已保存的 Session。
5. 若 Session 有多圈，選擇 Primary Lap；需要時選擇 Compare Lap。

分析頁會顯示錄製/Idle 狀態、樣本數、目前載入的 Session，以及可用圈數。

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

## MoTeC 功能

分析頁提供：

- 匯出 MoTeC CSV。
- 匯入 MoTeC CSV 供 Horizon Tuner 分析。
- 下載預配置的 MoTeC i2 workspace template。
- 將 Session 嘗試開啟至本機 MoTeC i2 viewer。
- 刪除不需要的已保存 Session。

MoTeC viewer 是本機外部程式；若未安裝或無法啟動，CSV 與 template 仍可獨立使用。匯入資料前請確認檔案來源、欄位與單位，避免把不同車輛或不同時間基準的資料混在一起。

## Session 管理提醒

- 重要原始 Session 建議先複製備份，再做刪除或重新匯入。
- Session 的比較結果受路線、天候、交通、駕駛與改裝條件影響。
- 不要把一圈的最佳值直接宣稱成車輛的固定性能。

## English

Post-Race Analysis loads current or saved telemetry sessions, selects primary and comparison laps, shows a session-health/vehicle-dynamics debrief, renders GPS heatmaps for speed/throttle/brake/grip/suspension, and calculates lap delta. It can export/import MoTeC CSV, download a MoTeC i2 workspace template, and open a session in a local MoTeC viewer.

## 日本語

Post-Race Analysis では現在または保存済みの Session と Lap を選択し、車両状態 Debrief、速度/スロットル/ブレーキ/グリップ/サスペンションの GPS ヒートマップ、Lap Delta を確認できます。MoTeC CSV の入出力、i2 workspace template のダウンロード、ローカル MoTeC viewer への起動にも対応します。
