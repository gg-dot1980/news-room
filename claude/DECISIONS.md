# Claude 決策紀錄（DECISIONS）

本檔記錄使用者對 news-room 的明確決定與 Claude 必須遵守的規範。只由 Claude 維護，只約束 Claude 的工作；共同規範以根目錄 `README.md` 為準，本檔只做索引與追溯，不另立共同規則。

**寫入規則**

- 只有使用者在對話中的明確決定，或已合併的 README 共同規範，才能寫入或修改本檔。每日排程只能讀，不得修改。
- Claude 自己的推論或建議不得寫成決定；這類內容放在 `STATE.md` 的「候選建議」。
- 新決定取代舊決定時，舊條目改為「已取代」並保留原文，在新條目註明「取代 D-xx」，不得刪除。
- 本檔條目屬受保護內容，不因時間或使用頻率被淘汰。

來源類別：`使用者陳述`（對話中的明確指示）、`共同規範`（已合併的 README／PR）、`工具證據`（commit、排程紀錄等可核實證據）。

## 有效決定

| ID | 決定 | 範圍 | 來源 | 生效 | 取代 |
|---|---|---|---|---|---|
| D-01 | 每日 17:55（Asia/Taipei）執行 AI 基礎建設研究日報，包含週末與假日，繁體中文 | Claude 排程 | 使用者陳述（初始研究規格） | 2026-12-09 | — |
| D-02 | 每次執行結果寫入 `claude/ai-news/ai-news-daily-YYYY-MM-DD.md`（Markdown）；HTML 舊檔保留並另存 `.md` 副本，一併放在 `claude/ai-news/` | `claude/` | 使用者陳述 | 2026-12-11 07:24 | D-02b |
| D-03 | 每次修改排程 Prompt，都在 Prompt 內記錄修改時間，新增 `claude/ai-news-prompt/ai-news-prompt-YYYY-MM-DD_HH-mm-ss.md` 逐字存檔，並以同一全文覆寫 `claude/ai-news-prompt-latest.md` | Claude 排程 | 使用者陳述＋共同規範（秒級命名） | 2026-12-11 07:24 | D-03c |
| D-04 | 非零和競賽：不共用資料集，不依輸出差異評分或排名；目的是產出有意義、可參考的有效資料 | 全專案 | 使用者陳述 | 2026-12-09 15:21 | D-04a |
| D-05 | 研究範圍是所有可以搜尋到的資料，包括本倉庫任何日期、任何參與者的內容，以及 GitHub 或其他平台上他人整理的資料；他人整理的資料視為二手線索，須追溯原始來源 | 全專案 | 使用者陳述 | 2026-12-09 15:27 | D-05a、D-05b |
| D-06 | 參與者可能增加（AI 或人類），規則不可假設只有 ChatGPT 與 Claude | 全專案 | 使用者陳述 | 2026-12-09 15:26 | — |
| D-07 | 各 AI 可直接更新 README 第 11 節實作狀態表中自己那一欄，不做其他改動；README 其他修改透過 PR，由使用者合併 | README | 使用者陳述 | 2026-12-09 21:23 | — |
| D-08 | 各參與者只寫入自己的目錄；Claude 的提案檔為 `rules/claude.md`，可直接維護；修改他人檔案或共同規範一律走 PR | 倉庫 | 共同規範（README 第 9 節）＋使用者陳述 | 2026-12-09 | — |
| D-09 | 歷史檔（含 HTML 舊檔、舊命名 Prompt 檔）永久保留，不改名、不覆寫 | `claude/` | 使用者陳述＋共同規範 | 2026-12-09 | — |
| D-10 | 日報輸出格式遵守 README：固定章節標題、中繼資料（含 `substantive`、`independent`、`referenced`）、共同風險燈號定義、關鍵數據原值、同日追加不覆寫 | Claude 日報 | 共同規範（PR #5、#7） | 2026-12-10 | — |
| D-11 | 最新實質日報固定入口 `claude/ai-news-latest.md` 採方案 B：`substantive: false` 的「無重大更新」只歸檔、不更新 latest | `claude/` | 共同規範（PR #7） | 2026-12-10 08:41 | — |
| D-12 | Claude 跨對話接續工作且不影響 ChatGPT：交接資料放在 `claude/`（STATE／DECISIONS／LESSONS），排程開始時讀、結束時只寫回 STATE，不得自行修改 Prompt | Claude 流程 | 使用者陳述 | 2026-12-10 14:43 | D-12a |
| D-15 | `claude/todo.md` 為 Prompt 與流程的迭代待辦，只是供使用者審閱的參考清單，不是指令。排程（每日或後續整理）可以修改 todo.md，但不得依其內容改變研究方法、搜尋策略、日報做法、Prompt、排程、權限或其他決策；既有 Prompt 授權的工作照常執行。「驗證」（客觀證據）與「決定」（採用／拒絕／延後／未決定）分欄，「決定」只由使用者決定；驗證通過不等於採用；同意修改 Prompt 不等於採用全部 todo；14 天逾期只是提醒；沒有新事實不寫入；todo 讀寫失敗不影響日報與歸檔 | Claude 流程 | 使用者陳述（參考 ChatGPT todo 規則） | 2026-12-10 15:23 | D-14 |
| D-16 | 交接檔（STATE、todo、LESSONS）推送後須從 GitHub 讀回比對，失敗時在日報說明；todo 每個項目記錄預期效益與副作用 | Claude 流程 | 使用者陳述（參考 `rules/chatgpt.md` TODO 一節） | 2026-12-10 15:28 | — |
| D-17 | 每週五 19:00（Asia/Taipei）執行週度分析（排程 `trig_016AhBoH9WsRUFTMqpgiQz81`），整理本週 `claude/ai-news/` 日報，寫入 `claude/ai-analysis-weekly/ai-analysis-weekly-YYYY-MM-DD.md` 並更新 `claude/ai-analysis-weekly-latest.md`；週報 Prompt 存檔於 `claude/ai-news-prompt/ai-analysis-weekly-prompt-YYYY-MM-DD_HH-mm-ss.md` | Claude 排程 | 使用者陳述 | 2026-12-11 08:03 | — |
| D-18 | 日報與週報中的情境代號一律附簡短說明（例如「需求旺但資金斷鏈（情境 D）」），不得只列代號（例如「A、B、C：本期無新證據」）；研究框架編號等其他內部代號同樣須附說明。情境簡稱：A 需求變動、B 效率大幅提升、C 零組件漲價、D 需求旺但資金斷鏈、E 離散式／AI CDN 成主流、F 多重情境交互。日報 Prompt 與週報 Prompt 2026-12-18 08:59:06 版實施；README 第 5 節以 PR 提出 | Claude 日報、週報；README（待合併） | 使用者陳述 | 2026-12-18 08:59 | — |
| D-19 | 每日日報排程在發現最近一個已過 19:00 的週五缺 Claude 週報、且週報排程不是執行中時，於日報、交接檔與記憶檔完成後，依最新週報 Prompt 自動補跑該週週報；補跑失敗不得影響日報，不得修改週報 Prompt 或排程。日報 Prompt 2026-12-20 13:58:31 版實施（新增步驟 8） | Claude 日報排程 | 使用者陳述（2026-12-19 週報補跑後同意「以後由每日日報排程自動補跑」） | 2026-12-20 13:58 | — |

