> 🔒 分享版：已移除個人持倉／部位／保護與帳戶資訊（shareana rule3）。

# QQQ 策略卡（自動，FP 落地後 TREND2+TREND）

## S_1｜AUTO QQQ TREND2+TREND 22:23｜QQQ 收 631.80，已連 3 場收在 PW 650 下、處於負 gamma

### S_1_1 TL;DR

1. **現價與 regime**：QQQ **631.80**（12-14 收盤；DT 12-15 檔 Previous Close＝scan_result 22:07）。台北 22:23 是美股盤前，沒有盤中報價；FN 12-15 AM 寫 NQ 盤前 +100bps。現價在 SG 全部牆位下方：PW＝HW＝KGS 650、ZG(MO) 654、CW 655。MO dealer GEX −$1.15B，屬負 gamma；scan 危險旗幟寫「連續 3 日跌破 MO PW」。**單向判讀：OPEX（12-18）前是放波動、偏下行的路徑風險。** FN 認為 12-18 後 vol crush 會把 SPX 推往 7,250，這套劇本在 12-18 前不適用。
3. **FP（session 12-14）機構動作**：Mar31'27 590P stc 7,114 口＋585P btc 7,060 口，看起來是在平掉 590/585 put 價差；同時新開 Dec31'26 620P 7,000 口左右（bto 6,756，unusual）。590P 那一列與 620P 同 spread id 6610，**疑為把保護從遠月前移到 12-31、履約價往上拉**，不是撤掉避險。開平倉軸還沒用 T+1 OI 驗證。
5. **預測帳本：不寫。** 我方對 616／650／655 這些事件沒有能偏離 IV 隱含機率的依據（見 S_1_3_3）。

**縮寫對照**
- PW／CW／HW = Put Wall／Call Wall／Hedge Wall (SG 賣權牆／買權牆／避險牆)
- KGS = Key Gamma Strike (gamma 最大履約價)
- ZG = Zero Gamma (gamma 正負翻轉價)
- VT = Vol Trigger (SG 波動閘：價在其下時 dealer 助漲殺跌)
- DT = SG data_table (牆位 SSOT)
- MO = SG keyLevels / dealer 模型口徑
- FN = SpotGamma Founder's Note (創辦人日報)
- FP = SpotGamma FlowPatrol (機構流向日報)
- OPEX = Options Expiration (12-18 三巫日)
- DR = Delta Ratio (synth 口徑；與 DT 同名欄不同義)
- IVR = IV Rank (隱含波動百分位)
- RV = Realized Vol (實現波動)
- VRP = Volatility Risk Premium (IV − RV)
- bto／btc／sto／stc = buy-to-open／buy-to-close／sell-to-open／sell-to-close (開平倉四軸)
- mgrid = `strategy_card_kit.py` 同 moneyness IV 格
- `CC` = Claude 判讀

### S_1_2 TREND2 跨日框架（`log_gen_by_roma/scan_section/15-12-2026_QQQ_scan_result.md`，22:07 TPE；結構日 12-14）

**S_1_2_1 牆位持續性（DT，SSOT）**

| DT 檔（as-of 標籤） | Prev Close | KGS | HW | CW | PW |
|---|--:|--:|--:|--:|--:|
| 11-27 | 650.99 | 650 | 650 | 655 | 650 |
| 11-30 | 658.15 | 650 | 654 | 660 | 650 |
| 12-02 | 666.23 | 650 | 652 | 655 | 650 |
| 12-04 | 654.55 | 650 | 654 | 655 | 650 |
| 12-07 | 644.08 | 650 | 650 | 655 | 650 |
| 12-08 | 649.66 | 650 | 650 | 660 | 650 |
| 12-09 | 653.81 | 650 | 650 | 660 | 650 |
| 12-11 | 640.41 | 650 | 650 | 655 | 650 |
| 12-15 檔（as-of 12-14） | **631.80** | 650 | 650 | 655 | 650 |

- **PW 650 已連 9 檔不動**，KGS 650 也一樣，是高持續性水位。CW 在 655／660 之間擺動，以 655 為主。
- 本次直接讀數只到牆位這一欄，未逐日覆核各檔的 Previous Close 對應哪一天的收盤。**12-11 收 640.41、12-14 收 631.80** 這兩個點有 12-12 MNQ 卡（盤中 642.47）佐證。

