> 🔒 分享版：已移除個人持倉／部位／保護與帳戶資訊（shareana rule3）。

# NVDA 策略卡（自動，FP 落地後 TREND2+TREND）

## S_1｜AUTO NVDA TREND2+TREND 22:15｜12/17 收 137.97（+12.12%），FP 顯示當天 74% 是平倉，屬平倉型反彈而非新開多

> **資料 as-of**：2026-12-18 22:15 GMT+8（09:15 ET），美股**盤前**，沒有盤中價；今天是季度 OPEX。
> - **最後一個真收盤**：12/17 **$137.97**，來源是 DT `SPX_data-table_2026-12-18.csv` 第 3057 行的 Previous Close（meta `api_trade_date=2026-12-17`）。
> - **口徑差**：scan 與 kit 用 yfinance 快取 $137.77（前收 12/17），比 DT 低 0.14%。本卡以 DT 137.97 為準，kit 輸出照原樣標 137.77。
> - **scan**：`18-12-2026_NVDA_scan_result.md`（22:05:34），`v4/synth/dt td=2026-12-17`，v7.59。
> - **FP**：`flowpatrol_2026_12_18.log`，parsed 2026-12-18T22:01:25，session_date 12/17（age=1td），`data_quality: OK (prem_implausible×19)`。被標記的是 XSP，NVDA 沒被標。
> - **kit／ledger**：catalysts、moneyness、`forecast_ledger.py implied` 都在 09:15～09:16 ET **盤前**取數。
>
> **前卡**：用 find 掃過 `ls_strategy/` 和各年月子目錄。最新 AUTO 卡是 [[17-12-2026_NVDA_AUTO_strategy]] S_1（as-of 12/16 收 123.06），最新人工卡是 [[23-11-2026_NVDA_strategy]]。前卡到本卡隔 1 個場次。沿用觸發表前已在 S_1_4_1 重驗體質。

### S_1_1｜TL;DR

1. **價格（DT）**
   - 12/16 收 123.06，12/17 收 **137.97**（+12.12%，FP 的 1dR 欄同為 12.12%）。
   - 12/17 股票量 156.5M，是近 4 場最大。
   - 從 12/01 的 156.63（前卡）起算，累計 -11.91%。52 週低仍是 118.25。
2. **判讀：平倉型反彈，不是新開多**
   - FP 12/17 的 NVDA 大額列幾乎全是平倉：Jan'27 170C stc 66,977、Jan'27 125C stc 15,519、Jun'27 90P stc 19,987。
   - symbol 級 d$ **-935.9M（第 2 百分位）**，`tot_oi_chg` -39,185；FP 摘要寫「74% position closing」。
   - 多方 call 與避險 put 同一天了結，是兩邊去槓桿，不是新的方向性開倉。
3. **結構（DT）**
   - PW 120 連 10 場，CW 200 連 12 場。
   - HW 125 只撐了 2 場就變 **130**（1 場）；KG 130 變 135；KD 從 80 跳到 135（1 場）。這三欄都跟著價格動，本卡只描述。
4. **vol（DT）**
   - 1M IV 62.20% 降到 **56.63%**，IVR 0.767 降到 **0.6405**。
   - SkewR 0.360 升到 **0.616**，從 put 相對貴翻成 call 相對貴。
   - 1M RV 130.50%，20 日 VRP -73.9pt。
5. **保護沒有變便宜**
   - 同 moneyness 的 Jan15 put 側 IV 對 12/15 卡只變 +0.1 到 +0.9pp（盤前鏈）。
   - DT 的 IVR 下降是 ATM 水準回落，不是左尾變便宜。
6. **估值**：NTM EPS $15.88 不變，FW_PE 8.7x，等待區 $356–$432，仍標 model breach（scan）。R 腳未完成。
7. **事件**：12/17 大漲的二手報導成因是 Anthropic 洽談約 $17B 債務融資買 NVDA 晶片、Lutnick 國會作證、大盤反彈（S_1_3_2）。融資還在洽談，屬融資型需求。
   - 收盤站上 VAL **154.63** 才改讀價格結構。
   - 收破週 1σ 下緣 **126.68** 視為反彈失敗，回到 X 腳觀察。
9. **預測帳本：不寫**。我方說不出偏離 IV 的依據（S_1_4_3）。

**縮寫**

