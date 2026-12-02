> 🔒 分享版：已移除個人持倉／部位／保護與帳戶資訊（shareana rule3）。

# NVDA 策略卡（自動，FP 落地後 TREND2+TREND）

## S_1｜AUTO NVDA TREND2+TREND 21:46｜11/27 半日盤收 150.49（+0.80%），回到 PW 150 上方 +0.33%（只站回 1 場）；IVR 0.957→0.835、SkewR 0.176→0.484，保護從極貴回落但仍偏貴；FP 主體又是換腳：Mar'27 BuCS 175/225→165/215、Feb'27 120P→Apr'27 80P，和 11/25 同一型態，不是新押注；12/1 眾院閉門訪談和 12/3 參院公開作證是兩件事，前卡日期矛盾解開

> **資料 as-of**：2026-11-30 21:46 GMT+8，等於 08:46 ET，美股盤前。
> - **最後一個真收盤**：11/27（感恩節後半日盤）**$150.49**。三源一致：
>   - DT `SPX_data-table_2026-11-30.csv` 第 3175 行，Previous Close 150.49。meta 的 sg_quote_date 是 2026-11-27。
>   - FP `flowpatrol_2026_11_30.log`：`px=150.49`、`1dR=0.80%`、`5dR=3.08%`。
>   - scan 結構日收盤。
> - **DT Current Price 149.97**：fetched_at 2026-11-30 21:01 GMT+8，等於 08:01 ET，是盤前報價，**不當收盤用**。
> - **scan**：`30-11-2026_NVDA_scan_result.md` 21:05:00，頁首 `v4 td=2026-11-27 | synth td=2026-11-27 | dt asof=2026-11-27`，`src ✅`。
> - **FP**：`flowpatrol_2026_11_30.log` parsed 2026-11-30T17:17:52。publish 日 11/30，**session_date 11/27**（age=1td）。`data_quality: OK (prem_implausible×10)`，這 10 列全在 XSP，NVDA 沒被標。
> - **kit**：catalysts 和 moneyness 本輪**都有跑**，取數 2026-11-30 08:47 ET（盤前）。`forecast_ledger.py implied` 也有跑，用的是同一時段的盤前鏈。
>
> **前卡**：用 find 掃過 `ls_strategy/` 和年月子目錄，共 30 張 NVDA 卡。最新 AUTO 卡是 [[26-11-2026_NVDA_AUTO_strategy]] S_1（as-of 11/25 收盤），11/27～11/29 沒有新卡。最新人工卡是 [[23-11-2026_NVDA_strategy]] S_1。觸發表沿用前，先在 S_1_4 重驗體質。

### S_1_1｜TL;DR

1. **價格**：11/27 半日盤收 150.49，比 11/25 的 149.30 高 +0.80%（DT／FP）。回到 PW 150 上方，但**只站回 1 場**。scan 的進場條件 (4)「2 日站穩 V4 PW」也顯示「連續站穩 1 日」。和各參照位的距離（以 150.49 計）：

   | 參照位 | 價位 | 距離 | 來源 |
   |---|---|---|---|
   | PW | 150 | -0.33%（價在牆上方） | DT |
   | 週 VWAP | 150.83 | +0.23%（價在其下方） | scan 30-11 |
   | HW | 152 | +1.00% | DT |
   | KG | 160 | +6.32% | DT |
   | Bear 目標 | 170 | +12.96% | scan Layer 0 |
   | VAL | 174.03 | +15.64% | scan VP |
   | CW | 200 | +32.90% | DT |
   | 週 1σ 下緣 | 136.65 | -9.20% | scan /levels |
   | ATR 停損 | 124.7 | -17.14% | scan（ATR 8.6%×2，as-of 11/26） |

2. **結構（DT session 11/27）**
   - PW 150 從 11/13 起連續 **10 場**沒動，CW 200 也沒動。
   - HW 152 已連 **2 場**（11/25、11/27）。持續性仍不足，只當距離描述。
   - KG／KD 是 160／110，和前兩場相同。
3. **vol（DT）**：保護從「極貴」回落，但仍偏貴（描述性）。
   - IVR 0.957→**0.835**，1M IV 70.52%→**65.17%**（-5.35pt）。
   - SkewR 0.176→**0.484**，跳升很大。SkewR 高代表 call 相對貴，⇒ put 相對貴的程度明顯緩解。
   - VRP -58.5pt，仍是 RV 窗口假象。
   - mgrid（盤前對盤前）：Dec18 的 -15%～-5% 格下降 -11.8～-16.4pp，和 DT 同方向。
