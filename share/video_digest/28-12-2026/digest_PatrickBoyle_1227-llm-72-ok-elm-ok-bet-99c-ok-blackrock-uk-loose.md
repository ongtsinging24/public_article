> 🔒 分享版：已移除個人持倉／部位／保護與帳戶資訊（shareana rule3）。

<!-- short_topic: 1227-llm-72-ok-elm-ok-bet-99c-ok-blackrock-uk-loose -->

# Patrick Boyle（發布 2026-12-27，錄製推定美東 12-17～12-26 之間；主題是賭博化／遊戲化，沒有盤面判斷、不設價格錨）—「Everything Is a Slot Machine Now」

> **TL;DR**

> **判定**：
> (1) **錄製時點**：片中「This month, Robinhood started letting its customers trade using ChatGPT, Meta's Muse, and Grokbot」——Robinhood 新聞稿日期是 **12-17**；又說「In December, underdog even rolled out card pulling games」「it turned 70 in November」（Premium Bonds）；metadata 發布 20261227 ⇒ 錄於美東 12-17～12-26 之間。全片沒有任何盤面或個股判斷 ⇒ **不設價格錨**。
> (2) **學術與機構引用（S_1）✅ 為主**：LLM 賭博論文、Elm、Baker、Hollenbeck、Mazeas、JPMorgan Chase Institute、Betterment、Polymarket 研究的數字都對得上；兩處口徑鬆：Mazeas 的「16 個試驗」和「1,610 步」不是同一組研究 ⚠️；Hollenbeck 的信用分數降幅各來源說法不一 ⚠️。
> (5) 對交易的意義：沒有標的層訊息；可留的是兩個實驗結果（LLM 自訂注碼、Elm 水晶球）——兩者都指向「方向對不夠，注碼過大才是破產來源」。

- 博主: **Patrick Boyle**（@PBoyle）。前卡 [[digest_PatrickBoyle_1128-nvda-31p5-ok-65b-ok-vote-mon-loose-sp-na]]。
- 來源: https://www.youtube.com/watch?v=F--eCydir4E（35.7 分鐘）
- 原文: `log_gen_by_roma/video_digest/28-12-2026/PatrickBoyle_Everything Is a Slot Machine Now.transcript.md`（yt-caption en-orig）。轉錄誤：「Will Gotzenberg／Gotz again」＝The Atlantic 記者姓名，拼法未核；「Fig Tales」＝公司名拼法未核；「Victor Hagani」＝Victor Haghani；「Labouboos」＝Labubu；「MoPay phone swing」＝拼法未核；「2025. five.」＝字幕斷句雜訊；「finance trading」＝finance training；「sold financial derivatives」＝sold as financial derivatives；「should be bad」＝should be banned；「Robin Hood」＝Robinhood；「Chucky Cheese」＝Chuck E. Cheese。贊助段（Upside）略過。
- 性質: 主題式評論（遊戲化、盲盒、運彩、預測市場、AI 代理交易），沒有盤面判斷。依 [[feedback_data_source_priority]] 只作參考。
- 實測（scratch `/tmp/claude-1000/-home-ojy-ongtradingsys/1ea5db8f-3abf-5ece-9916-b33a69e9bca4/scratchpad/vd/C/`，未落 py_dir）：
  - 一手：arXiv 2509.22818 v4 HTML（`arx4.html`，2026-12-21 版）；Elm Wealth「Do AIs Make Good Traders?」頁面（`elm.html`，2026-06-17）；Mazeas 等 JMIR 2022;24(1):e26779 全文（Europe PMC，PMC8767479，`mz.xml`）；Robinhood 新聞稿 12-17（搜尋結果摘錄）；NS&I 新聞稿（搜尋結果摘錄）；AGA 新聞稿（搜尋結果摘錄）。
  - `px.py`：yfinance GME 2020-12-28～2021-02-09 日線（`auto_adjust=False`，價格已是 4:1 拆股後口徑）。
  - WebSearch／WebFetch（二手）：Baker 等 NBER w33108 與明尼蘇達州參院簡報；Hollenbeck 等（UCLA Anderson Review、SSRN 摘要、Marginal Revolution）；JPMorgan Chase Institute 報告頁；Betterment 2026 Retail Investor Survey（Fortune 09-18）；Polymarket 研究（Bloomberg 04-28、Pymnts）；紐約州檢察長告 Valve（CBS、PC Gamer、Courthouse News）；Circana 2024-06-06；Pop Mart 招股書轉述；Defiance 申請（The Block 2025-04-05）；Robinhood 2021Q2（CNBC、CoinDesk）；BlackRock Investor Pulse 2015 新聞稿。
