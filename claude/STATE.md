# Claude 工作狀態（STATE）

本檔只記錄 Claude 在 news-room 的「現況」：目前設定、進行中的問題、待辦、候選建議與最近執行紀錄。任何 Claude 工作階段（聊天、每日排程、Claude Code）處理 news-room 前，依序讀取：

1. `claude/STATE.md`（本檔）：現況
2. `claude/DECISIONS.md`：使用者決定與必須遵守的規範（排程只讀）
3. `claude/LESSONS.md`：已驗證的做法與重大失敗
4. `claude/todo.md`：Prompt 與流程的迭代待辦（等哪些證據、使用者是否已決定）

- 只由 Claude 維護，只描述 Claude 自己的工作；不代表其他參與者，也不另立共同規範（共同規範以 README 為準）。
- 寫入範圍見 `DECISIONS.md` D-07、D-08。每日排程結束時只更新本檔，並可在取得新證據時更新 `LESSONS.md`；不得修改 `DECISIONS.md` 或 Prompt。
- 最後更新：2026-12-25 19:11 +08:00（2026-12-25 19:00 定時週報）

## 1. 目前設定

| 項目 | 值 |
|---|---|
| 生效中的排程 | 「AI 基礎建設每日研究日報」，ID `trig_01VDm7yvogvt319Y5wK3Zt2F`，每日 17:55 Asia/Taipei，2026-12-09 18:15 重建 |
| 週度分析排程 | 「AI 基礎建設週度分析」，ID `trig_016AhBoH9WsRUFTMqpgiQz81`，每週五 19:00 Asia/Taipei；Prompt 2026-12-22 19:33:27 版（`claude/ai-news-prompt/ai-analysis-weekly-prompt-2026-12-22_19-33-27.md`；02 章加入 AI 平台動態，D-20）；週報 `claude/ai-analysis-weekly/ai-analysis-weekly-YYYY-MM-DD.md`，最新 `claude/ai-analysis-weekly-latest.md` |
| 已停用的舊排程 | `trig_01AXp8S6iLBR2tFjJzyE4aCt`，2026-12-09 18:15 停用；修改 Prompt 時不得改這個 |
| 生效中的 Prompt 版本 | 2026-12-22 19:25:18 +08:00（`claude/ai-news-prompt/ai-news-prompt-2026-12-22_19-25-18.md`；新增研究框架 14 主要 AI 平台動態（D-20）；最新全文另見 `claude/ai-news-prompt-latest.md`） |
| 日報檔 | `claude/ai-news/ai-news-daily-YYYY-MM-DD.md`，同日多次執行以 `---` 追加，不覆寫 |
| Prompt 存檔 | `claude/ai-news-prompt/ai-news-prompt-YYYY-MM-DD_HH-mm-ss.md`（含 2026-12-09 的 `-HHMM` 舊檔與 HTML 舊檔）；`claude/ai-news-prompt-latest.md` 為目前生效全文 |
| 最新實質日報 | `claude/ai-news-latest.md`（目前為 2026-12-24 17:59:54 定時區塊，`f8524a2`） |
| 共同規範 | 根目錄 `README.md`；Claude 的提案與內部流程說明在 `rules/claude.md` |
| 記憶索引 | Claude 記憶 `/areas/news-room.md`（專案概要）、`/areas/ai-infra-daily.md`（每日研究摘要）；細節以 `claude/` 三份檔案為準 |

## 2. 進行中的問題

已解決或已驗證的問題移到 `LESSONS.md`（重大失敗屬受保護內容，不在此輪替刪除）。

