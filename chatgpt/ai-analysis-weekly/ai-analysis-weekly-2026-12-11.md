<!--
period_start: 2026-12-05 00:00:00 +08:00
period_end: 2026-12-11 19:00:00 +08:00
timezone: Asia/Taipei
generated_at: 2026-12-11 18:59:27 +08:00
data_cutoff: 2026-12-11 18:58:23 +08:00
scheduled_time: 2026-12-11 19:00:00 +08:00
execution_type: scheduled
run_id: 6b3279d4-fd24-8333-ad41-21b5aee203a1
prompt_version: 2026-12-11 18:30:19 +08:00
source_snapshot: 914b0a4cc685aab16dba6fdf7b6073b424ecb9ac
coverage: 3/7 days, 4 reports, missing 12/05–08
status: partial
-->

# AI 基礎建設週報｜2026 年 12 月 5–11 日

## 01｜本週總覽

**黃燈｜警戒。** 12 月 9–11 日的日報均為黃燈。晶片與光網供應商的銷售都在成長，但下游能否如期通電、取得資金並收回投資，仍缺直接證據。本週最值得追蹤的落差出現在 Ciena。光網產品營收年增約 39.7%，同季過量與過時庫存卻拖累毛利率約 3.4 個百分點。兩者涉及的產品組合不同，不能據此判定高速光網需求轉弱。

