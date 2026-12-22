> 🔒 分享版：已移除個人持倉／部位／保護與帳戶資訊（shareana rule3）。

<!-- short_topic: 1221-ms46d-loose-ada28m-ok-wti1p4-loose-gspb-na -->

# 美投侃新闻 MeiTouNews（錄於 **美東 12-21 週一收盤後**，發布 2026-12-22；錨 **12-21 美股真收盤**）—「牛市重新开跑？阿莫迪惹众怒！奥特曼出新招？对冲基金被AI坑！」

> **TL;DR**

> **判定**：
> (1) **盤面（S_1）✅ 為主**：連四漲、納指站上 25,000、費半 −0.67%、GOOGL／AVGO 領漲、ANT −4.24%、10 年期回到 5% 都對；WTI 漲幅偏高、BTC 跌幅口徑略偏。
> (2) **Wilson（S_2）⚠️／⚪**：可算的部分（46 天、哪個指數破前低、距 8,700 的空間）對或接近；「11-20 見底」只對 NDX／SOX；報告原文未取得。
> (4) **Anthropic 限制（S_4）✅**：公告內容逐項對得上一手；解約、密碼學家、政治投入未核。
> (5) **OpenAI Voyager（S_5）✅／⚠️**：計畫、模型、晶片能力、$1 億→$2,800 萬都有一手；馬自達與「用 Ada 做自家晶片」說得比原文滿；彭博定價報導未核。
> (6) **對沖基金（S_6）⚪ 為主**：只核到 SPX 含息 +8.41%（他說 8.4%）與趨勢跟蹤 ETF 的量級；60/40 的比較方向與我方代理相反。
> (7) **尾段五條（S_7）✅／⚪**：Opus 5.6／Sonnet 5.6、Amazon×Instinct、黃仁勳內部信有一手或 CNBC；Google 巴西稻田、Meta 養老基金訴訟未核。

