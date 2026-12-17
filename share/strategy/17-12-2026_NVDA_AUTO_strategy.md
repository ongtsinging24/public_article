> 🔒 分享版：已移除個人持倉／部位／保護與帳戶資訊（shareana rule3）。

# NVDA 策略卡（自動，FP 落地後 TREND2+TREND）

## S_1

> **資料 as-of**：2026-12-17 22:15 GMT+8（09:15 ET），美股**盤前**，沒有盤中價。
> - **最後一個真收盤**：12/16 **$123.06**。來源是 DT `SPX_data-table_2026-12-17.csv` 第 3044 行的 Previous Close，和 scan 檔頭 `dt asof=2026-12-16` 一致。scan 與 kit 用的是 yfinance 快取 $123.28（「前收 12/16」），比 DT 高 0.18%，本卡**以 DT 123.06 為準**，kit 的輸出照原樣標註 123.28。
> - **12/15 收盤**：$119.22，來源 DT `SPX_data-table_2026-12-16.csv` 第 3155 行（和 `by_asof/..._asof_2026-12-15.csv` 第 3155 行相同）。
> - **scan**：`17-12-2026_NVDA_scan_result.md`（22:08:01），`v4/synth/dt td=2026-12-16`，v7.57。
> - **FP**：`flowpatrol_2026_12_17.log` parsed 2026-12-17T22:02:10，publish 12/17，**session_date 12/16**（age=1td），`data_quality: OK (prem_implausible×13)`。被標記的是 XSP 和 SOXX，NVDA 沒被標。12/15 場次的資料讀自 `flowpatrol_2026_12_16.log`。
> - **kit／ledger**：catalysts、moneyness、`forecast_ledger.py implied` 都在 **09:16 ET 盤前**取數。期權報價**明顯失真**，見 S_1_4_4。
>
> **前卡**：用 find 掃過 `ls_strategy/` 和各年月子目錄。最新 AUTO 卡是 [[15-12-2026_NVDA_AUTO_strategy]] S_1（as-of 12/14 收 123.62），最新人工卡是 [[23-11-2026_NVDA_strategy]]。前卡到本卡隔 2 個場次。沿用觸發表前，已在 S_1_4_1 重驗體質。

### S_1_1｜TL;DR

1. **價格（DT）**
   - 12/14 收 123.62。
   - 12/15 收 **119.22**（-3.56%），收在 PW 120 下方。
   - 12/16 盤中最低 **118.25**，再創 52 週低（DT 12-17 的 52 Week Low 欄），收盤 **123.06**（+3.22%），收回 PW 上方。
   - 從 12/01 的 156.63 起算，累計 -21.43%。
2. **X 腳沒觸發**
   - 前卡的條件是「收盤 < 120 **而且** PW 在 DT 多場次下移」。12/15 收盤確實低於 120，但 DT 12-16、12-17 兩檔的 PW 都還是 120，到現在已連 9 場。
   - 週 1σ 下緣 113.40（前卡）也沒有收破。
   - 只成立一半，所以不算觸發。
3. **結構變化（DT）**
   - **HW 從 150 降到 125**，已 2 場（12/15、12/16）。現價在 HW 下方 1.58%。scan 據此寫「制度待確認翻負」，但 HW 只有 2 場，持續性還不夠，本卡只描述。
   - KG 在 130、120、130 之間跳了一圈，屬於噪音。
   - CW 200 已連 11 場。
4. **vol（DT）**
   - 1M IV 58.57% → 60.93% → **62.20%**。
   - IVR 0.685 → 0.739 → **0.767**，回升中。
   - SkewR 0.320 → 0.228 → 0.360，仍屬 put 相對貴。
   - DT 20 日 VRP 為 -60.8pt。scan 算的 10 日窗口 VRP 是 +0.7pt，兩個窗口方向相反。
