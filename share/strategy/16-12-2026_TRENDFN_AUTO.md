> 🔒 分享版：已移除個人持倉／部位／保護與帳戶資訊（shareana rule3）。

# TRENDFN 16-12-2026（自動，FN 落地後）

## S_1

**TL;DR**
- **SG 的底被打穿，但 banner 沒撤。** 12/14 AM SG 翻多，說「7k 是 12 月底部」。之後兩場都收在 7,000 下：12/14 收 6,985（`14-12-2026_founders_PM.md:36`），12/15 收 6,894（`15-12-2026_founders_PM.md:36`）。12/15 PM 的 banner 仍掛「Update 12/14：7k as a bottom」（`:19`），正文卻改口「AM 就警告過 6,800–6,900 retest」（`:36`）。但 12/15 AM 原文是「Yesterday we reduced this week's bearish forecast, suggesting that 7k would be a floor」（`15-12-2026_founders_AM.md:40`）。PM 這句是事後歸因，不能當成 SG 事前就看空的證據。
- **週報的觀點回來了。** 12/13 週報說「durable low 尚未出現、capitulation 還沒發生、washout 約 6,800」（`13-12-2026_sg_weekly.md:41-47`）。昨天我方判定這段已被 12/14 Update 蓋過；現在價格證明週報那條比較準。12/15 的 VIX 只漲 3% 到 25，fixed-strike IV「little changed」（`15-12-2026_founders_PM.md:30,46`），代表 capitulation 仍未出現。

**縮寫對照**
- FN = Founder's Note (SG 平日盤前 AM／盤後 PM 筆記)
- OPEX = Options Expiration (期權到期日；12/18 為三巫日 Triple Witching)
- PW = Put Wall (SG 標示的最大 put gamma 履約價)
- KGS = Key Gamma Strike (SG 關鍵 gamma 履約價)
- ZG = Zero Gamma (gamma 翻號價位)
- HIRO = SG 即時 delta 流向指標
- 0DTE = 0 Days To Expiration (當日到期期權)
- MM = Market Maker (造市商)
- vanna = delta 對 IV 的敏感度；IV 下降時迫使造市商回補 delta
- IV / RV = Implied / Realized Volatility (隱含／已實現波動率)
- ATM = At The Money (價平)
- VVIX = VIX 的波動率指數
- COR = Cboe Correlation Index (成分股隱含相關性指數)
- BoJ = Bank of Japan (日本央行)
- ER = Earnings Report (財報)
- PPI = Producer Price Index (生產者物價指數)
- MNQ = Micro E-mini Nasdaq-100 期貨
- UTP = 我方盤中更新流程（commit 紀錄）

### S_1_1 跨日觀點軌跡（接續 15-12 TRENDFN 的表）

| 日期 | 來源 | SG 主判 | 實際收盤（FN 自報） | 判讀 |
|---|---|---|---|---|
| 12/13 週報 | `13-12-2026_sg_weekly.md:45-51` | durable low 未成，washout 約 6,800，Risk Pivot 7,200 | （12/11 收 7,066，`11-12-2026_founders_PM.md:32`） | 偏空、等 capitulation |
| 12/14 AM | `14-12-2026_founders_AM.md:38,44` | **翻多**：「7k seems like it for Dec」，疊 call spread 到 7,250 | — | 多頭 regime |
| 12/14 PM | `14-12-2026_founders_PM.md:36,44` | 尾盤 HIRO 從 −$1bn 瀑布到 −$6bn | **6,985**（−1.2%） | 第一次收破 7,000 |
| 12/15 AM | `15-12-2026_founders_AM.md:32,40,44` | 維持 7k floor；MM gamma 約 −$5bn，在歷史最負附近 | 盤前 ES +70bps、NQ +100bps | 盤前反彈被當成確認 |
| 12/15 PM | `15-12-2026_founders_PM.md:30-42` | 收在 PW/KGS 7,000 下方；改口「AM 警告過 6,800–6,900」 | **6,894**（−1.3%），NDX −0.8% | **第二次收破，跌破 6,900** |