截至 12 月 11 日 18:58，應有 7 日，可讀 3 日、4 份不同報告。[12/09 日報](https://github.com/gg-dot1980/news-room/blob/914b0a4cc685aab16dba6fdf7b6073b424ecb9ac/chatgpt/ai-news/ai-news-daily-2026-12-09.md)含手動與補存兩份，後者有四處引用缺網址；[12/10 日報](https://github.com/gg-dot1980/news-room/blob/914b0a4cc685aab16dba6fdf7b6073b424ecb9ac/chatgpt/ai-news/ai-news-daily-2026-12-10.md)與[12/11 日報](https://github.com/gg-dot1980/news-room/blob/914b0a4cc685aab16dba6fdf7b6073b424ecb9ac/chatgpt/ai-news/ai-news-daily-2026-12-11.md)研究均部分完成。12 月 5–8 日缺檔，無法判斷當時風險。依原報告識別與正文去重，合併重複事件，首期無前週可比。以下【正式】為 12 月 11 日 18:58 新核對的原始文件，保留原日報當時的查證狀態。

## 02｜產業與技術演進

- **12 月 7 日｜區域推論。**【正式】Cerebras 與 Scala 宣布在巴西聖保羅部署推論設施的協議。這提供了區域部署案例，付費流量、利用率及每次推論成本仍待揭露。[Cerebras 公告](https://www.cerebras.ai/press-release/scala-data-centers-to-host-cerebras-first-ai-inference-deployment-in-brazil) · [12/09 日報](https://github.com/gg-dot1980/news-room/blob/914b0a4cc685aab16dba6fdf7b6073b424ecb9ac/chatgpt/ai-news/ai-news-daily-2026-12-09.md)
- **12 月 9 日｜客製運算。**【正式】Broadcom 公布 2026 財年第四季 AI 半導體營收 US$22.3 billion（223 億美元），年增 245%。這個口徑涵蓋多種產品，無法單獨推算客製 ASIC 取代多少 GPU 工作量。[Broadcom SEC 財報](https://www.sec.gov/Archives/edgar/data/1730168/000173016826000089/avgo-11012026x8kxex99.htm) · [12/10 日報](https://github.com/gg-dot1980/news-room/blob/914b0a4cc685aab16dba6fdf7b6073b424ecb9ac/chatgpt/ai-news/ai-news-daily-2026-12-10.md)
- **12 月 10 日｜光網。**【正式】Ciena 截至 10 月 31 日的第四季光網營收從去年同期 US$929.2 million 增至 US$1,298.1 million，年增約 39.7%（1,298.1 ÷ 929.2 − 1），占公司營收由 68.7% 升至 72.2%。此分類也包含非 AI 用途，無法據此估算跨資料中心互連（DCI）的市場規模。[Ciena 財報](https://investor.ciena.com/news/news-details/2026/Ciena-Reports-Fiscal-Fourth-Quarter-2026-and-Year-End-Financial-Results/default.aspx) · [12/11 日報](https://github.com/gg-dot1980/news-room/blob/914b0a4cc685aab16dba6fdf7b6073b424ecb9ac/chatgpt/ai-news/ai-news-daily-2026-12-11.md)

## 03｜財務、信用與資本效率

【正式】Broadcom 同季營收 354.42 億美元、自由現金流 133.44 億美元（原表分別為 US$35,442 million、US$13,344 million），比率約 37.7%。下游業者還要負擔機房、供電及設備折舊，不能直接套用晶片商的現金回收率。[SEC 財報](https://www.sec.gov/Archives/edgar/data/1730168/000173016826000089/avgo-11012026x8kxex99.htm)

【正式】CoreWeave 12 月 7 日公布逾 US$9.5 billion（95 億美元）的母公司與資產層級融資安排，含 US$3 billion 股票及認股權證方案。公司預期可滿足既有訂單至 2027 年所需的剩餘母公司資金。仍要核對資金到位、稀釋、工程及客戶履約，不能將整筆金額當作可自由支用現金。[CoreWeave 公告](https://coreweave.com/news/coreweave-advances-financing-strategy-to-fund-existing-backlog-through-2027) · [12/09 日報](https://github.com/gg-dot1980/news-room/blob/914b0a4cc685aab16dba6fdf7b6073b424ecb9ac/chatgpt/ai-news/ai-news-daily-2026-12-09.md)

【缺漏】本週缺一致口徑的 12 季財務、雲端算力業者信用利差、GPU 租金及實際通電容量，無法量化信用風險變化。

## 04｜企業與價值鏈影響

【新增查證】12 月 11 日日報將毛利影響列為近似。Ciena 財報明載第四季約 3.4 個百分點的影響，主因是非現金庫存費用，集中於路由、交換與舊款 6500 產品。後續應分產品看存貨與毛利，避免把舊產品減損解讀成新一代光網訂單取消。[Ciena 財報](https://investor.ciena.com/news/news-details/2026/Ciena-Reports-Fiscal-Fourth-Quarter-2026-and-Year-End-Financial-Results/default.aspx) · [12/11 日報](https://github.com/gg-dot1980/news-room/blob/914b0a4cc685aab16dba6fdf7b6073b424ecb9ac/chatgpt/ai-news/ai-news-daily-2026-12-11.md)

【推論】智邦要看開放交換器能否從站內延伸至跨站設備；Celestica 則要拆分客製網路平台與運算整合的毛利貢獻。兩者均缺新增訂單證據。台灣伺服器代工廠還須比對應收、存貨與短借；比較集團規模時，緯創合併營收不可再加緯穎。

## 05｜長期假設、情境與反證

【推論】情境 A 有需求擴張線索，尚不能外推整體算力增幅。B 的十倍效率與 C 的三倍零件價格缺可比樣本。D 的近期融資壓力可能緩和，但若通電延誤、租金走低且利差擴大，仍會壓縮償債現金流。

【假設】E、F 的關鍵在跨站調度能否提高利用率。若相同延遲和可靠性下，新增頻寬、備援及營運成本抵銷提前上線收益，離散式算力的成本優勢就會削弱。現有資料尚無法確認 AI CDN 可獨立獲利。

## 06｜下週觀察重點

1. Ciena 路由、交換及舊產品存貨費用是否再現，毛利與營業現金流是否同步改善。
2. Broadcom 客製晶片量產與實際工作量占比，區分新增需求及 GPU 替代。
3. CoreWeave 融資交割、實際通電 MW 與開始計費日期是否一致。
4. 智邦與 Celestica 的跨站收入、絕對毛利及應收天數，檢驗成長是否轉化為現金。

---

<!--
period_start: 2026-12-05 00:00:00 +08:00
period_end: 2026-12-11 19:00:00 +08:00
timezone: Asia/Taipei
generated_at: 2026-12-26 08:44:35 +08:00
data_cutoff: 2026-12-26 08:44:35 +08:00
scheduled_time: N/A
execution_type: manual
run_id: unknown
prompt_version: 2026-12-22 19:23:56 +08:00
source_snapshot: c5793b946e194c6cec4843703772b3b977b0da60
coverage: 7/7 days, 8 reports, 4 retrospective days
status: partial
-->

# AI 基礎建設週報｜2026 年 12 月 5–11 日（補充版）

## 01｜本週總覽

**黃燈｜警戒，補查後維持原判斷。** 5–8 日補編補上雲端業者、晶片商和機房業者的資金差異。9 日兩份報告分別保留，10–11 日的財報接續驗證。首期沒有可比前週。新證據顯示，快速成長能為上游帶來現金，但機房在開始收租前仍需要過橋資金。

台北 12/5 00:00 至 12/11 19:00。2026-12-26 08:44:35 台北補查。應有 7 日，讀回 7 日、8 個正文區塊，無缺日。依執行識別及正文去重，同一事件合併。納入事後補編，不代表當時全數交付。研究部分完成。

日報快照　[12/5](https://github.com/gg-dot1980/news-room/blob/c5793b946e194c6cec4843703772b3b977b0da60/chatgpt/ai-news/ai-news-daily-2026-12-05.md) · [12/6](https://github.com/gg-dot1980/news-room/blob/c5793b946e194c6cec4843703772b3b977b0da60/chatgpt/ai-news/ai-news-daily-2026-12-06.md) · [12/7](https://github.com/gg-dot1980/news-room/blob/c5793b946e194c6cec4843703772b3b977b0da60/chatgpt/ai-news/ai-news-daily-2026-12-07.md) · [12/8](https://github.com/gg-dot1980/news-room/blob/c5793b946e194c6cec4843703772b3b977b0da60/chatgpt/ai-news/ai-news-daily-2026-12-08.md) · [12/9](https://github.com/gg-dot1980/news-room/blob/c5793b946e194c6cec4843703772b3b977b0da60/chatgpt/ai-news/ai-news-daily-2026-12-09.md) · [12/10](https://github.com/gg-dot1980/news-room/blob/c5793b946e194c6cec4843703772b3b977b0da60/chatgpt/ai-news/ai-news-daily-2026-12-10.md) · [12/11](https://github.com/gg-dot1980/news-room/blob/c5793b946e194c6cec4843703772b3b977b0da60/chatgpt/ai-news/ai-news-daily-2026-12-11.md)

## 02｜產業與技術演進

5 日的 [AWS 測試](https://www.aboutamazon.com/news/aws/aws-trainium3sr-ai-inference-chip)顯示，Ergo 分開處理輸入與生成後，最高輸出每秒 2,200 個 token。這是特定程式模型的有限預覽。7 日的[輝達財報](https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-Announces-Financial-Results-for-Third-Quarter-Fiscal-2027/default.aspx)則確認 Vera Rubin NVL72 開始出貨。兩者分別衡量單一任務速度與商品交付，都沒有揭露用戶實際採用率。

9 日的[巴西部署協議](https://www.cerebras.ai/press-release/scala-data-centers-to-host-cerebras-first-ai-inference-deployment-in-brazil)支持推論運算靠近使用者的方向。10 日追蹤的 [Broadcom 財報](https://www.sec.gov/Archives/edgar/data/1730168/000173016826000089/avgo-11012026x8kxex99.htm)列出財年第四季 AI 半導體營收 223 億美元、年增 245%。這項分類包括多類晶片，不能直接換算客製運算取代 GPU 的比例。

## 03｜財務、信用與資本效率

5 日[亞馬遜](https://ir.aboutamazon.com/news-release/news-release-details/2026/Amazon-com-Announces-Third-Quarter-Results/default.aspx)近十二個月自由現金流負 424 億美元。6 日 [Marvell](https://investor.marvell.com/sec-filings/all-sec-filings/content/0001104659-26-133339/tm2630963d1_ex99-1.htm)當季營運現金流減設備購置仍有 5.94 億美元。兩家公司會計期間和營運模式不同，能確定的是設備買方與賣方的現金方向可以相反。

8 日 [Applied Digital](https://www.sec.gov/Archives/edgar/data/1144879/000149315226055548/ex99-2.htm)提出為 150 MW 機房發債。**12/26 新增查證**，美國 12/8 [定價公告](https://ir.applieddigital.com/_assets/_cc772f42469f97520cfdff3bc17c4413/appliedblockchaininc/news/2026-12-08_Applied_Digital_Announces_Pricing_of_1_49_Billion__168.pdf#page=1)列票息 8.5%、發行價為面額 95.607%。14.9 億美元面額乘以發行價，扣費前約 14.25 億，每年票息約 1.27 億。另須清償過橋貸款及提存準備，實際工程款更少。原日報未提前採用這項定價。

9 日所列 [CoreWeave 融資](https://coreweave.com/news/coreweave-advances-financing-strategy-to-fund-existing-backlog-through-2027)逾 95 億美元，包含股權工具。比較融資能力要看提款條件、稀釋與到期日，不宜把一攬子安排當成現金。

## 04｜企業與價值鏈影響

**新增查證**，輝達 [10-Q 申報時間](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000101/0001045810-26-000101-index.htm)為美東 12/9 16:41，台北已是 10 日。[季報](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000101/nvda-20261025.htm)列兩家直接客戶占期末應收 18% 和 17%，部分投資級客戶可獲 90 天至一年的帳期。直接客戶包括代工與通路，不能指認最終買家。11 日 [Ciena](https://investor.ciena.com/news/news-details/2026/Ciena-Reports-Fiscal-Fourth-Quarter-2026-and-Year-End-Financial-Results/default.aspx)舊產品等庫存費用拖累毛利約 3.4 個百分點，與高速光網擴張可同時發生。

**12/9 四處缺引文補查**。以下為重新比對的資料，原引用識別碼無法還原。

- [三星與 Modexus 聯合公告](https://www.sec.gov/Archives/edgar/data/67347/000110465926135801/tm2631533d6_ex99-1.htm)確認約 145 億美元股權價值。[路透摘要](https://www.reuters.com/legal/transactional/samsung-electronics-buy-modexus-solutions-145-billion-2026-12-08/)稱約為預估 2027 財年 EBITDA 的 30 倍，倍數列近似。
- [韓國媒體](https://biz.chosun.com/en/en-it/2026/12/09/O5DK2ZZQLBFBFGTE5UOIAUIGFY/)報導三家電信商展示 AI 網路，[Nokia](https://www.nokia.com/newsroom/nokia-and-sk-telecom-collaborate-on-ran-digital-twin-using-nvidia-technology-to-advance-ai-native-networks/)確認與 SK 電信合作無線接取網數位分身，不能據此認列商用訂單。
- [W.Media](https://w.media/reech-corporations-group-signs-heads-of-terms-for-us-2-8-billion-260-mw-ai-data-center-in-vietnam/)報導越南 260 MW、28 億美元屬初步協議，未確認動工。
- [金融時報摘要](https://www.ft.com/content/4065e1bf-9a55-4370-a3b1-74a0191481a9)引 Cleanview 估美國約 90 GW 表後發電在開發中。全文未能讀取，規劃量列近似，未計入可用供電。

## 05｜長期假設、情境與反證

【推論】晶片與網路成長支持需求擴張。若生成加速卻增加昂貴的專用晶片，整體任務成本未必按比例降低。只有同品質、同服務延遲的端到端成本同步改善，才支持擴大部署。若發債折價加深且通電延後，即使需求強也可能耗盡準備金。反過來，客戶預付及準時驗收會降低壓力。

## 06｜下週觀察重點

以下保留該週末的驗證方向，後續結果另看下一期。
 
1. 查長債交割淨額、過橋還款與可施工現金。
2. 比較實際通電容量與租金起算日，另查 GPU 長約成交價。
3. 對照舊款庫存費用與新一代高速埠出貨。
4. 查雲端客戶付款天數及代工廠短借，避免用單一供應商推論整體信用。