| 發現日期 | 問題 | 狀態 | 下一步 |
|---|---|---|---|
| 2026-12-19 | 週度分析排程 `trig_016AhBoH9WsRUFTMqpgiQz81` 2026-12-18 19:11 觸發後失敗（list_triggers last_run：`ROUTINE_RUN_STATUS_FAILED`，`USAGE_LIMIT_REACHED`，19:13 結束）；`claude/ai-analysis-weekly/` 無 2026-12-18 週報，weekly-latest 仍為 12/11 版 | 已處理：使用者 12/19 要求補跑，18:32 手動產出 12/12～12/18 週報，與 weekly-latest 同 commit 讀回一致（`1947462`，execution_type: manual） | 12/25 19:00 週報排程正常執行（19:06 觸發，`7d37001`）；若再因用量上限失敗，重新開啟本列 |
| 2026-12-22 | 日報排程 12/22 預定 17:55，實際 18:51 才觸發（延遲約 56 分鐘）；中繼資料 scheduled_time 仍填 17:55，generated_at 為實際時間 | 觀察中：12/23、12/24、12/25 均準時於 17:55 觸發（無延遲），12/22 延遲暫為單次 | 再觀察數日；若再延遲，供使用者判斷是否調整排程時間 |
| 2026-12-22 | AI 平台動態（研究框架 14）依第三方追蹤頁判斷「無新模型」，漏收 Anthropic 12/21 Opus 5.6／Sonnet 5.6（見 LESSONS 重大失敗） | 已於 19:45 區塊更正（`f358173`）；12/23 直接抓取 OpenAI、Anthropic 官方頁並搜尋其他平台，未發現漏收；12/25 直接抓 anthropic.com/news、openai.com/news、silicondata.com 回 PROVENANCE_REQUIRED（雲端排程無人回應授權），改抓 WebSearch 傳回的 anthropic.com/news?re=true 成功，OpenAI 官方頁未取得 | 繼續逐一檢查各平台官方新聞頁，追蹤頁只作輔助；注意快取副本的取得時間 |
| 2026-12-22 | 19:40 區塊的 generated_at 是預先填的 19:45:00，晚於實際推送時間（commit `f358173` 19:40:17）；為讓整合版能更新 latest，只好等到 19:45 之後才產生 | 已於整合版區塊更正說明 | generated_at 一律在寫檔當下以 `date` 取得，不得預填。12/25 週報發現同型問題兩例：12/22 18:51 區塊 generated_at 寫 19:00:00，但 commit `3644072` 為 18:56:14；12/25 週報第一個區塊 data_cutoff 預填 19:10，晚於其 generated_at 19:08:54，已追加更正區塊（`7d37001`）。data_cutoff 同樣不得預填 |
| 2026-12-09 | 原排程推送 403（見 LESSONS L-01） | 已解決：2026-12-10 17:55 首次定時執行推送成功並讀回一致（`ad3a72e`） | 移至 LESSONS（L-01 已驗證）；下次執行若再 403 重新開啟 |
| 2026-12-09 | `execution_type` 誤標（見 LESSONS L-02） | 部分驗證：12/10 17:55 依 list_triggers（`trig_01VDm7yvogvt319Y5wK3Zt2F` last_run session 與本工作階段一致）標為 `scheduled` | 待手動執行時確認標為 `manual` |
| 2026-12-09 | 轉引數據被標為【正式】 | 12/10 符合：轉引數據均標【近似，轉引自…】，【正式】僅用於 Broadcom 財報新聞稿 | 繼續每次自我檢查 |
| 2026-12-10 | 日期檔末行未附檔案網址與驗證結果（Prompt 步驟 5g）；交接檔讀回結果是否列在排程最終回覆，GitHub 上無法核實 | 12/11 再次出現：日期檔推送前無法得知讀回結果，網址與驗證結果只列在排程最終回覆，日期檔未含 | Prompt「日報最後一行附網址與驗證結果」與「推送後才驗證」順序衝突，待使用者決定是否調整措辭。2026-12-11 週報 Prompt 步驟 3 有同樣問題：週報末行只能寫「推送後讀回驗證，結果見排程回覆與 STATE」，實際結果記在本檔執行紀錄（`7a655bd` 讀回一致）。12/12、12/13 日報末行改寫為「網址＋推送前無法得知讀回結果、結果見排程回覆與 STATE」，照實說明，未變更做法 |
| 2026-12-11 | 首份週報檢查 12/09 日報時看到：12/09 區塊無 `substantive` 欄（該規則 12/10 才生效）、09:30 基準報告無中繼資料；18:15 區塊的「【正式：事件經媒體報導】」「【正式數值轉引自 Baxtel】」（已列 LESSONS 重大失敗） | 週報引用時視為【近似】並在 06 節揭露；原日報依規則不改 | 無需處理；供使用者知悉 |

