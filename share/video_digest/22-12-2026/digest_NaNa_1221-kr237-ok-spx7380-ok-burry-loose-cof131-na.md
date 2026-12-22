> 🔒 分享版：已移除個人持倉／部位／保護與帳戶資訊（shareana rule3）。

<!-- short_topic: 1221-kr237-ok-spx7380-ok-burry-loose-cof131-na -->

# NaNa说美股（發布 2026-12-21；錄製推定美股 12-21 收盤後＝台北 12-22 清晨；錨 **12-21 美股真收盤**）—「埋头苦干！NaNa说美股(2026.12.21)」

> **TL;DR**
> **不採**：「Burry 即將做空 Anthropic」（原話是 "it would be a short, and it is getting close"，是訂閱聊天室發言，沒有已建倉的證據）；「Seaport 今天下調 HAS」（下調日是 12-18，12-21 的 −6.50% 是第二天續跌，另有 Wall Street Zen 降評）；「TSM 較 10 月峰值回落約 30%」（12-21 為 −26.3%，12-15 低點才是 −34.7%）；「COF 第三季車貸發放 $131 億、+22%，11 月底餘額 $942 億」（未查到來源）；「既有核電購電 1,872 MW、2027-01-01 生效」（新聞稿只寫近 1,900 MW，生效日未核到）；「英偉達發黃仁勳談開源的影片」（查到的是 @NVIDIAAI 一則文字貼文，逐字稿該句已壞）；「VIX 難破 20」「本週回落也只是小回踩」「聖誕週看漲、先落袋部分」（觀點／倉位建議）；NVDA 均線支撐價位（技術面觀點）。

> **判定**：
> (1) **盤面與行事曆（S_1）✅**：三大指數、連四漲、KOSPI、休市安排全對。
> (2) **晶片出口管制與半導體（S_2）✅／⚠️**：參院通過、H200 與 Blackwell 分級、設備股弱都對；「數量限制」與 B200／B300 字樣未核到。
> (3) **ANT／NVDA／Burry（S_3）✅ 為主、Burry ⚠️**：價格數字全對；Burry 用詞說重了。
> (4) **PCE、水位與 VIX（S_4）✅（數字）／⚪（預測）**：共識、前值、200 日線、SG 水位都對得上；VIX 路徑是觀點。
> (5) **INTC／TSM（S_5）✅／⚠️**：INTC 數字精確；TSM 回落幅度說大了；Nova Lake 是未證實爆料。
> (6) **核電、太空、小票、新雲（S_6）✅ 為主**：XE、ASTS、RR、Nscale 都查得到；1,872 MW 與生效日未核。
> (7) **HAS／CARS／COF（S_7）✅／⚠️／⚪**：併購條款一手核實；HAS 降評日期錯一天；COF 車貸三個數字未查到。

