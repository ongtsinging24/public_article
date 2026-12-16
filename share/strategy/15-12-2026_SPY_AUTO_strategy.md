> 🔒 分享版：已移除個人持倉／部位／保護與帳戶資訊（shareana rule3）。

# SPY 策略卡（自動，FP 落地後 TREND2+TREND）

## S_1｜AUTO SPY TREND2+TREND 22:27｜SPY 12-14 收在 PW 700 下（697.43）；負 gamma 加上 12-18 OPEX 前不開倉、不追空，要連 2 場收在 719 以上才重啟指數多頭

### S_1_1｜TL;DR

- **結構**：PW 700 在 DT 已連 4 個場次（12-09、12-10、12-11、12-14），**12-14 收在它下面 0.4%**。CW 與 HW 在 12-14 單場跳到 800／768，沒有持續性，不採用。MO 制度是負 gamma，ZG 717；ADX 30.78 偏空主導；VWAP(週) 711.62 在現價上方。
- **機構避險訊號**：12-14 的指數 flow 是**拆避險**，不是加避險。SPX 12-18 7050P btc 15,766 口；SPX Mar'27 7050 C／P 各約 1.5 萬口疑似 collar 平倉（包裹單，證據等級低）；SPY 全鏈 `tot_oi_chg` −204,359；SPY Mar'27 670P 平倉、改買 640P，保護往下移。FN 12-14 也寫「Downside positioning has been eviscerated」。
- **讀法**：put 少了，往下的燃料變少；但 FN 量到 MM gamma 約 −$5bn，在歷史最負附近，而且到 12-31 會更負。所以是**高波動、雙向**，不是看多訊號。
- **預測帳本：不寫**。FN「7k 是底、12-31 pin 7,250」換成 SPY 是「12-31 收在 >= 724」，IV 隱含 17.4%。我方沒有偏離 IV 的依據：SG 水位的 S/R 宣稱已被證偽，PW 條件守住率只有 66.7%。

**縮寫對照**
- PW／CW／HW = Put Wall／Call Wall／Hedge Wall（SG 的 put 牆／call 牆／避險牆）
- KGS = Key Gamma Strike（gamma 最大履約價）
- ZG = Zero Gamma（gamma 翻轉價）
- VT = Volatility Trigger（波動觸發價，SG 的放波動／吸震分界）
- DT = SpotGamma data_table（牆位 SSOT）
- MO = SG market_overview keyLevels
- FN = SpotGamma Founder's Note
- FP = SpotGamma FlowPatrol
- GR／DR = Gamma Ratio／Delta Ratio
- IVR = IV Rank
- RV／IV = 實現／隱含波動
- VRP = Volatility Risk Premium（IV − RV）
- OPEX = 選擇權到期日
- PPI = Producer Price Index（生產者物價）
- bto／btc／sto／stc = buy-to-open／buy-to-close／sell-to-open／sell-to-close（買開／買平／賣開／賣平）
- mgrid = `strategy_card_kit.py` 的同 moneyness IV 格
- ADX = Average Directional Index（趨勢強度）
- SSOT = Single Source of Truth（唯一權威來源）

### S_1_2｜TREND2 跨日框架（scan_section＋DT 多場次）

**DT 牆位的多場次序列**（as-of 用 Previous Close 反查；來源 `spotgamma_report/auto/data_table/SPX_data-table_2026-12-*.csv`）

| as-of（收盤） | SPY 收 | KGS | HW | CW | PW | GR | 1M RV | 1M IV | IVR |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| 12-04 | 728.16 | 730 | 730 | 775 | 700 | 0.604 | 30.5% | 17.2% | 0.306 |
| 12-07 | 721.11 | 710 | 730 | 750 | 715 | 0.527 | 26.3% | 18.9% | 0.390 |
| 12-08 | 724.37 | 710 | 730 | 750 | 715 | 0.602 | 25.7% | 17.5% | 0.323 |
| 12-09 | 724.63 | 710 | 730 | 750 | **700** | 0.532 | 25.1% | 18.4% | 0.367 |
| 12-10（CPI） | 703.50 | 710 | 720 | 750 | **700** | 0.515 | 26.9% | 21.0% | 0.496 |
| 12-11 | 705.37 | 710 | 720 | 721 | **700** | 0.516 | — | — | — |
| 12-14 | **697.43** | 700 | 768 | 800 | **700** | 0.447 | 27.3% | 20.1% | 0.453 |

（12-11 那列的 RV／IV／IVR 欄這次沒讀到，留空。12-12 檔與 12-11 檔 Previous Close 同為 703.5，是重複檔，不算一個場次。）

