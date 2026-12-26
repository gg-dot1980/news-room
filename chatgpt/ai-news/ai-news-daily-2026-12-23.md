<!--
report_date: 2026-12-23
timezone: Asia/Taipei
system: ChatGPT
model: unknown
reasoning_effort: unknown
execution_type: manual
scheduled_time: N/A
generated_at: 2026-12-26 08:39:08 +08:00
data_cutoff: 2026-12-23 19:00:00 +08:00
prompt_version: 2026-12-22 19:23:56 +08:00
run_id: unknown
substantive: true
independent: true
referenced: none
-->

# AI 基礎建設策略日報｜2026-12-23（事後補編）

> 12/26 手動補查，資料界線為當日台北 19:00。沿用 12/22 版研究方法，不計定時交付。

## 01｜今日總覽

**黃燈｜警戒，延續昨日。** 台灣接單強，推論軟體也讓同一張卡能服務更多請求，但兩座美國機房取得現金的速度差很多。判斷伺服器訂單能否轉為收款，先比對設備付款日和貸款撥付條件。

## 02｜產業與技術演進

【正式】[經濟部 12/22](https://www.moea.gov.tw/mns/populace/news/News.aspx?kind=1&menu_id=40&news_id=124900)公布台灣 11 月外銷訂單 1,309.8 億美元，年增 79.4%、月增 5.8%。這是全產業訂單金額，含產品組合和價格變動，無法據此推算 GPU 出貨量。

【近似】[InferenceX 12/21](https://inferencex.semianalysis.com/news/2026-12-21-kimi-k31-pro-gb300-tokenspeed)在 GB300 NVL72 上跑 Kimi K3.1 Pro，TokenSpeed 新增三組搭配 DSpark 的 FP4 設定。對比 12/15，每卡峰值從每秒 61,029 升至 71,992 tokens，增約 18%。固定 P90 每人每秒 100 或 150 tokens 時，每卡吞吐分別為原先 1.54、1.32 倍。這是另一套軟體曲線，不能與 GPT-Ada 的結果相乘。

## 03｜財務及信用風險

【正式】[WhiteFiber 12/22](https://www.sec.gov/Archives/edgar/data/2042022/000121390026131969/ea031635701ex99-1.htm)的 NC-1 已交付 40 MW IT 容量，3 億美元貸款承諾中已取得 2 億，其餘 1 億須符合條件，預計 2027 年第二季初動用。

[Duos 同日公告](https://www.globenewswire.com/news-release/2026/12/22/3425867/12618/en/duos-technologies-closed-50-million-non-dilutive-bridge-financing-to-accelerate-20-mw-data-center-campus.html)的 20 MW 專案有十年合約，但[申報文件](https://www.sec.gov/Archives/edgar/data/1396536/000107997326001654/duot_8k.htm)顯示，5,000 萬美元過橋交易的票據面額為 5,409.4 萬，交割安排先付 3,000 萬，其餘三批與設定抵押等條件相關。90 天到期，償還另收 7.5% 費用，符合條件展延亦收費。即使租約總額逾 4 億美元，短債仍可能比機房投運更早到期。

## 04｜企業影響分析

|企業|短期影響|長期策略|
|---|---|---|
|WhiteFiber（WYFI）|首筆資金已入帳|以交付換取後續提款資格|
|Duos（DUOT）|須先完成抵押手續|用長貸匹配十年收入|
|輝達（NVDA）|既有卡可提高吞吐|升級誘因取決於每瓦服務量|

## 05｜情境與長期趨勢更新

【推論】需求旺盛、工期延誤引發資金斷鏈的風險，集中在先付設備款、後收租的開發商。NC-1 已交付並取得資金，削弱全面斷鏈的推論。若 Duos 在首個到期日前辦妥長貸，個案風險也應下調。

## 06｜下一步觀察重點

1. 查 Duos 三批款項與長貸實際交割日期。
2. 【缺漏】追蹤相同服務延遲下的每百萬輸出成本、正式部署用量與耗電，驗證效率能否轉為毛利。
