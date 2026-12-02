> 🔒 分享版：已移除個人持倉／部位／保護與帳戶資訊（shareana rule3）。

# AVGO 策略卡（自動，FP 落地後 TREND2+TREND）

保護只用價差，板塊層優先

### S_1_1｜TL;DR

**1. 新場次是 11-25（Thanksgiving 前一天）**
- 場次判定：DT `SPX_data-table_2026-11-26.csv` L375 的 prevC 是 **300.86**；前一份 `_11-25.csv` L377 的 prevC 是 301.08。scan L5 也寫 `dt asof=2026-11-25`。
- 11-26 美股休市（Thanksgiving）。本卡取數時間是 2026-11-26 08:28 ET，最新真收盤就是 11-25。
- 11-25 走勢：
  - 盤中最低 **278**。DT `_11-26` L375 的 52W Low 從 289.77 降到 278，Investing.com／Robinhood 也報 session low $278（外部，見 S_1_3 (e)）。
  - 278 相對前收 301.08 是 **-7.67%**；收盤 300.86 相對低點反彈 **+8.22%**（自算）。
- 同場次對照（DT prevC；`_11-25`→`_11-26`）：

  | 標的 | 11-24 | 11-25 | 11-25 漲跌 | 出處 |
  |---|---:|---:|---:|---|
  | AVGO | 301.08 | 300.86 | **-0.07%** | L377→L375 |
  | SOXX | 128.62 | 127.98 | -0.50% | 前卡→`_11-26` L4127 |
  | SMH | 427.58 | 422.46 | -1.20% | 前卡→`_11-26` L4066 |

  - FP `flowpatrol_2026_11_26.log` 的 1dR 可交叉核對：SOXX -0.50%（L194）、SMH -1.20%（L118）。
- ⇒ 11-25 是板塊下跌日，AVGO 收盤比 SOXX 強 +0.43pp。前卡要求在「板塊上漲日」檢驗相對強弱，這一場不符合，記為**未檢驗**。

**2. 牆位（DT 是 SSOT，`_11-26` L375）**
- KG 300（連 4 場）、HW **330（連 3 場）**、CW 400、PW 300，全部沒變。
- 收盤 300.86 的距離：PW／KG **+0.29%**、HW -8.83%、CW -24.8%、新 52W Low 278 +8.22%。
- **T3b 用收盤判定，沒有觸發**。但盤中已經測到並跌穿 PW，最深低 7.3%，收盤收復。這是 n=1 的描述，不外推成「PW 有支撐力」：PW 條件守住率 66.7% 只驗過指數 ETF，不能套在個股。

**3. vol（DT，11-24 → 11-25）**

| 欄位 | 11-24 | 11-25 |
|---|---:|---:|
| IVR | 0.8639 | **0.8878** |
| SkewR | 0.068 | **0.084**（仍偏 put 貴） |
| 1M IV | 71.40% | **72.44%** |
| 1M RV | 85.63% | 83.58% |
| VRP | -14.2pt | **-11.1pt** |
| Garch | 0.9221 | 0.8551 |

- 同 moneyness IV（S_1_3 (d)）：對 11-23 盤後基準，各格一致 **+5.8～+10.2pp**；Dec-11 的 -15%−ATM skew 從 11.4pp 變成 10.8pp。
- ⇒ 是**整面水位上移**，不是 put skew 變陡。Dec-11 到期包含 12-09 財報，DTE 縮短會讓財報變異的權重自然變大，所以「水位上移」有一部分是日曆機械效應，不能直接讀成「保護變貴」。

**6. 預測帳本：本卡不寫。**
- IV 隱含已記錄在 S_1_3 (d)。
- 我方沒有附基準率的機率：PW 守住率 66.7% 只驗過指數，不能套個股。

**縮寫表**

