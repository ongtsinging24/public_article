> 🔒 分享版：已移除個人持倉／部位／保護與帳戶資訊（shareana rule3）。

# NVDA 策略卡（自動，FP 落地後 TREND2+TREND）

## S_1｜AUTO NVDA TREND2+TREND 22:13｜12/14 收 123.62，創 52 週低，月內 -21.1%。PW 從 150 降到 120 已 7 場，X 腳在 12/04 已觸發。機構的 call 一路往低履約價滾，同時買 Apr'27 80P／90P 尾部保護

> **資料 as-of**：2026-12-15 22:13 GMT+8（09:13 ET），美股**盤前**。
> - **最後一個真收盤**：12/14 **$123.62**。來源是 DT `SPX_data-table_2026-12-15.csv` 第 3175 行的 Previous Close。scan 檔頭寫 `dt asof=2026-12-14`，和這行一致。現在是 09:13 ET 盤前，沒有盤中價；本卡的「現價」一律指 12/14 收盤。
> - **scan**：`15-12-2026_NVDA_scan_result.md`（22:07:03），`v4/synth/dt td=2026-12-14`。檔頭警告：daemon 記憶體落後磁碟 1 檔（`valuation_zone_audit.py`）。
> - **FP**：`flowpatrol_2026_12_15.log` parsed 2026-12-15T22:01:54。publish 日 12/15，**session_date 12/14**（age=1td）。`data_quality: OK (prem_implausible×19)`，被標的全是 XSP，NVDA 沒被標。
> - **kit／ledger**：catalysts 09:16 ET、moneyness 09:17 ET、`forecast_ledger.py implied` 都是**盤前**取數 [未核]。spot 123.62 就是 12/14 收盤。
>
> **前卡**：find 掃過 `ls_strategy/` 和各年月子目錄。最新 AUTO 卡是 [[02-12-2026_NVDA_AUTO_strategy]] S_1（as-of 12/01 收盤 156.63），最新人工卡是 [[23-11-2026_NVDA_strategy]]。12/02～12/14 之間**沒有 NVDA 卡**，前卡和本卡之間隔了 9 個場次。沿用觸發表前已在 S_1_4_1 重驗體質。

### S_1_1｜TL;DR

1. **價格**：12/01 收 156.63，12/14 收 123.62，9 場累計 **-21.07%**（DT）。12/14 盤中低點 123.54，DT 的 52 週低欄已更新成這個值。各參照位的距離（以 123.62 計）：

   | 參照位 | 價位 | 距離 | 來源 |
   |---|---|---|---|
   | **PW** | **120** | **-2.93%** | DT 12-15（連 7 場） |
   | 週 VWAP | 128.63 | +4.05% | scan 15-12 |
   | KG | 130 | +5.16% | DT 12-15 |
   | HW | 150 | +21.34% | DT 12-15 |
   | CW | 200 | +61.79% | DT 12-15（連 9 場） |
   | 週 1σ | 113.40～133.84 | ±8.27% | IM 4.570×√5 |
   | ATR 停損 | 104.0 | -15.87% | scan（as-of 12-13） |
   | KD | 80 | -35.3% | DT 12-15 |

2. **事件鏈**（WebSearch，二手媒體，見 S_1_3_2）：
   - 12/02：議員批評 Huang 的閉門證詞，當日 -3.06%。
   - 12/03：參院聽證。Huang 宣誓承認晶片「可能」被走私到中國。當日 -0.83%。
   - 12/04：報導說 OpenAI 的 annualized revenue 從 9 月到 11 月底都停在 $50B，AI 晶片股重挫，NVDA **-7.93%**。
   - 12/07～12/10：延遲申報的 10-Q 揭露**財報內控重大缺失**，並提到可能因出口合規被罰款。各媒體寫的日期不一，見 S_1_3_2。
   - 12/14：-2.98%，創 52 週低。
