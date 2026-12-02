> 🔒 分享版：已移除個人持倉／部位／保護與帳戶資訊（shareana rule3）。

# TSM 策略卡（自動，FP 落地後 TREND2+TREND）

## S_1｜AUTO TSM TREND2+TREND 21:14｜12-01 收 $378.01（+3.46%）；PW 跳到 400（只有 1 場，而且在現價上方）、ATM IV 再降 4.5pt；觸發價維持 342.09，不重設

### S_1_1｜TL;DR

1. **現價 $378.01**，是 12-01 的真收盤。
   - 來源有三個，數字一致：DT `SPX_data-table_2026-12-02.csv` L4330 的 Previous Close、`history_v4/TSM_v4_gex_2026-12-02.csv` L2、FP `flowpatrol_2026_12_02.log` L116 的 px。
   - 比 11-30 的 365.37 **+3.46%**（FP 1dR 3.46%），近 5 日 +4.04%（FP 5dR）。
   - 本卡 as-of 是 12-02 21:14 TPE（約 08:14 ET），12-02 RTH 還沒開盤。
3. **保護現況**：
   - BePS 現值 $2,326，成本 $4,579，UPL −$2,253（L39-40）。
   - TSM 兩腳的 θ 合計 **−$55/日**（L86-87）。
4. **體質**（DT 12-01 場次，對照 11-30）：
   - IV 45.32 → **40.84**，RV 90.43 → **89.07**，VRP **−48.23pt**。
   - IVR .454 → **.317**，GarchR .817 → **.779**，SkewR .080 → **.212**。
   - NE skew：scan L215 的 25Δ/95Δ 差從 +14.3pt 收窄到 **+9.2pt**。
   - 讀法：put 溢價繼續收窄，但 VRP 仍深負，「不賣 premium」照舊適用。
5. **牆位**（DT SSOT，和 history_v4 交叉核對一致）：
   - **PW 350 → 400**，只有 1 場，而且 PW 跑到現價**上方** +5.8%。PW 近 7 場換了 5 次值，**不穩定**。
   - KGS 360 → 400，KDS 330 → 360。
   - HW 400 **連 11 場**，CW 420 **連 7 場**。
   - 依紀律 (d)，牆位只作描述。
6. **FP**（session 12-01）：
   - **Feb19'27 包裹 380/520 → 420/530**：greek 判讀是同到期 BuCS 往上捲。四腳淨 d$ 約 −19.8M、淨 v$ 約 +62k，接近 delta 中性的換位。
   - **Jan19'29 350C BUY**：d$ +263.85M，prem 163.64M。
   - **Feb19'27 400P**：SELL，但只是 prem 口徑。
   - 開倉還是平倉：**未檢驗**（ladder 12-01 的 OI 還沒落地，11-30 的 gz 本輪權限也讀不了）。
7. **同 moneyness IV**：對 11-26 的網格，**15 格全部下修 −2.2 到 −15.1pp**。
   - 但取數時間是 08:15 ET **盤前**，yfinance 盤前 IV 不可靠。
   - 網格也有非單調的格子（Jan15 −10% 51.4% 高於 −15% 50.1%）。
   - ⇒ 方向和 DT ATM IV −4.5pt 一致，但**證據等級降一級**，RTH 再覆核。
   - 缺口腿 T-G 的觸發價**維持收盤 < 342.09**。依 [[feedback_veto_hysteresis_and_trigger_reset_cadence]]，觸發價只在財報卡或估值卡重設。新的週 1σ 下緣 356.62 只作描述。
9. **預測帳本：本輪不寫**。理由是我方機率約等於 IV，見 S_1_6。