**這兩天的新變化：**
1. **開盤急拉、收盤瀑布，模式連 2 場。** 12/15 AM 統計「近 5 場有 4 場開盤急拉後反轉」（`15-12-2026_founders_AM.md:36`）。12/14、12/15 兩場都是收盤前 10 分鐘 0DTE put 造成 waterfall。12/15 的主角是約 9,000 口客戶買進的 6,900 put，在價平附近造成 peak negative gamma（`15-12-2026_founders_PM.md:38-40`）。依我方紀律，PM HIRO 是事後歸因，不當隔夜方向訊號。這裡只確認一件事：當沖的 0DTE 流在主導收盤價。
4. **宏觀壓力。** CME FedWatch 1 月升息機率 82%（`15-12-2026_founders_PM.md:28`）；12/13 週報記錄 FOMC 已升到 4.00–4.25%（`13-12-2026_sg_weekly.md:15`）。美元創 2025-03 以來高點、10Y 4.85%（`14-12-2026_founders_PM.md:34`）。PPI 核心偏熱。BoJ 週四決議是 PM 首次點名的新風險（`15-12-2026_founders_PM.md:50`）。

**趨勢判讀（單向）**：SG 12/14 的翻多判斷兩場內失效。目前 regime 是「負 gamma、未 capitulation、OPEX 前下測」。7,000 已經從支撐轉成上檔壓力：12/15 banner 的阻力表首次把 7,100 列為第一道（`15-12-2026_founders_PM.md:22`；12/14 的 banner 沒有，`14-12-2026_founders_PM.md:26`）。12/15 banner 的支撐只剩 7,000 與 6,800（`:24`）。依我方「破 PW 是超賣訊號，不是必然加速」的紀律，這裡不追空；跌破後該買的是凸性。

### S_1_2 結構層：<6,900 為何不再有 gamma 剎車

- 12/14 SG 的說法是「gamma 在 <6,900 近乎持平、<6,600 轉正」（banner `15-12-2026_founders_PM.md:19`）。換句話說，6,900 以下到 6,600 之間，dealer 既不會放大跌勢，也不會吸收跌勢。現在 spot 6,894 就站在這段真空的上緣。6,800 是 SG 的支撐（`:24`），也是週報的 washout 錨（`13-12-2026_sg_weekly.md:47`）。
- **波動率還沒跟上價格。** fixed-strike IV「little changed」，SG 解讀為短期機械性流動，不是押注長期波動上升（`15-12-2026_founders_PM.md:46`）。週報的框架是：put skew 陡，價格下跌時 vol 應該上升；vol 沒上升就代表還沒 capitulation（`13-12-2026_sg_weekly.md:37-41`）。兩者合起來看，這次下跌還沒出現底部常見的 vol 急升。
- 12/16 SPX ATM IV 27.99%，對應盤中約 175bps 的波動（`15-12-2026_founders_PM.md:46`）。12/15 AM 時，10 日 RV 18.2%、20 日 RV 28.0%（`15-12-2026_founders_AM.md:46`）。
- **水位交叉驗證（部分）**：依我方 UTP 紀錄（commit `511eeb46` 訊息，as-of 12-14），PW＝KGS 7,000 已連 3 場，ZG 從 7,294 降到 7,264。本輪沒有直接讀到 SG_DATA 的 data_table 檔（Glob 查無 12-15/12-16 檔），所以 12/15 收盤後的新場次水位尚未驗證。

### S_1_3 前瞻層：事件日曆（週報＋FN）