| 縮寫 | 全稱 |
|---|---|
| PW／CW／HW／KG | Put Wall／Call Wall／Hedge Wall／Key Gamma Strike |
| DT | SG data_table（牆位 SSOT） |
| IVR／SkewR／Garch | IV Rank／Skew Rank（高＝call 貴、低＝put 相對貴）／Garch Rank |
| RV／VRP | Realized Vol／Vol Risk Premium（IV − RV） |
| OIM | SG Options Implied Move（日 σ，不是財報 IM） |
| IM | 財報隱含波幅（0.85×straddle） |
| LVP／HVP | synth 最正／最負 gamma 價位 |
| FP／FN | SG FlowPatrol／Founder's Note |
| ER／DTE／LEAP | 財報／距到期天數／長天期選擇權 |
| ATR | Average True Range |
| BePS | Bear Put Spread |
| BTO／STO／BTC／STC | Buy/Sell To Open、Buy/Sell To Close |
| ΔOI | 未平倉量變化 |
| TPU | Google Tensor Processing Unit（AVGO 代工設計的 ASIC） |

---

### S_1_2｜TREND2 跨日框架（DT 是 SSOT；場次用 Previous Close 還原）

**DT 逐場次**（接續前卡 S_1_2，新增 11-25 一列）

| 場次（prevC） | KG | KeyΔ | HW | CW | PW | 52W Low | IVR | SkewR | Garch | 1M IV | 1M RV | VRP | Skew | Call／Put 量 | P/C OI | DR | OIM |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|---:|---:|---:|
| 11-23（313.54） | 300 | 600 | 330 | 400 | 300 | 289.77 | 0.7556 | 0.112 | 0.9506 | 66.70% | 86.81% | -20.1 | -0.1093 | 153,106／109,609 | 1.05 | -0.7075 | 13.20 |
| 11-24（301.08） | 300 | 100 | 330 | 400 | 300 | 289.77 | 0.8639 | 0.068 | 0.9221 | 71.40% | 85.63% | -14.2 | -0.1363 | 141,315／115,655 | 1.0327 | -0.5874 | 13.57 |
| **11-25（300.86）** | 300 | 100 | 330 | 400 | 300 | **278** | 0.8878 | 0.084 | 0.8551 | 72.44% | 83.58% | -11.1 | -0.1224 | 157,117／119,963 | 1.03 | -0.5517 | 13.76 |

出處：`_11-24.csv` L361、`_11-25.csv` L377、`_11-26.csv` L375。

**多場次持續性**
- HW 330 連 3 場，KG 300 連 4 場，PW 300 和 CW 400 延續。
- Key Delta 100 連 2 場（11-24、11-25），只列描述，不入觸發表。
- DT Top Gamma Exp 2026-12-19（本機時區偏移，實為 Dec-18）、Top Delta Exp 2027-12-18，兩場都沒變。
- 讀法（描述，沒有經過前瞻驗證）：
  - 盤中 -7.67% 的深跌沒有改變任何一道牆。
  - Put 量 119,963 只比前場多 3.7%，沒有恐慌放量。
  - P/C OI 1.03 持平。

**synth／v4**（scan L105-109、L24）
- LVP：335（11-23）→ 332（11-24）→ **322（11-25）**，連續下移 2 日（scan L161）。
- HVP 維持 210。
- scan 標「synth HVP 210 vs V4 CW 400 分歧 47.5%」，台上水位用 V4。
- v4 dealer Net GEX：-$0.26B → **-$0.43B**（近 5 日），負 gamma 制度穩定（scan L287-289）。
- ATM 切片 Net GEX +$0.04B，邊緣正值（scan L262）。scan 自己註明這個標籤的增量資訊約為 0。

**OIM（日 σ）**
- 13.76（DT L375），約 ±4.58%/日。
- 週 1σ 區間 $270.06～$331.66（scan L198-199）。

**ATR 停損（機械值）**
- **$260.9**：ATR 6.6%×2，基準 2026-11-24（scan L155）。
- 距 300.86 為 -13.3%。

**IV term**
- IV Slope (NE 45) -0.23，近月高於遠月（scan L238）。
- scan 歸因於財報型 backwardation，ER 在 13 天後。

**Layer 0**（估值卡 11-15，scan L83-94）
- 等待區 $354～$430、Base $506、Bear $234。
- FW_PE 16.7x（NTM EPS $18.06）。
- 現價低於等待區下緣 **-15.0%**。
- scan 寫「確認 LVP 穩定後進場」，目前不成立：LVP 連 2 日下移，收盤也在 LVP 下方。

