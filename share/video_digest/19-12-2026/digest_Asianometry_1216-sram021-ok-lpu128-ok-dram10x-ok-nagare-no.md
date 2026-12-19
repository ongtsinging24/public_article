> 🔒 分享版：已移除個人持倉／部位／保護與帳戶資訊（shareana rule3）。

<!-- short_topic: 1216-sram021-ok-lpu128-ok-dram10x-ok-nagare-no -->

# Asianometry（錄製日不明，推定 **2026-12 上中旬**，發布 2026-12-17；價位僅列 12-16 與 12-18 真收盤參考）—「The Missing Piece Between SRAM and HBM」

> **TL;DR**
> ⇒ **可帶走**：(1) **SRAM 幾乎停止微縮**：台積電高密度位元格從 N5 到 N2 都是 0.021 µm²，A14（2028 年量產）才降到 0.017 µm² 以下，密度約 +24%；同面積 DRAM（Micron 1-beta，435 Mb/mm²）仍約為 N2 SRAM 的 11 倍。(2) **SRAM 加速器快但裝不下**：NVIDIA Groq 3 LPX 每顆 500 MB、150 TB/s，一整櫃 256 顆才 128 GB；2 TB 模型光放權重就要約 16 櫃。(3) **它與 DRAM 是搭配而非取代**：同一櫃還配 12 TB DDR5；Google TPU 8i 把 SRAM 加到 384 MB 的同時，HBM 也從 192 GB 加到 288 GB。(4) **中間層還沒有量產品**：d-Matrix Raptor（3D 堆疊 DRAM）預計 2027 年，Nagare 的 Z2RAM 樣品約四年後。

> **判定**：
> (1) **技術主幹（S_1、S_2）✅**：SRAM 密度、TPU、LPU、Cerebras 的數字大多對得上。
> (2) **小錯**：Nagare 共同創辦人講錯；SRAM 是用雙穩態鎖存器保持「狀態」，不是保存電荷（存電荷的是 DRAM）；28% 晶粒面積的 CMEM 出自 TPU v4i 論文，他套在 v4 上。
> (3) **對記憶體股的含意（S_3）**：近端影響小。SRAM 晶片只接「解碼」這一段，仍需 DRAM 裝權重與長對話。要留意的是相對價格：TrendForce 指出 HBM 漲價已縮小與 SRAM 的成本差，晶圓產能若足夠，雲商有誘因用 SRAM 方案避開 HBM 缺貨 ⇒ 這是 HBM 定價權的長期上限，不是 2027 年需求缺口。
> (4) **時間尺度**：A14 SRAM 與較成熟的 3D 堆疊 DRAM 都在 2028 年前後，與前卡 [[digest_Asianometry_1119-tsmc-3ddram-info-ok-dmatrix-ok-nanya-5th]] 的判斷一致。
> (5) **錄製時點**：提到 10 月 Nagare 亮相、AWS「最近」發表 Trainium3SR（12-01）、Cerebras 市值約 $300 億 ⇒ 12-01 之後、12-17 之前。

