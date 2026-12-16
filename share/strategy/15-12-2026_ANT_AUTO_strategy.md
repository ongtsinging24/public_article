> 🔒 分享版：已移除個人持倉／部位／保護與帳戶資訊（shareana rule3）。

# ANT 策略卡（自動，FP 落地後 TREND2+TREND）

## S_1｜AUTO ANT TREND2+TREND 22:20｜現價已高於 Bull 目標 $112，NDX 納入前不追多；PW 100 已連續多場、CW 130 只出現一場；空手等 12-21 納入生效後再評

### S_1_1 TL;DR

- **現價**：$123.21，這是 2026-12-14 收盤。來源是 scan_result 和 data_table 12-15 檔的 Previous Close。kit 在 2026-12-15 09:21 ET 取數，當時是盤前，S 還是 123.21，所以不是盤中價。
- **估值**：FW_PE 237.2x（NTM EPS $0.52）。三情境 Bear $41／Base $69／Bull $112，現價比 Bull 還高 10.0%。Base 情境沒有上行空間，R:R 不成立。來源是 scan_result 的 Layer 0，估值基準日 2026-11-25。
- **事件**：12-18 是季度 OPEX；12-21 開盤前生效 NDX 納入，Nasdaq 12-03 公告，用的是 Fast Entry。被動買盤應集中在 12-18 收盤。這是已公告的事件，不算新資訊。
- **牆位**（以 data_table 為 SSOT）：
  - PW 100：12-03～12-15 各檔都是 100，持續性夠。
  - CW：12-03～12-14 各檔都是 125，12-15 檔才跳到 130，只有一場，而且是週二檔，可能只是換源，暫時不能當成牆位已上移。
  - HW：在 109／114／118 之間跳動，最新是 118。
- **今天的 FP**：結構化表格完全沒有 ANT 的列。只有 vendor narrative 提到「ANT ($43.0M gamma)」，那是 SG AI 生成的衍生層，不是 ROMA 訊號，不當論據。
- **預測帳本**：這次不寫。我方機率給不出跟 IV 不同的實證依據，理由見 S_1_4。

**縮寫對照**
- NDX = Nasdaq-100 Index（那斯達克 100 指數）
- SG = SpotGamma（期權 gamma 資料商）
- FP = FlowPatrol（SG 每日機構流向報告）
- PW / CW / HW = Put Wall / Call Wall / Hedge Wall（SG 的 put 牆／call 牆／避險翻轉水位）
- KG / KD = Key Gamma Strike / Key Delta Strike（SG 的關鍵 gamma／delta 履約價）
- OPEX = Options Expiration（期權到期日）
- IV / RV = Implied / Realized Volatility（隱含／實現波動率）
- IVR = IV Rank（IV 在自身歷史中的排位）
- VRP = Volatility Risk Premium（IV − RV）
- GR / DR = Gamma Ratio / Delta Ratio（SG 的 put/call gamma 比、delta 比）
- OIM = Options Implied Move（SG 的日 sigma 隱含波幅，不是財報隱含波幅）
- FW_PE = Forward P/E（前瞻本益比）
- NTM = Next Twelve Months（未來 12 個月）
- R:R = Reward-to-Risk（盈虧比）
- σ = 標準差

### S_1_2 TREND2 跨日框架（scan_result 15-12-2026，結構日 2026-12-14）

**資料品質，先講**

| 項目 | 讀數 | 處理 |
|---|---|---|
| ROMA daemon | `🔴 記憶體落後磁碟 1 檔（valuation_zone_audit.py）` | 只影響估值稽核模組，scan 讀數照用 |
| synth 和 V4 水位 | synth LVP $143 vs V4 PW $100，分歧 43.0%；synth LVP 近 10 列大跳 4 次 | synth LVP 不用，牆位改用 data_table |
| 歷史長度 | 2026-11-19 才上市，scan 只有 15 日資料 | **IVR 0.247 和 Garch Rank 是用不到 1 個月的歷史算的，排位沒有意義**。所以「IVR 低＝保護便宜」不成立，貴不貴只看同 moneyness 的 IV 和 VRP |

