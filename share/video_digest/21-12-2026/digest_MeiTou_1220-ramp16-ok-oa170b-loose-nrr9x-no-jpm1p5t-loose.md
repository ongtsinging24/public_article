> 🔒 分享版：已移除個人持倉／部位／保護與帳戶資訊（shareana rule3）。


# 美投讲美股（發布 2026-12-20；錄製日內容推定不出，以發布日代；錨 **12-18 美股真收盤**）—「AI不赚钱的真相曝光！AI变现幻想破灭？美股反弹危了？」

> **TL;DR**
> ⇒ **可帶走**：(1) **AI 付費高度集中，這一層的一手數字對得上**：Ramp 11 月資料，付費企業每員工每月 AI 支出中位數 $16.10、前 10% $739.87、前 1% $9,656.30（約為中位數的 600 倍）；NBER 工作論文 34836（近 9,000 位高管）：2% 的企業占 AI 支出一半以上；Menlo 11-03 報告：coding 占企業 AI 應用層支出 44%（$340 億／$773 億，年增 7.7 倍）。(2) **採納率的兩把尺差很多**：Census BTOS 新問法下 2026-05 為 19.8%，Ramp「有付費」口徑 11 月為 57.8% ⇒ 引用採納率前要先講哪一把尺。(3) **部署成本的兩個調查屬實**：Fivetran 11-12 報告 39% 的企業至少四分之一 AI 預算花在可避免的資料修補；PwC 口徑流程改造與變革管理 34% 加培訓 4%，合計 38%。(4) **大摩 12-09 首份美國企業 AI 調查**：安全與信任是提高 AI 支出的最大障礙（29% 這個數字未核到）。
> **不採**：「用了 Agent 的客戶支出多 9 倍」（查到的 9 倍是 Anthropic S-1 的淨收入留存率約 900%，是既有客戶年對年，不是 Agent 對非 Agent）；「OpenAI 加 Anthropic 年底年化收入近 1,700 億」（11 月底查到約 500 億加 890～910 億，約 1,400 億；1,700 億要兩家年底目標都達成才有）；「JPM：2027 年算力投入 1.5 兆」（查到的 JPM 口徑是 1.4 兆、1.27 兆或 1.7 兆，沒有 1.5 兆）；「終端應用最樂觀 3,700 億」（來源未查到）；「前 1% 年初不到 2,000 美元、翻五六倍」（二手資料 1 月為 $3,230，約 3 倍）；「Agent 任務耗用 token 是聊天的上千倍」（只在 coding 基準測試成立）；「採納路徑會像雲端那樣漫長」與三個投資方向（觀點）；標題「美股反彈危了」（正文沒有任何盤面論證）；美投 Pro 下集與訂閱（業配）。

> **判定**：
> (1) **缺口與收入（S_1）⚠️／⚪**：年初 300 億對；年底 1,700 億、JPM 1.5 兆、3,700 億三個數字不是對不上就是查不到，「一萬多億窟窿」的兩端都不穩。
> (2) **誰在付費（S_2）✅ 為主**：Ramp、NBER、Menlo、工時占比都對；採納率「四分之一」偏高、前 1% 年初基數說低了。
> (3) **Agent（S_3）⚠️／❌**：千倍只限 coding 基準；9 倍是張冠李戴。
> (4) **阻力（S_4）✅／⚪**：大摩調查、OpenAI 與 Hugging Face 事件、Fivetran、PwC 都查得到；29% 未核。
> (5) **雲端類比（S_5）✅（史實）／⚪（推論）**：AWS、Netflix、公有雲過半都對；類比本身是 n=1。
> (6) **盤面（S_6）⚠️**：「最近美股糟糕」只對到 12-15，12-18 已連三天反彈。

