> 🔒 分享版：已移除個人持倉／部位／保護與帳戶資訊（shareana rule3）。

<!-- short_topic: 1221-gexcal-ok-half7250-loose-zones-na-diag-na -->

# SpotGamma（發布 2026-12-21，錄製日不明、推定 12-14～12-21；錨 **12-21 真收盤**）—「The New GEX Calendar: Gamma on 3,500+ Stocks, 30 Days Out」

> **TL;DR**
> **不採**：「約一半 gamma 集中在 7,250」（照字面是履約價占比，實算 9%～14%；一半是整個 12-31 到期日）；「市場上沒有別人提供 30 天版本」（行銷宣稱，未核）；Strike Zones（新指標，官方文件 0 命中，沒有定義也沒有回測）；兩個個股例子（未說標的）；「買 Jan 14 的 330、賣 Jan 16 的 360」對角價差（日期對不上實際到期日，且屬交易示範）；整支片是訂閱導流。

> **判定**：
> (1) **產品定義（S_1）✅**：顏色語意、3,500+ 覆蓋、「到期後水位會變」都與官方既有文件一致；GEX Calendar 與 Strike Zones 本身在我方官方文件快照（2026-10-22 同步）查無條目。
> (2) **我方等價物（S_2）⚠️**：OI 骨架與聚合欄已有，方向與熱圖沒有 ⇒ 部分增量、本機無法取得。
> (4) **交易示範與行銷（S_4）⚪**：不採。

- 博主: **SpotGamma**（@spotgamma；講者未具名，多段剪接）。前卡 [[digest_SpotGamma_1216-nvda180-ok-high233-no-pop68-zeroev-hiro-loose]]。
- 來源: https://www.youtube.com/watch?v=1uhSpwQczlo（4.5 分鐘，yt-caption en-orig）。
- 原文: `log_gen_by_roma/video_digest/22-12-2026/SpotGamma_The New GEX Calendar_ Gamma on 3,500+ Stocks, 30 Days Out.transcript.md`。轉錄誤對照：「Gex」＝GEX；「72 half／72 halves」＝SPX 7,250；「Jan 14th／Jan 16th」不是實際到期日（2027-01-14 週四、01-16 週六；月選到期是 01-15 週五），疑為口誤或示意。
- 性質: SG 官方**產品介紹兼訂閱導流**，有銷售立場。依 [[feedback_data_source_priority]]，概念定義以 SG 官方文件為準，產品功效宣稱只作參考、不作論據。
- 實測（scratch `/tmp/claude-1000/s/000268837362/scratchpad/vd2a/a14/`，未落 py_dir）：
  - `spx.py`／`sens.py`：yfinance `^SPX` 期權鏈（抓取 2026-12-22 02:32 UTC，8,367 列，有量卻 OI=0 占 3.8%），Black-Scholes 毛 gamma（OI × gamma × S² × 1%，不分多空），IV 用鏈上值與固定 14% 兩種，現價用 7,197～7,349 掃描。
  - `tsm.py`：我方 `strike_ladder/TSM/TSM_ladder_2026-12-18.csv.gz`（OI as-of 12-18，18 個到期日、2,070 列）。
  - SG 一手（本機轉存）：`log_gen_by_roma/founders_digest/20-12-2026_sg_weekly.md`、`21-12-2026_founders_AM.md`、`17-12-2026_founders_AM.md`、`dec_2026/11-12-2026_founders_AM.md`；`log_gen_by_roma/sg_blog_digest/17-12-2026_sg_blog_23699.md`；`spotgamma_report/auto/synth_oi/{SPX,TSM}/*_2026-12-22.csv`（Quote Date 12-18）。
  - SG 官方文件：`spotgamma_report/knowledge/support/`（見各列「檔:行號」）。`edu/`、`recent/`、`support/`、`knowledge_base/` 以 `gex calendar`／`gamma calendar`／`gex_calendar`／`strike zone` 等寫法 grep，皆 0 命中。
  - 二手：無。
- ⏰ 價格錨（**12-21 真收盤**）：SPX 7,349.16（12-18 7,301.33、12-17 7,196.60）；TSM 358.04。

---

## 縮寫對照

| 縮寫 | 全稱 | 說明 |
|---|---|---|
| OPEX | Options Expiration | 期權到期日 |
| TRACE | SpotGamma TRACE | SG 的 SPX 日內 gamma 熱圖 |
| EH | Equity Hub | SG 個股儀表板，涵蓋 3,500+ 檔 |
| JPM collar | JPMorgan Hedged Equity Fund 季度領口 | 買 put、賣更低 put、賣 call；本季買進 put 在 7,245 |
| FN | Founder's Note | SG 每日筆記 |
| IV | Implied Volatility | 隱含波動率 |

判定圖例：✅ ok（對得上）／⚠️ loose（方向對、細節或口徑偏）／❌ no（錯）／⚪ 未核或觀點。

---

## S_1 他說 vs 我方實測：產品定義對官方既有文件