**data_table 牆位的持續性**（每檔的 Previous Close 約等於前一交易日收盤）

| 檔日 | 前收 | KG | KD | HW | CW | PW | P/C OI | GR | Skew Rank |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| 12-03 | 111.9 | 110 | 110 | 101 | 125 | 100 | 1.0865 | 1.7868 | 0.7143 |
| 12-04 | 121.04 | 125 | 125 | 109 | 125 | 100 | 1.1076 | 1.9082 | 0.75 |
| 12-05 | 126 | 125 | 125 | 101 | 125 | 100 | 1.0656 | 1.7319 | 0.5556 |
| 12-08 | 115.83 | 110 | 125 | 109 | 125 | 100 | 1.0705 | 1.6029 | 0.5 |
| 12-09 | 116.72 | 115 | 125 | 109 | 125 | 100 | 1.0435 | 1.6255 | 0.4545 |
| 12-10 | 118.65 | 120 | 125 | 109 | 125 | 100 | 1.0424 | 1.7934 | 0.25 |
| 12-11 | 116.2 | 120 | 125 | 114 | 125 | 100 | 1.0614 | 1.5162 | 0.2308 |
| 12-14 | 121.72 | 120 | 125 | 109 | 125 | 100 | 1.0393 | 1.7555 | 0.2143 |
| 12-15 | 123.21 | 125 | 125 | 118 | **130** | 100 | 1.1104 | 1.4525 | 0.2 |

- **PW 100**：連續 9 檔不變，是目前唯一有持續性的下方結構。距現價 +23.2%，scan 換算約 3.9σ 日。
- **CW 從 125 到 130**：只有 12-15 一檔，而且是週二檔，週二換源時 SG 水位常常跳動。要再一兩場仍然是 130，才算牆位真的上移。在那之前，上方結構以 125 和 130 這一帶來讀。
- **52 週高**：12-15 檔寫 131.18，比 12-14 檔的 128.27 高，代表 12-14 盤中創了新高、收盤 123.21。高點回吐約 6%，是從 data_table 兩欄推算的。
- **Skew Rank**：從 0.71 一路降到 0.20。Skew Rank 低代表 call 相對自身歷史不貴，**不是** put 便宜。歷史只有不到 1 個月，只當描述用。

**結構和波動**（scan 結構日 12-14）

- /bias 結構分數是 −2/10，中性偏空。這個讀數沒有經過前瞻驗證，不作方向依據。
- DR 在窗內換號（Call Δ −106.7M 變 +59.4M；Put Δ −21.7M 變 +709.4M），比值不能比較，不判讀。
- 1M IV 77.2%，1M RV 96.3%，VRP −19.2pt：premium 相對實現波動偏便宜。Fwd GARCH 61.5%，比 IV 低 15.7pt，模型預期 vol 會收斂。兩邊方向相反，所以不追 vol。
- IV 期限結構 backwardation（NE 45 slope −2.95），不是財報造成，反映近月事件需求（OPEX 和 NDX 納入）。不做賣 straddle 或 condor。
- Skew：NE 25Δ/95Δ IV 105.0%/129.9%（+24.9pt），A 75.9%/97.6%（+21.7pt）。左尾的 put 溢價明顯。
- OIM 日 σ $6.00（4.87%），週 1σ $109.79～$136.63，月 1σ $95.71～$150.71（scan /levels）。


### S_1_3 TREND 即時／事件層

**(a) catalyst 表**（`strategy_card_kit.py catalysts`，取數 2026-12-15 09:21 ET）

| 日期（ET） | 標的 | 事件 | 反應場次 | 到期／履約價 | 隱含波幅（0.85×straddle） |
|---|---|---|---|---|---|
| 2027-01-27 | MSFT | 財報（窗口外） | — | — | — |
| 2027-02-03 | GOOGL | 財報（窗口外） | — | — | — |
| 2027-02-04 | AMZN | 財報（窗口外） | — | — | — |
| 2027-02-24 | NVDA | 財報（窗口外） | — | — | — |
| — | ANT | 財報（下次未公告） | — | — | — |

表外事件，用 WebSearch 補（2026-12-15 查）：