**S_1_2_2 結構趨勢（scan /positioning，synth 口徑，近 20 場）**
- P/C OI 1.13 → 1.07，持平。大倉 strike LCa 655／LPu 645，20 場不變。
- Gamma Notional 均值 −1,755M → −2,307M，負 gamma 加深。Act 0.20，活躍度上升。
- synth LVP 在 450–525 間雙峰跳動，與 MO PW 分歧 19.2%，scan 已降級，**不採用**。
- Dealer 近 5 日 Net GEX −$4.68B → −$4.47B，「負 gamma 制度穩定」。
- 真 gamma 剔除最近到期後仍為負 gamma，沒有近月幻象。
- 自算 ZG_SELF 657.42（前一日 661.45）、次期 660.46，與 MO ZG 654 都落在 654–661 帶內，所以翻正點在 **654–660**。

**S_1_2_3 波動（DT 12-15 檔＋scan /vol）**
- 1M IV 27.6%、1M RV 40.8%、VRP −13.1pt，IV 低於 RV，premium 相對 RV 便宜。
- IVR 0.49、Garch Rank 0.46、Skew Rank 0.252（低＝call 不貴，不代表 put 便宜）。
- IV slope 是 backwardation（NE 45 −0.66）。這不是財報型 backwardation，**IV crush 的前提不成立**，所以不賣 straddle／condor。
- 近月 25Δ／95Δ skew +10.7pt，年化 +17.7pt。


### S_1_3 TREND 即時／事件層

**S_1_3_1 FP 12-15（session 12-14；`spotgamma_report/auto/flowpatrol/flowpatrol_2026_12_15.log`）**

| 列 | 合約 | bto | btc | sto | stc | 讀法 |
|---|---|--:|--:|--:|--:|---|
| p1:67 | QQQ 12-18 550P | 0 | 0 | 2,099 | 23,748 | dir=none。DTE 4、價外 13%，是**機械性平倉**；long put 了結不等於看多 |
| p8:256 | QQQ 2027-03-31 590P | 0 | 6 | 0 | 7,114 | stc＝多方了結；spread id 6610 |
| p8:258 | QQQ 2027-03-31 585P | 0 | 7,060 | 0 | 6 | btc＝空方回補；spread id 6467 |
| p8:257 | QQQ 2026-12-31 620P | 6,756 | 0 | 115 | 0 | bto 新開；spread id 6610（與 590P 同 id） |
| p17:288 | QQQ heavy daytrade | — | — | — | — | flow_ratio 22.86、全鏈 OI 變化 −317,095；HFT 主導，gamma 訊號要大幅折扣 |

- `CC` 讀法：590P 與 620P 同 spread id，加上同量級的 585P btc，**較可能是 Mar'27 590/585 put 價差平倉，再滾到 Dec31 620P**。新保護的到期日剛好落在 FN 說的最大 gamma 到期 12-31，履約價 620 距現價 −1.9%。結論是避險前移，不是撤避險。
- 這個讀法有兩個未驗證之處。第一，FP 自 09-01 起平倉占比有斷層，大 block 標成 btc/stc 可能其實是開倉。第二，T+1 OI 本輪沒有現查。開平倉軸維持「待驗」。
- vendor narrative 寫「Tech Rebound／QQQ +$640.7M net long delta via call buying」，但同檔 px 欄 SPX 1dR −1.13%，與 session 收盤方向相反。narrative 是 AI 衍生層，**不採用**。
- 同場指數層的其他機構動作：SPX 12-18 7,050P btc 15,766（空方回補）；SPY Mar'27 640P bto 6,120；TSM Feb'27 250P bto 50,002（半導體左尾避險，QQQ 有半導體權重）。

**S_1_3_2 catalyst（`strategy_card_kit.py catalysts QQQ --until 2026-12-31`，09:24 ET）**

| 日期（ET） | 標的 | 事件 | 反應場次 | 到期／履約價 | 隱含波幅（0.85×straddle） |
|---|---|---|---|---|---|
| 2026-12-17 | MU | 財報 AMC | 2026-12-18 | 2026-12-18 K=740 | ±9.1%（straddle 79.10） |
| 2027-01-27 | MSFT | 財報（窗口外） | — | — | — |
| 2027-01-28 | AAPL | 財報（窗口外） | — | — | — |
| 2027-02-24 | NVDA | 財報（窗口外） | — | — | — |
| 2027-03-03 | AVGO | 財報（窗口外） | — | — | — |
| — | QQQ | 財報（下次未公告） | — | — | — |

宏觀與到期事件補充（`log_gen_by_roma/founders_digest/15-12-2026_founders_AM.md`）：12-15 PPI（08:30 ET，已公布，FN 估約 1/3 vol 點溢價）；12-16 VIX 到期；12-17 初領失業金；12-18 OPEX；12-31 OPEX（FN：最大 SPX gamma 來源、7,250 pin）。

