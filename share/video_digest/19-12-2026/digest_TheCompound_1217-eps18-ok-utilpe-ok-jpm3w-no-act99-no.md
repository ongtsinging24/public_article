> 🔒 分享版：已移除個人持倉／部位／保護與帳戶資訊（shareana rule3）。

<!-- short_topic: 1217-tcaf273-eps18-ok-utilpe-ok-jpm3w-no-act99-no -->

# The Compound／TCAF 273（主持 Josh Brown＋Michael Batnick，來賓 Kara Murphy；錄於 **美東 12-17 週四下午盤中**，發布 2026-12-18；錨 **12-17 盤中約 14:00～15:00 ET 與 12-17 真收盤**）—「The Biggest Risk for 2027」

> **TL;DR**
> ⇒ **可帶走**：(1) **2027 的風險在獲利，不在本益比**：標普 2026 年淨利率估 15.5%，是 FactSet 2008 年有紀錄以來最高；街口 2027 年 EPS 再 +16.3%。我方用營收 +10% 粗算，淨利率退回 5 年均值 12.6%，EPS 約 −11%；退回 10 年均值 11.3%，約 −20%。(2) **公用事業已比科技貴**（12-18 收盤價、FY27 EPS、市值加權）：公用事業 16.7 倍、科技 14.5 倍；標普成分股 65% 低於 20 倍。(3) **成長落後價值是 IWF／IWD 有完整年度（2001 年起）以來最大**：2026 到 12-17 差 −23.5 個百分點，超過 2022 年的 −20.2。(4) **跌幅廣度**：離 52 週高 20% 以上的成分股，12-15 是 47.4%、12-17 是 42.6%；30% 以上最多 26.0%，低於 2025-04-08 的 42.6%。
> **不採**：「跌 30% 的家數追平解放日」（只有當時高峰的六成）；「JPM 三週內 360 跌到 280」（實際 352→290，花六週）；「除了 Apple，每檔巨頭今年都讓人虧錢」（AMZN、META、AVGO 年初至今都漲）；「2025 年 99% 主動經理人落後」（SPIVA 大型股是 79%）；「NVDA 12 個月本益比 −81%、預估 EPS +425%」（兩者相乘等於股價持平，實際 −19%）；「半導體 2027 年回不到 6 月高點」「Adobe 的 200 日均線會跌十年」「有大銀行會被駭」（預測）。

> **判定**：
> (1) **錄製時點**：片中說「今天 17 號」，並報 SPX 年初至今 +4.78%、道瓊 +1.59%、NVDA 138（+12%）、ANT 140。對上 1 分鐘線約 14:00～15:00 ET。前一集晚三天播，這集隔天就播。Josh 報的是盤中數字，收盤是 +5.13%／+1.89%。
> (2) **最大風險的論點（S_1）✅／⚠️**：方向與 FactSet、高盛的資料相容。她的「EPS 由 +18% 變 −19%」是試算表敏感度，不是預測，她自己也這樣說。用淨利率口徑重算，−19% 相當於退回 10 年均值，不是近四年均值；她可能用別的利潤率口徑。
> (3) **廣度與估值（S_2）✅／❌**：40% 的股票跌逾 20%、三分之二低於 20 倍都對。「追平解放日」不對。
> (5) **個股與銀行（S_4）⚠️／❌**：NVDA 市值蒸發、網安領漲、AVGO 突破都對；銀行跌幅的時間講得太短。