| # | 他說 | 我方實測 | 判定 |
|---|---|---|---|
| D1 | GEX Calendar：造市商 gamma 按履約價與到期日排列，往後 30 天 | 官方文件快照查無「GEX Calendar」條目（快照同步於 2026-10-22，早於產品上線）。SG 自己在 12-20 週報稱「our new GEX Calendar」並用它畫 12-31 的 7,250（`20-12-2026_sg_weekly.md:59-63`）⇒ 產品存在，定義只有本片與週報 | ✅（存在）／⚪（細節） |
| D2 | 涵蓋 3,500+ 檔股票、ETF、指數 | 與 Equity Hub 的覆蓋數相同：`support/equity-hub/about-equity-hub.md:46`、`:86`；`support/equity-hub/equity-hub-synthetic-oi-open-interest-model.md:16` | ✅ |
| D3 | 藍＝造市商做多期權，市場較平靜 | TRACE 文件：藍＝正 gamma，造市商逆勢避險，形成局部支撐或阻力（`support/trace-heatmap/about-spotgamma-trace.md:248`） | ✅ |
| D4 | 紅＝造市商做空期權 | 同檔：紅＝負 gamma，會放大價格波動（`about-spotgamma-trace.md:250`） | ✅ |
| D6 | 這是「按到期日看」的新視角 | 既有 Expiration Concentration 圖也按到期日，但量的是 **delta 名目**、只有 SPX／SPY／NDX／QQQ／RUT／IWM、不分履約價（`support/indicies/expiration-concentration.md:16`、`:22`）⇒ 個股的「到期日 × 履約價 × gamma」確實是新的 | ✅ |
| D8 | 工具同時給 gamma 與 vega 兩種視角，可看波動率急升或急跌如何改變避險 | 無法取得介面，未核 | ⚪ |
| D9 | Strike Zones：SG 新指標，標出「預期股價變動小」的區域，Zone 1 比 Zone 3 強 | `strike zone`／`strikezone`／`zone 1` 等寫法在四層文件皆 0 命中；片中只說是專有分析，沒有公式、沒有命中率 | ⚪（無定義） |
| D10 | 沒有別家提供 30 天版本 | 行銷宣稱，未核 | ⚪ |

---

## S_2 他說 vs 我方實測：我方有沒有等價物

| # | 新工具的能力 | 我方現況 | 結論 |
|---|---|---|---|
| E2 | 造市商 gamma 的正負（藍或紅） | 個股無可靠來源（`spotgamma_report/README.md:119`）；指數只有 `keyLevels` 的總剖面，不分到期日 | **增量，本機無法取得** |
| E3 | 哪個到期日最重 | `synth_oi` 與 `data_table` 已有 `Top Gamma Exp`／`Top Delta Exp`／`Next Exp Gamma`；`romasys/src/opportunities/sg_levels/helpers.py:21-34` 已按 ≤30／31～90／>90 天分級 | 重複（聚合層） |
| E5 | Strike Zones | 無對應物，也無定義 | 增量，無法取得且無法評估 |


---

## S_3 他說 vs 我方實測：片中例子

| # | 他說 | 我方實測 | 判定 |
|---|---|---|---|
| X3 | 現在到 12-31 之間，約一半 gamma 集中在 7,250 | 毛 gamma 口徑：12-31 到期的 7,250 占 12-31 前全部到期日的 **9.3%～10.7%**（固定 IV 14%，現價 7,197～7,349）；估算加上 JPM 22,000 口後 **12.8%～14.5%**。**12-31 整個到期日**占 **50.8%～52.9%** ⇒ 「一半」是到期日占比。SG 的淨額口徑不同，12-21 AM 筆記稱 7,250 是負 gamma 最低點，約 −$62.2 億，含 JPM 近 −$100 億（`21-12-2026_founders_AM.md:33`） | ⚠️ |
| X4 | 12-31 之後 gamma 格局差很多，平靜得多、更偏藍 | 12-31 到期的毛 gamma 約 $326 億～$357 億，是當日前最大的一筆；之後第一個大到期日是 2027-01-15（約 $455 億～$461 億）。「更偏藍」是方向判斷，我方無法核 | ⚠️（到期規模 ✅，方向 ⚪） |
| X6 | 某標的在 Jan 15 有大量造市商做多的 call，集中在 350、360、365 | 沒有說標的。TSM 相容：現價 358.04，`Top Gamma Exp` 為 2027-01-15，該到期日毛 gamma 最大的履約價是 360 與 350，1 月 15 日 call OI 共 384,635 口。但 call OI 最大的是 420（40,021 口），且「造市商做多」我方無法核 | ⚪（TSM 為相容候選，非確認） |

---

## S_4 他說 vs 我方實測：交易示範與行銷

| # | 他說 | 我方實測 | 判定 |
|---|---|---|---|
| T1 | Strike Zones 可用來規劃進場價與出場目標，漲勢常在區內停住 | 沒有定義與統計，屬產品話術 | ⚪（不採） |
| T2 | 若是造市商，會想做空 12-31 之後的期權、做多 12-31 及之前的 | 觀點。方向與 X4 的到期規模一致，沒有回測 | ⚪（觀點） |
| T3 | 可考慮買 Jan 14 的 330 call、賣 Jan 16 的 360 call 的對角價差 | 兩個日期都不是標的常見到期日（見 meta），未說標的。交易示範，不採 | ⚪（不採） |
| T4 | 能看出支撐阻力「現在在哪、之後會怎麼變」，幫助交易 | 功效宣稱，沒有對照組。我方先前實測：SG 水位的支撐阻力宣稱不可當必然（[[project_gamma_sign_flip_sr_falsified]]） | ⚪（觀點） |

本週計畫是否採用 7,250 相關判讀，見 `[[Weekly_trading_plan]]`。

---