- ⏰ 價格錨：無（本片沒有用到現價；GME 是 2021 年歷史價）。

---

## 縮寫對照

| 縮寫 | 全稱 | 說明 |
|---|---|---|
| LLM | Large Language Model | 大型語言模型 |
| GIST | Gwangju Institute of Science and Technology | 韓國光州科學技術院（LLM 賭博論文作者單位） |
| AGA | American Gaming Association | 美國博弈協會 |
| PASPA | Professional and Amateur Sports Protection Act | 1992 年禁止多數州開放運彩的聯邦法，2018 年被最高法院推翻 |
| CFTC | Commodity Futures Trading Commission | 美國商品期貨交易委員會 |
| FTC | Federal Trade Commission | 美國聯邦貿易委員會 |
| FCA | Financial Conduct Authority | 英國金融行為監理局 |
| WEF | World Economic Forum | 世界經濟論壇 |
| NS&I | National Savings and Investments | 英國國家儲蓄投資機構（發行 Premium Bonds） |
| NBER | National Bureau of Economic Research | 美國國家經濟研究局（工作論文系列） |
| JMIR | Journal of Medical Internet Research | 醫學網路研究期刊 |
| MVPA | Moderate-to-Vigorous Physical Activity | 中高強度身體活動 |
| MD | Mean Difference | 平均差（統合分析的效果量） |
| Hedges g | — | 標準化平均差（效果量） |
| ETF | Exchange-Traded Fund | 指數股票型基金 |
| GME／MSTR | GameStop／Strategy（原 MicroStrategy） | 個股代號 |
| FT | Financial Times | 金融時報 |

判定圖例：✅ ok（對得上）／⚠️ loose（方向對、細節或口徑偏）／❌ no（錯）／⚪ 未核或觀點。

---

## S_1 他說 vs 我方實測：研究與調查引用

