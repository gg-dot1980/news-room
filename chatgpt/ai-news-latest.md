<!--
report_date: 2026-12-26
timezone: Asia/Taipei
system: ChatGPT
model: gpt-6.2-sol
reasoning_effort: unknown
execution_type: scheduled
scheduled_time: 2026-12-26 16:00:00 +08:00
generated_at: 2026-12-26 16:07:15 +08:00
data_cutoff: 2026-12-26 16:07:15 +08:00
prompt_version: 2026-12-22 19:23:56 +08:00
run_id: 34e37985-7690-8329-b72c-bc19452377fd
substantive: true
independent: true
referenced: none
-->

# AI 基礎建設策略日報｜2026 年 12 月 26 日

## 01｜今日總覽

**黃燈｜警戒，與昨日相同。** 集邦下修 2027 年 AI 伺服器出貨成長預測，零組件供應與交付仍有壓力。Digi Power X 的正式租約揭露預付款低於先前公告估計，且分兩期支付。推論效率已有特定測試成果，全站用電和實收租金仍缺可比資料。截至台北 16:07。

## 02｜產業與技術演進

【近似】集邦 12/23 將全球 AI 伺服器出貨年增預測下修至 2027 年 28–29%、2028 年約 8%，理由包括出口限制不確定性、HBM 與其他零組件供應，以及整櫃組裝週期。這是出貨預測。GPU 卡數、網路埠數與實際通電量仍需分別追蹤。[集邦](https://www.trendforce.com/presscenter/news/20261223-13370.html)

【近似】CoreWeave 12 月回顧引用 9 月 MLPerf v6.1。GB300 NVL72 執行 GPT-OSS-120B，在 Server 模式達每卡每秒 16,118 tokens。GPT-Ada 案測 Kimi K3.1 Pro，模型與服務條件不同。複核 Voyager 與 InferenceX 後，尚未查得可重跑的跨模型復現或正式部署效益。[CoreWeave](https://www.coreweave.com/blog/coreweave-leads-cloud-providers-in-mlperf-r-inference-v6-1-performance-with-nvidia-blackwell-ultra) · [OpenAI](https://openai.com/index/voyager/) · [InferenceX](https://inferencex.semianalysis.com/news/2026-12-21-kimi-k31-pro-gb300-gpt-ada)

## 03｜財務及信用風險

【正式】Digi Power X 的監管附件列明，Modal Labs 租用 Buffalo 的 8 櫃、576 顆 Rubin GPU，五年合約總額 1.716 億美元。預付款為 4,288.896 萬美元，比先前公告約 4,500 萬少約 211 萬。兩期各 2,144.448 萬，第二期綁定整個叢集的就緒通知。預付按月抵租，實際入帳待核。全叢集目標 2027/6/15 開始服務，已驗收節點可按比例先計費。逾合約期限，未驗收節點可能被剔除並減少月租。[SEC 合約第 2、4 節](https://www.sec.gov/Archives/edgar/data/1854368/000121390026132452/ea031607401ex10-1.htm)

【缺漏】CCIR 最新可核對樣本仍為 12/24 報價。CoreWeave 五年信用交換未取得 12/22 後新成交，其他代工廠同口徑十二季資料仍待補。[GPU 報價](https://ccir.io/rates) · [信用成交](https://irates.today/name/coreweave.html)

## 04｜企業影響分析

| 企業 | 短期財務 | 長期觀察 |
|---|---|---|
| Digi Power X（DGXX） | 預付分期，仍有施工墊款 | 以通電、驗收及收款核對資本回收 |
| 緯穎（6669）、廣達（2382） | 整櫃交期可能推後收款 | 比較客供料比例與應收天數 |
| 智邦（2345）、Celestica（CLS） | 本案未確認供應關係 | 比對高速埠實際啟用量與毛利 |

## 05｜情境與長期趨勢更新

【推論】AI 需求旺盛但建設延誤可能引發資金斷鏈。分批驗收讓部分租金提前開始，整站延期仍可能推遲第二期預付款。反證是工程按期取得就緒通知且實際收款跟上設備付款。【假設】若全站每卡吞吐提高 20%、服務品質不變，工作量也需增加 20% 才能維持原卡時。現有單模型測試不足以套用全站。

## 06｜下一步觀察重點

1. 查 Digi Power X 兩期預付入帳、已通電容量和各櫃驗收時間。
2. 追蹤台廠交貨後的應收、存貨及短借，確認預測下修是否傳到現金流。
3. 比較同模型、精度、延遲與併發下的每項成功任務耗電，追查正式部署用量。

[正式歷史歸檔](ai-news/ai-news-daily-2026-12-26.md)
