> 🔒 分享版：已移除個人持倉／部位／保護與帳戶資訊（shareana rule3）。

# SOXX 策略卡（自動，FP 落地後 TREND2+TREND）

## S_1｜AUTO SOXX TREND2+TREND 22:26

## S_1｜AUTO SOXX TREND2+TREND 22:26｜SOXX 12/02 收 141.08（-2.63%），跌回 HW 143.33 下方；我方無獨立機率依據，預測帳本不寫

### S_1_1｜TL;DR

> **as-of**：2026-12-03（週四）22:26 台北＝09:26 ET，**開盤前 4 分鐘**。最新真收盤是 **12/02（週三）**。
>
> 本次讀到的檔：
> - DT：`SPX_data-table_2026-12-03.csv` L3883（meta `sg_quote_date 2026-12-02`，fetched 2026-12-03T22:01:57+08:00）；對照 `SPX_data-table_2026-12-02.csv` L3966（12/01 場次）
> - FP：`flowpatrol_2026_12_03.log`（session_date 12-02，L6；data_quality OK，L10）。**全檔沒有 SOXX／SMH 列**
> - scan：`03-12-2026_SOXX_scan_result.md`（22:04:57 產出，`dt asof=2026-12-02`，L5）⇒ 和 DT 同場次
> - FN：`02-12-2026_founders_PM.md`、`03-12-2026_founders_AM.md`
> - kit／ledger：**這次跑成**（取數 2026-12-03 09:26 ET，spot 141.16）
> - ladder：`SOXX_ladder_2026-12-01.meta.json` 已落地，但 gz 仍讀不到（`zcat` 需要授權）

**1. 價格**
- 12/02 收 **141.08**（DT 12-03 L3883 Previous Close）；12/01 收 144.89（DT 12-02 L3966）⇒ **-2.63%**（自算）。FN PM L32 寫「SOXX -3%，資金從半導體轉進防禦板塊」。
- 正股量 10.99M（12/01 是 14.79M）。
- 盤前參考價三個，口徑都沒驗過，**不當收盤用**：kit spot 141.16（09:26 ET）、DT Current Price 140.73（09:01 ET fetch）、券商快照 140.11。
- 今晨背景（FN AM L32-40，SG 敘事）：ES -1%、BTC -11%（AI 破解密碼學傳聞）、VIX 回到 20 上方、SPX 跌破 Risk Pivot 7,375，7,300 是關鍵支撐。

**2. 結構（DT 12/02 場次）**
- **KG 145／KD 145／HW 143.33／CW 145 連 3 場不變** ⇒ 前卡 Y76 成立，143-145 集中帶續留框架。
- **PW 120 → 125**。近八場是 125→125→125→110→120→125→120→125 ⇒ 前卡 Y74 再次不成立，**PW 仍沒有連 2 場不變的錨**。
- TDE 從 2026-12-25 跳回 2028-01-22；TGE 仍是 2026-12-19（即 Dec18）。

**3. Vol**
- ATM 1M IV 50.59 → **50.73**，IVR 0.491 → **0.494** ⇒ 連三場降溫**停住**。
- SkewR 0.42 → **0.484**；Skew -0.118 → -0.107，put skew 續變平。GarchR 0.110 → 0.094。
- mgrid 取到了，但**全部格子帶 `*`**（盤前報價壞，用 mid／last 反解），對照基準 11-25 也全是壞格 ⇒ **不能寫保護變便宜或變貴**。

**4. FP（session 12/02）**
- 同業只作描述：MU Mar19'27 800C 買／900C 賣（spread 4258）、NVDA Jun17'27 205C 平倉＋170C 開倉（spread 5039）。大額 BuCS 前瞻力為零（[[project_fp_p9_extreme_greek_forward_return]]），**不作方向論據**。

**6. 策略**
- SOXX 卡保護維持選項 0；半導體左尾保護在 TSM／QQQ 卡。

**7. 預測帳本：不寫**
- IV 基準這次有取到（S_1_4_2），但我方沒有獨立於 IV 的機率依據。

**縮寫表**

