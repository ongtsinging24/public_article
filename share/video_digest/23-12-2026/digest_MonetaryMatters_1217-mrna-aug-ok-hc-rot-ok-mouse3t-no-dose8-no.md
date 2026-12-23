> 🔒 分享版：已移除個人持倉／部位／保護與帳戶資訊（shareana rule3）。

<!-- short_topic: 1217-mrna-aug-ok-hc-rot-ok-mouse3t-no-dose8-no -->

# Monetary Matters（主持人 Max，來賓 Dr. Jay Rao／Integral Health，**錄於美東 12-17（推定）**，發布 2026-12-22；錨 **12-17 美股真收盤**）—「The AI Biotech Bubble Is Forming (Here's What's Actually Real)」

> **TL;DR**
> ⇒ **可帶走**：(1) **「AI 跌的日子藥廠漲」有數據支持**：06-23～12-21 期間 SOX 單日跌 3% 以上共 29 天，醫療類股 ETF（XLV）當天有 62% 的日子收漲、平均 +0.78%，JNJ 有 72% 收漲、平均 +1.02%（XLV 全部交易日的上漲比率是 48%）；XLV 與 SOX 的日報酬相關係數是 −0.22。但這只對大型藥廠成立：生技 ETF（XBI）同樣那 29 天平均 −0.71%，與 SOX 相關 +0.38。(2) **醫療類股半年來的相對強勢屬實**：06-22 到 12-17，XLV +18.9%、SPY −3.2%；10-06（SPX 高點）到 12-17，XLV +6.4%、SPY −7.7%。但 XLV 高點在 11-04，到 12-17 已回落 6.3%，同期 SPY −6.2%，防禦效果在最近六週消失。(3) **他點名的兩個突破都查得到**：Moderna／Merck 個人化癌症疫苗第三期 08-19 達標（MRNA 當天 +177%）；Revolution Medicines 胰臟癌藥 daraxonrasib 第三期，中位存活 13.2 個月對 6.7 個月（RVMD 04-13 +41.3%）。(4) **他自己給的時間表很保守**：AI 讓新藥上市時間從 10～12 年縮到 8～9 年；還沒有任何 AI 主導設計的藥通過大型後期試驗。
> **不採**：「老鼠有 3 兆個細胞」（文獻估計約 30 億個，差一千倍，應是口誤）；「Moderna 疫苗打 8 劑」（第三期是每 3 週一劑、共 9 劑）；「超過一半的病人避免了復發」（第三期是復發或死亡風險降 42%；兩年無復發率 82% 對 70%）；「醫療支出將近 GDP 的 20%」（2025 年是 18.5%）；「Grail 昨天獲批」（FDA 是 12-15 核准，與「今天 Moderna 又有新數據」的 12-17 差一天）；「生技正要回到疫情時期的高點」只對 XBI 成立（IBB 已比 2021 年高點高 26%）；「AI 製藥類股是泡沫」（沒點名、沒給估值數字；我方看到的是 RXRX 今年 −25.9%、SDGR +44.3%、ABSI +154.4%，分歧很大）；「下一批大型藥廠會來自中國」「個人化療法的高毛利不怕學名藥」「GLP-1 會延長壽命」（觀點）；LENS ETF 業配。

> **判定**：
> (1) **類股表現（S_1）✅**：醫療防禦、生技今年領先、疫情後落後，數字都對；「正在回到疫情高點」因指數而異。
> (2) **Moderna 與胰臟癌（S_2）✅／❌**：事件與機制都對；劑數與療效幅度說偏了。
> (3) **AI 製藥泡沫與瓶頸（S_3）⚪／❌**：泡沫說沒有可核的對象；心血管大型試驗失敗屬實；老鼠細胞數錯。
> (4) **診斷、政策、來賓背景（S_4）✅／⚠️**：Grail 核准屬實但日期差一天、且 FDA 沒給「早期偵測」的宣稱；醫療支出占比說高了。

