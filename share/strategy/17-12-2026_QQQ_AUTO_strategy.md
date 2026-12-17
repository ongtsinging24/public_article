> 🔒 分享版：已移除個人持倉／部位／保護與帳戶資訊（shareana rule3）。

# QQQ 策略卡（自動，FP 落地後 TREND2+TREND）

## S_1｜AUTO QQQ TREND2+TREND 22:23
# QQQ 策略卡：TREND2 → TREND → SAVEST

## S_1｜AUTO QQQ TREND2+TREND 22:23｜QQQ 12-16 收 638.85，反彈 +1.97%，但仍在 VT/PW 650 下方、負 gamma 未換；判讀是負 gamma 下的反彈修復段，偏多但未確認。收 ≥ 652 才算換制度，收 < 626.53 代表反彈失敗

### S_1_1 TL;DR

1. **現價與 regime**：QQQ **638.85**（12-16 收盤，as-of 來源是 DT 12-17 檔 Previous Close，與 scan_result 22:08 TPE 的結構日收盤一致）。台北 22:23 是美股盤前，本輪沒有 QQQ 盤中報價。FN 12-17 AM（07:00 ET）寫期貨 +125bps。
   - 前兩場路徑：12-14 收 631.80 → 12-15 收 626.53（−0.83%）→ 12-16 收 638.85（+1.97%）。領漲的是半導體：FP px 欄 SOXX 1dR +6.46%、SMH +5.42%、MU +7.74%。
   - 現價仍在 PW＝HW＝KGS＝VT 650 之下，MO ZG 652。MO dealer GEX −$0.74B，屬負 gamma。scan 危險旗幟寫「連續 5 日跌破 MO PW」。
   - **單向判讀**：這是負 gamma 制度裡的反彈修復，方向偏多，但還沒換制度。依據有三：DT P/C OI 從 1.1036（12-14 檔）降到 1.0635（12-17 檔），put 倉在退；FN 12-17 把 SPX Pivot 從 7,200 下修到 6,980，並寫「vol 收縮會推升」；12-18 是 FN 所稱史上最大 OPEX。
3. **FP（session 12-16）**：QQQ 沒有機構列，只有 heavy_daytrade 一列，flow_ratio 26.69，前卡是 22.86，HFT 主導更明顯。前卡「Mar'27 590P 前移到 Dec31 620P」的讀法本輪**仍未驗**：FP 缺席不等於平倉，而 strike_ladder 本輪沒取到權限讀檔。
5. **預測帳本：不寫。** 本輪 IV 是 09:25 ET 盤前 chain，形狀壞掉：Dec18 ATM 15.1%，+5% 格卻是 40.8%。沒有可信的 IV 基準，我方也沒有能偏離 IV 的獨立依據。

**縮寫對照**
- PW／CW／HW = Put Wall／Call Wall／Hedge Wall（SG 賣權牆／買權牆／避險牆）
- KGS = Key Gamma Strike（gamma 最大履約價）
- KDS = Key Delta Strike（delta 最大履約價）
- ZG = Zero Gamma（gamma 正負翻轉價）；ZG_SELF＝ROMA 自算翻轉點
- VT = Vol Trigger（SG 波動閘；價在其下時 dealer 助漲殺跌）
- DT = SG data_table（牆位 SSOT）
- MO = SG keyLevels／dealer 模型口徑
- FN = SpotGamma Founder's Note（創辦人日報）
- FP = SpotGamma FlowPatrol（機構流向日報）
- HIRO = SG 即時 delta 流向指標
- OPEX = Options Expiration（12-18 三巫日；12-31 季度到期）
- IVR = IV Rank（隱含波動百分位）
- RV = Realized Vol（實現波動）
- VRP = Volatility Risk Premium（IV − RV）
- OIM = Options Implied Move（SG 日 σ，不是財報 IM）
- AMC = After Market Close（盤後財報）
- bto／btc／sto／stc = buy-to-open／buy-to-close／sell-to-open／sell-to-close（開平倉四軸）
- BuPS = Bull Put Spread（賣高買低 put 的信用價差）
- mgrid = `strategy_card_kit.py` 的同 moneyness IV 格
- ATR = Average True Range（平均真實波幅）
- `CC` = Claude 判讀

