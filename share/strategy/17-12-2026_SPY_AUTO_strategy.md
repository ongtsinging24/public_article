> 🔒 分享版：已移除個人持倉／部位／保護與帳戶資訊（shareana rule3）。

# SPY 策略卡（自動，FP 落地後 TREND2+TREND）

## S_1｜AUTO SPY TREND2+TREND 22:29｜PW 從 700 下移到 690（只 1 場）、CW 707 已 2 場；12-15 收 688.57 觸發前卡 T4 後反彈。今天開盤約 705，在 FN Pivot 6,980 上方。SPY 不開倉、不追；要連 2 場收在 719 以上才重啟指數多頭

### S_1_1｜TL;DR

- **現價（as-of）**：SPY **696.09 是 12-16 真收盤**（DT `SPX_data-table_2026-12-17.csv` 的 Previous Close；scan_result 22:08 結構日同值）。12-15 真收盤 **688.57**（DT 12-16 檔 Previous Close）。**盤中**：`forecast_ledger.py implied` 在 22:30 TPE（美東 09:30，開盤那一刻）取到的 spot 是 **705.29 到 705.33**，約 +1.3%。這是開盤第一分鐘的盤中價，不是收盤。SPX 6,974 來自 FP `px=`，session 12-16。
- **結構（DT 多場次）**：PW 700 從 12-09 到 12-15 連 6 場，**12-16 那場下移到 690（只 1 場，待確認）**。CW 從 800 跳到 707，**707 已持續 2 場**（12-15、12-16）。HW 768 → 763 → 749，連 3 場往下。KGS 700 連 3 場。MO 判負 gamma（−$1.54B）。MO ZG 710 比 CW 707 還高，排列不成立，scan 判讀層停用 ZG、只守 VT 749。自算 ZG 是 713.38。
- **FN 12-17 AM 改了 Pivot**：從 7,200 改成 **6,980**（換算 SPY 約 696.7）。壓力 7,100／7,250／7,300，支撐 7,000／6,800。FN 寫明：SPX 跌破 6,800（SPY 約 678.7）時，「12/31 上方 gamma 劇本」失效。
- **機構避險訊號：證據互相矛盾，不判「拆避險」**。
  - SG 散文說「index put unwinds」，但 FP 自家四欄在 SPX 以**開倉為主**（bto+sto 164,830 對 btc+stc 38,505，已標 `OPEN_CLOSE_CONFLICT`）。
  - SPY 全鏈 `tot_oi_chg` 從 12-14 的 −204,359 翻成 **+580,711**，SPX +731,759。
  - SPY 個別腳：Jan15 670P stc 16,068、Jan22 750C／755C 約 5.8 萬口 credit 價差平倉。這些列都是 `?(none·勿判)` 或 `⚠pkg`，我沒做 T+1 OI 覆核，**證據等級低**。
  - 唯一有 greek 確認的指數避險是 **IWM put 滾倉**：stc 約 7.98 萬口，bto Jan15 246P／247P 約 7.08 萬口。避險是換月保留，不是撤掉。
- **預測帳本：不寫**。我方給不出偏離 IV 的依據。SG 水位的 S/R 宣稱已被證偽；FP 的買／賣軸與 SPX d$ 99th 都是零前瞻力。所以我方 ≈ IV。

**縮寫對照**
- PW／CW／HW = Put Wall／Call Wall／Hedge Wall（SG 的 put 牆／call 牆／避險牆）
- KGS = Key Gamma Strike（gamma 最大履約價）
- ZG = Zero Gamma（gamma 翻轉價）；ZG_SELF = ROMA 自算翻轉價
- VT = Volatility Trigger（SG 的放波動／吸震分界）
- DT = SpotGamma data_table（牆位 SSOT）
- MO = SG market_overview keyLevels
- FN = SpotGamma Founder's Note
- FP = SpotGamma FlowPatrol
- GR = Gamma Ratio；DR = Delta Ratio
- IVR = IV Rank；RV／IV = 實現／隱含波動
- VRP = Volatility Risk Premium（IV − RV）
- OPEX = 選擇權到期日
- bto／btc／sto／stc = buy-to-open／buy-to-close／sell-to-open／sell-to-close（買開／買平／賣開／賣平）
- d$／g$ = FP 的 net delta／net gamma 金額（買方側口徑）
- BuPS = Bull Put Spread（賣高履約、買低履約的 put credit 價差）
- BeCS = Bear Call Spread（賣低履約、買高履約的 call credit 價差）
- mgrid = `strategy_card_kit.py` 的同 moneyness IV 格
- RTH = Regular Trading Hours（正規盤）
- SSOT = Single Source of Truth（唯一權威來源）
- AMC = After Market Close（盤後）
- CC = 本卡自行換算（非 SG 給的數）