3. **結構（DT）**
   - PW 在 12/03 從 150 移到 140，12/04 再到 120，之後 **7 場都是 120**。
   - CW 12/01 那次跳到 170 只出現 1 場，12/02 起回到 200，已連 9 場。前卡的「待確認」可以結案：那次跳動是噪音。
   - KG 一路下移：160→150→140→135→130。KD 從 100 降到 80。
   - HW 在 152→150→140→150 之間來回，現在高於現價 21%，只當距離參照。
4. **vol（DT）**
   - IVR 0.568 一路升到 **0.904**（12/08 高點），之後回落到 **0.685**。1M IV 53.45%→68.18%→**58.57%**。
   - SkewR 0.672 先升到 0.856，再跌到 0.228，現在 **0.320**。SkewR 低代表 put 相對貴（[[feedback_skew_rank_direction_high_means_call_expensive]]）。
   - VRP -69.8pt 仍是 RV 窗口造成的假象。scan 的 10 日 RV 是 59.3%，換成這個窗口 VRP 只有 -0.9pt，買／賣 premium 的結論會翻面。
5. **FP（12/02～12/14 共 9 場彙總，見 S_1_3_1）**：有三個重複出現的形態。
   - (a) 多方 call 一路往低履約價、遠月滾：205C 滾到 170C、165C 滾到 150C、155C 滾到 145C，12/14 再把 Mar'27 150C 換成 Jan'29 480C。
   - (b) 尾部 put 買盤：12/07 買 Apr'27 80P／90P，12/09 又買 Apr'27 90P。
   - (c) 價內 put 獲利了結：12/10 Dec18 200P stc 15,344 口，$114M。
   - 本場（12/14）還有 **Mar'27 100P→120P 的 put 換腳**，把保護底部往上移。
   - 以上只描述買賣軸。開／平倉要靠 ΔOI 確認，本輪沒核 [未核]。
6. **估值**：scan Layer 0 的 FW_PE 是 **8.0x**（NTM EPS $15.45，估值基準日 12-01），現價跌破 Bear $281，scan 自己標了 **model breach**。
   - EPS 這 14 天沒更新，⇒ 跌幅全部算成倍數壓縮（[[project_nvda_structural_cheap]]：倍數壓縮先問 EPS 動了沒）。
   - 但 10-Q 的內控缺失、可能的罰款、中國出貨暫停都可能讓共識 EPS 落後，所以這張表現在不能用。屬於 R 腳。
8. **預測帳本：不寫**。IV 基準（盤前鏈 [未核]），窗口 12/15～12/21 共 5 場：收破 120 為 57.2%，收破 110 為 15.1%，收上 135 為 18.0%。我方說不出偏離 IV 的依據。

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
| BuCS | Bull Call Spread |
| bto／sto／btc／stc | 買進開倉／賣出開倉／買進平倉（空方回補）／賣出平倉（多方了結） |
| ΔOI | 未平倉量跨日變化 |
| OPEX／ER | 選擇權到期日（12/18 是季度三巫）／財報 |
| W／X／R／A | 觸發表腳名：等待／破位／重估／再進場 |
| kit／mgrid | `bin/strategy_card_kit.py`／kit 輸出的同 moneyness IV 格線 |
| 10-Q | 美國上市公司季報（SEC 申報） |

### S_1_2｜TREND2：跨日框架

**DT 結構表**。as-of 用 Previous Close 還原場次（[[reference_data_table_asof_join_via_prev_close]]），每一行都是本次重讀。行號：
- 12/01：`by_asof/..._asof_2026-12-01.csv` 第 3057 行
- 12/02：asof_12-02 第 3049 行
- 12/03：asof_12-03 第 3195 行
- 12/04：asof_12-04 第 3059 行
- 12/07：asof_12-07 第 3014 行
- 12/08：asof_12-08 第 3098 行
- 12/09：asof_12-09 第 3078 行
- 12/10：`SPX_data-table_2026-12-11.csv` 第 3193 行（這天沒有 by_asof 檔）
- 12/11：asof_12-11 第 3037 行
- 12/14：`SPX_data-table_2026-12-15.csv` 第 3175 行