| 日期 | 事件 | SG 的看法／我方註記 |
|---|---|---|
| 12/16（今晚美東） | VIX 到期 | 現有 VIX 期權 OI 超過 92% 到期（`15-12-2026_founders_PM.md:36`）；SG 原本預期會助長 vol selling（`14-12-2026_founders_AM.md:42`） |
| 12/17 | MU ER；Jobless Claims | 週報列 MU（`13-12-2026_sg_weekly.md:63`）；AM 說 Claims 也帶額外 vol（`15-12-2026_founders_AM.md:46`） |
| 12/17（週四） | BoJ 利率決議 | PM 新增的風險事件（`15-12-2026_founders_PM.md:50`） |
| 12/18 | 三巫 OPEX＋指數再平衡 | 「史上最大期權到期」，可能是波動很大的一場（`:50`）；之後 SPX IV 急縮（`15-12-2026_founders_AM.md:46`） |
| 12/24 / 12/25 | 半日市 / 休市 | SG 原劇本：聖誕週 vol crush |
| 12/31 | 年底 OPEX | 7,250 pin；最大的 gamma 來源在這天，12/18 清不掉（`15-12-2026_founders_AM.md:32,48`） |

週報指出 forward IV 在 12/15、12/18 各有 4–8 點缺口，市場可能低估事件風險（`13-12-2026_sg_weekly.md:69`）。12/15 實際跌 1.3%，加上本週還有 OPEX＋再平衡＋BoJ，這條警告依然有效。

## S_2｜AUTO FN_TREND 22:08

## S_2

**TL;DR**
- **SG 的判斷第三次改版，這次也承認之前判斷不好。** 12/16 AM 原文寫自己「上週喊 6,800s、週一又改成 7k 支撐，clearly not the best call」（`16-12-2026_founders_AM.md:36`）。新說法是「7k 是 OPEX 前的 gamma black hole，讀作週五前的 fair value」（`:32`）。Banner 還是 12/14 那版，沒更新（`:19-24`）。所以 07:08 S_1 判讀的「OPEX 前下測 6,800」要降級：從主路徑改成作廢路徑。主路徑改為**在 6,894 與 7,000 之間被磁吸，偏向往 7,000 回測**。盤前 ES +50bps、NQ +110bps（`:28`，as-of 07:00 ET＝20:00 TPE，FN 自報，不是我方取價）。
- **波動率不認同這段下跌，這點和週報的解讀方向相反。** 根據 FN（`:36,40`）：週一以來 SPX 跌了 2–3%，fixed-strike vol 反而下降；1 個月 RV 27%，VIX 約 24–25，IV 對 RV 持平甚至偏負；SPX 收盤已跌破 11/20 低點，但 VIX 只有 24、VVIX 105，11/20 當時是 VIX 約 30、VVIX +140。週報把「跌了 vol 不漲」讀成「還沒 capitulation，durable low 未成」（`13-12-2026_sg_weekly.md:41-45`），FN 則讀成「vol 不在乎這波賣壓」。**我方採用 FN 的讀法**，理由是最新來源優先，而且多一筆 VIX 到期的機械性解釋，見 S_2_2。這條判讀的作廢條件是：VIX 到期後 vol 和現貨同步，往「跌、vol 升」那個方向走，而且 SPX 收盤破 6,800。

**縮寫對照**
- FN = Founder's Note (SG 平日 AM／PM 筆記)
- OPEX = Options Expiration (期權到期；12/18 三巫＋指數再平衡)
- ES / NQ = E-mini S&P 500 / E-mini Nasdaq-100 期貨
- MNQ / MES = Micro E-mini Nasdaq-100 / S&P 500 期貨
- KGS = Key Gamma Strike (SG 關鍵 gamma 履約價)
- PW = Put Wall (SG 最大 put gamma 履約價)
- IV / RV = Implied / Realized Volatility (隱含／已實現波動率)
- VVIX = VIX 的波動率指數
- OI = Open Interest (未平倉量)
- DTE = Days To Expiration (距到期天數)
- ER = Earnings Report (財報)
- BoJ = Bank of Japan (日本央行)

### S_2_1 跨日觀點軌跡（接續 S_1_1 的表）