### S_1_2｜TREND2 跨日框架（scan_section＋DT 多場次）

**DT 多場次序列**：as-of 用 Previous Close 反查。前 7 列抄自前卡 S_1_2，後 3 列是這次讀 `spotgamma_report/auto/data_table/SPX_data-table_2026-12-1{4,5,6,7}.csv` 的 SPY 列。

| as-of（收盤） | SPY 收 | KGS | HW | CW | PW | GR | 1M RV | 1M IV | IVR | Skew Rank |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| 12-09 | 724.63 | 710 | 730 | 750 | 700 | 0.532 | 25.1% | 18.4% | 0.367 | — |
| 12-10（CPI） | 703.50 | 710 | 720 | 750 | 700 | 0.515 | 26.9% | 21.0% | 0.496 | — |
| 12-11 | 705.37 | 710 | 720 | 721 | 700 | 0.516 | 26.3%* | 19.7%* | 0.431* | 0.184* |
| 12-14 | 697.43 | 700 | 768 | 800 | 700 | 0.447 | 27.3% | 20.1% | 0.453 | 0.208 |
| 12-15 | **688.57** | 700 | 763 | **707** | 700 | 0.411 | 26.7% | 20.9% | 0.491 | 0.364 |
| 12-16 | **696.09** | 700 | 749 | **707** | **690** | 0.581 | 26.5% | 19.7% | 0.434 | 0.384 |

（帶 `*` 的是前卡留空的欄，這次從 DT 12-14 檔補讀。）

- **PW**：700 從 12-09 到 12-15 連 6 場，12-16 下移到 690，只有 1 場，要等 12-17 檔確認才算有持續性。依前卡 scan 的 PW 基準：12-15 收 688.57，跌破 PW 700 約 1.6%；12-16 收回 696.09。依紀律 (d)，這只描述狀態。
- **CW 707 已有 2 場持續性**，可以進觸發表；800 那次是單場跳動，確認是噪音。
- **HW 768 → 763 → 749、VT 763 → 749（scan 標「突變」）**：方向一致往下，但 HW 本身排列不成立（HW > CW），scan 也改用 PW／CW 退路。
- **IV**：1M IV 20.9% → 19.7%，IVR 0.491 → 0.434。Skew Rank 從 0.208 升到 0.384；Skew Rank 高代表 call 貴，所以這不是「put 變貴」。

**scan_result 17-12 重點**（`log_gen_by_roma/scan_section/17-12-2026_SPY_scan_result.md`，22:08；SG td=2026-12-16）
- 制度：MO dealer Net GEX −$1.54B，負 gamma；ATM 切片 −$1.00B。Dealer 近 5 日 −$6.01B → −$5.32B，判「負 gamma 制度穩定」。剔除最近到期後仍是負 gamma，沒有近月幻象。
- 水位一致性警示：VT 749 > CW 707，ZG 710 > CW 707 ⇒ **判讀層停用 MO ZG**。自算 ZG_SELF 從 717.09 降到 713.38。
- ADX 33.86，空方主導，比前卡的 30.78 更強。VP 的 VAL 734.18，現價在價值區下方。VWAP(週) 693.53，12-16 收盤在它上方。
- Gamma 集中：下方 679／674／669 各約 −$2.4B（放波動帶），上方 754 到 766 是 +$1.4B 到 +$1.6B。
- VRP：IV 19.8% 對 RV 27.1%，−7.3pt，scan 判「premium 便宜」。但前卡已經指出，換成 10 日 RV 窗口 VRP 會翻號。這次沒重查 10 日 RV ⇒ **不能說「保護便宜」**。
- IV Slope −0.46，backwardation。scan 判「非財報型，IV crush 前提不成立」。
- L0 估值陳舊 32 天（2026-11-15 基準）；FactSet NTM EPS 漂移 +1.7%（≤5%，估值仍有效）。等待區 $633 到 $728，現價在區內，只引這一行。

**TREND2 結論**：從 12-10 CPI 開始的破位延續到 12-15，收在 688.57，是這波最低收盤。之後 2 場回升。結構仍是負 gamma、ADX 空方主導。可信水位重排為：PW 690（1 場）、KGS 700（3 場）、CW 707（2 場）。翻正 gamma 的參考帶是 ZG_SELF 713 到 FN 7,200 換算的 719；MO ZG 這次被停用。

### S_1_3｜TREND 即時／事件層

**FP 12-17 落地檔**（`spotgamma_report/auto/flowpatrol/flowpatrol_2026_12_17.log`，`session_date: 2026-12-16`，publish 12-17，parser v7.57）

