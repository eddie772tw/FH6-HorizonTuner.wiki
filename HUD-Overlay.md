# HUD Overlay：賽車儀表覆蓋層

HUD Overlay 是獨立於主 Dashboard 的透明賽車儀表視窗。它使用遊戲 Data Out 遙測，不需要注入遊戲或讀取遊戲記憶體；Full 與 Lite 桌面版都能使用 HUD。本文以原始碼 Tag [v1.8.4](https://github.com/eddie772tw/FH6-HorizonTuner/tree/v1.8.4) 為準；網頁控制介面可以管理設定，但啟動透明視窗、click-through 與螢幕選擇需要原生 HUD host。

## HUD 專區導覽

這一頁是使用者總覽；若要維護或開發 HUD，請依下列分工閱讀：

- [[HUD 樣式參考|HUD-Style-Reference]]：逐一說明 32 個主儀表 package（含 3 個預設隱藏的 WIP 樣式）的畫面功能、渲染實作、適用情境與額外設定。
- [[HUD 開發指引|HUD-Overlay-Development]]：從建立 package、註冊 `HUDCore`、接線、測試到發布的開發流程。
- [[HUD Shared Core|HUD-Shared-Core]]：UDP/WebSocket、canonical telemetry、frame pacing、BroadcastChannel、iframe message 與生命週期。
- [[HUD Telemetry Cards|HUD-Telemetry-Cards]]：共用 G-Force、四角輪胎/懸吊、踏板、動力/扭力與 Compass 卡片的資料和版面契約。

## 啟動方式

1. 先依 [[Get Started|Getting-Started]] 完成 Data Out 與 telemetry 連線。
2. 開啟 `HUD Overlay` 分頁。
3. 在「主儀表」分頁選擇 HUD style，確認主儀表顯示開關已開啟。
4. 依分頁設定主儀表縮放、遙測卡片、配色、音響與輔助儀表。
5. 按下啟動/Launch Overlay。
6. 在「一般」選擇目標螢幕，再於對應分頁調整元素位置；遊戲執行期間不要關閉 backend。

## 目前內建樣式

v1.8.4 原始碼包含 32 個主儀表 package：

| Style ID | 風格/重點 |
| --- | --- |
| `advanced` | 高效能弧形轉速表、換檔燈、Boost 與動態資料 |
| `ap1_rev_arc` | S2000 AP1-inspired 琥珀 LCD、弧形 RPM 帶與 signed BOOST/VAC |
| `classic_jdm` | TRD／Defi 轉速錶、自訂三聯小錶 |
| `cyberpunk_hud` | Cyberpunk-inspired 工業模組儀表（WIP） |
| `drift` | Drift telemetry HUD，包含甩尾相關資訊 |
| `fh5_arc` | FH5-inspired 緊湊弧錶（WIP） |
| `fm4ui` | Forza Motorsport 4 數位儀表風格 |
| `gt7` | Gran Turismo 7 風格底部 telemetry cluster、胎溫、踏板、G-Force |
| `lfa_center_ring` | LFA 中央圓環、側錶、可展開圈速／唯讀媒體面板 |
| `motec_gt3` | MoTeC C125-inspired 數位賽車顯示（WIP） |
| `mw2005` | NFS Most Wanted 2005 類比轉速表與 NOS/Boost |
| `nfs15` | Need for Speed 2015 風格數位弧形儀表 |
| `r34_mfd` | Skyline R34 儀表與五種 MFD 模式 |
| `s650_hmi` | Mustang S650 HMI，含 Normal、Track、Heritage、Foxbody 等 cluster |
| `shift_tacho` | NFS Shift 風格高對比轉速表與換檔燈 |
| `simple` | 簡潔圓形儀表，中央顯示速度與檔位 |
| `stack_st8100` | ST8100-inspired 類比轉速、點陣 LCD、三組可設定警示 |
| `vfd` | Retro VFD 風格，支援音訊 visualizer 與媒體資訊 |
| `nfsu2` | NFS Underground 2 多盤面與雙指針 |
| `supra_trd`、`soarer_z20`、`chaser_jzx100`、`altezza_trd` | Toyota 經典儀表系列 |
| `autometer_sportcom`、`greddy_trust`、`blitz_racing_meter`、`defi_advance`、`datsun_z_classic`、`datsun_z_modern` | 六款獨立轉速表 |
| `mclaren_720s`、`bmw_idrive7`、`ford_gt` | v1.8.2 起提供的車款儀表 |


選單由 `/api/hud/styles` 動態掃描。`cyberpunk_hud`、`fh5_arc`、`motec_gt3` 預設隱藏，可在主儀表分頁開啟 `Show WIP Gauges`；目前已選中的 WIP 仍會保留在選單。`audio_head` 與 `auxiliary_gauges` 是獨立元素，不在主儀表選單；`gamepad_overlay` 已改為手把遙測卡片。`minimap_overlay`、`touge_pacenotes`、`telemetry_cards`、`speed_effects` 仍延後公開，即使開啟 WIP 也不列出。package 數量不等於預設可見數量，一般自訂樣式不需要修改 launcher 清單。

## 可調整的範圍

v1.8.4 使用五個分頁，共用工具列負責啟閉與同步狀態：

- 主儀表：樣式、顯示、縮放、光暈、動態效果及樣式專屬設定。
- 遙測卡片：輪胎／懸吊、G 力、動力／踏板、Compass 與 Xbox／DualSense 手把卡片。
- 一般：螢幕、單位、共用配色、音源、重載與效能設定。
- 音響系統：九款主機、獨立縮放、四邊對齊與 X／Y 位移，可與主儀表並存。
- 輔助儀表：AEM、GReddy、Blitz、Defi、Speedhut 複選、橫直換排及共用數值來源。

關閉元素後仍可預先設定。切換分頁保留草稿、捲動與展開狀態；音響縮放獨立於主儀表，輔助儀表沿用共用 HUD scale。來源中的油壓估計與平均胎溫替代值，不是真實引擎感測資料。

R34 MFD 使用獨立的 `r34ShowMfd` 開關，可單獨顯示；不再由 `showCenterInfo` 控制。程式重啟會依原生視窗可見狀態校正保存值，避免誤判 HUD 仍在執行。

完整操作與圖集：[設定工作區](https://github.com/eddie772tw/FH6-HorizonTuner/blob/v1.8.4/docs/frontend/hud-settings-workspace.md) · [音響](https://github.com/eddie772tw/FH6-HorizonTuner/blob/v1.8.4/docs/hud/audio-head.md) · [輔助儀表](https://github.com/eddie772tw/FH6-HorizonTuner/blob/v1.8.4/docs/hud/auxiliary-gauges.md)。

## 共用 telemetry 元素

HUD 可以使用共用中央 telemetry cluster：

- G-Force radar。
- 四角懸吊行程。
- 四輪胎溫與滑移。
- 油門/煞車波形。
- 馬力/扭力圖。
- Tape Compass 航向帶。

v1.8.4 的共用卡片使用 Compass；舊版 Live Map、背景地圖與 POI 設定不再屬於目前 HUD 卡片契約。

這些元素由共用資料通道提供，HUD 不應自行重新解釋單位、檔位或紅線語意。

## 系統音訊與媒體

支援的 HUD 可以接收以下資料；VFD 使用音訊與媒體 hook，S650 的 `music` widget 與 LFA 展開頁提供唯讀媒體資訊：

- Windows WASAPI loopback 音訊頻譜與左右 VU。
- Windows GSMTC 媒體工作階段的歌曲標題、演出者與 playing/paused/none 狀態；支援的媒體頁另可顯示 provider 回報的封面與播放進度。

音訊或媒體沒有資料時，HUD 應顯示靜音/空狀態，而不是把缺失資料當成錯誤的遙測值。

若有多個播放裝置，可在 Overlay 的 Audio controls 重新掃描並選擇 WASAPI playback device。切換裝置只影響音訊頻譜來源，不會改變遊戲 UDP telemetry 或 HUD 的車輛資料。

## 自訂 HUD package

Release Build 不需重新編譯即可載入自訂 HUD。把 package 放在 EXE 同級：

```text
FH6-HorizonTuner.exe
hud_overlay/
  my-hud/
    index.html
    author.json       # 可選，但建議提供
    assets/
```

啟動 Release Build 後，在 HUD selector 選擇 `my-hud`。自訂 package 會由 `/hud_user/my-hud/` 提供，內建 package 由 `/hud/` 提供；相同 style ID 的 user package 可以覆蓋內建樣式。

以下名稱是保留的 helper directory，不會被列為可選 HUD package：`shared`、`assets`、`telemetry`、`common`、`fonts`、`css`、`js`。

自訂 HUD 的完整開發契約可先看 [[HUD 開發指引|HUD-Overlay-Development]]；需要逐行對照實作時，再看 Repository 的 [`hud_overlay/HUD_DEVELOPMENT_GUIDE.md`](https://github.com/eddie772tw/FH6-HorizonTuner/blob/v1.8.4/hud_overlay/HUD_DEVELOPMENT_GUIDE.md) 與 [自訂 HUD 部署指南](https://github.com/eddie772tw/FH6-HorizonTuner/blob/v1.8.4/docs/guides/portable-custom-hud.md)。

## 畫面卡頓的處理

- 先確認遊戲、HUD 與 Dashboard 是否同時高負載。
- 減少不需要的共用 telemetry cards。
- 調整 G-Force、四角卡片與圖表的 scale/opacity。
- 若使用 uncapped 或高刷新率，先用穩定的遊戲幀率進行比較。
- 若是資料停止更新而不是單純畫面卡頓，請先看 [[排錯|Troubleshooting]]。

## English

v1.8.4 includes 32 main-gauge styles, five settings tabs, nine independent audio heads and five auxiliary gauge faces; `cyberpunk_hud`, `fh5_arc`, and `motec_gt3` are WIP and hidden by default. Enable Show WIP Gauges to list them. Shared cards now include a tape compass instead of Live Map. Desktop Full/Lite builds provide the native transparent window; web controls alone cannot launch it. Custom `hud_overlay/<name>/index.html` packages beside the executable remain supported.

## 日本語

v1.8.4 には 32 個のメイン HUD package があり、`cyberpunk_hud`、`fh5_arc`、`motec_gt3` は WIP として通常は非表示です。Show WIP Gauges で表示できます。共通カードは Live Map ではなく帯状 Compass を使用します。透明ウィンドウには Full/Lite デスクトップ版の native host が必要です。EXE の隣に置くカスタム HUD package も引き続き利用できます。