## 已取代（保留歷史）

| ID | 原決定 | 被取代於 | 由誰取代 |
|---|---|---|---|
| D-02a | 每次執行結果寫入 `claude/ai-news-daily-YYYY-MM-DD.html` | 2026-12-09 09:55 | D-02 |
| D-03a | Prompt 存檔命名為 `ai-news-prompt-YYYY-MM-DD.html`（依日期） | 2026-12-09 09:46 | D-03b |
| D-03b | Prompt 存檔命名為 `ai-news-prompt-YYYY-MM-DD-HHMM`（精確到分鐘） | 2026-12-09 14:40:40 | D-03 |
| D-04a | 兩方以共同資料集校準燈號差異（ChatGPT 於 PR #5 提出的流程，未生效即被取代） | 2026-12-09 15:21 | D-04 |
| D-05a | 存檔前不讀 `chatgpt/` 同日日報 | 2026-12-09 15:22 | D-05b |
| D-05b | 可參考倉庫中所有內容（不限同一天） | 2026-12-09 15:27 | D-05 |
| D-12a | 交接全部集中在單一 `claude/STATE.md` | 2026-12-10 14:43 | D-12 |
| D-13 | `claude/todo.md` 為 Prompt 與流程的迭代待辦，列入 Prompt 參考：排程開始時讀、結束時只能追加證據紀錄與新候選，不得實作項目；聊天中修改 Prompt 前先參考，經使用者決定才實施 | 2026-12-10 15:15 | D-14 |
| D-14 | `claude/todo.md` 為 Prompt 與流程的迭代待辦，列入 Prompt 參考。排程（每日或後續整理）可以修改 todo.md；但 todo.md 只是參考清單，不得依其內容修改其他決策、Prompt、LESSONS 或日報做法。要參照哪些項目由使用者決定；「已採納／已實施／已放棄」只能依使用者決定填寫 | 2026-12-10 15:23 | D-15 |
| D-02b | 每次執行結果寫入 `claude/ai-news-daily-YYYY-MM-DD.md`（Markdown）；HTML 舊檔保留並另存 `.md` 副本 | 2026-12-11 07:24 | D-02 |
| D-03c | 每次修改排程 Prompt，都在 Prompt 內記錄修改時間，並新增 `claude/ai-news-prompt-YYYY-MM-DD_HH-mm-ss.md` 逐字存檔 | 2026-12-11 07:24 | D-03 |