4. **FP（session 11/27）**：和 11/25 同型態，三組換腳（見 S_1_3_1）。
   - (b) Feb'27 120P stc 24,320，換成 Apr'27 80P bto 37,506，淨收約 11.9M。⇒ 保護**再一次往下移、往後延**。
   - (c) Mar'27 130P 換到 Jun'27 130P，同履約價展期，淨付約 9.5M。⇒ 保護**維持**。
   - symbol 級 `tot_oi_chg` 是 **-278,007**，flow_ratio 5.76，HFT 比重高。
5. **事件**：前卡的日期矛盾已解開，是**兩件不同的事**（WebSearch，來源多為 11 月中旬報導，之後有沒有改期未證實 ☐）。
   - **12/1**：Huang 接受眾院三委員會的**閉門**訪談（transcribed interview）。
   - **12/2**：Nvidia General Counsel Teter 接受同樣的閉門訪談。同一天也是 ER 後 T+10。
   - **12/3**：參院 Banking Committee **公開**作證。SG Weekly 11/29 第 61 行寫「testify publicly on Thursday (December 3)」。
   - **12/4**：NFP。**12/9**：FOMC。
   - X 腳在 11/25 觸發後，11/27 價格已回到牆上方。這只是狀態描述，不連到任何決策（紀律 (d)）。
   - A 腳要求 IVR<0.5，現在是 0.835，還不成立。
7. **預測帳本：不寫**。IV 基準有取：5 場內收破 136.65，IV 給 44.1%；收上 164.33，IV 給 27.3%（盤前鏈 ☐）。但我方說不出偏離 IV 的依據。

**縮寫**

| 縮寫 | 全名（說明） |
|---|---|
| DT | SG data_table（牆位 SSOT） |
| v4／synth | SG history_v4／synth_oi 落地檔 |
| FP | flowpatrol（SG 期權流向日報） |
| FN | Founder's Note（SG 每日 AM／PM 評論） |
| SG Weekly | SpotGamma 週報（內文俗稱 Sunday's Note） |
| PW／CW／HW／KG／KD | Put Wall／Call Wall／Hedge Wall／Key Gamma Strike／Key Delta Strike |
| LVP／HVP | synth 中 gamma 最正／最負的價位 |
| DR／GR／Act | Delta Ratio／Gamma Ratio／Activity Factor |
| IVR／SkewR／GarchR | IV Rank／Skew Rank（高＝call 貴，低＝put 貴）／Garch Rank |
| RV／VRP | 實現波動／IV - RV |
| IM | Options Implied Move（SG 欄位，是日 σ，不是財報 IM） |
| ADX／ATR | Average Directional Index（趨勢強度）／Average True Range（平均真實波幅） |
| bto／btc／sto／stc | 買進開倉／買回平倉／賣出開倉／賣出平倉 |
| BuCS | Bull Call Spread（買低賣高的 call 價差） |
| ΔOI | 未平倉量跨日變化 |
| ER／T+10 | 財報／財報後第 10 個交易日 |
| 10-Q／NT 10-Q | SEC 季報／季報延遲申報通知 |
| ISM／NFP／FOMC／OPEX | 製造業採購經理人指數／非農就業／聯準會利率決議／月選擇權到期日 |
| W／R／A／X | 觸發表腳名：等待／重估／再進場／破位 |
| kit／mgrid | `bin/strategy_card_kit.py`／kit 輸出的同 moneyness IV 格線 |
| HFT | High-Frequency Trading（高頻交易） |

### S_1_2｜TREND2：跨日框架

**DT 結構表**。as-of 用 Previous Close 還原場次。11/13～11/25 是本次從 DT 各檔 NVDA 列重讀；11/27 這一列讀自 DT 30-11 第 3175 行。

