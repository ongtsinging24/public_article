> 🔒 分享版：已移除個人持倉／部位／保護與帳戶資訊（shareana rule3）。

<!-- short_topic: 1217-nvda12-ok-blacklist-no-dc40-no-rsi38-na -->

# All-In Podcast E301（錄於 **美東 12-17 週四盤中近尾盤**，發布 2026-12-19；錨 **12-17 美股真收盤**）—「Lutnick Testifies, Market Rallies, RSI Potential, Buffett's Leaked Will」

> **TL;DR**
> ⇒ **可帶走**：(1) **晶片出口的硬日期**：BIS 遠端存取暫行規則 11-19 生效，意見期到 2027-01-18，既有的海外資料中心約在 2027-02-17 前要取得許可；參院銀行委員會要 NVDA 董事、法務長與商務部 Kessler 在 01-29 前公開作證。(2) **聽證沒有宣布新的撤照、罰款或 H200 政策**，Lutnick 只說「需要更好的規則」、要對沒管好晶片的公司重罰；所以 12-17 的反彈不等於政策風險解除。(3) **NVDA 市值回吐約 $2.9 兆**：收盤 239.24（10-06）→ 119.22（12-15），以 240 億股計；12-17 收 137.77。(4) **巴菲特遺產賣壓很小**：約 18.2 萬股 A 股、約 $1,570 億，平均分到 2034 年底，每天不到 BRK-B 均量的 3%（Trefis）；BRK-B 在他過世後首個交易日 +0.4%。
> **不採**：「商務部在 NVDA 一發現就把 Megaspeed 列黑名單」（NVDA 2025-06、商務部 2026-11-23，差約 17 個月）；「參議員完全沒有追問」（Kennedy、Van Hollen、Britt、Scott 都當場反駁）；「期中選舉 41 個資料中心專案有 40 個被取消」（那是 41 項地方公投，不是專案）；「CBS 說 NVDA 2020 年為規避出口管制簽密約」（CBS 沒這樣寫）；「微軟每名員工營收 40～50 萬美元」（約 $155 萬）；「一埃 X 光可掃出整顆晶片再仿製」（目前只能做週期性結構）；「Anthropic 已進入不受控的自我改進、硬體變得不重要」（Anthropic 自己寫還沒到，後半是推論）；「Lutnick 行情」（歸因無法驗證）；「中國 2030 年晶片完全自給」（出處沒找到）。

> **判定**：
> (1) **錄製時點**：Jason 說「今天週四」開聽證；「NVDA 漲近 12%、Nasdaq 逾 4%、S&P 逾 3%」對上 12-17 收盤 +11.75%／+4.14%／+3.19%。聽證進行時 CNBC 只記到近 +9%，所以錄製在尾盤前後；片中沒提 MU 財報。
> (2) **聽證（S_1）⚠️**：引用的交鋒真實，但四人只挑 Lutnick 占上風的片段。共和黨人的批評與商務部 13 個月沒新增實體清單，節目都沒提。
> (3) **出口管制論點（S_2）⚠️**：「拜登也放行」有一半對。略去的另一半是：川普政府先停用拜登 2025-01 的規則，之後又放行 H20 與更強的 H200。
> (4) **AI 能力與支出（S_3）⚪**：「3.8 小時」查無原始出處；由此推到「硬體不重要」沒有證據。
> (5) **巴菲特（S_4）✅／⚠️**：金額大多對；「外洩」不對，遺囑是法院公開檔案。
> (6) **政策預告與遊說（S_5）**：兩者分表列出，遊說立場不可當成政策訊號。

