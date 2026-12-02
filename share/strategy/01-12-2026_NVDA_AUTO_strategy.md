> 🔒 分享版：已移除個人持倉／部位／保護與帳戶資訊（shareana rule3）。

# NVDA 策略卡（自動，FP 落地後 TREND2+TREND）

## S_1｜AUTO NVDA TREND2+TREND 21:47｜11/30 收 152.55（+1.37%），連 2 場站上 PW 150，也略高於 HW 152（+0.36%，在誤差帶內）；IVR 0.835→0.688、1M IV -6.45pt，但 SkewR 0.484→0.384 回落；FP 只有 symbol 級 OI 連兩場下降（-338,531），沒有新的大單；Huang 12/1 閉門、12/3 公開作證確認照常

> **資料 as-of**：2026-12-01 21:47 GMT+8（等於 08:47 ET），美股**盤前**。
> - **最後一個真收盤**：11/30 **$152.55**。來源是 DT `SPX_data-table_2026-12-01.csv` 第 3197 行的 Previous Close；meta 為 `sg_quote_date=2026-11-30`、`api_trade_date=2026-11-30`、fetched_at 2026-12-01 21:01 GMT+8。
> - **DT 的 Current Price 欄空白**：meta 把 `degraded_cols` 標成 Current Price／52W High／52W Low，本卡不引用這三欄。
> - **前一場**：11/27 收 $150.49。來源是 DT `SPX_data-table_2026-11-30.csv` 第 3175 行，本次重讀核對過。
> - **scan**：12/01 沒有 scan_result。最新一份是 `30-11-2026_NVDA_scan_result.md`（21:05:00，`v4/synth/dt td=2026-11-27`），**落後 1 場**。本卡引用的 scan 數字（ADX、VWAP、VP、ATR）都屬 11/27 場次。
> - **FP**：`flowpatrol_2026_12_01.log` parsed 2026-12-01T21:01:27。publish 日 12/01，**session_date 11/30**（age=1td）。`data_quality: OK (prem_implausible×12)`，被標的是 XSP×10、SOXX×2，NVDA 沒被標。
> - **kit／ledger**：catalysts、moneyness、`forecast_ledger.py implied` 都是 2026-12-01 08:48 ET 盤前取數 ☐。
>
> **前卡**：find 掃過 `ls_strategy/` 和各年月子目錄，共 30 張 NVDA 卡。最新 AUTO 卡是 [[30-11-2026_NVDA_AUTO_strategy]] S_1（as-of 11/27 收盤），最新人工卡是 [[23-11-2026_NVDA_strategy]]。觸發表沿用前，已在 S_1_4_1 重驗體質。

### S_1_1｜TL;DR

1. **價格**：11/30 收 152.55，比 11/27 高 +1.37%（DT）。這是連續第 2 場收在 PW 150 上方，scan 進場條件 (4)「2 日站穩 V4 PW」在價格面上滿足了，但 scan 本身還停在 11/27 場次，沒有重判。和各參照位的距離（以 152.55 計）：

   | 參照位 | 價位 | 距離 | 來源 |
   |---|---|---|---|
   | HW | 152 | -0.36%（價略高於牆） | DT 12-01 |
   | PW | 150 | -1.67% | DT 12-01 |
   | 週 VWAP | 150.83 | -1.13%（價在其上） | scan 30-11（11/27 場次） |
   | KG | 160 | +4.88% | DT 12-01 |
   | Bear 目標 | 170 | +11.44% | scan Layer 0（估值陳舊） |
   | VAL | 174.03 | +14.08% | scan VP |
   | CW | 200 | +31.10% | DT 12-01 |
   | 週 1σ 下緣／上緣 | 139.91／165.19 | -8.29%／+8.29% | IM 5.654×√5，見 S_1_2 (5) |
   | ATR 停損 | 124.7 | -18.26% | scan（as-of 11/26） |

2. **結構（DT session 11/30）**
   - PW 150 已連 **11 場**不變（11/13 起），CW 200 不變。
   - HW 152 連 **3 場**（11/25、11/27、11/30）。剛停止下移，仍只當距離描述。
   - KG／KD 是 160／110，連 4 場相同。