5. **FP（兩場）**
   - 12/15：Mar'27 140C 賣出、120C 買進。
   - 12/16：Feb'27 145C 賣出、135C 買進（52,184 / 52,796 口）；Mar'27 135C 有 41,880 口 BUY(greek)。
   - ⇒ 多方 call **連續 11 場以上往低履約價滾**，延續前卡看到的形態，**不推方向**。
6. **估值**
   - scan 的 NTM EPS 從前卡的 $15.45 變成 **$15.88**（+2.8%），估值基準日 12-17，FW_PE 7.8x，仍標 **model breach**。
   - EPS 不降反升，代表跌幅全部是倍數壓縮。共識目前**還沒反映**罰款或內控缺失（見 S_1_3_2）。R 腳仍未完成。
8. **預測帳本：不寫**。我方說不出偏離 IV 的依據，而且盤前鏈的 IV 基準本身也失真（S_1_3_3）。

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
| bto／sto／btc／stc | 買進開倉／賣出開倉／買進平倉／賣出平倉 |
| ΔOI | 未平倉量的跨日變化 |
| OPEX／ER | 選擇權到期日（12/18 是季度三巫）／財報 |
| W／X／R／A | 觸發表腳名：等待／破位／重估／再進場 |
| kit／mgrid | `bin/strategy_card_kit.py`／kit 輸出的同 moneyness IV 格線 |
| 10-Q | 美國上市公司季報（SEC 申報） |

### S_1_2｜TREND2：跨日框架

**DT 結構表**（只列新增的 2 場；12/14 及更早的場次見前卡 S_1_2）

| session | 收盤 | 1d | KG | KD | HW | CW | PW | 1M IV | 1M RV | VRP | IVR | GarchR | SkewR | P/C OI | GR | DR | IM | 來源 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 12/14 | 123.62 | -2.98% | 130 | 80 | 150 | 200 | 120 | 58.57% | 128.35% | -69.8 | 0.685 | 0.172 | 0.320 | 0.772 | 0.901 | -0.375 | 4.57 | DT 12-15 第 3175 行 |
| **12/15** | **119.22** | **-3.56%** | **120** | 80 | **125** | 200 | 120 | 60.93% | 125.21% | -64.3 | 0.739 | 0.163 | **0.228** | 0.756 | 0.874 | -0.341 | 4.59 | DT 12-16 第 3155 行 |
| **12/16** | **123.06** | **+3.22%** | 130 | 80 | **125** | 200 | 120 | **62.20%** | 123.04% | **-60.8** | **0.767** | **0.140** | 0.360 | 0.747 | 0.980 | -0.420 | 4.83 | DT 12-17 第 3044 行 |

其他欄位：
- 12/15：股票量 135.6M，Call／Put Volume 2,247,021／1,518,964。
- 12/16：股票量 127.1M，Call／Put Volume 2,052,991／989,614，Next Exp Gamma 0.2184。
- Top Gamma／Top Delta Exp 在兩場都是 2027-01-15／2029-01-19。

- **(1) 牆位持續性**（[[feedback_wall_levels_ssot_sg_data_table]]）
  - **PW 120 已連 9 場**（12/04～12/16）。12/15 收破只維持了 1 場，PW 沒有跟著下移。PW 守住率條件化後只有 66.7%，跌破 PW 也不能宣稱會加速下跌（[[project_gamma_sign_flip_sr_falsified]]），所以這裡只描述狀態。
  - **HW 150 → 125，已 2 場**。前卡記錄 HW 曾在 152、150、140 之間來回，2 場還不算持續，要再看 12/18 OPEX 之後是否維持。
  - **CW 200 已連 11 場**，距離現價 +62.5%，scan 也標了「距離失效」。
  - KG 120 只出現 1 場，隔天回到 130，是噪音。KG 一直跟著價格走（[[feedback_monotone_column_may_be_a_function_of_another]]）。