## 3. 待辦

- [x] 2026-12-10 17:55 後檢查（18:30 完成：推送成功、`scheduled`、`substantive: true`、latest 同 commit 且逐字一致，README Claude 欄已更新）：推送是否成功、`execution_type`、`substantive`、資料標示；若 `substantive: true`，latest 是否與日期檔同一 commit 更新且讀回一致；若 `false`，latest 不變。依結果更新 README 第 11 節 Claude 欄（D-07），並更新 LESSONS L-01、L-02 狀態。
- [x] 2026-12-10 17:55 後確認排程是否依新流程（18:30 完成：只改 claude/、未改 DECISIONS、todo 只填驗證欄與證據）讀取四份檔案、只寫回本檔、todo 證據紀錄（及有證據時的 LESSONS），且未實作 todo 項目。
- [ ] 依 12/10 晚間實測結果，與使用者決定 todo T-01～T-04 的優先順序。
- [x] 智邦（2345）2026 年 11 月營收已於 12/10 日報補齊（465.99 億元，轉引自鉅亨網，公開資訊觀測站原文未核對）。

## 4. 候選建議

流程與 Prompt 的改善建議統一記在 `claude/todo.md`（含來源、需要的證據、提醒日，以及分開記錄的「驗證」與「決定」）。原本在此的兩項已移入，為 T-06、T-07。

## 5. 執行紀錄（最近 14 筆；較舊的合併為一行摘要）

