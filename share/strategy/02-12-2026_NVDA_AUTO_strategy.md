> 🔒 分享版：已移除個人持倉／部位／保護與帳戶資訊（shareana rule3）。

# NVDA 策略卡（自動，FP 落地後 TREND2+TREND）

## S_1｜AUTO NVDA TREND2+TREND 21:49｜12/01 收 156.63（+2.67%），連 3 場站上 PW 150、高於 HW 152 +3.0%；DT CW 200→170 只有 1 場（週二場次，可能是換源），待多場次確認；IVR 0.688→0.568、SkewR 0.384→0.672；FP 在 Jan'27 180C 平倉 22,342 口，同場有 Jun'27 155C/190C BuCS 和 Jan'29 200C 買單；Huang 閉門作證 12 小時遭兩黨批評，結束時已收盤，股價還沒反應

> **資料 as-of**：2026-12-02 21:49 GMT+8（08:49 ET），美股**盤前**。
> - **最後一個真收盤**：12/01 **$156.63**。來源是 DT `SPX_data-table_2026-12-02.csv` 第 3057 行的 Previous Close。meta 寫 `sg_quote_date=2026-12-01`，fetched_at 2026-12-02 21:02:58 GMT+8。同一行的 Current Price 156.72 性質不明（08:02 ET 取數），本卡**不當現價用**。
> - **前一場**：11/30 收 $152.55，來源是 DT `SPX_data-table_2026-12-01.csv` 第 3197 行，本次重讀過。
> - **scan**：`02-12-2026_NVDA_scan_result.md`（21:05:59），`v4/synth/dt td=2026-12-01`，和 DT 是同一場次。檔頭有警告：daemon 記憶體落後磁碟 1 檔（`tasks/sg_auto_chain.py`）。
> - **FP**：`flowpatrol_2026_12_02.log` parsed 2026-12-02T21:02:28。publish 日 12/02，**session_date 12/01**（age=1td）。`data_quality: OK (prem_implausible×13)`，被標的全是 XSP，NVDA 沒被標。
> - **kit／ledger**：catalysts、moneyness、`forecast_ledger.py implied` 都在 2026-12-02 08:51 ET **盤前**取數 ☐。kit 用的 spot 是 156.67（yfinance 快取）。
>
> **前卡**：find 掃了 `ls_strategy/` 和各年月子目錄。最新 AUTO 卡是 [[01-12-2026_NVDA_AUTO_strategy]] S_1（as-of 11/30 收盤），最新人工卡是 [[23-11-2026_NVDA_strategy]]。沿用觸發表前，已在 S_1_4_1 重驗體質。

### S_1_1｜TL;DR

1. **價格**：12/01 收 156.63，比 11/30 高 +2.67%（DT；FP 的 1dR 是 2.68%）。這是連續第 3 場收在 PW 150 上方。scan 進場條件 (4)「2 日站穩 V4 PW」顯示 ✅（連續站穩 3 日）。各參照位的距離（以 156.63 計）：

   | 參照位 | 價位 | 距離 | 來源 |
   |---|---|---|---|
   | 週 VWAP | 157.41 | +0.50%（價在其下） | scan 02-12 |
   | KG | 160 | +2.15% | DT 12-02 |
   | HW | 152 | -2.96% | DT 12-02 |
   | PW | 150 | -4.23% | DT 12-02 |
   | VAL | 169.08 | +7.95% | scan VP |
   | **CW（新）** | **170** | +8.54% | DT 12-02，**只有 1 場** |
   | CW（舊）／Large Call OI | 200 | +27.69% | DT 12-01／synth |
   | 週 1σ | 144.81～168.45 | -7.54%／+7.54% | IM 5.284×√5，見 S_1_2 (5) |
   | ATR 停損 | 132.5 | -15.4% | scan（as-of 11/30） |

2. **結構（DT session 12/01）**
   - PW 150 已連 **12 場**不變。HW 152 連 **4 場**。
   - **CW 從 200 跳到 170**，KD 從 110 移到 100。這只是單場變動，而且是**週二場次**，可能是換源造成的跳動（[[reference_sg_levels_as_of_trade_date_not_filename]]）。⇒ 要等 12/02、12/03 兩場確認，現在**不當作牆位依據**。
   - scan 也警示 synth HVP 194 和 V4 CW 170 分歧 14.1%。