| 縮寫 | 全名（說明） |
|---|---|
| DT | SG data_table（牆位 SSOT） |
| v4／synth | SG history_v4／synth_oi 落地檔 |
| FP | flowpatrol（SG 期權流向日報） |
| PW／CW／HW／KG／KD | Put Wall／Call Wall／Hedge Wall／Key Gamma Strike／Key Delta Strike |
| LVP／HVP | synth 最正 gamma 價位／synth 最負 gamma 價位 |
| DR／GR | Delta Ratio／Gamma Ratio |
| IVR／SkewR／GarchR | IV Rank／Skew Rank（高＝call 貴，低＝put 貴）／Garch Rank |
| RV／VRP | 實現波動／IV - RV |
| IM | Options Implied Move（SG 欄位，日 σ，不是財報 IM） |
| ADX／ATR | Average Directional Index／Average True Range |
| FW_PE／NTM | 前瞻本益比／Next Twelve Months（未來 12 個月） |
| bto／sto／btc／stc | 買進開倉／賣出開倉／買進平倉（空方回補）／賣出平倉（多方了結） |
| d$／g$／v$ | FP 的 delta／gamma／vega 金額欄 |
| ΔOI | 未平倉量的跨日變化 |
| DTE | Days To Expiration（距到期天數） |
| OPEX／ER | 選擇權到期日（12/18 是季度三巫）／財報 |
| W／X／R／A | 觸發表腳名：等待／破位／重估／再進場 |
| kit／mgrid | `bin/strategy_card_kit.py`／kit 輸出的同 moneyness IV 格線 |
| 10-Q | 美國上市公司季報（SEC 申報） |

### S_1_2｜TREND2：跨日框架

**DT 結構表**（12/14 及更早見前卡）

| session | 收盤 | 1d | KG | KD | HW | CW | PW | 1M IV | 1M RV | VRP | IVR | GarchR | SkewR | P/C OI | GR | DR | IM | 來源 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 12/15 | 119.22 | -3.56% | 120 | 80 | 125 | 200 | 120 | 60.93% | 125.21% | -64.3 | 0.739 | 0.163 | 0.228 | 0.756 | 0.874 | -0.341 | 4.59 | DT 12-16 第 3155 行 |
| 12/16 | 123.06 | +3.22% | 130 | 80 | 125 | 200 | 120 | 62.20% | 123.04% | -60.8 | 0.767 | 0.140 | 0.360 | 0.747 | 0.980 | -0.420 | 4.83 | DT 12-17 第 3044 行 |
| **12/17** | **137.97** | **+12.12%** | **135** | **135** | **130** | 200 | 120 | **56.63%** | **130.50%** | **-73.9** | **0.6405** | **0.3253** | **0.616** | 0.752 | **1.174** | **-0.784** | 4.93 | DT 12-18 第 3057 行 |

12/17 其他欄位（DT 12-18 第 3057 行）：
- 股票量 156,482,665；Call／Put Volume 3,552,235／2,293,663。
- Next Exp Gamma 0.2947。
- Top Gamma Exp 從 2027-01-15 變成 **2026-12-18**；Top Delta Exp 仍是 2029-01-19。

- **(1) 牆位持續性**（[[feedback_wall_levels_ssot_sg_data_table]]）
  - **PW 120 連 10 場**（12/04～12/17），現價在上方 15.0%。
  - **CW 200 連 12 場**，scan 仍標「距離失效」（現價上方 44.96%，12.6σ 日）。
  - **HW 125 → 130**：125 只出現 2 場，沒撐到前卡要看的 3 場；130 是第 1 場。
  - KG 130 → 135、KD 80 → 135，都是單場跳動，跟著價格走（[[feedback_monotone_column_may_be_a_function_of_another]]）。KD 80 之前連續多場，這次跳動要等下一場確認。
  - Top Gamma Exp 變成 12/18 是 OPEX 當日的機械結果。scan 也標了 synth 與 DT 兩源對主力到期日的認定不同，不當成單一事實。
- **(2) vol 狀態**
  - 1M IV 一場掉 5.57pt，IVR 掉 0.127。scan 的 IV Pctile 仍在 92%。
  - **SkewR 0.616**：從 put 相對貴翻成 call 相對貴，只有 1 場。
  - 近月 25Δ／95Δ IV 是 81.3%／94.7%，skew +13.4pt（scan /levels）。這是今天到期的合約，OPEX 後失效。
  - IV Slope（NE 45）是 -2.02，backwardation 比前卡的 -1.88 更深。scan 說明這不是財報型（ER 2027-02-24），不推賣 straddle。
  - VRP：DT 20 日 -73.9pt；scan synth 口徑 -76.6pt。前卡提的 10 日窗口本次 scan 沒印，窗長翻面的問題未重驗 [未核]。
  - GarchR 0.3253。Garch 族訊號已證偽（[[project_garch_tier_persistence_zero_increment]]），不當依據。
