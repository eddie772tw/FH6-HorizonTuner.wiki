# HUD Telemetry Cards

本頁以v1.8.4 Tag 為準。Telemetry Cards 是所有 HUD 可共用的中央遙測 cluster。它不是某個 style 的私有畫面，而是由 launcher host 初始化一次，再隨 canonical telemetry 更新。使用者操作請看 [[HUD Overlay 總覽|HUD-Overlay]]；若要改卡片資料或版面，先閱讀 [[HUD Shared Core|HUD-Shared-Core]] 的事件與單位規則。

## 架構與掛載

```mermaid
flowchart TB
    Host[hud_overlay/index.html] --> Mount[#teleCardsMount]
    Mount --> Manager[TelemetryCardsManager]
    Manager --> Template[template.js]
    Manager --> Radar[g-radar.js]
    Manager --> Corners[corner-card.js]
    Manager --> Pedal[pedal-wave.js]
    Manager --> Power[power-torque.js]
    Manager --> Compass[compass.js]
    Manager --> Utils[utils.js]
    Frame[hud:frame] --> Manager
    Config[host config + elements] --> Manager
```

入口 `shared/telemetry-cards.js` 重新 export manager、template、各 renderer 和 utils，並將 singleton 掛到 `window.TelemetryCardsManager`。launcher 會在 host 的 `#teleCardsMount` 初始化；多數 HUD 只需要讓 host 顯示/隱藏卡片，不要在 iframe 再建立第二份 cluster。

只有完全獨立的 HUD 頁面需要自己的 cards 時，才建立掛載點並使用：

```javascript
import { createTelemetryCardsManager } from '../shared/telemetry-cards/manager.js';

var manager = createTelemetryCardsManager();
manager.init(document.getElementById('teleCardsMount'));
manager.update(data, config);
// 切換/關閉頁面時
manager.destroy();
```

## 卡片功能

| 卡片 | 顯示內容 | 主要輸入 | 實作方式 |
| --- | --- | --- | --- |
| G-Force radar | 橫向/縱向 G、車輛動態點、歷史軌跡與 marker | `accel_x`、`accel_z` | DOM 動態點、數值與歷史 marker |
| 四角 cards | FL/FR/RL/RR 懸吊行程、歷史波形、四輪 slip angle/ratio、胎溫 | `susp_*`、`slip_*`、`slip_angle_*`、`TireTemp` | 每輪子卡片、Canvas wave/radar、溫度色階 |
| Pedal wave | 油門與煞車隨時間的波形 | `throttle`、`brake` | edge chart Canvas，top/bottom 可換位 |
| Power/Torque | 以 RPM 為橫軸的馬力／扭力歷史散點 | `power`、`torque`、`rpm` | edge chart Canvas，top/bottom 可換位 |
| Tape Compass | 航向角、八方向標記與帶狀刻度 | raw `Yaw`／`yaw` radians；fallback `NormalizedYaw` | 透明 Canvas，依 viewport／DPR 更新 backing |

四角卡的顯示順序固定是 `FL`、`FR`、`RL`、`RR`。懸吊與輪胎子區塊可以分開關閉；只關閉 slip 或 temp 時，外層 corner 仍可能保留其他可見子卡片。

## 顯示開關

元素 map 由 Overlay 控制頁保存，manager 將 master switch 與個別開關合併：

| Element | 影響 |
| --- | --- |
| `showTeleMaster` | 所有共用 cards 的總開關 |
| `showTeleAttitude` | G-Force radar |
| `showTeleSuspension` | 四角懸吊行程與波形 |
| `showTeleTires` | 舊輪胎群組 fallback；明確的 slip/temp 子開關會優先 |
| `showTeleTiresSlip` | 四輪 slip 子卡片 |
| `showTeleTiresTemp` | 四輪胎溫子卡片 |
| `showTelePedals` | 油門/煞車波形 |
| `showPowerTorque` | 馬力/扭力圖 |
| `showTeleCompass` | Tape Compass |
| `showTeleCenterAnchor` | 中央對齊框/anchor |
| `showTeleGridLines` | 對齊輔助格線 |
| `showTeleSideBySideCharts` | manager 相容旗標；目前 UI 使用 config 的 `telemetrySideBySideCharts` |
| `showTeleCornerEdgeSnap` | manager 相容旗標；目前 config 型別／標準 UI 未列為一般開關 |

`showTeleMaster` 關閉時，資料 renderer 被跳過，但 manager 仍套用版面／可見度；center anchor 和 grid 是獨立的輔助開關。新增 element 時要同步 config 型別、控制頁、manager visibility logic、文件和測試；只在模板新增 DOM 而沒有開關會造成設定表面上可用但實際無效。

## 尺度、透明度與位置設定

