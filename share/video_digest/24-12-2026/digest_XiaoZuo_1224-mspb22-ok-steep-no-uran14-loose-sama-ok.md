> 🔒 分享版：已移除個人持倉／部位／保護與帳戶資訊（shareana rule3）。

<!-- short_topic: 1224-mspb22-ok-steep-no-uran14-loose-sama-ok -->

# 小左第一视角（發布 2026-12-24；錄製於美東 12-24 盤前；錨 **12-23 美股真收盤**）—「对冲基金年终大洗牌！2027美股配置方向：AI变现、松监管金融与实体扩散！奥特曼急踩刹车：主动放缓研发呼吁给AI设智能上限！」

> **TL;DR**
> **不採**：「銀行受惠於曲線陡峭化」（十年減兩年由年初 0.72 縮到 12-23 的 0.17 個百分點，今年是變平）；「2026 年長期油價上漲約 14%」（應是鈾價的轉錄錯；WTI 今年 +41.6%）；「一季度大概是升息最後窗口、通膨穩步回落」（預測；11 月核心 PCE 年增 3.41%，比 10 月的 3.32% 高）；「2027 年的流動性靠 eSLR 改革」當成新利多（最終規則 2025-11-25 已定案、2026-04-01 已生效）；美國銀行股多空比 1.86、製藥 2.59、電氣設備 1.02、資本市場 1.38、印度占 2.0%、天然氣基建 1.5% 降到近 0、最強 20 個 AI 主題未獲追捧（都沒查到出處）；標普 2027／2028 年 EPS 424.7／490.9（彭博口徑未查到，FactSet 同期 427.70）；「2027 最像 2019 與 1998–1999」（類比，沒有量化）；「空頭繼續下行的機率更高」「勝率都是 50%」「牛市機率降低」與全部趨勢線畫法（無樣本的觀點）；拿低倉位推論 1 月會重新加槓桿（報告只列為懸念，不是預測）；會員導流（業配）。

> **判定**：
> (2) **2027 配置（S_2、S_3）⚠️**：原始研報沒有查到。盈利數字量級對；「陡峭化」與價格事實相反；三條主線中只有網路安全有明顯的相對強度。
> (3) **Altman 與監管（S_4）✅**：發文、白宮備忘錄、四家公司的立場大多對得上二手；市場影響是推論。
> (4) **個股與盤面（S_5）✅／⚪**：K 線描述大多對，LULU 說反；操作建議是觀點。