3. **vol（DT）**
   - IVR 0.835→**0.688**，1M IV 65.17%→**58.72%**（-6.45pt），GarchR 0.631→0.525。保護在變便宜，但 IVR 仍偏高。
   - SkewR 0.484→**0.384**，前卡「put 溢價收斂」只維持了 1 場就部分回吐。NE Skew 從 +0.0696 翻成 **-0.0772**（只描述，口徑見 S_1_2 (2)）。
   - VRP 是 58.72-130.39＝**-71.7pt**，仍是 RV 窗口假象。
   - kit mgrid 這次是盤前取數，而且形狀異常（ATM 49.4% 低於 DT 1M IV 58.72%，+5% 格反而 78.3%），⇒ **不採用逐格 Δpp**。
4. **FP（session 11/30）**：NVDA 只出現在 heavy_daytrade 一列：tot_vol 4,443,228，**tot_oi_chg -338,531**，flow_ratio 8.46。p1/p2 大單、spread 段都沒有 NVDA。和 11/27 的 -278,007 合起來，symbol 級 OI 已連兩場淨減，屬高頻換手。這是 symbol 級聚合，**不拆方向**。
5. **事件**：WebSearch 確認日程照舊。
   - 12/1 09:00 ET：Huang 眾院閉門 transcribed interview（Foreign Affairs＋China select；CBS 報導 Intelligence 委員會臨時從日程拿掉）。
   - 12/2：General Counsel Teter 接受閉門訪談，也是 ER 後 T+10。
   - 12/3 10:00 ET：參院 Banking **公開**聽證。
   - 12/4：NFP。
   - kit 顯示下次 ER 是 **2027-02-24**，前卡寫「未公告」，此日期未經公司公告核實 ☐。
   - 站上 PW／HW 只是狀態描述，不連到任何決策（紀律 (d)）。
   - A 腳需要 IVR<0.5，現在 0.688，不成立。
   - R 腳要等 12/02 T+10 和兩場聽證的結果。
7. **預測帳本：不寫**。IV 基準（盤前鏈 ☐）：12/1～12/7 五場內收破 140，IV 給 27.3%；收上 165，IV 給 34.3%。我方說不出偏離 IV 的依據。

**縮寫**

| 縮寫 | 全名（說明） |
|---|---|
| DT | SG data_table（牆位 SSOT） |
| v4／synth | SG history_v4／synth_oi 落地檔 |
| FP | flowpatrol（SG 期權流向日報） |
| FN | Founder's Note（SG 每日 AM／PM 評論） |
| SG Weekly | SpotGamma 週報 |
| PW／CW／HW／KG／KD | Put Wall／Call Wall／Hedge Wall／Key Gamma Strike／Key Delta Strike |
| DR／GR | Delta Ratio／Gamma Ratio |
| IVR／SkewR／GarchR | IV Rank／Skew Rank（高＝call 貴，低＝put 貴）／Garch Rank |
| NE Skew | Next Expiration Skew（最近到期的偏斜） |
| RV／VRP | 實現波動／IV - RV |
| IM | Options Implied Move（SG 欄位，日 σ，不是財報 IM） |
| DPI | Dark Pool Index（暗池指標，只當資訊欄） |
| ADX／ATR | Average Directional Index／Average True Range |
| BuCS／BePS | Bull Call Spread／Bear Put Spread |
| ΔOI | 未平倉量跨日變化 |
| ER／T+10 | 財報／財報後第 10 個交易日 |
| NFP／FOMC／OPEX | 非農就業／聯準會利率決議／月選擇權到期日 |
| W／R／A／X | 觸發表腳名：等待／重估／再進場／破位 |
| kit／mgrid | `bin/strategy_card_kit.py`／kit 輸出的同 moneyness IV 格線 |
| HFT | High-Frequency Trading（高頻交易） |

### S_1_2｜TREND2：跨日框架

**DT 結構表**。as-of 用 Previous Close 還原場次。11/20～11/25 沿用前卡 S_1_2 的表；11/27 讀自 DT 30-11 第 3175 行（本次重讀）；11/30 讀自 DT 12-01 第 3197 行。