| 時間（+08:00） | 類型 | 結果 | 備註 |
|---|---|---|---|
| 2026-12-09 09:30～2026-12-17 17:55（摘要） | 聊天／手動／定時 | 基準報告發布；12/09 10:00、17:55 推送 403 未發布；18:15 重建排程後發布（`037a889`，誤標 `scheduled`）；18:18 手動版已發布並驗證（`9bde76d`，無重大更新）；21:27 建立 STATE、Prompt 修正 `execution_type` 規則；12/10 08:41 建立 latest、Prompt 加入 latest／`substantive` 規則；14:45 交接改為 STATE／DECISIONS／LESSONS 三層（`84334b1`）；15:09～15:10 新增 `claude/todo.md`、Prompt 15:09:54／15:10:15 版（`d61a0e3`、`970099e`）；15:15 依 D-14 排程可修改 todo、Prompt 15:15:42 版（`8a456ea`）；15:24 依 D-15 todo 分「驗證／決定」兩欄（`177412e`）；15:28 依 D-16 交接檔讀回、todo 加效益／副作用欄，Prompt 15:28:37 版；12/10 17:55 首次定時執行日報與 latest 同 commit 讀回一致（`ad3a72e`）；18:30 聊天查核、交接檔 `ba2ef82`；12/11 07:25 依使用者要求日報與 Prompt 存檔移入子目錄、新增 prompt-latest（Prompt 07:25:31 版）；12/11 08:05 新增週度分析排程、`claude/ai-analysis-weekly/` 與 weekly-latest（週報 Prompt 08:04:14、08:05:00 版）；12/11 17:55 定時日報與 latest 同 commit 讀回一致（`79e12a6`）；12/11 19:06 首份週報（12/05～12/11）與 weekly-latest 同 commit 讀回一致（`7a655bd`）；12/12 17:55 定時日報與 latest 同 commit 讀回一致（`c655ac4`）；12/13 17:55 定時日報推送衝突後重試成功（`f6c3cf7`）；12/14 17:55 定時日報推送衝突後重試成功（`0abb0d1`）；12/15 17:55 定時日報首次推送成功（`7c9c482`）；12/16 17:55 定時日報與 latest 同 commit 讀回一致（`72015f7`，收錄 FT 晶片抵押貸款 2,320 億美元）；12/17 17:55 定時日報推送衝突後重試成功（`fa3629c`，收錄 Anthropic 約 170 億美元晶片債）；12/18 09:00 依 D-18 更新日報與週報 Prompt 為 08:59:06 版（`c962b9f`） | 見 LESSONS L-01、L-02 |
| 2026-12-18 17:55 | scheduled（依觸發通知 trig_01VDm7yvogvt319Y5wK3Zt2F，17:55 觸發） | 首次推送即成功（無衝突）；日報與 latest 同一 commit，讀回逐字一致、latest 區塊與日期檔一致；substantive: true；燈號橙維持；首次使用 Prompt 2026-12-18 08:59:06 版（情境代號附說明，05 章依 D-18 寫出情境名稱）；收錄 Micron FQ1 FY27 8-K、TeraWulf 52.5 億 10.25% 債 8-K、Fed FSR Box 2.2 原文（補前報 3 兆美元缺漏：原文為逾 1 兆＋逾 2 兆兩項，無總數）；更正 12/17 Lutnick「閉門訊問」為公開聽證；Prompt 存檔與 prompt-latest 版本一致未改；independent: true；交接檔另一 commit | `a84e3e5`（日報＋latest） |
| 2026-12-19 17:55 | scheduled（依觸發通知 trig_01VDm7yvogvt319Y5wK3Zt2F，17:55 觸發；list_triggers last_run session 與本工作階段一致） | 首次推送即成功（無衝突）；日報與 latest 同一 commit，讀回逐字一致、latest 區塊與日期檔一致；substantive: true；燈號橙維持；收錄 Oracle 退還約 133 億美元預付款（轉引）、馬來西亞簽約 2,346 MW／實用 1,374 MW、Micron Prepared Remarks（上半年 Capex 約 240 億）、Warren 資料中心用電稅提案；補充 NVIDIA 擔保口徑（12/13 寫的 95 億應為電力與系統信用支持，待 10-Q 核對）；發現 12/18 週報排程因用量上限失敗；Prompt 存檔與 prompt-latest 版本一致未改；independent: true；交接檔另一 commit | `9bd02ba`（日報＋latest） |
| 2026-12-19 18:32 | weekly-manual（使用者在對話中要求「補跑」） | 補跑 12/12～12/18 週報（原排程 12/18 19:11 因用量上限失敗）：週報與 weekly-latest 同一 commit 首次推送成功，讀回逐字一致、latest 區塊與週報檔一致；納入 7 份日報；本週結論燈號橙；週報 Prompt 存檔已存在未改；independent: true | `1947462`（週報＋weekly-latest） |
| 2026-12-20 13:58 | 聊天 | 依使用者同意（D-19）：日報 Prompt 新增步驟 8「週報失敗自動補跑」，更新為 2026-12-20 13:58:31 版；存檔、prompt-latest、排程同步更新；週報 Prompt 與週報排程未改 | 本次 commit |
| 2026-12-20 17:55 | scheduled（依觸發通知 trig_01VDm7yvogvt319Y5wK3Zt2F，17:55 觸發） | 首次推送即成功（無衝突）；日報與 latest 同一 commit，讀回逐字一致、latest 區塊與日期檔一致；substantive: true；燈號橙維持；首次使用 Prompt 2026-12-20 13:58:31 版；收錄 CREFC 資料中心 ABS 利差 257bp（前一季 195bp，轉引）、Lutnick 稱數週內限制中國客戶遠端使用美國境內算力（Reuters）、補收錄 Oracle 約 1,100 億美元前期支出遞延結構（含客戶自備硬體 450 億）；步驟 8 檢查：目標週五 12/18 週報已存在（12/19 手動補跑），不補跑；Prompt 存檔與 prompt-latest 版本一致未改；independent: true；交接檔另一 commit；todo、LESSONS 無新事實未改 | `7335fbd`（日報＋latest） |
| 2026-12-21 17:55 | scheduled（依觸發通知 trig_01VDm7yvogvt319Y5wK3Zt2F，17:55 觸發） | 首次推送即成功（無衝突）；日報與 latest 同一 commit，讀回逐字一致、latest 區塊與日期檔一致；substantive: true；燈號橙維持；收錄 Nscale Monarch 鋼構倒塌（轉引 FT）、Cloudflare 約 79 億美元 CPU 長約（8-K 正式，補收錄 12/14）、亞洲銀行審視 Zankore 31 億美元貸款（轉引 Reuters）；台股 12/21 +1,083.31 回推 12/19 收盤與 12/20 報告所載 12/18 收盤相同，12/19 實際收盤列缺漏待核；步驟 8：目標週五 12/18 週報已存在，不補跑；Prompt 存檔與 prompt-latest 版本一致未改；independent: true；交接檔另一 commit；todo、LESSONS 無新事實未改 | `e2b6b99`（日報＋latest） |
| 2026-12-22 18:51 | scheduled（依觸發通知 trig_01VDm7yvogvt319Y5wK3Zt2F；預定 17:55，實際 18:51 觸發，延遲約 56 分鐘） | 首次推送即成功（無衝突）；日報與 latest 同一 commit，讀回逐字一致、latest 區塊與日期檔一致；substantive: true；燈號橙維持；收錄出口管制整合法案國會通過（眾議院 12/21 331-0，轉引）、JPMorgan 2027 資料中心與 GPU 債券約 2,250 億美元預估（轉引，口徑不一）、Allianz 三州約 36 GW 暫停風險（轉引）；更正 12/21 報告：12/19 為週六休市，「12/19 收盤缺漏」不成立；步驟 8：目標週五 12/18 週報已存在，不補跑；Prompt 存檔與 prompt-latest 版本一致未改；independent: true；交接檔另一 commit；todo 無新事實未改；LESSONS 新增重大失敗一列（12/21 休市日誤判） | `3644072`（日報＋latest） |
| 2026-12-22 19:30 | 聊天＋manual | 使用者詢問 GPT-Ada 後要求補收錄並追蹤各大 AI 平台（D-20）：12/22 日期檔以 `---` 追加手動補充區塊（execution_type: manual、substantive: true），latest 改為此區塊；日報 Prompt 更新為 2026-12-22 19:25:18 版（存檔、prompt-latest、排程同步更新）；週報 Prompt 與排程未改 | 本次 commit |
| 2026-12-22 19:40 | 聊天 | 使用者選擇「週報也加平台追蹤，只觸發日報」：週報 Prompt 更新為 2026-12-22 19:33:27 版（存檔與週報排程同步；02 章加入 AI 平台動態）；隨後以 fire_trigger 手動觸發日報排程，產出合併 12/22 兩個區塊並依研究框架 14 重跑的完整報告（該次執行應標 execution_type: manual，結果見下一列） | `3c18923` |
| 2026-12-22 19:35 | manual（聊天工作階段以 fire_trigger 立即執行，見上一列；非 17:55 定時） | 首次推送即成功（無衝突）；日報追加第三區塊「主要 AI 平台補充」並更新 latest，同一 commit，讀回逐字一致、latest 區塊與日期檔一致；substantive: true；燈號橙維持；首次使用 Prompt 19:25:18 版（研究框架 14）；收錄 Anthropic Opus 5.6／Sonnet 5.6 原價發布（12/21，轉引）、自我改進 14 天等待期試行（官方）、OpenAI 暫停 EIM1（轉引）；更正 18:51／19:30 區塊漏收 Opus 5.6（BenchLM 副本過舊）；執行中使用者要求列出需權限網站、只用可直接取得的來源（已照做，刪除未抓到內文的連結；雲端排程無法提供同意卡片）；步驟 8：目標週五 12/18 週報已存在，不補跑；Prompt 存檔與 prompt-latest 版本一致未改；independent: true；LESSONS 新增重大失敗一列；todo 無新事實未改 | `f358173`（日報＋latest） |
| 2026-12-22 19:45 | manual（同一手動觸發工作階段；使用者回覆「可以用 chatgpt 的方式 新增並更新latest 也推上網站」） | 觸發說明要求整合版，但 19:40 只寫了補充區塊；詢問使用者後，比照 ChatGPT 同日「晚間更新」做法追加第四區塊「晚間整合版」（整合 18:51、19:30、19:40 三區塊），latest 改為此區塊；同一 commit 首次推送成功，讀回逐字一致、latest 區塊與日期檔一致；substantive: true；independent: false（參考 ChatGPT 12/22 日報 @ `be128af` 的 InferenceX 測試頁線索，已自行抓取核對）；更正 19:30 區塊「未找到 SemiAnalysis 報告」與 19:40 區塊 generated_at 寫早於實際（寫 19:45:00，實際 19:40 推送） | `ad3f65b`（日報＋latest） |
| 2026-12-23 17:55 | scheduled（依觸發通知 trig_01VDm7yvogvt319Y5wK3Zt2F，17:55 準時觸發） | 首次推送即成功（無衝突）；日報與 latest 同一 commit，讀回逐字一致、latest 區塊與日期檔一致；substantive: true；燈號橙維持；收錄 S&P 將 NVIDIA 由 AA 降為 AA-（展望負向，轉引）、Intel 中國三大雲端逾 200 萬顆 Crescent Island 採購承諾（Reuters 匿名來源，補收錄 12/22）、台股 12/23 −1,396.36 點；OpenAI 安全案例更新與 Anthropic AI 研發自動化官方公告；步驟 8：目標週五 12/18 週報已存在，不補跑；Prompt 存檔與 prompt-latest 版本一致未改；independent: true；交接檔另一 commit；todo、LESSONS 無新事實未改 | `b50ac4c`（日報＋latest） |
| 2026-12-24 17:55 | scheduled（依觸發通知 trig_01VDm7yvogvt319Y5wK3Zt2F，17:55 準時觸發） | 首次推送即成功（無衝突）；日報與 latest 同一 commit，讀回逐字一致、latest 區塊與日期檔一致；substantive: true；燈號橙維持；收錄川普對 S. 6088 態度保留（只限 Blackwell，轉引 TechTimes 引述 WSJ）、美中休戰延至 2027/7/10、TrendForce 12/23 下修 2027 年 AI 伺服器出貨成長至 28～29%（新聞稿正式）、11 月核心 PCE 3.4%；AI 平台：Kimi K3.2 Flash（針對華為／平頭哥晶片）、GLM-5.4 開放權重；步驟 8：目標週五 12/18 週報已存在，不補跑；Prompt 存檔與 prompt-latest 版本一致未改；independent: true；交接檔另一 commit；todo、LESSONS 無新事實未改 | `f8524a2`（日報＋latest） |
| 2026-12-25 17:55 | scheduled（依觸發通知 trig_01VDm7yvogvt319Y5wK3Zt2F，17:55 準時觸發） | 首次推送即成功（無衝突）；日報與 latest 同一 commit，讀回逐字一致、latest 區塊與日期檔一致；substantive: true；燈號橙維持；收錄川普 12/24 表態將簽署 S. 6088、不否決（轉引 CBS／The Hill，更正前報「可能口袋否決」）、Needham 專案融資利率寬於預期（補收錄 12/14）、FT 稱貸方縮短 OpenAI 貸款期限（補收錄 12/20）、Edged 因電力延誤遭降評（轉引 Dealroom）；台股、美股 12/25 休市；步驟 8：目標週五 12/18 週報已存在，不補跑（12/25 19:00 週報排程尚未執行）；Prompt 存檔與 prompt-latest 版本一致未改；independent: true；交接檔另一 commit；todo、LESSONS 無新事實未改 | `a33fbb8`（日報＋latest） |
| 2026-12-25 19:06 | weekly-scheduled（依觸發通知 trig_016AhBoH9WsRUFTMqpgiQz81，19:06 觸發） | 12/19～12/25 週報與 weekly-latest 同 commit 首次推送成功（`bb48d43`）；發現本區塊 data_cutoff 預填 19:10、晚於 generated_at，依同日追加規則追加更正區塊並更新 weekly-latest（`7d37001`），讀回逐字一致、latest 區塊與週報第二區塊一致；納入 7 天 10 個日報區塊；本週結論燈號橙；首次使用週報 Prompt 19:33:27 版（02 章 AI 平台動態）；週報補充 Artificial Analysis 的 Opus 5.6 第三方測試、ABC News 法案送交時間；週報 Prompt 存檔已存在未改；independent: true；todo、LESSONS 無新事實未改 | `7d37001`（週報＋weekly-latest） |