- **(2) vol 狀態**
  - 1M IV 和 IVR 在價格反彈那天一起上升（12/16：IV 62.20%、IVR 0.767），scan 的 IV Pctile 是 96%。
  - IV Slope（NE 45）從 -1.08 變成 **-1.88**，backwardation 加深。scan 說明這不是財報型 backwardation（ER 2027-02-24），⇒ IV crush 的前提不成立。
  - 近月 25Δ／95Δ IV 是 82.7%／99.3%，skew +16.6pt（scan /levels）。左尾很貴，和明天的 OPEX 有關。
  - GarchR 0.140，scan 寫「連續 6 日壓縮」。Garch 這一族訊號已證偽（[[project_garch_tier_persistence_zero_increment]]），**不當依據**。
  - VRP：DT 20 日是 -60.8pt；scan 的 synth 20 日是 -64.6pt；**10 日窗口是 +0.7pt**。scan 自己標了「方向結論會翻面」，⇒ 不據此判斷該買或該賣 premium。
- **(3) 價格結構（scan 17-12，12/16 場次）**
  - ADX 44.95，空方主導，scan 提醒「勿逆勢接刀」。
  - 週 VWAP 121.32，現價在它上方 1.41%。前卡時現價在週 VWAP 下方 4.05%，這一項翻正了。
  - VP：POC 219.59、VAL 154.63，現價仍在價值區下緣之下，屬於破位狀態。
  - Bollinger %b 0.19。
  - /bias 結構評分是 +3/10，scan 自己標了「未經前瞻驗證，不作方向依據」。
- **(4) synth 布局（scan /positioning）**
  - DR 的 Call Δ 在窗口內換號（+161.9M → -732.3M），abs 比值前後不可比，**DR 不判**。
  - P/C OI 從 0.847 降到 0.775（-8.5%），不分買方或賣方。
  - Act：12/15 是 0.46，12/16 是 0.07。
  - synth HVP 161 和 V4 CW 200 分歧 19.5%，D9 已降級。
- **(5) IM 區間**（scan /levels，中心用 yfinance 123.28，IM 4.79 日 σ）
  - 日 1σ：118.49～128.07。
  - 週 1σ：**112.56～134.00**。
  - 月 1σ：101.32～145.24。
  - Layer 0「超跌區，分批佈局」不採用：model breach，屬於 R 腳。
  - /vol 的 RV>IV「premium 便宜」不採用：窗長一換就翻面。
  - PW -1.5% 停損（118.2）不採用。12/16 盤中低點 118.25 離它只差 0.05，但依紀律 (d)，牆位跌破不連到決策。
  - /gex「MAGNET 潛在 CW 200」不採用：距離失效。

### S_1_3｜TREND：即時層和事件層

**S_1_3_1｜FP（12/15、12/16 兩個 session）**

dir= 是買方側的 greek 判決，⇒ 只能定**買賣軸**。包裹單的 bto／sto 可能反號（[[feedback_fp_greek_is_buyside_btosto_unreliable]]），開平倉要靠 ΔOI 確認（[[feedback_open_close_axis_needs_delta_oi]]）。本輪**沒核 ladder** [未核]。

| session | 合約（spread） | 內容 | dir | 讀法 |
|---|---|---|---|---|
| 12/15 | Mar'27 120P＋Jan'28 250C（5454） | 120P v$ +220,074（oi 53,120）；250C v$ +529,962（oi 63,364） | BUY／BUY(greek)，⚠pkg | 包裹單，不推方向。Mar'27 120P 就是前卡 12/14 那筆 100P→120P 上移後的合約 |
| 12/15 | Sep'27 255C／185C（5526） | 255C v$ -778,961；185C v$ +414,397 | SELL／BUY(greek) | 遠月 call 往低履約價滾 |
| 12/16 | symbol 級 | sig_position d$ +461.4M（第 83 百分位）、v$ +1.8M（第 96 百分位）；heavy_daytrade tot_oi_chg +622,743、flow_ratio 7.56 | — | symbol 級數字，不拆方向 |

