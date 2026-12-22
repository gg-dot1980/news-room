<!--
report_date: 2026-12-22
timezone: Asia/Taipei
system: ChatGPT
model: unknown
reasoning_effort: unknown
execution_type: scheduled
scheduled_time: 2026-12-22 16:00:00 +08:00
generated_at: 2026-12-22 16:05:53 +08:00
data_cutoff: 2026-12-22 16:05:18 +08:00
prompt_version: 2026-12-18 09:00:19 +08:00
run_id: a8ebd8f3-eb9c-8321-a879-e59b7aa0ed98
substantive: true
independent: true
referenced: none
-->

# AI 基礎建設策略日報｜2026 年 12 月 22 日

## 01｜今日總覽

**黃燈｜警戒，與昨日相同。** 截至台北 16:05，建準美國子公司已付清伺服器款，但未來三年能收多少錢，取決於 GPU 實際分配給客戶的時數。按合約試算，平均利用率約需 71.3%，服務費才足以覆蓋約 820 萬美元的採購合約金額。印度另有超過 7 Tbps 的跨城光路啟用。設備閒置風險已可量化，尚無證據顯示本案發生拖欠。

## 02｜產業與技術演進

【正式】Exascale 12 月 21 日公告，建準美國子公司 Sunon Inc. 持有 12 台 NVIDIA HGX B300 伺服器，共 96 顆 GPU。設備已抵達美國資料中心，仍待安裝測試。Exascale 負責部署、營運與銷售算力，雙方也計畫驗證建準散熱方案。散熱產品能否取得後續訂單仍待確認。[公司公告](https://www.sec.gov/Archives/edgar/data/2109869/000118518526006164/exascaleex99-1.htm)

【正式】Tejas Networks 同日宣布，為 PowerTel 在印度兩座一線城市間開通超過 7 Tbps 的資料中心互連線路，部署逾百套 TJ1600 系統，採用多個 400G、800G 波長。這證實電信業者已採購長途光傳輸設備，公告未揭露 AI 流量占比或跨站訓練效率。[Tejas 公告](https://www.tejasnetworks.com/press-and-news/tejas-networks-successfully-delivers-a-multi-terabit-long-haul-dwdm-link-to-powertel-for-data-center-interconnectivity-dci/)

## 03｜財務及信用風險

【正式】建準美國子公司 10 月向 Exascale 採購約 820 萬美元的設備及服務，包含網路、部署與 36 個月營運。11 月 10 日雙方另簽算力合約，付款方向反轉，由 Exascale 向建準美國子公司付費。另有一份 96 顆 B300 的客戶長約，仍無法由此確認每月滿載。[交易架構](https://www.sec.gov/Archives/edgar/data/2109869/000118518526006164/exascaleex99-1.htm)

【正式】11 月 16 日申報的合約預計 2027 年 1 月 31 日開始服務。滿載月費 319,434 美元，先全額開票，再按季抵減。利用率以分配給工作負載的 GPU 時數除以扣除停機後的可用時數。638,868 美元押金抵最後兩個月費用，不重複計入收入。[合約第 5.1A 條及附表](https://www.sec.gov/Archives/edgar/data/2109869/000182912626012515/exascalelabs_ex10-16.htm)

【假設】三年服務費＝319,434 美元 × 36 × 月均利用率。以約 820 萬美元為比較基準，未計資金成本、額外支出、服務扣款及設備殘值。

| 月均利用率 | 三年服務費 | 與採購額差額 |
|---|---:|---:|
| 70% | 805 萬美元 | −15 萬美元 |
| 85% | 977 萬美元 | ＋157 萬美元 |
| 100% | 1,150 萬美元 | ＋330 萬美元 |

【推論】約 71.3% 是名目收費覆蓋門檻。合約允許按公允價值協商買回，沒有固定殘值保證。實際投資損益仍取決於收款時間與期末設備價值。[合約第 4A 條](https://www.sec.gov/Archives/edgar/data/2109869/000182912626012515/exascalelabs_ex10-16.htm)

## 04｜企業影響分析

| 公司及代碼 | 短期財務影響 | 長期策略判斷 |
|---|---|---|
| 建準（2421） | 子公司先出資，承擔閒置風險 | 可驗證散熱方案，須另看資產報酬 |
| Exascale（XLAB） | 減少自購資金需求 | 客戶售價與算力成本之差決定毛利 |
| Tejas（TEJASNET） | 已交付，毛利未披露 | 後續擴容取決於流量 |

## 05｜情境與長期趨勢更新

【假設】算力分散到多個站點，由網路協同調度。印度案例支持跨城傳輸能力提升。若未來一至兩年調度後的利用率增幅仍不足以抵銷網路費用，分散部署的成本優勢就會削弱。兩案沒有已核實的交易關係。

## 06｜下一步觀察重點

1. 核對建準美國子公司首季利用率折讓與實收款，確認服務是否如期開始。
2. 追蹤 PowerTel 實際流量、延遲及擴容訂單，區分備用頻寬與付費需求。

[正式歷史歸檔](ai-news/ai-news-daily-2026-12-22.md)