| 設定 | 預設 | 作用 |
| --- | --- | --- |
| `telemetryOpacity` | `0.65` | cluster 與 edge chart 的整體透明度；manager 也會保存到 localStorage |
| `telemetryCardFontScale` | `1.0` | 共用文字，manager 會限制在 `0.5` 到 `2.0` |
| `telemetryGRadarScale` | `1.0` | G-Force radar |
| `telemetryGRadarAlignment` | `center` | `center`／`left`／`right`；靠邊另乘 0.75 基準倍率 |
| `telemetryGRadarOffsetX/Y` | `0` | radar 位移；左對齊 X 不小於 0，右對齊 X 不大於 0 |
| `telemetryCornersScale` | `1.0` | 四角 cards |
| `telemetryPedalScale` | `1.0` | 非並排時的 pedal chart |
| `telemetryPowerTorqueScale` | `1.0` | 非並排時的 Power/Torque chart |
| `telemetryMergedChartsScale` | `1.0` | 並排 chart 的群組 |
| `telemetryCornerOffsetX/Y` | `0` | 四角 cards 的共同位移 |
| `telemetryPedalOffsetX` | `0` | 非並排 pedal chart 位移 |
| `telemetryPowerTorqueOffsetX` | `0` | 非並排 Power/Torque 位移 |
| `telemetryMergedChartsOffsetX` | `0` | 並排 chart 群組位移 |
| `telemetryPedalPosition` | `bottom` | pedal chart 放在 top 或 bottom edge |
| `telemetryPowerTorquePosition` | `top` | Power/Torque chart 放在 top 或 bottom edge |
| `telemetryMergedChartsPosition` | `bottom` | 並排 chart 放在哪個 edge |
| `telemetryCompassPosition` | `top` | Compass 位於 top／bottom edge |
| `telemetrySideBySideCharts` | `true` | 是否將兩個 edge chart 佈置為半寬並排 |

以上預設值來自 `DEFAULT_HUD_CONFIG`。獨立 manager 尚未收到 config 時，opacity 先讀 localStorage，否則為 0.85；Power/Torque 位置的 manager fallback 是 bottom。正常 host 收到 config 後會套用上表值。

CSS 變數由 manager 寫入：`--tc-font-scale`、`--tc-corners-scale`、`--tc-gradar-scale`、`--tc-corner-offset-x`、`--tc-corner-offset-y`、`--tc-gradar-offset-x`、`--tc-gradar-offset-y`。`--tc-gradar-scale` 的拼法是現有程式的相容名稱，修改時不可只改 CSS 而漏掉 manager。

共用 palette 使用 `useDefaultColors`、`customColor` 推導 `--card-primary` 和 `--card-contrast`。卡片需要與 style 主儀表保持相同色彩，但警示色、溫度色階不應被品牌色完全覆蓋。

## 資料與計算原則

### G-Force

G-Force card 使用 `accel_x/z`：橫向 `-X / 9.81`、縱向 `Z / 9.81`，不是垂直 Y 軸。renderer 將結果轉成畫面座標，再保留有界 `gHist` 歷史點。新增顯示時應沿用相同軸向與 clamp，不要在不同 HUD 中各自定義「左/右」或「前/後」。

### 四角輪胎與懸吊

`renderCorners()` 同時接受四輪 history、懸吊 min/max 和目前的顯示開關。懸吊 bar 是目前 normalized travel；波形是時間歷史；slip radar 使用 slip angle/ratio；胎溫色彩透過 `utils.js` 的溫度 helper。保留固定四輪結構，不要縮短陣列造成輪位對錯。v1.8.4 的 legacy corner renderer 對缺值仍可能補 0，且溫度單位讀取 `data.isMetric`／`is_metric`，沒有直接讀取獨立 `effectiveUnits.temperature`；不能把所有零值都當作有效測量，亦不能宣稱每張共用卡已完全支援獨立溫度偏好。

### 動力/扭力與踏板

兩個 edge chart 都是有界歷史視覺；renderer 在每次獲派更新時加入顯示 sample，不是依原始 timestamp 去重。換車時 coordinator 重設 `sessionMaxima`，但這不等於 manager 自動清除所有前車歷史。

manager 只在兩次「帶 data 的 update」相隔超過 1.5 秒時清空 history。若 smoothing 持續重播舊 frame，該條件不會成立；不能把這段邏輯描述為可靠的 UDP 失聯／暫停偵測。需要嚴格記錄或警示的功能應採 `sourceTelemetry` 與來源 timestamp 契約。

### Compass 與舊版地圖

v1.8.4 共用卡片已使用 `compass.js`，不再包含 `live-map.js`、地圖背景、POI 或 `telemetryLiveMap*` 設定。Compass 優先讀 raw `Yaw`，其次 `yaw`，再由 `NormalizedYaw × π` 取得 radians，轉成 0–360°；不直接使用 canonical `heading_deg`。

renderer 以 CSS 尺寸與 DPR 重新配置 backing bitmap，hidden／零尺寸時跳過繪圖；不要用前一張 bitmap 的大小反覆當成 layout 尺寸。它顯示方向，不提供道路、路線或 POI。

## 共用 renderer 的修改方式