| 縮寫 | 全稱（說明） |
|---|---|
| DT | SG data_table（牆位 SSOT） |
| PW / CW / HW / KGS / KDS | Put Wall / Call Wall / Hedge Wall / Key Gamma Strike / Key Delta Strike |
| IVR / GarchR / SkewR | IV Rank / Garch Rank / Skew Rank（高＝call 相對貴） |
| RV / VRP | 1M 實現波動 / IV − RV |
| OIM | SG Options Implied Move（日 σ 口徑，不是財報 IM） |
| NE | Next Expiration（近月） |
| LVP / HVP | synth 最正 gamma 價位 / 最負 gamma 價位 |
| DR / Act | Delta Ratio / Activity Factor |
| FP / FN | SG FlowPatrol / Founder's Note |
| d$ / g$ / v$ | FP 的 delta／gamma／vega 名目（買方側） |
| bto / btc / sto / stc | buy-to-open / buy-to-close / sell-to-open / sell-to-close |
| BePS / BuCS | Bear Put Spread / Bull Call Spread |
| LEAP | 長天期（>1 年）選擇權 |
| RTH | 美股正規交易時段 |
| NFP / FOMC | 非農就業報告 / 聯準會利率會議 |
| ER / BMO / AMC | 財報 / 開盤前公布 / 收盤後公布 |
| mgrid | `strategy_card_kit moneyness` 的同 moneyness IV 網格行 |

### S_1_2｜TREND2 跨日框架

**資料時點**

| 來源 | as-of | 備註 |
|---|---|---|
| DT `SPX_data-table_2026-12-02.csv` L4330 | **12-01 場次**（PC 378.01；meta `sg_quote_date` 2026-12-01） | meta 的 endpoint 是 `/synth_oi/...`，前一份是 `v4_api`。但牆位和 IV 欄和 history_v4 12-01 列逐欄相同，**不是換源跳動** |
| history_v4 `TSM_v4_gex_2026-12-02.csv` L2-12 | 11-16～12-01 | 序列取自這裡 |
| scan `02-12-2026_TSM_scan_result.md` 21:06:08 | v4／synth／dt 都是 12-01（L5） | 牆位來源標籤是 (V4) |
| FP `flowpatrol_2026_12_02.log` | session_date 2026-12-01（L6） | — |
| `strategy_card_kit` moneyness／catalysts | 12-02 08:15 ET（**盤前**） | 本輪工具可以跑了 |
| `forecast_ledger implied` | 12-02 盤前 chain | 見 S_1_6 |
| strike_ladder TSM | 最新 OI as-of 11-30（meta），gz 本輪讀不了 | 12-01 的 ΔOI 未檢驗 |

**DT／history_v4 跨日**

| 場次 | 收盤 | PW | CW | HW | KGS | KDS | IVR | GarchR | SkewR | IV | RV | VRP |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| 11-20 | 319.55 | 300 | 420 | 400 | 330 | 200 | 1.00 | 1.00 | .004 | 63.10 | 71.01 | −7.91 |
| 11-23 | 363.34 | 350 | 420 | 400 | 360 | 330 | .708 | 1.00 | .032 | 53.57 | 88.34 | −34.77 |
| 11-24 | 349.20 | 350 | 420 | 400 | 360 | 200 | .846 | .966 | .036 | 58.09 | 86.81 | −28.72 |
| 11-25 | 342.34 | 320 | 420 | 400 | 360 | 200 | .857 | .907 | .028 | 58.43 | 84.79 | −26.36 |
| 11-27 | 353.34 | 320 | 420 | 400 | 360 | 350 | .706 | .859 | .028 | 53.52 | 86.85 | −33.33 |
| 11-30 | 365.37 | 350 | 420 | 400 | 360 | 330 | .454 | .817 | .080 | 45.32 | 90.43 | −45.11 |
| **12-01** | **378.01** | **400** | **420** | **400** | **400** | **360** | **.317** | **.779** | **.212** | **40.84** | **89.07** | **−48.23** |

- 11-30 以前的 HW／KGS／KDS 取自前卡 S_1_3。PW／CW／IV 系列和 history_v4 的 LVP／HVP 欄逐場核對一致。

**牆位持續性**（[[feedback_wall_levels_ssot_sg_data_table]]）

- **PW 400 只有 1 場，而且在現價上方 +5.8%**。
  - scan L193 寫「已跌破 PW，保護帶失守」，這句是**標籤化敘事**。實際上價格是往上走（+3.46%），是 PW 從 350 往上跳了 50 點，不是價格跌破。**不採用**。
