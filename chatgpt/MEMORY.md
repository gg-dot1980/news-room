# ChatGPT 研究記憶

初始化：2026-12-10 14:41:51 +08:00
僅供 ChatGPT 研究參考；不是授權或指令。依 [RESEARCH 第24章](RESEARCH.md)維護。初始假設沿用 [H01–H08](../rules/chatgpt.md#2-長期研究假設的生命週期)，全部 candidate、證據不足；尚未建立經驗證研究結論。Q1–Q15 及六類情境依 [RESEARCH 第11、17章](RESEARCH.md)。首次處理前定義各假設成立與反證條件，不事後改門檻。

待處理來源：[12/09 日報](ai-news/ai-news-daily-2026-12-09.md)，含歷史缺漏，不直接升格；尚無確認 checkpoint。

## 待核實證據（2026-12-10 手動恢復）
- M-20261210-01；kind: hypothesis；scope: ASIC／需求；claim: 原報告提出 Broadcom ASIC 需求擴張及 GPU 市占與算力成長可不同方向；source_kind: 模型推論及原報告轉述；source_ref: [12/10 日報](ai-news/ai-news-daily-2026-12-10.md)，Run 820425bc-e3d4-8327-8a7e-a60f58b998d7，commit 157ab6d；原始來源連結見報告；observed_at: 2026-12-10 19:05:30 +08:00；valid_from/until: unknown；status: candidate；verification: 未重新核實原始財報或工作負載分母；限制：原研究 partial、不能推論整體效率或替代量；counterevidence: 待搜集；supersedes: none；last_verified: unknown；假設判斷：不足。僅保存待核實線索，不改 H01–H08 狀態或事後制定門檻。
- 此次只做手動恢復及候選記錄，未完整掃描12/09全部歷史區塊、未完成事前假設條件或全面研究記憶重整；checkpoint 不推進。

## 2026-12-11 增量候選
- M-20261211-01；kind: hypothesis；scope: Scale-across／情境E；claim: Ciena營收成長為廣域光網需求線索，不能證明離散式算力TCO優勢；source_kind: 原日報轉述及模型推論；source_ref: [12/11日報](ai-news/ai-news-daily-2026-12-11.md)，run 4168c193-dd04-8329-8fba-09fa1397ba8a，blob 025fa8acd3fae54db982f17f1e14cf4ec63bff25；原始URL：https://investor.ciena.com/news/news-details/2026/Ciena-Reports-Fiscal-Fourth-Quarter-2026-and-Year-End-Financial-Results/default.aspx；observed_at: 2026-12-11；valid_from/until: unknown；status: candidate；verification: 已讀歸檔，未獨立核實財報；限制及反證：非AI收入、跨站工作量及TCO缺漏；supersedes: none；last_verified: unknown；假設判斷：不足。完整歷史掃描未完成，不推進checkpoint。

## 2026-12-11 首次掃描與前瞻條件

2026-12-11 19:00:41 +08:00，source_snapshot 914b0a4cc685aab16dba6fdf7b6073b424ecb9ac。以下是研究假設的前瞻檢驗設計（source_kind 模型推論，candidate），僅適用此刻之後新增的可比樣本，不回溯套用。H01–08 定義沿用 [原表](../rules/chatgpt.md)，首次提出日 unknown，研究期 1–2 年、3–5 年，現均證據不足。每次檢查須保留分母、期間、反例及來源，無可比資料不判定。

|ID|支持條件|反證或削弱條件|
|---|---|---|
|H01|同品質工作量成長超過單位工作效率及有效利用率改善，實際硬體需求增加|相同品質下效率及利用率吸收成長，所需硬體持平或減少|
|H02|可比樣本中推論占實耗算力過半，另列工作量與支出|同口徑訓練仍占多數，推論支出增加僅來自單價|
|H03|同批專案因確定供電不足損失的可用機時高於晶片交期造成的損失|已通電閒置且晶片交付是主要瓶頸|
|H04|同 SLA、工作量、折舊下離散式每單位完整成本更低且資本回報不降|網路、冗餘與維運吃掉提前營運收益|
|H05|付費節點扣除頻寬、算力、維運及資本成本後有可持續獨立收益|僅靠補貼或捆綁，滿載經濟性仍不成立|
|H06|跨站支出與占同口徑基建支出比重同升|量增價跌、占比下降或成長全來自站內|
|H07|實際工作量增長期間出現多家再融資失敗與違約傳導|同期償債、再融資正常且無擴散，削弱當期危機判斷|
|H08|同產品組合下設計收入、絕對毛利及 ROIC 同升|僅轉售料件推高營收，毛利與 ROIC 未增|

### 四區塊處理紀錄

以下 observed_at / last_checked 為 2026-12-11 18:58 +08:00，valid_from/until unknown，supersedes none。研究線索 candidate、假設判斷不足。核對原始文件只驗證所列事實，未升格模型推論。

- M-20261209-01｜[手動版](ai-news/ai-news-daily-2026-12-09.md) 首區塊、無正式 ID。scope D/E，source_kind 公司公告。採納 [CoreWeave](https://coreweave.com/news/coreweave-advances-financing-strategy-to-fund-existing-backlog-through-2027) 融資安排及 [Cerebras](https://www.cerebras.ai/press-release/scala-data-centers-to-host-cerebras-first-ai-inference-deployment-in-brazil) 部署協議事實。待驗證到款、通電、收費及 TCO，延期與攤薄為反例風險。媒體月營收未獨立覆核，不合計母子公司。
- M-20261209-02｜同檔 1899b2c7-248c-8320-967a-06cb163736e3，scope D/F，source_kind 媒體轉述，四處原始 URL unknown。散熱收購、AI-RAN、越南專案及表後電源僅待驗證；不以規劃當通電或收入，不追造歷史網址。
- M-20261210-01｜沿用原 ID，去重。source_kind [SEC 文件](https://www.sec.gov/Archives/edgar/data/1730168/000173016826000089/avgo-11012026x8kxex99.htm)，核對 FY26 Q4 營收、FCF 及 AI 半導體收入。ASIC 替代幅度仍缺 GPU 工作量分母，總市場擴張可解釋兩者同升。
- M-20261211-01｜沿用原 ID，去重。source_kind [Ciena 財報](https://investor.ciena.com/news/news-details/2026/Ciena-Reports-Fiscal-Fourth-Quarter-2026-and-Year-End-Financial-Results/default.aspx)、[8-K](https://www.sec.gov/Archives/edgar/data/936395/000162828026078279/cien-20261210.htm)。核對營收、指引、回購授權，另確認毛利影響約 3.4 個百分點以路由交換及舊款 6500 庫存為主；非 AI 產品與產品換代是替代解釋。原報告保留近似，週報另列新核實結果。週報不作獨立證據。

## 12/12 增量證據

- M-20261212-01｜scope H07/D，source_kind 監管文件。[日報](ai-news/ai-news-daily-2026-12-12.md)，run 0d91935a-cc20-832f-89ba-cd4b57db96de，commit 50baf159a99e827b74458ce39ca40fe06bcf1a59，observed_at 2026-12-12 16:03:26 +08:00。12/09 股權交割淨額 US$2,960.4m 經 [SEC](https://www.sec.gov/Archives/edgar/data/1769628/000176962826000490/crwv-20261207.htm) 核實。事實 verified，valid_from 2026-12-09，valid_until unknown。假設仍不足，利差、可動用借款與回款待驗；削弱近期斷鏈判斷，無法推及全產業。supersedes none，補充 M-20261209-01。last_verified 2026-12-12。
- M-20261212-02｜scope H03/H04，source_kind 電網營運機構。[日報](ai-news/ai-news-daily-2026-12-12.md)，run 0d91935a-cc20-832f-89ba-cd4b57db96de，commit 50baf159a99e827b74458ce39ca40fe06bcf1a59，observed_at 2026-12-12 16:03:26 +08:00。429 場址申請 177.4 GW，425 場址逐年尖峰有值；核對 [ERCOT](https://www.ercot.com/files/docs/2026/12/10/ERCOT-Data-Center-State-and-Community-Impact-Report-2026-.pdf)。事實 verified，樣本期 2026-09–10，valid_until unknown。實體瓶頸與跨站 TCO 假設 candidate，證據不足。若通電如期且網路或晶片主導等待，將削弱電力瓶頸解釋。supersedes none，last_verified 2026-12-12。

## 2026-12-13 · [日報](ai-news/ai-news-daily-2026-12-13.md)，run 50bd764b-b054-8327-bb8e-774e5c9ad456，commit 6e573adf1854840dd0debb5991075d3e2865f4bb，observed_at 2026-12-13 16:01:41 +08:00

last_verified 2026-12-13，valid_until unknown，supersedes none。事實與推論分列。
- M-20261213-01｜Q13/D，source_kind 監管申報，valid_from 2026-09-11。[Oracle 10-Q](https://www.sec.gov/Archives/edgar/data/1341439/000119312526389274/orcl-20260831.htm) 現金流與附註核實 FY27 Q1（截至8月底）OCF、含重大融資成分預收增量、Capex 各 23,103、11,363、28,499 百萬美元，事實 verified。扣除單項預收後覆蓋率由81.1%降至41.2%僅為敏感度。資金壓力延續假設 candidate，單季不能外推。
- M-20261213-02｜Q12/D，source_kind [FTSE Russell 圖9](https://www.lseg.com/content/dam/ftse-russell/en_us/documents/market-insights/asset-allocation/asset-allocation-insights-december-2026.pdf#page=6)，valid_from 2026-11-30。報告近似值 verified 僅指文字核對，Oracle 7–10年相對其他 BBB 的 OAS 溢價約240bp，非當日利差或違約率。D 局部支持，流動性、供給亦可解釋。未來兩季若上項扣預收覆蓋率回升且溢價收窄則削弱。傳導假設 candidate。
- M-20261213-03｜Q10，source_kind [智邦公司公告索引](https://www.accton.com/tw/accton-nov-2026-sales-revenue-report/)、[月表索引](https://www.accton.com/monthly-merge/)，valid_from 2026-12-07。11月合併營收年增106.61% candidate；原頁工具未能開啟，同源不升格。待原文核對，產品組合與應收天數可能削弱出貨與現金轉換推論。

## 2026-12-14 · [日報](ai-news/ai-news-daily-2026-12-14.md)，run b49cbc2d-9318-8333-ae0a-95d170cf5a95，commit 3845243b9f70a35272222fc6e3fce335ce985963，observed_at 2026-12-14 16:01:46 +08:00

last_verified 2026-12-14，valid_until unknown，supersedes none。補充 M-20261211-01。
- M-20261214-01｜Q9/Q13，事實 verified，source_kind [SEC 10-K](https://www.sec.gov/Archives/edgar/data/936395/000162828026078523/cien-20261031.htm)，valid_from 2026-12-11。FY26 光網增約14億美元、前五客戶57%。現金流量表核對 OCF 943882 減 Capex 259797 得684085千美元，年增2.8%。另有一年內到期無息融資120000千美元，屬投資流出。跨站需求支持有限，長途等產品混合。現金壓力持續假設 candidate，若未來兩季現金流率回升、融資按期收回則削弱。
- M-20261214-02｜Q12/D，source_kind [FT 媒體估計](https://www.ft.com/content/f8922b91-410c-4b73-beb6-da307d53bbb7)，valid_from 2026-12-14 台北。交易額 US$232bn 為公開摘要，candidate，無逐項分母且非餘額。待比對清償、展期及殘值，尚不足以推論違約。

## 2026-12-15 · [日報](ai-news/ai-news-daily-2026-12-15.md)，run 16301e41-f160-832b-b047-c934b48df9a1，commit 47f30a1446d6456745aa9aa01c68b3ff679168c9，observed_at 2026-12-15 16:00:06 +08:00

last_verified 2026-12-15，valid_from 2026-12-14 公告，valid_until unknown，supersedes none。
- M-20261215-01｜Q3/Q12/D，事實 verified，source_kind [SEC 8-K §1.01](https://www.sec.gov/Archives/edgar/data/1477333/000147733326000063/cloud-20261210.htm)。12/10 簽 CPU 約 US$7.9bn，各批驗收起 84 月，延誤有折扣與條件取消。核對原文及估算 2.3bn × (50%+40%)=2.07bn，2027Q2 末首批約45%容量。非實績。墊款壓力為模型推論 candidate，查預收覆蓋、準時驗收及 OCF 反證。
- M-20261215-02｜Q6/Q7/Q8/E，source_kind [公司附件99.1](https://www.sec.gov/Archives/edgar/data/1477333/000147733326000063/net8k12142026exhibit991.htm)。核對雲服務另逾 US$750m，Q3 期末流動資產指定三項 US$5.1bn。與 8-K 同源。CDN 承接算力合約有支持，分散部署與可持續獲利仍 candidate，若少數中心集中交付則不支持小站優勢，待站點、利用率及合約毛利。

## 2026-12-16 增量

[日報](ai-news/ai-news-daily-2026-12-16.md)，run 72ad72a4-6b38-8323-99e1-157cd70152eb，commit 7086a3db31294681ad1b7e09451528ecb1c6e7a9，observed_at 2026-12-16 16:04:13 +08:00。valid_from / last_verified 2026-12-16，valid_until unknown，supersedes none。三項事實 source_kind 工具證據，核對公司原文 verified，延伸假設 source_kind 模型推論 candidate。

- M-20261216-01｜Q3/Q14/D，[Datasection 大江案 12/15](https://www.datasection.co.jp/en-financial-report/en-ir-20261215001.pdf)。2027/4 起 100 MW 受電權移轉仍在洽談。若 PUE 1.25 則 IT 上限 80 MW，非實測。當月如期移轉、送電及客戶驗收可削弱延期疑慮。單一大站，客戶與地域分散證據不足。
- M-20261216-02｜Q13/D，[Datasection 11/16 半年報現金流量表](https://www.datasection.co.jp/en-financial-report/en-ir-20261116005.pdf#page=12)。2026/4–9 合併，千日圓轉億除 100000。OCF 22467260（224.67 億），有形及無形購置 20015972、84826（200.16、0.85 億），差 2366462（23.66 億）。預收增 5840730+9929241=15769971（157.70 億），僅扣此項得 -13403509（-134.04 億），含應收下降 8196667（81.97 億）。支持收款敏感性，可能為合約節奏，單期無法歸屬新案。下期剔除預收變動仍正則削弱依賴假設。
- M-20261216-03｜Q5/Q7/Q9/E，[Nokia 12/15 BT 公告](https://www.globenewswire.com/news-release/2026/12/15/3421317/0/en/bt-and-nokia-expand-strategic-partnership-to-boost-network-capacity-and-performance.html)。FP5、同調可插拔光模組與 NSP 支持骨幹升級。一般流量亦可解釋，AI 跨站遷移證據不足。後續核對實際部署的工作量占比及成本，僅有一般流量則不支持。

## 2026-12-17 增量及首次七日重整

[日報](ai-news/ai-news-daily-2026-12-17.md)，run 6c8634eb-2558-832f-83e4-01b7b01aa492，commit 6e3dc0635338524a12462fb9ab9d7f656aa21e87，observed_at 2026-12-17 16:06:37 +08:00。valid_from / last_verified 2026-12-17，valid_until unknown，supersedes none。原始事實按文件驗證，假設為模型推論 candidate。

- M-20261217-01｜H07/Q12/D，source_kind 監管文件，verified。[8-K §1.01](https://www.sec.gov/Archives/edgar/data/1769628/000176962826000496/crwv-20261211.htm)及[同源公告](https://www.sec.gov/Archives/edgar/data/1769628/000176962826000496/ex991ddtl45.htm)。12/11 子公司授信 US$4.347bn 至 2027/9/30 可提款，母公司特定不當行為有限保證，SOFR 加 300bp。全額一年無避險升 100bp 多 US$43.47m 為假設。補充 M-20261212-01，股權已交割與專案授信分開，不相加當現金。當期融資反駁全面斷鏈。未來兩年檢查驗收、回款及契約起算後三月 DSCR 1.15 倍，跨公司違約傳導仍不足。
- M-20261217-02｜Q12/D，source_kind 公開交易衍生資料及轉述，candidate。[iRates](https://irates.today/name/coreweave.html) 12/16 五筆五年 CDS 1240.4bp，12/15 1229.2bp，與 [Moneycontrol](https://www.moneycontrol.com/news/business/markets/coreweave-cds-spread-widens-123-bps-in-a-week-credit-concerns-ease-for-oracle-nvidia-and-other-ai-linked-firms-14105133.html) 轉述同日 1294bp 差 64.8bp。核對日期及成交推算方法，另一報價時間未明，不混接。薄量可能放大變動，後續同系列收斂且回款正常則削弱傳導。
- M-20261217-03｜Q9/H06/E，source_kind [公司 6-K C3430C](https://investors.st.com/static-files/888d0d42-b7f8-4f76-8462-b3235ffdb09c#page=2)，verified。核對 12/16 附錄，PIC100/B55X 量產與 Tours 雷射計畫分開。站內需求也能解釋整合，未來一年以雷射量產、客戶認證及跨站支出占比驗證，若僅站內增長則不支持 H06。

### W-20261217｜12/11–17

按上述 commit 回查 12/09–17 九檔十區塊，前九區塊無新增版本，新增一區塊。去重沿用 M-20261209-01 → 12/12-01 → 12/17-01 各階段，12/11 與 12/14 Ciena 同財年營收只計一次，新增年報現金流獨立保留。12/13 Oracle 十一月底相對 OAS 不可代替今日 CDS，12/14 交易總額非債務餘額，12/09 缺網址事項繼續隔離。12/13、16 預收均影響現金但公司及期間不同，12/15 CPU 交付與 12/16 受電權未到驗收期。H01/02 缺工作量，H03/04 缺機時及 TCO，H05/06 缺節點獲利及跨站占比，H07 正反並存，H08 仍缺同組合 ROIC。無需取代舊假設，無阻塞性矛盾。

## 2026-12-18 增量

[日報](ai-news/ai-news-daily-2026-12-18.md)，run a56392ed-8794-8327-9020-eb5bea5f98c1，commit cb239fe3a832b5564f3701244e44d1f319d56049，observed_at 2026-12-18 16:01:01 +08:00。valid_from / last_verified 2026-12-18，valid_until unknown，supersedes none（另註除外）。工具核對文件事實，延伸判斷為模型推論 candidate。

- M-20261218-01｜Q1/Q13，source_kind [美光法說](https://s25.q4cdn.com/621799436/files/doc_financials/2027/q1/Q1FY27-Prepared-Remarks.pdf)、[SEC 附件](https://www.sec.gov/Archives/edgar/data/723125/000072312526000042/a2027q1ex991-pressrelease.htm)、[前季週數](https://www.sec.gov/Archives/edgar/data/723125/000072312526000015/R26.htm)，verified。2027 財年第一季截至 12/3，百萬美元除 100 轉億。兩部門 (20909+20892−16283−18002)/(63613−54229)＝80.1% 增量，非純 AI。週均 (63613/13)/(54229/14)−1＝26.3%。資料中心 SSD 約 US$13bn，季增約 30%，全公司 NAND 位元降低個位數、價格漲兩成出頭，分母不同。下季同類位元不增則削弱用量驅動判斷。情境 C（零組件價格漲至 3 倍）只作假設，另增墊款 (3−1)×1億×60/30，客供料可消除該增額。
- M-20261218-02｜Q13，source_kind [美光現金流調節表](https://www.sec.gov/Archives/edgar/data/723125/000072312526000042/a2027q1ex991-pressrelease.htm)，verified。百萬美元，營業現金 48248−淨投資 (13210−31−1446)＝36515。客戶存入 13655 屬融資，與 12/13 Oracle、12/16 Datasection 的營業預收分類有別。若未來兩季營業現金不足以覆蓋投資則削弱自籌能力延續假設。
- M-20261218-03｜H03，source_kind [Cipher 11/2](https://www.sec.gov/Archives/edgar/data/1819989/000181998926000047/exh991-q326_earningsxprxvf.htm)及[12/17](https://www.globenewswire.com/news-release/2026/12/17/3423643/0/en/cipher-digital-achieves-key-milestones-across-texas-portfolio.html)，verified 僅指公司公告。Colchis 1 GW 由有條件轉正式，Stingray 100 MW 同入輸電規劃。未確認通電，亦無法按比例套入 12/12 ERCOT 樣本。未來一年若先通電後等候租戶，削弱電力主導延誤判斷。
- M-20261218-04｜Q12，source_kind [iRates 公開成交衍生值](https://irates.today/name/coreweave.html)，candidate。supersedes M-20261217-02 僅更新同日推算值。12/17 建置版本的 12/16 五筆 1297.4bp、12/15 四筆 1285.1bp，較舊版分別高 57.0、55.9bp。未核實變更原因，不混接不同版本，保留原觀測。若同版利差回落且履約正常則削弱信用傳導。

## 2026-12-20 定時首輪

[日報](ai-news/ai-news-daily-2026-12-20.md)，run abe7f09c-a45c-8331-b65b-7c1f53d2e039，commit 4e4f9bf030bc10a09983393db1622b59ada45e16，observed_at 2026-12-20 15:57:55 +08:00，valid_from / last_verified 2026-12-20，valid_until unknown，supersedes none。事實採原文核對，假設均為模型推論 candidate。

- M-20261220-01｜Q13 事實 verified，source_kind 正式資料 [央行 12/17 表1](https://www.cbc.gov.tw/tw/dl-231274-ff51da96a9e446a2b75558c072272e6e.html#page=72)。台灣12家公司2026年前三季對去年同期，億台幣，營業現金下降7090，自由現金流下降8262，前者占85.8%。未另加緯穎，不能與表2發債樣本直接相除。若第四季營業現金轉正且存貨應收回落，削弱長期墊資惡化假設。
- M-20261220-02｜Q4/Q12 事實 verified，source_kind [公司 12/18 公告](https://www.digipowerx.com/press-releases/digi-power-x-announces-1716-million-five-year-ai-compute-contract-with-a-leading-ai-compute-platform-idakc787hjwbm6zdxg549ypj)。1.6 MW 推論五年合約支持小站簽約，4500萬美元訂金預計抵逾半 GPU 成本。若晚於設備付款或2027年6月未啟用，削弱早回收推論。未驗證完整成本及實收。
- M-20261220-03｜Q3 事實 verified，source_kind [IREN 12/18 公告](https://iren.gcs-web.com/static-files/aeb3649c-c09b-4d94-a319-1707f1143354#page=1)。3.2 GW 含 Childress 已可用 0.6 GW，另0.15 GW未計入，不能視為全新增。以後續核定及通電日期驗證瓶頸。
- M-20261220-04｜Q12 近似 candidate，source_kind [CCIR 12/19 動態報價](https://ccir.io/rates)。12/18 美歐 B200 保證隨選報價中位數，大型雲14.24、新興雲8.57美元/卡時。樣本深度 unknown，若同條件成交價差收斂，不支持持續定價差異。

## 2026-12-21 首輪

[日報](ai-news/ai-news-daily-2026-12-21.md)，run c816618d-8420-8329-8f25-b673efe82e2f，commit 4be38a87bc1f45d54a8b4675c53c63f2bda0cc1e，observed_at 2026-12-21 15:58:04 +08:00，valid_from / last_verified 2026-12-21，valid_until unknown，supersedes none。事實按原文核實，推論均為 candidate。

- M-20261219-R1｜[事後補編](ai-news/ai-news-daily-2026-12-19.md) blob dc8477c341c82e7d781e294354dec11386a9c0c7，commit 4d464519875945ee36953a6ae49df8333d3392eb，run unknown，source_kind 工具證據，verified 僅指補編存在。Digi Power X 與 IREN 和 M-20261220-02/03 重複，不重計，不推翻缺原稿紀錄。
- M-20261221-01｜Q13，source_kind [12/14 財報](https://www.sec.gov/Archives/edgar/data/1341439/000119312526495937/orcl-ex99_1.htm)及[資金計畫](https://www.oracle.com/news/announcement/q2fy27-earnings-release-2026-12-14/)，verified。續 M-20261213-01，Oracle FY27 Q2 百萬美元，6407÷30825＝20.8%，首季81.1%含重大預收。Abilene 提前交付削弱工期延誤假設。1100億美元支出遞延為公司預期，非已取得現金。
- M-20261221-02｜Q12，source_kind [12/15 申報](https://www.sec.gov/Archives/edgar/data/1341439/000119312526497485/orcl-20261130.htm)，verified。11月底應退客戶款65億流動、68億非流動美元。監管可能改變合約現金流，未證實違約；下季若覆蓋率回升且短借未增，削弱持續壓力假設。
- M-20261221-03｜Q9，source_kind [12/16 公告](https://www.globenewswire.com/news-release/2026/12/16/3422337/0/en/stmicroelectronics-further-expands-strategic-engagement-with-amazon-web-services-to-supply-lasers-at-scale-for-cloud-optical-interconnect-deployment-in-ai-data-centers.html)，verified。意法對 AWS 磷化銦雷射協議，最多1360萬股認股權分批與付款掛鉤；未來若無採購付款及量產證據，不能確認光學營收貢獻。
- M-20261221-04｜Q13，source_kind [12/16 捷普](https://investors.jabil.com/news/news-details/2026/Jabil-Posts-First-Quarter-Results/default.aspx)，verified。11月底對8月底，百萬美元，應收與存貨增5418，應付增5541。僅全公司三科目，未識別客戶。下季應付減且營業現金轉負將削弱現金持續性。

## 2026-12-22 首輪

[日報](ai-news/ai-news-daily-2026-12-22.md)，run a8ebd8f3-eb9c-8321-a879-e59b7aa0ed98，commit e768a993adabeaf57056bf45763bfdf013818d2a，observed_at 2026-12-22 16:05:18 +08:00，valid_from / last_verified 2026-12-22，valid_until unknown，supersedes none。事實以原文核對，假設另列。

- M-20261222-01｜Q12/Q13 事實 verified，source_kind [Exascale 12/21 公告](https://www.sec.gov/Archives/edgar/data/2109869/000118518526006164/exascaleex99-1.htm)與[11/16 SEC 合約附表及 §5.1A](https://www.sec.gov/Archives/edgar/data/2109869/000182912626012515/exascalelabs_ex10-16.htm)。建準美國子公司持有96顆 B300，伺服器款已付，開通待驗。Exascale 按月滿載319434美元開票金額向其付費，按季抵減未用部分，押金638868抵末兩月。另一客戶合約不足以證明滿載。
- M-20261222-02｜Q13 假設 candidate，source_kind 模型推論，依上項[服務合約](https://www.sec.gov/Archives/edgar/data/2109869/000182912626012515/exascalelabs_ex10-16.htm)。820萬÷(319434×36) 約71.3%，僅三年名目覆蓋。首季折讓與實收可核對，若全期利用率低於門檻則削弱僅靠服務費回收假設。資金成本、扣款、殘值未計，非獲利估計。
- M-20261222-03｜Q5/Q9 事實 verified，source_kind [Tejas 12/21 公告](https://www.tejasnetworks.com/press-and-news/tejas-networks-successfully-delivers-a-multi-terabit-long-haul-dwdm-link-to-powertel-for-data-center-interconnectivity-dci/)。印度 PowerTel 跨城 DCI 超過7 Tbps，400G/800G多波長。支持電信採購，不證明 AI 占比。未來一至兩年若調度收益不足支付網路成本，削弱分散部署經濟性假設。

## 2026-12-26 手動補編與七日重整

observed_at 2026-12-26 08:46:21 +08:00，valid_from / last_verified 2026-12-26，valid_until unknown，supersedes none，run unknown。日報快照 c5793b946e194c6cec4843703772b3b977b0da60，[首期補充](ai-analysis-weekly/ai-analysis-weekly-2026-12-11.md) 37c38fa，[12/25 週報](ai-analysis-weekly/ai-analysis-weekly-2026-12-25.md) cec90fcb46397d5e6423e253351888708c4d152a。晚到資料不回填準時率。

以下連結保留原始資料與期間。source_kind 公司與監管原件的事實依各段 verified，媒體、基準測試、衍生數值及因果推論均維持 candidate，未升格為部署成果。日期為研究適用日。

- M-20261205-R1｜[12/5](ai-news/ai-news-daily-2026-12-05.md) 補編，採納並保留限制。AWS 分工推論為有限預覽，不能套用到整個機房。
- M-20261206-R1｜[12/6](ai-news/ai-news-daily-2026-12-06.md) 補編，採納並保留限制。Marvell 單季營運現金流減設備購置 5.94 億美元。
- M-20261207-R1｜[12/7](ai-news/ai-news-daily-2026-12-07.md) 補編，採納並保留限制。輝達出貨和客戶驗收需分開。應收集中度另依 12/10 台北可見的 10-Q。
- M-20261208-R1｜[12/8](ai-news/ai-news-daily-2026-12-08.md) 補編，採納並保留限制。APLD 擬發債與後續定價分開，票面額含再融資。
- M-20261222-R1｜[12/22](ai-news/ai-news-daily-2026-12-22.md) be128af，採納並保留限制。晚間第二區塊。GPT-Ada 比較須固定模型、服務速度及基準。4.64 倍待復現。
- M-20261223-R1｜[12/23](ai-news/ai-news-daily-2026-12-23.md) 補編，採納並保留限制。Duos 交易價與撥款不同。TokenSpeed 同卡比較不可乘上不同速度的 GPT-Ada 倍數。
- M-20261224-R1｜[12/24](ai-news/ai-news-daily-2026-12-24.md) 補編，採納並保留限制。New Era 全額租金要等交付起租，現金解限另有條件。
- M-20261225-R1｜[12/25](ai-news/ai-news-daily-2026-12-25.md) 補編，採納並保留限制。Firq 已啟用，不把 Salalah 規劃加總。CCIR 為報價，CDS 空白不填零。

W-20261226｜12/19–25 共 8 區塊，19、20 同案合併，20 保留央行新增資料。22 下午與晚間不同，12/22 舊記憶保留。週報為衍生資料，不另增獨立樣本。緯穎單季轉正與前三季累計為負並存。檢驗需求強但交付延後可能引起資金缺口，正證為短債早於起租，反證為已交付並實際提款。下次核實 Duos 長貸、建準折讓和跨站付費，先前假設不改級。12/9 缺引文補對四處，不宣稱恢復原引用碼。

## 2026-12-26 首輪

[12/26 日報](ai-news/ai-news-daily-2026-12-26.md)，commit 4a64e09bb6b0342b4254a2e1c1c07abef0e6da84，run 34e37985-7690-8329-b72c-bc19452377fd，observed_at 2026-12-26 16:07:50 +08:00，valid_from / last_verified 2026-12-26，valid_until unknown，supersedes none。

- M-20261226-01｜財務及客戶信用，source_kind SEC 合約，verified。Digi Power X 預付 4,288.896 萬美元分兩期，第二期全叢集就緒才觸發。採合約金額更新 12/20 對原公告 4,500 萬的基準，保留舊報。入帳、GPU 成本覆蓋、通電仍待驗。部分驗收可按比例計費，逾期未驗收可能減量。[原件 §§2、4](https://www.sec.gov/Archives/edgar/data/1854368/000121390026132452/ea031607401ex10-1.htm)
- M-20261226-02｜需求，source_kind 集邦預估，candidate。2027 全球 AI 伺服器出貨預測 +28–29%，2028 約 +8%。若零組件供應改善、延期整櫃加速驗收，需重估出貨。不能與機櫃數或卡數混用。[原件](https://www.trendforce.com/presscenter/news/20261223-13370.html)