### S_1_2 TREND2 跨日框架（`log_gen_by_roma/scan_section/17-12-2026_QQQ_scan_result.md`，22:08 TPE；結構日 12-16；sg td＝12-16）

**牆位持續性（DT，SSOT；`spotgamma_report/auto/data_table/SPX_data-table_<檔日>.csv` 的 QQQ 列，as-of 用 Previous Close 還原）**

| DT 檔 | as-of 收盤日 | Prev Close | KGS | KDS | HW | CW | PW |
|---|---|--:|--:|--:|--:|--:|--:|
| 12-08 | 12-07 | 644.08 | 650 | 655 | 650 | 655 | 650 |
| 12-09 | 12-08 | 649.66 | 650 | 655 | 650 | 660 | 650 |
| 12-10 | 12-09 | 653.81 | 650 | 655 | 650 | 660 | 650 |
| 12-11（12-12 檔逐欄相同，是重複檔） | 12-10 | 632.60 | 650 | 655 | 650 | 655 | 650 |
| 12-14 | 12-11 | 640.41 | 650 | 655 | 650 | 655 | 650 |
| 12-15 | 12-14 | 631.80 | 650 | 655 | 650 | 655 | 650 |
| 12-16 | 12-15 | 626.53 | 650 | 655 | 650 | 655 | 650 |
| 12-17 | 12-16 | **638.85** | 650 | 655 | 650 | **660** | 650 |

- **PW／KGS／HW 650 在上表 8 個不同場次都沒動**（12-01、12-06 檔也是 650），是高持續性水位，也是現在的上方壓力（scan：「Put Wall 轉壓力，需站回才重新偏多」）。
- CW 在 655 和 660 之間來回：12-09～12-10 是 660，12-11～12-16 是 655，12-17 檔又變 660。**只有一個場次，不當成牆位上移**，維持「CW 655／660 擺動帶」的讀法。
- MO 水位：ZG 從 654 降到 652（scan /gex），ZG_SELF 從 655.63 降到 652.89（前卡是 657.42）。次期 ZG_SELF 656.20。翻正帶從前卡的 654–660 **下移到 652–656**。

**結構趨勢（DT＋scan /positioning）**
- **P/C OI（DT）**：1.1306（12-10 檔）→ 1.1036（12-14 檔）→ 1.0834 → 1.0651 → **1.0635**（12-17 檔），連續下降，put 未平倉占比在退。這和 FN 12-14 起「downside positioning has been eviscerated」的描述同方向。
- Large Call／Put OI strike 是 655／645，20 場不變。scan 把 645 標成「支撐已跌破，視為上方套牢帶」。
- **DR 不判**：近 20 場窗內 Put Δ 從 +1093.2M 換號到 −480.9M，scan 註明「abs 比值換號前後不可比」，DR 已歸 0。
- Gamma Notional 均值 −906M → −1,316M，負 gamma 加深。Dealer 近 5 日 Net GEX 從 −$4.68B 到 −$4.47B，scan 判「負 gamma 制度穩定」。真 gamma 剔除最近到期後仍為負，沒有近月幻象。
- synth LVP 543 與 MO PW 650 分歧 16.5%，scan 已降級，**不採用**。

**波動（DT 12-15／12-16／12-17 三檔＋scan /vol）**

| DT 檔 | 1M IV | 1M RV | VRP | IVR | Garch Rank | Skew Rank |
|---|--:|--:|--:|--:|--:|--:|
| 12-15 | 27.57% | 40.83% | −13.3pt | 0.493 | 0.462 | 0.252 |
| 12-16 | 27.91% | 39.79% | −11.9pt | 0.506 | 0.418 | 0.420 |
| 12-17 | 27.09% | 39.54% | −12.5pt | 0.474 | 0.412 | **0.508** |

- VRP 仍為負，IV 低於 RV，scan /vol 判「premium 偏便宜，偏買方、避免裸賣／credit spread」。
- IV slope 仍是 backwardation（NE 45 −0.59），而且不是財報型，scan 判「IV crush 前提不成立」，不賣 straddle／condor。
- NE skew 25Δ/95Δ 是 +13.9pt（前卡 +10.7pt），年化 +15.3pt。