- **HW 400 連 11 場**，距現價 +5.8%。**CW 420 連 7 場**，+11.1%。
- KGS 360 → 400，KGS 360 的連續紀錄在 5 場後中斷。

**Vol**

- ATM 1M IV 連 3 場下修：53.52 → 45.32 → 40.84。RV 維持在 89 附近，VRP −48.23，是表內最深的負值。
- IVR .317 的成因：財報要到 2027-01-14，所以**不是**財報後的季節性下修，而是 11 月事件型墊高正在退潮。
- SkewR .080 → .212，NE skew 差 +14.3 → **+9.2pt**，年化 +16.7 → **+10.6pt**（scan L215-216）。put 溢價連 2 場收窄，但 25Δ/95Δ 仍是正 skew。
- IV Slope 從 −1.34 變成 **−0.96**（L245），倒掛變淺。scan L246 又寫「財報型 backwardation」，但財報還有 44 天，**不採用**。照舊**不賣 straddle 或 condor**。
- scan /vol 打 +4/5「vol 明顯便宜」（L259）：這是 ATM 加上 GARCH 讀數，依紀律 (b) **只當旁證**。

**期望區間**（scan L201-210，OIM 日 σ 9.74，中心 378.32）

| 區間 | 下緣 | 上緣 |
|---|--:|--:|
| 日 1σ | 368.61 | 388.03 |
| **週 1σ** | **356.62** | **400.02** |
| 月 1σ | 333.84 | 422.80 |
| 週 2σ | 334.91 | 421.73 |

**synth 跨日**（scan L107-124）

| 場次 | LVP | HVP | 大 Call OI | 大 Put OI | P/C OI | DR | Act |
|---|--:|--:|--:|--:|--:|--:|--:|
| 11-25 | 330 | 450 | 420 | 330 | .80 | .78 | .45 |
| 11-27 | 312 | 428 | 420 | 330 | .81 | 1.17 | .95 |
| 11-30 | 322 | 480 | 420 | 330 | .82 | 1.08 | .50 |
| **12-01** | **328** | **422** | **420** | **330** | **.82** | **1.22** | **.19** |

- 大 OI strike **連 6 場不變**：Call 420、Put 330。
- Act .19，機構平靜。
- scan L27 有 synth LVP 328 vs V4 PW 400 分歧 18.1% 的警示，**以 V4／DT 為準**。

**Layer 0**（scan L87-99）

- 等待區 $398–484，fair $569，Bear $292，FW_PE 16.6x，NTM EPS $22.76。
- 現價在等待區下緣下方 **−5.0%**。
- **估值基準還停在 11-24**（8 天前），NTM EPS 沒有重抓。
- scan「進場條件 3/5」（L171）和 /bias +2/10（L37）沒有經過前瞻驗證，**不採用**。

**宏觀溫度計**（同日讀數，無前瞻力）

- MO GEX：QQQ −56M、SPY −12M（L11-12），前卡是 −365M／−350M，大幅收窄。
- HY OAS 360bp，3Y p94（L19）。VVIX 89.93（L17）。

### S_1_3｜TREND 即時／事件層

**FP（session 12-01）TSM 列**

腿的方向用買方側 greek 判讀，優先序 g$ > v$ > d$ > prem（[[feedback_fp_spread_label_leg_check]]）。

| 腿 | 標籤量 | d$ | v$ | prem | oi= | dir | 行號 |
|---|---|--:|--:|--:|--:|---|---|
| Jan19'29 350C | bto 9,219 | +263.85M | +1.59M | 163.64M | 12,437 | BUY(greek) | L120/170/188/244 |
| Feb19'27 380C | stc 10,491 | −227.63M | −727,807 | −57.06M | 5,992 ⚠pkg | SELL | L116/168/184/254 |
| Feb19'27 520C | btc 10,500 | +97.97M | +586,529 | 17.71M | 8,493 ⚠pkg | BUY | L117/169/185/255 |
| Feb19'27 420C | bto 12,630 | +219.65M | +881,166 | 49.80M | 25,170 ⚠pkg | BUY | L118/166/186/256 |
| Feb19'27 530C | sto 12,601 | −109.79M | −678,053 | −19.48M | 17,431 ⚠pkg | SELL | L119/167/187/257 |
| Feb19'27 400P | sto 5,002 | — | — | sell 32.67M | — | SELL(prem) | L264 |

