# HUD Shared Core

HUD style 是可替換的視覺層；資料接收、單位整理、frame pacing、生命週期和跨 iframe 傳送則由 shared core 統一處理。本頁以v1.8.4 Tag 程式為準，說明這些共用模組的維護邊界。樣式實作請看 [[HUD 開發指引|HUD-Overlay-Development]]，共用卡片請看 [[HUD Telemetry Cards|HUD-Telemetry-Cards]]。

## 核心組成

| 模組 | 主要責任 | 維護時的重點 |
| --- | --- | --- |
| `shared/ws.js` | 連接 `/ws/telemetry` 與 `/ws/overlay`、重連、轉發事件 | 不要讓每個 HUD iframe 各自連線 |
| `shared/coordinator.js` | 整理 canonical telemetry、單位、紅線、session maxima、lockup | 任何欄位改動都要同步所有 consumer |
| `shared/frame-interpolator.js` | 以 timestamp 在渲染時間點插值連續/角度/陣列資料 | 只對適合插值的欄位使用，離散狀態不可誤插值 |
| `shared/hud-core.js` | style registry、config/elements/frame/audio/media dispatch、scale、destroy | 共用訊息入口；style 自建 RAF／timer／listener 仍須自行清理 |
| `shared/overlay-forwarding.js` | 將高頻 audio/media 更新排程後送入 HUD | 控制轉送頻率，避免 postMessage 風暴 |
| `shared/overlay-dedupe.js` | 以序號或 media fingerprint 去除重複事件 | 不可吞掉真正變更的媒體狀態 |
| `shared/hud-base.css` | root wrapper、字型、透明視窗與共用佈局 | 不要在 style 內破壞外層定位契約 |
| `shared/telemetry-cards.js` | 對外 re-export manager、template、cards、utils | 詳細資料契約見獨立卡片頁 |

## 事件路徑

```mermaid
sequenceDiagram
    participant B as Backend
    participant W as shared/ws.js
    participant C as coordinator
    participant H as launcher host
    participant I as HUD iframe
    participant K as HUDCore

    B->>W: /ws/telemetry
    W->>C: telemetry event
    C->>H: hud:frame
    H->>I: postMessage(hud:frame)
    I->>K: handleMessage
    K->>I: activeStyle.onFrame(data, payload)
    B->>W: /ws/overlay
    W->>H: hud:config/audio/media/animate
    H->>I: config / hud:audio / hud:media / hud:animate
    K->>I: dispatch corresponding hook
```

`hud_overlay/index.html` 是 host。它初始化共用卡片、接收 BroadcastChannel `horizon_tuner_hud_channel` 的控制訊息、依 `/api/hud/styles` 建立 style URL，然後把事件送到目前的 iframe。一般 style 不應直接改這個 host；需要新增共用協定時才修改，並先確認所有樣式仍可載入。

## Canonical telemetry

coordinator 將 raw 欄位展開到輸出物件，並新增 `sourceTelemetry` 指向未平滑的原始封包。外層欄位可被插值；需要真實樣本證據的記錄、警示、峰值與 freshness 判斷應使用唯讀 `sourceTelemetry`，不可將持續的 render frame 當成新封包。

| 類別 | 欄位例子 | 說明 |
| --- | --- | --- |
| 原始證據 | `sourceTelemetry` | 最新原始封包參照（契約要求唯讀），不進行每幀 deep clone；consumer 不得修改 |
| 時間/車輛 | `timestamp_ms`、`carOrdinal`、`isRaceOn` | frame 時間與車輛切換判斷 |
| 引擎/速度 | `rpm`、`maxRpm`、`idleRpm`、`redlineRpm`、`speed`、`speed_kmh`、`speed_mph`、`gear` | 由 raw 欄位整理，紅線基準為 `maxRpm - 1000` |
| 動力 | `power`、`power_hp`、`power_kw`、`power_ps`、`torque`、`torque_nm`、`torque_ftlbs` | 依 `displayUnits` 提供顯示值與原始換算值 |
| 增壓 | `boost`、`boost_psi`、`boost_bar`、`boost_kpa`、`boost_unit` | 非負值並依設定選擇顯示單位 |
| 輸入 | `throttle`、`brake`、`clutch`、`hand_brake`、`steer` | 油門/煞車/離合器為 0 到 1，方向盤保留輸入語意 |
| 四輪 | `TireTemp`、`tire_temp_f`、`slip_fl` 等、`slip_angle_fl` 等、`susp_fl` 等 | 固定 FL/FR/RL/RR 順序 |
| 動態 | `accel_x/y/z`、`vel_x/y/z`、`heading_deg`、`pos_x/y/z` | G-force、漂移、航向等使用 |
| 衍生狀態 | `sessionMaxima`、`lockup`、`lcState` | 共用顯示資料；需要嚴格原始峰值的 style 另依 sourceTelemetry 記錄 |