| session | 收盤 | 1d | KG | KD | HW | CW | PW | 1M IV | 1M RV | VRP | IVR | GarchR | SkewR | P/C OI | IM |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 12/01 | 156.63 | +2.67% | 160 | 100 | 152 | 170 | 150 | 53.45% | 127.75% | -74.3 | 0.568 | 0.435 | 0.672 | 0.867 | 5.28 |
| 12/02 | 151.83 | -3.06% | 150 | 100 | 152 | 200 | 150 | 52.59% | 124.68% | -72.1 | 0.549 | 0.362 | 0.856 | 0.862 | 5.04 |
| 12/03 | 150.57 | -0.83% | 150 | 100 | 152 | 200 | **140** | 53.74% | 124.03% | -70.3 | 0.575 | 0.276 | 0.684 | 0.858 | 5.11 |
| **12/04** | **138.63** | **-7.93%** | 140 | 100 | 152 | 200 | **120** | 61.58% | 126.13% | -64.6 | 0.753 | 0.355 | 0.388 | 0.839 | 5.39 |
| 12/07 | 130.83 | -5.63% | 140 | **80** | 150 | 200 | 120 | 67.15% | 128.91% | -61.8 | 0.880 | 0.343 | 0.280 | 0.819 | 5.55 |
| 12/08 | 129.72 | -0.85% | 140 | 80 | 140 | 200 | 120 | 68.18% | 125.50% | -57.3 | **0.904** | 0.277 | **0.228** | 0.819 | 5.58 |
| 12/09 | 132.96 | +2.50% | 135 | 80 | 140 | 200 | 120 | 68.05% | 123.13% | -55.1 | 0.901 | 0.225 | 0.320 | 0.809 | 5.71 |
| 12/10 | 125.57 | -5.56% | 135 | 80 | 150 | 200 | 120 | 63.75% | 123.15% | -59.4 | 0.803 | 0.245 | 0.416 | 0.775 | 5.05 |
| 12/11 | 127.42 | +1.47% | 135 | 80 | 150 | 200 | 120 | 60.19% | 122.59% | -62.4 | 0.722 | 0.194 | 0.368 | 0.781 | 4.84 |
| **12/14** | **123.62** | **-2.98%** | **130** | 80 | 150 | 200 | 120 | **58.57%** | 128.35% | **-69.8** | **0.685** | **0.172** | **0.320** | 0.772 | **4.57** |

12/14 的其他欄位（DT 12-15 第 3175 行）：
- 股票量 99.27M。
- Call／Put Volume 1,378,609／974,428。
- GR 0.9009，DR -0.3746。
- Call Γ -928,880,437，Put Γ -1,031,061,465。
- NE Skew -0.0704，Skew -0.0825。
- Top Gamma／Top Delta Exp 印的是 2027-01-15／2029-01-19。
- DPI 31.13，只當資訊欄。

scan 的 GR 1.64、DR 0.332 是 synth 口徑，和 DT 不是同一個定義，不並列（[[reference_gex_columns_differ_across_sg_sources]]）。

- **(1) 牆位持續性**（[[feedback_wall_levels_ssot_sg_data_table]]）
  - **PW 120 連 7 場**（12/04～12/14），有效。下移路徑是 150 連 12 場以上 → 140（1 場）→ 120。
  - 現價高於 PW 2.93%。scan 的 Pin 強度排名把 PW 列第 1（64/100）。但 PW 守住率條件化後只有 66.7%，跌破 PW 也不能宣稱會加速下跌（[[project_gamma_sign_flip_sr_falsified]]），⇒ 只描述狀態。
  - **CW 200 連 9 場**。12/01 的 170 只出現 1 場，屬於週二換源造成的跳動，已結案。
  - **KG 單調下移**：160→150→140→135→130，一直跟著價格往下走，和價格的距離維持在 +5% 左右。這是價格的函數，不是獨立訊號（[[feedback_monotone_column_may_be_a_function_of_another]]）。
  - **HW** 在 150 和 140 之間來回，12/10 起是 150。距離現價超過 20%，scan 的品質閘也把它擋掉了，⇒ 只當距離參照。