| 標的／合約 | bto | btc | sto | stc | dir／旗標 | 讀法 |
|---|--:|--:|--:|--:|---|---|
| SPY Jan15'27 670P | 0 | 46 | 0 | **16,068** | `?(none·勿判)` | 若四欄可信，是 long put 了結。延續 12-14 的 Mar'27 670P → 640P 下移。**證據等級低** |
| SPY Jan22'27 750C／755C | 297 / 0 | **57,962** / 0 | 0 / 215 | 0 / **57,975** | 同 spread 8607；`⚠pkg` | short 750C btc＋long 755C stc ≈ **BeCS 平倉**，位置在現價上方約 7.8%。包裹單 oi 是整包值 |
| SPX Jan29'27 5200P／5300P | **60,513** / 8 | 0 / 0 | 8 / **60,494** | 0 / 0 | `?(none·勿判)` | 買 5200P、賣 5300P ≈ **BuPS 開倉**，在 −24% 的深價外，屬賣崩盤保險。bto/sto 不可單獨定向 |
| SPX Jan15'27 7000P／8000P／7000C／8000C | 見右 | 7000P 7,229；8000C 6,342 | 8000P 2,799 | 8000P 6,969；7000C 6,939 | spread 8304／8355 | 7000／8000 四腳成組，**像 box（融資型）平倉**，不是方向訊號 |
| SPX Jan15'27 6575P／6550P | 0 | **7,788** / 64 | 0 | 15 / **7,921** | spread 8227 | 平掉 6575／6550 的 BuPS，是賣方收手，不是加保護 |
| SPX 12-18 7000P／7000C | 0 | 1,078 / **7,607** | 0 | **10,508** / 603 | DTE 2 | 到期前機械性平倉，不判 |
| IWM 12-18 249P、12-31 260P、Jan15 244P | 0 | 0／74／0 | 3／0／1 | **18,730／34,221／26,879** | `SELL(greek)` | 舊保護了結 |
| IWM Jan15'27 246P／247P | **35,920／34,843** | 0／3 | 5／0 | 0 | `BUY(greek)` | **新保護開倉**：與上列合起來是 IWM put 滾倉，保護維持 |

**symbol 級 greek**（`sig_position`）：SPX d$ **+$3,738M（99th）**、g$ **−$1,244M（0th）**；SPY d$ +$1,188M（88th）、g$ −$28.1M（34th）。依 memory，FP 買／賣軸前瞻力為零，**只描述、不作方向依據**。

**全鏈 OI**（`heavy_daytrade`）：SPY tot_vol 14.72M、**tot_oi_chg +580,711**、flow_ratio 16.18（HFT 主導）；SPX tot_oi_chg +731,759。

**讀法**
- **「拆避險」的說法這次站不住**。SG 散文說 put unwinds；但自家四欄在 SPX 以開倉為主，全鏈 OI 也是淨增。log 也提醒，09-01 之後 btc/stc 可能其實是開倉，需要 T+1 OI 覆核。我沒有 SPY 的 strike_ladder，也不能自寫 yfinance，**這一步未做**。
- **機構避險訊號**：唯一 greek 乾淨的是 IWM put 換月（了結約 7.98 萬口、新開約 7.08 萬口），符合「指數 put 月底常駐滾動」的模式，**不是撤保護**。SPY／SPX 的單列都屬低證據等級。

**FN 12-17 AM（07:00 ET 前）**（`founders_note/founders_AM_2026_12_17.json`）
- 原文：「absent new bearish headlines, traders are likely to find 7k as a bottom and vol will start to get sold…which pushes eyes to 7,250 both in the short term, but also likely as the 12/31 pin」。
- 路徑依賴：「If the SPX drops below the blue line (starting at 6800)…the potential upside gamma tied to 12/31 dies」。理由是 12/31 的 7,245／7,250 put 會變成 delta 1。
- Call Skew Rank 9%（週二收盤是 3%）。

**FN 水位換算 SPY**（比值 696.09 / 6,974 = 0.09981；`CC` 換算，不是 SG 給的 SPY 水位）

| FN（SPX） | 角色 | SPY 等價 | SPY 自有水位（DT／MO，as-of 12-16） |
|---|---|--:|---|
| 7,300 | 壓力（>7,300 是正 gamma 壓力） | 728.6 | VAL 734.18 |
| 7,250 | 壓力；FN 的 12/31 pin | 723.6 | — |
| 7,100 | 壓力 | 708.7 | CW 707（2 場）、MO ZG 710（停用） |
| 7,000 | 支撐 | 698.7 | KGS 700（3 場）、MO LG1 700 |
| **6,980** | **Pivot**（12-17 從 7,200 下修） | 696.7 | 12-16 收 696.09 正好在這附近 |
| 6,800 | 支撐；12/31 上方 gamma 失效線 | 678.7 | MO C3 678.93、gamma −$2.41B（679） |