### 單位原則

coordinator 讀取 `window._currentHudConfig.effectiveUnits`，再依 speed、power、torque、boostPressure 決定顯示值。樣式應使用 `data.displayUnits`、對應的 `*_unit` 和已轉換欄位，不要看到 raw `PowerWatts` 就在每個頁面各自換算。胎溫的共用 raw 顯示基準是華氏；要顯示攝氏時使用共用 helper 或明確的單位轉換。v1.8.4 的 `data.displayUnits` 只包含上述四種單位，獨立溫度偏好須檢查 host payload／config 的 `effectiveUnits.temperature`；不要假設所有 card 都已接入此欄位。

### 缺值、signed boost 與來源證據

多個 legacy aliases 會使用零值或引擎預設，例如 `maxRpm` 缺值回到 7000、`isRaceOn` 缺值回到 1；`boost_*` 會把負值與缺值壓成 0。因此這些便利顯示欄位不能證明來源有效。AP1、LFA、R34、ST8100 等有更嚴格的來源規則；需要 signed BOOST/VAC 時確認 raw `Boost`（PSI），需要完整四輪平均時拒絕缺失輪位，不以補零冒充測量。`tire_temp_f` 缺少整組陣列時保留四個 null。

### 紅線、session maxima、lockup

- 共用 `redlineRpm = Math.max(0, maxRpm - 1000)` 是顯示估算；不是遊戲回報的真實換檔點。一般樣式沿用此門檻；ST8100 換檔燈有明確的原始最大 RPM 百分比契約，不應混用。
- `sessionMaxima` 追蹤所選顯示單位的 power、torque、boost，初始／換車 baseline 為 100、100、1.5。這是共用圖表的顯示尺度，不是嚴格原始歷史；目前不能假設切換單位會自動重算先前峰值。
- `lockup` 以煞車比例與各輪 slip ratio 判斷，提供 `fl`、`fr`、`rl`、`rr` boolean；Advanced 等 HUD 可直接使用。

## Frame pacing 與 smoothing

啟用 smoothing 時，coordinator 將 sample 推入 `FrameInterpolator`，再由 RAF 以 `performance.now()` 取出 frame；關閉時直接隨收到的 sample 發送。連續數值與指定四輪陣列可插值，檔位、race state 等離散欄位保留最新值。預設最多外插到 alpha 1.25；超過 150ms 未收新樣本後回傳最新樣本，不等於停止 RAF 或將資料標為失聯。

角度清單包含 `heading_deg` 與 raw `Yaw`，但 v1.8.4 兩者皆走 degree helper，而 raw `Yaw` 實際為 radians；維護時要注意這個現有單位差異，不應宣稱所有角度 wrap 都已正確。

控制面板的 `enableSmoothing` 會切換 coordinator 的 frame smoothing。style 若要做自己的視覺平滑，應保存小型 state，在 render loop 中 lerp，並於 `hud:destroy` 清理；不要深拷貝整個 telemetry 或把每個 hook 都變成一個獨立 timer。

## `HUDCore` 生命週期

```javascript
HUDCore.registerStyle('my_style', {
    containerId: 'myStyleContainer',
    scaleMultiplier: 1.0,
    onInit: function (payload) {},
    onElementsChange: function (elements) {},
    onFrame: function (data, payload) {},
    onAudio: function (data) {},
    onMedia: function (data) {},
    onAnimate: function () {},
    onScale: function (scale) {}
});
HUDCore.init('my_style');
```

收到訊息後，Core 的責任是：

1. iframe 收到 `config`（資料在 `payload.data`）後，更新 `window._currentFullConfig`、色彩/glow、elements 與縮放，再呼叫 `onInit(config)`；backend 的 `hud:config` 先由 host 轉譯；
2. `hud:elements` 呼叫 `onElementsChange`；
3. `hud:frame` 將 `data` 和共用 `payload` 傳給 `onFrame`；
4. `hud:audio`、`hud:media` 分別傳給選填 hook；
5. `hud:init` 呼叫 `onInit` 及 `onAnimate`；`hud:animate` 再次呼叫 `onAnimate`；
6. `config` 計算 `userScale * scaleBaseline * scaleMultiplier * globalScaleFactor`（global 預設 0.75），更新 zoom 並呼叫 `onScale`；`hud:scale` 只重新套用已計算的 zoom；
7. `hud:reload` 重新載入 iframe；`hud:destroy` 銷毀該 window 的 TelemetryCardsManager 並清空 body。Core 沒有通用的 `onDestroy` hook，也不會自動取消 style 的 RAF／timer／listener，樣式必須自行處理 `hud:destroy`／`pagehide`。

style 只有在內部 Canvas、字型或 layout 需要跟著最終 scale 做額外處理時才提供 `onScale`。外層定位由 `.hud-root-wrapper` 控制，不要把 scale 和螢幕座標分散在各樣式。