**宏觀背景**（同日溫度計，不作前瞻論據；scan L10-20）
- QQQ GEX(MO) -880M、IVR 0.76。
- VVIX 115.38、MOVE 97.54。
- HY OAS 372bp，Δ5 +29（as-of 11-24）。
- SOFR−IORB 連 4 日 >0。

### S_1_3｜TREND 即時／事件層

**(a) catalyst 表**

- 指令：`strategy_card_kit.py catalysts AVGO --until 2026-12-19 --peers MRVL,NVDA`
- 取數 2026-11-26 08:28 ET，Thanksgiving 休市日盤前。straddle 是殘留報價，要 RTH 重抓 ☐。

| 日期（ET） | 標的 | 事件 | 反應場次 | 到期／履約價 | 隱含波幅（0.85×straddle） |
|---|---|---|---|---|---|
| 2026-12-01 | MRVL | 財報 AMC | 2026-12-02 | 2026-12-04 K=131 | ±13.4%（straddle 20.70） |
| 2026-12-09 | **AVGO** | **財報 AMC** | 2026-12-10 | 2026-12-11 K=300 | **±12.2%**（straddle 43.27） |
| — | NVDA | 財報（下次未公告） | — | — | — |

- 套在 300.86，ER 區間約 **$264.2～$337.6**（自算）。
  - 下緣在 ATR 260.9 上方約 3 點。
  - 上緣高於 HW 330。
- 11-25 盤中低點 278 已經落在 ER IM 區間內。
- 宏觀日程（CPI／FOMC／NFP）：本輪 TradingView `get-economic-calendar` 沒有權限，**沒查到** ☐。

**(b) FP：`flowpatrol_2026_11_26.log`（session 2026-11-25，L6；標題 "SPY Leads Historical Bullish Index Options Rebound"）**

- AVGO **沒有出現**在任何一張表（全檔 grep 0 命中）。
- 前卡的 `Jan-21-28 400C/400P` 包裹單沒有後續列。

板塊背景（只描述，不外推到 AVGO；買／賣軸零前瞻力）：

- **SMH 350P，spread=8865**（L118-119、L168-169）
  - `Jan-15-27 350P` **BUY(greek)**，d$ -168.96M、v$ +856,647，oi 42,060。
  - `Feb-19-27 350P` **SELL(greek)**，d$ +134.33M、v$ -838,524，oi 3,779。
  - 同 strike、兩個到期一買一賣。L92 的 Jan 腳是 bto 13,353 對 btc 5,163；Feb 腳沒有 bto/sto 列。
  - ⇒ 形式上是把 put 從 Feb 往前移到 Jan（或反向 calendar），開平倉軸無法定 ☐。
  - 前卡記錄 11-24 有 `Feb-19-27 350P/300P` BePS 的 bto 12,985，這次 Feb 腳變賣方，可能是同一批倉位調整，未證 ☐。
- **SOXX Dec-24-26，spread=9702**（L194-195、L255-256）
  - 131C bto 10,001、BUY(prem) 49.58M。
  - 100P sto 10,012、SELL(prem)，該腳標 `⚠名目?`，prem 不可引用。
  - ⇒ 形式上是「買 call＋賣 put」的 risk reversal 開倉，prem 等級證據，不作論據。
- **指數**：SG 敘事（L41-47）稱 SPY 大量平掉短天期保護 put，delta +$2,152M（99th %ile）。這是衍生層，只當 context。

**(c) 開平倉層（strike_ladder meta，全鏈 kept_oi_sum）**

| oi_asof | kept_oi_sum | Δ | volpos_oi0_pct | stale_vol_pct | 抓取時間 |
|---|---:|---:|---:|---:|---|
| 11-23 | 2,368,936 | — | 5.6% | — | 前卡 |
| **11-24** | **2,435,777** | **+66,841（+2.8%）** | 6.1% | 26.7% | 11-25 19:01 ET |