3. **vol（DT）**
   - IVR 0.688→**0.568**，1M IV 58.72%→**53.45%**（-5.27pt），GarchR 0.525→0.435。IVR 已連 3 場下降。
   - **SkewR 0.384→0.672**。SkewR 高代表 call 相對貴（[[feedback_skew_rank_direction_high_means_call_expensive]]）。NE Skew -0.0772→-0.0327。和 FP 的 call 側大單同向，但只作描述。
   - VRP 是 53.45-127.75＝**-74.3pt**，仍是 RV 窗口造成的假象。
4. **FP（session 12/01）**：本場 NVDA 重新出現大單。
   - Jan'27 180C：**stc 22,342**，屬於多方了結。
   - Jan'29 200C：bto 5,001 口，40.95M。
   - symbol 級 tot_oi_chg 從前兩場的負值翻成 **+170,515**。
   - 形態像是把近月 call 往後展期成更長天期的 call 結構。開平倉要靠 ΔOI 才能確定，本輪沒核對 ☐。
   - 依 [[project_fp_p9_extreme_greek_forward_return]]，大額 BuCS 的前瞻力是零。⇒ 只描述，不推方向。
5. **事件**：12/1 Huang 閉門作證約 12 小時。兩黨議員都批評他回答不足；Mast 說他「willful blindness」，最常見的回答是「I do not recall」。作證從 09:00 ET 開始，**結束時已收盤**，⇒ 12/01 收盤價還沒反映這些批評，**12/02 才是反應場次**。
   - 12/02：Teter 閉門訪談，也是 ER 後 T+10。
   - 12/03 10:00 ET：參院 Banking **公開**聽證。
   - 12/04：NFP。
   - 站上 PW／HW、CW 下移都只是狀態描述（紀律 (d)）。
   - A 腳需要 IVR<0.5，現在是 0.568，還沒成立。
   - R 腳要等今天的 T+10 共識，以及 12/03 公開聽證的結果。
7. **預測帳本：不寫**。IV 基準（盤前鏈 ☐），窗口 12/02～12/08 共 5 場：收破 150 為 51.8%，收破 140 為 19.2%，收上 170 為 21.0%。我方說不出偏離 IV 的依據。

**縮寫**

| 縮寫 | 全名（說明） |
|---|---|
| DT | SG data_table（牆位 SSOT） |
| v4／synth | SG history_v4／synth_oi 落地檔 |
| FP | flowpatrol（SG 期權流向日報） |
| PW／CW／HW／KG／KD | Put Wall／Call Wall／Hedge Wall／Key Gamma Strike／Key Delta Strike |
| HVP／LVP | synth 最負 gamma 價位／synth 最正 gamma 價位 |
| DR／GR | Delta Ratio／Gamma Ratio |
| IVR／SkewR／GarchR | IV Rank／Skew Rank（高＝call 貴，低＝put 貴）／Garch Rank |
| NE Skew | Next Expiration Skew（最近到期的偏斜） |
| RV／VRP | 實現波動／IV - RV |
| IM | Options Implied Move（SG 欄位，日 σ，不是財報 IM） |
| DPI | Dark Pool Index（暗池指標，只當資訊欄） |
| ADX／ATR | Average Directional Index／Average True Range |
| BuCS／BePS | Bull Call Spread／Bear Put Spread |
| bto／sto／btc／stc | 買進開倉／賣出開倉／買進平倉（空方回補）／賣出平倉（多方了結） |
| ΔOI | 未平倉量跨日變化 |
| ER／T+10 | 財報／財報後第 10 個交易日 |
| NFP／FOMC／OPEX | 非農就業／聯準會利率決議／月選擇權到期日 |
| W／R／A／X | 觸發表腳名：等待／重估／再進場／破位 |
| kit／mgrid | `bin/strategy_card_kit.py`／kit 輸出的同 moneyness IV 格線 |
| HFT | High-Frequency Trading（高頻交易） |

### S_1_2｜TREND2：跨日框架

**DT 結構表**。as-of 用 Previous Close 還原場次。11/23～11/27 沿用前卡 S_1_2 的表；11/30 讀自 DT 12-01 第 3197 行；12/01 讀自 DT 12-02 第 3057 行。兩行都是本次重讀。