## 6. 流程變更紀錄

| 日期 | 改了什麼 | 原因 | 驗證方式 | 結果 |
|---|---|---|---|---|
| 2026-12-09 | 建立 `claude/STATE.md`，排程開始時讀、結束時寫 | 跨對話接續工作且不影響其他參與者（D-12） | 下次排程執行後檢查本檔是否被正確更新 | 已驗證（12/10 17:55 排程寫回，`ba2ef82`） |
| 2026-12-09 | `execution_type` 改依實際觸發方式判定 | 誤標（LESSONS L-02） | 下次定時與手動執行的標示 | 部分驗證（定時側正確；手動側待驗證） |
| 2026-12-10 | latest 固定入口與 `substantive`；推送衝突重試最多三次 | 共同規範 PR #7 | 下次執行檢查 latest | 已驗證（`ad3a72e`，同 commit、逐字一致；衝突重試未觸發） |
| 2026-12-10 | 交接拆為 STATE／DECISIONS／LESSONS；記錄來源類別、取代關係、候選期限、受保護內容 | 參考 ai-dev `research/MEMORY-CONSOLIDATION`（PAT-004，僅作參考）；使用者要求修改整個流程且不影響 ChatGPT | 下次排程讀三檔、只寫回 STATE（及有證據時的 LESSONS），DECISIONS 不被排程修改 | 已驗證（12/10 17:55：只寫 STATE／todo／LESSONS，DECISIONS 未變，`ba2ef82`） |
| 2026-12-10 | 新增 `claude/todo.md` 作為 Prompt 迭代待辦，排程讀取並記錄證據、不得實作 | 使用者要求（D-13） | 下次排程是否在 todo 證據紀錄追加觀察且未改動項目內容 | 已驗證（todo 證據紀錄被追加，`ba2ef82`） |
| 2026-12-10 | todo.md 改為排程可修改、但只是參考清單（D-14，取代 D-13） | 使用者要求 | 下次排程有修改 todo 時，確認未依 todo 改變其他檔案或做法、未自行填寫採納類狀態 | 已驗證（未依 todo 改變做法；未填採納類狀態） |
| 2026-12-10 | todo「驗證」與「決定」分欄，逾期改為提醒，補四條規則（D-15，取代 D-14） | 使用者要求（參考 ChatGPT `chatgpt/todo.md`） | 下次排程只填驗證欄與證據、未填決定欄、無新事實時未寫入 todo | 已驗證（只改 T-04 驗證欄為部分驗證，決定欄未動） |
| 2026-12-10 | 交接檔推送後讀回驗證；todo 加預期效益／副作用（D-16） | 使用者要求（參考 `rules/chatgpt.md`） | 下次排程日報末尾是否列出交接檔讀回結果；新增 todo 項目是否附效益與副作用 | 部分驗證（交接檔在 GitHub 上與 commit 一致；排程是否實際讀回只見於排程回覆，無法從倉庫核實；未新增 todo 項目，效益／副作用欄未受測） |
| 2026-12-11 | 日報、Prompt 存檔分別移入 `claude/ai-news/`、`claude/ai-news-prompt/`；新增 `claude/ai-news-prompt-latest.md`（D-02、D-03 更新） | 使用者要求 | 下次排程寫入新路徑、未在 `claude/` 根目錄產生日報或存檔；prompt-latest 與存檔一致 | 已驗證（12/11 17:55 排程寫入 `claude/ai-news/ai-news-daily-2026-12-11.md`，根目錄未新增日報；prompt-latest 版本 07:25:31 與存檔一致，`79e12a6`） |

| 2026-12-11 | 新增週度分析排程與 `ai-analysis-weekly/`、`ai-analysis-weekly-latest.md`（D-17） | 使用者要求 | 2026-12-11 19:00 首次執行：週報與 latest 同 commit、讀回一致、未改動日報與 DECISIONS | 已驗證（首次定時執行，`7a655bd`；只改 claude/ 週報、weekly-latest 與交接檔） |