- 博主: **All-In Podcast**（Jason Calacanis、Chamath Palihapitiya、David Sacks、David Friedberg）。前卡 [[digest_AllIn_1212-hike-12-0-ok-cut-hike-40y-no-or-flip-loose-u4-low-no]]。
- 來源: https://www.youtube.com/watch?v=5MY_uE3aTmk（77.7 分鐘，E301，yt-caption en-orig）。字幕沒有標講者，以下由點名與上下文判斷，無法確定的寫「推定」或「講者不明」。轉錄誤：「Sachs／Sax」＝Sacks；「Freiberg／Freeberg」＝Friedberg；「Mandami／Mom Danni」＝Mamdani；「Fadasiuk」＝Fedasiuk；「Stephanie Rule」＝Ruhle；「O'Halloran」推定＝Ohalo；「MSDNC」是對 MSNBC 的戲稱。Lutnick 口誤把 $1.2 billion 說成 trillion。
- 原文: `log_gen_by_roma/video_digest/19-12-2026/AllIn_Lutnick Testifies, Market Rallies, RSI Potential, Buffett’s Leaked Will.transcript.md`
- 實測（scratch `/tmp/claude-1000/s/627923588330/scratchpad/a1/`，未落 py_dir）：
  - 共用錨 `anchor.txt`；`px.py`（yfinance：NVDA、BRK-B 日線，NVDA 股數 240 億，MSFT 營收與員工數）。
  - 聽證：[CNBC 直播](https://www.cnbc.com/2026/12/17/howard-lutnick-testimony-live-updates.html)、[ABC 直播](https://abcnews.com/Politics/live-updates/howard-lutnick-testimony-live-updates/?id=138951567)；參議員反駁的原話沿用 [[digest_BaoGe_1217-lutnick-ok-evc29-ok-sndk160-ok-orcl-ferc-na]] 已核的 CBS 直播。
  - 報導：[CBS 國務院電報](https://www.cbsnews.com/news/state-department-warning-nvidia-chips-industrial-scale-diversion/)、[CBS 2020 協議](https://www.cbsnews.com/news/nvidia-secret-agreement-china-jensen-huang)、[A800 衛星案二手](https://stockanalysis.com/news/nvidia-chips-trained-chinese-satellite-ai-iran/)、[Raw Story 轉 Vanity Fair](https://www.rawstory.com/howard-lutnick-2678756184/)。
  - 管制沿革：[CRS R48642](https://www.everycrsreport.com/reports/R48642.html)、[CFR 五件事](https://www.cfr.org/articles/five-things-congress-needs-to-know-from-lutnick)、[STB 法律備忘](https://www.stblaw.com/bis-issues-rule-restrictingremote-access-to-advanced-ai-chips/)、[CFR 華為落差](https://cfr.org/articles/chinas-ai-chip-deficit-why-huawei-cant-catch-nvidia-and-us-export-controls-should-remain)、[AEI 微影報告](https://ctse.aei.org/wp-content/uploads/2026/06/The-Lithography-Loophole.pdf)、[Warren 演講逐字稿](https://singjupost.com/sen-elizabeth-warren-on-how-the-new-congress-will-tackle-ai-regulation-transcript/)、[Raimondo 二手](https://www.tomshardware.com/tech-industry/holding-back-chinas-chipmaking-progress-is-a-fools-errand-says-u-s-commerce-secretary)。
  - AI 與其他：[Anthropic RSI 頁](https://www.anthropic.com/institute/recursive-self-improvement)、[Anthropic 就業報告](https://www.anthropic.com/research/employment-at-anthropic)、[Fox Business 公投](https://www.foxbusiness.com/politics/data-centers-ballot-voters-sent-unmistakable-message.amp)、[TNW 紐約法案](https://thenextweb.com/news/new-york-amazon-delivery-protection-act-vote)。
  - 巴菲特：[Al Jazeera](https://aljazeera.com/economy/2026/12/15/legendary-investor-warren-buffetts-will-revealed)、[Newsweek](https://newsweek.com/warren-buffett-orders-personal-files-to-be-destroyed-in-will-12825951)、[Trefis](https://www.trefis.com/stock/brk-b/articles/630525/will-buffett-s-157-billion-gift-weigh-on-berkshire-stock/2026-12-03)。
- ⏰ 價格錨：**12-17 美股真收盤**：SPX 7,196.60（+3.19%）、IXIC 24,420.18（+4.14%）、SOX 10,180.03（+8.65%）、NVDA 137.77（+11.75%）、MU 859.81、AMZN 259.43、BRK-B 566.62、VIX 20.38。錄後（僅供對照）12-18：NVDA 141.22、SOX +0.14%、MU −6.22%、BRK-B 576.17。

---

## 縮寫對照

| 縮寫 | 全稱 | 說明 |
|---|---|---|
| BIS | Bureau of Industry and Security | 美國商務部工業與安全局，主管出口管制與實體清單 |
| RSI | Recursive Self-Improvement | 模型自我遞迴改進（本卡不是技術指標） |
| CRS | Congressional Research Service | 美國國會研究處 |
| CFR | Council on Foreign Relations | 美國外交關係協會 |
| AEI | American Enterprise Institute | 美國企業研究所（智庫） |

判定圖例：✅ 對得上／⚠️ 方向對、細節或口徑偏／❌ 錯／⚪ 未核或觀點。

---

## S_1 他說 vs 我方實測：Lutnick 聽證與盤面

| # | 誰說 | 他說 | 我方實測 | 判定 |
|---|---|---|---|---|
| L1 | Warren（片段） | CBS：國務院半年前示警「系統性、產業規模」轉運網，18 個月至少 $12 億流入中國，商務部沒動作 | CBS 12-16：2026-06 的六頁電報，$12 億只是有紀錄的案例；送 12 家給商務部，一家都沒處理（消息人士） | ✅ |
| L2 | Lutnick（片段） | 那其實就是 BIS 的報告，還促成起訴 | 電報由美國在台協會的國務院官員撰寫，「部分」引用商務部駐亞洲管制官的報告；商務部稱六案共 18 人被控 | ⚠️ |
| L3 | Chamath | NVDA 一發現就停賣，商務部也同時把它列黑名單；公開與私人名單基本相同 | NVDA 內部名單 2025-06；商務部列 Megaspeed 是 2026-11-23。Kennedy、Britt 都當場否定兩份名單等同 | ❌ |
| L4 | Sacks | Lutnick 講完，參議員沒有任何追問、無法反駁 | Kennedy「你在傷害總統」、Van Hollen 指他擋下規則留缺口、Britt 指空窗期約 $20 億設備流入；Scott 說會再送書面追問 | ❌ |
| L5 | Lutnick（片段） | 上任後沒和兒子談過商務部的事；之前談生意很正常 | CNBC、ABC 有此證詞；Vanity Fair 的簡訊是提名後、確認前，CNBC 未獨立驗證 | ✅（證詞內容；真偽 ⚪） |
| L6 | 推定 Sacks | 今天 NVDA 近 +12%、Nasdaq 逾 +4%、S&P 逾 +3% | +11.75%／+4.14%／+3.19% | ✅ |
| L7 | 推定 Sacks | 這是「Lutnick 行情」 | 聽證中 NVDA 確實上漲；但 SOX 同日 +8.65%，且 12-16 已先漲 5.99%，無法拆出聽證貢獻 | ⚪（歸因） |
| L8 | Chamath | 先前跌掉約 $3 兆；NVDA 若沒有超額獲利，股價會回到 9、10 月 | NVDA 單獨就約 $2.88 兆（收盤 10-06 → 12-15）；回到高點是條件式觀點 | ✅（金額）／⚪ |

---

## S_2 他說 vs 我方實測：出口管制

| # | 誰說 | 他說 | 我方實測 | 判定 |
|---|---|---|---|---|
| E1 | Sacks 轉述 Lutnick | 拜登政府讓 H800、H20 無限量賣中國 | H800 起初可賣，但拜登的 BIS 在 2023-11 就納管；H20 到 2025-04 才被要求許可。節目沒提川普政府 2025-08 放行 H20、2026-01 起逐案審 H200 | ⚠️ |
| E2 | Sacks | 川普政府堵上遠端存取漏洞，拜登沒做 | BIS 規則 2026-11-19 才生效 ✅；但拜登 2025-01 的規則本來就要處理，是本屆商務部宣布不執行，中間空了約 18 個月 | ⚠️ |
| E3 | Sacks | CBS 稱 NVDA 2020 年為規避管制簽密約，但管制 2022 年才開始 | 管制始於 2022-10 ✅；CBS 寫的是收購 Mellanox 的附帶條件，規避是後來中國業者的用法 | ❌（誤述 CBS） |
| E4 | Sacks | 伊朗衛星案只用 16 顆 A800，是合法晶片，應是電腦視覺應用 | 16 顆、訓練 150 天、衛星影像模型 ✅；A800 在 2023-11 前合法，但這批何時購買不明 | ⚠️ |
| E5 | Sacks | Raimondo 2024-12 對 WSJ 說擋中國是「fool's errand」、管制是減速丘 | 二手多家一致；她同時主張 CHIPS 法投資比管制更重要 | ✅ |
| E6 | Sacks | AEI 的 Fedasiuk（支持管制）說優勢只有兩三年，華為 2030 年完全自給 | 他的 4 月報告（抽文字搜尋）與 7 月評論都沒有這兩個數字；可能出自別處 | ⚪（未查到） |
| E7 | Friedberg | 中國晶片很快追上，管制等到有效時已無意義 | CFR（McGuire，支持管制）估差距在擴大：現在約 5 倍，2027 下半年約 17 倍；華為產出的算力到 2027 年約當 NVDA 的 1～2% | ⚪（預測，有反證） |
| E8 | Friedberg | 一埃 X 光可掃出整顆晶片的 3D 模型，照著做 | 前卡已核：目前限週期性奈米結構，不能重建整顆商用晶片 | ❌（能力被誇大） |
| E9 | Sacks | Warren 在 CFR 說要用領先換時間、放慢速度 | 她說管制「像煞車」「讓競賽慢下來」、爭取安全時間 ✅；同場也要推三個兩黨法案 | ✅ |
| E10 | 講者不明 | 期中選舉 41 個資料中心專案有 40 個被取消 | 是 41 項地方公投中 40 項選擇限制；專案另計，到 8 月初逾 145 個延後或取消（S&P） | ❌ |

---

## S_3 他說 vs 我方實測：AI 能力與支出

| # | 誰說 | 他說 | 我方實測 | 判定 |
|---|---|---|---|---|
| A1 | Chamath | Anthropic 圖表：3 月全公司 5,300 人 31 天的工作，10 月 3.8 小時就能重做 | Anthropic 的 RSI 頁、研發進度頁、就業報告都沒有；他說圖是「換過視覺格式」 | ⚪（未查到） |
| A2 | Chamath、Friedberg | 這就是 RSI，已經不受人控制地自己跑 | Anthropic 原文：「We are not there yet, and recursive self-improvement is not inevitable」；8 月 Claude 主導的研發占 26%，完全自主為零 | ❌ |
| A3 | Chamath | 軟體變強會削弱硬體差異，記憶體與 AI 晶片股要嘛回高點、要嘛吐回漲幅 | 二選一框架，無數據。可核的事實方向相反：代理工時 8 月已是人類 6 倍，用的是更多算力 | ⚪（推論） |
| A4 | 推定 Jason | 微軟每名員工營收 40～50 萬，往 200 萬走 | 約 $3,464 億 ÷ 22.3 萬人＝約 $155 萬 | ❌ |
| A5 | 多人 | 失業率 4.1～4.2%，接近 50～60 年低點；初領失業金 60 年新低 | 11 月失業率 4.0%，2023-04 是 3.4%；初領 18.1 萬為 1969 年以來最低 ✅（兩項沿用前卡 FRED） | ⚠️ |
| A6 | Jason | 紐約市議會今天通過配送保護法；Amazon 稱會停止在市內營運、每件貴 $5 | 12-17 排定表決 ✅，只找到一則稱已通過、無票數；Amazon 原話是「迫使考慮」遷出，漲幅是「最多」$5 | ⚠️ |

---

## S_4 他說 vs 我方實測：巴菲特與 BRK

| # | 誰說 | 他說 | 我方實測 | 判定 |
|---|---|---|---|---|
| B1 | Sacks、節目標題 | 遺囑是外洩的，可能他自己放出 | 12-11 在 Douglas County 法院歸檔，之後由一家律所貼上網；他 12-01 過世，享年 96 歲 | ❌ |
| B2 | Jason | 財產 $1,600 億；妻子 1 億、三名子女各 2,000 萬、九名孫輩各 50 萬、助理 300 萬、前財務長 200 萬 | 全部對得上；妻子的 1 億是信託，另有房產；另設 $2,000 萬家族醫療基金 | ✅ |
| B3 | Jason | 所有 Berkshire 員工滿半年至少拿 10 萬 | 只限奧馬哈總部員工 | ⚠️ |
| B4 | 講者不明 | 子女要在 2034 年前捐完，三人須一致同意 | 2034-12-31 ✅（Trefis；另有「十年」說法）；一致同意這點本次未查到 | ✅／⚪ |
| B5 | 推定 Sacks | 八年捐完，一年約 200 億 | $1,570 億平均約 $197 億／年；BRK 2026 前九月回購 $138 億 | ✅ |
| B6 | 我方補充 | 節目沒談對股價的影響 | BRK-B 11-30 574.12 → 12-18 576.17，幾乎持平 | — |

---

## S_5 政策預告 vs 遊說立場

| 類別 | 內容 | 狀態 |
|---|---|---|
| 已生效 | BIS 遠端存取規則；巴西、印尼、馬來西亞、新加坡、泰國列為轉運風險國 | 11-19 生效；01-18 意見截止；約 02-17 既有資料中心期限 |
| 已排程 | 銀行委員會要 NVDA 董事、Teter、Kessler 作證，也要找 Bessent、Greer | 01-29 前；不來就設法強制 |
| 官員表態，無細節 | Lutnick：要更好的規則、對失職公司重罰；預期 Alice Huang 與 Kang Wei 被起訴 | 司法部長 Blanche 已與起訴說法保持距離 |
| 立法推動 | Warren：禁售先進晶片、禁售設備、晶片追蹤三法案 | 未通過；她將任委員會主席並列為優先 |
| 節目遊說 | Sacks：不立法好過壞立法、管制不是萬靈丹；Friedberg：國會藉恐慌集權；Chamath：擋開源只會讓生意外移 | 立場，不是政策訊號 |

對半導體的含意（我方整理，非建議）：短期風險在海外雲與東南亞通路，而不是美國境內需求；明年初的日期比 12-17 聽證更接近實際規則。四人之間也不一致：Friedberg 說管制不重要，Sacks 說短期重要。

---

升級候選：無（聽證與規則日期屬事件；查得的事實未經我方數據驗證為常青規則）。