| session | 收盤 | KG | KD | HW | CW | PW | 1M IV | 1M RV | VRP | IVR | GarchR | SkewR | P/C OI | IM |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 11/23 | 165.19 | 170 | 170 | 162 | 200 | 150 | 61.25% | 125.47% | -64.2 | 0.746 | 1.000 | 0.164 | 0.876 | 6.39 |
| 11/24 | 155.38 | 160 | 110 | 156 | 200 | 150 | 66.23% | 123.40% | -57.2 | 0.859 | 0.875 | 0.144 | 0.862 | 6.50 |
| 11/25 | 149.30 | 160 | 110 | 152 | 200 | 150 | 70.52% | 120.70% | -50.2 | 0.957 | 0.751 | 0.176 | 0.852 | 6.65 |
| 11/27 | 150.49 | 160 | 110 | 152 | 200 | 150 | 65.17% | 123.65% | -58.5 | 0.835 | 0.631 | 0.484 | 0.850 | 6.19 |
| **11/30** | **152.55** | 160 | 110 | **152** | 200 | 150 | **58.72%** | **130.39%** | **-71.7** | **0.688** | **0.525** | **0.384** | 0.851 | **5.65** |

11/30 的其他欄位（DT 12-01 第 3197 行）：
- 股票量 105.2M（11/27 是半日盤 90.0M）。
- Call／Put Volume 1,451,593／879,508。
- GR 1.05，DR -0.7573（11/27 是 1.0349／-0.7482）。
- NE Skew -0.0772（11/27 是 +0.0696），Skew -0.0703（11/27 是 -0.0559）。
- DPI 39.06（11/27 是 31.61），只當資訊欄。
- Top Gamma Exp 2026-12-18，Top Delta Exp 2029-01-19。這一版 DT 印的是 12-18，前一版印 12-19；依 [[feedback_top_gamma_delta_exp_caliber_split]]，該欄帶時區偏移，實際都是 **12/18 OPEX**。

- **(1) 牆位持續性**
  - PW 150 連 11 場，有效。CW 200 長期不動。
  - HW 的序列是 165→162→156→152→152→**152**，停在 152 共 3 場。剛開始穩定，持續性仍偏短，只當距離描述（[[project_gamma_sign_flip_sr_falsified]]）。
  - 現價高於 HW +0.36%。scan 給的水位誤差帶是 ±1.2%，⇒ 「站上 HW」**不可判**。
- **(2) vol 狀態**
  - 1M IV 已連 2 場下降：70.52→65.17→58.72，累計 -11.8pt。IVR 0.957→0.835→0.688。
  - FN 11/30 PM 第 48 行（只當背景）提到：本週到期 IV 升 1–2 點，更遠的到期降約 1 點，市場在為作證和 NFP 定價近週事件。和 DT 1M IV 下降不矛盾，事件溢價集中在近週。
  - SkewR 0.384：比 11/27 低，但仍高於 11/20～11/25 的 0.008～0.176。⇒ put 相對溢價比事件衝擊期低，只是單場跳升的 0.484 沒能維持。
  - NE Skew 翻負的同時 SkewR 下降，兩欄同向，都只作描述，不推方向。
  - RV 130.39% 還在升，窗口仍含 11/20、11/23 的跳空。⇒ VRP 在 12 月中下旬前會機械性保持負值（前卡宣稱，見 S_1_5）。
- **(3) 價格結構（scan 30-11，11/27 場次，落後 1 場）**
  - ADX 47.25，scan 判空方主導。
  - 週 VWAP 150.83，現在價在它上方。
  - VP：POC 211.18、VAH 243.37、VAL 174.03。
- **(5) IM 區間**（以 152.55 為中心，IM 5.654 是日 σ 換算，只作描述）

  | 尺度 | ±幅度 | 區間 |
  |---|---|---|
  | 日 1σ | ±5.65 | 146.90～158.20 |
  | 週 1σ（×√5） | ±12.64 | 139.91～165.19 |
  | 月 1σ（×√21） | ±25.91 | 126.64～178.46 |


### S_1_3｜TREND：即時層和事件層

**S_1_3_1｜FP（session 11/30，`flowpatrol_2026_12_01.log` 第 284 行）**

| 段 | 內容 | 讀法 |
|---|---|---|
| heavy_daytrade | tot_vol 4,443,228；abs_synth_oi_chg 525,173；**tot_oi_chg -338,531**；flow_ratio 8.46 | 當日換手高，淨 OI 下降 |
| p1/p2 大單、spread、top greek | **NVDA 無列** | 11/25、11/27 那種 Mar'27 BuCS 換腳、put 下移展期，這一場**沒有延續** |

