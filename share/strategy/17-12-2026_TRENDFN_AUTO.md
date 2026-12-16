> 🔒 分享版：已移除個人持倉／部位／保護與帳戶資訊（shareana rule3）。

# TRENDFN 17-12-2026（自動，FN 落地後）

## S_1｜AUTO FN_TREND 07:08｜VIX 到期後 SPX 漲 1.1% 收在 6,974，離 7,000 只差 26 點，vol 同步回落，22:08 判讀的「往 7,000 回測」主路徑已大致走完。到 12/18 OPEX 前偏多看 7,000→7,200

**TL;DR**
- **主路徑兌現了一大半。** 12/16 SPX +1.1%，收 6,974，盤中振幅 158bps。收盤仍在 PW/KGS 7,000 下方。SG 的隱含 1 日區間 6,873–6,981 上下緣都守住（`16-12-2026_founders_PM.md:28,32`）。前一輪（16-12 TRENDFN S_2）判「從 6,894 往 7,000 回測、不續跌」，目前方向正確，但還沒收上 7,000。
- **VIX 到期後，vol 和現貨重新同步，這次是往漲的方向。** VIX −2 點收 24，VVIX −6 點收 100，fixed-strike vol 降 0.2–1.0 點（`:28,46`）。這和 12/16 AM 的推論一致：VIX 到期清掉之後，「股漲 vol 降」可以恢復（`16-12-2026_founders_AM.md:44`）。12/13 週報的看法是「capitulation 未發生、washout 在 6,800 附近」（`13-12-2026_sg_weekly.md:41-47`）。這條看法還沒被證偽，但機率下降，因為 6,873 的支撐守住了，vol 也在下降。

**縮寫對照**
- FN = Founder's Note (SG 平日 AM／PM 筆記)
- OPEX = Options Expiration (期權到期；12/18 為三巫日加指數再平衡)
- PW = Put Wall (SG 標示的最大 put gamma 履約價)
- KGS = Key Gamma Strike (SG 關鍵 gamma 履約價)
- HIRO = SG 即時 delta 流向指標
- 0DTE = 0 Days To Expiration (當日到期期權)
- IV / ATM = Implied Volatility / At The Money (隱含波動率／價平)
- VVIX = VIX 的波動率指數
- OI = Open Interest (未平倉量)
- ER = Earnings Report (財報)
- BoJ = Bank of Japan (日本央行)
- DTE = Days To Expiration (距到期天數)
- ANT = Anthropic（11-19 上市）

### S_1_1 跨日觀點軌跡（接續 16-12 TRENDFN S_2_1）

| 日期 | 來源 | SG 主判 | 收盤（FN 自報） | 判讀 |
|---|---|---|---|---|
| 12/13 週報 | `13-12-2026_sg_weekly.md:45-49` | durable low 未成、washout 約 6,800、Risk Pivot 7,200 | 12/11 收 7,066（前卡已引） | 偏空 |
| 12/14 AM | 前卡已引 | 翻多：7k 是 12 月底 | 12/14 收 6,985 | 被打穿 |
| 12/15 PM | 前卡已引 | 收在 PW/KGS 下方 | 6,894 | 7k 底失守 |
| 12/16 AM | `16-12-2026_founders_AM.md:32,36` | 自認判斷失準；7k 改稱「OPEX 前的 gamma 黑洞＝fair value」 | 盤前 ES +0.5%、NQ +1.1%（`:28`） | 改讀成「磁吸」 |
| **12/16 PM** | `16-12-2026_founders_PM.md:28-46` | VIX 到期後反彈；1 日隱含區間上下緣都守住 | **6,974（+1.1%）** | **往磁吸點推進，還差 26 點** |