- **(3) 價格結構（scan 18-12，12/17 場次）**
  - ADX 43.23，仍是空方主導的趨勢環境。一天 +12% 沒改變這個標籤。
  - VP：POC 219.59、VAH 242.98、VAL **154.63**。現價仍在價值區下緣之下，scan 標「破位」。
  - 週 VWAP 126.79，現價在它上方。
  - Bollinger %b 0.47，bandwidth 在近 126 日的第 89 分位。
  - /bias 結構評分 +2/10，scan 自己標「未經前瞻驗證，不作方向依據」。
- **(4) synth 布局（scan /positioning）**
  - DR 的 Call Δ 在窗口內換號（-732.3M → +1144.3M），abs 比值不可比，**DR 不判**。
  - P/C OI 均值 0.844 → 0.771（-8.6%），不分買賣方。
  - Act：12/16 是 0.07，12/17 是 0.06。
  - synth HVP 174 和 V4 CW 200 分歧 13.0%；LVP 雙峰跳動，scan 不判遷移。
- **(5) IM 區間**（scan /levels，中心用 yfinance 137.77，IM 4.93 日 σ）
  - 日 1σ：132.81～142.73。
  - 週 1σ：**126.68～148.86**。
  - 月 1σ：115.05～160.49。
  - 週 2σ 警戒：115.59／159.95。
  - Layer 0「超跌區，分批佈局」：model breach，屬於 R 腳。
  - /vol「premium 明顯便宜，偏向買方」：依據是 20 日 RV 130.5%，其中包含 12/17 這根 +12%；前卡已記錄窗長一換就翻面。
  - /gex「PIN：正 gamma，波動壓縮」：scan 自己寫 Γ 符號標籤增量資訊約為 0，HW 代理方向判定只有 65%。

### S_1_3｜TREND：即時層和事件層

**S_1_3_1｜FP（12/17 session）**

dir= 是買方側判決，只能定買賣軸。開平倉要靠 ΔOI 確認（[[feedback_open_close_axis_needs_delta_oi]]）。本輪沒核 ladder：`strike_ladder/` 沒有 NVDA 目錄 [未核]。

| 合約 | 內容 | dir | 讀法 |
|---|---|---|---|
| Jan'27 125C | stc 15,519、btc 658；tot_prem $39.46M | SELL(prem) | 價內 call 了結 |
| **Jun'27 90P** | stc 19,987、btc 970；tot_prem $33.09M | SELL(prem) | put 多方了結，是保護拿掉，不是賣 put 看多（[[feedback_put_closing_not_bullish_split_btc_stc]]） |
| Jun'27 170C | sto 5,951、stc 2,537；tot_prem $29.56M | SELL(prem) | 遠月 call 賣方為主 |
| Jan'27 185P（spread 6732） | bto 5,108、btc 320；buy_prem $26.42M | BUY(prem) | 深價內 put，另一腳沒出現在表上，**不推方向** |
| Dec18 125C／150C（spread 6431） | 125C stc 11,077、btc 8,407；150C bto 11,176、sto 8,835（tot_prem 只有 $655,150） | SELL／BUY(prem) | DTE 1，屬機械性換腳，150C 規模無意義 |
| symbol 級 | sig_position d$ **-935.9M（第 2 百分位）**、g$ -25.5M（第 21）、v$ -1.9M（第 5）；heavy_daytrade tot_vol 5,848,186、tot_oi_chg **-39,185**、flow_ratio 6.44 | — | 12/16 的 tot_oi_chg 是 +622,743，一場之間由增轉減 |

- FP 摘要（log 第 45、51 行）寫 NVDA「-$935.9M net short-delta, driven by 74% position closing and short call rolls」，只當描述。
- **和前卡比對**：12/02 起連續多場的「call 往低履約價滾」在 12/17 中斷，換成 call 和 put 同時了結。
- d$ -935.9M 主要來自 call 多方賣出平倉，不是新開空。大額 call 換腳與買賣軸的前瞻力是零（[[project_fp_p9_extreme_greek_forward_return]]），不推隔日方向。
- put 側：Jun'27 90P 了結 19,987 口，加上 P/C OI 走低，避險方在這場降保護。前卡的 Apr'27 80P／90P 與 Mar'27 120P 本場沒有列。

**S_1_3_2｜外部事件（WebSearch 2026-12-18，二手媒體，數字未對原件）**