- **PW 700 是唯一有持續性的牆**：12-09 起連 4 場不變，12-14 收盤跌破 0.4%。依 scan 的 PW 基準：官方無條件守住率 89%，觸及後約 67%，需要收盤確認。
- **CW 750 → 721 → 800、HW 720 → 768 都是單場跳動**，依「牆位要多場次持續性」不採用。MO 的 VT 也同步從 720 跳到 768（scan 標「突變」），一樣只當單場讀數。12-14 那筆新水位要等 12-15 場次確認，才能進觸發表。
- **KGS 710 → 700**：gamma 最大履約價往下移到 PW。
- **12-10 CPI 單日 −2.9%**（724.63 → 703.50）之後就沒有收回 710。

**scan_result 15-12 的重點**（`log_gen_by_roma/scan_section/15-12-2026_SPY_scan_result.md`，22:07；SG 結構 as-of 12-14）
- 制度：MO dealer Net GEX −$1.99B，負 gamma；ATM 切片 −$3.95B；Dealer 近 5 日 −$6.01B → −$5.32B，「負 gamma 制度穩定」。
- 翻正臨界是 MO ZG **717**（距現價 +2.81%，在水位誤差 p90 3.0% 以內）；自算 ZG 721.84。
- ADX 30.78，空方主導；VWAP(週) 711.62；VP 的 VAL 734.18，現價在價值區下方。
- Gamma 集中：下方 685／680／675 各約 −$2.3B（放波動帶），上方 756 到 767 是 +$1.3B 到 +$1.5B。
- VRP：20 日 RV 27.1% 對 IV 20.1%，VRP −7.1pt。但 10 日 RV 18.2%，換這個窗口 VRP 是 +1.9pt，**方向結論會翻面**（scan 自己標「不穩，勿單獨據此進場」）。FN 的 SPX 也是同一件事：VIX 比 10 日 RV 高 6.4、比 20 日 RV 低 3.4。⇒ **不能說「保護便宜」**。
- L0 估值陳舊 30 天（2026-11-15 基準），估值軸降權，只引一行：等待區 $633 到 $728，現價在區內。

**TREND2 結論**：從 12-10 CPI 那段破位延續到 12-14，SPY 失守 4 場次的 PW 700。結構是負 gamma、在 ZG 717 下方。牆位上方只有 PW 700 和 ZG 717 兩條可信水位，CW／HW 剛跳過，暫不可用。

### S_1_3｜TREND 即時／事件層

**FP 12-15 落地檔**（`flowpatrol_2026_12_15.log`，`session_date: 2026-12-14`，publish 12-15）

| 標的／合約 | bto | btc | sto | stc | 讀法 |
|---|--:|--:|--:|--:|---|
| SPX 12-18 7050P | 1,397 | **15,766** | 0 | 0 | 空方回補 short put（btc）；DTE 4，有機械性成分 |
| SPX Mar'27 7050P／7050C | 0 / 1 | 30 / **15,160** | 0 / 0 | **15,079** / 0 | put stc＋call btc 同量：**疑似平掉 collar 或合成空單**。兩列都帶 ⚠pkg（包裹單 bto/sto 可能反號），證據等級低 |
| SPX Dec'27 6800P | 0 | 10,392 | 0 | 10,394 | btc ≈ stc，等量換手，沒有淨方向 |
| SPY Mar'27 670P | 0 | 0 | 4,293 | **5,961** | 同 spread id 8917 |
| SPY Mar'27 640P | **6,120** | 0 | 6 | 0 | 與上列成組：**保護從 670 下移到 640**（同到期 Roll 下移），另有 4,293 口 670P sto |
| SPY 全鏈（heavy_daytrade） | — | — | — | — | tot_vol 13.6M，**tot_oi_chg −204,359**，flow_ratio 23.52（HFT 主導） |

- **機構避險訊號＝拆避險**：SPX 以 btc／stc 為主，SPY OI 淨減 20 萬口，SPY 長天期保護下移 30 點。這和 FN 12-14「Downside positioning has been eviscerated」、「SPX gamma positive <6,600、flat <6,900」一致。
- **但拆避險不等於看多**（put closing ≠ bullish）：它代表往下的 dealer 燃料少了；往上要靠 12-18 之後的 vol crush 和 vanna，這是 FN 的劇本，未經前瞻驗證。
- vendor narrative 把 12-14 的 flow 歸因於「Oracle's upbeat earnings」。但 FN 12-15 AM 才寫「ORCL +6% after earnings」，時序對不上；那段是 AI 生成的衍生層，不採用。

**FN 12-15 AM（07:00 ET）的 SPX 水位換算成 SPY**（比值 697.43 / 6,985 = 0.09985；這是 `CC` 換算，不是 SG 給的 SPY 水位）