- 和前卡比對：多方 call 從 12/02 起持續往低履約價滾，12/15、12/16 兩場延續。這是追著價格往下修，不是新增看多信念。大額 call 換腳的前瞻力是零（[[project_fp_p9_extreme_greek_forward_return]]）。
- ⇒ 結論維持「多方 call 往下滾、避險方保留 put」，**不推方向**。

**S_1_3_2｜外部事件（WebSearch 2026-12-17，二手媒體）**

- 12/15（-3.56%）和 12/16（+3.22%）的成因，本輪搜尋**沒找到當日報導** [未核]。
- 10-Q 申報日：一個來源（stockanalysis／fourweekmba 轉述）寫「Form 10-Q filed December 9」，內含財報內控重大缺失。和前卡的媒體日期（12/07、12/10）不一致，本輪仍**沒查 EDGAR 原件** [未核]。
- 中國：有轉述 Reuters 的報導說「暫停部分符合出口規定的晶片出貨」，和前卡記錄的 11/18 guidance 已排除的部分一致。
- 依 [[project_nvda_hyperscaler_coupling_frame]]：本輪沒看到巨頭真的砍 capex 的證據。scan 的 NTM EPS 還從 $15.45 上修到 $15.88。⇒ 價格層是倍數壓縮，EPS 層**還沒動**。罰款、內控缺失是否已進共識，屬於 R 腳。

**S_1_3_3｜事件層（往前看，紀律 (a)）**

kit catalysts 取數 2026-12-17 09:16 ET，原樣貼上：

| 日期（ET） | 標的 | 事件 | 反應場次 | 到期／履約價 | 隱含波幅（0.85×straddle） |
|---|---|---|---|---|---|
| 2026-12-17 | MU | 財報 AMC | 2026-12-18 | 2026-12-18 K=800 | ±6.9%（straddle 65.05） |
| 2027-01-14 | TSM | 財報（窗口外） | — | — | — |
| 2027-02-02 | AMD | 財報（窗口外） | — | — | — |
| 2027-02-24 | NVDA | 財報（窗口外） | — | — | — |
| 2027-03-03 | AVGO | 財報（窗口外） | — | — | — |
| 2027-03-04 | MRVL | 財報（窗口外） | — | — | — |

kit 不抓的事件：
- **12/18 季度 OPEX（三巫）**。前卡的表有列，這次 kit 沒有輸出。scan 有列「季度 OPEX 1 天後，大型到期 positioning 重置」。synth 把 12/18 判為最大 gamma 到期日，DT dealer 口徑則是 2027-01-15，兩個來源不同，不當成單一事實。
- MU 財報 AMC 在今晚，反應場次和 OPEX 是同一天。上表的 ±6.9% 來自盤前鏈，可能失真。
- 宏觀日曆（CPI／FOMC）本輪沒查 [未核]。

IV 基準（`forecast_ledger.py implied`，09:16 ET **盤前**），窗口 2026-12-17～12-23 共 5 場，spot 123.28（yfinance）：

| 事件 | IV 隱含 | 取用合約 |
|---|---|---|
| 收破 120（PW） | 49.6% | 12/23 K=120，IV **42.5%** |
| 收破 110 | 11.3% | 12/23 K=110，IV 59.3% |
| 收上 135 | 30.6% | 12/23 K=135，IV **92.3%** |

- ⚠️ 三個履約價的 IV 是 42.5%、59.3%、92.3%，和 DT 的 1M IV 62.20% 不一致，屬於盤前報價失真的典型情況（[[reference_yfinance_option_volume_stale_for_untraded_rows]]）。⇒ 這組機率**只能當數量級參考，不能當基準**。

### S_1_5｜前卡回檢（紀律 (c)）

**[[15-12-2026_NVDA_AUTO_strategy]] S_1（as-of 12/14 收 123.62；目前過了 2 場）**