| 縮寫 | 全稱 |
|---|---|
| PW / CW / HW / KG / KD | Put Wall / Call Wall / Hedge Wall / Key Gamma Strike / Key Delta Strike |
| DR / GR / IVR / SkewR / GarchR | Delta Ratio / Gamma Ratio / IV Rank / Skew Rank（高＝call 相對貴）/ Garch Rank |
| DT | SG data_table（牆位 SSOT） |
| FP / FN | FlowPatrol / Founder's Note |
| TGE / TDE | Top Gamma Exp / Top Delta Exp |
| BePS / BuCS | Bear Put Spread / Bull Call Spread |
| bto / sto / btc / stc | 買進開倉 / 賣出開倉 / 買進平倉 / 賣出平倉 |
| d$ | FP 的 delta 名目變化（買方側） |
| NE | 近月到期（Next Expiry） |
| RV / VRP | Realized Vol / IV − RV |
| LVP / HVP | synth 最正 gamma 價位 / 最負 gamma 價位 |
| NFP / FOMC / OPEX | 非農就業 / 聯準會利率會議 / 月選到期 |
| AMC | 盤後公布 |
| ADX / ATR | 平均趨向指標 / 平均真實波幅 |
| mgrid | strategy_card_kit moneyness 輸出的同 moneyness IV 格 |
| OI / ΔOI / DTE | 未平倉量 / 未平倉變化 / 距到期天數 |
| NTM / FW_PE | 未來 12 個月 / 前瞻本益比 |

### S_1_2｜TREND2：跨日框架

**S_1_2_1｜資料新鮮度**

- **DT 12-03**：L3883 Previous Close 141.08 ≠ 前一份的 144.89 ⇒ 12/02 場次，是新資料。
- **FP**：session_date 12-02 ⇒ 和 DT 同場。
- **scan 03-12**：標頭 `v4 td=2026-12-02｜synth td=2026-12-02｜dt asof=2026-12-02`（L5）⇒ **三源同步**，前卡 Z75 解除。
- **ladder 12-01**：oi_asof 12-01，fetched 12/02 19:07 ET，spot 141.16，volpos_oi0_pct 5.9%、stale_vol_pct 80.0%。gz 讀不到。

**S_1_2_2｜DT 逐場次**

11/20-12/01 轉引前卡 S_1_2_2；12/02 讀自 DT 12-03 L3883。

| 場次（Prev Close） | KG | KD | HW | CW | PW | P/C OI | GR | DR | IV | IVR | GarchR | SkewR | NE Skew / Skew |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 11/20（123.38） | 130 | 91.67 | 153.33 | 155 | 125 | 1.1543 | 0.5768 | -0.2075 | 74.08 | 1.000 | 0.2377 | 0.112 | -0.192 / -0.197 |
| 11/23（140.21） | 145 | 155 | 153.33 | 155 | 125 | 1.1817 | 0.7348 | -0.4627 | 62.79 | 0.7552 | 0.2284 | 0.076 | -0.157 / -0.218 |
| 11/24（128.62） | 130 | 155 | 153.33 | 155 | 125 | 1.1663 | 0.5422 | -0.2697 | 69.68 | 0.9046 | 0.2093 | 0.136 | -0.154 / -0.175 |
| 11/25（127.98） | 130 | 131 | 153.33 | 155 | 110 | 1.1167 | 0.5657 | -0.2728 | 71.9 | 0.9527 | 0.1756 | 0.116 | -0.152 / -0.190 |
| 11/27（134.04） | 140 | 131 | 153.33 | 155 | 120 | 1.1791 | 0.6694 | -0.393 | 61.02 | 0.7168 | 0.1506 | 0.228 | -0.211 / -0.151 |
| 11/30（137.91） | 145 | 145 | 143.33 | 145 | 125 | 1.193 | 0.7357 | -0.4879 | 55.62 | 0.5997 | 0.1261 | 0.176 | -0.186 / -0.163 |
| 12/01（144.89） | 145 | 145 | 143.33 | 145 | 120 | 1.1841 | 0.8445 | -0.6892 | 50.59 | 0.4907 | 0.1101 | 0.42 | -0.132 / -0.118 |
| **12/02（141.08）** | **145** | **145** | **143.33** | **145** | **125** | **1.1841** | **0.7879** | **-0.5816** | **50.73** | **0.4937** | **0.0936** | **0.484** | **-0.074 / -0.107** |

