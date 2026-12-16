> 🔒 分享版：已移除個人持倉／部位／保護與帳戶資訊（shareana rule3）。

# TRENDFN 15-12-2026（自動，FN 落地後）

## S_1｜AUTO FN_TREND 22:09

## S_1

**TL;DR**
- **矛盾在哪**：12/14 收 6,985，跌破 FN 所寫的 PW/Key Gamma 7,000（來源 `14-12-2026_founders_PM.md:36`），但 12/15 AM 仍說 7k 是底。依據有兩條：ES +70bps、NQ +100bps（PPI 前盤前），以及「<6,900 gamma 近乎持平、<6,600 轉正」。換句話說，7k 能守住是靠「下方沒有燃料」撐著，不是靠正 gamma 吸住。
- **關鍵風險**：MM gamma 約 −$5bn，SG 說這「在歷史資料集最負的一端或附近」，而且會一路更負到 12/31 OPEX；12/18 清不掉大部分（`15-12-2026_founders_AM.md:32`）。近 5 場有 4 場開盤急拉後劇烈反轉。

**縮寫對照**
- FN = Founder's Note (SG 平日盤前/盤後筆記)
- OPEX = Options Expiration (期權到期日；12/18 為三巫日 Triple Witching)
- MM = Market Maker (造市商)
- PW / CW = Put Wall / Call Wall (SG 標示的最大 put／call gamma 履約價)
- HIRO = SG 的即時 delta 流向指標
- vanna = delta 對 IV 的敏感度；IV 下降時迫使造市商回補 delta
- IV / RV = Implied / Realized Volatility (隱含／已實現波動率)
- ER = Earnings Report (財報)
- PPI = Producer Price Index (生產者物價指數)
- MNQ = Micro E-mini Nasdaq-100 期貨

### S_1_1 跨日觀點軌跡（FN＋週報並讀）

| 日期 | 來源 | SG 主判 | 下檔錨 | 上檔／釘位 |
|---|---|---|---|---|
| 12/07 | FN（引自 12/13 週報 :25 與 12/14 AM banner 刪除線） | 風險很高，建議加 ~7k put fly | 7,100–7,000，washout 6,700s | 收復 7,320 → 7,400 |
| 12/11 AM/PM | `11-12-2026_founders_AM.md:19,40-48` | OPEX 前不穩，之後轉強 | 低點看 6,800s | 7,250 年底 pin；12/31 7,250 call fly $3.55 約 10:1 |
| 12/11 PM | `11-12-2026_founders_PM.md:32,50` | 波動重置 | — | SPX 收 7,066；VIX 23；12/15 ATM IV 19% vs 1M RV 28% |
| 12/13 週報 | `13-12-2026_sg_weekly.md:41-51` | 「durable low 尚未出現」；VIX 沒有隨價格下跌而上升＝還沒 capitulation | washout 約 6,800；Risk Pivot 7,200 | 7,250 是大型 pin strike |
| 12/14 PM | `14-12-2026_founders_PM.md:32-50` | 收 6,985（−1.2%），跌破 7,000；尾盤 10 分鐘 HIRO 從 −$1bn 瀑布到 −$6bn | — | 本週 Fixed Strike Vol +3–6 點 |
| 12/15 AM | `15-12-2026_founders_AM.md:19,32-48` | 維持 7k 底，路徑不變；12/18 後 vol crush＋vanna 推升 | MM gamma 約 −$5bn（歷史最負附近） | 7,250 for 12/31 |


### S_1_2 結構層：為什麼「底部」和「最負 gamma」可以同時成立

- 12/14 AM 的 gamma 拆分（as-of 12/11 收盤）：spot 上方 −$1.98B、下方 −$2.82B，合計 −$4.80B（前一日 −$3.94B）（`14-12-2026_founders_AM.md:36`）。12/15 AM 再到約 −$5bn。
- 負 gamma 集中在 spot 附近到 7,250，加上 JPM collar 讓 7,250 附近再負「幾 bn」；下方 ≤6,600 則被 collar 與賣出的 OTM put 墊成正 gamma（`14-12-2026_founders_AM.md:38`；`11-12-2026_founders_AM.md:42-44`）。
- 所以結論是：**波動放大、方向往下的燃料不足**。盤中假突破會持續，12/14 是開盤衝 7,200 後收 6,985。但要跌破 6,800 需要新的利空頭條。SG 自己點名的頭條風險是 12/14 AM 的 NVDA 晶片出口管制報導（`14-12-2026_founders_AM.md:34`）。
- 波動率：SPX 10 日 RV 18.2%、20 日 RV 28.0%；VIX 比前者高 6.4 點、比後者低 3.4 點（`15-12-2026_founders_AM.md:46`）。兩式反推 VIX 都約 24.6，是我方推算，as-of 12/14 收盤。PPI 約有 1/3 vol 點溢價；12/18 之後 SPX IV「急縮」。

### S_1_3 前瞻層：事件日曆（週報＋FN banner）

| 日期 | 事件 | SG 的看法 |
|---|---|---|
| 12/15 | PPI 08:30 ET（台北 21:30） | 約 1/3 vol 點溢價；週報說 forward IV 在 12/15、12/18 有 4–8 點缺口，可能低估事件風險（`13-12-2026_sg_weekly.md:69`） |
| 12/17 | MU ER | 與我方 MU 900C 直接相關（見 S_1_4） |
| 12/18 | 三巫 OPEX | 波動轉折點；但最大 gamma 源是 12/31 |
| 12/24 / 12/25 | 半日市 / 休市 | 聖誕週 vol crush |