- **12/17 大漲成因**（Yahoo Finance、Quartz、Motley Fool、AOL 轉 Reuters）：
  - Anthropic 據報正與 Goldman Sachs、Apollo 等洽談約 **$17B 債務融資**，用途是買 NVDA 晶片。
  - 商務部長 Lutnick 國會作證，提到 NVDA 經核准向中國實體賣出約 127,000 顆 H200。部分投資人解讀為監管壓力緩和。
  - 大盤同步反彈：S&P 500 +3.2%、Nasdaq +4.1%（前一日 Nasdaq 進入修正）。
- **反面**：同批報導提到 NVDA 仍面臨多項調查，參議院擬要求董事會、法務長作證。
- **收盤口徑**：媒體寫收 137.77、+11.75%，和 yfinance 快取一致；DT 是 137.97、+12.12%。兩組各自自洽，本卡以 DT 為準。
- **依 [[project_nvda_hyperscaler_coupling_frame]] 判讀**：
  - 它不等於巨頭上修 capex，也不是 EPS 共識變動：scan 的 NTM EPS 仍是 $15.88。
  - 12/17 的漲幅在價格層是倍數回升，EPS 層沒動。
- **10-Q**：另一個二手來源（heygotrade）寫 10-Q 在 12/09 盤後申報，比期限晚 5 天，文件提到台灣出貨審查、罰款「reasonably possible and could be material」。和前卡的 12/09 一致，現在有兩個二手來源，**EDGAR 原件仍未讀** [未核]。

**S_1_3_3｜事件層（往前看，紀律 (a)）**

kit catalysts 取數 2026-12-18 09:15 ET，原樣貼上：

| 日期（ET） | 標的 | 事件 | 反應場次 | 到期／履約價 | 隱含波幅（0.85×straddle） |
|---|---|---|---|---|---|
| 2026-12-18 | NVDA | 季度 OPEX（三巫） | — | — | — |
| 2027-01-14 | TSM | 財報（窗口外） | — | — | — |
| 2027-02-02 | AMD | 財報（窗口外） | — | — | — |
| 2027-02-24 | NVDA | 財報（窗口外） | — | — | — |
| 2027-03-03 | AVGO | 財報（窗口外） | — | — | — |
| 2027-03-04 | MRVL | 財報（窗口外） | — | — | — |
| 2027-03-24 | MU | 財報（窗口外） | — | — | — |

- 到 12/31 的窗口內沒有 NVDA 或同業財報，唯一排定事件是今天的 OPEX。
- MU 財報已過（下次 2027-03-24）。前卡列的 12/18 反應場次就是今天，本輪沒讀 MU 結果 [未核]。
- 宏觀日曆（CPI／FOMC／NFP）本輪沒查到：TradingView 日曆工具未授權 [未核]。

IV 基準（`forecast_ledger.py implied`，09:16 ET **盤前**），窗口 2026-12-18～12-24 共 5 場，spot 137.77（yfinance）：

| 事件 | IV 隱含 | 取用合約 |
|---|---|---|
| 收破 130（HW） | 41.1% | 12/24 K=130，IV 67.7% |
| 收破 120（PW） | 10.6% | 12/24 K=120，IV 69.7% |
| 收上 150 | 16.8% | 12/24 K=150，IV 56.0% |

- 三個 IV（56.0%～69.7%）和 DT 1M IV 56.63% 同一量級，比前卡那組（42.5%～92.3%）正常。但仍是盤前鏈，只當數量級參考。

### S_1_5｜前卡回檢（紀律 (c)）

**[[17-12-2026_NVDA_AUTO_strategy]] S_1（as-of 12/16 收 123.06；目前過了 1 場）**