| # | 他說 | 我方實測（12-28 21:00～21:40 TPE 抓） | 判定 |
|---|---|---|---|
| R1 | 「researchers in South Korea gave six AI models $100 each to play a simulated slot machine…When every bet was fixed at $10, the models almost never went bust. When they could bet anything from $5 up to 100, all six went bust more often」 | arXiv 2509.22818 v4（GIST；Lee、Shin、Lee、Kim）：六個模型，固定 $10 破產率 **0～3.1%**，自由 $5～$100 是 **5～72%**，每個模型都上升 | ✅ |
| R2 | 「the worst of them, a meta model, went from losing everything less than 1% of the time to 72% of the time」 | LLaMA-3.1-8B：**0.4% → 72.3%** | ✅ |
| R3 | 「simply asking the models to set their own profit goal roughly doubled how often they went bust, and they kept raising the target」 | 投資選擇實驗：目標設定提示下破產率 35.7～35.8%，基準 18.6～18.8%；摘要原文「turns goals into moving targets」 | ✅ |
| R4 | 「He showed 118 people with finance trading the next day's Wall Street Journal front page…On average, they broke even and about one in six of them went bust」 | Elm 頁面：15 個交易日（2008～2022 每年一天）、「On average, they broke even and about 1/6 went bust」✅；118 人是原始實驗的人數（知識層，這次頁面摘錄沒印到） | ✅（118 知識層） |
| R5 | 「four leading AI models, giving each of them $1 million of play money and front pages from 15 different days and having them play it about 10 times. On average, two of the models made money. Grok just about broke even and Google's Gemini lost around half of it」 | Elm 表：平均期末 Claude **$2,594,258**、ChatGPT **$1,472,347**、Grok **$968,181**、Gemini **$492,357**（−50.8%） | ✅ |
| R6 | 「those two models called the market correctly less than half the time…The AI took way too much risk」 | 命中率 Gemini **42.3%**、Grok **48.8%**（Claude 60.7%、ChatGPT 54.3%）；小標原文「The AIs took way too much risk」；股票平均槓桿 6.9～11.9 倍，日報酬標準差 19～39% | ✅ |
| R7 | 「researchers in France combined the results of 16 randomized trials, trials that specifically measured daily steps, found that people in gamified programs walked about 1,610 steps more a day」 | Mazeas 等（Univ. Grenoble Alpes）JMIR 2022：主分析 **16 個研究、2,407 人**是整體身體活動（g=0.42）；每日步數 MD **+1,609.56**（95% CI 372.39～2,846.73）來自敏感度分析後的 **7 個研究、1,235 人**，證據等級 moderate | ⚠️（16 與 1,610 不是同一組） |
| R8 | 「The boost…was notably smaller when the control group was doing an ordinary fitness program…about 14 weeks after the programs ended on average, only a small effect remained, and there was no statistically significant jump in more intense exercise」 | 對無介入對照 g=0.58、對有介入對照 g=0.23 ✅；追蹤平均 14 週 g=0.15 ✅；MVPA g=0.31（95% CI −0.19～0.80）不顯著 ✅ | ✅ |
| R9 | 「Scott Baker…looked at the finances of around 230,000 American households…each dollar put into an online sportsbook means about 99 cents less in net investing」 | NBER w33108（Baker、Balthrop、Johnson、Kotter、Pisciotta）：**230,171 戶**；Baker 在明尼蘇達州參院簡報寫 $1 投注 ⇒ 淨投資少 **$0.99**。另一版本（EurekAlert 稱刊於 JFE）樣本是 183,821 戶 | ✅ |
| R10 | 「A separate study of more than 4 million Americans…Brett Hollenbeck at UCLA found…average credit scores slipped by nearly 1%, debt in collections rose 8%, and people became as much as 25 to 30% more likely to file for bankruptcy」 | UCLA Anderson Review：約 **438 萬**人、2016-03～2023-06；破產機率 +25～30% ✅；催收金額 +8% ✅。信用分數：Marginal Revolution 引摘要是全體州約 −0.3%、線上州效果明顯更大；「近 1%」的出處沒對到 | ✅（信用分數 ⚠️） |
| R13 | 「In a 2026 survey by Betterment, 41% of Gen Z investors said that they were comfortable using AI for long-term financial planning compared with just 5% of boomers」 | Betterment 2026 Retail Investor Survey（1,000 人、四個世代各 250，3 月底～4 月初）：41% vs 5%（Fortune 09-18） | ✅（二手） |
| R14 | 「a World Economic Forum survey…half of the investors under the age of 30 got no more than one of them right. Among American investors, 36% of the low scorers trade every day or every week, compared with 9%…Half…in speculative products…compared with 23%…19%…have borrowed money to invest, compared with just 3%」 | FT 12-09 Burn-Murdoch 專欄與 WEF 調查（Dynata 2026-05，34,177 人、25 個市場）存在 ✅；30 歲以下投資人半數只答對 0～1 題 ✅（二手）；36／9、50／23、19／3 這幾組沒查到，二手摘要只給倍數（預測市場 2.6～3 倍、借錢投資 3 倍） | ✅（半數）／⚪（細項） |
| R15 | 「In a famous 1973 experiment, preschoolers who already loved drawing were promised a certificate…they were drawing about half as much」 | Lepper、Greene、Nisbett 1973（知識層，本次沒重抓） | ✅（知識層） |
| R16 | 「Michael Platt…subjects choosing between a sure thing and a gamble consistently preferred the gamble when they had to decide every three to five seconds…two monkeys called Nico and Broom」 | 沒查 | ⚪ |
| R17 | 「In 2025, Britain's financial regulator, the FCA, found that investment apps loaded with features like badges, leaderboards and push alerts were tied to heavier trading volumes and poorer returns」 | 沒查 | ⚪ |
| R18 | 「a South African bank launched a savings account…a study found that it raised its customers total savings by nearly 40%…In 2008, South Africa's Supreme Court of Appeal ruled…」 | First National Bank 的 Million a Month Account、2008 年判決、Cole／Iverson／Tufano 研究（知識層）；這次搜尋沒有抓到佐證 | ⚪（知識層） |