**catalyst**（`strategy_card_kit.py catalysts SPY --until 2027-01-16 --peers QQQ,NVDA,MU`，取數 2026-12-17 09:29 ET）

| 日期（ET） | 標的 | 事件 | 反應場次 | 到期／履約價 | 隱含波幅（0.85×straddle） |
|---|---|---|---|---|---|
| 2026-12-17 | MU | 財報 AMC | 2026-12-18 | 2026-12-18 K=800 | ±6.9%（straddle 65.50） |
| 2027-02-24 | NVDA | 財報（窗口外） | — | — | — |
| — | SPY | 財報（下次未公告） | — | — | — |
| — | QQQ | 財報（下次未公告） | — | — | — |

宏觀與到期日取自 FN 12-17 的「Key dates ahead」；這次沒用 TradingView 經濟日曆獨立核對。
- 12-17：Jobless Claims（08:30 ET）、MU 財報
- 12-18：OPEX
- 12-24：半日盤
- 12-25：休市
- 12-31：Quarterly OPEX（FN 標「最大 SPX gamma 來源」）

**IV 隱含機率**（`forecast_ledger.py implied SPY`，22:30 TPE 取數，spot 約 705.3 是盤中開盤價；開盤第一分鐘的鏈上 IV 噪音大，只看量級）

| 事件 | SPX 等價（CC） | 窗口 | IV | IV 隱含 |
|---|---|---|--:|--:|
| 任一收盤 < 700（KGS） | 約 7,013 | 12-17 到 12-23（5 場） | 22.7% | 63.0% |
| 任一收盤 < 690（PW） | 約 6,913 | 5 場 | 23.3% | 36.1% |
| 任一收盤 >= 707（CW） | 約 7,083 | 5 場 | 15.4% | 70.4% |
| 任一收盤 < 679（FN 6,800 失效線） | 約 6,803 | 12-17 到 12-31（10 場） | 22.7% | 31.6% |
| 任一收盤 >= 719（T1 門檻） | 約 7,204 | 10 場 | 15.7% | 41.6% |

- 開盤 705 已在 CW 707 附近，雙向機率都高，和負 gamma 雙向的描述一致。
- **預測帳本：不寫**。FN 的「7k 是底／12-31 pin 7,250」屬於 SG 水位 S/R 宣稱，這類我方已證偽，PW 條件守住率只有 66.7%。FP 的 SPX d$ 99th 屬買／賣軸，前瞻力為零。我方給不出偏離上表 IV 的依據 ⇒ 依 savest runbook，我方 ≈ IV 就不寫。

### S_1_5｜前卡回檢（`ls_strategy/15-12-2026_SPY_AUTO_strategy.md`；三分類）

12-15 之後的價格：12-15 收 688.57、12-16 收 696.09，都來自 DT Previous Close。12-17 只有盤中開盤約 705.3，不算收盤。

| 前卡宣稱 | 實際 | 分類 |
|---|---|---|
| T3：689 到 700 帶內「不動、不追空」 | 12-15 收 688.57，跌出帶外；12-16 +1.09%，收 696.09 | **成立**（單一樣本：12-15 收盤追空，下一場就虧） |
| T5：收盤 < 679 ⇒ 不在洞裡砍 | 最低收盤 688.57 | **未檢驗** |
| T1：連 2 場收盤 >= 719 ⇒ 重啟多頭 | 最高收盤 696.09 | **未檢驗** |
| 失效條件：PW 不再是 700、CW／HW 再跳、FN 改 Pivot ⇒ 本表重算 | 三條都發生（見 S_1_4 體質重驗） | **成立**，所以本卡重建觸發表 |
| 「負 gamma 下高波動、雙向」 | 12-15 −1.27%、12-16 +1.09%；scan 的日 1σ 是 1.25% | **成立**（屬描述性陳述） |
| IV 隱含：4 場內收破 689 約 48.7%（12-15 到 12-18） | 12-15 收 688.57 | 不是帳本列（我方 ≈ IV），只記錄：**事件已發生** |
| IV 隱含：4 場內收在 719 以上約 16.3% | 窗口到 12-18，至今沒發生 | 不是帳本列，只記錄：**尚未結算** |
| FN「7k 是 floor」（前卡**沒有採用**，只轉述） | 12-15 SPY 收 688.57，`CC` 換算 SPX 約 6,899，在 7,000 下方 | 以收盤口徑看**證偽**（用 SPY 代理換算）。FN 12-17 已把 Pivot 下修到 6,980 |

前卡沒有帳本列，沒有帳本 id 可回寫。本卡也不寫帳本列，理由見 S_1_3。