## 訊息與通道維護

| 訊息 | 方向 | 資料 | 典型用途 |
| --- | --- | --- | --- |
| `hud:frame` | coordinator → host → iframe | `data`（含 `sourceTelemetry`）+ `redlineRpm`、`sessionMaxima`、`lockup` 等 | 來源 sample 或平滑 render frame |
| `hud:config` → `config` | backend WS → host → iframe | iframe 收 `{ type: "config", data: config }` | style、色彩、單位、卡片設定 |
| `config` | control BroadcastChannel → host → iframe | 完整 config 放在 `data` | 同步即時編輯 |
| `hud:elements` | control → iframe | elements map | 顯示開關 |
| `hud:audio` | overlay WS → host → iframe | 32-band spectrum、VU、success | VFD/音訊視覺化 |
| `hud:media` | overlay WS → host → iframe | title、artist、status、success | 媒體文字/狀態 |
| `hud:animate` | control → host → iframe | 無或少量 payload | 啟動 sweep |
| `hud:scale` | host → iframe | 無需額外 scale 值 | 重新套用先前 config 計算的 zoom |
| `hud:reload` / `hud:destroy` | host → iframe | style lifecycle | 切換或關閉 |

增加訊息時，至少同步更新 sender、host relay、Core handler、型別/測試與本頁。audio/media 經 `overlay-forwarding` 排程與去重；telemetry 走 coordinator 的 frame 路徑，不是同一個排程器。不要新增重複的 telemetry WebSocket。S650/LFA 既有媒體 health 輪詢與一次性車庫資料讀取是有界專用流程，不能據此在每幀輪詢 API。

## 維護與除錯

遇到所有 HUD 同時停止，先查 backend WebSocket、`ws.js` 與 coordinator；只有單一 style 異常才查該 style 的 hook、Canvas、asset 和 DOM。遇到畫面持續累積或 CPU 上升，檢查：

- style 切換後是否仍有舊的 `message` listener；
- `requestAnimationFrame` 是否重複啟動；
- audio/media 是否有第二條 WebSocket 或未去重的轉送；
- card history 是否真的出現 update 間隔；持續重播的舊 frame 可能不會觸發間隔清理；
- `onFrame` 是否執行 deep copy、建立 DOM 或呼叫昂貴 API。

修改 shared core 後，至少做 syntax/test、連線中斷重連、切換 style、切換單位、Launch/Reload/Destroy 多次、全部 32 個主儀表 HUD（含 WIP） 的 smoke test。若改動 canonical 欄位，還要更新 [[HUD Telemetry Cards|HUD-Telemetry-Cards]] 與 [[HUD 樣式參考|HUD-Style-Reference]] 的相關欄位說明。

## 來源檔案

- [`shared/ws.js`](https://github.com/eddie772tw/FH6-HorizonTuner/blob/v1.8.4/hud_overlay/shared/ws.js)
- [`shared/coordinator.js`](https://github.com/eddie772tw/FH6-HorizonTuner/blob/v1.8.4/hud_overlay/shared/coordinator.js)
- [`shared/frame-interpolator.js`](https://github.com/eddie772tw/FH6-HorizonTuner/blob/v1.8.4/hud_overlay/shared/frame-interpolator.js)
- [`shared/hud-core.js`](https://github.com/eddie772tw/FH6-HorizonTuner/blob/v1.8.4/hud_overlay/shared/hud-core.js)
- [`shared/overlay-forwarding.js`](https://github.com/eddie772tw/FH6-HorizonTuner/blob/v1.8.4/hud_overlay/shared/overlay-forwarding.js)
- [`shared/overlay-dedupe.js`](https://github.com/eddie772tw/FH6-HorizonTuner/blob/v1.8.4/hud_overlay/shared/overlay-dedupe.js)
- [`hud_overlay/index.html`](https://github.com/eddie772tw/FH6-HorizonTuner/blob/v1.8.4/hud_overlay/index.html)

## English

This page documents released v1.8. The host translates backend `hud:config` into iframe `config`; `hud:scale` reapplies the scale calculated from config, including the default 0.75 global factor. `sourceTelemetry` preserves un-interpolated packet evidence for strict monitors and history. Legacy aliases may default or clamp missing data, and ongoing RAF frames do not prove freshness. Styles must clean up their own timers and listeners; Core does not provide automatic `onDestroy` cleanup.

## 日本語

本ページはv1.8.4 ソース Tag の契約です。host は `hud:config` を iframe の `config` に変換し、`hud:scale` は設定から計算した倍率（標準 global factor 0.75）を再適用します。`sourceTelemetry` は補間されていない原始 packet を保持します。旧 alias の補完値や継続する RAF を有効な新規データと見なさず、各スタイルが自身の timer／listener を明示的に解放してください。