- 博主: **小左第一视角**（@小左第一视角）。前卡 [[digest_XiaoZuo_1222-nomura-na-banklag-ok-pce38-ok-semi39-loose]]（野村 2027 情境、年終金融盤點、12-22 盤面）。
- 來源: https://www.youtube.com/watch?v=PLZLHXnWuqQ（38.5 分鐘，faster-whisper large-v3/cuda）。
- 錄製時點：開場「今天是12月24日星期四」；技術面段說「歐洲早期時段」「今天提前收盤」「美國稀土昨天衝高回落、今天盤前又大幅跳空往下砸」。美股盤前 04:00 ET 才開始，逐字稿檔 21:34 台北落地 ⇒ **美東 12-24 盤前，約 04:00 到 08:30 ET 之間（台北 17:00 到 21:30）**。他口中的「昨天」是 12-23，錨用 **12-23 真收盤**。
- 原文: `log_gen_by_roma/video_digest/24-12-2026/` 內檔名以「小左_美股 对冲基金年终大洗牌」開頭的 `.transcript.md`。轉錄誤：「報仓」推定＝爆倉；「在数据中金」推定＝在數據中心；「長期油價上漲約14%」推定＝長期**鈾**價；「因位追高」＝因未追高；「通财基金」推定＝通才型基金；「電氣設備多頭比近1.02除2%分位」的「除」＝處；「美国国房股」推定＝國防股；「標普白」＝標普 500；「Delta-G 放緩」推定＝增速的變化放緩；「宏观毛」＝宏觀貝塔；「12月委员会」＝12 月 FOMC；「2016年美債發行」推定＝2026 年；「ESLR」＝eSLR；「巴塞尔3风险资本新三项」推定＝Basel III 風險資本新規；「估值初清」＝估值出清；「智能上线／能力上线」＝上限；「救法够用」＝舊法夠用；「AI披露／OpenAI」＝他披露 OpenAI；「纳指吸货」＝納指期貨；「公投」推定＝空頭；「零零连泡沫」＝2000 年泡沫；「天空」＝跳空；「碌碌」＝LULU；技術面段的「SPX」推定＝SPCX（片名列 SPCX，前後文是個股）；「MRA」推定＝MRNA；「Valentine」＝Palantir；「吃汤」不可辨；「阿飞」「小迪」「阿光」不可辨，不推定。多句重複三到五次是轉錄雜訊。
- 實測（scratch `/tmp/claude-1000/s/427077586077/scratchpad/vd2a/a02/`，未落 py_dir；取數時間 **台北 12-24 深夜**）：
  - 共用價格錨 `anchor.csv`；`px.py`／`rel.py`／`q.py`：yfinance 日線（auto_adjust=False，**不含息**），區間報酬一律算到 12-23 真收盤；`pre.py`：盤前 5 分 K 與 EPS 共識。
  - FRED CSV：`T10Y2Y`、`DGS2`、`DGS10`、`PCEPI`、`PCEPILFE`、`BAMLH0A0HYM2`、`BAMLC0A0CM`、`DFEDTARU`。
  - 對沖基金（二手）：[KuCoin 轉 MarsBit 12-24](https://www.kucoin.com/news/flash/morgan-stanley-report-global-hedge-funds-post-2-2-average-return-in-2026-ai-chip-exposure-plummets-80)、[KuCoin 轉 ChainCatcher 12-24](https://www.kucoin.com/news/flash/morgan-stanley-hedge-funds-average-return-at-2-2-amid-sharp-exposure-reduction)、[ZeroHedge 12-21 高盛年終信（付費牆，只讀到開頭）](https://www.zerohedge.com/markets/36-12-goldmans-hedge-fund-year-review-tale-two-halves-and-one-ai-factor-no-risk-model-saw)。[富途英文稿](https://news.futunn.com/en/post/1008191515/morgan-stanley-s-annual-hedge-fund-report-industry-average-returns)只看到標題；Longbridge、alpha-maven 擋抓取。
  - Altman 與監管（二手）：[Altman X 原文（擋抓取，只讀到搜尋結果的開頭段）](https://x.com/sama/status/2135841878721589325)、[Inven Global](https://www.invenglobal.com/articles/30428/sam-altman-wants-a-federal-agency-that-could-cap-how-smart-ai-gets)、[OfficeChai](https://officechai.com/ai/in-urgent-moment-for-ai-sam-altman-calls-for-federal-ai-agency-that-would-cap-how-smart-ai-can-be-relative-to-people/)、[investingLive 12-23](https://investinglive.com/stocks/altman-says-openai-has-slowed-its-ai-progress-wants-us-agency-to-cap-how-smart-ai-gets/)、[Let's Data Science 12-22 四家公司立場](https://letsdatascience.com/news/ai-giants-propose-us-safety-testing-rules-before-democrats-t-c3d5edb6)、[ITV 12-22 白宮備忘錄](https://www.itv.com/news/2026-12-22/ai-guardrails-already-exist-trump-task-force-says-in-new-memo)。
  - 金融監管與盈利：[Mayer Brown 12 月 Basel 定案](https://www.mayerbrown.com/en/insights/publications/2026/12/us-banking-regulators-finalize-reforms-to-capital-requirements)、[PwC eSLR](https://www.pwc.com/us/en/industries/financial-services/library/our-take/eslr-leverage-capital-reform-regulatory-update-dec-2025.html)、[FactSet 12-18](https://insight.factset.com/sp-500-cy-2027-earnings-preview-analysts-expect-earnings-growth-of-16.4)、[FactSet 2027 EPS 是否高估](https://insight.factset.com/are-industry-analysts-overestimating-sp-500-eps-for-2027)（只讀搜尋摘要）。
- ⏰ 價格錨：**12-23 美股真收盤**（yfinance，共用錨檔）：SPX 7,378.44（+0.82%）、NDX 27,865.04（+1.22%）、SOX 9,831.27（+1.75%）、DJI 50,106.46（+0.65%）、RUT 2,688.78（+0.44%）、VIX 15.68、QQQ 677.26、SPY 734.44；ANT 152.91、NVDA 140.81、SOXL 40.05、SPCX 154.91、KO 93.59、INTC 58.00、GOOG 285.50；KBE 57.02、KRE 61.01、XLF 55.52、IWM 266.77。12-24 美股是半日市，本卡取數時還沒收盤，不引用為收盤。SG 水位（as-of 12-23）與判讀以 [[Weekly_trading_plan]] S_11_56 為準。

---

## 縮寫對照

| 縮寫 | 全稱 | 說明 |
|---|---|---|
| 淨敞口／總槓桿 | net exposure／gross leverage | 多頭減空頭／多頭加空頭，相對於資產 |
| eSLR | enhanced Supplementary Leverage Ratio | 大型銀行的補充槓桿比率要求 |
| Basel III | Basel III Endgame | 銀行風險資本規則 |
| CET1／G-SIB | Common Equity Tier 1／Global Systemically Important Bank | 銀行核心資本／全球系統重要性銀行 |
| PCE | Personal Consumption Expenditures Price Index | 個人消費支出物價指數 |
| OAS | Option-Adjusted Spread | 選擇權調整後的信用利差 |
| FRED | Federal Reserve Economic Data | 聖路易聯準銀行資料庫 |
| KBE／KRE／XLF | 銀行／區域銀行／金融類股 ETF | KBE 為等權重取向，XLF 含保險、支付與波克夏 |
| IWM／RSP | 羅素 2000／標普 500 等權重 ETF | 看漲勢有沒有擴散到中小型與非權值股 |
| XLI／XLV／XLP／XLE | 工業／醫療／必需消費／能源 ETF | |
| GRID／NLR／URA／CIBR／IGV | 電網設備／核能／鈾礦／網路安全／軟體 ETF | |
| SOX／SOXX／SMH／SOXL | 費城半導體指數／兩檔半導體 ETF／三倍做多半導體 ETF | SOXL 每日重設槓桿 |
| ANT／SPCX／USAR | Anthropic／SpaceX／USA Rare Earth | 股票代號 |
| HW／CW／KGS／PW | Hedge Wall／Call Wall／Key Gamma Strike／Put Wall | SG 水位名稱 |

判定圖例：✅ ok（對得上）／⚠️ loose（方向對、細節或口徑偏）／❌ no（錯）／⚪ 未核或觀點。

---

## S_2 他說 vs 我方實測：2027 年盈利與流動性框架

| # | 他說 | 我方實測 | 判定 |
|---|---|---|---|
| E1 | 標普 500 在 2026 年以約 30% 的盈利增速收官 | FactSet 12-18 的文章標題為 2026 年 +34.4%；用他給的 424.7 與 +18.3% 反推 2026 年 EPS 約 359 | ⚠️（量級對，比 FactSet 低） |
| E2 | 彭博共識 2027／2028 年 EPS 為 424.7／490.9，增速 18.3%／15.6% | 彭博數字沒查到。FactSet 12 月初 2027 年 427.70，但增速只有 **16.4%**；差別在 2026 年基期。內部算術：490.9 ÷ 424.7 為 +15.6%，相符 | ⚪（出處）／✅（量級） |
| E3 | 市場沒有因高基數下修，遠期上修強於近端 | 沒核。FactSet 提醒：**扣掉 NVDA 與 MU，2027 年增速由 16.4% 降到 9.5%**；分析師在一年前的預估平均高估 5.9%，排除四個特殊年份後為 0.6% | ⚪ |
| E4 | 隨 12 月升息落地，流動性最緊的時刻已過；一季度大概是升息最後窗口 | 目標區間上緣 4.25%（FRED）。SG FN 12-24 AM 說 12-23 的 PCE 讓 1 月升息成為「a lock」。前卡 S_1 的 N7：到 2027 年 9 月定價累計約 61bp | ⚪（預測；1 月再升已近乎定價） |
| E5 | 一季度後能源基數消退，通膨穩步回落 | FRED 自算：11 月 PCE 年增 3.75%（10 月修正後 3.90%），**核心 3.41%（10 月 3.32%）還在升** ⇒ 目前回落的只有總體，核心沒有 | ⚪（預測；核心現況相反） |
| E6 | 中長端靠 eSLR 改革與 Basel III 新規釋放銀行信用派生空間 | eSLR 最終規則 2025-11-25 定案、2026-04-01 已生效，**不是 2027 年的新增項**。Basel III 12-10 定案（Fed 4 比 3 通過），**2028-01-01 生效、不得提前採用** | ⚠️（政策屬實，時點偏） |
| E7 | 鬆監管對銀行的規模 | 他沒給數字。Mayer Brown：CET1 要求的估計變化，G-SIB 合計約 −3.5%、第三四類控股公司約 −3.5%、較小銀行約 −7.9% ⇒ 紙面上受惠最多的是較小銀行 | ✅（補充） |
| E8 | 2027 年最接近 2019 年與 1998–1999 年 | 沒有量化相似度。附一個事實：2019 年 KBE +26.6%、KRE +24.5%、XLF +29.2%、IWM +23.7%，SPY +28.8%（不含息）⇒ **就算類比成立，2019 年銀行與小型股也沒有跑贏大盤** | ⚪（類比） |

---

## S_3 三條主線的價格檢查

區間報酬到 12-23 真收盤，不含息；括號內為減去 SPY 同期報酬後的百分點。

| 主線 | 代理 | 今年以來 | 06-30 起 | 11-20 起 | 12-15 起 | 讀法 |
|---|---|---|---|---|---|---|
| 基準 | SPY | +7.7% | −1.7% | +6.5% | +6.7% | |
| AI 變現 | IGV 軟體 | −2.0%（−9.7） | +14.3%（+16.0） | +13.0%（+6.5） | +7.2%（+0.6） | 下半年明顯轉強 |
| 資安剛需 | CIBR | +65.4%（+57.7） | +31.6%（+33.2） | +29.3%（+22.8） | +10.7%（+4.1） | 唯一每段都贏；12-23 收在年內最高 118.21，追價風險也最高 |
| 鬆監管金融 | XLF | +1.4%（−6.3） | +3.6%（+5.2） | +1.7%（−4.7） | +5.1%（−1.5） | 含保險與支付，不是純銀行 |
| 同上 | KBE 銀行 | −6.0%（−13.7） | −16.4%（−14.8） | −8.5%（−15.0） | +2.2%（−4.4） | 每段都輸 |
| 同上 | KRE 區域銀行 | −5.9%（−13.6） | −18.5%（−16.8） | −10.7%（−17.2） | +1.3%（−5.4） | 每段都輸，紙面受惠最多的一群反而最弱 |
| 實體擴散 | IWM | +8.4%（+0.7） | −11.2%（−9.6） | +4.0%（−2.5） | +4.0%（−2.7） | 沒有擴散到小型股 |
| 同上 | RSP 等權重 | +12.8%（+5.1） | +1.5%（+3.2） | +4.2%（−2.3） | +4.2%（−2.5） | 全年有擴散，近一個月收回 |
| 同上 | XLI 工業 | +8.7%（+1.0） | −9.0%（−7.3） | +7.8%（+1.3） | +5.9%（−0.8） | 與大盤接近 |
| 同上 | XLV 醫療 | +16.1%（+8.4） | +13.3%（+14.9） | +1.4%（−5.0） | +2.2%（−4.5） | 基金超配最多，最近落後 |
| 同上 | GRID 電網設備 | +4.9%（−2.8） | −16.3%（−14.7） | +10.3%（+3.9） | +7.2%（+0.5） | 走勢跟 AI 建設，不是防禦 |
| 對照 | SOXX | +42.6%（+34.9） | −33.0%（−31.3） | +16.0%（+9.5） | +11.5%（+4.8） | 下半年重挫後反彈 |

| # | 他說 | 我方實測 | 判定 |
|---|---|---|---|
| R1 | 科技主線看應用變現與網路安全剛需 | IGV、CIBR 11-20 以來都贏 SPY。只說明價格已反映，不證明 2027 年會續強 | ✅（價格現況）／⚪（展望） |
| R2 | 銀行業受益於資產負債表擴張與**曲線陡峭化**雙重機會 | FRED `T10Y2Y`：01-02 為 0.72、07-01 為 0.31、12-01 為 0.22、**12-23 為 0.17 個百分點** ⇒ 今年是變平。銀行淨利差的這個利多目前不存在，要等升息結束、短端下來才談得上 | ❌（現況相反） |
| R3 | 政策紅利向鬆監管金融釋放 | Basel 定案日 12-10 到 12-23：KBE −2.8%、KRE −4.3%、XLF +1.6%，SPY +4.4%。定案後銀行股沒有因此跑贏。信用面沒有惡化：高收益債 OAS 12-15 的 3.91% 到 12-22 為 3.58%，投資級 1.03% 到 0.97% | ⚠️（政策真、價格沒跟） |
| R4 | 增長廣度向實體製造與醫療延伸 | 11-20 以來 RSP、IWM、XLV 都輸 SPY，XLI 只贏 1.3 個百分點 | ⚠️（近期未發生） |

- 小結：前卡 [[digest_XiaoZuo_1222-nomura-na-banklag-ok-pce38-ok-semi39-loose]] S_1 的 N12 量到「銀行股明顯落後」，多一天資料後結論不變。上一集他轉述銀行落後是信貸收縮的警訊，這一集轉述銀行是 2027 年主線，兩份研報方向相反，他沒有交代。

---

## S_4 他說 vs 我方實測：Altman 放緩研發與 AI 監管

| # | 他說 | 我方實測（二手） | 判定 |
|---|---|---|---|
| A1 | Altman 長文開篇說模型在一些重要方面已比人聰明，需要聯邦政府關注 | X 貼文，12-23：「This is an urgent moment for AI. Models are now smarter than people in some important ways, and this is a qualitative shift that requires the attention of the federal government.」 | ✅ |
| A2 | OpenAI 已主動大幅放緩模型能力提升速度，集中解決安全問題 | 引句：「we have substantially slowed the rate of our capability improvement to focus on safety and security」。**放慢的是能力提升速度，不是停止研發**。他沒給幅度，也沒說怎麼衡量 | ✅ |
| A3 | 能否繼續推進，主要取決於對安全論證的信心 | 查到的報導只寫超過共同上限前要有安全論證，並包含對模型對齊與資料中心安全的信心；這一句的原文沒讀到 | ⚪ |
| A4 | 這次涉及研發環節，不只是推遲發布 | 引句指向能力提升速度，解讀合理。Inven Global 另寫 OpenAI 9 月曾暫停最強模型的訓練與評估；前卡 S_2 的 A3 有 EIM1 暫停使用 | ✅（解讀） |
| A5 | 五項原則：範圍只限少數前沿企業；統一能力上限、超過要安全論證；可檢查研發；全國統一框架；牽頭國際標準 | OfficeChai 列的五項：範圍窄、能力上限與安全論證（含檢查權）、相對人類的上限、聯邦優先於各州、國際標準。內容相同，分項方式不同；新創、開源與在前沿模型上做應用的公司不在範圍內 | ✅（分項略異） |
| A6 | 最終必須限制 AI 與人類的智能差距，限制可隨人類能力提升放寬 | 引句：「will have to place limits on how smart AI can be relative to people」「can go up over time as human capability increases」；目的是「to ensure that people stay in control of the future」 | ✅ |
| A7 | 片名：「呼吁给 AI 设智能上限」 | 屬實，但這是**未來由聯邦機構執行的提案**，沒有法案、沒有數值、沒有時程。與 OpenAI 12-15 聲明要求國會設新機構一致 | ✅（提案，非規定） |
| A8 | 發文前一天，白宮 AI 特別工作組發布法律備忘錄，認為現有法律已相當全面 | 12-22，19 頁，AP 等報導：盤點現行法律，沒有新增強制要求；同時請各機構評估是否更新或新增規則。「覆蓋超級智能模型」這個說法沒讀到原文 | ✅ |
| A9 | Microsoft 要求發布前強制安全測試 | 12-22 報導相符 | ✅ |
| A10 | Anthropic 執行長主張政府有權阻止不可接受風險的發布，並提議獨立審計人員進駐 | 相符：可阻止「present an unacceptable risk to the public」的發布、企業可申訴；審計人員提案來自 12-15 聲明 | ✅ |
| A11 | Google DeepMind 聯合創始人提出仿金融業監管局的自律組織 | Hassabis 提出，但那是 **7 月**的事，不是本週新聞 | ⚠️（時點） |
| A12 | 民主黨明年 1 月接管國會，巨頭搶在立法前爭規則主導權 | 報導標題同樣寫「Before Democrats Take Congress」 | ✅ |


---

## S_5 他說 vs 我方實測：盤面與個股（12-23 真收盤；盤前為 12-24）

| # | 他說 | 我方實測 | 判定 |
|---|---|---|---|
| M1 | 納指期貨微微波動，假期前窄幅或收小陽 | QQQ 盤前 06:00 ET 679.36（+0.3%）。12-24 收盤未出，不判結果 | ✅（盤前） |
| M2 | 中小盤微微震盪下行，空頭繼續下行的機率更高 | RUT 12-23 收 2,688.78（+0.44%），12-17 收 2,667.86 以來是橫盤；離 08-14 高點 −12.4%。機率沒有樣本 | ⚠️（近一週是橫盤）／⚪（機率） |
| M3 | 標普高波動、高分化，以區間思路做，不要有過長預期 | SPX 12-23 收 7,378.44。「區間」與我方同向：[[Weekly_trading_plan]] S_11_56_3 判讀到 12-31 在 7,300–7,400。但 VIX 只有 15.68，指數層級不是高波動；高波動在半導體 | ⚠️（分化對，指數波動低） |
| M4 | **ANT**：昨天漲上去、到阻力區；空頭只有兩根陰線；是「純炒作」，與輝達的真金白銀是兩回事 | 12-21 −4.2%、12-22 −7.2% 後，12-23 開 140.52、收 152.91（+10.9%），一天收回兩天跌幅的約 87%；收盤高點是 12-18 的 155.07。11-24 低點收 81.91 起 +86.7%。yfinance 共識：2026 年 EPS 0.43、2027 年 −0.42 ⇒ 確實沒有獲利支撐。SG（as-of 12-22）CW＝KGS 140，12-23 已收在上面 | ✅（K 線與缺獲利）／⚪（「純炒作」） |
| M5 | **半導體**（片名 SOXL）：大概率震盪；多頭上週進場，畫趨勢線做波段 | SOX 12-23 +1.75%，只收回 12-22 跌幅（−4.57%）的約 36%。SOXL 收 40.05（+5.0%），12-21 為 44.24；離 06-22 收盤高點 −86.7%，同期 SOXX −34.4% ⇒ **三倍槓桿在來回震盪裡的耗損很大，「震盪市」正好最不適合長抱 SOXL** | ✅（震盪）／⚪（操作） |
| M6 | **NVDA**：和半導體一樣，畫局部趨勢線做多 | 12-23 開 133.91、收 140.81（+4.4%），幾乎收回 12-22 的 −4.6%，比 12-21 收盤只低 0.4%；比 SOX 強。收上 KGS 140（[[Weekly_trading_plan]] S_11_55_1）。離 10-06 收盤高點 −41.1% | ✅（方向）／⚪（操作） |
| M7 | **美國稀土**：昨天衝高回落，今天盤前大幅跳空往下 | USAR 12-23 高 6.99、收 5.82（+4.3%），盤前 08:00 ET 5.27（−9.5%）；MP 12-23 高 45.39、收 40.08（−1.8%），盤前 −5.7%。背景是中美休戰延長、中國暫停稀土出口管制（[[Weekly_trading_plan]] S_11_55_2） | ✅ |
| M8 | LULU 不行，消費信心不足，稍貴的就不消費 | LULU 12-23 收 95.47，當天 **+4.1%**，12-15 起 +5.5%；全年 −54.1%。消費信心 12 月 92.2 屬實（[[digest_Rhino_1222-nv-aa-ok-cta7466-na-hh49-loose-amzn272-loose]]） | ⚠️（全年對，當天說反） |
| M9 | **SPCX**：複雜度高，選多就畫趨勢線；一小時圖多頭猶豫 | 12-23 高 159.90、收 154.91（+3.0%），由高點回落 3.1%，長上影符合「猶豫」 | ✅ |
| M10 | **INTC**：按震盪市做多，停損放下方；盤前又跳空低開 | 12-23 收 58.00（+2.0%）；盤前 08:00 ET 57.64（−0.6%），缺口很小。12-17 以來收在 56.87 到 59.20 之間，「不漲不跌」成立 | ✅（區間）／⚪（操作） |
| M11 | MRNA 今年不錯，現在 250 左右，上面是 500 左右，還差一倍 | 12-23 收 252.12，今年 +754.9%；收盤歷史高點 484.47（2021-08-09），還差 92% | ✅ |
| M12 | Palantir 突破；同是軟體，與 CrowdStrike、Microsoft 走勢完全不同 | PLTR 收 207.83，離 10-09 收盤高點 209.05 差 0.6%，**還沒突破**。11-20 起 PLTR +44.8%、CRWD +12.0%、MSFT −5.0% | ⚠️（接近前高，未突破）／✅（分化） |
| M13 | **KO**、蘋果、波克夏較穩 | 今年 KO +33.9%、AAPL +26.0%、BRK-B +16.5%，都贏 SPY +7.7%。但 KO 11-20 起 −3.5% | ✅（全年） |
| M14 | 甲骨文與奈飛率先走成熊市的樣子；甲骨文到通道線多頭賣出 | ORCL 今年 −39.6%、離高點 −52.5%；NFLX −30.9%、−39.9%。ORCL 12-23 收 117.82（−0.2%） | ✅ |
| M15 | **GOOG**：廣告業務受衝擊；區間震盪，又有多頭跑掉 | 12-23 收 285.50（−0.2%），貼著 HW 285；離 05-13 高點 −28.5%。廣告衝擊沒核 | ✅（K 線）／⚪（基本面） |
| M16 | 震盪市多空勝率都是 50%，應找盈虧比好的機會；市場走牛的機率降低 | 沒有樣本，依 [[feedback_hitrate_needs_conditional_baseline]] 不作機率依據 | ⚪（觀點） |


---

升級候選：無