| 前卡宣稱／待辦 | 分類 | 證據（as-of 12/17 收盤，DT） |
|---|---|---|
| W：不建倉、不接刀 | 方向面**未檢驗**；這一場的機會成本是 +12.12% | 123.06 → 137.97。W 不是價格預測，單一路徑不構成對錯證據，但要如實記下這場沒參與 |
| X：「收 < 120 且 PW 多場次下移」才觸發 | **未觸發**，未檢驗 | PW 仍是 120（10 場），價格往反方向走 |
| 「PW 120 連 9 場」 | **成立**（牆位狀態，現在 10 場） | DT 12-18 第 3057 行 |
| 「HW 125 只有 2 場，持續性不夠，只描述」 | 處置**成立**；水準**證偽** | HW 125 → 130，沒撐到第 3 場 |
| 「CW 200」 | **成立** | 連 12 場 |
| 「KG 跟著價格走，是噪音」 | **成立** | 130 → 135，和價格同步 |
| SkewR「仍屬 put 相對貴」 | **證偽**（狀態已變） | 0.360 → 0.616，只有 1 場 |
| 「依 DT，保護比前卡更貴」 | 方向已反轉；同 moneyness **未變便宜** | IVR 0.767 → 0.6405；Jan15 put 側對 12/15 只變 +0.1～+0.9pp |
| 「非財報型 backwardation，不推賣 straddle」 | 處置**成立** | 1M IV 掉 5.57pt，但標的單日走 12.12%，超過前卡日 1σ 上緣 128.07 |
| VRP「10 日與 20 日窗口方向相反」 | **未檢驗** | 本次 scan 沒印 10 日窗口；20 日 -73.9pt |
| FP「call 持續往下滾，不推方向」 | 處置**成立**；型態延續**證偽** | 12/17 換成 call 與 put 同時了結，tot_oi_chg -39,185 |
| 「共識還沒反映利空，EPS 層沒動」 | **成立**（描述） | NTM EPS 仍 $15.88 |
| IV 基準（12/17～12/23）：收破 120 為 49.6%、收破 110 為 11.3%、收上 135 為 30.6% | **沒有帳本列**，不評分 | 參照用：收上 135 在 12/17 發生（137.97）；其餘兩項尚未發生，窗口還剩 4 場。前卡已註明該組 IV 失真 |
| 待驗 (1)：OPEX 後 PW／HW／CW 是否重置 | **未到** | OPEX 是今天，要看 12/21 的 DT |
| 待驗 (2)：解 strike_ladder 核對 ΔOI | **未做** [未核] | `strike_ladder/` 沒有 NVDA 目錄 |
| 待驗 (3)：美東盤中重跑 mgrid／implied | **未做** [未核] | 本輪仍是盤前 09:15 ET；這次數值量級正常 |
| 待驗 (5)：宏觀日曆、價格擺盪成因 | **部分完成** | 12/17 成因已查到（S_1_3_2）；12/15、12/16 成因與宏觀日曆仍未核 |
| 預測帳本 | 無列 | — |

**[[23-11-2026_NVDA_strategy]] S_1（人工卡）**：「173.73～188.89 是上方壓力帶」仍是**未檢驗**，12/17 收 137.97，沒測到這個帶。「NVDA 保護不便宜」**成立**：IVR 0.6405、scan IV Pctile 92%，同 moneyness put IV 沒降。

**待驗（下一張卡）**
- (1) OPEX 之後（看 12/21 的 DT）：PW 120、CW 200 是否重置；HW 130、KD 135 是否撐到 3 場以上；SkewR 是否維持在 0.5 以上。
- (2) 12/18 的 FP：平倉之後有沒有新開倉；Feb'27 135C、Mar'27 135C 的 ΔOI；Jan'27 185P 的另一腳。
- (3) **美東盤中**重跑 mgrid（`--prev` 用本卡兩行）和 implied。

Sources:
- [Yahoo Finance — Stock market today: Nasdaq soars 4%, Dow and S&P 500 jump as Nvidia leads tech rally](https://finance.yahoo.com/markets/live/stock-market-today-thursday-december-17-dow-sp-500-nasdaq-lutnick-hearing-micron-earnings-on-deck-091548221.html)
- [Motley Fool — Stock Market Today, Dec. 17: Stocks Surge as Nvidia Jumps Nearly 12%](https://www.fool.com/coverage/stock-market-today/2026/12/17/stock-market-today-dec-17-stocks-surge-as-nvidia-jumps-nearly-12-is-wall-street-s-ai-sell-off-over/)
- [Quartz — Nvidia stock posts biggest gain since Jensen Huang's return as CEO](https://qz.com/nvidia-stock-anthropic-chip-talks-huang-gain-121726)
- [AOL — Nvidia shares jump as Lutnick defends China chip controls](https://www.aol.com/articles/nvidia-shares-jump-lutnick-defends-170055000.html)
- [HNGN — Chip Stocks Lift Wall Street as Nvidia Jumps Nearly 12%](https://www.hngn.com/articles/274162/20261217/chip-stocks-lift-wall-street-nvidia-jumps-nearly-12.htm)
- [heygotrade — Nvidia Stock (NVDA) Rises 2.3% as Chip Stocks Rally (Dec 9)](https://www.heygotrade.com/en/news/nvidia-nvda-stock-news-december-10-2026/)