12/02 場次的其他欄（DT 12-03 L3883；括號內是 12/01 值）：
- **Gamma**：Call -136.46M（-144.73M）、Put -173.19M（-171.38M）。NE Gamma 0.0672，NE Delta 0.0138。
- **到期**：TGE 2026-12-19；TDE **2028-01-22**（2026-12-25）。
- **其他**：1M RV 4.3743（拆股口徑問題 Z39，不用）；Options Implied Move 4.52 是日 σ，不是事件 IM；DPI 52.64 只作資訊欄。
- P/C OI 連兩場都是 1.1841，四位小數完全相同，**可能是該欄沒更新**，不解讀。

**S_1_2_3｜判讀**

**(1) 143-145 集中帶連 3 場，價格跌回帶下**
- 11/30 的 roll 把上方牆下移約 10 點後，三場都沒回到 155／153.33 ⇒ 依 [[feedback_wall_levels_ssot_sg_data_table]]，是跨場次結構。
- 12/01 收在帶內（144.89），12/02 收 141.08，在 HW 下方 1.59%。
- scan L280-283 寫「翻正臨界＝突破 HW $143，距離 -1.59%，仍在水位誤差 p90（3.0%）之內，方向未定」，和 DT 自算一致。

**(2) PW 120／125 來回跳，仍不入框架**
- 近 8 場：125 出現 5 次、120 出現 2 次、110 出現 1 次，最近四場是 120→125→120→125，逐場換檔。
- scan L157-158 把 PW $125 寫成「強支撐」、止損參考 $123.1，是單場值 ⇒ **不採用**。
- scan L27 另報 synth LVP $175 對 V4 PW $125 分歧 40%，synth 側雙峰跳動（L64）。
- 依 [[project_gamma_sign_flip_sr_falsified]]，跌破 PW 不能宣稱必然加速。

**(3) 比值拆腿**（[[feedback_ratio_field_direction_needs_leg_split]]）
- |Call gamma| -5.7%（144.73M → 136.46M）、|Put gamma| +1.1%（171.38M → 173.19M）⇒ GR 0.8445 → 0.7879 主要來自 call 側縮小。
- scan L56、L72-73 另報 synth 口徑 Put Δ 窗內換號，DR 維度已歸 0。

**(4) Vol：降溫停住，put skew 續變平**
- IV 61.02 → 55.62 → 50.59 → 50.73；跌 2.63% 的一場 IV 只升 0.14pt。
- SkewR 0.42 → 0.484，call 相對再變貴一點（[[feedback_skew_rank_direction_high_means_call_expensive]]），遠低於否決閘 0.90。
- GarchR 0.094，scan L242 記連 9 日壓縮。Garch 族訊號已在證偽清單（[[project_garch_tier_persistence_zero_increment]]），只作資訊欄。
- 這些是 12/02 收盤值。FN AM L40 說今晨 SPX fixed strike vol 已升 1-2 點 ⇒ **DT 的 vol 欄可能已過時**。

**(5) 估值**（scan L86-99，基準日 11-18；距離以 141.08 自算）
- 等待區 $135-$156 ⇒ **在區內**（距上緣 +10.58%、距下緣 -4.31%）。
- Bear $140 ⇒ 現價只高出 0.77%。Base $177（scan 寫 +25.4%）；Bull $234。
- FW_PE 15.1x，NTM EPS $9.33（L95）；籃子 NTM EPS 漂移 +1.4%（快照 12-01，L88）⇒ 估值仍有效。
- thesis 失效線仍是真 Bear 雙殺 $116（-17.78%），轉引前卡。
- scan L98 的 R:R 30.90 是因為下行只算到 Bear $140（-0.8%），**分母貼近零，數字沒有意義**。

**(6) scan 其他欄（12/02 場次）**
- ADX 29.81，「空方主導」（L31、L45）。
- IV Slope -1.35 backwardation，非財報型（L244-245）。
- ATR 停損 $123.0（L159，標 12-01 值）。
- VP：POC 170.43、VAL 151.62；週 VWAP 142.52（L215-217）⇒ 現價仍在價值區下緣之下、週 VWAP 之下。
- 週 1σ 區間 $131.07-$151.25（L201-202）。
- 1M RV 447.8%、VRP -397.1pt（L226-227）是拆股口徑壞值（Z39）⇒ /vol 評分 +3「Vol 明顯便宜」（L257）**作廢**。

### S_1_3｜TREND：即時／事件層

