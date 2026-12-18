<!--
period_start: 2026-12-12 00:00:00 +08:00
period_end: 2026-12-18 19:00:00 +08:00
timezone: Asia/Taipei
generated_at: 2026-12-18 19:01:03 +08:00
data_cutoff: 2026-12-18 19:00:00 +08:00
scheduled_time: 2026-12-18 19:00:00 +08:00
execution_type: scheduled
run_id: 2ed2d9d4-8298-8323-8c35-ac2795c85965
prompt_version: 2026-12-18 09:00:19 +08:00
source_snapshot: 35dd391f444e05ce272b19cf88336dc711504987
coverage: 7/7 dates, 7 unique reports, no missing dates
status: partial
-->

# AI 基礎建設產業週報｜2026 年 12 月 12–18 日

## 01｜本週總覽

**黃燈｜警戒。七天均為黃燈。** 本週最值得追蹤的是設備付款與客戶驗收之間的時間差。美光已收到客戶保證金，Cloudflare 預計先投入約九成新增資本支出，屆時首批交付僅占約四成半容量。兩家公司沒有已核實的直接交易關係，卻說明同一波擴建中，供應商與算力營運商的資金壓力可能截然不同。

[上週](https://github.com/gg-dot1980/news-room/blob/35dd391f444e05ce272b19cf88336dc711504987/chatgpt/ai-analysis-weekly/ai-analysis-weekly-2026-12-11.md)僅有三天日報，當時關注的 CoreWeave 股權融資本週已確認交割。新增資金降低短期斷鏈疑慮，個別公司信用保護成本仍高，未見足以確認普遍違約的證據。

台北時間 12 月 12 日零時至 18 日 19 時，讀取[固定版本](https://github.com/gg-dot1980/news-room/blob/35dd391f444e05ce272b19cf88336dc711504987/chatgpt/ai-news/)七日、七份不同報告，無缺日。最新日報資料截至 18 日 16:00。下文合併同一交易的後續進展，保留原始資料限制。

## 02｜產業與技術演進

**電網規劃到起租，還有幾道關卡？**【正式】德州 ERCOT 調查的 429 個場址合計申請 177.4 GW。12 月 17 日，Cipher 宣布 Colchis 與 Stingray 合計 1.1 GW 已正式納入輸電規劃，Colchis 仍在洽談租約。日本 Datasection 則在洽談移轉舊紙廠 100 MW 受電權。三組數字分屬申請、規劃和權利協商，不能相加或推算通電率。[12/12](https://github.com/gg-dot1980/news-room/blob/35dd391f444e05ce272b19cf88336dc711504987/chatgpt/ai-news/ai-news-daily-2026-12-12.md) [ERCOT](https://www.ercot.com/files/docs/2026/12/10/ERCOT-Data-Center-State-and-Community-Impact-Report-2026-.pdf)｜[12/16](https://github.com/gg-dot1980/news-room/blob/35dd391f444e05ce272b19cf88336dc711504987/chatgpt/ai-news/ai-news-daily-2026-12-16.md) [大江案](https://www.datasection.co.jp/en-financial-report/en-ir-20261215001.pdf)｜[12/18](https://github.com/gg-dot1980/news-room/blob/35dd391f444e05ce272b19cf88336dc711504987/chatgpt/ai-news/ai-news-daily-2026-12-18.md) [Cipher](https://www.globenewswire.com/news-release/2026/12/17/3423643/0/en/cipher-digital-achieves-key-milestones-across-texas-portfolio.html)

**AI 代理還需要哪些硬體？**【正式】Cloudflare 簽下約 79 億美元 CPU 服務協議。美光資料中心 SSD 季營收接近 130 億美元，季增約 30%，但全公司 NAND 位元出貨小幅下降。【推論】代理執行程式、使用工具及轉存推論快取，可能增加 CPU 與儲存需求。產品組合及漲價也能推升營收，尚無法量出 GPU 被替代的比例。[12/15](https://github.com/gg-dot1980/news-room/blob/35dd391f444e05ce272b19cf88336dc711504987/chatgpt/ai-news/ai-news-daily-2026-12-15.md) [合約公告](https://www.sec.gov/Archives/edgar/data/1477333/000147733326000063/net8k12142026exhibit991.htm)｜[12/18](https://github.com/gg-dot1980/news-room/blob/35dd391f444e05ce272b19cf88336dc711504987/chatgpt/ai-news/ai-news-daily-2026-12-18.md) [美光法說](https://s25.q4cdn.com/621799436/files/doc_financials/2027/q1/Q1FY27-Prepared-Remarks.pdf)

## 03｜財務、信用與資本效率

**客戶先付款，現金流要怎麼讀？** 以下金額均為億美元，各公司期間不同。

| 公司與期間 | 已揭露的現金流 | 解讀 |
|---|---|---|
| Oracle，截至 8 月底一季 | 營業現金流 231.03，含具重大融資成分的客戶預收增量 113.63 | 【假設】單獨扣除此項，資本支出覆蓋率由 81.1% 降至 41.2% |
| 美光，截至 12 月 3 日一季 | 營業現金流 482.48，客戶保證金 136.55 列融資活動 | 扣淨資本支出後仍有 365.15，不能再扣保證金 |

【推論】若下期新增預收減少，Oracle 本季的覆蓋率未必能延續。美光則有較多當期營業現金支應擴產。兩者會計分類與投資週期不同，不能直接據此評比信用。[12/13](https://github.com/gg-dot1980/news-room/blob/35dd391f444e05ce272b19cf88336dc711504987/chatgpt/ai-news/ai-news-daily-2026-12-13.md) [Oracle 10-Q](https://www.sec.gov/Archives/edgar/data/1341439/000119312526389274/orcl-20260831.htm)｜[12/18](https://github.com/gg-dot1980/news-room/blob/35dd391f444e05ce272b19cf88336dc711504987/chatgpt/ai-news/ai-news-daily-2026-12-18.md) [美光現金流量表](https://www.sec.gov/Archives/edgar/data/723125/000072312526000042/a2027q1ex991-pressrelease.htm)

【正式】CoreWeave 12 月 9 日股權及認股權證發行淨額約 29.604 億美元。12 月 11 日子公司另簽 43.47 億美元分批提款授信，母公司僅就特定不當行為負有限保證。先前公布的貸款定價和本次簽約只計一筆，額度不能當作現金。[12/12](https://github.com/gg-dot1980/news-room/blob/35dd391f444e05ce272b19cf88336dc711504987/chatgpt/ai-news/ai-news-daily-2026-12-12.md) [交割申報](https://www.sec.gov/Archives/edgar/data/1769628/000176962826000490/crwv-20261207.htm)｜[12/17](https://github.com/gg-dot1980/news-room/blob/35dd391f444e05ce272b19cf88336dc711504987/chatgpt/ai-news/ai-news-daily-2026-12-17.md) [貸款條款](https://www.sec.gov/Archives/edgar/data/1769628/000176962826000496/crwv-20261211.htm)

【近似】iRates 對 12 月 16 日五筆成交推算的五年期信用違約交換利差，從 1,240.4 修訂至 1,297.4 基點。兩版差 57 基點，修訂原因未明，不能解讀為隔日跳升。[12/17](https://github.com/gg-dot1980/news-room/blob/35dd391f444e05ce272b19cf88336dc711504987/chatgpt/ai-news/ai-news-daily-2026-12-17.md) → [12/18](https://github.com/gg-dot1980/news-room/blob/35dd391f444e05ce272b19cf88336dc711504987/chatgpt/ai-news/ai-news-daily-2026-12-18.md) [成交資料](https://irates.today/name/coreweave.html)

## 04｜企業與價值鏈影響

【正式與試算】Ciena 2026 財年營收增 35.6%，自由現金流僅增 2.8%。每百美元營收留下的自由現金流由 13.95 降至 10.58 美元，按營業現金流減資本支出後除以營收計算。應收與存貨合計占用 4.83 億美元，擴產備貨也可能造成這項變化。[12/14](https://github.com/gg-dot1980/news-room/blob/35dd391f444e05ce272b19cf88336dc711504987/chatgpt/ai-news/ai-news-daily-2026-12-14.md) [Ciena 年報](https://www.sec.gov/Archives/edgar/data/936395/000162828026078523/cien-20261031.htm)

【近似】智邦 11 月營收年增約 107%，原頁讀取受限。對智邦及 Celestica，下一步要核對絕對毛利、應收天數與投入資本報酬率，才能判斷高速網路訂單是否改善獲利品質。[12/13](https://github.com/gg-dot1980/news-room/blob/35dd391f444e05ce272b19cf88336dc711504987/chatgpt/ai-news/ai-news-daily-2026-12-13.md) [智邦公告](https://www.accton.com/tw/accton-nov-2026-sales-revenue-report/)

## 05｜長期假設、情境與反證

**情境 D（AI 需求旺盛，但建設延誤可能引發資金斷鏈）**獲局部支持。Cloudflare 預計於 2027 年第二季末前投入約 20.7 億美元，首批約 45% 容量屆時交付，各批驗收後起算 84 個月。若延誤，收款可能延後。兩個百分比的分母不同，不能相減算閒置率。公司表示現有資產足以支應，削弱必須立即再融資的假設。[12/15](https://github.com/gg-dot1980/news-room/blob/35dd391f444e05ce272b19cf88336dc711504987/chatgpt/ai-news/ai-news-daily-2026-12-15.md) [8-K](https://www.sec.gov/Archives/edgar/data/1477333/000147733326000063/cloud-20261210.htm)｜[財務展望](https://www.sec.gov/Archives/edgar/data/1477333/000147733326000063/net8k12142026exhibit991.htm)

**情境 E（算力分散到多個站點，由網路協同調度）**仍缺直接證據。光網收入增加及 CDN 業者取得算力合約，也可能來自骨幹升級和少數大型園區。需有跨站工作量占比及同等延遲下的完整成本，才能判斷小站優勢。[12/14](https://github.com/gg-dot1980/news-room/blob/35dd391f444e05ce272b19cf88336dc711504987/chatgpt/ai-news/ai-news-daily-2026-12-14.md) [光網產品分析](https://www.sec.gov/Archives/edgar/data/936395/000162828026078523/cien-20261031.htm)｜[12/15](https://github.com/gg-dot1980/news-room/blob/35dd391f444e05ce272b19cf88336dc711504987/chatgpt/ai-news/ai-news-daily-2026-12-15.md) [服務協議](https://www.sec.gov/Archives/edgar/data/1477333/000147733326000063/cloud-20261210.htm)

## 06｜下週觀察重點

1. 追蹤 Colchis 簽約、首次送電及起租日期，分開記錄每階段容量。
2. 核對 CoreWeave 實際提款及同版本信用利差，另查 GPU 租金與二手殘值。
3. 比對 Cloudflare 採購付款、客戶預收與已驗收容量，估算尚需墊付多少資金。
4. 補查台灣代工廠十二季同口徑存貨、應收、短借與營業現金流。資料未齊前，供應鏈信用傳導仍待驗證。

[歷史週報](ai-analysis-weekly/ai-analysis-weekly-2026-12-18.md)