---

## S_2 他說 vs 我方實測：市場、公司與法規事實

| # | 他說 | 我方實測 | 判定 |
|---|---|---|---|
| F1 | 「early 2021 when GameStop shares jumped 2,700% over three weeks」 | yfinance（拆股後口徑）：01-04 收 4.3125 → **01-28 盤中高 120.75＝+2,700%** ✅；收盤口徑最高是 01-27 的 86.88（**+1,915%**）；01-04 到 01-28 是三週半 | ⚠️（盤中高點口徑） |
| F2 | 「In the second quarter of 2021, it brought in 41% of the company's revenue, and most of that came from trading Dogecoin」 | Robinhood 2021Q2：加密貨幣交易收入 $233M，占總營收 $565M 的 **41%**；Dogecoin 占加密貨幣交易收入 **62%**（CNBC、CoinDesk 引 10-Q） | ✅ |
| F3 | 「legal sports betting grew from under $5 billion a year…to at least $160 billion…the sportsbooks kept about $17 billion in 2025」 | AGA：2025 年運彩營收 **$16.96B**（+22.8%）、投注額 **$166.94B**（+11.0%）；State of the States 2026 另給 $16.89B（不含部落賭場與佛州行動投注）；「不到 $50 億」的起點沒查 | ✅ |
| F4 | 「Congress banned most sports betting outside Nevada in 1992…in 2018, the Supreme Court struck it down」 | PASPA 1992、Murphy v. NCAA 2018（知識層） | ✅（知識層） |
| F6 | 「Robin Hood does not control, supervise, monitor, recommend, or audit these AI agents」 | 二手只確認「Robinhood 不監督第三方 AI 代理的活動」這個意思，逐字原文沒抓到 | ✅（大意）／⚪（逐字） |
| F7 | 「In February 2026, the New York Attorney General sued Valve…Valve asked the judge to dismiss the case in May…a separate federal class action filed in Washington state in March」 | 紐約州檢察長 Letitia James **2026-02-25** 在曼哈頓州最高法院起訴，標的 Counter-Strike 2、Dota 2、Team Fortress 2 ✅；5 月聲請駁回與 3 月華盛頓州集體訴訟沒查到 | ✅（起訴）／⚪（後續） |
| F8 | 「the maker of the game Genshin Impact paid $20 million in 2025 to settle FTC claims」「Belgium outlawed loot boxes…back in 2018」「In 2023, China prohibited selling blind boxes to children under eight」 | 三件都是知識層（FTC 2025-01、比利時博弈委員會 2018、中國市場監管總局 2023-06），本次沒重抓 | ✅（知識層） |
| F9 | 「According to the Guardian, 2024 was the first year that American adults bought more toys for themselves than they bought for preschoolers」 | Circana 2024-06-06：**2024 年第一季** 18 歲以上買家花費超過 $1.5B，首度超過 3～5 歲族群；是單季，不是全年 | ⚠️（季，不是年） |
| F10 | 「In their 2020 IPO prospectus…pop toys target young adults between 15 years old and 40 years old in general, who seek for emotional value from expressing personality and attitude」 | 二手（香港浸會大學學生報引招股書）：目標客群 15～40 歲、「seek emotional value from expressing personality and attitude」；HKEX 招股書原文沒逐字比對 | ✅（二手） |
| F11 | 「One fund proposed that year was built to bet against two double leveraged ETFs tied to Strategy」 | Defiance MSTR Double Short Hedged ETF，2025-04 申請，同時放空 2 倍做多與 2 倍放空的 MSTR ETF（The Block） | ✅ |
| F12 | 「by 2025, leveraged ETFs…managed roughly $100 billion」 | 沒查到 The Economist 原文或這個數字 | ⚪ |
| F14 | 「The United States only changed its federal law to allow accounts like these in 2014, and they're now legal in around 35 states」 | American Savings Promotion Act 2014 ✅；各來源寫 32～34 州（沒有 2026 年的名單） | ✅（約數） |
| F15 | 「A 2016 BlackRock survey of more than 4,000 British consumers found that 62% of millennials said that investing is like gambling…they kept 70% of their savings in cash」 | BlackRock 2015 Global Investor Pulse 新聞稿（2015-10-22）：62% 與 70% 是**美國受訪者**（4,213 人）的數字；英國那一波約 4,000 人是 2015 年 7～9 月做的；沒找到「英國千禧世代 62%／70%」這個口徑 | ⚠️（母體對不上） |
| F16 | 「Back in 1936, John Maynard Keynes warned…」「In his 2023 letter to shareholders, Warren Buffett wrote that the casino now resides in many homes and daily tempts the occupants」「Exchange traded funds, which started out in 1990」「Britain banned them in 1940」「When Duolingo went public in 2021」「GitHub…dropped its streak feature」 | 都是知識層（《通論》1936；波克夏 2023 年度股東信；多倫多 TIPS 1990；英國 1940 紙張配給；Duolingo 2021-07 上市；GitHub 2016 移除 streak），本次沒重抓 | ✅（知識層） |

