# Tuning Workbench：四階段調校工作台

本頁對照 [v1.8.4](https://github.com/eddie772tw/FH6-HorizonTuner/tree/v1.8.4)。Full 的 Tune 工作區使用四階段工作流；舊版五步驟的「齒比 → 底盤 → 胎壓 → Step 5 診斷」順序已不適用。

## 開始前

- 確認 [[車輛參數|Car-Parameters]]、車輛身份、PI/Class、改裝與遊戲可見滑桿範圍。
- 顯示單位與遊戲單位要一致；輸入未知時保留未知，不要填假數值解鎖按鈕。
- 觀測與設定須屬於目前車輛。換車、改裝或變更關鍵輸入後，重新檢查證據資格。
- 建議由 Rust 統一計算；UI 不會把設定直接寫進遊戲。需自行套用並路測。

## Step 1：Goal & Setup

選擇 Road、Drift、Rally、Cross Country 或 Drag 目標，確認車輛機械輸入、季節、動力類型與變速箱能力。CVT 必須明確選擇，不會從車名或單一檔位自動推測。

## Step 2：Chassis & Tires

在機械輸入就緒後，查看懸吊、彈簧、防傾桿、阻尼、差速器、胎壓與定位等建議。輸入與可調範圍決定哪些結果可用，仍需檢查遊戲滑桿。

空力為選填：前後下壓力都留白會跳過空力修正；只有一端數值時需要前空力比例；兩端都有數值可直接使用。不要把數字 0 一律當作「自動推導」。

## Step 3：Engine data & gearing

ICE 使用實際引擎觀測與合格的 moving-sweep 證據建立動力帶；AEGO Road 同時分配一檔、終傳與最高檔。舊觀測可供查閱，但資料不足或目標不可行時會阻止推薦，最大馬力／扭力數字本身不是 measured readiness。

EV 走獨立的動力證據／逐檔流程，保留車輛與設定來源，不以 ICE RPM sweep 替代。EV Beta 的實作與回放測試不等於真實原生 EV 的端到端遊戲驗收；本 Wiki 不宣稱後者已通過。

### 終傳齒比平衡

延續 v1.8.3，Step 3 提供終傳比拉桿、數值輸入與重設，在取位誤差範圍內重配每檔齒比。僅開放目前具合格推薦、4–10 檔、完整可調的 ICE 離散檔位變速箱；使用者須輸入自己在遊戲中觀察到的終傳及各檔範圍與 0.01 步進。EV、CVT、固定或僅終傳可調變速箱不開放此入口。

v1.8.4 強化次要齒比分配、飽和範圍與檔距上下限的防護；不合法的重配不會逐檔強制裁切成推薦。重配不保證遊戲加速時間或換檔表現相同。詳見 [正式數值契約](https://github.com/eddie772tw/FH6-HorizonTuner/blob/v1.8.4/docs/tuning/ratio-balance-v1.md)。

### CVT 的目前限制

CVT 目前仍是 foundation：選擇變速箱能力、原始 capture、來源與連續性資格、保存及重播。

| 能力 | v1.8.4 行為 |
| --- | --- |
| unknown / 未提供 | 需要先確認遊戲可見能力 |
| fixed | 不支援調整 |
| final-drive-only | 可以驗證 capture；solver 仍不支援 |
| simulated-gears | 尚需另一個實車驗證切片 |
| EV + CVT | 目前不支援此組合 |

`captureStatus: qualified` 不表示 CVT 物理已校準；`ratioPreview`、`gearing`、`recommendation` 仍為 null，`measuredEngine`、`gearingAvailable` 為 false。沒有可套用推薦，不要以 legacy solver 繞過限制。詳見 [CVT 契約](https://github.com/eddie772tw/FH6-HorizonTuner/blob/v1.8.4/docs/tuning/cvt-foundation.md)。

## Step 4：Setup verification

此步驟要求機械輸入、引擎輸入、量測證據及齒比可用性都就緒。若資料不足，先回 Step 1 或 Step 3 補齊；不能只按過前面頁面就視為合格。

保存 baseline setup，記錄實際 run、摘要與 A/B 比較，再作出保留／調整決策。一次改少量且可解釋的參數，使用相同車輛、賽道、路面與駕駛條件比較。測試或工程先驗不能冒充官方遊戲常數。

## Developer Tuning View 與 AI 入口

Developer View 是實驗性輸入／輸出與 capture 工具。未完整記錄遊戲版本、車輛身份、改裝、路面／天候與輔助設定的資料，不應升格成 production calibration profile。

正式 AI 調校使用 MCP `calculate_tuning_workflow` 或 Rust CLI `solve workflow`，共用桌面的 Rust owner。舊 `run_dev_tuning_solver`／`run_gearing_solver` 與 `solve chassis/gearing/full` 保留相容契約，不能當成正式工作流的替代品。請見 [[MCP 整合|MCP-Integration]]。

## 建議的調校迴圈

車輛與目標 → 底盤／輪胎 → 合格動力觀測及齒比 → 遊戲內套用 → 驗證 run → A/B 比較 → 決策。

來源：[工作流順序與 readiness](https://github.com/eddie772tw/FH6-HorizonTuner/blob/v1.8.4/frontend/src/features/tuning/tuningWorkflow.ts)、[調校研究索引](https://github.com/eddie772tw/FH6-HorizonTuner/blob/v1.8.4/docs/tuning/README.md)。

## English

v1.8.4 uses four stages: Goal & Setup, Chassis & Tires, Engine data & gearing, and Setup verification. Rust owns recommendations and readiness. Step 4 requires qualified measured evidence and available gearing. EV uses its own evidence path; genuine native-EV end-to-end acceptance is not established here. CVT currently supports explicit selection, capture qualification and replay only: no solver, ratio preview or applicable recommendation. Legacy quick solvers must not bypass these restrictions.

## 日本語

v1.8.4 は Goal & Setup、Chassis & Tires、Engine data & gearing、Setup verification の 4 段階です。推奨値と readiness は Rust が管理します。Step 4 には適格な実測証拠と利用可能なギア結果が必要です。EV は専用の証拠経路を使いますが、実車のエンドツーエンド検証完了を意味しません。CVT は明示選択、採取データ資格、保存／再生までで、solver、ratio preview、適用可能な推奨値は未提供です。