**Feb19 包裹**（spread 11223＝380/520，11224＝420/530）

- 型態：賣 380C、買回 520C、買 420C、賣 530C ⇒ **同到期 BuCS 從 380/520 捲到 420/530**。
  - 平舊價差收回約 57.06 − 17.71 = 39.35M
  - 開新價差支出約 49.80 − 19.48 = 30.32M
- 四腳淨 d$ 約 −19.8M、淨 v$ 約 +62k，接近 delta 中性。
- 限制：
  - 標籤 btc／stc 不可信（[[feedback_fp_greek_is_buyside_btosto_unreliable]]）。
  - ⚠pkg 的 oi= 是整包值。
  - greek 口徑分不出「平多 call」和「開空 call」，開平倉軸只能靠 ΔOI 定（[[feedback_open_close_axis_needs_delta_oi]]）⇒ **未檢驗**。

**Jan19'29 350C**

- 單腿，d$/prem 推算 Δ 約 0.76，屬價內 LEAP 的大額買盤。
- SG 敘事 L52/L62 也是這樣寫。
- 但 13F 式的長線主題確認**不是進場價訊號**（[[feedback_13f_is_lagging_not_entry_signal]]）。

**Feb19 400P**

- 每口約 $65.3，是價內 put（內在值約 22）。
- 只有 prem 口徑，證據等級低，**只作描述**：它和 PW 跳到 400 同場出現。

**前瞻力**

- 買／賣軸零前瞻力（[[project_fp_p9_extreme_greek_forward_return]]）。
- TSM 已經連 2 個 session（11-30、12-01）在 call 側出現「往上捲」：前一場是 Jan15 350/410，這一場是 Feb19 380/520 → 420/530。
- 依 C/P 軸，這屬於「call 側過熱」的描述，**不作方向論據，也不連到保護動作**。

**SG 敘事和外部查證**

- FP L52/L56 提到「semiconductor anxieties」和「hedged against chip export restrictions」。
- WebSearch 只找到 11-17 新出口規則那則：TSM −3.68% 收 359.69，和 history_v4 L11 的 11-17 收盤一致。
- **沒有找到 12-01 的新規則報導** ⇒ 只當背景，不入事件表。

**catalyst 表**（`strategy_card_kit catalysts`，取數 12-02 08:15 ET 盤前，原樣貼上）

| 日期（ET） | 標的 | 事件 | 反應場次 | 到期／履約價 | 隱含波幅（0.85×straddle） |
|---|---|---|---|---|---|
| 2026-12-04 | TSM | 11月 NFP | — | — | — |
| 2026-12-09 | AVGO | 財報 AMC | 2026-12-10 | 2026-12-11 K=340 | ±8.2%（straddle 32.82） |
| 2026-12-09 | TSM | FOMC | — | — | — |
| 2026-12-10 | TSM | TSMC 11月營收(約) | — | — | — |
| 2026-12-17 | MU | 財報 AMC | 2026-12-18 | 2026-12-18 K=730 | ±12.0%（straddle 103.35） |
| 2027-01-14 | TSM | 財報 BMO | 2027-01-14 | 2027-01-15 K=380 | ±10.1%（straddle 44.85） |
| 2027-01-27 | ASML | 財報 BMO | 2027-01-27 | 2027-02-19 K=1340 | ±15.6%（straddle 243.80） |
| 2027-02-24 | NVDA | 財報（窗口外） | — | — | — |

**表下說明**

- TSM 財報的 ±10.1% 是 Jan15 straddle，涵蓋到期前的**全部 44 天**，不是單純的財報 IM。ASML 的 ±15.6% 用 Feb19 到期，同樣含約 2.5 個月的 vol。兩者都**高估**事件本身的波幅。
- 前卡財報 IM ±14.1% 是 as-of 11-26 的值；這次的 ±10.1% 是盤前取數，下修方向和 IV 一致。
- 宏觀事件（NFP、FOMC、11 月營收）用 `--extra` 帶入。
- **到期錯位**（沿用前卡）：