- 11-24（-3.97% 下跌日）全鏈 OI 淨增 2.8%，偏向有新倉，但**方向未知**。
- call／put 拆分要解 gz，本輪沒有權限 ☐。
- 11-24 這份 meta 是 `exp_mode=all`、`band=null`，和前卡口徑是否一致沒核 ☐。
- 11-25 結算（盤中破 PW 那一場）的 ladder 要等 11-26 收盤後抓。11-26 休市，可能延到 11-27 ☐。

**(d) 同 moneyness IV／保護急迫度**

- 取數 2026-11-26 08:28 ET，休市日盤前。
- 報價沒有 `*` 標記，smile 平滑，沒有前兩張卡那種 +5% 斷崖，判為**可用但非 RTH** ☐。

```
mgrid AVGO 2026-12-11 S=300.86@2026-11-26 -15:0.9539 -10:0.9055 -5:0.8731 +0:0.8460 +5:0.8460
mgrid AVGO 2026-12-18 S=300.86@2026-11-26 -15:0.8533 -10:0.8296 -5:0.8030 +0:0.7659 +5:0.7847
```

| 到期 | -15% | -10% | -5% | ATM | +5% |
|---|--:|--:|--:|--:|--:|
| 12-11 | 95.4%（+9.2pp） | 90.5%（+8.4pp） | 87.3%（+9.8pp） | 84.6%（+9.8pp） | 84.6%（+10.2pp） |
| 12-18 | 85.3%（+5.8pp） | 83.0%（+8.3pp） | 80.3%（+9.0pp） | 76.6%（+7.6pp） | 78.5%（+8.3pp） |

- 基準是 `--prev` 11-23 盤後兩行（S=313.55），也就是前卡指定的基準。
- 讀法：
  - 各格一致上移，put skew 沒有變陡。
  - Dec-11 到期包含 ER，DTE 18→15 會機械性抬高財報權重。
  - ⇒ **不能**讀成「保護比 11-23 貴 9pp」。
- 保護貴不貴的另一個參照是 DT：SkewR 0.084（put 相對貴）、IVR 0.8878。

**IV 隱含左尾**（`forecast_ledger.py implied`

| 事件 | 窗口 | IV 取值 | IV 隱含機率 |
|---|---|---|---:|
| 任一收盤 <278（新 52W 低） | 11-27～12-10，10 場，含 ER 反應場次 | 88.0%（Dec-11 K=280） | **58.4%** |
| 任一收盤 <264.6（前卡 ER IM 下緣） | 11-27～12-17，15 場 | 85.4%（Dec-18 K=265） | **50.7%** |

**帳戶層**
- ⇒ AVGO 單檔不是主要風險源，**板塊層零保護才是**。

**(e) 外部新聞（WebSearch，取數 2026-11-26）**

- **11-25 盤中低點 $278**：Investing.com 報 session low $278、早盤一度 -4.6%；Robinhood 日資料同樣是 low 278、high 304。這是 DT 52W Low 之外的第二來源。
- JournalArta：09:35 ET 跌 -6.86% 到 $280.43，收盤 **$300.86（-0.07%）**，和 DT prevC 一致。
- Tradingkey 寫「-5.22%」，和兩個收盤來源不一致，判為盤中時點數字，不採用。
- 報導歸因（**都不作論據**）：
  - AI 支出疑慮、關稅消息、半導體板塊賣壓。
  - 「Google 削減 2027 TPU 訂單」：只找到 DatacenterDynamics 轉述 SemiAnalysis 下修 2027 TPU 出貨與 AVGO CoWoS 產能（215k，原 250k），**發布日期無法確認** ☐。
  - ⇒ 列為前卡 (2)「AVGO 自身因素」的**候選假設**，等 12-09 財報指引驗證，不硬套。