---

## S_3 他說 vs 我方實測：查不到一手的數字

| # | 他說 | 我方實測 | 判定 |
|---|---|---|---|
| U1 | 「Bank of America estimates that weekly active users across ripping apps jumped from around 50,000 a year ago to more than 1.7 million today」 | 搜尋兩次都只回到抽卡 App 的導購頁，沒有 BofA 報告或 The Atlantic 原文 | ⚪ |
| U2 | 「Fig Tales…posted and then deleted that it had handled over 250 million rips in 2026 with roughly 1.2 million cards not sold back, which would mean that people kept fewer than one card in every 200」 | 來源未核；算術 120 萬 ÷ 2.5 億 ＝ 0.48% ⇒「不到 200 分之 1」算得對 | ⚪（算術 ✅） |
| U3 | 「In December, underdog even rolled out card pulling games…Packjack and Rips Roulette」 | Underdog Rips 存在，11-24 有新增 Pack Pinball、Putt-Putt 的報導，另有「Underdog pack rips blackjack roulette」的報導標題；Packjack 這個名稱沒有逐字確認 | ✅（大意，二手） |
| U4 | 「He opened 31 Pokémon packs in about 5 minutes…left with 97 cents and a card that the app would buy back for $11.20…shipping cost $6.44」 | The Atlantic 原文沒抓到 | ⚪ |
| U5 | 「Mick Mulvaney…around 85% of Kalshi's volume comes from sports betting and that true commodities contracts make up just 0.9%」 | 投書沒找到；Mulvaney 主持 Gambling Is Not Investing ✅；其他估計：運彩占 79%、80% 以上、91%（不同期間與算法）；另有「不到 1%」的報導標題和 0.9% 方向一致 | ⚪（量級合理） |
| U6 | 「ticket sales at Britain's National Lottery fell to 1.7 billion pounds between July and September, the lowest quarterly figure ever」 | 沒找到 7～9 月數字；查到的是 4～6 月銷售年減 12.5%～14% | ⚪ |
| U7 | 「According to the Atlantic, as much as 90% of the sportsbook's revenue comes from fewer than 10% of their users」 | 沒查 | ⚪ |
| U8 | 「an executive at the CBOE…told a conference in September that its new yes or no contracts…were a great gateway product」 | 沒查 | ⚪ |
| U9 | 「According to John Burn-Murdoch's article, almost half of young American adults think that prediction market trading is a form of investment」 | 沒查到這個數字 | ⚪ |
| U10 | 香菸卡段：《紐約時報》「近 12,000 支香菸」引文、1909 年 Winston-Salem 竊案；The Economist 2022 的搖手機裝置「8,700 paces an hour」；Finch「超過 1,000 萬次下載」 | 都沒查 | ⚪ |
| U11 | 「the Puritans banned games of chance in 1631」 | 沒查 | ⚪ |

---