### S_1_3 TREND 即時／事件層

**FP 12-17（session 12-16；`spotgamma_report/auto/flowpatrol/flowpatrol_2026_12_17.log`，parsed 22:02 TPE）**

| 列 | 合約 | bto | btc | sto | stc | dir | 讀法 |
|---|---|--:|--:|--:|--:|---|---|
| p17:278 | QQQ heavy_daytrade | — | — | — | — | — | tot_vol 9,141,349、flow_ratio 26.69。HFT 主導，gamma 訊號要大幅折扣 |
| idx:70–71 | SPX Jan29'27 5200P／5300P | 60,513／8 | 0 | 8／60,494 | 0 | none·勿判 | 包裹單，價外約 −25%。bto/sto 可能反號，**不判方向** |
| idx:73–74 | SPY Jan22'27 750C／755C | 297／0 | 57,962／0 | 0／215 | 0／57,975 | none·勿判 | call 價差整組平倉，量級對等 |
| idx:65–69 | IWM Dec31 260P stc 34,221 → Jan15 246P／247P bto 35,920／34,843 | | | | | BUY(greek)（246／247P） | IWM put 往後滾、履約價下移，不是 QQQ |
| top_delta:116 | SMH Mar19'27 400P | — | — | — | — | BUY(greek) d$ −258.31M | 半導體在 +5.42% 的當天加左尾保護 |

- `CC`：**QQQ 本場沒有機構列**。依「FP 缺席不等於倉位被平」，前卡 Dec31 620P 的滾倉讀法不升也不降，維持待驗。
- 同場指數層的訊號是**平倉為主**：SPY call 價差平倉、IWM put 往後滾。vendor narrative 寫「SPX net delta +$3.7B（99th %ile）來自 index put unwinds」，這是 AI 衍生層，只當 context。但它和 DT 的 P/C OI 連降同方向。
- 半導體出現「漲勢中同時加保護」的組合：SMH 400P 買方，SOXX Jan 160C 以 sto 72,236 換成 Feb 160C 的 BUY。這是向後滾 call，不是撤多。

**catalyst（`strategy_card_kit.py catalysts QQQ --until 2026-12-31`，取數 2026-12-17 09:25 ET）**

| 日期（ET） | 標的 | 事件 | 反應場次 | 到期／履約價 | 隱含波幅（0.85×straddle） |
|---|---|---|---|---|---|
| 2026-12-17 | MU | 財報 AMC | 2026-12-18 | 2026-12-18 K=800 | ±6.9%（straddle 65.40） |
| 2026-12-18 | QQQ | OPEX(三巫) | — | — | — |
| 2026-12-31 | QQQ | OPEX(年底) | — | — | — |
| 2027-01-27 | MSFT | 財報（窗口外） | — | — | — |
| 2027-01-28 | AAPL | 財報（窗口外） | — | — | — |
| 2027-02-24 | NVDA | 財報（窗口外） | — | — | — |
| 2027-03-03 | AVGO | 財報（窗口外） | — | — | — |
| — | QQQ | 財報（下次未公告） | — | — | — |

宏觀與到期補充（`log_gen_by_roma/founders_digest/17-12-2026_founders_AM.md`）：
- 12-17 初領失業金 08:30 ET（本輪未讀到數字）。
- 12-18 OPEX，FN 稱「largest OPEX ever」。MU 財報反應和 OPEX 落在同一場。
- 12-24 半日市，12-25 休市，12-31 季度 OPEX。