| 日期（ET） | 事件 | 可信度 |
|---|---|---|
| 2026-12-18 (Fri) | 季度 OPEX（三巫日）。scan 的 v4 dealer 口徑主力到期也是 12-18，佔 gamma 27% | 確定 |
| 2026-12-21 (Mon) 開盤前 | ANT 納入 NDX 生效（Nasdaq 12-03 公告，Fast Entry）。12-11 公布的完整名單另含 GM／HLT／KMB／Medline 納入、CRWV 等剔除，但這只有單一來源 | 生效日有多源；名單細節是單源 |
| 2026-12-15 | 傳聞有股份解禁 | 只有單一來源，**未證實**，不當論據 |

- 被動買盤規模有「約 $12.7B」的說法，也只有單一來源，不引用。
- 宏觀事件（CPI／FOMC／NFP）：TradingView 經濟日曆這次沒有授權，**沒查到**，這一欄空白。
- 對照 `event_tracking/24-11-2026_software-ANT-suppression_tracking.md`：12-21 收盤是 K4 的起點，2027-01-09 結算。本卡不判讀 K4。

**FP（flowpatrol 2026-12-15 publish，session 2026-12-14）**
- 今天的結構化各段（p1～p4、unusual、sig_position）**都沒有 ANT 的列**。只有 vendor narrative〔Gamma Positioning〕寫了「ANT ($43.0M gamma)」，是 SG AI 衍生層，不當訊號。
- 近期的結構化列只當背景：
  - 12-02：top_gamma 110C 12-18，g$ −15.18M，OI 37,076。
  - 12-03：同一 110C，d$ −122.82M，OI 53,861；兩次都是 SELL(greek)，FP 的 greek 是買方側。
  - 12-11：unusual 70C 2027-03-19，stc 6,000，dir=SELL(prem)，tot_prem $28.12M。這是平倉，不是新開倉。
  - 12-07：上 heavy_daytrade，flow_ratio 8.42。
  - sig_position：12-02 d$M −94.30（第 8 百分位），12-08 −31.90（第 42 百分位）。

### S_1_5 前卡回檢

- `find ls_strategy -name '*_ANT_*strategy.md'`（含年月子目錄）：**0 張**，ANT 沒有策略前卡。
- 只找到相關追蹤卡 `ls_strategy/event_tracking/24-11-2026_software-ANT-suppression_tracking.md`。它不是策略卡，沒有 ANT 自身的價格宣稱。K1～K6 都是軟體股殘差檢查點，K4 起點是 12-21 收盤，還沒到判定日。

| 宣稱 | 分類 | 說明 |
|---|---|---|
| （無前卡宣稱） | 不適用 | 這是首張卡；T1～T5 由下一張卡回檢 |
| 追蹤卡：12-21 確認 NDX 是否真的納入 | **未檢驗** | 生效日已由多源確認是 12-21 開盤前，但要 12-21 實際生效才算檢驗 |

Sources:
- [Finviz — Anthropic PBC to join the Nasdaq-100 Index](https://finviz.com/news/430081/anthropic-pbc-to-join-the-nasdaq-100-index-inclusion-to-coincide-with-annual-december-reconstitution)
- [Bloomberg Gov — Anthropic to Join Nasdaq 100, Paving Way for Passive Fund Buying](https://news.bgov.com/artificial-intelligence/anthropic-to-join-nasdaq-100-at-annual-index-review)
- [political.org — Nasdaq to add Anthropic to Nasdaq 100 effective December 21](https://political.org/2026/12/11/nasdaq-to-add-anthropic-to-nasdaq-100-index-effective-december-21/)
- [aiweekly — Anthropic to Join Nasdaq-100 on Dec 21 as CoreWeave Gets Kicked Out](https://aiweekly.co/alerts/anthropic-to-join-nasdaq-100-on-dec-21-as-coreweave-gets-kicked-out-in-annual)
- [Business Today MY — Anthropic to join Nasdaq 100 on Dec 21](https://www.businesstoday.com.my/2026/12/04/anthropic-to-join-nasdaq-100-on-dec-21-after-volatile-ipo-debut/)