FN 12-15 AM 的重點：
- MM gamma 約 −$5bn，「at/near the most negative readings」，而且到 12-31 前會更負。
- 支撐 7,000／6,800；Pivot 7,200。12-14 SPX 收 6,985，已在 7,000 支撐下（FP px）。
- 近 5 場有 4 場開盤急拉後反轉，**盤前 NQ +100bps 不作方向依據**。

**S_1_3_3 IV 隱含機率（`forecast_ledger.py implied`，09:25 ET 盤前，spot 631.80＝前收）**

注意：盤前 chain IV 不可靠。650C 取 38.0%，而 616P 只取 30.1%，形狀不合理。以下只看量級。

| 事件（任一收盤） | 窗口 | IV 隱含 |
|---|---|--:|
| QQQ ≥ 650（站回 VT/PW） | 12-15～12-18（4 場） | 36.4% |
| QQQ ≥ 655（CW） | 12-15～12-31（12 場） | 44.1% |
| QQQ < 616 | 4 場 | 34.7% |
| QQQ < 606.23 | 4 場 | 21.0% |
| QQQ < 600 | 12 場 | 35.1% |

**S_1_3_4 同 moneyness IV（`strategy_card_kit.py moneyness`，09:25 ET 盤前；--prev＝[[12-12-2026_MNQ_strategy]] S_5_2）**

| 到期 | −15% | −10% | −5% | ATM | +5% |
|---|--:|--:|--:|--:|--:|
| 2026-12-18 | 62.2%（+9.9） | 47.5%（+5.2） | 34.8%（+0.1） | 23.6%（−4.7） | 33.0%（+7.4） |
| 2027-01-15 | 37.9%（−0.4） | 33.2%（−1.0） | 28.5%（−1.7） | 23.4%（−2.7） | 27.2%（+2.0） |

```
mgrid QQQ 2026-12-18 S=631.80@2026-12-15 -15:0.6220 -10:0.4747 -5:0.3482 +0:0.2363 +5:0.3301
mgrid QQQ 2027-01-15 S=631.80@2026-12-15 -15:0.3788 -10:0.3319 -5:0.2852 +0:0.2337 +5:0.2723
```

- **這組不能用來判斷**。這是盤前取數，ATM 下降而 +5% 格上升，跟 12-07 開盤時的壞報價形狀一樣。另外 Jan15 ATM 23.4% 比 DT 1M IV 27.6% 低了 4pp。
- 不能據此說保護變便宜。**下一張卡的 --prev 仍用 12-12 那兩行**，或改用今天 RTH 1 小時後重跑的結果。

### S_1_5 前卡回檢（三分類）

| 前卡宣稱 | 結果 | 分類 |
|---|---|---|
| 同卡 S_2_2：結算後「往下的路更空」，負 gamma 最深在 615–620 | 12-14 跌 −1.34% 到 631.80，還沒走到 620 | **未檢驗** |
| 同卡 S_5_2：反彈中 skew 變平、vol 回落 | 今天 mgrid 是盤前壞形狀，無法比較 | **未檢驗** |
| [[11-12-2026_ALL_strategy]] S_6：OPEX 前收破 616（IV 41.9%） | 窗口到 12-18，目前最低收盤 631.80 | **未檢驗**（窗口未完） |
| 同卡 S_6：年底前收回 655（IV 54.0%） | 未到 | **未檢驗** |
| 同卡 S_3_1：SPX 收回 7,200 才推翻偏空 | SPX 12-14 收 6,985（FP px） | **未檢驗** |
| [[07-12-2026_SPY_QQQ_MNQ_strategy]] X5：SPX 收 < 7,250 就加層 L2 | 已觸發（6,985），但 12-11 ALL 卡記「保護零」 | 觸發、**未執行**（動作條款，不是預測） |
| 同卡 X1：SPX ≥ 7,420 且 QQQ ≥ 668 才重啟多頭 | 未到 | **未檢驗** |
| [[09-12-2026_QQQ-TSM_shortleg_strategy]]：put IV 是 vol 本身變貴，等不到便宜價位 | Jan15 −5% 格盤前讀 28.5%（12-08 是 30.9%），但盤前數字不可用 | **未檢驗** |

帳本沒有 QQQ 的列，`_FORECAST_LEDGER.tsv` grep 0 命中。

**下一步**：
1. 今天 RTH 1 小時後重跑 `moneyness QQQ`，以及 L2a／Dec31 620P 的報價。
3. 12-18 OPEX 後重評 Q1。