- 前卡遺留的開平倉核對都還沒做 ☐，包括 Jan'27 170C 的 oi= 165,924 是否錯值、Apr'27 80P、Mar'27 165C／215C 的 ΔOI。strike_ladder 本輪沒讀。
- 缺 FP 大單的意義：本場沒有可讀的 C/P 軸訊號（[[project_fp_p9_extreme_greek_forward_return]]）。

**S_1_3_2｜外部事件核實（WebSearch 2026-12-01）**

- **12/1（今日）09:00 ET**：Huang 宣誓後接受眾院閉門 transcribed interview。CBS 和 FourWeekMBA 都寫兩個委員會（Foreign Affairs、China select），CBS 報導 Intelligence 委員會在週一公布的新日程中被拿掉。前卡寫的是三個委員會，以最新報導修正 ☐。
- **12/2**：General Counsel Teter 接受同兩個委員會的訪談。
- **12/3 10:00 ET**：參院 Banking **公開**聽證。Scott 主席說主軸是出口管制監督。
- 10-Q／NT 10-Q：本輪沒查 EDGAR ☐。

**S_1_3_3｜事件層（往前看，紀律 (a)）**

kit catalysts 取數 2026-12-01 08:48 ET（盤前），原樣貼上：

| 日期（ET） | 標的 | 事件 | 反應場次 | 到期／履約價 | 隱含波幅（0.85×straddle） |
|---|---|---|---|---|---|
| 2026-12-01 | MRVL | 財報 AMC | 2026-12-02 | 2026-12-04 K=145 | ±9.3%（straddle 15.80） |
| 2026-12-09 | AVGO | 財報 AMC | 2026-12-10 | 2026-12-11 K=325 | ±9.2%（straddle 35.20） |
| 2026-12-17 | MU | 財報 AMC | 2026-12-18 | 2026-12-18 K=690 | ±13.0%（straddle 105.72） |
| 2027-01-14 | TSM | 財報（窗口外） | — | — | — |
| 2027-02-02 | AMD | 財報（窗口外） | — | — | — |
| 2027-02-24 | NVDA | 財報（窗口外） | — | — | — |

kit 不抓的事件：

| 日期（ET） | 事件 | 出處 |
|---|---|---|
| 12/01 | Huang 眾院閉門訪談 | WebSearch（CBS、Al Jazeera） |
| 12/02 | Teter 閉門訪談；NVDA ER 後 T+10 | WebSearch；前卡 |
| 12/03 | **Huang 參院 Banking 公開聽證** | WebSearch；前卡引 SG Weekly 11/29 第 61 行 |
| 12/04 | NFP | FN 11/30 PM 第 48 行 |
| 12/09 | FOMC | 沿用前卡（SG Weekly 第 61 行），本輪未重讀 |
| 12/18 | NVDA OPEX（DT Top Gamma Exp） | DT 12-01 |

- IV 基準（`forecast_ledger.py implied`，08:48 ET 盤前鏈 ☐），窗口 12/01～12/07 共 5 場：

  | 事件 | IV 隱含 | 取用合約 |
  |---|---|---|
  | 收破 150（PW） | 68.5% | 12/07 K=150，IV 63.2% |
  | 收破 140（約週 1σ 下緣） | 27.3% | 12/07 K=140，IV 69.0% |
  | 收上 165（約週 1σ 上緣） | 34.3% | 12/07 K=165，IV 89.2% |

- 收上 165 的 IV 高於收破 140 的 IV，和 mgrid +5% 格偏高一致。依 [[reference_yfinance_option_volume_stale_for_untraded_rows]]，盤前 IV 可能失真，⇒ 這三個數只當參考，美東盤中要重取。
- IVR 0.688 **不是**財報後的季節性下修（ER 已過 T+9）。它是事件衝擊後的高檔回落，而且近週事件溢價仍在（FN 11/30 PM 第 48 行）。

### S_1_5｜前卡回檢（紀律 (c)）

**[[30-11-2026_NVDA_AUTO_strategy]] S_1（as-of 11/27 收盤）**

