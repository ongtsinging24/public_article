> 🔒 分享版：已移除個人持倉／部位／保護與帳戶資訊（shareana rule3）。

# SOXX 策略卡（自動，FP 落地後 TREND2+TREND）

## S_1｜AUTO SOXX TREND2+TREND 21:24｜SOXX 11/25 收 127.98（-0.50%），盤中振幅 837bps 後收復；DT 的 PW 從 125 跳到 110（只有 1 場、暫不入框架），KG 130 連 2 場。IVR 0.953、SkewR 0.116，保護仍不便宜；kit／ledger 這次沒跑成，預測帳本不寫

### S_1_1｜TL;DR

> **as-of**：2026-11-26 21:24 台北＝11/26（週四）08:24 ET，**感恩節休市**。**最新真收盤是 11/25（週三）**；下一場是 11/27 半日盤（FN PM L13-14）。
>
> 本次讀到的檔：
> - DT：`SPX_data-table_2026-11-26.csv` L4127（meta sg_quote_date 2026-11-25，fetched 11-26 21:01 TPE）
> - scan：`26-11-2026_SOXX_scan_result.md`（21:05:23，v7.44，三源 td 都是 11-25）
> - FP：`flowpatrol_2026_11_26.log`（session 11/25）
> - FN：`25-11-2026_founders_PM.md`
> - ladder meta：`SOXX_ladder_2026-11-24.meta.json`
> - 🔴 **`strategy_card_kit.py`、`forecast_ledger.py` 這次都沒跑成**：shell cwd 停在 `/home/ojy`，相對路徑找不到檔，換路徑寫法又需要授權。所以本卡**沒有** catalysts 表、mgrid、IV 隱含機率。

**1. 價格**
- 11/25 收 **127.98**：DT Previous Close，scan L39 相同；FP 1dR **-0.50%**（L194）。
- 盤中振幅很大：FN PM L54 寫「SOXX 837 bps intraday range」，大約是 QQQ 的 2 倍。