- 博主: **The Monetary Matters Network**（@Monetary-Matters；頻道主是 Jack Farley，本集主持人來賓稱呼為 Max）。前卡 [[digest_MonetaryMatters_1217-trough-shift-rmp10b-ok-2y-up-no]]、[[digest_MonetaryMatters_1211-hy18-loose-ff2y-ok-dvol-ok-cpi-loose]]。
- 來源: https://www.youtube.com/watch?v=J03WRERMX5g（64.1 分鐘）
- 錄製時點: 來賓說「今天又有更多數據公布」（Moderna）與「昨天 FDA 核准了第一個多癌偵測檢驗」（Grail）。Grail 是 12-15 核准；Moderna／Merck 膀胱癌期中數據是 12-17 公布（二手，MRNA 當天 +9.6%）。兩個錨差一天，取 Moderna 那個（片中講了兩次，主持人也說「像今天這樣有好消息的日子」）⇒ 錄於**美東 12-17**。
- 原文: `log_gen_by_roma/video_digest/23-12-2026/MonetaryMatters_The AI Biotech Bubble Is Forming (Here’s What’s Actually Real) _ Dr. Jay Rao _ I.transcript.md`。轉錄誤：「Sarma partners」＝Sarmaya Partners；「bombs be shopping」原句不明（應是一句投資俗語）；「heart cancer」＝heart disease and cancer。
- 實測（scratch `/tmp/claude-1000/s/650732691218/scratchpad/vd2a/`，未落 py_dir）：
  - 一手：`px.py`／`stats.py`／`s2.py`（yfinance 日線，報酬用 Adj Close、價位用 Close：SPY、XLK、XLV、XPH、IBB、XBI、IHI、IHF、ARKG、LLY、JNJ、MRK、NVO、MRNA、RVMD、GRAL、RXRX、SDGR、ABSI、TEM、^SOX）。
  - 二手（WebSearch）：[AJMC：Moderna 第三期達標 08-19](https://www.ajmc.com/view/moderna-merck-mrna-cancer-vaccine-succeeds-in-late-stage-trial)、[ASCO Post：INTerpath-001 設計與結果](https://ascopost.com/articles/2026/12-december/mrna-based-individualized-neoantigen-therapy-for-melanoma-benefits-recurrence-distant-metastasis-free-survival/)、[Healio：風險降 42%](https://www.healio.com/news/hematology-oncology/20261118/personalized-mrna-vaccine-reduced-melanoma-recurrence-risk-42-after-surgery)、[MDLinx：膀胱癌新數據](https://www.mdlinx.com/article/new-data-personalized-mrna-cancer-vaccine-shows-promise-in-muscle-invasive-bladder/01NNx2tKw8YL9UArBw9A6u)、[Revolution Medicines：RASolute 302](https://ir.revmed.com/news-releases/news-release-details/daraxonrasib-demonstrates-unprecedented-overall-survival-benefit)、[STAT：Grail 核准 12-15](https://statnews.com/2026/12/15/fda-grants-broad-approval-to-grail-cancer-detection-blood-test)、[MedTech Dive：Grail](https://www.medtechdive.com/news/grails-multi-cancer-blood-test-lands-fda-approval/886042/)、[ACC：Lp(a)HORIZON](https://www.acc.org/latest-in-cardiology/articles/2026/11/06/14/37/sat-10am-lpa-aha-2026)、[Pharmacy Times：pelacarsen 與 ziltivekimab](https://www.pharmacytimes.com/view/pelacarsen-ziltivekimab-miss-cv-end-points-what-to-know)、[Health Affairs：2025 年醫療支出](https://www.healthaffairs.org/doi/10.1377/hlthaff.2026.01637)、[BioNumbers：老鼠細胞數](https://bionumbers.hms.harvard.edu/bionumber.aspx?id=110895)、[Insider Monkey：Integral Health](https://www.insidermonkey.com/hedge-fund/integral-health-asset-management/1189)。
  - 限制：Moderna 12-17 膀胱癌數據只有二手轉述，沒找到公司新聞稿；個股與 ETF 的 12-22 日線在取數時還沒入庫，最新到 12-21。
- ⏰ 價格錨：**12-17 收盤**：XLV 177.80、XBI 160.52、IBB 221.78、LLY 1,325.00、JNJ 252.92、MRNA 242.05、RVMD 181.52、GRAL 90.87、SPY 719.14。

---

## 縮寫對照

| 縮寫 | 全稱 | 說明 |
|---|---|---|
| XLV／XPH／IHI／IHF | Health Care Select Sector SPDR／SPDR S&P Pharmaceuticals／iShares US Medical Devices／iShares US Healthcare Providers | 醫療類股／製藥／醫材／醫療服務 ETF |
| XBI／IBB | SPDR S&P Biotech（等權重）／iShares Biotechnology（市值加權） | 兩檔生技 ETF，XBI 偏中小型 |
| SOX | PHLX Semiconductor Index | 費城半導體指數，這裡當 AI 類股代理 |
| CAR-T | Chimeric Antigen Receptor T-cell therapy | 取出病人自身 T 細胞改造後回輸的個人化療法 |
| INTerpath-001／-005 | Moderna／Merck 個人化新抗原療法 intismeran 的試驗代號 | 001 是黑色素瘤第三期，005 是膀胱癌 |
| HR | Hazard Ratio | 風險比，0.58 即風險降 42% |
| OS | Overall Survival | 整體存活期 |
| Lp(a) | Lipoprotein(a) | 脂蛋白(a)，心血管風險因子 |
| GLP-1 | Glucagon-Like Peptide-1 receptor agonist | 減重與糖尿病用藥類別（Ozempic 等） |
| FDA | Food and Drug Administration | 美國食品藥物管理局 |
| AUM | Assets Under Management | 管理資產規模 |

判定圖例：✅ ok（對得上）／⚠️ loose（方向對、細節或口徑偏）／❌ no（錯）／⚪ 未核或觀點。

---

## S_1｜他說 vs 我方實測：醫療與生技類股表現

| # | 他說 | 我方實測（到 12-17 收盤） | 判定 |
|---|---|---|---|
| P1 | （主持人）過去六個月醫療類股被當成避險，大盤轉跌後相對強勢加速 | 06-22 起 XLV +18.9%、SPY −3.2%、XLK −13.8%；10-06 起 XLV +6.4%、SPY −7.7% | ✅ |
| P2 | 大型藥廠是 AI 波動的對沖：AI 跌的日子藥廠漲 | 06-23～12-21 SOX 單日 ≤ −3% 共 29 天：XLV 62% 收漲、平均 +0.78%；LLY 平均 +0.93%；JNJ 72% 收漲、平均 +1.02%；SPX 平均 −0.97%。XLV 全部 124 天的上漲比率 48%；XLV 與 SOX 相關 −0.22 | ✅ |
| P3 | Lilly、J&J 過去約 18 個月表現極好 | 2025-06-17 起 LLY +69.1%、JNJ +71.8%、SPY +22.3% | ✅ |
| P4 | 生技不具同樣的防禦性 | 同樣 29 天 XBI 平均 −0.71%；XBI 與 SOX 相關 +0.38 | ✅ |
| P5 | 生技今年贏過醫療產業其他所有子類 | 2026 年至今：XBI +31.8%、IBB +31.6%、製藥 XPH +24.0%、服務 IHF +16.6%、XLV +16.3%、醫材 IHI −9.8% | ✅ |
| P6 | 疫情後生技落後其他風險資產 | 2021-02-08（XBI 高點）到 12-17：XBI −7.1%、SPY +98.8%、XLK +152.6% | ✅ |
| P7 | 生技是最後一個回到疫情時期高點的風險資產，現在才剛接近 | XBI 2026 年收盤高 169.55（08-19），比 2021 年高點 173.99 低 2.6%，12-17 低 7.7%；IBB 12-04 收 228.32 創新高，比 2021 年高點高 29.6% | ⚠️（只對 XBI） |
| P8 | 他沒講 | XLV 高點在 11-04（189.66），到 12-17 −6.3%，同期 SPY −6.2%；LLY 距 11-13 高點 −8.2%、JNJ −11.5% ⇒ 最近六週沒有防禦效果 | （補充） |

---

## S_2｜他說 vs 我方實測：Moderna 癌症疫苗與胰臟癌

| # | 他說 | 我方實測 | 判定 |
|---|---|---|---|
| M1 | 8 月 Moderna 癌症疫苗數據是生技類股的轉折點 | 08-19 黑色素瘤第三期（INTerpath-001）達到主要與關鍵次要終點；MRNA 08-18 62.96 → 08-19 174.38（+177%）；XBI 2026 年高點也在 08-19 | ✅ |
| M2 | 今天又公布了更多數據 | 二手：12-17 膀胱癌試驗（INTerpath-005）期中數據達到預設門檻，細節未公布；MRNA 12-17 +9.6% | ✅（二手） |
| M3 | 演算法從上千個突變中選出 34 個新抗原 | 最多 34 個；第三期 91% 的病人選滿 34 個 | ✅ |
| M4 | 手術切除後，超過一半的病人避免了復發，而且對照組是有效藥物 | 第三期：復發或死亡風險降 42%；兩年無復發率 82% 對 70%（對照組是 Keytruda 加安慰劑）。「超過一半」接近的是第二期 5 年數據（風險降 49%） | ⚠️（幅度說高了） |
| M5 | 需要在幾個月內打 8 劑 | 第三期設計是每 3 週一劑、共 9 劑 | ❌ |
| M6 | 與 Merck 是 50/50 合作，Moderna 負責製造 | Merck 文件稱共同開發；分潤條款本批沒查到 | ⚪ |
| M7 | 上市申請即將送件，明年上市 | 8 月公司稱將與主管機關討論送件；12 月報導仍稱是試驗中藥物 | ⚪（預測） |
| M8 | Moderna 已先蓋好能應付預期產量的工廠 | 未查；二手稱製造一劑要 6～8 週 | ⚪ |
| M9 | 訂價會比照 CAR-T，每位病人同一個價格 | 預測 | ⚪ |
| M10 | J&J、Gilead、Novartis、Bristol Myers 都有 CAR-T 產品 | 屬產業常識，本批未重查 | ⚪ |
| M11 | 今年胰臟癌有一個第三期數據，根本改變了治療前景；AI 不是主角 | Revolution Medicines 的 daraxonrasib（RASolute 302）：04-13 公布達標，中位存活 13.2 個月對化療 6.7 個月，HR 0.40；05-31 在 ASCO 發表並刊於 NEJM，之後獲 FDA 核准。RVMD 04-13 +41.3%、2026 年至今 +127.9% | ✅ |
| M12 | 個人化療法很難被學名藥取代，因為演算法與內部數據抄不走 | 觀點；產品還沒上市 | ⚪ |
| M13 | Moderna 沒有公開演算法細節 | 與他自己「AI 是關鍵」的說法並存：AI 的貢獻度外界無法驗證 | ⚪ |

---

## S_3｜他說 vs 我方實測：AI 製藥泡沫與研發瓶頸

| # | 他說 | 我方實測 | 判定 |
|---|---|---|---|
| A1 | 有人說 10 年內治癒所有疾病，帶來大量資金流入，AI 製藥公司接近泡沫 | 沒點名公司、沒給估值。我方抽樣 2026 年至今：ABSI +154.4%、SDGR +44.3%、TEM +11.4%、RXRX −25.9%、ARKG +61.1%；10-06 以來全部下跌（−8.6%～−34.6%） | ⚪（無法核對，分歧大） |
| A2 | 公司名稱或法說會掛上 AI 就能拿到估值溢價 | 沒有數據 | ⚪（觀點） |
| A3 | 疫情時期生技是一個大泡沫，破掉後到現在才恢復 | XBI 2021-02-08 173.99；ARKG 從該日到 12-17 仍 −58.2% | ✅ |
| A4 | 最脆弱的是單一產品、單一技術、技術容易被商品化的中型股 | 觀點 | ⚪ |
| A5 | 中國生技崛起，下一批跨國大藥廠可能來自中國；他們還沒投資中國 | 觀點與自述 | ⚪ |
| A6 | 藥品毛利率可到九成、營業利益率可超過五成 | 本批未核 | ⚪ |
| A8 | 人體有 25～35 兆個細胞 | 常見估計約 30 兆，另有研究估 37 兆 | ✅ |
| A9 | 老鼠有大約 3 兆個細胞 | BioNumbers：25 克老鼠約 3 × 10^9 個，即 30 億；差一千倍 | ❌（應是把 billion 說成 trillion） |
| A10 | 最近幾個大型心血管結果試驗失敗，靶點明明有充分的科學依據 | Novartis pelacarsen（Lp(a)HORIZON）：Lp(a) 降 78%，事件率 12.3% 對 12.1%，HR 1.02；Novo Nordisk ziltivekimab（ZEUS）：HR 0.99 | ✅ |
| A11 | 還沒有 AI 最佳化的藥通過嚴格的後期試驗；如果高調的 AI 藥在大型試驗失敗會令人失望 | 觀點；與片名的泡沫主題一致 | ⚪ |
| A12 | Anthropic 資助學術研究者研究罕見疾病 | 未查 | ⚪ |

---

## S_4｜他說 vs 我方實測：診斷、政策、來賓背景

| # | 他說 | 我方實測 | 判定 |
|---|---|---|---|
| D1 | 昨天 FDA 核准了第一個多癌偵測檢驗，是 Grail 的產品 | FDA 12-15 核准 Galleri，適用 50 歲以上成人；錄影推定 12-17，差一天 | ✅（日期差一天） |
| D2 | 它原本被稱為多癌「早期」偵測 | FDA 沒有給「早期偵測」的宣稱；試驗中 12 個月內找出 35% 的癌症，陰性正確率 99.85%；2 月英國 NHS 大型試驗未達主要終點 | ✅（他的措辭有留意到） |
| D3 | 他沒講 | Grail 同時把自費價從 $949 降到 $799 並下調成長展望；GRAL 12-15 −11.2%、12-16 +14.2%、12-17 −8.5%，12-17 收 90.87，距 10-29 高點 158.92 為 −42.8% | （補充） |
| D4 | 美國醫療支出將近 GDP 的 20% | CMS：2025 年 18.5%（2024 年 18.1%）；6 月的預測是 2026 年 18.7%、2034 年 20.6% | ⚠️（說高了 1.5 個百分點） |
| D5 | 健保交易所補貼在上個國會任期到期；去年簽署的法案削減了 Medicaid；新國會正在重新考慮 | 本批未核 | ⚪ |
| D6 | GLP-1 能降低心血管事件，還有減少酒癮、賭癮等效果，會延長壽命 | 未核；股價面 LLY 2026 年至今 +24.0%、NVO −17.0% | ⚪ |
| D7 | 醫療體系的支出絕大部分花在治療而不是預防 | 觀點 | ⚪ |
| D8 | 神經科學（阿茲海默症、認知退化）是產業最大的未滿足需求 | 觀點 | ⚪ |
| D10 | 來賓有醫學與法律學位、待過 McKinsey | 二手：Bhagwan Jay Rao，MD／JD，2019 年創辦，曾任 McKinsey 顧問；Duke、Brigham、NIH 經歷未核 | ✅（部分） |
| D11 | LENS ETF（Sarmaya Partners）贊助段落 | 業配 | ⚪（不採） |

---

升級候選：無
