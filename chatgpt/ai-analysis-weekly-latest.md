<!--
period_start: 2026-12-19 00:00:00 +08:00
period_end: 2026-12-25 19:00:00 +08:00
timezone: Asia/Taipei
generated_at: 2026-12-26 08:45:23 +08:00
data_cutoff: 2026-12-26 08:45:23 +08:00
scheduled_time: N/A
execution_type: manual
run_id: unknown
prompt_version: 2026-12-22 19:23:56 +08:00
source_snapshot: c5793b946e194c6cec4843703772b3b977b0da60
coverage: 7/7 days, 8 reports, 4 retrospective days
status: partial
-->

# AI 基礎建設週報｜2026 年 12 月 19–25 日（事後補編）

## 01｜本週總覽

**黃燈｜警戒，與[前週](https://github.com/gg-dot1980/news-room/blob/c5793b946e194c6cec4843703772b3b977b0da60/chatgpt/ai-analysis-weekly/ai-analysis-weekly-2026-12-18.md)相同。** 前週關注設備付款早於驗收，本週可進一步判斷誰負擔閒置成本。按實際時數收費，機器閒著就少收錢。固定容量起租後，風險移向租戶。若工程尚未交付，地主仍須先墊工程款。

19 日由 21 日補編，23–25 日由 26 日補編。19、20 日重複的 Digi Power X 與 IREN 各計一案，22 日下午合約和晚間推論測試分列。

台北 12/19 00:00 至 12/25 19:00。2026-12-26 08:45:23 台北補查。應有 7 日，讀回 7 日、8 個正文區塊，無缺日。依執行識別及正文去重，同一事件合併。納入事後補編，不代表當時全數交付。研究部分完成。

日報快照　[12/19](https://github.com/gg-dot1980/news-room/blob/c5793b946e194c6cec4843703772b3b977b0da60/chatgpt/ai-news/ai-news-daily-2026-12-19.md) · [12/20](https://github.com/gg-dot1980/news-room/blob/c5793b946e194c6cec4843703772b3b977b0da60/chatgpt/ai-news/ai-news-daily-2026-12-20.md) · [12/21](https://github.com/gg-dot1980/news-room/blob/c5793b946e194c6cec4843703772b3b977b0da60/chatgpt/ai-news/ai-news-daily-2026-12-21.md) · [12/22](https://github.com/gg-dot1980/news-room/blob/c5793b946e194c6cec4843703772b3b977b0da60/chatgpt/ai-news/ai-news-daily-2026-12-22.md) · [12/23](https://github.com/gg-dot1980/news-room/blob/c5793b946e194c6cec4843703772b3b977b0da60/chatgpt/ai-news/ai-news-daily-2026-12-23.md) · [12/24](https://github.com/gg-dot1980/news-room/blob/c5793b946e194c6cec4843703772b3b977b0da60/chatgpt/ai-news/ai-news-daily-2026-12-24.md) · [12/25](https://github.com/gg-dot1980/news-room/blob/c5793b946e194c6cec4843703772b3b977b0da60/chatgpt/ai-news/ai-news-daily-2026-12-25.md)

## 02｜產業與技術演進

19–20 日，[IREN 德州四案](https://iren.gcs-web.com/static-files/aeb3649c-c09b-4d94-a319-1707f1143354#page=1)有 3.2 GW 納入電網規劃，內含既有 0.6 GW。25 日的[阿曼 Firq 機房](https://www.globenewswire.com/news-release/2026/12/24/3427303/0/en/otech-launches-new-data-center-as-omantel-group-accelerates-digital-infrastructure-investments.html?utm_s%E2%80%A6%E2%80%A6%E2%80%A6%E2%80%A6%E2%80%A6%E2%80%A6%E2%80%A6%E2%80%A6=%5Bobject%2BObject%5D)已部署主權雲，但 10 MW 是可擴上限。Salalah 的 150 MW 仍屬另一計畫。小站能滿足資料落地要求，尚無跨站轉派任務帶來額外收入的證據。

22–23 日，[OpenAI](https://openai.com/index/voyager/) 的 GPT-Ada 編寫推論核心，被測模型為 Kimi K3.1 Pro。12/26 複核 [GB300 原測試](https://inferencex.semianalysis.com/news/2026-12-21-kimi-k31-pro-gb300-gpt-ada)，每人每秒 500 個 token 時，每單位總持有成本的效能為 Vera Rubin 最佳公開實作的 2.10 倍。[MI355X](https://inferencex.semianalysis.com/news/2026-12-21-kimi-k31-pro-mi355x-gpt-ada)在 571 時則為 GB300 最佳公開實作的 2.09 倍。兩者速度與比較對象都不同。轉載的同卡吞吐 4.64 倍仍缺可重跑設定。

[TokenSpeed](https://inferencex.semianalysis.com/news/2026-12-21-kimi-k31-pro-gb300-tokenspeed)同款 GB300 的峰值提高約 18%，固定服務速度後幅度又不同。這支持軟體能釋放既有算力，未證實可普遍跨模型移植或正式部署節省相同比例的電力。

## 03｜財務、信用與資本效率

20 日[央行樣本](https://www.cbc.gov.tw/tw/dl-231274-ff51da96a9e446a2b75558c072272e6e.html#page=72)顯示，台灣十二家伺服器及晶片設計服務商前三季自由現金流年減新台幣 8,262 億元，約 86% 來自營運現金流惡化。21 日 [Oracle 財報](https://www.sec.gov/Archives/edgar/data/1341439/000119312526495937/orcl-ex99_1.htm)的單季營運現金流只涵蓋資本支出約 20.8%，前季有預收款墊高比較基期。

23 日 [WhiteFiber](https://www.sec.gov/Archives/edgar/data/2042022/000121390026131969/ea031635701ex99-1.htm)已從 3 億美元承諾取得 2 億。[Duos](https://www.sec.gov/Archives/edgar/data/1396536/000107997326001654/duot_8k.htm)的 5,000 萬美元過橋安排先付 3,000 萬，餘款附條件，90 天到期。25 日回查 [CoreWeave 五年信用交換](https://irates.today/name/coreweave.html)，15 至 22 日下降 181.3 基點至 1,103.8，但末日僅一筆，23、24 日缺值。融資改善仍需更多成交佐證。

## 04｜企業與價值鏈影響

22 日[建準美國子公司合約](https://www.sec.gov/Archives/edgar/data/2109869/000182912626012515/exascalelabs_ex10-16.htm)按分配的 GPU 時數結算，三年名目服務費覆蓋採購額需約 71.3% 利用率，尚未計入資金成本和設備殘值。24 日 [New Era 租約](https://www.sec.gov/Archives/edgar/data/2028336/000119312526507404/nuai-20261222.htm)則在起租後按 180 MW 全額計租，交地前的資金風險仍在地主。

**12/26 新增查證**，緯穎（6669）第三季簡化自由現金流轉正 15.4 億元，短借卻季增約 476.4 億元。存貨與應收合計增加約 1,310 億，部分由應付增加約 852 億抵銷。不能把當季轉正視為已不需融資，詳見附表。

## 05｜長期假設、情境與反證

【假設】若每項任務耗用的卡時下降兩成，工作量須增加 25% 才能維持原計費卡時。若同時租金走低，僅恢復原卡時還不夠。20、25 日對照 [CCIR](https://ccir.io/rates)，美歐保證供應 B200 新型算力雲每卡小時由 12/18 的 8.57 降至 12/24 的 8.52 美元，大型雲維持 14.24。這兩個樣本不足以證明長約降價或設備殘值下跌。

## 06｜下週觀察重點

1. 查 Duos 抵押及長貸交割，與短債期限對照。
2. 核對 WhiteFiber 後續動款條件與已計費容量。
3. 追蹤相同延遲與品質下的每項任務耗電、卡時及實收租金。
4. 查代工廠應收帳齡、存貨去化與短借是否同步下降。建準預計 2027/1/31 開始服務，當前缺實收及利用率。

### 補查附表｜緯穎十二季營運資金與現金流

【正式財報、衍生計算】新台幣億元。點季度可查合併財報。前四欄為季末存貨、應收帳款淨額含關係人（1170＋1180）、應付票據及帳款含關係人（2170＋2180）、短期借款。後三欄為單季營運現金流、取得不動產廠房設備的現金支出、兩者相減的簡化自由現金流。未納預付設備款及無形資產，與其他統計定義可能不同。

|季度|存貨|應收|應付|短借|營運現金流|設備支出|自由現金流|
|---|---:|---:|---:|---:|---:|---:|---:|
|[2023Q4](https://www.wiwynn.com/hubfs/Investors/Financial_Report/2023Q4_WYHQ_FS_CH.pdf)|301.8|103.6|201.7|3.8|222.0|11.2|210.8|
|[2024Q1](https://www.wiwynn.com/hubfs/Investors/Financial_Report/2024Q1_WYHQ_FS_CH.pdf)|486.5|216.8|349.5|9.4|-87.0|9.7|-96.7|
|[2024Q2](https://www.wiwynn.com/hubfs/Investors/Financial_Report/2024Q2_WYHQ_FS_CH.pdf)|696.9|186.1|409.1|56.5|-57.4|7.6|-65.1|
|[2024Q3](https://www.wiwynn.com/hubfs/Investors/Financial_Report/2024Q3_WYHQ_FS_CH.pdf)|703.5|422.4|471.1|19.5|-121.6|8.4|-130.0|
|[2024Q4](https://www.wiwynn.com/hubfs/Investors/Financial_Report/2024Q4_WYHQ_FS_CH.pdf)|862.1|376.5|535.9|14.0|66.1|10.7|55.4|
|[2025Q1](https://www.wiwynn.com/hubfs/Investors/Financial_Report/2025Q1_WYHQ_FS_CH.pdf)|1240.7|728.1|879.8|289.9|-258.6|15.7|-274.3|
|[2025Q2](https://www.wiwynn.com/hubfs/Investors/Financial_Report/2025Q2_WYHQ_FS_CH.pdf)|1267.5|758.9|943.4|382.8|90.3|37.7|52.6|
|[2025Q3](https://www.wiwynn.com/hubfs/Investors/Financial_Report/2025Q3_WYHQ_FS_CH.pdf)|1564.2|739.9|1058.4|360.3|38.5|15.6|22.9|
|[2025Q4](https://www.wiwynn.com/hubfs/Investors/Financial_Report/2025Q4_WYHQ_FS_CH.pdf)|1362.6|768.9|793.7|684.7|123.6|46.7|76.9|
|[2026Q1](https://www.wiwynn.com/hubfs/Investors/Financial_Report/2026Q1_WYHQ_FS_CH.pdf)|2291.7|918.0|1525.9|721.9|-161.5|38.7|-200.3|
|[2026Q2](https://www.wiwynn.com/hubfs/Investors/Financial_Report/2026Q2_WYHQ_FS_CH.pdf)|2074.4|843.3|1562.0|766.2|-454.1|40.8|-495.0|
|[2026Q3](https://www.wiwynn.com/hubfs/Investors/Financial_Report/2026Q3_WYHQ_FS_CH.pdf)|3084.2|1143.6|2414.2|1242.6|47.3|31.9|15.4|

流量採年初累計減前季累計，第一季直接使用，第四季取全年減前三季。起點另用 [2023 前三季](https://www.wiwynn.com/hubfs/Investors/Financial_Report/2023Q3_WYHQ_FS_CH.pdf)。先以千元相減再四捨五入。2026 前三季營運現金流負 568.4 億、取得設備支出 111.4 億，簡化自由現金流負 679.8 億。其他應收款未混入銷貨應收。這是一家公司，不能重複加到緯創合併或央行樣本。其他廠商同口徑十二季及客供料拆分仍缺。

[歷史週報](ai-analysis-weekly/ai-analysis-weekly-2026-12-25.md)