- **(2) vol 狀態**
  - 1M IV 在 12/08 到 68.18% 的高點，之後 4 場回落到 58.57%（-9.6pt）。IVR 0.904→0.685。這段回落**發生在價格繼續下跌期間**，⇒ 隨下跌而來的恐慌溢價在消退，不是保護變便宜的可靠證據。同 moneyness 的比較見 S_1_4_4。
  - **SkewR** 從 0.856（12/02）跌到 0.228（12/08），現在 0.320。前卡寫的「call 相對貴」已經**反轉**，現在是 put 相對貴，和 scan 的 put skew 趨勢 -2 同向。
  - **GarchR 0.172，連 4 場下降**。scan 判斷「壓縮中，可能 squeeze」。但 Garch／squeeze 這一族訊號已證偽（[[project_garch_tier_persistence_zero_increment]]），⇒ **不當依據**。
  - 期限結構：scan 的 IV Slope（NE 45）是 -1.08，屬於 backwardation（近月 IV 高於遠月）。前卡是 -2.59，已經收斂一些。
  - RV 20 日窗口 128.35%，裡面有 12/04（-7.9%）、12/07（-5.6%）、12/10（-5.6%）。10 日窗口 59.3%，和 IV 幾乎相等。⇒ VRP 的「買 premium」結論只是窗口長度造成的，scan 自己也標了「方向結論會翻面」。
- **(3) 價格結構（scan 15-12，12/14 場次）**
  - ADX 44.45，scan 判空方主導，提醒「勿以超買超賣逆勢接刀」。
  - 週 VWAP 128.63，價在它下方 4.05%。
  - VP：POC 220.59、VAL 158.38。價格在價值區下緣下方 22%，屬於破位狀態。
- **(4) synth 布局（scan /positioning）**
  - DR 從 0.565 降到 0.432（-23.6%）。比值拆解是**分母主導**：|Put Δ| +14.1%、|Call Δ| -11.5%。
  - P/C OI 從 0.855 降到 0.799。
  - Act 0.63，屬於異常活躍。scan 把它歸因於 12/18 季度 OPEX 前的布局。
  - synth LVP 和 V4 PW 分歧 28.3%，D9 已降級，不判 LVP 遷移。
- **(5) IM 區間**（以 123.62 為中心，IM 4.570 是日 σ 換算，只作描述）

  | 尺度 | ±幅度 | 區間 |
  |---|---|---|
  | 日 1σ | ±4.57 | 119.05～128.19 |
  | 週 1σ（×√5） | ±10.22 | 113.40～133.84 |
  | 月 1σ（×√21） | ±20.94 | 102.68～144.56 |

  - Layer 0「超跌區，分批佈局」不採用。scan 自己標了 model breach，而且等待區 $346–420 是 12-01 估值基準日從 $209–253 一次跳上來的。依 [[feedback_pct_to_fair_decompose]]，pct_to_fair 大正要先查 base_pe，屬於 R 腳。
  - /vol「偏便宜，傾向買 premium」不採用。依據是 20 日 VRP，換成 10 日窗口就翻面。
  - /bias 的 DR 和 Skew 評分只作描述。DR 水準和趨勢本來就不計分，scan 自己有註明。
  - PW-1.5% 停損（118.2）不採用。牆位收復／跌破不連到決策（紀律 (d)）。
  - /gex「MAGNET 潛在 CW 200」不採用。CW 距現價 16.7 個日 σ，scan 自己標了「距離失效」。

