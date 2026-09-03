# Drag Test：彈射起步與加速度測試

Drag Test 是 Full 版本提供的直線加速測試頁，用來比較車輛與調校在固定條件下的起步和加速表現。

## 測試項目

目前可觀察的主要項目包括：

- 0–100 km/h。
- 0–200 km/h。
- 400 m / 1/4 mile。
- 速度與 RPM 的時間序列。
- 測試狀態、樣本與歷史 Session。

顯示單位會依 Settings 的一般單位設定轉換；測試條件與結果比較時，請使用一致的單位與距離。

## 建議測試流程

1. 在 [[Car Parameters|Car-Parameters]] 確認車重、驅動形式、輪胎與齒比資料。
2. 選擇固定起步方式、換檔策略、路面與輔助設定。
3. 確認 telemetry 已連線，避免在沒有 UDP 資料時把空結果當成慢速結果。
4. 在 Drag Test 頁準備測試。
5. 從同一條直線、同一方向與相近起點開始。
6. 完成後檢查 0–100、0–200、400 m 與時間曲線。
7. 儲存結果，並在下一次只修改一個變因後比較。

## 什麼算公平比較

要比較胎壓、齒比、差速器或懸吊，應固定：

- 車輛與 PI / 改裝。
- 路面、天氣、時間與交通。
- 起步位置與起步動作。
- TCS、STM、ABS、變速箱與換檔方式。
- 測試方向與是否有坡度。

一次只改一個變因。若起步打滑、撞擊、換檔失誤或偏離路線，將該次視為無效樣本並記錄原因。

## 與 Tuning 的關係

Drag Test 可以作為 [[Tuning Workbench|Tuning-Workbench]] 的 Drag profile 驗證資料，但單次最佳成績不代表整體調校較好。應同時考慮起步、換檔、最高速、彎道或實際比賽路線的需求。

## English

Drag Test measures 0–100 km/h, 0–200 km/h, and 400 m / quarter-mile performance with speed/RPM traces and saved results. Keep the car, surface, assists, launch method, and shifting strategy constant when comparing one tuning change.

## 日本語

Drag Test は 0–100 km/h、0–200 km/h、400 m / 1/4 mile の加速を速度/RPM の時系列とともに記録します。比較時は車両、路面、アシスト、発進方法、シフト方法を固定し、一度に一つの条件だけ変更してください。