**S_1_3_1｜價格路徑**

| 場次 | 收盤 | 日變動 | 來源 |
|---|---|---|---|
| 11/27 | 134.04 | +4.74% | 前卡（半日盤） |
| 11/30 | 137.91 | +2.89% | 前卡 |
| 12/01 | 144.89 | +5.06% | DT 12-02 L3966 |
| **12/02** | **141.08** | **-2.63%** | DT 12-03 L3883 |
| 12/03 | 開盤前 | — | 09:26 ET；kit spot 141.16、DT Current 140.73，只作參考 |

- 四場合計：134.04 → 141.08 = +5.25%（自算）。
- 12/02 同業分歧（FP 12-03 的 1dR 欄）：MU **+6.02%**（L111）、NVDA **-3.07%**（L113）。
- 12/02 宏觀（FN PM）：
  - SPX 收 7,401，持平；VIX -5% 到 18，VVIX 87（L36）。
  - 美元為 2025-03 以來最高，10Y 在 5% 上方（L34）。scan L25 記 10Y 5.06、實質 2.88（as-of 12-01）。依 [[project_rate_beta_regime_no_forward_power]]，殖利率是同日溫度計，**不據此替半導體加保護**。
- 12/03 盤前（FN AM，SG 敘事只作背景）：
  - ES -1%，Jobless Claims 待公布（L32）。
  - BTC -11%，歸因於 AI 破解密碼學傳聞（L34、L52）；CRM 財報後下修指引 -9%（L36）。
  - Jensen 今天 10:00 ET 到參議院（L38）。
  - SPX 跌破 Risk Pivot 7,375，7,500 上方的正 gamma 已消失，VIX 回到 20 上方；跌破 7,300 可能快速測 7,200（L40）。
- 依 [[feedback_risk_pivot_is_vol_gate_not_direction]]，跌破 Risk Pivot 是波動閘，不是方向訊號。

**S_1_3_2｜FP `flowpatrol_2026_12_03.log`（session 12/02）**

**(1) SOXX：無列**
- 全檔 grep 不到 SOXX、SMH。前卡的 p8 包裹 8962（Dec18 155C／Dec24 100P）這場沒有後續列。

**(2) 同業**（只作描述）

| 標的 | 腳 | 欄位 | dir |
|---|---|---|---|
| MU（px 732.00） | Mar19'27 800C | d$ +85.96M，oi 5,283（L111） | BUY(greek) |
| MU | Mar19'27 900C | d$ -74.10M，oi 5,653（L112） | SELL(greek) |
| MU | Dec17'27 800C／Jun16'28 1000C（spread 4261） | L165-166 | BUY／SELL(greek) |
| NVDA（px 151.83） | Jun17'27 170C | bto 19,959（L231） | BUY(greek) |
| NVDA | Jun17'27 205C | stc 16,507（L232） | SELL(greek) |
| NVDA | Jan15'27 170C | bto 19,812，oi 183,348（L238） | BUY(greek) |
| NVDA | Dec04 220C | sto 61,862（L83） | ?(none，勿判) |

- NVDA 205C stc 加 170C bto 同 spread id（5039）⇒ 形狀是同到期往下換 strike。包裹單 bto／sto 可能逐腳反號（[[feedback_fp_greek_is_buyside_btosto_unreliable]]），開平倉軸要 ΔOI 才能定。
- MU、AMD 上榜 heavy_daytrade（L286、L288；flow_ratio 14.74／11.86）。
- vendor narrative L52 寫 NVDA 淨多 delta $822.0M、MU $269.2M，是 SG AI 衍生層，**不作論據**。

**讀法**：12/02 是半導體內部分歧的一場（MU 漲、NVDA 跌、SOXX -2.63%），FP 沒有 SOXX 列。買賣軸與大額 BuCS 前瞻力為零 ⇒ **機構側沒有可讀方向的新訊息**。

**S_1_3_3｜事件層**

kit catalysts 原樣（取數 2026-12-03 09:26 ET）：