1. 先確認需求是資料契約、卡片計算、模板 DOM 或 manager layout；不要在 style 內以 workaround 修補 shared bug。
2. 修改 `template.js` 的 ID/class 後，搜尋 `manager.js` 與所有 renderer 的 `getElementById`，確保 cache 仍完整。
3. 修改 config 時，從 `frontend/src/features/overlay_control/hudConfig.ts` 開始，接著檢查 Overlay control、launcher、manager 和 CSS variable。
4. 修改 renderer 時，保護高頻 frame path（smoothing 可跟隨高刷新率）：不要建立大量 DOM；Canvas context/元素應 cache；陣列 history 要有上限和斷線清理。
5. 新增資料欄位時，先在 [[HUD Shared Core|HUD-Shared-Core]] 定義 canonical meaning/unit，再讓 card 使用。
6. 若卡片是 host-level singleton，切換 style 不應重新初始化一份；若是獨立 manager，必須明確呼叫 `destroy()`。

## 除錯與驗收

- 只看不到一張卡：檢查對應 element flag、template ID、manager DOM cache 和 renderer 是否在 `show*` false 時被跳過。
- 卡片全不見：檢查 `showTeleMaster`、`telemetryOpacity`、`#teleCardsMount` 是否存在，以及 host 是否收到 `hud:frame`。
- 方向或單位錯：檢查 coordinator 的 canonical field 和 `displayUnits`，不要先改 renderer 的常數。
- 圖表重疊：檢查 position、side-by-side、scale、offset 的 combination，並確認不是同時套用兩種 layout transform。
- Compass 模糊或尺寸異常：檢查 CSS 尺寸、DPR、隱藏後恢復與 resize；方向錯誤時核對 raw Yaw 的 radians 契約及插值路徑。
- 效能下降：檢查 history 是否無上限、是否每 frame querySelector、是否重複 init manager 或產生第二個 animation loop。

驗收至少要包含：啟用/關閉每個 card、切換 top/bottom/side-by-side、縮放/offset/opacity、單位切換、無 telemetry、真正停止 update 超過 1.5 秒後恢復、持續 RAF 但 UDP 停止、切車與單位切換的歷史行為、Compass 隱藏／resize／DPR 變更，以及多次 Launch/Destroy。

## 來源檔案

- [`shared/telemetry-cards.js`](https://github.com/eddie772tw/FH6-HorizonTuner/blob/v1.8.4/hud_overlay/shared/telemetry-cards.js)
- [`shared/telemetry-cards/manager.js`](https://github.com/eddie772tw/FH6-HorizonTuner/blob/v1.8.4/hud_overlay/shared/telemetry-cards/manager.js)
- [`shared/telemetry-cards/template.js`](https://github.com/eddie772tw/FH6-HorizonTuner/blob/v1.8.4/hud_overlay/shared/telemetry-cards/template.js)
- [`shared/telemetry-cards/g-radar.js`](https://github.com/eddie772tw/FH6-HorizonTuner/blob/v1.8.4/hud_overlay/shared/telemetry-cards/g-radar.js)
- [`shared/telemetry-cards/corner-card.js`](https://github.com/eddie772tw/FH6-HorizonTuner/blob/v1.8.4/hud_overlay/shared/telemetry-cards/corner-card.js)
- [`shared/telemetry-cards/pedal-wave.js`](https://github.com/eddie772tw/FH6-HorizonTuner/blob/v1.8.4/hud_overlay/shared/telemetry-cards/pedal-wave.js)
- [`shared/telemetry-cards/power-torque.js`](https://github.com/eddie772tw/FH6-HorizonTuner/blob/v1.8.4/hud_overlay/shared/telemetry-cards/power-torque.js)
- [`shared/telemetry-cards/compass.js`](https://github.com/eddie772tw/FH6-HorizonTuner/blob/v1.8.4/hud_overlay/shared/telemetry-cards/compass.js)
- [`frontend/src/features/overlay_control/hudConfig.ts`](https://github.com/eddie772tw/FH6-HorizonTuner/blob/v1.8.4/frontend/src/features/overlay_control/hudConfig.ts)

## English

v1.8.4 shared cards contain G-Force, four-corner suspension/tire displays, pedal and power/torque charts, and a tape compass. Live Map and its settings are no longer part of this contract. G-Force uses lateral −X and longitudinal Z. History cleanup only detects a gap between data-bearing manager updates, not UDP freshness; repeated interpolated frames can keep it alive. Legacy corner cards also have fallback and temperature-unit limitations described above.

## 日本語

v1.8.4 の共有カードは G-Force、4 輪のサスペンション／タイヤ、ペダル、パワー／トルク、帯状 Compass です。Live Map と関連設定は現行契約に含まれません。G-Force は横 −X／縦 Z を使用します。履歴消去は manager 更新間隔の検出であり、UDP の鮮度判定ではありません。旧 corner renderer の欠損値補完と温度単位の制限にも注意してください。