| session | 收盤 | KG | KD | HW | CW | PW | 1M IV | 1M RV | VRP | IVR | GarchR | SkewR | P/C OI | IM |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 11/20 | 125.79 | 135 | 80 | 165 | 200 | 150 | 72.41% | 65.99% | +6.4 | 1.000 | 1.000 | 0.008 | 0.805 | 5.75 |
| 11/23 | 165.19 | 170 | 170 | 162 | 200 | 150 | 61.25% | 125.47% | -64.2 | 0.746 | 1.000 | 0.164 | 0.876 | 6.39 |
| 11/24 | 155.38 | 160 | 110 | 156 | 200 | 150 | 66.23% | 123.40% | -57.2 | 0.859 | 0.875 | 0.144 | 0.862 | 6.50 |
| 11/25 | 149.30 | 160 | 110 | 152 | 200 | 150 | 70.52% | 120.70% | -50.2 | 0.957 | 0.751 | 0.176 | 0.852 | 6.65 |
| **11/27** | **150.49** | 160 | 110 | **152** | 200 | 150 | **65.17%** | **123.65%** | **-58.5** | **0.835** | **0.631** | **0.484** | 0.850 | 6.19 |

11/27 的其他欄位（DT 30-11 第 3175 行）：
- 股票量 90.0M，半日盤（11/25 是 164.6M）。
- Call／Put Volume 1,248,782／687,185。
- GR 1.0349，DR -0.7482。
- Top Gamma Exp：同一個 11/27 場次，DT 29-11 印 **2026-12-18**，DT 30-11 印 **2026-12-19**。兩份檔對同一場次差一天，正好印證「該欄帶本機時區偏移」，實際是 **12/18 OPEX**。Top Delta Exp 同理，是 2029-01-19。

- **(1) 牆位持續性**
  - PW 150 從 11/13 到 11/27 共 **10 場**都是 150，有效。CW 200 也長期不動。
  - HW 的序列是 165 → 162 → 156 → 152 → **152**。剛開始停住，2 場還不夠稱為持續，只當距離描述（[[project_gamma_sign_flip_sr_falsified]]）。
  - KG 160、KD 110 連 3 場相同。
- **(2) vol 狀態**
  - 反彈 +0.80% 這天 IVR 從 0.957 回到 0.835，1M IV 降 5.35pt。11/25 那種「跌兩天、IV 連升」的型態沒有延續。
  - SkewR 0.176→**0.484**，是單場大跳，而且發生在半日盤。依 [[feedback_skew_rank_direction_high_means_call_expensive]]，這代表 put 相對溢價收斂。但**只有 1 場**，要看 12/1～12/3 事件窗有沒有維持。
  - scan 的 IV 結構：NE 25Δ／95Δ IV 62.4%／70.8%（Skew +8.4pt）；年化口徑 64.3%／82.4%。IV Slope (NE 45) 是 **+0.20**，前卡是 -1.10。⇒ 近月倒掛已解除。
  - RV：synth 20 日 126.8%、10 日 171.5%；DT 1M RV 123.65%。窗口裡仍含 11/20、11/23 兩次跳空，⇒ **VRP 在 12 月中下旬前會機械性保持負值**。
- **(3) 價格結構（scan 30-11）**
  - ADX 47.86→**47.25**，scan 仍判空方主導。
  - 週 VWAP **150.83**，現價在它下方 -0.23%。
  - VP：POC 211.18、VAH 243.37、VAL 174.03。
  - BB %b 0.28、bandwidth 近 126 日 96 分位。BB 族已證偽，只當描述。
- **(4) synth 布局（scan /positioning，只作描述）**
  - Delta 名目 -16,476M$，Gamma 名目 -96M$，Act 0.605。
  - LVP／HVP 是 105／175。scan 有 LVP 對 PW 分歧 30.0% 的重度警示，⇒ **不判遷移**。
- **(5) IM 區間**（scan /levels，以 150.49 為中心；IM 是日 σ 換算，只作描述）

  | 尺度 | ±幅度 | 區間 |
  |---|---|---|
  | 日 1σ | ±6.19 | 144.30～156.68 |
  | 週 1σ | ±13.84 | 136.65～164.33 |
  | 月 1σ | ±28.36 | 122.13～178.85 |
  | 週 2σ 警戒 | — | 122.81／178.17 |

  - (a) Layer 0「超跌區，分批佈局」：估值基準陳舊 **19 天**、早於 ER；scan 自己也寫了「現價已跌破 Bear $170，model breach」。FW_PE 10.4x（NTM EPS $14.46）在 T+10（12/02）前一樣不可信（[[feedback_er_consensus_feed_lag_window]]）。
  - (b) /bias「crashing up，🟢 加速段、高信心」：
    - IVR 趨勢用的是窗均（0.820→0.883）。但 DT 單場 11/25→11/27 的 IVR 是**下降** 0.122，「IV 正被 call 推高」和最新一場的事實相反。
    - 這個分流判讀沒有經過前瞻驗證。
  - (c) /vol「+1/5 Vol 偏便宜，傾向買 premium」：RV 是窗口假象，見 (2)。IVR 0.835、Pctile 98% 才是同口徑的證據。
  - (d) /positioning「止損參考 $147.8（PW -1.5%，跌破則出場）」：這是把牆位當 S/R 的已證偽族群，**不採用**。破 PW 是波動閘（[[feedback_risk_pivot_is_vol_gate_not_direction]]）。
  - (e) /gex「需突破 HW $152 翻正」：距離 1.00% 落在誤差帶內，scan 自己也判不可判。

