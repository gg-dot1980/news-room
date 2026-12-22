<!--
report_date: 2026-12-22
timezone: Asia/Taipei
system: ChatGPT
model: unknown
reasoning_effort: unknown
execution_type: manual
scheduled_time: N/A
generated_at: 2026-12-22 19:33:39 +08:00
data_cutoff: 2026-12-22 19:33:01 +08:00
prompt_version: 2026-12-22 19:23:56 +08:00
run_id: unknown
substantive: true
independent: true
referenced: none
-->

# AI 基礎建設策略日報｜2026 年 12 月 22 日（晚間更新）

## 01｜今日總覽

**黃燈｜警戒，與下午相同。** 台北 19:33 截止。GPT-Ada 確實能提高既有 GPU 的推論效率，但 4.64 倍只適用於特定測試點。AMD 的成本優勢同時來自軟體與較低的每卡成本。對下午追蹤的建準案，關鍵是效率提高後，客戶會不會增加用量，補回減少的計費時數。

## 02｜產業與技術演進

【正式】OpenAI 12 月 21 日公布，GPT-Ada 重寫運算核心並調整跨卡排程。被測模型是 Kimi K3.1-Pro，硬體為每櫃 72 卡的 GB300 NVL72 與每台 8 卡的 MI355X。另一項 Codex 案例中，GPT-6.3 Astra 在相近延遲下吞吐量提高逾 30%。兩者不能合併估算。[OpenAI Voyager](https://openai.com/index/voyager/)

【近似】12 月 21 日 SemiAnalysis 貼文轉載稱，每位使用者每秒生成 500 個 token 時，優化後 GB300 每卡吞吐量達同款硬體最佳公開實作的 4.64 倍。未取得可獨立重跑的完整設定。[貼文轉載](https://threadreaderapp.com/user/SemiAnalysis_)

【正式】同日 InferenceX 的 AgentX 預覽比較每單位總持有成本的效能。下表速度均為每人每秒生成的 token 數。

| 優化平台 | 公開比較基準 | 速度 | 成本效益倍數 |
|---|---|---:|---:|
| [GB300](https://inferencex.semianalysis.com/news/2026-12-21-kimi-k31-pro-gb300-gpt-ada) | Vera Rubin | 400／500 | 1.98／2.10 |
| [MI355X](https://inferencex.semianalysis.com/news/2026-12-21-kimi-k31-pro-mi355x-gpt-ada) | MI355X | 150 | 1.99 |
| [MI355X](https://inferencex.semianalysis.com/news/2026-12-21-kimi-k31-pro-mi355x-gpt-ada) | GB300 | 571 | 2.09 |

【缺漏】貼文對 Rubin 報 2.14 倍，表中採測試頁的 2.10 倍，差異原因未明。精度、品質等價性、併發與每瓦效能尚未逐項核實。[測試方法](https://inferencex.semianalysis.com/glossary/agentx)

【正式】Google 於 2025 年 5 月 14 日披露，AlphaEvolve 使 Gemini 的一項運算核心加速 23%，整體訓練時間縮短 1%。AWS 於 2026 年 10 月 20 日開放 Trainium 原生 PyTorch 後端測試，降低移植門檻，尚無本案同條件數字。[Google](https://deepmind.google/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms/)｜[AWS](https://aws.amazon.com/about-aws/whats-new/2026/10/aws-announce-native-pytorch-support-trainium/)

## 03｜財務及信用風險

【近似】依上述貼文，MI355X 與 GB300 每卡每小時成本假設分別為 1.50、2.31 美元。以每人每秒 571 個 token 時的每卡吞吐量比 1.36 計算，1.36 × 2.31 ÷ 1.50 ≈ 2.09。換用實際租金，結果會變。[成本假設](https://threadreaderapp.com/user/SemiAnalysis_)

【推論】建準美國子公司按分配給工作負載的 GPU 時數收費。只有客戶少占用卡時，收入才會受壓。下午估算的 71.3% 名目覆蓋門檻不變，尚無證據顯示該叢集採用本次優化。[合約第 5.1A 條](https://www.sec.gov/Archives/edgar/data/2109869/000182912626012515/exascalelabs_ex10-16.htm)

## 04｜企業影響分析

| 公司 | 短期影響 | 長期觀察 |
|---|---|---|
| NVIDIA（NVDA） | 舊卡延用可能推遲換機 | 看 Rubin 同等優化後的差距 |
| AMD（AMD） | 特定推論成本受益 | 看跨模型移植與部署 |
| 廣達（2382）、緯穎（6669） | 新機訂單影響待驗 | 看擴容能否抵銷單位用卡下降 |
| 智邦（2345）、Celestica（CLS） | 網路需求未必同步下降 | 看每櫃頻寬與跨站流量 |

## 05｜情境與長期趨勢更新

【假設】若全站有效效率提高 30%，同量工作所需卡時降至 1 ÷ 1.3＝76.9%。工作量增加 30% 即可抵銷。若工作量翻倍，卡時仍增約 54%。這是固定品質與服務條件的試算，未證實全站效率提高十倍。

## 06｜下一步觀察重點

1. 比較同模型、同品質與延遲下的每項成功任務成本，查核第三方復現。
2. 對照 GPU 租金、實際計費卡時與伺服器採購，驗證用量反彈。

[正式歷史歸檔](ai-news/ai-news-daily-2026-12-22.md)