### S_1_3｜TREND：即時層和事件層

**S_1_3_1｜FP（12/02～12/14，9 個 session，從 `flowpatrol_2026_12_03`～`_15.log` 的 unusual 列彙總）**

dir= 是買方側 greek 判決。⇒ 只定**買賣軸**。包裹單裡的 bto／sto 不可信（[[feedback_fp_greek_is_buyside_btosto_unreliable]]），開平倉要靠 ΔOI（[[feedback_open_close_axis_needs_delta_oi]]），本輪**沒核 ladder** [未核]。

| session | 合約（spread） | 內容 | dir | 讀法 |
|---|---|---|---|---|
| 12/02 | Jan'27 170C | bto 19,812（$31.08M） | BUY(greek) | — |
| 12/03 | Jan'27 170C（6366） | bto 20,089 | BUY(greek) | 同一合約連續 3 場出現約 2 萬口 bto |
| 12/04 | Feb'27 150C／Mar'27 155C／165C（5260、5181） | 150C bto 43,502；165C stc 51,366／42,207 | BUY／SELL(greek) | 跌了 7.9% 之後，把 call 履約價下移 |
| 12/04 | Feb'27 120P／215C（5546） | 120P sto 50,391；215C btc 52,594 | SELL／BUY(greek)，⚠名目? | prem 疑似名目金額，不引用金額 |
| 12/07 | Feb'27 145C／155C（5178） | 145C bto 53,649；155C stc 51,652 | BUY／SELL(greek) | call 再往下滾 10 |
| 12/07 | **Apr'27 80P／90P** | bto 37,630／25,158（$29.39M／$28.48M） | **BUY(greek)** | **尾部 put 買方** |
| 12/09 | Feb'27 120P | stc 57,180（$99.96M） | SELL(greek) | 和 12/04 的 sto 50,391 方向衝突，單列不判 |
| 12/10 | Dec18 200P | stc 15,344（$113.99M） | SELL(greek) | 深價內 long put 獲利了結（還有 6 個交易日到期） |
| 12/10 | Jun'27 100P／250C（5386） | 100P stc 19,998；250C sto 20,053 | SELL／SELL(greek) | 包裹單，不推方向 |
| 12/10 | Jan'29 270C | bto 7,341（$38.23M） | BUY(greek) | 長天期 LEAP call 買方 |
| 12/11 | symbol 級 | tot_vol 5,062,413；**tot_oi_chg +687,183**；flow_ratio 8.21 | — | symbol 級數字，不拆方向 |
| **12/14** | Mar'27 150C → **Jan'29 480C**（5371） | 150C stc 10,286（-$19.22M）；480C bto 10,240（$36.69M） | SELL／BUY(greek) | 把近月價外 call 換成超遠月、深價外 call，等於買便宜的凸性 |
| **12/14** | Mar'27 100P → **120P**（5487） | 100P stc 10,817；120P bto 11,066（$26.65M） | SELL／BUY(greek) | **同到期日 put 上移 20**，保護底部從 100 拉到 PW 120 |

- **讀法**
  - **call 側**：多方沒有認輸出場。他們一路把 call 往低履約價、遠月滾。這是追價下修，不是新增看多信念。12/14 的 480C 是彩票型凸性。
  - **put 側**：同時出現三種行為。Apr'27 80P／90P 的尾部買盤（共約 9.7 萬口 bto，跨兩場）、Dec18 深價內 put 獲利了結、12/14 的 put 上移。⇒ **機構避險訊號是存在的**（核心任務「留意機構避險」），而且是往更貼近現價的方向加強。