| 日期（ET） | 標的 | 事件 | 反應場次 | 到期／履約價 | 隱含波幅（0.85×straddle） |
|---|---|---|---|---|---|
| 2026-12-04 | SOXX | NFP | — | — | — |
| 2026-12-09 | AVGO | 財報 AMC | 2026-12-10 | 2026-12-11 K=340 | ±8.3%（straddle 33.25） |
| 2026-12-09 | SOXX | FOMC | — | — | — |
| 2026-12-17 | MU | 財報 AMC | 2026-12-18 | 2026-12-18 K=720 | ±12.4%（straddle 105.03） |
| 2027-01-14 | TSM | 財報（窗口外） | — | — | — |
| 2027-02-02 | AMD | 財報（窗口外） | — | — | — |
| 2027-02-24 | NVDA | 財報（窗口外） | — | — | — |
| — | SOXX | 財報（下次未公告） | — | — | — |

表外補充：
- **12/03（今天）**：Jobless Claims（FN banner L12）；Jensen 10:00 ET 參議院作證（FN AM L38）。
- **12/18**：Dec OPEX（FN banner L15）＝MU 反應場次＝143-145 集中帶的 TGE ⇒ 到期後集中帶會機械性重算。只作描述。
- straddle 是盤前取數，盤前報價不可靠（[[reference_yfinance_option_volume_stale_for_untraded_rows]]）⇒ ±8.3%／±12.4% **只當量級**。
- AVGO、MU 的財報日這次由 kit 確認，不再轉引前卡。
- SG 觀點（FN banner L19）：FOMC 之後到 12/18 OPEX 可能進入另一個波動窗。SG 敘事，只作背景。
- **AI-capex 偏空訊號降權規則：不啟用**。SPX 在 Risk Pivot 下方、VIX 回到 20 上方，宏觀端不是「無壓」。

### S_1_5｜前卡回檢

回檢對象：[[02-12-2026_SOXX_AUTO_strategy]] S_1；三分類；as-of 真收盤 12/02 = 141.08。前卡清單掃過 `ls_strategy/` 含 `2026_all/`、`nov_2026/` 子目錄，共 44 張，最新是 02-12。

| ID／宣稱 | 條件 | 現況 | 判 |
|---|---|---|---|
| Y12 | SkewR ≥0.90 | 0.484 | 未觸發 |
| **Y76** | 下一份 DT 的 CW／KG／KD 仍 145、HW 仍 143.33 | 145／145／145／143.33 | **成立**（連 3 場） |
| **Y74** | 下一份 DT 的 PW 連 2 場同值 | 120 → **125** | **證偽**（再次換檔） |
| **Y79** | 收盤 <143.33 | **141.08** | **觸發**（描述層） |
| Y77 | 收盤 >145 | 141.08 | 未觸發 |
| Y55 | 收盤 <140 | 141.08（差 0.77%） | 未觸發 |
| Y69／Y50／Y80 | <135／>150 連 2 場／>156 | 141.08 | 未觸發 |
| Y64／Y36／Y53／Y58 | <125 連 2 場／<120／<118.9／<116 | 141.08 | **未檢驗**（收盤沒走到） |
| 前卡「143-145 集中帶入框架」 | 結構延續 | 第 3 場不變 | **成立** |
| 前卡「145 不能宣稱是壓力」 | 處理原則 | 12/01 收 144.89 後 12/02 回落 2.63% | **未檢驗**（一場回落不構成檢驗，依 (d) 本來就不評估） |
| 前卡「ATM 1M 連三場降溫」 | 描述層 | IV 50.59 → 50.73 | **未延續**（停住） |
| 前卡「put skew 變平」 | 描述層 | SkewR 0.42 → 0.484 | **成立**（延續） |
| 前卡「TDE 改為 2026-12-25」 | 描述層 | 跳回 2028-01-22 | **證偽**（單場跳動，是噪音） |
| 前卡「Jensen 作證更正為 12/01」 | 事件日期 | FN 03-12 AM L38：今天 10:00 ET 參議院；FP 12-03 L44：12/02 場次仍寫「ahead of Senate AI chip testimony」 | **證偽**（參議院場次是 12/03；12/01 是否另有一場，這次沒讀到來源） |
| Y73 | 12/03 Claims、12/04 NFP | 還沒發生；kit 已重跑 | 未檢驗 |
| Y70／Y62 | 12/09、12/17 的事件 | 還沒到；日期經 kit 確認 | 未檢驗 |
| Z76／Z73／Z74 | ladder ΔOI | 12-01 檔已落地，gz 讀不到 | **未檢驗** ☐ |
| Z77 | guard 漏攔 SOXX p8 | 這場沒有 SOXX 列 | **未檢驗** |
| Z75 | 02-12 scan 缺檔 | 02-12、03-12 檔都已存在，03-12 與 DT 同場 | **解除** |
| Z70 | cwd 問題 | `builtin cd` 繞過，kit／ledger 跑成 | **部分解除**（ladder 仍讀不到） |
| Z39 | RV 口徑 | DT 4.3743、scan 447.8% | 未改善 |
| 前卡「不追多」 | 行動 | 12/02 -2.63% | 行動，不評分 |
| 前卡「不追空」 | 行動 | -2.63% | 行動，不評分 |
| 預測帳本 | 前卡沒寫 | `_FORECAST_LEDGER.tsv` grep SOXX 無列 | 沒有帳本 id |