| 前卡宣稱／待辦 | 分類 | 證據（as-of 11/30 收盤） |
|---|---|---|
| W：不建倉、不追進、不接刀 | 規則；**未檢驗** | 150.49→152.55（+1.37%），單一場次，不構成 edge 證據 |
| X：「收破 150 不追空」 | **未檢驗** | 價在牆上第 2 場；X 觸發後的累計走勢是 149.30→152.55，只有 2 場，樣本不足 |
| 「PW 150 有效」 | **成立**（只指牆位本身） | 11 場都是 150 |
| 「HW 152 只當距離描述」 | **成立**（作為處置） | 第 3 場停在 152；價格離它 +0.36%，在誤差帶內 |
| 「VRP 在 12 月中下旬前機械性保持負值」 | **成立**（到目前為止） | DT VRP -71.7 |
| 「保護從極貴回落但仍偏貴」（描述性） | **成立**，回落延續 | IVR 0.835→0.688，1M IV -6.45pt |
| 「SkewR 0.484 只有 1 場，看事件窗是否維持」 | **證偽**（沒有維持） | 11/30 回到 0.384 |
| 「FP 主體是換腳，不是新押注」 | **未檢驗** | 11/30 沒有 NVDA 大單列，無法追蹤後續 |
| 「12/1 閉門、12/3 公開，是兩件事」 | **成立** | WebSearch（CBS、Al Jazeera、Fox）；細節修正：眾院改為 2 個委員會 |
| 「12/04 K=137 的 IV 115.9% 可能是盤前失真」 | **未檢驗** | 本輪仍是盤前取數；12/07 K=140 是 69.0%，合約不同，不可直接比 |
| 待驗 (1)：作證後的位置 | **未到期** | 作證在 12/1、12/3 |
| 待驗 (2)：10-Q／NT 10-Q | **未做** ☐ | — |
| 待驗 (3)：解 ladder 核對 ΔOI | **未做** ☐ | — |
| 待驗 (4)：美東盤中重跑 mgrid／implied | **未做** ☐ | 本輪仍是盤前，不符合要求 |
| 待驗 (5)：R 腳 | **未到期** | T+10 是 12/02 |
| 預測帳本 | 無列 | — |

**[[23-11-2026_NVDA_strategy]] S_1（人工，11/23 盤中）**

| 前卡宣稱 | 分類 | 證據 |
|---|---|---|
| 「173.73～188.89 是本週上方壓力帶」 | **未檢驗** | 11/24 之後最高收盤 155.38，沒有測到這個帶 |
| 「NVDA 保護不便宜」 | **成立**（描述性），程度在緩解 | DT IVR 0.688 |

**待驗（下一張卡）**
- (1) 12/1 閉門訪談、12/3 公開聽證之後：收盤對 PW 150、HW 152 的位置；PW 有沒有下移（看 DT 多場次）；SkewR、NE Skew 的方向。如果收破 139.91 或 PW 下移，回報後重評。
- (2) 補當日 `roma_cli scan NVDA`（12/01 缺檔），重核 ADX、週 VWAP、進場條件 (4)。
- (3) 10-Q／NT 10-Q（EDGAR）。
- (4) 解 strike_ladder，核對 Mar'27 165C／175C／215C／225C、Apr'27 80P、Feb'27 120P、Jan'27 170C 的 ΔOI。也要拆解 11/27～11/30 symbol 級 OI 合計 -616,538 是哪一側在減。
- (5) **美東盤中**重跑 mgrid（`--prev` 用本卡兩行）和 `forecast_ledger.py implied`。

Sources:
- [CBS News — Nvidia's Jensen Huang set to appear today for closed-door testimony with House committees](https://www.cbsnews.com/news/nvidia-jensen-huang-closed-door-testimony-house-committees/)
- [Al Jazeera — Nvidia's Jensen Huang to appear before US Congress: What to expect](https://www.aljazeera.com/news/2026/12/1/nvidias-jensen-huang-to-appear-before-us-congress-what-to-expect)
- [Fox News — Nvidia CEO Jensen Huang heads to Congress over chips, China probe](https://www.foxnews.com/politics/congress-turns-up-heat-huang-heads-hill-questions-swirling-over-trumps-nvidia-assurances)
- [FourWeekMBA — Huang Testifies Under Oath to 2 House Panels: Live Updates](https://fourweekmba.com/ai-live-huang-house-interviews-live-updates/)
- [NBC News — The future of the AI boom and Nvidia could turn on what Jensen Huang tells Congress](https://www.nbcnews.com/business/corporations/nvidia-jensen-huang-congressional-testimony-rcna612061)
- [Fortune — Jensen Huang faces Congress after Trump 'made the deal' to restore him](https://fortune.com/2026/11/28/jensen-huang-congress-nvidia-china-chip-exports/)