**FN 重點（12-16 PM＋12-17 AM）**
- **SPX Pivot 從 7,200（12-10 設定）下修到 6,980（12-17 更新）**。SPX 12-16 收 6,974.08（DT 12-17 檔），只比新 Pivot 低 6 點，也還在 DT PW／KGS 7,000 之下。12-15 收 6,893.46（DT 12-16 檔）。
- FN 對 SPX 的路徑相依：**跌破 6,800 時，12-31 的上行 gamma 就失效**，因為 7,245／7,250 的 12-31 put 會變成 delta 1，等同空頭股票。支撐 7,000／6,800；壓力 7,100／7,250／7,300。
- FN 認為上漲的推力是 vol 收縮：Jan SPX put wing 被壓縮、整個 surface 在洩氣。FN 也提到聖誕週平均 +77bps、約 2/3 時間收漲。
- 12-16 PM：SPX 收 +1.1%，VIX 收 24，VVIX 收 100。HIRO 從 −$6bn 翻到 +$2bn，主要來自約 $4bn 的 0DTE call 買盤，同時有約 $1bn 長天期 put 買盤。週五 SPX ATM IV 26.58%，隱含 OPEX 日波動 166bps。
- `CC`：FN 的多方劇本（vol 收縮、7,250 pin）在 SPX 端的前提是守住 6,800。這就是 Q6 改寫的錨點，見 S_1_4。

**IV 隱含機率（`forecast_ledger.py implied`，09:25 ET 盤前，spot 638.94＝yfinance 快取前收）**

注意：盤前 chain 壞掉了。Dec18 650C 取到 IV 54.8%，616P 只有 31.2%；Dec31 660C 33.9% 高於 600P 27.9%，put skew 被倒掛。**以下只看量級，不作帳本基準。**

| 事件（任一收盤） | 窗口 | 取用 IV | IV 隱含 |
|---|---|--:|--:|
| QQQ ≥ 650 | 12-17～12-18（2 場） | 54.8%（壞） | 43.1% |
| QQQ < 616 | 2 場 | 31.2% | 8.7% |
| QQQ ≥ 650 | 12-17～12-31（10 場） | 36.5% | 64.8% |
| QQQ ≥ 660 | 10 場 | 33.9% | 48.5% |
| QQQ < 616 | 10 場 | 24.9% | 37.0% |
| QQQ < 600 | 10 場 | 27.9% | 19.8% |

**同 moneyness IV（`strategy_card_kit.py moneyness`，09:25 ET 盤前；--prev＝前卡 Jan15 行，前卡自己也標了盤前壞形狀）**

| 到期 | −15% | −10% | −5% | ATM | +5% |
|---|--:|--:|--:|--:|--:|
| 2026-12-18 | 86.3% | 63.7% | 41.4% | 15.1% | 40.8% |
| 2027-01-15 | 37.0%（−0.9pp） | 31.2%（−2.0pp） | 26.2%（−2.3pp） | 20.4%（−3.0pp） | 30.3%（+3.0pp） |

```
mgrid QQQ 2026-12-18 S=638.94@2026-12-17 -15:0.8627 -10:0.6366 -5:0.4140 +0:0.1515 +5:0.4082
mgrid QQQ 2027-01-15 S=638.94@2026-12-17 -15:0.3696 -10:0.3124 -5:0.2624 +0:0.2035 +5:0.3025
```

- **這兩組都不能用**：ATM 塌陷、+5% 格抬高，是盤前壞報價的典型形狀。Jan15 ATM 20.4% 也比 DT 1M IV 27.09% 低了 6.7pp。今天和前卡兩邊都是壞數，逐格 Δpp 沒有意義，**不能據此說保護變便宜**。
- 下一張卡的 --prev 改用 RTH 開盤 1 小時後重跑的結果，或 [[12-12-2026_MNQ_strategy]] S_5_2 那兩行。

**其他（scan 資訊欄）**
- OIM 日 σ ±1.71%，週 1σ 區間 614.57～663.31。
- VWAP(week) 633.66，現價在它之上。VAL 651.91 和 PW 650 疊合，scan 註明回放反轉率接近隨機，不加信心。

### S_1_4 觸發表（**收盤**判定

**沿用前卡觸發表前，先重驗體質**（對照 [[15-12-2026_QQQ_AUTO_strategy]] S_1_4）：

| 體質項 | 前卡 | 本輪 | 判定 |
|---|---|---|---|
| PW／KGS／HW | 650 | 650 | 不變 |
| CW | 655 | 660（單場次） | 擺動帶，不改表 |
| ZG(MO)／ZG_SELF | 654／657.42 | 652／652.89（次期 656.20） | 翻正帶下移，**改 Q1／Q2 的邊界** |
| 負 gamma 制度 | 是 | 是（MO −$0.74B；dealer 5 日穩定） | 不變 |
| VRP | −13.1pt | −12.5pt（DT） | 不變 |
| FN SPX Pivot | 7,200 | **6,980** | **改 Q1 的 SPX 條件** |
| FN 失效點 | 前卡用 `CC` 推論 6,900 | FN 12-17 明寫 6,800 | **改 Q6** |