**回報 user（Z64，延續前卡）**
- PW 連八場是 125→125→125→110→120→125→120→125，最近四場逐場在 120／125 間換檔。「破 PW＝超賣」讀法仍**找不到連 2 場不變的 PW 錨**；最後一個合格的錨是 11/20-11/24 的 125。
- 上方牆（CW／HW／KG／KD）已連 3 場不變 ⇒ 上方比下方穩定。

**證偽點／限制**

1. **取數時點是盤前**（09:26 ET）：mgrid 全壞格、implied 全是 bs_last、catalysts 的 straddle 也是盤前報價 ⇒ 這次的 IV 類數字只當量級。下一張卡要在盤中重跑。
2. **DT 的 vol 欄是 12/02 收盤**：FN AM 說今晨 vol 已跳升、SPX 跌破 Risk Pivot ⇒ IV 50.73、SkewR 0.484 可能已過時。
3. **包裹開平倉軸未驗**（Z73、Z74、Z76）：ladder gz 連續讀不到。
6. **Jensen 作證日期**：前兩張卡互相打架，這次以 FN 03-12 AM 為準；12/01 是否另有一場仍沒驗。

### 來源

- **DT**：`spotgamma_report/auto/data_table/SPX_data-table_2026-12-03.csv` L2（欄名）、L3883；`.csv.meta.json`（sg_quote_date 2026-12-02，fetched 2026-12-03T22:01:57+08:00）。`SPX_data-table_2026-12-02.csv` L3966（12/01 場次）。11/20-11/30 列轉引前卡 S_1_2_2。
- **FP**：`spotgamma_report/auto/flowpatrol/flowpatrol_2026_12_03.log`（session 12/02；L6、L10、L13、L44、L52、L83、L111-115、L165-166、L231-232、L238、L286、L288）。SOXX／SMH grep 0 列。
- **scan**：`log_gen_by_roma/scan_section/03-12-2026_SOXX_scan_result.md`（22:04:57；L5、L25、L27、L31、L45、L56、L64、L72-73、L86-99、L157-159、L201-202、L215-217、L226-227、L242、L244-245、L257、L280-283）。
- **FN**：`log_gen_by_roma/founders_digest/02-12-2026_founders_PM.md`（L12-15、L19、L32、L34、L36、L48）；`03-12-2026_founders_AM.md`（L32、L34、L36、L38、L40、L48、L52）。
- **kit**：`python3 bin/strategy_card_kit.py catalysts SOXX --until 2026-12-24 --peers NVDA,AVGO,TSM,MU,AMD --extra "2026-12-04:NFP" --extra "2026-12-09:FOMC"`；`… moneyness SOXX --exp 2026-12-18,2027-01-15,2027-02-19 --prev <11-25 兩行>`（取數 2026-12-03 09:26 ET）。
- **ledger**：`python3 bin/forecast_ledger.py implied SOXX …` 五組（S_1_4_2）；沒有執行 `add`。`ls_strategy/_FORECAST_LEDGER.tsv` grep SOXX 無列。
- **ladder**：`strike_ladder/SOXX/SOXX_ladder_2026-12-01.meta.json`（oi_asof 12-01，fetched 2026-12-02 19:07 ET，spot 141.16）。gz 內容沒有讀到。
- **外部**：這次沒用 WebSearch。
- **前卡**：`ls_strategy/02-12-2026_SOXX_AUTO_strategy.md` S_1（轉引：DT 歷史列、Bear $116、mgrid prev）。