- 來源: https://www.youtube.com/watch?v=bBOxlRcBNxQ（19.7 分鐘，faster-whisper large-v3）。
- 錄製時點：開場「三大指數連漲 4 天、納指站上 25,000、費半跌 0.7%、Anthropic 納入納指 100 首日跌 4.2%」與 12-21 收盤逐項相符；「盤後 SpaceX V3 一級火箭首次成功回收、明天飛船返回」對應 Flight 16 於美東 12-21 16:13 升空 ⇒ **錄於美東 12-21 收盤後（台北 12-22 清晨）**。
- 原文: `log_gen_by_roma/video_digest/22-12-2026/美投_牛市重新开跑？阿莫迪惹众怒！奥特曼出新招？对冲基金被AI坑！.transcript.md`。轉錄誤：「费办」＝費半；「D-RAN」＝DRAM；「小云」＝新雲（neocloud）；「0涨」＝領漲；「军线之争」推定＝均線之爭；「地板守住该先屋顶了」推定＝該修屋頂了；「压住」＝押注；「Hardnet」＝Hartnett；「美联盟」＝美聯儲；「OA」＝OpenAI 與 Anthropic；「复图MOMO」＝富途 Moomoo；「Cloud」＝Claude；「签出」＝遷出；「Methos」＝Mythos；「多精力平台」＝多經理平台；「40分之60」＝60/40；「共出」＝供出；「亚马逊主要购买Opus 5.6」推定＝Anthropic 發布 Opus 5.6（整句殘缺）；「周三11月PC／1. 美股收益率上涨3.5%」＝週三 11 月 PCE，後半句殘缺不可辨；「做的只有12%」前文缺，不可辨。
- 性質: 賣方報告轉述（大摩、美銀、高盛主經紀）＋科技新聞彙整＋團隊觀點＋券商業配。依 [[feedback_data_source_priority]] 只作參考，不作論據。
- 實測（scratch `/tmp/claude-1000/s/000268837362/scratchpad/vd2a/a04/`，未落 py_dir）：
  - `px.py`／`px2.py`＋行內腳本：yfinance 日線（auto_adjust=False；含息報酬另用 auto_adjust=True 與 ^SP500TR）；BTC 用 1h；2018 年 ^TNX 與 ^GSPC。FRED DGS10／DGS2 本次逾時，殖利率改用 ^TNX／^FVX／^TYX／2YY=F。
  - 一手（WebFetch）：[Anthropic 12-18 公告](https://www.anthropic.com/news/expanding-safeguards-ai-research)、[Anthropic 新聞頁](https://www.anthropic.com/news)、[OpenAI Voyager](https://openai.com/index/voyager/)、[OpenAI 新聞頁](https://openai.com/news/)。
  - 二手（WebFetch 讀原文）：CNBC [Anthropic 封鎖預訓練 12-20](https://www.cnbc.com/2026/12/20/anthropic-ai-claude.html)、[Voyager 12-21](https://www.cnbc.com/2026/12/21/openai-launches-voyager-program-select-companies-researchers.html)、[兩家新模型 12-21](https://www.cnbc.com/2026/12/21/anthropic-claude-opus-sonnet-5-6-models.html)、[黃仁勳內部信 12-21](https://www.cnbc.com/2026/12/21/nvidia-jensen-huang-holiday-letter-employees-trust.html)、[Amazon×Instinct 12-21](https://www.cnbc.com/2026/12/21/amazon-instinct-ai-agent.html)、[ANT 納入 Nasdaq-100 12-21](https://www.cnbc.com/2026/12/21/anthropic-nasdaq-100-index-funds.html)；TechCrunch [Anthropic 12-19](https://techcrunch.com/2026/12/19/is-anthropic-restricting-ai-research-for-safety-or-to-kneecap-its-competitors/)、[GPT-Ada 12-21](https://techcrunch.com/2026/12/21/openai-wants-partners-for-gpt-ada-a-powerful-unreleased-ai-model/)；[Spaceflight Now](https://spaceflightnow.com/)（Flight 16）。
  - 承前卡（二手）：Hartnett 廣度訊號與 FT 的 OpenAI 貸款條件見 [[digest_QunYi_1221-senate5642-ok-oai52b-loose-bofa24-ok-spx2022-no]]；7.6 兆到期見 [[digest_BaoGe_1220-jpm187-ok-culper-loose-santa-ok-bill-na]]；預訓練延後 6 週首見 [[digest_MeiTou_1201-ant-6wk-ok-fci-2022-no-ust-loose-neon-3rd-ok]]。
  - **限制**：本 session 的 WebSearch 額度已用盡，大摩 Wilson 報告、高盛主經紀年終信、彭博的 OpenAI 定價報導、Google 與 Meta 兩條都沒有做關鍵字搜尋，只能標 ⚪。

---

## 縮寫對照

| 縮寫 | 全稱 | 說明 |
|---|---|---|
| ANT | Anthropic | 股票代號（11-19 上市，12-21 納入 Nasdaq-100） |
| SOX | PHLX Semiconductor Index | 費城半導體指數 |
| NDX | Nasdaq-100 Index | 納斯達克 100 指數 |
| IXIC | Nasdaq Composite | 納斯達克綜合指數（他說的「納指 25,000」） |
| WTI | West Texas Intermediate | 美國原油期貨基準 |
| PCE | Personal Consumption Expenditures Price Index | 個人消費支出物價指數 |
| FMS | BofA Global Fund Manager Survey | 美銀全球基金經理人調查 |
| CM | Compute Multiplier | Anthropic 用語：讓同樣算力產出更多能力的演算法改進 |
| RISC-V | Reduced Instruction Set Computer – Five | 開放指令集架構 |
| PB | Prime Brokerage | 主經紀業務（替對沖基金融資、融券、託管） |
| 60/40 | 60% Equity / 40% Bond Portfolio | 傳統股六債四組合 |
| CTA | Commodity Trading Advisor | 趨勢跟蹤型管理期貨策略 |
| TR | Total Return | 含息總報酬 |
| TP | Target Price | 目標價 |

判定圖例：✅ ok（對得上）／⚠️ loose（方向對、細節或口徑偏）／❌ no（錯）／⚪ 未核或觀點。

---

## S_1 他說 vs 我方實測：12-21 盤面與本週看點

| # | 他說 | 我方實測 | 判定 |
|---|---|---|---|
| M1 | 美股小幅收高，三大指數連漲 4 天 | SPX +0.66%、IXIC +0.52%、DJI +0.45%；12-16、12-17、12-18、12-21 四天都收漲 | ✅ |
| M2 | 納指站上 25,000 點 | IXIC 收 25,017.28（12-18 為 24,888.18） | ✅ |
| M3 | 費半下跌 0.7% | SOX −0.67% | ✅ |
| M4 | DRAM 變化不大，新雲表現不佳 | MU −0.79%、SNDK −0.51%、WDC +0.37%；NBIS −6.40%、IREN −4.80%、CRWV −1.17% | ✅ |
| M5 | 大型科技多數收高，谷歌、博通領漲 | GOOGL +2.72%、AVGO +2.24%、AMZN +1.98%、MSFT +1.46%、META +1.41%、AAPL +1.26%、NVDA +0.16%、TSLA −0.46% | ✅ |
| M6 | Anthropic 納入納指 100 首日下跌 4.2% | ANT 155.07 → 148.50，−4.24%；CNBC 12-21：週一開盤前納入，估計權重 1.5%～2.5% | ✅ |
| M7 | 盤後 SpaceX V3 一級火箭首次成功回收，明天飛船返回、挑戰首次兩級完整回收 | Spaceflight Now：Flight 16 於美東 12-21 16:13 升空，首次接住 V3 Super Heavy；飛船回收排在升空後 22.5 小時（約美東 12-22 14:43，我方換算）。結果尚未發生 | ✅ |
| M8 | 美債全線走弱，各期限殖利率上行 3～5 個基點 | 2 年期貨殖利率 4.790 → 4.820（+3.0bp）、5 年 +3.6bp、10 年 +3.1bp、30 年 +2.7bp、3 個月 +1.3bp ⇒ 落在區間下緣 | ✅（偏下緣） |
| M9 | 10 年期殖利率重新站上 5% | ^TNX 4.979 → 5.010；CNBC 12-21 標題同 | ✅ |
| M10 | 黃金白銀小幅下跌 | 黃金期貨 −1.21%（GLD −0.81%）、白銀期貨 −0.93%（SLV −1.58%） | ✅ |
| M11 | 比特幣大跌 3.8%，跌破 4.5 萬美元 | 1h 線：12-20 收 46,406，12-21 美東午後最低約 44,764、美股收盤前後約 44,960 ⇒ 約 −3.1%～−3.5%；跌破 4.5 萬屬實。yfinance 日線缺 12-21 列 | ⚠️（跌破對、幅度略大） |
| M12 | WTI 原油上漲 1.4% | 2 月約 80.69 → 81.44（+0.93%）、1 月約 81.25 → 82.02（+0.95%）、USO +0.97%。連續月代碼 CL=F 當日換月，顯示的 +0.23% 是拼接值，不可用 | ⚠️（方向對、幅度偏高） |
| M13 | 聖誕週美股只有三天半交易時間，沒有重要財報 | 12-21～12-23 全日、12-24 半日、12-25 休市 | ✅ |
| M14 | 數據最重要的是週三 11 月 PCE | BEA 排在 12-23 08:30 美東（承 [[digest_QunYi_1221-senate5642-ok-oai52b-loose-bofa24-ok-spx2022-no]]）；SG 12-21 PM：當日 SPX 平價隱含波動 13.26%，約 ±83bp | ✅ |

---

## S_2 他說 vs 我方實測：大摩 Wilson「地板守住」

報告原文未取得（搜尋額度用盡），以下只核可用價格資料算出來的部分。

| # | 他說 | 我方實測 | 判定 |
|---|---|---|---|
| W1 | 上週股市回踩 11 月 20 日低點，回踩成功 | SPX 收盤：11-20 為 6,910.39，12-15 為 6,893.46（低 0.25%）；盤中：11-20 低 6,882.66，12 月最低 6,885.91（12-16），守住 3 點 ⇒ 盤中算守住、收盤算小破 | ⚠️（看盤中才成立） |
| W4 | 從 6 月開始的這輪調整結束了 | SOX 收盤高點在 06-22（14,634.72）；SPX、NDX 高點在 10-06，DJI 在 08-05 ⇒「6 月」只對費半 | ⚠️（口徑未明）／⚪（結論是觀點） |
| W5 | 回踩中主要指數只有道指創新低 | DJI 12-15 收 47,713.51，低於 11-20 的 48,147.33；盤中 47,513.97 低於 47,998.86 | ✅ |
| W6 | 標普只是回到前低 | 見 W1 | ✅（盤中） |
| W7 | 納指和費半在碰到前低之前就止跌 | NDX 12 月收盤低 25,728.48，11-20 為 25,028.98（高 2.8%）；SOX 12 月收盤低 8,794.95（12-10），11-20 為 8,408.59（高 4.6%） | ✅ |
| W9 | 中期選舉、Anthropic 上市、12 月 FOMC 三個事件都已過去 | ANT 11-19 上市、12-09 升息 25bp（承前卡）；中期選舉為 11 月 | ✅（事實）／⚪（已反映是觀點） |
| W11 | 標普年底前有望漲到 200 日均線 | 12-21 收 7,349.16，200 日均線 7,382.46，只差 0.45%；50 日均線 7,429.77 | ✅（門檻很低） |
| W12 | 2018 年 10 年期殖利率 11 月 8 日見頂，46 天後美股在平安夜見底 | ^TNX 2018-11-08 收 3.234%（該季最高）；SPX 2018-12-24 收 2,351.10（最低）；相隔 46 個日曆天 | ✅ |
| W13 | 今年 10 年期殖利率 10 月 5 日見頂，同樣過了 46 天，美股 11 月 20 日見底 | ^TNX 10-05 收 5.31%（年內最高）；到 11-20 為 46 天。但 SPX 收盤最低在 12-15（71 天）、DJI 也是；11-20 是 NDX、SOX 的收盤低與 SPX 的盤中低 | ⚠️（選了對得上的指數） |
| W14 | 殖利率見頂代表債市押注聯準會升息過頭，股市底部就不遠 | n=1 的類比；10 年期 12-21 又回到 5.01%，距 10-05 高點只差 30bp。依 [[feedback_hitrate_needs_conditional_baseline]] 不作機率依據 | ⚪（觀點） |

---

## S_3 他說 vs 我方實測：美銀 Hartnett「留子彈」

| # | 他說 | 我方實測 | 判定 |
|---|---|---|---|
| H1 | Hartnett 的全球廣度指標上週二發出買進訊號：全球 91% 股指同時跌破 50 日與 200 日均線 | 承 [[digest_QunYi_1221-senate5642-ok-oai52b-loose-bofa24-ok-spx2022-no]]（二手，ChainCatcher 12-18）：91% 屬實；該規則門檻為 88%。「上週二」＝12-15，正是 SPX 收盤低點，日期未另核 | ✅（二手） |
| H2 | 歷史上訊號發出後一個月全球股市上漲機率 75% | 同上二手：2001 年以來 24 次、成功率 75%。沒有條件對照組 | ✅（引述）／⚪（不作機率） |
| H3 | 2022 年這個訊號觸發四次，只有最後一次是真低點 | 未查到 | ⚪ |
| H4 | 上週那三天大漲主要來自養老金年底再平衡、交易商回補、加上期權集中到期 | SPX 12-15 → 12-18 三天 +5.92%（事實）；歸因是他的說法。前卡查到 JPM 估再平衡買盤 $1,000 億上修到 $1,400 億 | ✅（漲幅）／⚪（歸因） |
| H5 | 7.6 萬億美元期權集中到期 | 出自花旗（Bloomberg 12-17），到期日 12-18；SG 12-18 AM 口徑約 7.5 兆（承 [[digest_BaoGe_1220-jpm187-ok-culper-loose-santa-ok-bill-na]]） | ✅ |
| H6 | 他追蹤的 11 項指標只有市場廣度達標 | 未查到 | ⚪ |
| H8 | 標普年底前很難有效突破 200 日均線 | 200 日均線 7,382.46；前卡二手寫他點名 7,377。12-21 收盤在其下 0.45% | ⚪（預測；價位對） |
| H9 | Jason：反彈點既不是 Wilson 的當下，也不會晚過 Hartnett 的情人節 | 無法查證 | ⚪（觀點） |
| H10 | Jason：現階段更重要的是 OpenAI、Anthropic 業績重新加速 | 無法查證 | ⚪（觀點） |

---

## S_4 他說 vs 我方實測：Anthropic 限制預訓練研究

| # | 他說 | 我方實測 | 判定 |
|---|---|---|---|
| A1 | 聯合創始人 McCandlish 發公告 | Sam McCandlish（共同創辦人、Responsible Scaling Officer）12-18 發表「Expanding our safeguards on AI research」 | ✅ |
| A2 | 從下一代 Opus 起，Claude 不再協助外部用戶做大模型預訓練相關研究 | 原文：「Starting with our next Opus model」封鎖 LLM 預訓練資料、tokenizer、架構、優化器、scaling，不分模型大小；「The blocks will apply to all users by default」。非 LLM 的機器學習（金融模型、推薦、反詐）不擋；被擋的工作會退回較舊模型。CNBC 12-21：這項保護只套在 Opus 5.6 | ✅ |
| A3 | 公司內部的研究模型不受限制 | 原文：「Our internal research models do not have these limits」，理由是內部發現可以看管、測試、放慢 | ✅ |
| A4 | 理由叫「算力乘數」：讓訓練更高效的技巧等於放大算力，外流就收不回 | 原文稱 compute multipliers，列三項風險：無防護的危險模型擴散、自我改進迴圈失控、中國追上（演算法比晶片難管） | ✅ |
| A5 | 把下一次重要的預訓練推遲至少 6 週 | 原文：「delayed our next major pretraining run by at least six weeks」，主因是權重安全與對齊；另測試新模型用於能力研究前等 14 天 | ✅ |
| A6 | 英偉達官方帳號放了黃仁勳談開源的訪談，配文說試圖限制研究讓人困惑 | CNBC 12-20：NVDA 的 X 帳號貼黃仁勳影片，配文「Trying to restrict research confuses us」 | ✅ |
| A7 | 馬斯克說這些安全措施管得太寬 | CNBC：Musk 在 X 寫「the blast radius of these 'safeguards' has been way too large」。另有 Hugging Face 執行長 Delangue 稱「非常糟的決定」（NVDA 正在收購 Hugging Face） | ✅ |
| A8 | 已有企業宣布遷出 Anthropic、取消年度合約 | CNBC 沒有報導解約；McCandlish 原話是「already frustrated some of our customers」。TechCrunch 引一份 374 則回應的統計：291 反對、8 贊成 | ⚪（未查到解約） |
| A9 | McCandlish 承認新政策可能誤傷正常研究 | 原文：「some legitimate research will be blocked, and sometimes some unrelated work, as well」 | ✅ |
| A10 | 12 月初限制密碼學研究時，有 200 多位密碼學家公開抗議 | Anthropic 12-02、12-05 有兩份密碼學聯合聲明（新聞頁）；Opus 5.6／Sonnet 5.6 新增密碼分析防護（CNBC）。200 多位抗議未查到 | ⚪ |
| A11 | 外界懷疑打著安全旗號謀取商業利益 | TechCrunch 12-19 標題即此問題；Epic 的 Sweeney、David Sacks 等公開批評 | ✅（有此批評） |
| A12 | 還推動立法，讓政府叫停其他公司的訓練和模型發布 | TechCrunch：Anthropic 表示「偏好」適用所有前沿開發者的法律，含 60～90 天等待期與政府阻擋訓練或發布的權力 | ✅ |
| A13 | 今年在政治上投入不少 | 未查 | ⚪ |
| A14 | 從 9 月阿莫迪以安全為名呼籲放緩研發開始，到近期時代週刊、CBS 採訪 | TechCrunch 連到 11-30「pacing the frontier」的報導；9 月起點與兩個採訪未核 | ⚪ |
| A15 | 美投粗估：若限制讓收入額外下降 5%，對目標價影響約 5%～9%；暫不調整評級與目標價 | 自家模型，無法查證；ANT 12-21 收 148.50 | ⚪（觀點） |
| A16 | CEO 言論風險保守可給 5% 折扣 | 無依據的經驗數字 | ⚪（觀點） |

---

## S_5 他說 vs 我方實測：OpenAI Voyager、GPT-Ada 與融資

| # | 他說 | 我方實測 | 判定 |
|---|---|---|---|
| O1 | CNBC：OpenAI 今天推出 Voyager 計畫，挑選企業和研究機構提前用內部最先進模型 GPT-Ada | OpenAI 12-21「Introducing OpenAI Voyager」；CNBC 同日報導 | ✅ |
| O2 | 企業包括 Epic、AMD、Shopify 和馬自達等 | 夥伴名單：AMD、Epic Games、Shopify、Higgsfield、Diode Computers。馬自達是文中的過去合作案例（候選模型把 CX-5 模擬風阻降 9.3%），不在名單 | ⚠️ |
| O3 | 能從零設計 CPU 核心 | OpenAI：從零設計 64 位元 RISC-V 核心；最高推理強度下 90% 的設計三項條件全過，通過者平均為參考核心估計吞吐量的 5.0 倍（GPT-6.3 Astra 為 2.1 倍） | ✅ |
| O4 | 還能靠優化軟體提高現有 GPU 的運行效率 | OpenAI：Ada 代理團隊把 GPT-6.3 Astra 在 Codex 的吞吐量提高 30% 以上；在 AMD MI355X 上的程式碼以每美元計勝過 GB300 NVL72 的最佳公開實作 | ✅ |
| O6 | OpenAI 已在用 Ada 研發自家晶片並降低模型運行成本 | 原文：較早的模型協助改進首款自研推論晶片 Jalapeño；Ada 用在「複雜的專有晶片設計」，沒有點名。降成本對應 O4 | ⚠️（說得比原文滿） |
| O7 | 因 Ada 能加速 AI 研發，出於安全考慮暫不對公眾開放 | CNBC：OpenAI 稱能力「warrant particular care」所以限縮發放；OpenAI 把 Ada 列為網路安全 Critical、AI 自我改進 High。但同頁也寫客戶將可在 Codex、API 與夥伴平台使用 | ✅ |
| O8 | 彭博：OpenAI 考慮按企業使用方式定價，甚至參與企業收入分成 | 未查到彭博原文。TechCrunch：企業按 token 付費、價格未公布，其他用戶逐案議價 | ⚪ |
| O9 | 公司要求優先做能提升收入的工作，為明年上市鋪路 | CNBC：市場普遍預期 2027 年上市 ✅；內部要求未核 | ✅（上市時點）／⚪ |
| O10 | 金融時報：OpenAI 以晶片抵押的貸款期限通常 5 年，最近有貸款方只願給 3 年；有私募機構要求在晶片租約到期前還清 | 承 [[digest_QunYi_1221-senate5642-ok-oai52b-loose-bofa24-ok-spx2022-no]]（二手轉述 FT 12-20）：5 年縮到 3 年、租約到期前還清，都對 | ✅（二手） |
| O11 | FT：OpenAI 只剩兩條路，證明收入重新提速或賣掉算力 | 未讀 FT 原文 | ⚪ |
| O12 | Anthropic 的 Mythos 遲遲沒有全面開放也是安全原因 | 本次未查 | ⚪ |
| O13 | Steven：只開放給部分企業可收更高溢價，前沿模型公司變現差距拉大、寡頭更嚴重，可能觸及反壟斷 | 他自己說是猜想 | ⚪（觀點） |

與 S_4 並讀：兩家在同一週都把最強能力限縮給特定對象，Anthropic 是擋掉一類用途、OpenAI 是挑選客戶；影片把前者講成風險、後者講成聰明，評價不對稱屬主持人觀點。

---

## S_6 他說 vs 我方實測：高盛主經紀年終信

原信未取得（搜尋額度用盡），只核公開價格能算的三列。

| # | 他說 | 我方實測 | 判定 |
|---|---|---|---|
| G1 | 截至 11 月，對沖基金今年整體上漲 4.2% | 未查到 | ⚪ |
| G3 | 同期標普 500 為 8.4% | ^SP500TR 到 11-30 為 +8.41%；價格指數 +7.29% ⇒ 他用的是含息 | ✅ |
| G4 | 7 月 28 日，選股、量化、多策略基金自 2020 年 3 月以來第一次同日全部跌超 1% | 未查到。SPX 當天 +0.21%（指數面平靜，與他「指數風平浪靜、內部輪動」的說法相容） | ⚪ |
| G5 | 10 月對沖基金以創紀錄速度拋售 AI；56 家多經理平台當月虧 2.3%，2010 年有數據以來最差 | 未查到 | ⚪ |
| G6 | 高盛把 10 月列為近 10 年最嚴重的去槓桿事件 | 未查到 | ⚪ |
| G7 | 只有 18% 的機構認為對沖基金組合超出預期 | 未查到 | ⚪ |
| G8 | 2022 年以來對沖基金每年平均跑贏 60/40 約 2.5 個百分點 | 未查到 | ⚪ |
| G9 | 今年前 9 個月淨流入近 2,500 億美元，可比 HFR 2007 年以來最高 | 未查到 | ⚪ |
| G11 | 高盛口徑總槓桿本週升到 314%，5 年高位；（淨槓桿）卻在過去一年最低的五分之一 | 未查到；逐字稿此處缺主詞，「淨槓桿」是我方推定 | ⚪ |
| G12 | 趨勢跟蹤今年是最好的策略之一，漲約 12% | 代理（含息，到 11-30）：DBMF +14.94%、KMLM +12.22%、CTA −1.91% ⇒ 量級相容，但各檔差很大 | ✅（量級，代理） |
| G13 | 調查 273 家管理人；人均 AI 開支從 6 月 $8,400 漲到 11 月 2 萬多美元；多數預計明年 token 帳單再翻倍 | 未查到 | ⚪ |
| G15 | 上次多經理平台承壓是 2023 年，之後兩年創紀錄；唯一可比的資金流入年是 2007 年 | n=2 的對比，沒有條件基準 | ⚪（觀點） |

---

## S_7 他說 vs 我方實測：尾段五條

| # | 他說 | 我方實測 | 判定 |
|---|---|---|---|
| T1 | 谷歌最大的碳移除項目落地巴西稻田（排水＋撒碎石）；去年排放量比 2019 年高 81% | 未查到 | ⚪ |
| T2 | 亞馬遜首次開放購物入口給外部 AI，與 Instinct 合作；可連上 Alexa 購物功能，結帳仍回亞馬遜並看到廣告 | CNBC 12-21：亞馬遜首個對外部 AI 平台的購物合作；Instinct 透過 MCP 接 Alexa for Shopping，點擊後回亞馬遜網站或 App 結帳，代理不能代買，結果可含廣告。先前擋過 Meta、OpenAI 等數十個代理 | ✅ |
| T3 | （Anthropic 發布）Opus 5.6 和 Sonnet 5.6，價格不變，稱 Sonnet 編程能力超過 OpenAI 最強模型 | Anthropic 12-21 發布兩款 ✅；價格不變與「勝過 OpenAI 最強模型」在 CNBC 與新聞頁摘要都沒看到 | ✅（發布）／⚪（價格、比較） |
| T4 | 多家養老基金指控祖克柏拒交 Meta 股權重組的通訊與 AI 聊天記錄 | 未查到 | ⚪ |
| T5 | 黃仁勳給員工發內部信：加強董事會監督與合規，自己會全力投入 | CNBC 12-21 取得信件：「new board oversight and new compliance, security and intelligence leadership」，結尾「I'm all in」。NVDA 距 10 月高點仍跌超 40%（12-21 收 141.44） | ✅ |

---

升級候選：無