- **限制**
  - 大額 BuCS／call 換腳的前瞻力是零（[[project_fp_p9_extreme_greek_forward_return]]），只有 C/P 軸有訊息。
  - put 換腳要分 btc 還是 stc（[[feedback_put_closing_not_bullish_split_btc_stc]]）。100P 這一腳 greek 是 SELL、標 stc，可以讀成 long put 平倉後上移。不過包裹單的 bto／stc 標記可能反號，開平倉仍要 ΔOI 確認 [未核]。
- ⇒ 只寫成「**多方 call 往下滾、空方／避險方把 put 往上移並加買尾部**」，**不推方向**。

**S_1_3_2｜外部事件核實（WebSearch 2026-12-15，都是二手媒體）**

- **12/02**：議員批評 Huang 的閉門證詞，收在 $151.72（-3.16%，heygotrade；DT 是 151.83）。
- **12/03**：參院 Banking 聽證。Huang 宣誓承認晶片「possible」被轉運到中國（Axios、Korea Times）。股價盤中來回，DT 收 150.57（-0.83%）。
- **12/04**：報導說 OpenAI 的 annualized revenue 在 11 月底仍是 $50B，和 9 月一樣，AI 晶片和 neocloud 股重挫（Yahoo／heygotrade）。這屬於**需求端敘事**，和公司治理不同軸。
- **10-Q**
  - Yahoo 的標題日期是 **12/07**：「延遲申報的 10-Q 揭露財報內控重大缺失」。
  - heygotrade 寫 **12/10** 的 -5.46%（$125.57）是因為 10-Q 提到出口合規可能被罰款。
  - 兩個來源的日期不一致，本輪沒查 EDGAR 原件確認申報日 [未核]。
- **中國**：11/18 財報電話會上，公司已確認停止出貨 licensed Hopper 到中國，guidance 也已排除這部分（單季約 $2.4B，bdnews24／forklog）。⇒ 這個利空**已經反映在 guidance 裡**，12 月是後續發酵。
- **12/14**：-3.1%，創 52 週低。媒體提到 BofA、Evercore 修正觀點，內容沒查到 [未核]。也有報導說，這一天已經把 Huang 回任 CEO 以來的漲幅全部吐光。
- 依 [[project_nvda_hyperscaler_coupling_frame]]：真正的基本面利空是「巨頭真的砍 capex」。12/04 的 OpenAI 營收停滯屬於**需求端預警**，還不等於 capex 被砍。治理、法務、出口這幾項屬於折價因子，不是 EPS 本身。

**S_1_3_3｜事件層（往前看，紀律 (a)）**

kit catalysts 取數 2026-12-15 09:16 ET（盤前），原樣貼上：

| 日期（ET） | 標的 | 事件 | 反應場次 | 到期／履約價 | 隱含波幅（0.85×straddle） |
|---|---|---|---|---|---|
| 2026-12-17 | MU | 財報 AMC | 2026-12-18 | 2026-12-18 K=740 | ±9.3%（straddle 81.10） |
| 2026-12-18 | NVDA | OPEX quarterly (triple witching) | — | — | — |
| 2027-01-14 | TSM | 財報（窗口外） | — | — | — |
| 2027-02-02 | AMD | 財報（窗口外） | — | — | — |
| 2027-02-24 | NVDA | 財報（窗口外） | — | — | — |
| 2027-03-03 | AVGO | 財報（窗口外） | — | — | — |
| 2027-03-04 | MRVL | 財報（窗口外） | — | — | — |

kit 不抓的事件：
- 宏觀（CPI／FOMC／NFP）本輪沒查 TradingView 經濟日曆 [未核]。
- 12/18 是季度 OPEX，scan 判定「大型 positioning 重置」。DT Top Gamma Exp 是 2027-01-15，所以 12/18 不是 NVDA 最大的 gamma 到期日。12/10 被了結的 Dec18 200P 就是在這個到期日。
- 回顧性事件（12/02～12/14）見 S_1_3_2，不取代上表。