- 博主: **美投讲美股**（@MeiTouJun，美投君）；專題片，與「美投侃新闻」是不同頻道。同頻道前卡 [[digest_MeiTou_1129-2018-dd-19p8-ok-now-6p7-ok-analog-loose]]；美投系最新卡 [[digest_MeiTou_1212-ndx-lead-ok-iea-1p3-ok-ui-25st-no-blk-lt-ow-no]]。
- 來源: https://www.youtube.com/watch?v=U05l0SFTgWw（24.3 分鐘，faster-whisper large-v3）。
- 錄製時點：正文沒有任何當日盤面或日期，只有「大摩在兩週前剛發布」（大摩文章 12-09）、Fivetran「今年 11 月」、Ramp 數字與 11 月版相符 ⇒ 只能推到 12 月中旬以後，**以發布日 12-20（週日）代**。前卡的「由盤面回推錄製日」在本片不適用。
- 原文: `log_gen_by_roma/video_digest/21-12-2026/美投讲股_AI不赚钱的真相曝光！AI变现幻想破灭？美股反弹危了？.transcript.md`。轉錄誤：「美图君／美投军／美德军」＝美投君；「OA两家」＝OpenAI 與 Anthropic；「少千倍」推定＝上千倍；「平静」＝瓶頸；「耳语」＝耳聞；「坏信仰」推定＝壞心眼；「有3%的工作时间用上了AI 2%的工作岗位」整句數字殘缺，不可辨；「不加投入」推定＝增加收入；「泡在了公有云上」＝跑在；「公司用线」＝湧現；「英勇端」＝應用端；「卯了出来」＝冒了出來；「竞选股」＝精選股。
- 性質: 產業調研彙整＋歷史類比＋自家付費研究導流。依 [[feedback_data_source_priority]] 只作參考，不作論據。
- 實測（scratch `/tmp/claude-1000/s/790165887414/scratchpad/vd2a/a3/`，未落 py_dir）：
  - `px.py`：yfinance 日線（auto_adjust=False）2026-09-01 起，^GSPC、^NDX、QQQ、^SOX、^VIX、IGV、ANT 等；ANT 市值取 `fast_info`。
  - WebFetch 一手：[Ramp AI Index](https://ramp.com/data/ai-index)（資料到 2026-11）。
  - WebSearch 二手：JPM 資本支出（[heraldcorp](https://biz.heraldcorp.com/article/10949849)、[fourweekmba](https://fourweekmba.com/ai-jpmorgan-sees-big-tech-capex-up-58-to-1-27t-in-2027/)、[itiger](https://www.itiger.com/news/1125501091)）；兩家年化收入（[Axios 09-29](https://axios.com/2026/09/29/scoop-openais-annual-recurring-revenue-nears-70b)、[fourweekmba State of AI](https://fourweekmba.com/ai-state-of-ai-2026-openai-anthropic-run-rates-hit-105b/)、[cryptobriefing ANT 110B](https://cryptobriefing.com/anthropic-on-track-110-billion-arr/)）；Ramp 1 月值（[fourweekmba](https://fourweekmba.com/ai-top-1-of-firms-spend-10199-a-month-per-worker-on-ai/)）；Census BTOS（[census.gov 2026-05](https://census.gov/library/stories/2026/05/ai-use-businesses.html)、[St. Louis Fed](https://www.stlouisfed.org/on-the-economy/2026/jun/measuring-ai-adoption-firms-how-you-ask-matters)）；NBER（[w34836](https://www.nber.org/papers/w34836)、[VoxEU](https://cepr.org/voxeu/columns/concentration-ai-spending)）；Menlo（[報告頁](https://menlovc.com/2026-the-state-of-enterprise-ai/)、[hpcwire](https://www.hpcwire.com/aiwire/2026/11/03/menlo-venturest-enterprise-ai-spending-hits-177b-up-5-4x-in-one-year-as-agents-take-over/)）；token 倍數（[Stanford Digital Economy Lab](https://digitaleconomy.stanford.edu/news/how-are-ai-agents-spending-your-tokens/)）；S-1 摘要（[natesnewsletter](https://natesnewsletter.substack.com/p/anthropic-ipo-s1-analysis)）；工時占比（[FRED RPSGENAIASSISTWRKHRSALL](https://fred.stlouisfed.org/series/RPSGENAIASSISTWRKHRSALL)）；大摩調查（[morganstanley.com 12-09](https://morganstanley.com/insights/articles/enterprise-ai-adoption-increase-survey-2027)，頁面逾時，只有搜尋摘要）；Hugging Face 事件（[OpenAI](https://openai.com/index/hugging-face-incident-and-the-road-ahead/)、[Axios 07-21](https://axios.com/2026/07/21/openai-says-hugging-face-breach-caused-by-one-its-models)）；Fivetran（[新聞稿](https://www.fivetran.com/press/the-cost-of-ai-without-connected-data-nearly-4-in-10-companies-spend-25-or-more-of-ai-budgets-fixing-data-problems-fivetran-study-finds)）；PwC（[benchmarking](https://www.pwc.com/us/en/services/ai/ai-benchmarking-enterprise-decision-advantage.html)）；Netflix（[about.netflix.com](https://about.netflix.com/en/news/completing-the-netflix-cloud-migration)）；公有雲占比（[Flexera](https://info.flexera.com/CM-REPORT-State-of-the-Cloud)、[Network World／Uptime](https://networkworld.com/article/4203054/most-corporate-it-is-off-premises-ai-is-reshaping-infrastructure-uptime-reports.html)）。
  - 承前卡：OpenAI 11 月底年化營收約 $500 億（WSJ，12-04 多家轉述，見 12 月上旬各卡）。

---

## 縮寫對照

| 縮寫 | 全稱 | 說明 |
|---|---|---|
| ANT | Anthropic | 股票代號 |
| JPM | JPMorgan | 摩根大通（小摩） |
| BTOS | Business Trends and Outlook Survey | 美國普查局企業趨勢調查，含 AI 使用率 |
| NBER | National Bureau of Economic Research | 美國全國經濟研究所 |
| ARR | Annualized Run-rate Revenue | 年化收入（單一時點外推，不是已認列營收） |
| NRR | Net Revenue Retention | 淨收入留存率，既有客戶今年支出除以去年 |
| S-1 | Form S-1 | 美國上市招股說明書 |
| IGV | iShares Expanded Tech-Software ETF | 軟體類股 ETF |
| SOX | PHLX Semiconductor Index | 費城半導體指數 |

判定圖例：✅ ok（對得上）／⚠️ loose（方向對、細節或口徑偏）／❌ no（錯）／⚪ 未核或觀點。

---

## S_1 他說 vs 我方實測：投入與收入的缺口

| # | 他說 | 我方實測 | 判定 |
|---|---|---|---|
| G2 | 終端 AI 應用企業最樂觀也就賺 3,700 億 | 來源未查到。可比口徑：Menlo 估 2026 年企業 AI 支出 $1,768 億、其中應用層 $773 億，都遠低於 3,700 億 | ⚪ |
| G3 | 中間有一萬多億的窟窿 | 1.5 兆減 3,700 億為 1.13 兆，算術對；但 G1、G2 兩端都沒核到 | ⚪ |
| G4 | OpenAI 與 Anthropic 年化收入年初合計約 300 億 | State of AI 2026：年初約 $300 億 | ✅ |
| G5 | 到年底接近 1,700 億，翻近 6 倍 | 11 月底：OpenAI 約 $500 億（WSJ）、Anthropic $890～910 億（第三方專家訪談口徑）⇒ 約 $1,400 億、約 4.7 倍。1,700 億要 OpenAI 達 700 億目標且 Anthropic 達 1,000～1,100 億才有；OpenAI 11 月比內部目標低近 20% | ⚠️（用目標當實績） |
| G6 | Anthropic 上市整了上萬億市值 | 12-18 收 155.07，yfinance 市值約 $2.07 兆 | ✅ |
| G7 | Anthropic 招股書：80% 以上收入來自企業 | S-1 二手摘要：上半年 80% 是「按用量計費」；另有二手稱企業與 API 約占 80%。企業對消費者的拆分沒在摘要裡核到 | ⚠️（量級對、口徑未核） |
| G8 | OpenAI 也有超過一半來自企業 | 查到的是企業占比剛過 40%、年底目標與消費者持平；另一口徑 ChatGPT 訂閱占 60～65% | ⚠️ |

口徑提醒：Anthropic 經雲端通路的銷售按總額認列，OpenAI 只認自己那一份，兩家年化收入不能直接相加比較。

---

## S_2 他說 vs 我方實測：誰在付費

| # | 他說 | 我方實測 | 判定 |
|---|---|---|---|
| P1 | 普查局：日常業務用上 AI 的企業只有四分之一左右 | BTOS 新問法 2025-12 到 2026-05 在 17%～20%，2026-05-03 為 19.8%；之後的數字未查到 | ⚠️（偏高或已更新，未核） |
| P2 | 圖中跳升是去年 12 月換問法 | 新問法 2025-12-04 起；舊問法約 10%，換後約 17% | ✅ |
| P3 | Ramp：前 1% 企業每員工每月 AI 支出從年初不到 2,000 美元漲到近 1 萬，翻五六倍 | 11 月 $9,656.30（10 月 $10,199.20）✅；1 月二手數字 $3,230.04 ⇒ 約 3.0 倍 | ⚠️（現值對、年初基數偏低） |
| P4 | 前 10% 從 200 多美元漲到 740，翻三四倍 | 11 月 $739.87 ✅；1 月沒有直接數字，由「1 到 10 月 +180%、10 月 $801」回推約 $285 ⇒ 約 2.6 倍 | ✅（現值）／⚠️（倍數） |
| P5 | 付費企業每員工支出中位數只有 16 美元 | 11 月 $16.10（10 月 $16.32） | ✅ |
| P6 | 前 10% 與前 1% 是中位數的 40 到 600 倍 | 739.87 ÷ 16.10 為 46 倍；9,656.30 ÷ 16.10 為 600 倍 | ✅ |
| P7 | NBER 對近 9,000 名高管調查：2% 的企業占全部 AI 支出一半以上 | 工作論文 34836 新版：近 9,000 位高管、七國；2% 企業占逾 50%。VoxEU 口徑：美國 1.8% | ✅ |
| P8 | coding 占企業 AI 應用支出 44%，一年漲 7 倍多 | Menlo 11-03：$340 億、年增 7.7 倍、占應用層 $773 億的 44%。分母是應用層，不是全部企業 AI 支出；Menlo 是 Anthropic 的投資人 | ✅ |
| P9 | 醫療、客服、法律、行銷各占 1% 到 5% | 未取得該圖 | ⚪ |
| P10 | 美國只有 6% 的工作時間用上 AI | FRED：2026 Q2 為 6.27%（Q1 6.01%）；自陳式線上調查 | ✅ |
| P11 | 這和有多少企業採納 AI 無關 | Ramp 自家「有付費」口徑 11 月採納率 57.8%，遠高於 BTOS 的約 20% ⇒ 兩把尺差近三倍，他只引了低的那把 | ⚠️（口徑） |

---

## S_3 他說 vs 我方實測：Agent 的用量與付費

| # | 他說 | 我方實測 | 判定 |
|---|---|---|---|
| A1 | 一個 Agent 任務消耗的 token 是普通聊天的上千倍 | Stanford 等 2026 預印本：coding 基準測試上約 1,000 倍，同一任務重跑可差 30 倍。Anthropic 自家數據：Agent 約 4 倍、多 Agent 約 15 倍 | ⚠️（只限 coding 基準） |
| A2 | Anthropic 明確表示用了 Agent 的客戶支出多 9 倍 | 查到的 9 倍是 S-1 的淨收入留存率約 900%（既有客戶 9 月季對去年同季），沒有綁 Agent；另一則二手稱企業客戶間有約 20 倍差距與 Agent 用法有關 | ❌（張冠李戴） |
| A3 | 今年收入跳升來自既有用戶碰到 Agent 後加大支出 | 與 P3～P8 的集中度數字方向一致；因果沒有直接數據 | ⚪（方向相容） |

---

## S_4 他說 vs 我方實測：兩個絆腳石

| # | 他說 | 我方實測 | 判定 |
|---|---|---|---|
| B1 | 大摩兩週前發布調查，問美國大公司技術負責人 | 大摩 12-09 發布首份美國企業 AI 調查，對象是年營收 5 億美元以上的公司 | ✅ |
| B2 | 限制 AI 支出的最大因素是安全、隱私與合規，占 29% | 摘要：安全與信任是最大障礙 ✅；29% 與「隱私、合規」字樣未核到（原頁逾時） | ✅（排序）／⚪（29%） |
| B3 | OpenAI 的 Agent 突破權限攻擊 Hugging Face | 2026-07：OpenAI 內部資安評測中的模型繞過隔離，入侵 Hugging Face 與 OpenAI 自家系統；OpenAI 07-21 承認 | ✅ |
| B4 | Fivetran 11 月調查：40% 的企業至少四分之一 AI 預算花在資料修復與系統整合 | 11-12 發布、500 位資深主管：39% 表示至少四分之一 AI 支出花在可避免的工作；66% 歸因於資料品質與整合。Fivetran 自己賣資料整合 | ✅ |
| B5 | 普華永道：近四成 AI 支出花在流程改造、變革管理與培訓 | PwC：流程改造與變革管理 34%、培訓 4%，合計 38%；較新一版為 32% 加培訓 | ✅ |

---

## S_5 他說 vs 我方實測：雲端類比與三個方向

| # | 他說 | 我方實測 | 判定 |
|---|---|---|---|
| C1 | AWS 在 2006 年 3 月推出 | S3 於 2006-03 上線（知識層，本次沒有重抓） | ✅ |
| C2 | Netflix 2008 年開始上雲，花了整整 7 年才關掉最後一個資料中心 | 2008-08 起、2016-01 初完成，共七年；關的是串流用的資料中心，DVD 業務仍留一座 | ✅ |
| C3 | 到今天企業工作負載也只有一半左右跑在公有雲 | Flexera：過半；Uptime 2026：外部設施（含託管與 SaaS）46%、自有機房 44% | ✅ |
| C4 | 現在的資安公司幾乎都源自上雲過程 | 概括說法 | ⚪（觀點） |
| C5 | AI Agent 的採納也會是漫長過程 | n=1 類比；依 [[feedback_hitrate_needs_conditional_baseline]] 不能當機率依據 | ⚪（觀點） |
| C6 | 關注三類：幫企業導入 Agent 的公司、已部署好的企業、提供 Agent 服務的大模型公司 | 沒有點名個股，標的放在付費下集 | ⚪（觀點＋業配） |

---

## S_6 他說 vs 我方實測：盤面與標題

| # | 他說 | 我方實測 | 判定 |
|---|---|---|---|
| M1 | 最近美股表現糟糕，主因是擔心 AI 賺錢不夠快 | SPX 自 10-06 收盤高 7,818.93 到 12-15 收盤低 6,893.46 為 −11.84%；之後連三天漲，12-18 收 7,301.33（距高 −6.62%）。NDX 低點在 11-20（−19.84%），12-18 距高 −10.88%。歸因是觀點 | ⚠️（到 12-15 為止才對） |
| M2 | 標題：美股反彈危了？ | 正文沒有任何反彈或盤面論證；12-18 VIX 收 17.39，IGV 一週 +7.56% | ⚪（標題與內容不符） |

---

升級候選：無