- 博主: **NaNa说美股**（@NaNaShuoMeiGu）；每日盤後綜述。前卡 [[digest_NaNa_1218-boj72-ok-collar7245-ok-sox25-ok-qqq50-loose]]。
- 來源: https://www.youtube.com/watch?v=uj8wucShDPI（20.1 分鐘，yt-caption zh-Hant）。
- 錄製時點：開頭「今天是 12 月 21 日週一」，並報出三大指數收盤漲幅（+0.66%／+0.52%／+0.45%，與 12-21 真收盤相符）、ASTS 收盤 +16.75% ⇒ **美股 12-21 16:00 ET 收盤後錄製（台北 12-22 清晨）**；發布日標 12-21 為美國日期。
- 原文: `log_gen_by_roma/video_digest/22-12-2026/NANA_埋头苦干！NaNa说美股(2026.12.21).transcript.md`。本支是 YouTube 字幕（國語），不是 Whisper 粵語轉錄，錯字少但有數處斷句壞損。轉錄誤對照：「A nthropic」＝Anthropic；「K LAC」＝KLAC；「N eocloud」＝Neocloud；「英偉達法令發布了一段黃仁勳勳譎…勳誨先前指導開源的」整句重疊壞損，推定＝「英偉達官方帳號發文，引黃仁勳先前談開源的話」；「Nova Lake 處理器的部分運算／晶粒／化 訂單／元」殘缺，推定＝「部分運算晶粒（compute tile）訂單交給台積電」；「VIX 很難脈衝」推定＝很難飆升；「疊克」＝疊加；「不過 RR…」同句重複三次是字幕錯疊；「年內個交易日收盤低於 1 美元」缺數字，依 8-K 應為連續 30 個交易日；「監管 後續」前後缺字（ASTS 段尾與下一檔個股代號遺失，下一檔依內容為 RR）；「Cars／com Inc」＝Cars.com Inc；結尾「資金／在／不同題材／之間」之後截斷。
- 性質: 盤後新聞彙整＋技術面水位＋倉位觀點。依 [[feedback_data_source_priority]] 只作參考，不作論據；水位以 SG 為準。
- 實測（scratch `/tmp/claude-1000/s/000268837362/scratchpad/vd2a/a07/`，未落 py_dir）：
  - `px.py`、`intc.py`：yfinance 日線（auto_adjust=False）2025-12-01 起（INTC 另抓 1999 起），29 檔，回傳列數逐檔檢查（美股 266 列、ANT 22 列、XE 167 列）。
  - 一手：TWSE 外資持股 [MI_QFIIS](https://www.twse.com.tw/rwd/zh/fund/MI_QFIIS?date=20261218&selectType=24&response=json)（12-18、12-21、01-02 三日）；FRED [PCEPI](https://fred.stlouisfed.org/graph/fredgraph.csv?id=PCEPI)、[PCEPILFE](https://fred.stlouisfed.org/graph/fredgraph.csv?id=PCEPILFE)；SEC 8-K：[Capital One 收購新聞稿](https://www.sec.gov/Archives/edgar/data/927628/000119312526504393/d193636dex991.htm)、[Vistra 新聞稿](https://www.sec.gov/Archives/edgar/data/1692819/000114036126048913/ef20088225_ex99-1.htm)、[Richtech 8-K](https://www.sec.gov/Archives/edgar/data/1963685/000121390026130133/ea0315789-8k_richtech.htm)；[Al Jazeera 12-21 參院通過](https://www.aljazeera.com/news/2026/12/21/us-senate-passes-chip-export-controls-amid-nvidia-scandal)（WebFetch 全文）。
  - SG（高於博主）：`log_gen_by_roma/founders_digest/21-12-2026_founders_AM.md`、`21-12-2026_founders_PM.md`（as-of 12-21 07:00／17:21 ET）、`20-12-2026_sg_weekly.md`。
  - WebSearch 二手：韓國出口（[thehansindia](https://www.thehansindia.com/business/s-korean-exports-up-835-pc-in-first-20-days-of-dec-on-strong-chip-demand-1154055)、[piqmarkets](https://piqmarkets.com/story/kospi-closes-2-72-higher-as-chip-exports-jump-237-3)）；出口管制（[oodaloop](https://oodaloop.com/analysis/disruptive-technology/senate-passes-china-chip-controls-nvidia-halts-sales-deepseek-bridges-silicon/)、[Yahoo](https://finance.yahoo.com/markets/article/congress-moves-to-tighten-china-chip-export-controls-amid-mounting-scrutiny-of-nvidia-122704445.html)、[time.news](https://time.news/congress-passes-chip-export-controls-331-0-vote/)）；Burry（[unusualwhales](https://unusualwhales.com/news/michael-burry-anthropic-short-ai-bubble-stock-2026-12-21)、[stocktwits](https://stocktwits.com/news-articles/markets/equity/big-short-michael-burry-closer-to-shorting-anthropic-2027-reveal-ai-bubble-already-popped/cNdQRFqRa3X)、[gurufocus](https://www.gurufocus.com/news/9266026/burry-eyes-an-anthropic-short-as-anthropic-stock-sinks-9-in-nasdaq100-debut)、[Forbes](https://www.forbes.com/sites/maryroeloffs/2026/12/21/anthropic-slides-over-7-after-joining-nasdaq-100/)）；Claude 預訓練限制（[CNBC 12-20](https://www.cnbc.com/2026/12/20/anthropic-ai-claude.html)、[thenextweb](https://thenextweb.com/news/anthropic-claude-pretraining-research-block-next-opus)、[aiweekly](https://aiweekly.co/alerts/nvidia-ai-and-musk-challenge-anthropics-pretraining-block)）；PCE 預期（[investinglive](https://investinglive.com/news/us-pce-preview-core-inflation-near-a-peak-or-still-climbing-as-fed-hike-path-is-tested/)、[zerohedge](https://www.zerohedge.com/markets/key-events-holiday-shortened-week-core-pce-gdp-and-durable-goods)、[biggo](https://finance.biggo.com/news/0f494b17-ed61-462a-af50-3e7763d18c39)）；Nova Lake（[TrendForce 12-16](https://www.trendforce.com/news/2026/12/16/news-intels-nova-lake-reportedly-relies-more-on-tsmcs-n2p-than-expected-raising-questions-over-18a-p/)、[TechPowerUp](https://www.techpowerup.com/355816/leak-intel-nova-lakes-compute-tiles-are-mostly-tsmc-n2p-not-18a-p)）；台積電外資（[自由財經 12-04](https://ec.ltn.com.tw/article/breakingnews/5662538)）；Beaver Valley（[powermag](https://www.powermag.com/x-energy-smrs-touted-for-amazon-vistra-nuclear-project-in-pennsylvania/)、[fourweekmba](https://fourweekmba.com/ai-amazons-960mw-reactor-plan-would-add-half-of-beaver-valley/)）；ASTS（[Yahoo](https://finance.yahoo.com/markets/stocks/articles/ast-spacemobile-stock-jumps-26-173103566.html)、[invezz](https://invezz.com/en-ae/news/2026/12/21/ast-spacemobile-stock-surges-24percent-after-atandampt-verizon-and-t-mobile-deal/)）；Nscale（[stockanalysis 轉 FT](https://stockanalysis.com/news/nscale-monarch-steel-frame-collapse/)、[TechCrunch 12-10](https://techcrunch.com/2026/12/10/nscales-anthropic-data-center-on-hold-as-nvidias-austerity-bites/)）；HAS（[marketbeat 12-18](https://www.marketbeat.com/instant-alerts/analyst-hasbro-nasdaq-has-stock-gets-downgrade-from-seaport-research-partners-2026-12-18/)、[marketbeat 12-21](https://www.marketbeat.com/instant-alerts/price-hasbro-nasdaq-has-stock-falls-61-after-analyst-downgrade-2026-12-21/)）。

---

## 縮寫對照

| 縮寫 | 全稱 | 說明 |
|---|---|---|
| SG／FN | SpotGamma／Founder's Note | SG 每日 AM／PM 筆記 |
| MA5／MA20／MA200／MA250 | 5／20／200／250-day Moving Average | 5 日線／月線／200 日線／年線（250 日） |
| PCE | Personal Consumption Expenditures price index | 個人消費支出物價指數 |
| IV | Implied Volatility | 隱含波動率 |
| 0DTE | Zero Days To Expiration | 當日到期期權 |
| NDX | Nasdaq-100 Index | 納斯達克 100 指數 |
| ANT | Anthropic | 股票代號 |
| SMR | Small Modular Reactor | 小型模組化反應器 |
| PJM | PJM Interconnection | 美國東部區域電網營運商 |
| PPA | Power Purchase Agreement | 購電協議 |
| D2D | Direct-to-Device | 衛星直連手機 |
| MATCH Act | Multilateral Alignment of Technology Controls on Hardware Act | 要求與盟友對齊晶片設備出口管制的法案 |
| TWSE | Taiwan Stock Exchange | 台灣證券交易所 |
| 8-K | Form 8-K | 美國上市公司重大事件申報 |
| YTD | Year-To-Date | 年初至今 |

判定圖例：✅ ok（對得上）／⚠️ loose（方向對、細節或口徑偏）／❌ no（錯）／⚪ 未核或觀點。

---

## S_1 他說 vs 我方實測：盤面與行事曆

| # | 他說 | 我方實測 | 判定 |
|---|---|---|---|
| M1 | 12-24 週四只交易半天、13:00 收盤，12-25 週五休市，本週三個半交易日 | SG FN Banner：12/24 half session、12/25 closed；SG Weekly：12-24 於 13:00 ET 收盤 | ✅ |
| M2 | SPX +0.66%、納指 +0.52%、道指 +0.45% | 7,349.16（+0.66%）、IXIC 25,017.28（+0.52%）、DJI 49,799.83（+0.45%） | ✅ |
| M3 | 不是科技股同步走強，是部分大型科技股帶動 | NDX +0.26%、QQQ +0.01%、SOX −0.67%；GOOGL +2.72%、AVGO +2.24%、AMZN +1.98% | ✅ |
| M4 | SPX 連續 4 個交易日反彈 | 12-16 到 12-21 四連漲，6,893.46 到 7,349.16 為 +6.61%；SG PM：2025-04 以來最大四日漲幅 | ✅ |
| M5 | 亞太股市整體積極，尤其 KOSPI | 12-21：KOSPI 5,290.34（+2.72%）、TAIEX +2.82%、日經 +1.58%、恆生 +0.95% | ✅ |
| M6 | 韓國 12 月前 20 天出口年增 83.5%、$789 億 | 二手（韓國關稅廳 12-21 資料）：$789 億、+83.5%，為任一月份前 20 日新高（前高 11 月 $774 億） | ✅ |
| M7 | 半導體出口年增 237.3%、$393 億，占近一半 | 二手：$392.7 億、+237.3%，占 49.8% | ✅ |
| M8 | 資金在年末更願意看反彈而不是替政策風險重新定價 | 歸因是觀點；SG AM 的說法是風險未消但聖誕、新年前不太會發作，波動率先被賣、1 月再回補 | ⚪（觀點，與 SG 同向） |

---

## S_2 他說 vs 我方實測：晶片出口管制與半導體

| # | 他說 | 我方實測 | 判定 |
|---|---|---|---|
| X1 | 美國參議院通過新一輪晶片出口管制 | Al Jazeera 12-21：參院週日（12-20）凌晨無異議通過 Chip Security Act、AI Overwatch Act、MATCH Act 三案；原想併入國防授權法未成，改單獨通過 | ✅ |
| X2 | 仍需後續立法程序 | Al Jazeera：眾院預計 12-21 表決；一則二手稱眾院已以 331-0 通過（單一來源，未交叉核實）；總統簽署未查 | ✅ |
| X3 | H200 在獲批准、有數量限制並履行國會通知程序下仍可對中國銷售 | 二手：草案分「restricted」（含 Blackwell）與「covered」（含 H200）兩級；H200 核發許可前要 15 天國會審查。「數量限制」未核到 | ✅（分級、通知）／⚪（數量） |
| X4 | B200、B300 等更先進產品限制更嚴 | 二手只寫「Blackwell 列入 restricted、禁售中國」，沒有逐型號字樣 | ⚠️（方向對、型號未核） |
| X5 | 市場解讀為沒有出現最壞情況 | NVDA +0.16%，但 SOX −0.67%、SMH −0.99%；歸因是觀點 | ⚪（觀點） |
| X6 | 費半今天相對疲軟 | SOX 10,125.62（−0.67%），盤中低 9,919.51（−2.70%） | ✅ |
| X7 | 設備股 KLAC、AMAT、ASML 日內不同程度下跌，弱於設計公司 | KLAC −3.78%、AMAT −3.20%、LRCX −3.07%、ASML −1.80%；NVDA +0.16%、AVGO +2.24% | ✅ |
| X8 | MATCH 法案推動美國與荷蘭、日本等盟友協調出口政策，涉及設備銷售、服務與維護 | 參院新聞稿與 Tom's Hardware（4 月提案）：針對先進晶片設備的銷售與服務，要求盟友管制與美國對齊；Al Jazeera 文內沒有點名國家 | ✅ |
| X9 | 可能影響 2027～2028 年設備商客戶結構與訂單能見度 | 推論，沒有數據 | ⚪（觀點） |

---

## S_3 他說 vs 我方實測：ANT、NVDA 與 Burry

| # | 他說 | 我方實測 | 判定 |
|---|---|---|---|
| A1 | NVDA 高開低走，勉強收漲 0.16% | 開 145.02（+2.69%）、高 145.93、低 140.19、收 141.44（+0.16%） | ✅ |
| A2 | 站穩月均線可擴大反彈；跌破先看 5 日線 132 美元 | MA20 為 140.19（收盤只高出 1.25）、MA5 為 132.59；支撐判斷是技術面觀點 | ✅（數字）／⚪（預測） |
| A3 | Anthropic 成為 NDX 成分股後首個交易日回落 | SG FN 12-21 PM：ANT 12-21 正式納入 Nasdaq-100、回落 4%；二手：取代 CoreWeave | ✅ |
| A4 | 盤中一度跌 11%，收盤抹去大部分跌幅 | 低 136.66（−11.87%）、收 148.50（−4.24%）。SG PM：股價在 Key Gamma Strike 150 與 Key Delta Strike 140 之間來回，gamma 翻轉位 146 | ✅ |
| A5 | 上週累漲 27.5% | 12-11 收 121.64 到 12-18 收 155.07 為 +27.48% | ✅ |
| A6 | 養老金與散戶被迫高位接盤；買 QQQ 就等於間接買它 | 指數納入的被動買盤屬實（二手估約 $187 億）；「高位接盤」是評價 | ⚪（觀點） |
| A7 | NVDA 與 ANT 日內走勢幾乎相反，資金在兩者之間橫跳 | 日線只看得到 NVDA 高開低走、ANT 低開後收斂；分鐘級相關沒有驗 | ⚪（未核） |
| A8 | Burry 表示即將做空 Anthropic | 二手多家：在 Substack 訂閱聊天室被問到時答 "it would be a short, and it is getting close"；沒有已建倉的申報 | ⚠️（說重了） |
| A9 | 他認為 AI 泡沫已開始破裂，但影響要到 2027 年才顯現 | stocktwits 標題：2027 年將顯示泡沫早已破裂 | ✅（二手） |
| A10 | 稱甲骨文 AI 基建押注「愚蠢到災難性的程度」 | 二手："could be catastrophically stupid"；另答「若 OpenAI 倒下，Oracle 可能倒」。原話帶 could | ✅（二手） |
| A11 | 警告美元明年可能大幅貶值 | 二手摘要有此說，沒有直接引語 | ⚠️（二手摘要） |
| A12 | 下一代旗艦 Claude Opus 將不再協助外部人員做 AI 模型預訓練與運行優化，理由是 AI 安全，自家員工可用 | CNBC 12-20、thenextweb：共同創辦人 Sam McCandlish 發文，下一代 Opus 將封鎖 LLM 預訓練資料、tokenizer、架構、最佳化器與擴展相關工作；內部研究豁免 | ✅ |
| A13 | 社群出現 DeClaude 抵制話題 | 二手：#DeClaude；GitHub 出現「MIT + NO CLAUDE」授權，約 9,900 星 | ✅（二手） |
| A14 | 英偉達發了一段黃仁勳先前談開源的內容，未點名；馬斯克表示贊同 | 二手：@NVIDIAAI 貼文 "Trying to restrict research confuses us"；Musk 回 "Good point"。黃仁勳本人的片段未查到；Nvidia 同時是 Anthropic 的投資人 | ✅（Nvidia、Musk）／⚪（黃仁勳片段） |

---

## S_4 他說 vs 我方實測：PCE、SPX 水位與 VIX

| # | 他說 | 我方實測 | 判定 |
|---|---|---|---|
| P1 | 週三盤前公布 11 月 PCE | SG Weekly：12-23 08:30 ET | ✅ |
| P2 | 共識：PCE 月增 0、前值 0.3%；核心月增 0.20%、前值 0.30% | 二手：共識持平（未四捨五入約 +0.03～0.04%，汽油約跌 9%）、核心約 +0.2%（德銀 +0.23%）。FRED 自算 10 月：PCEPI +0.32%、核心 +0.29% | ✅ |
| P3 | 這是 1 月議息前能看到的最後一份 PCE | 1 月會議為 01-27（二手）；12 月 PCE 的發布日未查 | ⚪（未查到） |
| P4 | 市場把明年 1 月再次加息當作基準情形 | 二手：CME FedWatch 約 83%、Kalshi 79.0%、Polymarket 79.5% | ✅ |
| P5 | SPX 已來到年線 7,380 附近 | MA200 為 7,382.46 ⇒ 她的「年線」是 200 日線；250 日線在 7,286.46。12-21 高 7,366.67，差 15.8 點未觸及 | ✅（數字）／⚠️（名稱） |
| P6 | 站穩後才有機會往 7,400～7,450 | SG FN 12-21 PM（as-of 17:21 ET）：壓力 7,400、7,420、7,460、7,500；7,400 以上有正 gamma，壓力在此堆積 | ✅（與 SG 同區） |
| P9 | VIX 繼續被向下擠壓 | VIX 17.00（−2.24%）；12-15 為 25.40。SG AM：VIX 比 10 日實現波動 27.2% 低約 10 點，差距為 2025-04 以來最大 | ✅ |
| P10 | PCE 前明天 VIX 可能回升 | SG PM：未來 2.5 個交易日的 SPX IV 已升 1.5～3.5 點；12-23 當日 ATM IV 13.26%，隱含單日約 ±83bp | ✅（方向已見於 SG） |
| P11 | 年末 VIX 難突破 20；PCE 未超預期則 IV 立刻坍塌 | 預測。SG 只說波動率聖誕、新年前續被賣，1 月可能回補 | ⚪（觀點） |
| P12 | 本週即便回落，大概率也只是小回踩或盤整 | 預測；SG 另提醒 <7,200 活板門與假期流動性薄 | ⚪（觀點） |

---

## S_5 他說 vs 我方實測：INTC 與 TSM

| # | 他說 | 我方實測 | 判定 |
|---|---|---|---|
| I1 | INTC 自 10-30 公布財報後大跌，近期橫盤 | yfinance：財報 10-29 盤後；10-30 收 65.76（−28.58%）。11-05 以來收盤在 51.28（11-20）～63.06（12-03）之間 | ⚠️（財報是 10-29 盤後，10-30 是反應日） |
| I2 | 今年 6 月高點 142 美元 | 盤中高 142.35（06-30）、收盤高 140.94（06-22） | ✅ |
| I3 | 為 2000 年以來第三大拋售浪潮 | 自算峰到谷：2000-08 到 2002 年約 −80%（2009-02 更低，−83.9%）；2020-01 到 2025-04 為 −73.5%；本次 06-22 到 11-20 為 −63.6%；2007-12 到 2009-02 為 −56.8% ⇒ 排第三（分段定義由我方自訂） | ✅（自算） |
| I4 | 年內累計漲幅仍有 60.4% | 12-21 收 59.20，YTD +60.4% | ✅ |
| I6 | TSM 較 10 月峰值回落約 30%，年內仍有漲幅 | 10-05 收盤高 485.80 到 12-21 的 358.04 為 −26.3%（12-15 低 317.41 為 −34.7%）；YTD +17.8%。台股 2330 距高 −16.1%（12-22 盤中）、YTD +40.0% | ⚠️（幅度說大） |
| I7 | 外資持股比例從年初約 72.8% 降到 12-18 的 67.39% | TWSE 一手：01-02 為 72.74%、12-18 為 67.39%、12-21 為 67.42% | ✅ |
| I8 | 處於近 21 年新低 | 二手（自由財經 12-04 轉彭博）：約 68% 時已是 2005 年以來最低 | ✅（二手） |
| I9 | 外資降低是區域配置調整與匯率，不是不看好基本面；本地資金承接 | 歸因，無法查證 | ⚪（觀點） |

---

## S_6 他說 vs 我方實測：核電、太空、小票與新雲

| # | 他說 | 我方實測 | 判定 |
|---|---|---|---|
| N1 | XE 盤初一度漲超 17%，之後收窄 | 高 11.32（+19.03%）、收 10.39（+9.25%） | ✅ |
| N2 | 與亞馬遜、Vistra 達成協議，在 Beaver Valley 推進潛在 960 MW 的 SMR，採 Xe-100 | Vistra 12-21 新聞稿：12 機組 Xe-100、目標 960 MW，處於可行性判定階段，尚未到最終投資決定 | ✅ |
| N3 | 亞馬遜提供開發資金，不由當地用電戶承擔成本 | 新聞稿：Amazon 以資金協議支持開發；可行後才簽新機組的長期購電 | ✅（資金）／⚪（用戶成本條款未核） |
| N4 | 既有核電廠簽 20 年 PPA，涉及 1,872 MW，2027-01-01 生效 | 新聞稿：20 年、既有容量「近 1,900 MW」；1,872 MW 只見於二手；生效日未核到 | ✅（20 年）／⚪（1,872、生效日） |
| N5 | 最近電力股漲得不錯 | VST 148.90（+6.46%，12-11 以來 +18.7%）、CEG +2.58% | ✅ |
| N6 | 長端利率在 5% 附近，再漲 VST 會承壓 | ^TNX 5.01%；後半是推論 | ✅（水準）／⚪（推論） |
| N7 | ASTS 大漲 16.75%，因 AT&T、T-Mobile 的 D2D 合作 | 收 32.83（+16.75%），高 35.46（+26.10%）。二手：AT&T、Verizon、T-Mobile 合資公司選它為首個 D2D 衛星夥伴，屬原則性協議、非獨家；她漏了 Verizon | ✅ |
| N8 | 太空概念集體走強 | 只驗到 RKLB +1.99%；樣本不足 | ⚪（未核） |
| N9 | RR 日內一度飆 20% 後回落 | 高 0.84（+20.63%）、收 0.71（+2.16%） | ✅ |
| N10 | RR 收盤低於 1 美元觸發合規警報，180 天整改期到 2027-06-14，需連續至少 10 個交易日收在 1 美元以上 | Richtech 8-K 一手：連續 30 個交易日低於 $1；180 天到 2027-06-14；需連續 10 個營業日達 $1 | ✅ |
| N11 | 投機資金利用空頭回補預期拉抬 | 歸因，沒有驗做空比例 | ⚪（觀點） |
| N12 | Neocloud 板塊走低 | NBIS −6.40%、CRWV −1.17% | ✅ |
| N13 | Nscale 的西維吉尼亞 Monarch 項目部分鋼結構在強風中坍塌 | 二手轉 FT：12 月初鋼構在強風中倒塌，壓到一台吊車與至少兩台堆高機，當時無人；Nscale 先前未披露 | ✅（二手） |
| N14 | Nscale 12-09 宣布縮減施工，因融資未落實 | TechCrunch 12-10：因融資未到位暫停，預期 2027 Q1 完成融資 | ✅ |
| N15 | 須在 2027-02 前解決融資，否則 Anthropic 可終止協議 | 二手：Anthropic 給到 2 月；融資或交付逾期可解約；合約約 $450 億、460 MW | ✅（二手） |
| N16 | 此前曾因暴雨逕流與洪水被監管調查 | 未查到 | ⚪ |

---

## S_7 他說 vs 我方實測：HAS、CARS 與 COF

| # | 他說 | 我方實測 | 判定 |
|---|---|---|---|
| H1 | HAS 股價大跌 | 105.07（−6.50%）；兩日（12-17 收 115.15 起算）−8.75% | ✅ |
| H2 | 利空是 Seaport 把評級從買入下調至中性，擔憂 Magic 成長放緩 | 二手：下調日是 **12-18**（目標價 $130 降到 $110；Magic 約占營收 40%、營業利益約 80%）；12-21 是續跌，當天另有 Wall Street Zen 降評 | ⚠️（日期差一天） |
| H3 | Cars.com 大漲 32% | 16.93（+31.96%） | ✅ |
| H5 | 預計 2027 年第一季完成 | 新聞稿：預計 2027 Q1，待反壟斷等待期與加拿大競爭法核准 | ✅ |
| H6 | COF 第三季車貸發放 $131 億、年增 22% | 新聞稿沒有這個數字；搜尋未查到（查到的 +17% 是 2025 Q3） | ⚪（未查到） |
| H7 | 截至 11 月底未償車貸組合 $942 億 | 未查到月度申報原文 | ⚪（未查到） |
| H8 | 意義在擴大車貸客戶入口與交叉銷售 | 新聞稿：併入 Capital One Auto；COF 當日 −0.34% | ⚪（觀點） |

---

升級候選：無