| session | 收盤 | KG | KD | HW | CW | PW | 1M IV | 1M RV | VRP | IVR | GarchR | SkewR | P/C OI | IM |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 11/24 | 155.38 | 160 | 110 | 156 | 200 | 150 | 66.23% | 123.40% | -57.2 | 0.859 | 0.875 | 0.144 | 0.862 | 6.50 |
| 11/25 | 149.30 | 160 | 110 | 152 | 200 | 150 | 70.52% | 120.70% | -50.2 | 0.957 | 0.751 | 0.176 | 0.852 | 6.65 |
| 11/27 | 150.49 | 160 | 110 | 152 | 200 | 150 | 65.17% | 123.65% | -58.5 | 0.835 | 0.631 | 0.484 | 0.850 | 6.19 |
| 11/30 | 152.55 | 160 | 110 | 152 | 200 | 150 | 58.72% | 130.39% | -71.7 | 0.688 | 0.525 | 0.384 | 0.851 | 5.65 |
| **12/01** | **156.63** | 160 | **100** | 152 | **170** | 150 | **53.45%** | **127.75%** | **-74.3** | **0.568** | **0.435** | **0.672** | 0.867 | **5.28** |

12/01 的其他欄位（DT 12-02 第 3057 行）：
- 股票量 105.18M（11/30 是 105.16M）。
- Call／Put Volume 2,220,563／1,167,463（11/30 是 1,451,593／879,508）。call 量 +53%，put 量 +33%。
- GR 1.1809，DR -0.8844（11/30 是 1.05／-0.7573）。
- Call Γ -1,304,461,814，Put Γ -1,104,595,290。
- NE Skew -0.0327，Skew -0.0281。
- DPI 39.62，只當資訊欄。
- Top Gamma Exp 印 2026-12-19、Top Delta Exp 印 2026-12-05。依 [[feedback_top_gamma_delta_exp_caliber_split]]，該欄帶時區偏移，實際是 **12/18 OPEX** 和 **12/04 週五**（NFP 當天）。前一版的 Top Delta Exp 是 2029-01-19，這次大幅移近。

- **(1) 牆位持續性**
  - PW 150 連 12 場，有效。HW 152 連 4 場（11/25 起）。現價高於 HW +2.96%，已超出 scan 給的水位誤差帶 ±1.2%。⇒ 「站上 HW」可以當**狀態**描述，但依 [[project_gamma_sign_flip_sr_falsified]]，不推論 regime 會翻正。
  - **CW 170**：前 11 場以上都是 200，這次單場跳到 170。三點保留：
    - 只有 1 場，不符合多場次持續性（[[feedback_wall_levels_ssot_sg_data_table]]）。
    - 12/01 是週二場次，有換源假跳動的前例。
    - synth Large Call OI strike 仍是 200（scan /positioning），synth HVP 是 194。
    - ⇒ 上方參照**同時列 170 和 200**，下一張卡確認。
  - KD 從 110 移到 100，和 synth Large Put OI strike 100 一致。也是單場，只描述。
- **(2) vol 狀態**
  - 1M IV 已連 3 場下降：65.17→58.72→53.45，累計 -11.7pt。IVR 0.835→0.688→0.568。保護在變便宜，IVR 已接近 A 腳的 0.5 門檻。
  - SkewR 0.672 是近 6 場最高。SkewR 高代表 call 相對 put 變貴。和 call 量 +53%、FP 的 call 側大單同向。⇒ 只描述「事件窗中 call 需求相對升溫」，不推方向。
  - 期限結構：scan 的 IV Slope（NE 45）是 -2.59，屬於 backwardation（近月 IV 高於遠月）。scan 判斷這不是財報型 backwardation，近週事件溢價仍在。
  - RV 127.75% 從 130.39% 微降，窗口仍含 11/20、11/23 的跳空。⇒ VRP 機械性保持負值的宣稱延續。
- **(3) 價格結構（scan 02-12，12/01 場次）**
  - ADX 45.19（11/27 是 47.25），scan 判空方主導。
  - 週 VWAP 157.41，價在它下方 0.50%。
  - VP：POC 211.18、VAH 243.37、VAL **169.08**（前卡是 174.03，120 日窗口在滾動）。VAL 和 CW 170 相距 0.5%，scan 註明這類疊合的回放反轉率接近隨機，不加信心。