**2. 結構（DT 11/25 場次）**
- **PW 125 → 110**：只有 1 場，依牆位持續性規則**不入框架**；同時 125 已不在 DT 的 PW 欄。
- **KG 130 連 2 場**（11/24、11/25），前卡的 Y61''' 成立。
- **KD 155 → 131**。HW 153.33、CW 155 沒動。

**3. Vol**
- IV 69.68 → **71.9**，IVR 0.905 → **0.953**。
- SkewR 0.136 → **0.116** ⇒ put 相對貴的程度又加深。結論：**保護不便宜**。

**4. FP**
- SOXX 上了 largest_premium 和 unusual 兩段。
- 主體是 **Dec24 包裹 9702**：131C bto 10,001／100P sto 10,012，看起來像風險逆轉（risk reversal）。
- prem 兩腳的量級都不能引用：100P 被 guard 標成名目金額；131C 換算每股 $49.6，也不合理。
- 包裹單的開平倉軸不判。

**5. 估值（scan L86-95）**
- 價格低於等待區 $135 下緣 **5.2%**，也低於 Bear $140（+9.4%）。
- FW_PE **13.7x**；籃子 NTM EPS 漂移 +1.5%。⇒ 估值變便宜仍然**全部來自價格**。

**7. 策略**
- SOXX 卡維持保護選項 0；左尾缺口在 TSM／QQQ 卡處理。
- **新增事件**（FN PM L50）：12/3 Jensen Huang 作證、12/4 NFP，接著是 12/9 FOMC 加 AVGO 財報。

**8. 預測帳本：不寫**
- 這次沒拿到 IV 基準（ledger 沒跑）。
- 我方也沒有可以偏離 IV 的獨立依據。

**縮寫表**

| 縮寫 | 全稱 |
|---|---|
| PW / CW / HW / KG / KD | Put Wall / Call Wall / Hedge Wall / Key Gamma Strike / Key Delta Strike |
| DR / GR / IVR / SkewR / GarchR | Delta Ratio / Gamma Ratio / IV Rank / Skew Rank（高 = call 相對貴，低 = put 相對貴）/ Garch Rank |
| DT | SG data_table |
| FP / FN | FlowPatrol / Founder's Note |
| LVP / HVP | synth 最正 gamma 價位 / 最負 gamma 價位 |
| BePS | Bear Put Spread |
| bto / sto / btc / stc | 買進開倉 / 賣出開倉 / 買進平倉 / 賣出平倉 |
| RV / VRP | Realized Vol / IV - RV |
| NE | 近月到期（Next Expiry） |
| NFP / FOMC / PCE | 非農就業 / 聯準會利率決策會議 / 個人消費支出物價指數 |
| NTM / FW_PE | 未來 12 個月 / 前瞻本益比 |
| OI / ΔOI | 未平倉量 / 未平倉變化 |
| ATR / ADX | 平均真實波幅 / 平均趨向指標 |
| OAS | 信用利差（Option-Adjusted Spread） |
| DPI | Dark Pool Index（只作資訊欄） |
| mgrid | strategy_card_kit moneyness 輸出的同 moneyness IV 格 |
| AMC | 盤後公布（After Market Close） |

### S_1_2｜TREND2：跨日框架

**S_1_2_1｜資料新鮮度**

- **DT 11-26**：meta `sg_quote_date 2026-11-25`、fetched 2026-11-26T21:01:50+08:00。L4127 的 Previous Close 127.98 ⇒ **11/25 場次**。Current Price 127.1 是休市日的值，不採用。
- **scan**：L5 的 v4、synth、dt 三源 td 都是 2026-11-25 ⇒ **三源同步**。
- **scan 水位分歧**：synth LVP $92 vs V4 PW $110，分歧 16.7%（L24）。台上水位以 V4 為準。
- **FP**：session_date 2026-11-25（L6）；data_quality OK，有 prem_implausible×1，就是 SOXX（L10、L13）。
- 🔴 **RV 污染（Z39）沒有改善**：DT 1M RV 4.2514；scan synth RV **444.2%**，VRP -372.3pt（L224-225）。
  - ⇒ /vol 的「premium 明顯便宜，偏向買方」（L226）、+1/5 綜合評分（L251）、GARCH-IV +102.7pt（L235）**一律作廢**。

**S_1_2_2｜DT 逐場次**

11/20-11/24 列沿用前卡 S_1_2_2；11/25 讀自 DT 11-26 L4127。

| 場次（Prev Close） | KG | KD | HW | CW | PW | P/C OI | GR | DR | IV | IVR | GarchR | SkewR | NE Skew / Skew |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 11/20（123.38） | 130 | 91.67 | 153.33 | 155 | 125 | 1.1543 | 0.5768 | -0.2075 | 74.08 | 1.000 | 0.2377 | 0.112 | -0.192 / -0.197 |
| 11/23（140.21） | 145 | 155 | 153.33 | 155 | 125 | 1.1817 | 0.7348 | -0.4627 | 62.79 | 0.7552 | 0.2284 | 0.076 | -0.157 / -0.218 |
| 11/24（128.62） | 130 | 155 | 153.33 | 155 | 125 | 1.1663 | 0.5422 | -0.2697 | 69.68 | 0.9046 | 0.2093 | 0.136 | -0.154 / -0.175 |
| **11/25（127.98）** | **130** | **131** | 153.33 | 155 | **110** | **1.1167** | **0.5657** | **-0.2728** | **71.9** | **0.9527** | **0.1756** | **0.116** | **-0.152 / -0.190** |

11/25 場次的其他欄（DT 11-26 L4127；括號內是 11/24 值）：
- **Gamma**：Call -81.98M（-79.54M）、Put -144.92M（-146.70M）。NE Gamma 0.0667，NE Delta 0.0211。
- **其他**：52W 高 218.65、低 90.92。TGE／TDE 2027-01-16／2028-01-22（仍晚一天）。Options Implied Move 5.808 是日 σ，不是事件 IM。DPI 45.87 只作資訊欄。

**S_1_2_3｜scan 關鍵欄（`26-11-2026_SOXX_scan_result.md`）**

| 項 | 值 | 讀法 |
|---|---|---|
| /bias | -1/10，中性（L34） | 沒有經過前瞻驗證，不採用 |
| 市場背景 | GEX(MO)：QQQ **-880M**（前卡 -605M）、SPY -1,085M（前卡 -1,152M）、NDX -4M（L10-12） | QQQ 負 GEX 再擴大；屬同日溫度計 |
| 債／信用 | MOVE 97.54、VVIX 115.38、「債市 all-clear」（L16）；HY OAS **372**（Δ5 +29，p95），as-of 11-24（L18） | 資訊欄。比前卡的 363（as-of 11-23）**擴大** |
| 資金市場 | SOFR-IORB 連 4 日 >0，最新 +4bp（L20） | 同日溫度計，不當方向訊號 |
| Layer 0 | 低於等待區下緣 -5.2%；Bear $140（+9.4%）／Base $177（+38.3%）／Bull $234；「跌破 Bear，框架可能失效」（L86-95） | 見 S_1_2_4 |
| 進場時機 | 3/4；(4)「2 日站穩 V4 PW」✅（L158-170） | 這一項是因為 PW 跳到 110 才變成「連續站穩 10 日」⇒ **換檔假象，不採用** |
| /levels（中心 127.98） | 週 1σ **$114.98-140.98**；月 1σ $101.34-154.62；週 2σ $101.98／$153.98（L197-203） | 只作描述 |
| IV 結構 | NE 25Δ 72.7%／95Δ 100.5%，Skew +27.8pt；年化 Skew +34.4pt；IV Slope **-0.65**，倒掛比前卡的 -1.52 緩和（L208-209、L242） | 近月 IV 仍高於遠月 |
| VP | POC 170.43；VAL 151.62；VWAP(week) 127.42，現價略高於它（L213-215） | 只作描述 |
| /gex | ATM Net GEX -$0.01B；翻正臨界退到 CW $155，距離 -21.11%（L266、L275-276）；Dealer 近 5 日 -0.17B → -0.35B（L291） | 負 gamma 制度延續 |
| Pin | CW 155 強度 43、PW 110 強度 41，「可達性低」（L281-287） | 只作描述 |
| 水位建議 | ATR 停損 **$108.0**（ATR 7.8%×2，L155）；PW-1.5% = $108.3（L154） | 165C 是有限風險，不適用停損 |
| /positioning | synth LPu 125 → **160**、LCa 155、LVP 168 → **92**（L106-107）；Delta Notional -579M$（L122）；Large Put OI ≈$130，已在現價上方（L168） | synth 欄位跳動大，只作描述 |

**S_1_2_4｜判讀**

- **PW 125 → 110，換檔第 1 場**
  - 125 連續 3 場（11/20-11/24）之後，這一場改報 110。依 [[feedback_wall_levels_ssot_sg_data_table]]，**110 要再一場才入框架**。
  - 125 也失去了 PW 身分 ⇒ 前卡「PW 125 第 3 場」的框架**降為歷史描述**。
  - 現價離 110 是 +16.3%，離 125 是 +2.4%。依 runbook (d) 與 [[project_gamma_sign_flip_sr_falsified]]，**兩個價位都不能宣稱是支撐**。
  - 可能原因（未驗證）：11/25 盤中下探時，125 附近的 put 被平倉或被移倉到更低的 strike。要用 ladder 11-25 的 ΔOI 驗證（Z68）。
- **KG 130 連 2 場**，停止單場跳動，但只有 2 場，暫列觀察。KD 155 → 131 是單場變化，不入框架。
- **Vol 續升**
  - IVR 0.953 接近頂格；SkewR 0.116 是近一年最低的 ~12% ⇒ 絕對 vol 和 put 相對價**兩頭都貴**（[[feedback_skew_rank_direction_high_means_call_expensive]]）。
  - FN PM L36 說 VIX 從 38 掉到 28。但 SOXX 的 DT IV 在**收盤口徑**仍上升 ⇒ 半導體的 vol 沒有跟著指數回落。
- **P/C OI 1.1663 → 1.1167**，scan 窗口 -17.1%（L54-55）
  - 依 [[feedback_ratio_field_direction_needs_leg_split]]：put gamma 絕對值 -1.2%、call gamma 絕對值 +3.1%，兩邊都是小幅變動。
  - 沒有 ΔOI 就分不出開平倉 ⇒ **不判方向**。
- **估值**：價格比前卡再低 0.5%，EPS 沒動 ⇒ 判讀同前卡。thesis 失效線仍是「真 Bear 雙殺 $116」（轉引前卡）。

### S_1_3｜TREND：即時／事件層

**S_1_3_1｜價格路徑**

| 場次 | 收盤 | 日變動 | 來源 |
|---|---|---|---|
| 11/20 | 123.38 | -10.60% | 前卡 |
| 11/23 | 140.21 | +13.64% | 前卡 |
| 11/24 | 128.62 | -8.27% | 前卡（DT 11-25 L4129） |
| **11/25** | **127.98** | **-0.50%** | DT 11-26 L4127；scan L39；FP 1dR -0.50%（L194） |
| 11/26 | 休市 | — | FN PM L13 |

- 5 日報酬 **-9.77%**（FP 5dR，L194）。
- 盤中路徑：FN PM L54 說振幅 837 bps，券商 10:44 ET 快照 S=119.43。兩者都指向「盤中深跌後收復」，但盤中低點沒有用第二來源核實。依 [[feedback_us_close_price_only_after_0400_tpe]]，**觸發表一律用真收盤**。
- **同場同業**（FP 1dR，L108-119）：NVDA -3.91%、MU -4.53%、SMH -1.20%。SOXX 收得比 NVDA、MU 都好。
- **宏觀背景**（FN PM L34-36；SG 敘事，只作背景）：
  - SPX -0.3%，盤中 330 bps 反轉，7,000 gamma 位守住。
  - 10Y 殖利率連 8 天下降，收 4.87%。
  - 依 [[project_rate_beta_regime_no_forward_power]]，殖利率只是同日溫度計。

**S_1_3_2｜FP `flowpatrol_2026_11_26.log`（session 11/25）**

- **SOXX 上榜（largest_premium L194-196；unusual L255-256）**

  | 腿 | 四欄 | prem | dir | oi= | spread |
  |---|---|---|---|---|---|
  | Dec24'26 131C | bto 10,001 | $49.58M | BUY(prem) | 10,002 ⚠pkg | 9702 |
  | Dec24'26 100P | bto 56／sto 10,012 | -$31.90M ⚠名目? | SELL(prem) ⚠源自名目? | 10,871 ⚠pkg | 9702 |
  | Jan21'28 160C | — | -$48.61M | SELL(prem) | 5,486 | 無 |

  - 🔴 **量級不能引用**
    - 100P：guard 判名目。
    - 131C：$49.58M ÷ (10,001×100) ≈ **$49.6／股**。現價 127.98、價外的 Dec24 131C 不可能值這麼多 ⇒ guard **漏標**，同樣疑為名目或含正股腳。
    - Jan28 160C：$48.61M ÷ (5,486×100) ≈ $88.6／股，同理不合理。
  - **開平倉軸不判**：包裹單的 bto／sto 會反號，oi= 是整包值（[[feedback_fp_greek_is_buyside_btosto_unreliable]]、[[feedback_fp_spread_label_leg_check]]）。dir 只靠 prem 判，證據等級低於 greek。
  - SOXX 沒有上 p9（L259-264），也不在 heavy_daytrade（L278-298）⇒ p9 C/P 軸規則不適用（[[project_fp_p9_extreme_greek_forward_return]]）。
- **同業背景**（各自的卡處理，這裡只描述）
  - **SMH**：Jan15'27 350P BUY(greek) v$ +856,647（bto 13,353）／Feb19'27 350P SELL(greek) v$ -838,524，同一個 spread 8865（L92、L118-119、L168-169）。
    - ⇒ 形態是 350P **從 Feb 移到 Jan 的日曆換倉**；前卡記錄 11/24 的 BePS 350/300 是 Feb19。
    - 這不是新增保護總量的證據，開平倉要等 OI。
  - **NVDA**：Jan15'27 170C BUY(greek)，d$ 290.20M、oi=165,924（L113）；Feb19'27 165/215C 包裹、175/240C 包裹（L114-117）；Jun17'27 140P/100P 包裹 v$ 一賣一買（L166-167）。
  - **MU**：Feb19'27 650/850C 與 730/1050C 兩組包裹（L108-111）。
  - **板塊**（L268）：Technology d$ +439.7M（80th）。
  - SG 敘事 L41、L47：「traders unwound short hedges」、SPY 的 delta 變化主要來自平倉短天期 put。**只作背景**。
- **讀法（描述）**
  - 11/24 半導體 ETF 買方側出現的是長天期 put 結構；11/25 換成 SOXX 偏多的風險逆轉包裹、SMH put 日曆換倉、NVDA 大量 call 結構。
  - 和 FN「dip buyers stepped in」（L34）同向。但全部是包裹單、開平倉軸都不可判 ⇒ **不構成方向論據**。

**S_1_3_3｜事件層**

kit catalysts 這次沒跑成。下表是 FN PM 加上前卡 kit 輸出的轉引；🔴 **下一張卡必須重跑 kit**。

| 日期（ET） | 事件 | 來源 | 備註 |
|---|---|---|---|
| 11/26 | 感恩節休市 | FN PM L13 | — |
| 11/27 | 半日盤 | FN PM L14 | 流動性薄 |
| **12/03** | **Jensen Huang 作證** | FN PM L50 | SG：SPX 12/3、12/4 到期的 IV 各升約 2 vol 點；「key risk event for NVDA and broader market」 |
| **12/04** | **NFP** | FN PM L50 | — |
| 12/09 | FOMC＋AVGO 財報 AMC（反應場次 12/10） | FN PM L15；AVGO 轉引前卡 kit（11-25 取數，隱含 ±12.1%） | 雙事件疊加 |
| 12/17 | MU 財報 AMC（反應場次 12/18＝Dec18 到期日） | 轉引前卡 kit（隱含 ±16.9%） | 真 Bear 情境的直接檢驗點 |
| 12/24 | SOXX Dec24 到期（FP 包裹 7915、9702 所在） | FP L194-195 | 只作描述 |

- **PCE 11/25 已落地**：FN PM 沒有單獨描述 PCE 的影響。當日 SPX 盤中反轉、收 -0.3%，SOXX 收 -0.50% ⇒ **事件歸因只到描述層**。
- **SG 敘事（背景，不當論據）**：FN PM L19 延續「use rallies … to add downside protection for end of Dec/Jan」。
- **AI-capex 偏空訊號降權規則：不啟用**。QQQ GEX 再轉更負，宏觀端沒有明確的「無壓」狀態。

### S_1_5｜前卡回檢

回檢對象：[[25-11-2026_SOXX_AUTO_strategy]] S_1；三分類；as-of 真收盤 11/25 = 127.98。

| ID／宣稱 | 條件 | 現況 | 判 |
|---|---|---|---|
| Y12''''''''''' | SkewR ≥0.90 | 0.116 | 未觸發 |
| **Y64''** | 收盤 <125 連 2 場 | 127.98 | 未觸發（盤中可能跌破，但條件用收盤） |
| **Y66'** | 下一份 DT 的 PW 仍是 125 | **110** | **證偽**：PW 換檔 |
| **Y61'''** | 下一份 DT 的 KG 仍是 130 | 130 | **成立**（第 2 場） |
| Y69 | 收盤 >135 | 127.98 | 未觸發 |
| Y55''''''／Y50'''''''／Y49''''''''／Y52''''''' | >140／>150／>153.33／>155 | 127.98 | 未觸發 |
| Y36''''''' | 收盤 <120 | 127.98 | 未觸發（盤中快照 119.43 有沒有真的碰到沒有核實） |
| Y65'' | 收盤 <115.93 | 127.98 | 未觸發 |
| Y58''''／Y53''''''' | <116／<108.7 | 127.98 | **未檢驗**（收盤沒有走到） |
| Y68' | PCE 11/25 | 已落地；SOXX -0.50%、SPX -0.3% | 描述，不評分 |
| Y70／Y62'' | 12/09、12/17 事件 | 還沒到 | 未檢驗 |
| Z66 | Dec24 120P ΔOI（ladder 11-24 減 11-23） | gz 已落地，這次讀不了 | **未檢驗** ☐ |
| Z63''／Y63'' | Dec18 125P、150P ΔOI；HW 拆股前合約 | 沒讀 | **未檢驗** ☐ |
| 前卡「保護不便宜（IVR 高＋SkewR 低）」 | — | IVR 0.953、SkewR 0.116 | **成立**（兩項都更極端） |
| 前卡「Vol 再升」 | — | IV 69.68 → 71.9 | **成立**（描述性） |
| 前卡「HY OAS 收窄」 | — | 372（as-of 11-24）> 363 | **證偽**（又擴大） |
| 前卡「不追空」 | 行動 | 11/25 -0.50%；盤中深跌後收復 | 行動，不評分。as-of 來看，沒追空的一方沒受傷 |
| 前卡「不追多」 | 行動 | 11/25 -0.50% | 行動，不評分 |
| Z39''''' | RV 口徑 | synth 444.2% | **未改善** |
| 預測帳本 | 前卡沒寫 | — | 沒有帳本 id |

**回報 user（Z64'''，延續前卡）**