### S_1_3｜TREND：即時層和事件層

**S_1_3_1｜FP（session 11/27，`flowpatrol_2026_11_30.log` 第 80～84、118～121、171～176、186～189、235～253、298 行）**

依 FP 的 spread 編號把同組的腳放在一起讀，方向看 `dir=`（[[feedback_fp_spread_label_leg_check]]）。

| spread | 腳 | bto／btc／sto／stc | prem | d$／v$ | dir | oi=（本份） | 讀法 |
|---|---|---|---|---|---|---|---|
| 3972 | Mar'27 175C | 0／11／0／**41,620** | -111.49M（stc 收入） | d$ -325.71M | SELL | 17,123⚠pkg | 平掉舊 BuCS 的買腳 |
| 3972 | Mar'27 225C | 182／**41,981**／0／0 | 65.45M（btc 支出） | d$ +223.11M | BUY | 19,656⚠pkg | 平掉舊 BuCS 的賣腳 ⇒ **BuCS 175/225 平倉** |
| 3941 | Mar'27 165C | **42,175**／0／16／0 | +126.12M | d$ +355.45M | BUY | 56,694⚠pkg | 新 BuCS 的買腳 |
| 3941 | Mar'27 215C | 51／0／**42,112**／0 | -73.05M | d$ -241.16M | SELL | 56,119⚠pkg | 新 BuCS 的賣腳 ⇒ **BuCS 165/215 開倉** |
| 4234 | Feb'27 120P | 0／0／84／**24,320** | -33.75M（stc 收入） | v$ -543,535 | SELL | 183,330 | 賣掉較高的 put |
| 4234 | Apr'27 80P | **37,506**／0／6／0 | +21.82M | v$ +586,094 | BUY | 115,547 | 買進更低更遠的 put ⇒ **保護下移並延後，淨收約 11.9M** |
| 3938 | Mar'27 130P | 0／0／73／**10,008** | -22.17M | — | SELL(prem) | — | 平掉近月 put |
| 3938 | Jun'27 130P | **10,004**／0／32／0 | +31.71M | — | BUY(prem) | — | 同履約價展期 ⇒ **保護維持，淨付約 9.5M** |
| — | symbol 級 | tot_vol 3,809,783 | — | — | — | tot_oi_chg **-278,007** | flow_ratio 5.76，HFT 比重高 |

- **(1) Mar'27 call 換腳**
  - 舊價差 175/225 平倉，收回 46.04M（111.49 減 65.45）。新價差 165/215 開倉，付出 53.07M（126.12 減 73.05）。⇒ **淨付約 7.0M**。
  - delta 名目：開倉腳 +114.3M，平倉腳 -102.6M，⇒ 淨 **+11.7M**，接近中性。
  - 依 [[project_fp_p9_extreme_greek_forward_return]]，大額 BuCS 本身沒有前瞻力。
- **(2) put 端：連兩場「下移＋延後」**
  - 開平倉核對：Feb'27 120P 的 FP `oi=` 從 205,259（FP 11/25 檔，session 11/24）降到 183,330，Δ -21,929，和 stc 24,320 的量級一致。⇒ **確認是平倉**。
  - Apr'27 80P 的 `oi=` 從 150,285（session 11/23）變成 115,547。這段期間有 bto 37,506，OI 卻是下降，中間場次沒有資料，⇒ **開平倉軸不可判** ☐。
  - Mar'27 130P→Jun'27 130P 是同履約價展期，保護沒有撤掉。
  - 依 [[feedback_put_closing_not_bullish_split_btc_stc]]，put 下移不等於看多，**不給方向**。合計讀法：**近價外的機構保護在減量，深價外保護延長**。