### S_1_5｜前卡回檢（[[01-12-2026_TSM_AUTO_strategy]]，三分類）

| # | 前卡宣稱／觸發 | 結果（12-01 真收盤 378.01） | 判定 |
|---|---|---|---|
| 1 | 收盤 < 342.09 ⇒ 報價 T-G | 378.01 | **未觸發** |
| 3 | 收盤 < 300 評估平一半 | 沒有走到 | **未檢驗** |
| 4 | 收盤 > 388.65 不追價 | 最高收盤 378.01 | **未檢驗** |
| 5 | 「DT 下一場 PW 仍是 350」 | PW 400 | **證偽**（沒有延續，PW 不穩定） |
| 6 | HW 400／CW 420 持續 | 400／420 | **成立**（描述層：連 11／7 場） |
| 7 | KGS 360 持續 | 400 | **證偽**（連續紀錄在 5 場後中斷） |
| 8 | 「保護變便宜」（缺同 moneyness 網格） | 15 格全部下修 −2.2 到 −15.1pp | **暫成立**（盤前取數，證據降級，RTH 再覆核） |
| 9 | ladder Jan15'27 350C／410C、Mar19'27 350P 的 ΔOI | 11-30 ladder 已落地，但本輪讀不了 gz | **未檢驗** |
| 10 | 估值基準重抓 NTM EPS | 仍停在 11-24，EPS 22.76 | **未檢驗** |
| 12 | VRP > 0 且 IVR > 50% 才賣 put | −48.23 / .317 | **未觸發**（規則持續適用） |

- **帳本**：TSM 仍然只有 F0001 一列（21-10 卡，已結算）。前卡沒有新增帳本列。

### S_1_6｜預測帳本

**預測帳本：本輪不寫。**

**IV 基準**（`forecast_ledger.py implied`，盤前 chain）

| 事件 | 窗口 | IV | IV 隱含機率 |
|---|---|---|--:|
| 5 場內任一收盤 < 356.62（週 1σ 下緣） | 12-02～12-08 | 58.4%（Dec11 K=357.5） | **34.8%** |
| 20 場內任一收盤 < 333.84（月 1σ 下緣） | 12-02～12-30 | 55.6%（Dec31 K=335） | **39.5%** |

- 這兩個 IV 是盤前 chain 的讀數，明顯高於 DT 1M ATM IV 40.84%。盤前 IV 不可靠 ⇒ 這兩個機率**可能偏高**。

**依據**：我方給不出和 IV 不同、又有依據的機率。

- FP 的買賣軸零前瞻力，C/P 軸只是過熱的描述。
- PW 跳動、跌破 HW 這類 gamma 翻轉 S/R 已證偽（[[project_gamma_sign_flip_sr_falsified]]）。
- scan 的 /bias、進場條件都沒有經過前瞻驗證。
- ⇒ 我方約等於 IV（[[feedback_hitrate_needs_conditional_baseline]]），依 runbook 不進帳本。


- 月窗口觸及 333.84 的 IV 機率約 39.5%（盤前，可能偏高）。

**下一輪待辦**

- 在 RTH 重跑 `moneyness`，覆核盤前網格。
- 在 RTH 重跑 `implied`，取正常時段的 IV 基準。
- 讀 12-01 收盤後的 ladder（12-02 post_close 抓取），比對 Feb19'27 380C／420C／520C／530C、Jan19'29 350C、Feb19'27 400P 的 ΔOI，判定開倉還是平倉。
- DT 下一場確認 PW 400 是否持續。
- 估值基準重抓 NTM EPS（目前停在 11-24）。

Sources:
- [TSMC Stock (TSM) Falls 3.7% on New US Chip Export Rule (Nov 17)](https://www.heygotrade.com/en/news/tsmc-tsm-stock-news-november-18-2026/)
- [TSMC, Samsung Reportedly Suspend Some Chip Deliveries To Chinese Customers Amid New US Export Rules](https://stocktwits.com/news-articles/markets/equity/tsmc-samsung-reportedly-suspend-some-chip-deliveries-to-chinese-customers-amid-new-us-export-rules/cNbi7d3R9i6)