IV 基準（`forecast_ledger.py implied`，09:16 ET 盤前鏈 [未核]），窗口 12/15～12/21 共 5 場，spot 123.62：

| 事件 | IV 隱含 | 取用合約 |
|---|---|---|
| 收破 120（PW） | **57.2%** | 12/21 K=120，IV 60.8% |
| 收破 110 | 15.1% | 12/21 K=110，IV 67.8% |
| 收上 135 | 18.0% | 12/21 K=135，IV 60.2% |

- PW 只在現價下方 2.93%，略小於 1 個日 σ，所以 IV 給收破的機率超過一半。這是**距離造成的**，不是空方訊號。
- IVR 0.685 **不是**財報後的 IV 下修（ER 是 2027-02-24）。它是事件衝擊後從 0.904 回落，近月的 backwardation 仍在。

### S_1_5｜前卡回檢（紀律 (c)）

**[[02-12-2026_NVDA_AUTO_strategy]] S_1（as-of 12/01 收盤 156.63）**

| 前卡宣稱／待辦 | 分類 | 證據（as-of 12/14 收盤） |
|---|---|---|
| W：不建倉、不追進、不接刀 | **成立**（作為處置） | 156.63→123.62（-21.07%）。單一路徑不構成 edge 證據 |
| X：「收破 150 不追空；PW 下移或收破 144.81 就回報重評」 | **條件觸發**；處置本身不含方向宣稱，⇒ 方向面**未檢驗** | 12/04 收 138.63，同場 PW 從 150→140→120。之後續跌到 123.62（-10.8%）。本卡已重評（S_1_4_1） |
| 「PW 150 有效」 | **證偽** | 12/03 移到 140，12/04 移到 120 |
| 「HW 152 只當距離描述」 | **成立**（作為處置） | HW 在 152、150、140 之間來回，距現價超過 20% |
| CW 170「待多場次確認」 | **證偽**（170 是單場噪音） | 12/02 起 9 場都是 200 |
| 「VRP 機械性保持負值」 | **成立** | DT VRP -69.8 |
| 「IVR 下行，保護在變便宜」（描述性） | **證偽** | IVR 0.568→0.904→0.685；Jan15 同 moneyness 每格 +3.5～+9.3pp |
| 「SkewR 0.672 是否維持」 | **證偽** | 12/02 到 0.856 後一路跌到 0.228，現在 0.320，轉成 put 貴 |
| 「KD 100 要確認」 | **部分成立後下移** | 100 維持到 12/04（4 場），12/07 起是 80 |
| IV 基準（12/02～12/08，5 場）：收破 150 為 51.8%、收破 140 為 19.2%、收上 170 為 21.0% | **沒有帳本列**，不評分 | 參照用：收破 150 和收破 140 都在 12/04 發生（138.63）；沒有收上 170。19.2% 的左尾事件實現了 |
| 待驗 (1)：12/02 反應場次和 12/03 聽證後的位置 | **完成** | 12/02 -3.06%、12/03 -0.83%，12/04 才出現 -7.93%。12/04 的主因是需求端報導，不是聽證本身 |
| 待驗 (2)：CW 170 持續性 | **完成** | 見上 |
| 待驗 (3)：解 ladder 核對 ΔOI | **未做** [未核] | 新增要核對的合約：Apr'27 80P／90P、Mar'27 100P／120P、Jan'29 480C、Jan'27 170C |
| 待驗 (4)：美東盤中重跑 mgrid／implied | **未做** [未核] | 本輪仍是盤前 09:16～09:17 ET |
| 預測帳本 | 無列 | — |

**[[23-11-2026_NVDA_strategy]] S_1（人工，11/23 盤中）**

| 前卡宣稱 | 分類 | 證據 |
|---|---|---|
| 「173.73～188.89 是本週上方壓力帶」 | **未檢驗** | 11/24 之後最高收盤 156.63，沒有測到這個帶 |
| 「NVDA 保護不便宜」 | **成立**（描述性） | IVR 0.685；Dec18 -15% 格 89.8% |