- **(3) C/P 軸**：NVDA 11/27 在 top_delta／largest_premium 上的主要是 call 腳，但全是包裹單換腳的成員。只作情境標註，不作方向依據。
- **(4) 前卡遺留**：Jan'27 170C 的 `oi=` 165,924 是否錯值，本份 FP 沒有這一列，仍**未檢驗** ☐。strike_ladder 本輪沒讀 ☐。

**S_1_3_2｜外部事件核實（WebSearch 2026-11-30；來源多為 11 月中旬，有沒有改期未證實 ☐）**

- **眾院**：House Foreign Affairs Committee 聲明，Huang 在 **12/1** 接受 Foreign Affairs、Intelligence、China select 三個委員會的**閉門** transcribed interview；General Counsel Teter 在 **12/2** 接受同樣的訪談。
- **參院**：Senate Banking Committee 主席 Tim Scott 要求 Huang 在 **12/3** 作證，Huang 的發言人表示「has proactively agreed to appear voluntarily」。Lutnick 排在 12/10。
- ⇒ 前卡的「12/01 閉門訪談」和 FN／SG Weekly 的「12/3 testimony」**都對，是兩件事**。12/3 是公開場合，SG 點名它是 NVDA 和大盤的風險事件（FN 11/27 PM 第 50 行；SG Weekly 11/29 第 61 行）。
- **10-Q**：本輪沒有重查 EDGAR ☐，前卡的狀態不變（最新一份 10-Q 是 2026-08-26）。

**S_1_3_3｜事件層（往前看，紀律 (a)）**

kit catalysts 取數 2026-11-30 08:47 ET（盤前），原樣貼上：

| 日期（ET） | 標的 | 事件 | 反應場次 | 到期／履約價 | 隱含波幅（0.85×straddle） |
|---|---|---|---|---|---|
| 2026-12-01 | MRVL | 財報 AMC | 2026-12-02 | 2026-12-04 K=141 | ±11.6%（straddle 19.15） |
| 2026-12-09 | AVGO | 財報 AMC | 2026-12-10 | 2026-12-11 K=312.5 | ±10.2%（straddle 37.30） |
| 2026-12-17 | MU | 財報 AMC | 2026-12-18 | 2026-12-18 K=645 | ±15.2%（straddle 115.40） |
| 2027-01-14 | TSM | 財報（窗口外） | — | — | — |
| 2027-02-02 | AMD | 財報（窗口外） | — | — | — |
| — | NVDA | 財報（下次未公告） | — | — | — |

kit 不抓的事件，本輪手動補上（宏觀日期取自 FN／SG Weekly，沒有用 TV 經濟日曆）：

| 日期（ET） | 事件 | 出處 |
|---|---|---|
| 12/01 | ISM Manufacturing；Huang 眾院閉門訪談 | FN 11/27 PM 第 50 行；WebSearch |
| 12/02 | Teter 閉門訪談；NVDA ER 後 T+10（共識可讀） | WebSearch；前卡 |
| 12/03 | **Huang 參院 Banking 公開作證** | SG Weekly 第 61 行；WebSearch |
| 12/04 | NFP | SG Weekly 第 61 行 |
| 12/09 | FOMC | SG Weekly 第 61 行 |
| 12/18 | NVDA OPEX（DT Top Gamma Exp 指向此日） | DT |

- IV 基準（`forecast_ledger.py implied`，盤前鏈 ☐）：12/04 到期 K=137 的 IV 是 **115.9%**，K=165 是 **80.1%**。⇒ 一週內的事件溢價主要壓在下檔。依 [[reference_yfinance_option_volume_stale_for_untraded_rows]]，盤前 IV 可能失真，美東盤中要重取。
- IVR 0.835 **不是**財報後的季節性下修，而是事件衝擊後的高檔回落，加上 12/1～12/4 事件窗的溢價。

### S_1_5｜前卡回檢（紀律 (c)）

**[[26-11-2026_NVDA_AUTO_strategy]] S_1（as-of 11/25 收盤）**