- **(4) synth 布局（scan /positioning）**
  - P/C OI 0.87。Act 0.07，比 11/27 的異常值 0.60 低很多。
  - synth LVP 雙峰跳動（近 10 列大跳 3 次），不判遷移。
- **(5) IM 區間**（以 156.63 為中心，IM 5.284 是日 σ 換算，只作描述）

  | 尺度 | ±幅度 | 區間 |
  |---|---|---|
  | 日 1σ | ±5.28 | 151.35～161.91 |
  | 週 1σ（×√5） | ±11.82 | 144.81～168.45 |
  | 月 1σ（×√21） | ±24.22 | 132.41～180.85 |

  - /vol「偏便宜，傾向買 premium」不採用。依據是 VRP，而 VRP 是 RV 窗口假象。
  - /gex「PIN：正 gamma」不採用。這是 HW 代理判讀，gamma 翻轉 S/R 已證偽。
  - PW-1.5% 停損（147.8）不採用。

### S_1_3｜TREND：即時層和事件層

**S_1_3_1｜FP（session 12/01，`flowpatrol_2026_12_02.log`）**

| 列（行號） | 合約 | 內容 | dir | 讀法 |
|---|---|---|---|---|
| top_delta 110、unusual 263 | Jan15'27 180C | **stc 22,342**，sto 931；d$ -156.62M；oi= 15,650 | SELL(greek) | 多方了結。180C 的 DTE 是 44，不屬於 DTE≤5 的機械性平倉 |
| top_delta 111、largest_premium 177、unusual 252 | Jun17'27 155C | bto 13,162，btc 15；buy_prem 64.59M；oi= 18,763 | BUY(greek) | BuCS 的長腳 |
| unusual 261 | Jan19'29 200C | bto 5,001，sto 139；buy_prem 40.95M | BUY(prem) | 長天期 LEAP call 買方。證據等級是 prem，低於 greek |
| heavy_daytrade 309 | symbol 級 | tot_vol 3,388,521；abs_synth_oi_chg 582,479；**tot_oi_chg +170,515**；flow_ratio 5.82 | — | 前兩場是 -278,007、-338,531，本場翻正。symbol 級數字，不拆方向 |

- **讀法**：同一場出現三件事：近月 Jan'27 180C 被平倉 22,342 口；更長天期的 Jun'27 155C/190C BuCS 新增 13,162／10,117 口；更遠的 Jan'29 200C 買 5,001 口。形態接近「近月 call 了結，再拉長天期、壓低成本重建」。
- 但這有三個限制：
  - bto／sto 在包裹單中不可靠，greek 只能定買賣軸（[[feedback_fp_greek_is_buyside_btosto_unreliable]]）。
  - 開平倉軸只能靠 ΔOI 確定（[[feedback_open_close_axis_needs_delta_oi]]）。12/01 的 ladder 還沒落地；11/30 的 ladder 本輪沒解（讀檔權限受限）☐。
  - 大額 BuCS 的前瞻力是零（[[project_fp_p9_extreme_greek_forward_return]]）。
- 依 [[feedback_13f_is_lagging_not_entry_signal]] 同樣的精神，這些履約價（155、190、200）不是進場價。

**S_1_3_2｜外部事件核實（WebSearch 2026-12-02）**

- **12/1 閉門訪談**：對象是眾院 Foreign Affairs 和 China select 兩個委員會，宣誓作答，時長約 12 小時。AP 系報導說「約 12 小時」，也有報導寫「超過 11 小時」。
  - Mast（Foreign Affairs 主席）說 Huang 對國安風險「willful blindness」，最常見的回答是「I do not recall／I don't know」。
  - 委員會稿件說，Huang 承認曾把裝置留給一名疑似中方人員（Alice Huang）無人看管。
  - 也有報導說 Huang 透露政府曾向 NVIDIA 募款，用於白宮宴會廳。民主黨表示 1 月接掌國會後會追查。
  - 逐字稿將會公布，目前還沒釋出。
  - NVIDIA 回應：這是公司持續對政府透明的一環。