| 前卡宣稱／待辦 | 分類 | 證據（as-of 12/16 收盤，DT） |
|---|---|---|
| W：不建倉、不接刀 | **成立**（作為處置） | 123.62 → 119.22 → 123.06。單一路徑不構成 edge 證據 |
| X：「收 < 120 且 PW 多場次下移」才觸發，觸發也不追空 | **未觸發**（只成立一半），方向面**未檢驗** | 12/15 收 119.22，但 PW 在 DT 12-16、12-17 仍是 120 |
| 「PW 120 有效（7 場）」 | **成立**（作為牆位狀態，現在 9 場） | 收破 1 場後收回。只描述狀態，不能當成守住率的證據 |
| 「HW 150 只當距離參照」 | **處置成立**，水準被**證偽** | HW 150 → 125（2 場） |
| 「CW 200」 | **成立** | 連 11 場 |
| 「KG 跟著價格走，不是獨立訊號」 | **成立** | 130→120→130，跟價格同步 |
| 「IVR 回落是恐慌溢價消退，不是保護變便宜」 | **成立**（描述） | IVR 0.685 → 0.767 回升 |
| SkewR「put 相對貴」 | **成立** | 0.320 → 0.228 → 0.360 |
| VRP「只是窗口長度造成的」 | **成立** | 20 日 -60.8，10 日 +0.7，仍然翻面 |
| IV 基準（12/15～12/21）：收破 120 為 57.2%、收破 110 為 15.1%、收上 135 為 18.0% | **沒有帳本列**，不評分 | 參照用：收破 120 已在 12/15 發生；110、135 目前都還沒發生，窗口還剩 3 場 |
| FP「call 往下滾，不推方向」 | **處置成立** | 12/15、12/16 延續下滾（Mar'27 140C→120C、Feb'27 145C→135C） |
| 待驗 (1)：PW、週 1σ 相對位置；OPEX 後 PW／CW 是否重置 | **部分完成** | OPEX 是 12/18，還沒到 |
| 待驗 (2)：解 ladder 核對 ΔOI | **未做** [未核] | 新增要核對的合約：Feb'27 135C／145C、Mar'27 135C／140C／120C |
| 待驗 (3)：美東盤中重跑 mgrid／implied | **未做** [未核] | 本輪仍是盤前，而且報價明顯失真 |
| 待驗 (5)：BofA／Evercore 的動作、宏觀日曆 | **未做** [未核] | — |
| 預測帳本 | 無列 | — |

**[[23-11-2026_NVDA_strategy]] S_1（人工卡）**：「173.73～188.89 是上方壓力帶」仍是**未檢驗**，11/24 之後最高收盤 156.63，沒測到這個帶。「NVDA 保護不便宜」**成立**，依據是 DT IVR 0.767、IV Pctile 96%。

**待驗（下一張卡）**
- (1) 12/18 季度 OPEX（同一天也是 MU 財報的反應場次）之後：PW 120、HW 125、CW 200 是否重置；HW 125 是否撐到 3 場以上。
- (2) 解 strike_ladder，確認 Feb'27 135C／145C、Mar'27 135C／140C／120C、Apr'27 80P／90P、Mar'27 120P 的 ΔOI。
- (3) **美東盤中**重跑 mgrid（`--prev` 用前卡的 Jan15 行）和 implied。
- (5) 宏觀日曆，以及 12/15～12/16 價格大幅擺盪的成因。

Sources:
- [stockanalysis — Nvidia falls 3.1% to 19-month low, closing below its price before Huang's return](https://stockanalysis.com/news/nvidia-closes-below-pre-huang-return-price/)
- [fourweekmba — Nvidia Closes Below Its Pre-Return Price; $994B Gone Since](https://fourweekmba.com/ai-nvidia-closes-below-its-pre-return-price-994b-gone-since/)
- [heygotrade — Nvidia Stock Falls 3.1%, Hits 52-Week Low (Dec 14)](https://www.heygotrade.com/en/news/nvidia-nvda-stock-news-december-15-2026/)