| FN（SPX） | 角色 | SPY 等價 | SPY 自有水位（DT／MO，as-of 12-14） |
|---|---|--:|---|
| 7,400 | 壓力 | 738.9 | VAL 734.18 |
| 7,250 | 壓力；FN 的 12-31 pin | 723.9 | MO CM 723.71 |
| 7,200 | **Pivot**（12-10 更新，<偏空、>偏多） | 718.9 | MO ZG 717 |
| 7,100 | 壓力 | 708.9 | MO C3 708.90、LG2 710 |
| 7,000 | 支撐；FN「7k 是底」 | 699.0 | **PW 700（連 4 場）** |
| 6,900 | FN 本週空方框下緣上界 | 689.0 | MO C2 688.44 |
| 6,800 | 支撐 | 679.0 | gamma −$2.3B 帶 675 到 685 |

**catalyst**（`strategy_card_kit.py catalysts SPY --until 2027-01-16 --peers QQQ,NVDA,MU`，09:28 ET；宏觀事件取自 FN sticky banner 與正文。TradingView 經濟日曆這次沒被授權，所以沒有獨立核對）

| 日期（ET） | 標的 | 事件 | 反應場次 | 隱含波幅 |
|---|---|---|---|---|
| 2026-12-15 | 大盤 | PPI 08:30 ET（FN：約 1/3 vol 點溢價） | 12-15 | — |
| 2026-12-16 | VIX | VIX 到期 | 12-16 | — |
| 2026-12-17 | 大盤 | Jobless Claims（FN：外加少量 vol） | 12-17 | — |
| 2026-12-17 | MU | 財報 AMC | 2026-12-18 | ±9.1%（straddle 79.10，K=740） |
| 2026-12-18 | SPY／SPX | **季度 OPEX（三巫）** | — | — |
| 2026-12-24 | 大盤 | 半日盤 | — | — |
| 2026-12-31 | SPX | OPEX；FN：最大的 SPX gamma 來源 | — | — |
| 2027-02-24 | NVDA | 財報（窗口外） | — | — |

回顧（不取代上表）：12-10 CPI 那天 SPY −2.9%；FN 12-14 把本週空方預測從 6,800 到 6,900 下修為「7k 是 floor」。

**IV 隱含機率**（`forecast_ledger.py implied SPY`，spot 697.43＝12-14 收盤；⚠ 美東 09:28 盤前取數，鏈上 IV 可能偏離，只看量級）

| 事件 | SPX 等價 | 窗口 | IV | IV 隱含 |
|---|---|---|--:|--:|
| 任一收盤 < 689 | 6,900 | 12-15 到 12-18（4 場） | 23.1% | 48.7% |
| 任一收盤 >= 719 | 7,200（Pivot） | 4 場 | 22.2% | 16.3% |
| 任一收盤 < 679 | 6,800 | 12-15 到 12-31（12 場） | 21.4% | 47.3% |
| 12-31 收盤 >= 724 | 7,250（FN pin） | 12 場 | 18.6% | 17.4% |

（「收破 699」那列印 100.0%，因為 spot 已經在 699 下方，是退化值，不列。）

- **左尾比右尾厚**：OPEX 前收破 689 約 49%，收回 Pivot 719 約 16%。FN 認為 7,000 是底，但市場的定價沒有買單。
- **預測帳本：不寫**。理由：FN 的「7k floor／7,250 pin」是 SG 水位的 S/R 宣稱，我方回測已證偽這一類宣稱，PW 條件守住率只有 66.7%。我方給不出偏離上表 IV 的機率依據，依 savest runbook「我方 ≈ IV 就不寫」。

### S_1_5｜前卡回檢（`ls_strategy/dec_2026/07-12-2026_SPY_QQQ_MNQ_strategy.md`；三分類）

| 前卡宣稱 | 12-07 後實際（DT Previous Close） | 分類 |
|---|---|---|
| X7：SPX < 7,000（SPY < 699，PW 700）⇒ 週計畫情境 B／C | 12-14 SPY 收 697.43、SPX 6,985 | 觸發條件**成立**（12-14） |
| X1：SPX >= 7,420 且 QQQ >= 668 ⇒ 重啟指數多頭 | 12-07 後 SPY 最高收 724.63，沒走到 741 | **未檢驗** |
| S_2_2：到 12-10 CPI 前是高波動、偏下行的事件窗 | 12-10 SPY −2.9%（724.63 → 703.50） | **成立** |
| IV 隱含：SPY 5 場內收破 700 的機率 26.2%（12-07 到 12-11） | 5 場最低收 703.50，沒出現 | 不是帳本列（我方 ≈ IV），只記錄：**事件未發生** |
| IV 隱含：SPY 10 場內收破 700 的機率 40.6%（12-07 到 12-18） | 第 6 場（12-14）收 697.43 | 不是帳本列，只記錄：**事件已發生** |

前卡沒有帳本列，所以沒有帳本 id 可回寫。