- **時序**：訪談 09:00 ET 開始、約 12 小時，⇒ 結束約在 21:00 ET，**晚於 12/01 收盤**。12/01 的 +2.67% 發生在作證進行中，**還沒反映**議員的負面評語。⇒ 12/02 才是反應場次。
- 12/02 Teter 閉門訪談、12/03 參院 Banking 公開聽證：本輪沒找到日程變動的報導，沿用前卡 ☐。
- 10-Q／NT 10-Q：本輪沒查 EDGAR ☐。

**S_1_3_3｜事件層（往前看，紀律 (a)）**

kit catalysts 取數 2026-12-02 08:51 ET（盤前），原樣貼上：

| 日期（ET） | 標的 | 事件 | 反應場次 | 到期／履約價 | 隱含波幅（0.85×straddle） |
|---|---|---|---|---|---|
| 2026-12-09 | AVGO | 財報 AMC | 2026-12-10 | 2026-12-11 K=340 | ±8.0%（straddle 32.25） |
| 2026-12-17 | MU | 財報 AMC | 2026-12-18 | 2026-12-18 K=730 | ±11.9%（straddle 102.85） |
| 2027-01-14 | TSM | 財報（窗口外） | — | — | — |
| 2027-02-02 | AMD | 財報（窗口外） | — | — | — |
| 2027-02-24 | NVDA | 財報（窗口外） | — | — | — |
| 2027-03-04 | MRVL | 財報（窗口外） | — | — | — |

kit 不抓的事件：

| 日期（ET） | 事件 | 出處 |
|---|---|---|
| 12/01 盤後 | Huang 閉門訪談結束，議員批評；反應場次是 12/02 | WebSearch（NPR、ABC7、Fox、WJTV） |
| 12/02 | Teter 閉門訪談；NVDA ER 後 T+10；MRVL 財報反應場次（12/01 AMC） | 前卡；前卡的 kit 表 |
| 12/03 10:00 ET | **Huang 參院 Banking 公開聽證** | 前卡（WebSearch 12/01） |
| 12/04 | NFP；DT Top Delta Exp（12/04 週到期） | 前卡；DT 12-02 |
| 12/09 | FOMC | 沿用前卡，本輪未重讀 ☐ |
| 12/18 | OPEX（DT Top Gamma Exp）；MU 財報反應場次 | DT 12-02；kit |

- IV 基準（`forecast_ledger.py implied`，08:51 ET 盤前鏈 ☐），窗口 12/02～12/08 共 5 場，spot 156.67：

  | 事件 | IV 隱含 | 取用合約 |
  |---|---|---|
  | 收破 150（PW） | 51.8% | 12/09 K=150，IV 70.9% |
  | 收破 140 | 19.2% | 12/09 K=140，IV 73.0% |
  | 收上 170（新 CW，未確認） | 21.0% | 12/09 K=170，IV 61.1% |

- 取用合約的 IV 介於 61～73%，DT 1M IV 是 53.45%。差距反映 12/03 聽證和 12/04 NFP 的近週事件溢價，也可能有盤前報價失真。⇒ 三個機率只當參考。
- IVR 0.568 **不是**財報後的季節性下修（ER 已過 T+10）。它是事件衝擊後的回落，近週的事件溢價仍在期限結構裡。

### S_1_5｜前卡回檢（紀律 (c)）

**[[01-12-2026_NVDA_AUTO_strategy]] S_1（as-of 11/30 收盤）**