- 博主: **The Compound**（@thecompoundnews）。主持 **Josh Brown**、**Michael Batnick**；來賓 **Kara Murphy**（Kestra Investment Management 總裁兼投資長）。前卡 [[digest_TheCompound_1211-tcaf272-4sd-ok-2018-vix40-no-ndaq-hi-ok-lly-hi-no]]。
- 來源: https://www.youtube.com/watch?v=x6oBQTnzT3M（79.3 分鐘，yt-caption en-orig）。字幕沒有講者標籤，歸屬依上下文推定；分不清兩位主持人時寫「主持人」。轉錄誤：「Jensen Wong」＝Jensen Huang；「Санders」推定＝SanDisk；「Holy Andropic」＝Anthropic；「Pure American credit risk」應是形容 Capital One；「Into it」＝Intuit；「Sienna」＝Ciena；「Hyperlink」推定＝Hyperliquid；「carrot in a spreadsheet」＝Kara in a spreadsheet
- 原文: `log_gen_by_roma/video_digest/19-12-2026/TheCompound_The Biggest Risk for 2027 _ TCAF 273.transcript.md`
- 實測（scratch `/tmp/claude-1000/s/627923588330/scratchpad/a2/`）：
  - `dl.py`／`an.py`／`x.py`：yfinance 日線與 12-17 的 1 分鐘線。廣度用 Wikipedia 現行成分股 503 檔，有效 500 檔，收盤對 252 日盤中高。用現行名單回看 2025 年有存活者偏差。
  - `q.py`／`sec.py`：Yahoo 報價（12-18 收盤價）。forwardPE 分母是 FY2，曆年制公司即 2027 年，不是未來 12 個月。
  - `fs.py`：[FactSet Earnings Insight 12-11](https://advantage.factset.com/hubfs/Website/Resources%20Section/Research%20Desk/Earnings%20Insight/EarningsInsight_121126.pdf)（一手 PDF）。
  - 美國財政部 2026 年每日殖利率曲線 CSV。
  - 其他來源連結寫在各表；標「二手」者未讀到原始報告。
- ⏰ 價格錨：**12-17 真收盤**：SPX 7,196.60、NDX 27,406.29、DJI 48,973.79、SOX 10,180.03、VIX 20.38、NVDA 137.77、ANT 137.50、AVGO 389.05、AMD 507.18、JPM 300.90、10Y 4.99%、2Y 4.81%（財政部）。

---

## 縮寫對照

| 縮寫 | 全稱 | 說明 |
|---|---|---|
| TCAF | The Compound and Friends | 節目名 |
| EPS | Earnings Per Share | 每股盈餘 |
| IWF／IWD | iShares Russell 1000 Growth／Value ETF | 成長／價值代理 |
| SPIVA | S&P Indices Versus Active | 標普的主動基金對指數計分卡 |
| MBS | Mortgage-Backed Securities | 房貸抵押證券 |
| capex | Capital Expenditure | 資本支出 |
| HACK／CIBR | 網路安全主題 ETF | 網安股代理 |
| ANT | Anthropic | 股票代號 |
| SPCX | SpaceX | 股票代號 |

判定圖例：✅ 對得上／⚠️ 方向對、細節或口徑偏／❌ 錯／⚪ 未核或觀點。

---

## S_1 他說 vs 我方實測：2027 最大風險

| # | 誰 | 他說 | 我方實測 | 判定 |
|---|---|---|---|---|
| R1 | Josh | 風險不是本益比從 17 到 14，是盈餘真假 | FactSet 12-11：未來 12 個月本益比 16.6，10 年均值 19.1；起點已不高 | ⚪（觀點；17 倍 ✅） |
| R2 | Kara | 共識估 2027 年 EPS +18% | FactSet +16.3%、營收 +10.0%；來源不同 | ✅ |
| R3 | Kara | 利潤率退回近四年均值，EPS 由 +18% 變 −19% | 2026 年淨利率 15.5%、營收 +10%：退到 5 年均值 12.6% 約 −11%；退到 10 年均值 11.3% 約 −20%。未計回購 | ⚠️（口徑不明） |
| R4 | Kara | 半導體明年營業利益率估 60%，是前高兩倍 | 未查到 60%。旁證：[高盛（二手）](https://www.fa-mag.com/news/what-s-holding-up-record-margins-88550.html?section=3)稱半導體**毛利率**由約 70% 回到 55%，標普 EPS 約 −10% | ⚪ |
| R5 | Kara | 標普 ROE 是史上最高 | ROE 未取；淨利率是 2008 年有紀錄以來最高 | ⚪ |
| R6 | Josh | 策略師目標價幾乎都高於現價，高標約 9,000 | 個別目標價未核；FactSet 由下而上目標價 9,045 | ⚪ |
| R7 | Kara | 年初預期降息兩次，後來變成升息兩次 | 升息兩次 ✅（09-17、12-09，前卡以 FRED 核過）；年初預期未取 | ✅／⚪ |
| R8 | Kara | 10 年減 2 年幾乎是平的，再升一碼就倒掛 | 12-17 差 18bp，年初 72bp；若 2 年升 25bp 而 10 年不動，會是 −7bp | ✅（有假設） |

---

## S_2 他說 vs 我方實測：廣度、估值、風格與季節性

| # | 誰 | 他說 | 我方實測 | 判定 |
|---|---|---|---|---|
| B1 | Josh | 這週市場年初至今轉負，今天才翻回 | 只有道瓊轉負（12-15 收 −0.73%）；SPX 同日 +0.70%、NDX +1.90% | ⚠️ |
| B2 | Josh | 40% 的標普成分股離高點 20% 以上 | 12-17 為 42.6%，12-15 為 47.4%（n=500） | ✅ |
| B3 | Michael | 跌 30% 的家數追平解放日 | 本波最高 26.0%（12-16）；2025-04-08 是 42.6%。只和 2025-04-03 的 28.2% 接近 | ❌ |
| B4 | Michael | 三分之二成分股低於預估 20 倍 | 65.4%（n=500，正值 forwardPE） | ✅ |
| B5 | Michael | 高於 35 倍的家數是疫情恐慌以來最低 | 現在 41 檔；沒有歷史序列 | ⚪ |
| B6 | 圖表 | 公用事業比科技貴 | FY27 市值加權 16.7 vs 14.5；FY26 口徑是 17.9 vs 19.3，結果相反。[Schwab（二手）](https://www.tikr.com/blog/schwab-80-of-sp-500s-p-e-decline-was-driven-by-the-tech-sector-tech-isnt-the-expensive-part-anymore)稱科技約 16 倍 | ✅（限 FY27） |
| B7 | 主持人 | META 預估 17 倍、GOOGL 16 倍 | 12-18 價、FY27 EPS：20.0、18.3 倍 | ⚠️（偏低） |
| B8 | Kara／Josh | 價值勝成長，幅度像網路泡沫破裂 | IWF −6.1%、IWD +17.4%，差 −23.5pp；2001 年 −13.5、2022 年 −20.2 | ✅ |
| B9 | 主持人 | 「Off cloud nine」九檔 10 月初以來漲 19% | 等權重、自 10-01：到 12-11 絕對 +18.1%，到 12-17 +15.8%；相對 SPX +26.0／+21.9pp | ✅（絕對報酬） |
| B10 | 主持人 | 12 月下半月上漲機率是各半月最高 | 1950～2025：77.6%（n=76），24 個半月中第一；全體基準 58.8%。2000 年起只剩 69.2%（n=26），不是第一 | ✅（看起點） |
| B11 | Kara | 2025 年約 99% 主動經理人落後 | [SPIVA 2025 年底](https://www.spglobal.com/spdji/en/spiva/article/spiva-us-year-end-2025/)：大型股主動基金 79% 落後標普 500 | ❌ |

---

## S_3 他說 vs 我方實測：情緒、股票供給與信用

| # | 誰 | 他說 | 我方實測 | 判定 |
|---|---|---|---|---|
| C2 | Michael | 股票淨發行占市值，是網路泡沫以來最高 | 金額支持：第二季淨發行 $6,128 億（聯準會，[二手](https://theedgemalaysia.com/node/827989)）。占比有反證：高盛估約 1%，接近 2015～2019 均值（[二手](https://fn2.ai/blog/equity-supply-demand-balance-2027-lockup-cliff)），可能是總額與淨額之別 | ⚠️ |
| C3 | Josh | 史上前三大 IPO 今年都被消化；Anthropic 連綠鞋約 $1,000 億 | ANT 公開發行 $935 億，加私募 $260 億共 [$1,195 億](https://www.ifre.com/equities/2516146/anthropics-record-ipo-swells-to-us119.5bn)；SPCX $857 億。第三大未核 | ✅（前兩大） |
| C4 | Kara | 投資級公司債在 Bloomberg Agg 已大於 munis | 應是 MBS：公司債約 $8.2 兆，[上季首次超過房貸債，1986 年以來第一次](https://www.advisorperspectives.com/articles/2026/12/07/ai-debt-upending-40-year-norm-us-bond-market) | ⚠️（口誤或轉錄） |
| C5 | Kara | 利差擴大，但市場會挑人（ORCL vs GOOGL） | 未取個別利差。與 Damon 卡的 TBAC 結論同向：受壓的是低評級借款人 | ⚪ |
| C6 | Michael | WSJ：OpenAI 企業產品落後第四季目標 42% | [多家二手一致](https://www.techrepublic.com/article/news-openai-business-product-revenue-target/)；是離目標的差距，不是衰退。月增 1%／6%／3% 未核 | ✅ |
| C7 | Michael | 2 月 1 日起 Google 強制 Claude、ChatGPT 30 天後忘掉 Gmail 資料 | [30 天上限](https://androidauthority.com/google-ai-agent-rules-gmail-drive-mcp-30-day-limit-3747088)針對衍生資料（記憶索引、向量）；查到的規則沒有點名這兩家 | ⚠️ |
| C8 | Kara | 經濟學人：要撐起 AI 建設，OECD 薪酬得降 10% | 未查到 | ⚪ |

---

## S_4 他說 vs 我方實測：個股與銀行

| # | 誰 | 他說 | 我方實測 | 判定 |
|---|---|---|---|---|
| N1 | Josh | NVDA 八週蒸發 $2.5 兆市值 | 以現行約 240 億股計：10-06 的 239.24 到 11-20 的 125.52，約 −$2.7 兆、6.5 週 | ✅ |
| N2 | 主持人 | NVDA 預估 8.5 倍；12 個月本益比 −81%、EPS +425% | 8.5 倍 ✅。0.19 × 5.25 ≈ 1.00，等於股價持平；實際 170.94→137.77 = −19.4% | ⚠️（起點不符） |
| N3 | Josh | 除 Apple 外，巨頭今年都讓人虧錢 | 至 12-17：AMZN +12.4%、AVGO +12.4%、META +6.6%；虧的是 NVDA、TSLA、GOOGL、MSFT | ❌ |
| N4 | Josh | JPM 三週內 360→280 | 11-04 收 352.1，12-15 收 290.4（−17.5%、六週）；盤中低 288.1；15 日最大跌幅 −10.0% | ❌ |
| N5 | 主持人 | 銀行股過去幾週崩跌，Capital One −35% | COF 自 1 月高點約 −37%，但 11 月以來是 −22.4%；GS −16.6%、MS −18.4%、BAC −14.4% | ⚠️（COF 時間錯） |
| N6 | Josh | 銀行下跌是怕被駭，JPM 因此會少回購 | [Principal 事件](https://www.investmentnews.com/retirement-planning/principal-financial-group-cyberattack-locks-millions-out-of-401k-accounts-for-ninth-day/269435)屬實，12-03 起下線。[JPM](https://journalarta.com/en/2026/12/10/jpmorgan-raises-2027-expense-forecast-116-117-billion/) 2027 年費用上修到 $1,160～1,170 億，資安是原因之一；沒有來源說因此減少回購。Kara 認為主因是 Fed | ⚪（歸因） |
| N7 | Josh | 網安是今年最強的一群；CrowdStrike 剛買下 Zscaler | HACK +77.1%、CIBR +56.2%；CRWD、PANW、FTNT 都在成分股前 3%。併購 [11-23 宣布](https://itpro.com/business/acquisition/crowdstrike-confirms-zscaler-acquisition-with-usd43-9-billion-mega-deal)，尚未完成 | ✅／⚠️ |
| N8 | Josh | AVGO 突破 | 12-17 收 389.05，高於 9-20 以來最高收盤 376.5；離 6-02 高點仍 −19.2% | ✅ |
| N9 | 主持人 | SNDK 約 3 倍本益比 | FY2 2.6 倍、本年度 3.3 倍；週期高峰盈餘，低倍數不等於便宜 | ✅ |
| N10 | Josh | AI 股還沒從期中選舉的藍潮恢復 | 11-03 到 12-17：SOX −4.0%、NVDA −33.3%；但 AVGO +17.1%、AMD +4.8% | ⚠️（分化） |
| N12 | 主持人 | ANT 曾到 70、SPCX 由 200 到 110，跌了立刻被買 | ANT 最低 73.85（11-25）；SPCX 高 225.64（6-16）、低 104.83（8-03），花了七週 | ⚠️ |
| N13 | 主持人 | Adobe、Intuit 這些都是十年低點 | ADBE 現價約 2018 年水準，INTU 約 2020 年，CRM 約 2023 年；2026 年低點都在 6 月 | ❌ |
| N14 | 主持人 | Moderna 本週證明疫苗可用於膀胱癌 | 未查到膀胱癌結果；查到的是 8 月黑色素瘤三期，膀胱癌試驗仍在進行 | ⚪ |

---

## S_5 觀點與分歧（不判對錯）

- **半導體能否回到 6～7 月高點**：一位主持人說 2027 年回不去，另一位認為板塊可以，AMD 機會最大、NVDA 不會。SOX 高點是 06-22 的 14,634.72，12-17 在 10,180.03，需要再漲 43.8%。
- **銀行股**：Kara 在這種殖利率曲線下不看好；曲線變化要靠油價回落與 Fed 轉鬆。
- **Kara 的整體立場**：自稱對 2027「偏建設性」，但預期報酬低於前幾年，資金由 AI 建設者轉向使用者（金融、醫療、等權重、價值股）。她也說對科技股的修正「還不確信結束」。
- **非科技 capex 接近歷史低點**：兩邊都說不知道怎麼解讀；我方未核。

---

升級候選：無（利潤率敏感度與公用事業對科技本益比都是時點數字；IWF／IWD 年度差距會隨年底收盤改變）。