- 博主: **Asianometry**（@Asianometry；主講 Jon Y）。前卡 [[digest_Asianometry_1213-uatc-1934-ok-prod-14020-ok-wright245-loose]]；記憶體主題承 [[digest_Asianometry_1119-tsmc-3ddram-info-ok-dmatrix-ok-nanya-5th]]、[[digest_Asianometry_0924-hbf-high-bandwidth-flash-timeline]]。
- 來源: https://www.youtube.com/watch?v=pxkCeRGgvqM（18.7 分鐘）。轉錄誤：開頭「tiers one, which is HBM… HBM's ultimate fate」後者＝HBF；「Trn1 3SR」＝Trainium3SR；「Llama 3 170B」＝Llama 3 70B（依 140 GB 推定）；「Kim K 3.1 Pro」＝Kimi K3.1 Pro；「Tech Him」＝訪談媒體名，無法確認；「1T 1T DRAMs」＝兩電晶體、無電容的 gain cell；「fat these chips」＝fab。
- 原文: `log_gen_by_roma/video_digest/19-12-2026/Asianometry_The Missing Piece Between SRAM and HBM.transcript.md`
- 性質: 技術科普，無買賣建議；他聲明沒有收 gain cell 業者贊助。依 [[feedback_data_source_priority]] 只作參考，不作論據。
- 實測（scratch `/tmp/claude-1000/s/627923588330/scratchpad/a4/`，未落 py_dir；來源多讀搜尋摘要，IEEE 與 TrendForce 讀了全文摘錄）：
  - 廠商：[NVIDIA Groq 3 LPX](https://www.nvidia.com/en-eu/data-center/lpx/)、[AWS Trainium3SR](https://www.aboutamazon.com/news/aws/aws-trainium3sr-ai-inference-chip)。
  - 技術：[A14 SRAM](https://hwbusters.com/news/tsmc-a14-sram-cell-drops-below-0-017-um2-the-first-real-shrink-since-n5/)、[TechInsights D1β](https://www.techinsights.com/zh-tw/node/54047)、[TPU v4 論文](https://arxiv.org/pdf/2304.01433)、[TPU 8i（Tom's Hardware）](https://www.tomshardware.com/tech-industry/semiconductors/google-splits-its-tpu-into-two-chips-for-the-first-time-with-training-and-inference-variants)、[Nagare（IEEE Spectrum）](https://spectrum.ieee.org/sram-memory-z2ram)、[d-Matrix Raptor](https://tomshardware.com/tech-industry/semiconductors/d-matrix-stacks-its-ai-accelerator-directly-on-custom-dram-for-100-tbs-per-card)。
  - 產業：[TrendForce 12-08 SRAM 解碼](https://www.trendforce.com/news/2026/12/08/insights-aws-nvidia-bet-on-sram-based-decoding-could-2028-ease-its-cost-and-capacity-bottlenecks/)、[TrendForce 記憶體階層](https://www.trendforce.com/insights/memory-hierarchy-paradigm-shift)、[SK 海力士 HBM4E 送樣](https://www.trendforce.com/news/2026/06/18/news-sk-hynix-ships-12-high-hbm4e-samples-boosts-bandwidth-to-16gbps-and-power-efficiency-by-over-20/)。
- ⏰ 參考收盤（片中無股價宣稱）：**12-16 → 12-18** MU 801.79 → 806.37；SK 海力士 1,176,000 → 1,225,000 韓元；三星 174,000 → 178,100 韓元；CBRS 127.61 → 142.52。

---

## 縮寫對照

| 縮寫 | 全稱 | 說明 |
|---|---|---|
| SRAM | Static Random-Access Memory | 晶片內建的最快記憶體，每格 6 個電晶體 |
| HBM | High Bandwidth Memory | 高頻寬記憶體，堆疊 DRAM |
| HBF | High Bandwidth Flash | 高頻寬快閃記憶體，尚未量產 |
| LPU | Language Processing Unit | Groq 的推論晶片 |
| TPU | Tensor Processing Unit | Google 自研 AI 晶片 |
| CMEM | Common Memory | TPU v4 的 128 MB 共用 SRAM |
| KV cache | Key-Value cache | 模型對話的短期記憶 |
| gain cell | 兩電晶體無電容記憶格 | 用電晶體閘極存電荷 |
| 解碼（decode） | 推論逐字輸出階段 | 受記憶體頻寬限制；前一段為 prefill |

判定圖例：✅ ok（對得上）／⚠️ loose（方向對、細節或口徑偏）／❌ no（錯）／⚪ 未核或觀點。

---

## S_1 他說 vs 我方實測：SRAM 與 HBM 的落差

| # | 他說 | 我方實測 | 判定 |
|---|---|---|---|
| M1 | HBM4 每堆疊約 36 GB、2～3 TB/s | Micron 36 GB 12 層，逾 2.8 TB/s | ✅ |
| M2 | HBM4 容量沒比 HBM3E 多；容量對頻寬的比率一路下降 | 12 層同為 36 GB；36/1.2 = 30 → 36/2.8 = 約 13。但 48 GB 的 16 層 HBM4 已展示，HBM4E 已送樣 | ✅／⚠️（只看 12 層） |
| M3 | N2 的 SRAM 位元格約 0.021 µm²、38.1 Mb/mm²，密度只 +10% | 位元格與 N5 相同；38.1 來自周邊電路改良 | ✅ |
| M4 | A14 降到 0.017，換算約 47 Mb/mm²、+24% | 台積電稱低於 0.017；二手稱約 48 Mb/mm²；0.021/0.017 = 1.235 | ✅ |
| M5 | 1b 節點 DRAM 有 430～450 Mb/mm²，約 10 倍 | Micron D1β 435 Mb/mm²，是 N2 的 11.4 倍、A14 的約 9 倍；SK 海力士與三星未查到 | ✅ |
| M6 | SRAM 靠鎖存器「保存電荷」 | 鎖存器保持的是邏輯狀態；存電荷的是 DRAM 電容 | ⚠️（用詞錯） |
| M7 | SRAM 微縮已死，A14 是一次性改善 | N5 到 N2 停滯屬實；A14 之後沒有可查的路線 | ✅／⚪ |

---

## S_2 他說 vs 我方實測：TPU 與 SRAM 加速器

| # | 他說 | 我方實測 | 判定 |
|---|---|---|---|
| T1 | TPU v4 加了 128 MB 共用 SRAM，占晶粒近三分之一 | v4 有 128 MB CMEM ✅；28% 面積出自 v4i 論文（二手引述） | ✅／⚠️ |
| T2 | 下一代取消 CMEM，SRAM 降到 128 MB | Ironwood 為 128 MB（由 8i「3 倍」回推）；取消 CMEM 未查到 | ⚪ |
| T3 | 2026 年 TPU 8i 把 SRAM 加到三倍放 KV cache | 384 MB，為 Ironwood 三倍；Google 明說是為 KV cache；HBM 同時 +50% 到 288 GB | ✅（漏 HBM 也增加） |
| T4 | NVIDIA 約 $200 億取得 Groq；每顆 500 MB，256 顆共 128 GB | 官網規格一致；每櫃另有 12 TB DDR5 | ✅（漏 DDR5） |
| T5 | AWS Trainium3SR 是解碼專用，多半也是 SRAM | AWS：Trainium3 做 prefill、SRAM 晶片做解碼，限量預覽；容量未公布 | ✅ |
| T6 | Cerebras 整片晶圓只有 44 GB；市值約 $300 億 | 44 GB 為公開規格（背景知識）；12-18 市值約 $346 億，12-16 股價換算約 $310 億 | ✅ |
| T7 | 領先的開源模型已達 2 TB（Kimi K3.1 Pro） | K3.1 Pro 未查到；K3 為 2.8 兆參數，二手稱約 1.4 TB。以 2 TB 計要 16 櫃 LPX，或約 45 片 Cerebras 晶圓 | ⚪（推算 ✅） |

---

## S_3 他說 vs 我方實測：誰來補中間層，以及對記憶體股的含意

| # | 他說 | 我方實測 | 判定 |
|---|---|---|---|
| F1 | d-Matrix 從純 SRAM 轉向堆疊 DRAM | Raptor：每卡 32 GB、100 TB/s，預計 2027 年推出；都是廠商用早期矽片推估 | ✅（未量產） |
| F2 | DRAM 疊在邏輯晶片上會有散熱問題 | 溫度升高要加快刷新，為通用原理；Raptor 採面對面接合，量產散熱數據未查到 | ✅／⚪ |
| F3 | Nagare 創辦人是 Datta 與 Sumeet Gupta | IEEE Spectrum 等：Suman Datta 與 **Shimeng Yu** | ❌ |
| F4 | 「不知道他們具體在做什麼」，猜是新材料 | 已公開：氧化物半導體、兩電晶體無電容；第一代目標 6 層約 185 Mb/mm²（約 SRAM 5 倍），讀取 1～2 奈秒為推估 | ⚠️（猜對材料、資料過期） |
| F5 | 落差會持續，直到有新東西出現 | Nagare 樣品約四年、量產約十年；TrendForce 認為 2028 年起逐步緩解 | ⚪（觀點，與來源相容） |
| F6 | （延伸，非他所說）SRAM 晶片會不會搶走 HBM | TrendForce：HBM 漲價縮小成本差，SRAM 方案可避開缺貨；同時容量與成本仍是結構性障礙。片中與來源都沒有可用的需求減損數字 | ⚪ |
| F7 | 歷史類比：硬碟容量遠超存取速度，SSD 補上中間層 | 概念合理；各項硬碟比率未逐一核 | ⚪ |

---

升級候選：無
