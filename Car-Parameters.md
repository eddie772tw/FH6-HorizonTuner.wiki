# Car Parameters：車輛參數與 Dyno

Car Parameters 是調校工作台的輸入資料頁，也是查看車輛基礎資料與 Dyno profile 的地方。這些資料會影響齒比、底盤、胎壓、定位與 Step 4 驗證的解讀。

## Configuration

可編輯或確認的主要資料包含：

- 車輛名稱、車輛識別與車輛資料庫項目。
- 車重與前後配重百分比。
- 驅動形式：FWD、RWD、AWD。
- 輪胎複合物：Stock、Street、Sport、Semi-Slick、Slick、Rally、Off-Road、Snow、Drag、Drift。
- 前後輪胎寬度、扁平比與輪圈尺寸。
- 自然進氣、Supercharger、Single Turbo、Twin Turbo。
- 最大馬力與最大馬力 RPM。
- 最大扭力與最大扭力 RPM。
- 檔位數。
- 前後彈簧、車高等競賽升級滑桿上下限。
- 選填的前後空力下壓力，以及單端輸入時需要的前空力比例。
- ICE／EV 動力類型、discrete／CVT 變速箱類型與遊戲可見的調整能力。

## 為什麼要先填車輛資料

調校器不是只看車名。相同車名在不同改裝、輪胎、驅動形式、配重與季節下，輸入條件可能不同。若重量或配重缺失，調校器無法建立可靠的起始條件；若滑桿上下限不對，計算出的值可能無法在遊戲中套用。

請優先使用遊戲內或實際測試得到的資料。沒有可靠資料時，保留 `unknown` 或標記為未驗證，不要為了讓按鈕解鎖而填入看似合理的數字。

## 選填空力

v1.8.4 不應沿用「0 等於自動推導」的操作說明。兩端留白會跳過下壓力修正；輸入單端時需要前空力比例；兩端都有數值可直接使用。請保留遊戲可見設定或量測來源，未知數值不應捏造。

## Dyno

Dyno profile 會整理全油門加速期間的引擎輸出曲線，供動力帶、齒比與後續分析參考。Dyno recording 可以在 Settings 開啟；資料會在遙測流程之外處理，避免把同步檔案 I/O 放進高頻 UDP 接收迴圈。

Dyno 結果適合用來比較同一台車在不同設定下的相對變化。它不應被解讀成遊戲內部不可見參數的完整實測真值。

## 車輛等級與 PI

Dashboard 會在有可用 PI 時優先顯示 PI 對應的車輛等級，並在缺少 PI 時回退到 UDP CarClass。請將 telemetry 顯示的 class/PI 視為目前封包與資料契約的解析結果；若遊戲版本或車輛資料來源改變，應重新確認。

Dyno 歷史曲線與正式工作流的合格引擎／EV 證據不同；最大馬力／扭力或舊曲線本身不會解鎖 Step 4。詳見 [[調校工作台|Tuning-Workbench]]。

## 儲存與使用

- 修改後請使用頁面提供的儲存操作。
- 確認資料單位與 Settings 一致。
- 回到 [[Tuning Workbench|Tuning-Workbench]] 後，重新檢查 Step 1–4 的結果。
- 若一台車有多個改裝版本，應以明確名稱或 preset 區分，不要覆蓋仍要比較的資料。

## English

Car Parameters stores the vehicle inputs used by the tuning workflow: mass, weight distribution, drivetrain, tire compound and dimensions, induction, power/torque peaks, gear count, suspension limits, and aerodynamic downforce. Dyno profiles summarize recorded full-throttle engine output; history alone does not establish measured readiness. Optional downforce can be omitted, entered at both axles, or entered at one axle with front aero balance.

## 日本語

Car Parameters では車重、前後重量配分、駆動方式、タイヤ、吸気方式、出力/トルク回転数、ギア数、サスペンション範囲、空力を設定します。Dyno profile は全開走行の比較情報で、履歴だけでは実測資格を満たしません。空力は省略、両端入力、または一端と前空力比率を入力します。