| 日期 | 來源 | SG 主判 | 收盤／盤前（FN 自報） | 判讀 |
|---|---|---|---|---|
| 12/13 週報 | `13-12-2026_sg_weekly.md:45-49` | durable low 未成，washout 約 6,800，Risk Pivot 7,200 | 12/11 收 7,066 | 偏空 |
| 12/14 AM | `14-12-2026_founders_AM.md`（S_1_1 已引） | 翻多：7k 是 12 月底 | — | 多 |
| 12/15 PM | `15-12-2026_founders_PM.md:36` | 收在 PW/KGS 7,000 下方 | **6,894** | 7k 底失守 |
| **12/16 AM** | `16-12-2026_founders_AM.md:32,36,44` | **自認判斷失準**；7k 改稱「gamma 黑洞＝OPEX 前 fair value」；VIX 到期後 vol 可能和現貨重新同步 | 盤前 ES +0.5%、NQ +1.1% | **改讀成「磁吸」，不再說是「底」** |

**這次新增的東西：**
1. **SG 的定位從「支撐」改成「磁吸」。** 「底」是有方向的說法。「fair value」意思是 OPEX 前價格會被吸往 7,000，上下都可能。SG 從 7,000 下方往上看時，7,000 是磁吸目標而不是支撐，所以 S_1 寫的「7,000 已由支撐轉壓力」要修正成「7,000 是 OPEX 前的吸附點」。

- SPX **收盤 ≥ 7,000**：磁吸完成，SG 的「OPEX 後賣 vol，下週推升，12/31 pin 7,250（約 6 萬口）」劇本重新成立（`16-12-2026_founders_AM.md:32`）。
- SPX **收盤 < 6,800**：週報的 washout 錨失守，FN 的「vol 不在乎」讀法被證偽，回到 S_1 的作廢路徑。

### S_2_2 結構層：VIX 到期與 OPEX 後的 gamma 地形

- **OPEX 後 gamma 地形上移。** Banner 寫 gamma 在 <6,600 為正、<6,900 近乎持平（`:19`）。12/16 AM 補充：扣掉週五 OPEX 後，gamma 在 **6,750** 就轉正（`:32`）。換句話說，**12/18 之後下方的緩衝區從 6,600 上移到 6,750**，dealer 在 6,750 以下會變成接盤方。6,800（週報 washout 錨）和 6,750（OPEX 後正 gamma 起點）之間只差 50 點，這段就是 12/31 保護 put spread 的下緣錨。
- **IV 和 RV 的落差。** 根據 FN：1 個月 RV 27%，VIX 約 24（`:36,40`）。5 日 RV 原文寫「2-%」，看起來是筆誤（缺一位數），**不引用**。週報在 12/13 也指出 ATM IV 19% 對比 1 個月 RV 28%，「options risk premium appears inexpensive」（`13-12-2026_sg_weekly.md:71`）。兩份來源都是同一個方向：**IV 相對 RV 偏低，對買保護有利**。

### S_2_3 前瞻層：事件日曆（只列新增或變動的項目，其餘見 S_1_3）

| 日期 | 事件 | 新註記 |
|---|---|---|
| 12/16 22:30 TPE | VIX 到期 | 約 85% 或超過 92% 的 VIX OI 歸零，到期後 vol 可能重新和現貨同步（`16-12-2026_founders_AM.md:44`） |
| 12/17 | MU ER、BoJ、Claims | 沒有變動 |
| 12/18 | 三巫 OPEX | 7,000 是 OPEX 前的磁吸點（`:32`） |
| 12/18 之後 | gamma 地形 | 6,750 以下轉正 gamma（`:32`） |
| 12/24 / 12/25 | 半日市 / 休市 | 見 banner `:14-15` |
| 12/31 | 年底 OPEX | 7,250 附近約 6 萬口到期，SG 說可能是天花板（「cauterized」，`:32`） |