| ID | 條件（收盤） | 狀態讀法 | 動作 | 出處／變更 |
|---|---|---|---|---|
| Q1 | QQQ ≥ 657，且 SPX ≥ 7,000，且日期在 12-18 之後 | 站上 ZG 帶 652–656.2 上緣，SPX 回到 DT PW／KGS 之上 | 指數多頭用 **QQQ call** 重建，規格另開卡，不用 MNQ。call 側 Skew Rank 已升到 0.508，開卡時要報價比較 | 改寫自 [[11-12-2026_ALL_strategy]] S_3_1：SPX 7,200 改 7,000（FN Pivot 下修＋DT PW）；QQQ 655 改 657 |
| Q2 | QQQ 650–657 | VT 到 ZG 帶之間，兩口徑打架 | 不加不減，不據此翻空 | scan /gex「型 B」 |
| Q3 | QQQ 626.53–650（**現況 638.85**） | PW 下、負 gamma 的反彈修復段 | 正股與 Jun'27 call 不動。不追多，也不追 ATM put | [[feedback_risk_pivot_is_vol_gate_not_direction]] |
| Q6 | SPX < 6,800 | FN 12-17 明寫的失效點：12-31 上行 gamma 失效 | 保護從選配升為必要 | 改寫：原 6,900 是 `CC` 推論，已在 12-15 觸發但未執行；現改用 SG 明寫的 6,800 |

### S_1_6 前卡回檢（三分類）

| 前卡宣稱 | 結果（DT Prev Close as-of） | 分類 |
|---|---|---|
| [[15-12-2026_QQQ_AUTO_strategy]] S_1_1：OPEX（12-18）前是放波動、偏下行的路徑風險 | 12-15 −0.83%、12-16 +1.97%，波動確實放大；但從 631.80 淨變動 +1.1%，和偏下行相反。窗口還剩 12-17、12-18 兩場 | **未檢驗**（窗口未完；目前偏離宣稱方向） |
| 同卡：收 ≥ 650 推翻偏空 | 最高收盤 638.85 | **未檢驗** |
| 同卡：收 < 616 確認下行 | 最低收盤 626.53 | **未檢驗** |
| 同卡 S_1_3_2：盤前 NQ +100bps 不作方向依據 | 12-15 盤前 NQ +100bps，收盤 QQQ −0.83% | **成立** |
| 同卡 S_1_3_1：Mar'27 590P 前移到 Dec31 620P（避險前移，不是撤除） | FP 12-17 沒有 QQQ 列；本輪無法讀 strike_ladder 的 OI | **未檢驗** |
| [[11-12-2026_ALL_strategy]] S_6：OPEX 前收破 616（IV 41.9%） | 最低 626.53，窗口剩 2 場 | **未檢驗** |
| 同卡 S_3_1：SPX 收回 7,200 才推翻偏空 | SPX 最高收盤 6,974.08 | **未檢驗**；門檻已依 FN Pivot 改寫成 Q1 |
| [[12-12-2026_MNQ_strategy]] S_2_2：負 gamma 最深在 615–620 | 價格沒走到 | **未檢驗** |
| [[07-12-2026_SPY_QQQ_MNQ_strategy]] X1：SPX ≥ 7,420 且 QQQ ≥ 668 | 沒到 | **未檢驗** |

帳本：`ls_strategy/_FORECAST_LEDGER.tsv` grep QQQ 0 命中，沒有帳本 id 可對。

**下一步**
1. 今天 RTH 開盤 1 小時後重跑 `strategy_card_kit.py moneyness QQQ`，並重報 L2a 與 Dec31 620P。報價可用時，再評估是否把 Q4 的機率寫進帳本。
3. 12-18 收盤（MU 財報反應＋OPEX）後，逐條判 Q1／Q3b。12-31 前盯 SPX 6,800（Q6）。