- PW 從 125 換到 110 ⇒ 「破 PW＝超賣、買凸性不放空」讀法的檢驗錨要跟著移動。現價離新的 PW 有 16.3%，**近期很難有乾淨的檢驗**。
- 11/25 盤中可能跌穿過 125 又收回來（只有快照，未核實），但當天有 PCE、又在假期前 ⇒ 屬於事件污染樣本，**不算數**。

**證偽點／限制**

1. **工具缺失（Z70）**：kit 和 ledger 都沒跑成 ⇒ 本卡沒有 catalysts 表、同 moneyness IV、IV 隱含機率。事件表靠 FN 加前卡轉引；AVGO／MU 的隱含波幅是 11-25 的舊值。
3. **FP 量級**：SOXX 三列的 prem 量級全部不能引用（Z71）；開平倉軸要等 ladder ΔOI（Z68、Z69）。
4. **PW 110 只有 1 場**：如果下一場 DT 回到 125，本卡的「換檔」敘述就作廢（Y72）。
5. **RV 污染**讓 scan 的 /vol 綜合評分整個作廢。

### 來源

- **DT**：`spotgamma_report/auto/data_table/SPX_data-table_2026-11-26.csv` L2（欄名）、L4127；`.csv.meta.json`（sg_quote_date 2026-11-25，fetched 2026-11-26T21:01:50+08:00）。11/20-11/24 列轉引前卡 S_1_2_2。
- **scan**：`log_gen_by_roma/scan_section/26-11-2026_SOXX_scan_result.md`（21:05:23 TPE，v7.44；L3-5、L10-28、L34-59、L86-95、L106-122、L147-170、L177-215、L222-251、L266-296）。
- **FP**：`spotgamma_report/auto/flowpatrol/flowpatrol_2026_11_26.log`（parsed 2026-11-26T21:01:28，session 11/25；L6、L10、L13、L41-47、L77-119、L151-169、L176-196、L255-256、L259-298）。
- **FN**：`log_gen_by_roma/founders_digest/25-11-2026_founders_PM.md`（L10-19、L34-58）。
- **ladder meta**：`strike_ladder/SOXX/SOXX_ladder_2026-11-24.meta.json`（oi_asof 2026-11-24，spot 127.98，fetched 2026-11-25 19:07 ET，volpos_oi0 5.9%，h4_same_pct 28.7%；gz 本體沒有讀）。
- **kit／ledger**：`python3 bin/strategy_card_kit.py catalysts SOXX --until 2026-12-24 --peers NVDA,AVGO,TSM,MU,AMD --extra "2026-12-09:FOMC"` 失敗（`can't open file '/home/ojy/bin/strategy_card_kit.py'`）；ledger 沒有執行。
- **外部**：這次沒用 WebSearch。歸因只用 FN 的描述層。
- **前卡**：`ls_strategy/25-11-2026_SOXX_AUTO_strategy.md` S_1（轉引：雙殺 Bear $116、11/20-11/24 DT 列、AVGO／MU 事件隱含波幅、mgrid prev）。前卡清單用 Glob `ls_strategy/**/*_SOXX_*strategy.md` 掃過子目錄，共 40 張。