| 前卡宣稱／待辦 | 分類 | 證據（as-of 11/27 收盤） |
|---|---|---|
| W：不建倉、不追進、不接刀 | 規則；**未檢驗** | 149.30→150.49。單一場次，不構成 edge 證據 |
| X：「收破 150 不追空，只記 vol」 | 「不追空」**未檢驗** | 隔一場回到 150.49（+0.80%）。單場、半日盤，不能據此說成立 |
| 「PW 150 有效（9 場不動）」 | **成立**（只指牆位本身） | 10 場都是 150 |
| 「HW 152 只當距離描述」 | **成立**（作為處置） | HW 停在 152 第 2 場，仍未達持續性門檻 |
| 「VRP 在 12 月中下旬前會機械性保持負值」 | **成立**（到目前為止） | DT VRP -58.5 |
| 「保護不便宜」（描述性） | **成立**，但程度緩解 | IVR 0.835、Pctile 98%；SkewR 0.484 |
| 「FP 輕微減保護」（Jun 140P→100P） | **成立**（描述性，延伸） | 11/27 再次出現 Feb 120P→Apr 80P 下移；同時有 Mar→Jun 130P 同履約價展期 |
| 「Jan'27 170C oi= 165,924 不可信」 | **未檢驗** | 本份 FP 沒有這一列；ladder 沒讀 ☐ |
| 待驗 (1)：11/27 收盤對 PW、週 VWAP 的位置 | **完成** | 150.49：在 PW 上方 +0.33%，在週 VWAP 150.83 下方 -0.23%；PW 沒有下移；沒有收破 134.49 |
| 待驗 (2)：10-Q／NT 10-Q | **未做** ☐ | 本輪沒有查 EDGAR |
| 待驗 (3)：12/01 vs 12/3 日期 | **完成** | 兩件事：12/1 眾院閉門訪談、12/3 參院 Banking 公開作證 |
| 待驗 (4)：解 ladder 的 gz | **未做** ☐ | — |
| 待驗 (5)：跑 kit 的 mgrid、catalysts、implied | **完成**（盤前） | 美東盤中仍要重跑 mgrid 和 implied |
| 待驗 (6)：R 腳 | **未到期** | T+10 是 12/02 |
| 預測帳本 | 無列 | — |

**[[23-11-2026_NVDA_strategy]] S_1（人工，11/23 盤中）**

| 前卡宣稱 | 分類 | 證據 |
|---|---|---|
| 「173.73～188.89 是本週上方壓力帶」 | **未檢驗** | 11/24 之後最高收盤 155.38，沒有測到這個帶 |
| 「NVDA 保護不便宜」 | **成立**（描述性） | DT IVR 0.835 |

**待驗（下一張卡）**
- (1) 12/1 閉門訪談、12/3 公開作證之後：收盤對 PW 150、HW 152 的位置，PW 有沒有下移（看 DT 多場次），SkewR 0.484 有沒有維持。如果收破 136.65 或 PW 下移，回報後重評。
- (3) 解 ladder（`NVDA_ladder_2026-11-24` 之後幾份）：核對 Mar'27 165C／175C／215C／225C、Apr'27 80P、Feb'27 120P、Jan'27 170C 的 ΔOI。
- (4) 美東盤中重跑 mgrid（`--prev` 用本卡兩行）和 `forecast_ledger.py implied`，確認 12/04 K=137 的 IV 115.9% 是不是盤前失真。

Sources:
- [Axios — Jensen Huang agrees to face Congress over Nvidia scandal](https://axios.com/2026/11/17/nvidia-jensen-huang-congress-testify-dates)
- [Bloomberg Government — House Chairman Says Huang Agrees to Testify But No Date Set Yet](https://news.bgov.com/bloomberg-government-news/house-chairman-says-huang-agrees-to-testify-but-no-date-set-yet)
- [FourWeekMBA — Huang Faces 3 House Panels Dec. 1](https://fourweekmba.com/ai-huang-faces-3-house-panels-dec-1-20-days-after-nvidia-exit/)
- [Sovereign Magazine — Jensen Huang testify Congress, Lutnick](https://www.sovereignmagazine.com/article/jensen-huang-testify-congress-lutnick)
- [WJLA — Former Nvidia CEO Jensen Huang to testify to Congress](https://wjla.com/news/nation-world/gallery/former-nvidia-ceo-jensen-huang-to-testify-to-congress-over-suspected-chinese-spy-ties-alice-huang-megaspeed-house-foreign-affairs-committee-extramarital-affairs-national-secuity-concerns-chipmaker-artificial-intelligence?photo=1)
