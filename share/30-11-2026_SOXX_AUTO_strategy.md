> 🔒 分享版：已移除個人持倉／部位／保護與帳戶資訊（shareana rule3）。

# SOXX 策略卡（自動，FP 落地後 TREND2+TREND）

## S_1｜AUTO SOXX TREND2+TREND 21:24｜SOXX 11/27 半日盤收 134.04（+4.74%），離等待區下緣 135 只差 0.7%。DT 的 PW 連三場 125→110→120、KG 130→140，結構還沒定錨。IV 從 71.9 降到 61.0，IVR 0.717，SkewR 0.228

### S_1_1｜TL;DR

> **as-of**：2026-11-30（週一）21:24 台北＝08:24 ET **盤前**。最新真收盤是 **11/27（週五半日盤，13:00 ET 收）**。
>
> 本次讀到的檔：
> - DT：`SPX_data-table_2026-11-30.csv` L4139（meta sg_quote_date 2026-11-27，fetched 11-30 21:01 TPE）；`SPX_data-table_2026-11-27.csv` L4127（sg_quote_date 11-25，對照用）
> - scan：`30-11-2026_SOXX_scan_result.md`（21:05:07，v7.48；L5 三源 td 都是 11-27）
> - FP：`flowpatrol_2026_11_30.log`（session_date 11-27，L6）。**SOXX 沒上榜**
> - FN：`27-11-2026_founders_PM.md`；SG Weekly：`29-11-2026_sg_weekly.md`
> - ladder：`strike_ladder/SOXX/` 最新只到 **11-24**，11-25、11-27 都沒有檔
> - 🔴 **kit／ledger 仍然跑不成（Z70'）**：`python3 bin/strategy_card_kit.py …` 回報 `can't open file '/home/ojy/bin/strategy_card_kit.py'`。實際 cwd 是 `/home/ojy`，改寫成 `ongtradingsys/bin/…` 需要授權。所以本卡**沒有** catalysts 表、mgrid、IV 隱含機率。

**1. 價格**
- 11/27 收 **134.04**（DT Previous Close；scan L39）。11/25 收 127.98 ⇒ 日變動 **+4.74%**（自算）。
- scan 的 yfinance 快取是 134.07（L40），和 DT 差 0.03，視為同一場。
- 從 11/20 收盤 123.38 到 11/27 是 **+8.64%**，共 4 個場次。

**2. 結構（DT 11/27 場次）**
- **PW 110 → 120**。連三場分別是 125→110→120，前卡的 Y71（PW 維持 110）和 Y72（回到 125）**兩個都證偽**。120 只有 1 場，**不入框架**。
- **KG 130 → 140**，Y61'''' 證偽。
- KD 維持 131，連 2 場。HW 153.33、CW 155 都沒動。

**3. Vol**
- IV 71.9 → **61.02**，IVR 0.953 → **0.717**。
- SkewR 0.116 → **0.228**：put 的相對貴度緩和，但仍在一年分位的低端。
- 讀法：保護「沒那麼貴了」，但這只是 ATM 1M 口徑。**沒有同 moneyness 的 mgrid，不能說 vol 變便宜**（runbook (b)）。

**4. FP（session 11/27）**
- SOXX 沒上任何段。
- 同業：
  - NVDA Mar19'27 的 call spread 從 175/225 下移到 165/215（同到期的 Roll）。
  - NVDA put 往後、往下移倉：Feb27 120P 換成 Apr27 80P，Mar27 130P 換成 Jun27 130P。
  - Technology 板塊 d$ −429.3M（20th 分位）。
- 這些全部是包裹單，**不構成方向論據**。

**5. 估值（scan L84-94）**
- 價格低於等待區 $135 下緣 **0.7%**，低於 Bear $140（差 +4.4%）。
- FW_PE 14.4x；籃子 NTM EPS 漂移 +1.0%。


**7. 策略**
- 本週事件窗：12/1 ISM、12/3 Jensen 作證、12/4 NFP，之後 12/9 FOMC 加 AVGO 財報。

**8. 預測帳本：不寫**
- 沒有 IV 基準（ledger 沒跑）。
- PW／KG 都在換檔，我方也沒有獨立的機率依據。

**縮寫表**

| 縮寫 | 全稱 |
|---|---|
| PW / CW / HW / KG / KD | Put Wall / Call Wall / Hedge Wall / Key Gamma Strike / Key Delta Strike |
| DR / GR / IVR / SkewR / GarchR | Delta Ratio / Gamma Ratio / IV Rank / Skew Rank（高 = call 相對貴，低 = put 相對貴）/ Garch Rank |
| DT | SG data_table |
| FP / FN | FlowPatrol / Founder's Note |
| LVP / HVP / LPu / LCa | synth 最正 gamma 價位 / 最負 gamma 價位 / 最大 put OI strike / 最大 call OI strike |
| BePS / BuCS | Bear Put Spread / Bull Call Spread |
| bto / sto / btc / stc | 買進開倉 / 賣出開倉 / 買進平倉 / 賣出平倉 |
| RV / VRP | Realized Vol / IV − RV |
| NE | 近月到期（Next Expiry） |
| ISM / NFP / FOMC | 製造業 PMI / 非農就業 / 聯準會利率決策會議 |
| NTM / FW_PE | 未來 12 個月 / 前瞻本益比 |
| OI / ΔOI | 未平倉量 / 未平倉變化 |
| ATR / ADX | 平均真實波幅 / 平均趨向指標 |
| OAS | 信用利差（Option-Adjusted Spread） |
| DPI | Dark Pool Index（只作資訊欄） |
| mgrid | strategy_card_kit moneyness 輸出的同 moneyness IV 格 |
| AMC | 盤後公布（After Market Close） |
| OPEX | 月選擇權到期日 |

### S_1_2｜TREND2：跨日框架

**S_1_2_1｜資料新鮮度**

- **DT 11-30**：meta `sg_quote_date 2026-11-27`、fetched 2026-11-30T21:01:37+08:00。L4139 的 Previous Close 134.04 ⇒ **11/27 場次**。Current Price 133.435 是盤前值，不採用。
- **DT 11-27、11-28**：sg_quote_date 都是 11-25（感恩節沒有新場次）。**DT 11-29**（sg_quote_date 11-27）的 SOXX 列和 11-30 相同，只有 TGE／TDE 差一天（2027-01-15 vs 01-16）。這是已知的時區偏移，不是新資料。
- **scan**：L5 的 v4、synth、dt 三源 td 都是 2026-11-27 ⇒ **三源同步**。
- **scan 水位分歧**：synth LVP $176 vs V4 PW $120，分歧 46.5%（L24）。台上水位以 V4 為準。
- **FP**：session_date 2026-11-27（L6）；data_quality OK（prem_implausible×10，L10）。
- 🔴 **RV 污染（Z39'''''''）仍未改善**：DT 1M RV 4.3486；scan synth RV **445.8%**，VRP −385.2pt（L223-224）。
  - ⇒ /vol 的「premium 明顯便宜，偏向買方」（L225）、+1/5 綜合評分（L255）、GARCH−IV +93.5pt（L234）**一律作廢**。

**S_1_2_2｜DT 逐場次**

11/20-11/24 沿用前卡 S_1_2_2；11/25 讀自 DT 11-27 L4127；11/27 讀自 DT 11-30 L4139。

| 場次（Prev Close） | KG | KD | HW | CW | PW | P/C OI | GR | DR | IV | IVR | GarchR | SkewR | NE Skew / Skew |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 11/20（123.38） | 130 | 91.67 | 153.33 | 155 | 125 | 1.1543 | 0.5768 | -0.2075 | 74.08 | 1.000 | 0.2377 | 0.112 | -0.192 / -0.197 |
| 11/23（140.21） | 145 | 155 | 153.33 | 155 | 125 | 1.1817 | 0.7348 | -0.4627 | 62.79 | 0.7552 | 0.2284 | 0.076 | -0.157 / -0.218 |
| 11/24（128.62） | 130 | 155 | 153.33 | 155 | 125 | 1.1663 | 0.5422 | -0.2697 | 69.68 | 0.9046 | 0.2093 | 0.136 | -0.154 / -0.175 |
| 11/25（127.98） | 130 | 131 | 153.33 | 155 | 110 | 1.1167 | 0.5657 | -0.2728 | 71.9 | 0.9527 | 0.1756 | 0.116 | -0.152 / -0.190 |
| **11/27（134.04）** | **140** | 131 | 153.33 | 155 | **120** | **1.1791** | **0.6694** | **-0.393** | **61.02** | **0.7168** | **0.1506** | **0.228** | **-0.211 / -0.151** |

11/27 場次的其他欄（DT 11-30 L4139；括號內是 11/25 值）：
- **Gamma**：Call −98.40M（−81.98M）、Put −147.00M（−144.92M）。NE Gamma 0.0771，NE Delta 0.0338。
- **其他**：52W 高 218.65；52W 低 **94.81**（前值 90.92，疑為一年前的低點滾出窗口，未核實）。Options Implied Move 5.163 是日 σ，不是事件 IM。DPI 40.26 只作資訊欄。

**S_1_2_3｜scan 關鍵欄（`30-11-2026_SOXX_scan_result.md`）**

| 項 | 值 | 讀法 |
|---|---|---|
| /bias | −2/10，中性偏空（L34） | 沒有經過前瞻驗證，不採用 |
| 市場背景 | GEX(MO)：QQQ **−374M**（前卡 −880M）、SPY −648M（前卡 −1,085M）、NDX −3M（L10-12） | 負 GEX 大幅收斂；屬同日溫度計 |
| 債／信用 | MOVE 95.3、VVIX 107.84（L14）；HY OAS **377**（Δ5 +25，p96），as-of 11-26（L16） | 資訊欄。前卡 372（as-of 11-24）⇒ **又擴大** |
| 資金市場 | SOFR−IORB 連 5 日 >0，最新 +5bp（L20） | 同日溫度計 |
| Layer 0 | 低於等待區下緣 −0.7%；Bear $140（+4.4%）／Base $177（+32.0%）／Bull $234（L89-94） | 見 S_1_2_4 |
| 進場時機 | 3/4；(4)「連續站穩 V4 PW 10 日」✅（L161-164） | PW 一直在換檔（125→110→120）⇒ 「站穩 10 日」是換檔造成的假象，**不採用** |
| /levels（中心 134.07） | 週 1σ **$122.61-145.53**；月 1σ $110.58-157.56；週 2σ $111.15／$156.99（L198-202） | 只作描述 |
| IV 結構 | NE 25Δ 66.3%／95Δ 91.3%，Skew +25.0pt；年化 Skew +29.6pt；IV Slope **−1.52**（L207-208、L241） | 前卡 −0.65 ⇒ **倒掛再加深**：近月事件溢價（12/3、12/4、12/9）相對升高 |
| VP | POC 170.43；VAL 151.62；VWAP(week) 128.72，現價在它上方（L212-214） | 只作描述 |
| /gex | ATM Net GEX −$0.01B；翻正臨界退到 CW $155，距離 −15.64%（L270、L279-280）；Dealer 近 5 日 −0.17B → −0.25B（L295） | 負 gamma 制度延續 |
| 水位建議 | ATR 停損 **$114.6**（ATR 7.3%×2，L154）；PW−1.5% = $118.2（L153） | 165C 是有限風險，不適用停損 |
| /positioning | synth LVP 92 → **176**、LPu **160**、LCa 155（L105-106）；Delta Notional −617M$（L121）；Large Put OI ≈$140，在現價上方（L167） | synth 跳動大（L60：近 10 列大跳 4 次），只作描述 |

**S_1_2_4｜判讀**

- **PW 連三場換檔：125 → 110 → 120**
  - 依 [[feedback_wall_levels_ssot_sg_data_table]]，120 要再一場才入框架（Y74）。
  - 110 只出現 1 場就消失 ⇒ 前卡把它「暫不入框架」是對的處理。
  - 現價離 120 是 +11.7%。依 runbook (d) 與 [[project_gamma_sign_flip_sr_falsified]]，**不能宣稱 120 是支撐**。
  - 牆位在 11/25 盤中深跌與 11/27 大漲的前後來回跳，沒有 ladder ΔOI（11-25、11-27 都缺）就分不出是 put 移倉還是 SG 口徑噪音 ⇒ **不判**。
- **KG 130 → 140**，前卡的「連 2 場」中斷 ⇒ 降回單場觀察（Y75）。140 恰好同時是 Bear target，屬巧合，**不疊加成共振論據**。
- **比值拆腿（P/C OI 1.1167 → 1.1791，+5.6%）**
  - 依 [[feedback_ratio_field_direction_needs_leg_split]]：|Call gamma| +20.0%（81.98M → 98.40M），|Put gamma| +1.4%（144.92M → 147.00M）。
  - Call 側 gamma 增加主要來自現價上移、靠近 call strike（delta／gamma 位置效應）。沒有 ΔOI ⇒ **不判開平倉、不判方向**。
- **Vol 降溫**
  - IV −10.9pt、IVR 0.953 → 0.717，SkewR 0.116 → 0.228。和 FN PM L34「VIX −11% 到 ~24、VVIX 108」以及 L42「SPX fixed strike IV 全面壓縮」同向。
  - 但 NE IV Slope 從 −0.65 加深到 −1.52 ⇒ 降的是 1M 主體，**近月事件段仍然被撐住**。
- **估值**：從 127.98 漲回 134.04，離等待區只差 0.7%。籃子 EPS 漂移 +1.0% ⇒ 估值位置的變化**全部來自價格**。thesis 失效線仍是「真 Bear 雙殺 $116」（轉引前卡）。

### S_1_3｜TREND：即時／事件層

**S_1_3_1｜價格路徑**

| 場次 | 收盤 | 日變動 | 來源 |
|---|---|---|---|
| 11/20 | 123.38 | −10.60% | 前卡 |
| 11/23 | 140.21 | +13.64% | 前卡 |
| 11/24 | 128.62 | −8.27% | 前卡 |
| 11/25 | 127.98 | −0.50% | DT 11-27 L4127 |
| 11/26 | 休市 | — | 感恩節 |
| **11/27** | **134.04** | **+4.74%** | DT 11-30 L4139；scan L39（半日盤，FN PM L12） |
| 11/30 | 盤前 | — | DT Current Price 133.435 是盤前值，不採用 |

- 同場同業（FP 1dR）：NVDA +0.80%（L118）、AMD +4.56%（L179）。SOXX +4.74% 比 NVDA 強很多 ⇒ 這一場是籃子內**非 NVDA 成分**在補漲（描述層；沒有逐成分歸因）。
- 宏觀背景（FN PM L32-34；SG 敘事，只作背景）：
  - SPX 收 7,298（+1.6%），在 Risk Pivot 7,300 下方。
  - 10Y 殖利率 +7bp 到 4.9%，結束連 8 天下降。依 [[project_rate_beta_regime_no_forward_power]]，只當同日溫度計。

**S_1_3_2｜FP `flowpatrol_2026_11_30.log`（session 11/27）**

- **SOXX 沒有上任何段**（largest_premium、unusual、top_delta／vega、p9、heavy_daytrade 都沒有）⇒ 前卡的 Dec24 包裹 9702、7915 **這一場沒有後續可看**。依 [[feedback_verify_oi_directly_not_fp_absence]]，缺席不代表倉位被平；要等 ladder（Z68'、Z69'）。
- **同業（各自的卡處理，這裡只描述）**
  - **NVDA call spread Roll**（spread 3941／3972，L80-83、L118-121）：
    - Mar19'27 165C bto 42,175／215C sto 42,112，是開倉腳。
    - 175C stc 41,620／225C btc 41,981，是平倉腳。
    - ⇒ 形態是同到期 BuCS **從 175/225 下移到 165/215**（[[feedback_put_closing_not_bullish_split_btc_stc]]：同 exp 的 Roll 是 strike 移動）。
    - 165C 的 d$ +355.45M，「新開倉」與否要用 OI 確認。
  - **NVDA put 換倉**（spread 4234，L84、L248-249）：Feb19'27 120P stc 24,320 → Apr16'27 80P bto 37,506 ⇒ 保護**往後、往下**移；spread 3938（L252-253）：Mar27 130P stc 10,008 → Jun27 130P bto 10,004 ⇒ 日曆展期。
  - **AMD** Jan21'28 300P BUY(prem) $49.45M、oi=9,967（L179）。每股約 $49.6，以 px 424.54 的深價外 LEAP 來說量級可信，但沒有逐腳 greek。
  - **板塊**（L267）：Technology d$ −429.3M（20th）、g$ −139.6M（10th）；SG 敘事 L53：「profit-taking in AAPL, MU, and QCOM」。
  - **heavy_daytrade**（L286-298）：MU 8.15、AMD 7.36、SMH 6.90、NVDA 5.76 ⇒ 半導體這一場以當沖換手為主。

**S_1_3_3｜事件層**

kit catalysts 這次又沒跑成（Z70'）。下表是 FN PM、SG Weekly 加上前卡 kit 輸出的轉引；🔴 **下一張卡必須重跑 kit**。

| 日期（ET） | 事件 | 來源 | 備註 |
|---|---|---|---|
| **12/01** | ISM Manufacturing | FN PM L50 | 新增 |
| **12/03** | **Jensen Huang 公開作證** | FN PM L50；SG Weekly L61 | 前卡：SPX 12/3、12/4 到期 IV 各升約 2 vol 點 |
| **12/04** | **NFP** | FN PM L50；SG Weekly L61 | — |
| 12/09 | FOMC＋AVGO 財報 AMC（反應場次 12/10） | FN PM L13；AVGO 轉引前卡 kit（11-25 取數，隱含 ±12.1%，**已過期**） | 雙事件疊加 |
| 12/17 | MU 財報 AMC（反應場次 12/18＝Dec18 到期日） | 轉引前卡 kit（隱含 ±16.9%，**已過期**） | 真 Bear 情境的直接檢驗點 |
| 12/24 | SOXX Dec24 到期（FP 包裹 7915、9702 所在） | 前卡 FP | 只作描述 |

- SOXX 的 NE IV Slope 從 −0.65 加深到 −1.52（scan L241），和這個事件密度一致 ⇒ 近月保護的價格**已經含事件溢價**。
- **SG 敘事（背景，不當論據）**
  - SG Weekly L21：「volatile regime may very well persist into the December 9 FOMC」。
  - L39：NVDA 的 squeeze 機械流「largely spent」。
  - FN PM L17：延續「use rallies … to add downside protection for end of Dec/Jan」。
  - FN PM L52：1M、3M RV 創一年新高，vol-control 基金可能釋出股票賣壓。
- **AI-capex 偏空訊號降權規則：不啟用**。宏觀端有 FOMC 加 NFP 事件窗、HY OAS 擴大到 p96，談不上「無壓」。

### S_1_5｜前卡回檢

回檢對象：[[26-11-2026_SOXX_AUTO_strategy]] S_1；三分類；as-of 真收盤 11/27 = 134.04。

| ID／宣稱 | 條件 | 現況 | 判 |
|---|---|---|---|
| Y12'''''''''''' | SkewR ≥0.90 | 0.228 | 未觸發 |
| **Y71** | 下一份 DT 的 PW 仍是 110 | **120** | **證偽** |
| **Y72** | 下一份 DT 的 PW 回到 125 | **120** | **證偽** |
| **Y61''''** | 下一份 DT 的 KG 仍是 130 | **140** | **證偽** |
| Y64''' | 收盤 <125 連 2 場 | 134.04 | 未觸發 |
| Y69' | 收盤 >135 | 134.04 | 未觸發（差 0.7%） |
| Y55''''''''／Y50''''''''／Y49'''''''''／Y52'''''''' | >140／>150／>153.33／>155 | 134.04 | 未觸發 |
| Y36'''''''' | 收盤 <120 | 134.04 | 未觸發 |
| Y65''' | 收盤 <114.98 | 134.04 | 未觸發 |
| Y58'''''／Y53'''''''' | <116／<108.0 | 134.04 | **未檢驗**（收盤沒有走到） |
| Y73／Y70'／Y62''' | 12/3、12/4、12/9、12/17 事件 | 都還沒到 | 未檢驗 |
| Z68／Z69／Z66'／Z63'''／Y63''' | ladder ΔOI 系列 | ladder 11-25 沒落地 | **未檢驗** ☐ |
| 前卡「PW 110 只有 1 場、暫不入框架」 | 處理原則 | 110 下一場就消失 | **成立**（持續性規則避開了一次假換檔） |
| 前卡「保護不便宜（IVR 高＋SkewR 低）」 | — | IVR 0.953 → 0.717、SkewR 0.116 → 0.228 | 方向反轉、程度緩和；沒有同 moneyness 證據 ⇒ **未檢驗**（只能說 ATM 1M 降溫） |
| 前卡「Vol 續升」（描述） | — | IV 71.9 → 61.02 | 下一場反轉（描述性宣稱，不評分） |
| 前卡「HY OAS 擴大」 | — | 377（as-of 11-26）> 372 | **成立** |
| 前卡「不追空」 | 行動 | 11/27 +4.74% | 行動，不評分。as-of 來看，沒追空的一方沒受傷 |
| Z39'''''' | RV 口徑 | synth 445.8% | **未改善** |
| Z70 | cwd 問題 | 本次仍是 `/home/ojy` | **未修** |
| 預測帳本 | 前卡沒寫 | — | 沒有帳本 id |

**回報 user（Z64''''，延續前卡）**

- PW 連三場是 125→110→120 ⇒ 「破 PW＝超賣、買凸性不放空」讀法的檢驗錨在這段期間**根本不存在**。
- 前卡提的「PW 連 2 場不變才有檢驗錨」條件，這次實際派上用場：如果用 110 當錨，就會得出錯誤的距離判斷。

**證偽點／限制**

1. **工具缺失（Z70'，連 2 張卡）**：kit 和 ledger 都沒跑成 ⇒ 沒有 catalysts 表、同 moneyness IV、IV 隱含機率。AVGO／MU 的隱含波幅是 11-25 的舊值。
2. **ladder 斷檔（Z72）**：11-25、11-27 都沒有 ladder ⇒ PW 換檔和 FP 包裹的開平倉軸全部無法驗證。
3. **半日盤**：11/27 只交易到 13:00 ET、正股量 9.51M ⇒ +4.74% 和 DT 各欄的單場跳動，代表性都低於正常場次。
4. **PW 120、KG 140 都只有 1 場**：下一份 DT 若再改，本卡的距離表要整張重算（Y74、Y75）。
5. **RV 污染**讓 scan 的 /vol 綜合評分整個作廢。

### 來源

- **DT**：
  - `spotgamma_report/auto/data_table/SPX_data-table_2026-11-30.csv` L2（欄名）、L4139；`.csv.meta.json`（sg_quote_date 2026-11-27，fetched 2026-11-30T21:01:37+08:00）。
  - `SPX_data-table_2026-11-27.csv` L4127（sg_quote_date 2026-11-25）；`11-28` L4127（同 11-25）；`11-29` L4139（同 11-27）。
  - 11/20-11/24 列轉引前卡 S_1_2_2。
- **scan**：`log_gen_by_roma/scan_section/30-11-2026_SOXX_scan_result.md`（21:05:07 TPE，v7.48；L3-5、L10-28、L34-94、L105-121、L146-169、L176-214、L221-262、L270-301）。
- **FP**：`spotgamma_report/auto/flowpatrol/flowpatrol_2026_11_30.log`（parsed 2026-11-30T17:17:52，session 11/27；L6、L10、L45-61、L80-84、L118-121、L171-189、L235-253、L267、L286-298）。SOXX 0 命中。
- **FN**：`log_gen_by_roma/founders_digest/27-11-2026_founders_PM.md`（L10-28、L32-52）；`29-11-2026_sg_weekly.md`（L13-63）。
- **ladder**：`strike_ladder/SOXX/` 最新是 `SOXX_ladder_2026-11-24.*`；11-25、11-27 沒有檔。
- **kit／ledger**：`python3 bin/strategy_card_kit.py catalysts SOXX --until 2026-12-24 --peers NVDA,AVGO,TSM,MU,AMD --extra "2026-12-09:FOMC"` 失敗（`can't open file '/home/ojy/bin/strategy_card_kit.py'`）；ledger 沒有執行。
- **外部**：這次沒用 WebSearch。歸因只用 FN／SG Weekly 的描述層。
- **前卡**：`ls_strategy/nov_2026/26-11-2026_SOXX_AUTO_strategy.md` S_1（轉引：雙殺 Bear $116、11/20-11/24 DT 列、AVGO／MU 事件隱含波幅、mgrid prev）。前卡清單用 Glob `ls_strategy/**/*_SOXX_*strategy*.md` 掃過子目錄，共 41 張，最新是 26-11。