| 前卡宣稱／待辦 | 分類 | 證據（as-of 12/01 收盤） |
|---|---|---|
| W：不建倉、不追進、不接刀 | 規則；**未檢驗** | 152.55→156.63（+2.67%），單一場次，不構成 edge 證據 |
| X：「收破 150 不追空」 | **未檢驗** | 沒有收破 150，條件沒被測到 |
| 「PW 150 有效」 | **成立**（只指牆位本身） | 12 場都是 150 |
| 「HW 152 只當距離描述」 | **成立**（作為處置） | 第 4 場停在 152 |
| 「VRP 在 12 月中下旬前機械性保持負值」 | **成立**（到目前為止） | DT VRP -74.3 |
| 「保護從高檔回落但仍偏貴」（描述性） | **成立**，回落延續 | IVR 0.688→0.568，1M IV -5.27pt |
| 「CW 200 長期不動」 | **待確認**（單場反例） | 12/01 印 170。週二場次、只有 1 場，還不能判證偽 |
| 「symbol 級 OI 連兩場淨減，不給方向」 | 處置**成立** | 本場翻成 +170,515，再次證明單場 symbol 級數字不能當方向 |
| 「12/04 K=137 的 IV 115.9% 可能是盤前失真」（源自 30-11 卡） | **未檢驗** | 本輪沒查該合約 |
| IV 基準：12/1～12/7 收破 140 為 27.3%、收上 165 為 34.3% | 窗口未結束；**沒有帳本列** | 只是 IV 參照，不是我方預測，不評分 |
| 待驗 (1)：作證後的位置 | **部分完成** | 12/01 收在 PW、HW 上方，PW 沒下移，SkewR 上升到 0.672。但閉門證詞結束於盤後，⇒ 「作證後的價格反應」**未檢驗**，12/03 公開聽證也還沒發生 |
| 待驗 (2)：補當日 scan | **完成** | `02-12-2026_NVDA_scan_result.md`（td 12/01）：ADX 45.19、週 VWAP 157.41、條件 (4) ✅ 連續站穩 3 日 |
| 待驗 (3)：10-Q／NT 10-Q | **未做** ☐ | — |
| 待驗 (4)：解 ladder 核對 ΔOI | **未做** ☐ | 讀檔權限受限。新增要核對的合約：Jan'27 180C、Jun'27 155C／190C、Jan'29 200C |
| 待驗 (5)：美東盤中重跑 mgrid／implied | **未做** ☐ | 本輪仍是 08:51 ET 盤前 |
| 預測帳本 | 無列 | — |

**[[23-11-2026_NVDA_strategy]] S_1（人工，11/23 盤中）**

| 前卡宣稱 | 分類 | 證據 |
|---|---|---|
| 「173.73～188.89 是本週上方壓力帶」 | **未檢驗** | 11/24 之後最高收盤 156.63，沒有測到這個帶 |
| 「NVDA 保護不便宜」 | **成立**（描述性），程度持續緩解 | DT IVR 0.568 |

**待驗（下一張卡）**
- (1) 12/02 的反應場次（證詞負評）和 12/03 公開聽證之後：收盤相對 PW 150、HW 152、週 VWAP 157.41 的位置；SkewR 0.672 是否維持。如果收破 144.81，或 PW 下移，回報後重評。
- (2) **CW 170 的持續性**：看 DT 12/02、12/03 兩場是否維持 170；KD 100 同樣要確認。
- (3) 解 strike_ladder（11/30 和 12/01 的 OI），核對 Jan'27 180C 平倉 22,342 口、Jun'27 155C／190C、Jan'29 200C 的 ΔOI，確認是新開倉還是換腳。
- (4) **美東盤中**重跑 mgrid（`--prev` 用本卡兩行，Jan15 那行是乾淨基準）和 `forecast_ledger.py implied`。

Sources:
- [NPR — Lawmakers describe 'willful blindness' by Nvidia's Huang about national security](https://www.npr.org/2026/12/01/nx-s1-6059384/congress-nvidia-jensen-huang-hearings)
- [ABC7 — House lawmakers criticize Nvidia CEO Jensen Huang's testimony after marathon behind-closed-doors interview](https://abc7news.com/story/cross-party-bickering-precedes-nvidia-ceo-jensen-huangs-interview-hill/20106367/)
- [WJTV — Nvidia's Jensen Huang wraps marathon 12-hour interview, but leaves lawmakers frustrated](https://www.wjtv.com/washington/washington-dc/nvidias-jensen-huang-wraps-marathon-12-hour-interview-but-leaves-lawmakers-frustrated/)
- [Fox News — Nvidia CEO Jensen Huang takes hits from lawmakers after marathon closed-door interview](https://www.foxnews.com/live-news/nvidia-jensen-huang-ai-trump-december-2)
- [HuffPost — Jensen Huang Admitted To Leaving Devices Alone With Suspected Chinese Asset, House Foreign Affairs Chair Says](https://www.huffpost.com/entry/jensen-huang-nvidia-house-interview_n_6b0f9000e4b0df7d9582f1f1)
- [NBC News — Nvidia CEO Jensen Huang begins a week of congressional testimony](https://www.nbcnews.com/business/corporations/nvidia-jensen-huang-congressional-testimony-rcna612061)