**待驗（下一張卡）**
- (1) 12/15～12/21：收盤相對 PW 120、週 1σ 下緣 113.40 的位置；PW 是否在多場次下移；12/18 季度 OPEX 之後 PW／CW 是否重置。
- (2) 解 strike_ladder，核對 Apr'27 80P／90P、Mar'27 100P→120P、Jan'29 480C、Jan'27 170C（連續 3 場約 2 萬口）的 ΔOI，確認是新開倉還是換腳。
- (3) **美東盤中**重跑 mgrid（`--prev` 用本卡 Jan15 行；Dec18 下張卡會到期，改用 Mar19 行）和 `forecast_ledger.py implied`。確認 +5% call 翼抬升是不是盤前報價失真。
- (5) 查 12/14 BofA、Evercore 的動作內容（區分當日動作和 feed 更新，[[feedback_broker_tp_verify_magnitude_base_population]]），以及宏觀日曆（CPI／FOMC）。

Sources:
- [heygotrade — Nvidia Stock Falls 3.1%, Hits 52-Week Low (Dec 14)](https://www.heygotrade.com/en/news/nvidia-nvda-stock-news-december-15-2026/)
- [heygotrade — Nvidia Stock Falls 5.5% on Possible Export Fines (Dec 10)](https://www.heygotrade.com/en/news/nvidia-nvda-stock-news-december-11-2026/)
- [heygotrade — Nvidia Stock Falls 3.2% as Lawmakers Criticize Huang (Dec 2)](https://www.heygotrade.com/en/news/nvidia-nvda-stock-news-december-3-2026/)
- [heygotrade — Nvidia Stock Falls 0.8% to $150.57 (Dec 3)](https://www.heygotrade.com/en/news/nvidia-nvda-stock-news-december-4-2026/)
- [Yahoo Finance — Stock Market Today, Dec. 7: Nvidia Falls After Delayed 10-Q Filing Discloses Material Internal-Control Weaknesses](https://finance.yahoo.com/markets/stocks/articles/stock-market-today-dec-7-225328092.html)
- [Yahoo Finance — Nvidia stock drops amid renewed AI trade jitters](https://finance.yahoo.com/technology/article/nvidia-stock-drops-amid-renewed-ai-trade-jitters-145428155.html)
- [Invezz — Nvidia stock is down 19% in December](https://invezz.com/sg/news/2026/12/15/nvidia-stock-is-down-19percent-in-december-could-its-latest-china-move-make-things-worse/)
- [World Today News — Nvidia Stock Erases All Gains Since Jensen Huang's Return](https://www.world-today-news.com/nvidia-stock-erases-all-gains-since-jensen-huangs-return-amid-export-spy-probe-scrutiny/)
- [Wisevoter — US Stocks Close Lower as AI and Chip Shares Lead Losses](https://wisevoter.com/world/us/2026/12/14/us-stocks-close-lower-ai-chip-losses)
- [Axios — Jensen Huang testimony: "Possible" chips were diverted to China](https://axios.com/2026/12/03/jensen-huang-hearing)
- [Korea Times — Takeaways from Nvidia CEO Jensen Huang's grilling by US senators](https://www.koreatimes.co.kr/world/20261204/takeaways-from-nvidia-ceo-jensen-huangs-grilling-by-us-senators)
- [Boston 25 News — Jensen Huang latest](https://www.boston25news.com/news/latest-jensen-huang/LOVW6NFZL467DHDMBCVKNQV4LY/)
- [bdnews24 — November 18, 2026 (Hopper China shipment halt)](https://bdnews24.com/business/pyentjtvr9)
- [forklog — Nvidia halts shipments of US-approved AI chips to China](https://forklog.com/en/nvidia-halts-shipments-of-us-approved-ai-chips-to-china-amid-spy-scandal/)