- Sources：
  - [Why is Broadcom stock sliding today? — Investing.com](https://investing.com/news/stock-market-news/why-is-broadcom-stock-sliding-today-93CH-5051106)
  - [Broadcom Stock Closes at $300.86 After Rebounding From Early Slide — JournalArta](https://journalarta.com/en/2026/11/26/broadcom-shares-edge-down-as-late-rebound-trims-early-ai-selloff/)
  - [Broadcom stock falls to $282.09 as chip shares slide — JournalArta](https://journalarta.com/en/2026/11/25/broadcom-stock-falls-to-282-09-as-chip-selloff-deepens/)
  - [AVGO Moved Down by 5.22% on Nov 25 — Tradingkey](https://tradingkey.com/news/market-movers/262322277-market-movers-avgo-20261125)
  - [Broadcom: AVGO Stock Price Quote — Robinhood](https://robinhood.com/us/en/stocks/AVGO/)
  - [The $2 trillion chip rally is unraveling — Yahoo Finance](https://finance.yahoo.com/markets/article/the-2-trillion-chip-rally-is-getting-wiped-out--heres-what-history-says-comes-next-145306996.html)
  - [Google rumored to have partnered with AMD on TPU v10 as shipments revised down — DatacenterDynamics](https://www.datacenterdynamics.com/en/news/google-rumored-to-have-partnered-with-amd-on-tpu-v10-as-shipments-of-current-generations-revised-down-report/)
  - [Broadcom won't win all Google TPU orders — DIGITIMES](https://www.digitimes.com/news/a20260612PD200.html)

### S_1_5｜前卡回檢（[[25-11-2026_AVGO_AUTO_strategy]] S_1_5「下一卡可證偽點」；三分類：成立／證偽／未檢驗）

| # | 前卡宣稱／條件 | 結果 | 說明 |
|---|---|---|---|
| (1) | T3b／PW 300：收 <300 ⇒ 評估價差保護；守住要真的測到 300 才算 | **成立（收盤守住，描述，n=1）** | 11-25 盤中最低 278，已測到並跌穿；收盤 300.86 收復。只是單一場次，不外推成 PW 支撐力；個股沒有條件基準率 |
| (2) | 板塊上漲日，AVGO 是否仍落後 SOXX | **未檢驗** | 11-25 SOXX -0.50%，是下跌日；AVGO 相對 +0.43pp。「Google TPU 下修」列為 AVGO 自身因素的候選假設 ☐，日期未證 |
| (3) | HW 330 持續性（<320 惡化／回 340 過渡） | **兩分支都沒觸發** | HW 330 連 3 場 |
| (4) | LEAP 包裹單 `Jan-21-28 400C/400P` ΔOI | **未檢驗** | ladder gz 本輪無權限解；FP 11-26 也沒有後續列 ☐ |
| (5) | ER 前 IVR／SkewR 走向；RTH 重抓 mgrid 看 Δpp | **部分完成** | IVR 0.8639→0.8878、SkewR 0.068→0.084。mgrid 拿到但不是 RTH：整面 +5.8～+10.2pp、skew 平，含 ER 日曆效應 |
| (6) | ladder 11-24 結算：拆 call／put，看下跌日有沒有 put 新倉 | **未檢驗（只拿到總量）** | 全鏈 +66,841（+2.8%）。put 側拆分 ☐ |
| 預測帳本 | — | 無列 | AVGO 還沒寫入過帳本 |

**下一卡可證偽點**

1. **T3c／278**：下一個收盤是否跌破 11-25 盤中低點 278。IV 隱含 10 場內 58.4%，含 ER。不寫我方機率，只記實際結果。
2. **相對強弱**（沿用）：下一個板塊上漲日，AVGO 相對 SOXX 是否落後。連 2 個上漲日落後 ⇒ 查 MRVL 同業對殘差。MRVL 12-01 財報（±13.4%）是同業對的首個事件。
3. **11-25 結算的 ladder**：破 PW 那一場有沒有 put 新倉。要拆 call／put，只比兩日都在帶內的 strike。
4. **LVP 322**：第 3 日是否繼續下移。scan 條件 (1) 門檻是 <3 日，下移 3 日就失效。
5. **mgrid RTH 重抓**：用本卡兩行當 `--prev`。財報前 Dec-11 格再升，要先扣掉 DTE 機械效應再判 vol 貴賤。
6. **TPU 下修報導**：確認 SemiAnalysis／DCD 的原始發布日；12-09 財報看 AI 營收指引有沒有反映。