**這次新增的東西：**
1. **SG 這次的判斷落地了。** 12/16 AM 的兩個判斷，「7k 磁吸」和「VIX 到期後 vol 重新同步」，PM 都兌現了。VIX 收在 max pain 23–25 區間內（`16-12-2026_founders_PM.md:30`）。不過前卡記錄過 SG 7 個交易日內改版 3 次，所以**仍以水位為主、敘事為輔**，一場的命中不足以把 SG 的方向判斷升回高權重。
2. **VIX 到期 OI 比例的口徑分歧收斂了一部分。** 前卡記錄 85% 對 >92% 兩個數字。12/16 PM 寫「more than 85%」（`:30`），和 AM 的「about +85%」（`16-12-2026_founders_AM.md:44`）一致。15-12 PM 的 >92% 是唯一的離群值，本輪沒有重讀，原因未查。
3. **「選股市場」。** 指數端和個股端的 flow 分歧。個股端的長天期 call 集中在 MU、NVDA，指數層沒有加長天期多單（`16-12-2026_founders_PM.md:42`）。

- SPX **收盤 ≥ 7,000**：磁吸完成。之後要收復 7,200（banner Pivot，也是週報 Risk Pivot，`13-12-2026_sg_weekly.md:49`），才算回到 SG「OPEX 後賣 vol，12/31 pin 7,250」的完整多頭劇本。
- SPX **收盤 < 6,873**（12/16 守住的隱含 1 日低點）：預警，主路徑降級。
- SPX **收盤 < 6,800**：週報 washout 錨失守，作廢，回到 16-12 TRENDFN S_1 的下測路徑。

### S_1_2 結構層：vol 回落的意義與 OPEX 定價

- **spot-vol 恢復負相關。** 12/16 AM 說 SPX 跌 2–3% 而 fixed-strike vol 反而下降，「vols don't seem to care」（`16-12-2026_founders_AM.md:36,40`）。12/16 PM 是現貨漲、vol 降（`16-12-2026_founders_PM.md:28,46`）。兩者合起來，代表 VIX 到期前那段「vol 不跟跌」的錯位，至少在上漲方向已經修正。**目前還沒驗證的是另一個方向**：下跌時 vol 會不會照常上升。這要等下一次下跌場才能看到。
- **OPEX 定價。** 12/18 的 SPX ATM IV 是 26.58%，隱含 OPEX 當日約 166bps 的波動（`16-12-2026_founders_PM.md:46`）。以 6,974 為基準，±166bps 約等於 6,858–7,090（我方換算）。下緣接近 6,873 預警線，上緣接近 7,100 阻力。換句話說，**OPEX 當天的一個標準差，就可能碰到單向判讀的兩條線**。
- **gamma 地形（引自前卡，本輪未重驗 data_table）。** banner 仍寫 gamma 在 <6,900 近乎持平、<6,600 轉正（`16-12-2026_founders_PM.md:19`）。AM 補充 OPEX 後 6,750 以下轉正（`16-12-2026_founders_AM.md:32`）。本輪用 Glob 查不到 12-16 的 data_table 檔，水位只用 FN 正文與 banner。

### S_1_3 前瞻層：事件日曆（週報＋FN）

| 日期（美東） | 事件 | 註記 |
|---|---|---|
| 12/17 | MU ER | 週報有列（`13-12-2026_sg_weekly.md:63`）。12/16 個股端長天期 call 集中在 MU（`16-12-2026_founders_PM.md:42`）。AMC 的話，結果約在 12/18 04:00 TPE 揭曉 |
| 12/17 | BoJ 決議 | 前卡引自 15-12 PM，本輪未重讀 |
| 12/18 | 三巫 OPEX | ATM IV 26.58%，約 166bps（`16-12-2026_founders_PM.md:46`）；週報說 forward IV 在 12/18 有 4–8 點缺口，事件風險可能被低估（`13-12-2026_sg_weekly.md:69`） |
| 12/24 / 12/25 | 半日市 / 休市 | banner `16-12-2026_founders_PM.md:14-15` |
| 12/31 | 年底 OPEX | 7,250 附近約 6 萬口到期，SG 認為可能是天花板（`16-12-2026_founders_AM.md:32`） |


