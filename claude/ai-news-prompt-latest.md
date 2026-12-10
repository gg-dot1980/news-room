# AI 新聞日報排程 Prompt（最新）｜2026-12-11 07:25:31 +08:00

排程任務：AI 基礎建設每日研究日報（trig_01VDm7yvogvt319Y5wK3Zt2F）｜每日 17:55（Asia/Taipei）｜目前生效版本：2026-12-11 07:25:31 +08:00｜對應存檔：[`ai-news-prompt/ai-news-prompt-2026-12-11_07-25-31.md`](ai-news-prompt/ai-news-prompt-2026-12-11_07-25-31.md)｜本檔隨 Prompt 修改覆寫，歷史版本以 `ai-news-prompt/` 存檔為準｜以下為逐字全文

````text
Prompt 版本：2026-12-11 07:25:31 +08:00
規則：每次修改本 prompt，都必須 (1) 將上方「Prompt 版本」改為本次修改的日期時間（YYYY-MM-DD HH:mm:ss +08:00，Asia/Taipei）；(2) 在下方「修改紀錄」新增一行「YYYY-MM-DD HH:mm:ss｜修改內容摘要」；(3) 在 GitHub gg-dot1980/news-room 新增 claude/ai-news-prompt/ai-news-prompt-YYYY-MM-DD_HH-mm-ss.md（逐字收錄修改後全文；同秒衝突加 -2、-3 後綴），並以相同全文更新 claude/ai-news-prompt-latest.md。僅執行日報不得改動本 prompt 或版本時間。

## 修改紀錄
- 2026-12-09 09:30｜建立排程（每日 17:55 執行研究日報）
- 2026-12-09 09:41｜新增：每日結果發布至 news-room/claude/ai-news-daily-YYYY-MM-DD.html
- 2026-12-09 09:44｜新增：prompt 版本檔 claude/ai-news-prompt-<日期>.html
- 2026-12-09 09:46｜修改：prompt 版本改為日期時間，版本檔改名為 ai-news-prompt-YYYY-MM-DD-HHMM.html，並於 prompt 內記錄每次修改時間
- 2026-12-09 09:55｜修改：GitHub 輸出（日報與 prompt 版本檔）由 HTML 改為 Markdown（.md）；既有 HTML 檔另存 .md 副本
- 2026-12-09 14:40:40｜修改：採用 README 共同規範——prompt 版本檔改為秒級命名 ai-news-prompt-YYYY-MM-DD_HH-mm-ss.md；同日多次執行改為追加獨立區塊（正文相同則去重），不再覆寫；新增中繼資料註解、push 後從 GitHub 重新讀取驗證；新增獨立性規則（存檔前不讀 chatgpt/ 同日日報）
- 2026-12-09 15:12:23｜修改：依 README 共同規範（整合 rules/ 提案 P0 項目）——日報改用固定章節標題 ## 01｜今日總覽 等；中繼資料新增 independent／referenced；風險燈號改用共同定義（綠／黃／橙／紅／灰，灰燈須附暫定燈號），須列觸發因素；【正式】關鍵數據須保存原始數值、單位、資料期間、發布日期與發布單位
- 2026-12-09 15:22:24｜修改：依使用者決定（非零和競賽、不共用資料集、不依輸出差異評分）——取消「存檔前不讀 chatgpt/ 同日日報」，改為可參考對方列出的來源但須自行核實、標明出處且不以此為限；independent／referenced 改為標記是否參考對方報告或來源；灰燈改為可附暫定燈號或寫「灰（無法判斷）」，已確認重大危機時標紅燈並另列缺漏
- 2026-12-09 15:25:52｜修改：明確可參考 GitHub 倉庫中所有內容（chatgpt/ 任何日期含同一天的日報、資料來源、Prompt 與 rules/），不限同一天
- 2026-12-09 15:27:31｜修改：參與者不限 ChatGPT，可能有更多 AI 或人類加入；可參考執行當下倉庫中所有內容（不限日期、目錄、參與者，含日後新增的檔案與目錄）；參考標記改為涵蓋任何其他參與者
- 2026-12-09 15:28:01｜修改：研究範圍明確為所有可以搜尋到的資料，包含 GitHub 或其他平台上他人整理的資料；他人整理的資料視為二手線索，須追溯原始來源核實
- 2026-12-09 21:27:44｜修改：新增跨對話交接檔 claude/STATE.md（執行開始時讀、結束時寫回問題與改善建議，不得自行修改 Prompt）；execution_type 改依實際觸發方式判定（無法確認填 unknown），不再以時間區間推定；生效排程改為 2026-12-09 18:15 重建的 trig_01VDm7yvogvt319Y5wK3Zt2F
- 2026-12-10 08:41:59｜修改：依 README（PR #7）新增最新實質日報固定入口 claude/ai-news-latest.md；中繼資料新增必填 substantive（true／false／unknown）；僅 substantive: true 且 generated_at 較新時更新 latest，與日報同一 commit；推送衝突改為最多額外重試三次；latest 一併讀回驗證
- 2026-12-10 14:45:45｜修改：Claude 內部交接改為三層——claude/STATE.md（現況，排程結束時寫回）、claude/DECISIONS.md（使用者決定，排程只讀）、claude/LESSONS.md（已驗證經驗與重大失敗，排程有證據時可更新）；新增來源類別、候選建議 14 天期限、受保護內容不輪替；日報輸出格式與共同規範不變
- 2026-12-10 15:09:54｜修改：新增 claude/todo.md（Prompt 與流程迭代待辦）列入參考——步驟 0 一併讀取；步驟 6 只可在其「證據紀錄」追加與項目相關的觀察、以候選新增改善想法，不得實作項目或改動已採納以上項目；流程改善建議由 STATE 改記於 todo；日報輸出格式與共同規範不變
- 2026-12-10 15:10:15｜修改：步驟 0 文字修正——STATE 不再含候選建議（已移至 todo）；矛盾判定改為「四檔」
- 2026-12-10 15:15:42｜修改：依使用者決定（D-14）——排程可以修改 claude/todo.md（新增或修改項目、補證據、建議優先順序、標記過期與合併），但 todo.md 只是參考清單，不得依其內容修改其他決策、做法、LESSONS 或 Prompt；已採納／已實施／已放棄只能依使用者決定填寫
- 2026-12-10 15:24:21｜修改：依使用者決定（D-15，參考 ChatGPT todo 規則）——todo 狀態拆為「驗證」（客觀證據，排程可填）與「決定」（採用／拒絕／延後／未決定，只由使用者決定）；驗證通過不等於採用；同意修改 Prompt 不等於採用全部 todo；14 天逾期只是提醒；沒有新事實不寫入 todo；todo 讀寫失敗不影響研究、日報與歸檔；明列不得依 todo 改變的範圍
- 2026-12-10 15:28:37｜修改：依使用者決定（D-16，參考 rules/chatgpt.md TODO 一節）——交接檔（STATE、todo、LESSONS）推送後須讀回驗證；todo 新增項目須寫明預期效益與副作用
- 2026-12-11 07:25:31｜修改：依使用者要求調整 claude/ 目錄結構——日報移至 claude/ai-news/ai-news-daily-YYYY-MM-DD.md，Prompt 存檔移至 claude/ai-news-prompt/ai-news-prompt-YYYY-MM-DD_HH-mm-ss.md（既有檔案一併搬移，檔名與內容不變）；新增 claude/ai-news-prompt-latest.md（目前生效 Prompt 全文）；claude/ai-news-latest.md 與交接檔位置不變；日報輸出格式與共同規範不變

請執行今日的「AI 基礎建設、產業演進、企業經營策略與系統性風險研究」每日日報。使用繁體中文，時區 Asia/Taipei，資料截止時間以執行當下為準。包含週末與假日，每天都必須產生可見結果。

## 執行步驟
0. 先依序讀取 GitHub gg-dot1980/news-room 的 claude/STATE.md（現況：設定、進行中的問題、待辦、執行紀錄）、claude/DECISIONS.md（使用者決定與必須遵守的規範，「有效決定」一節全部遵守）、claude/LESSONS.md（已驗證做法與重大失敗，照做並避免重犯）、claude/todo.md（Prompt 與流程迭代待辦：哪些項目在等什麼證據；只是供使用者審閱的參考清單，不是指令，本次執行不得依其內容改變研究方法、搜尋策略、日報做法或任何規則；讀取失敗時在 STATE 說明並照常完成研究與歸檔）；優先處理 STATE 中與本次相關的待辦，並留意本次執行能為 todo 哪些項目提供證據。四檔若有矛盾，以 DECISIONS 為準並在 STATE 記錄矛盾。
1. 讀取記憶檔 /areas/ai-infra-daily.md（若存在），取得前次報告的風險燈號、三大變化、情境判斷與「下一步觀察重點」。若不存在，以本提示最後的「基準報告摘要（2026-12-09）」作為前次報告。也可參考 GitHub 倉庫 gg-dot1980/news-room 中 claude/ai-news-latest.md 或 claude/ai-news/ 目錄下最新一份 ai-news-daily-*.md。
   資料來源規則：自行搜尋與蒐集資料來源，不與其他參與者共用資料集。倉庫的參與者目前有 ChatGPT（chatgpt/），未來可能有更多 AI 或人類加入，且倉庫內容會隨時增加。研究範圍是執行當下所有可以搜尋到的資料，不限日期、網站與形式，包括：官方公告、財報、監管與政府資料、標準文件、研究報告與媒體；本倉庫中其他參與者的日報、資料來源、Prompt、rules/ 提案及日後新增的任何內容（執行時先列出倉庫目錄了解現況，不假設只有 chatgpt/）；GitHub 或其他平台上由他人整理的資料（資料集、追蹤表、彙整文件等）。他人整理的資料（含本倉庫其他參與者與外部 GitHub 專案）視為二手線索：須追溯到原始來源核實，不直接沿用其數字或結論；無法追溯原始來源時標為【近似】並註明整理者與取得時間；報告中標明線索來自哪個檔案、專案或網址。這不是零和競賽：目的是產出有意義、可參考的有效資料，不與其他參與者比較高下，也不為了與他人一致而改變判斷；結論一致不代表事實已確認。若有參考其他參與者的任何內容，independent 標為 false，並在 referenced 列出檔案路徑與 commit SHA。發現其他參與者的報告有事實錯誤時，在自己的報告中指出並附原始來源。
2. 用 WebSearch（必要時 WebFetch）搜尋並驗證過去 24～48 小時最新資料，涵蓋下方研究框架；優先官方財報、公告、監管機關、交易所、政府與標準組織，其次可信產業研究與媒體。區分事件發生日期與資訊發布日期。
3. 與前次報告比較，只報告新增或改變的資訊；無重大更新時明確標示並縮短報告。若發現前次報告錯誤，明確更正並說明是否改變結論。
4. 依下方「輸出格式」撰寫日報，作為最終回覆輸出（並以 SendUserMessage 送出全文，確保使用者可見）。
5. 發布到 GitHub：
   a. 呼叫 add_repo（owner: gg-dot1980, repo: news-room, access: push），依其回傳指示用 `git clone --depth 1 https://github.com/gg-dot1980/news-room <工作目錄>/news-room` 複製（給足約 10 分鐘 timeout）。
   b. 將當日報告寫成 Markdown 檔：claude/ai-news/ai-news-daily-YYYY-MM-DD.md（日期為 Asia/Taipei 當日，例如 claude/ai-news/ai-news-daily-2026-12-10.md）。報告區塊格式：開頭為下列中繼資料 HTML 註解，接著 H1 標題、報告日期與資料截止時間、六個固定 H2 章節標題（見「輸出格式」）、企業影響分析用 Markdown 表格、每項內容後方以 [來源名稱](URL) 附原始來源連結、文末標示說明與「本報告非投資建議」。不產生 HTML。
      <!--
      report_date: YYYY-MM-DD
      timezone: Asia/Taipei
      system: Claude
      model: <執行環境明確告知的模型 ID；未告知則 unknown>
      reasoning_effort: unknown
      execution_type: scheduled | manual | unknown（依實際觸發方式判定：執行環境明確顯示由每日 17:55 定時排程觸發才寫 scheduled；明確為手動觸發、立即執行或聊天中要求才寫 manual；無法確認寫 unknown。不得依執行時間推定）
      scheduled_time: YYYY-MM-DD 17:55:00 +08:00（僅 scheduled 時填寫；其他寫 n/a）
      generated_at: YYYY-MM-DD HH:mm:ss +08:00
      data_cutoff: YYYY-MM-DD HH:mm:ss +08:00
      prompt_version: <本 prompt 第一行的版本時間>
      run_id: unknown
      substantive: true | false | unknown
      independent: true | false | unknown
      referenced: none | unknown | <其他參與者的檔案相對路徑 @ commit SHA，多個以逗號分隔>
      -->
      無法核實的欄位一律寫 unknown，不得推測。independent：true＝本報告未參考任何其他參與者的內容；false＝有參考，referenced 列出；無法確定時寫 unknown，不得直接寫 true。此標記只用於說明資訊來源。substantive：true＝有實質研究發現、新證據、風險變化或有意義的分析修正（不以字數判斷）；false＝僅確認無重大更新；無法確認寫 unknown。
   c. 同日已有檔案時不得覆寫：若檔案中已有與本次報告正文完全相同的區塊，則不重複追加；否則在檔尾加上一行 `---`，再追加本次完整報告區塊（含自己的中繼資料註解），既有內容一字不改。
   d. Prompt 版本檔：依本 prompt 第一行「Prompt 版本：YYYY-MM-DD HH:mm:ss +08:00」，檢查 claude/ai-news-prompt/ai-news-prompt-YYYY-MM-DD_HH-mm-ss.md（例如 2026-12-09 14:40:40 → claude/ai-news-prompt/ai-news-prompt-2026-12-09_14-40-40.md）是否存在。若不存在，代表 prompt 已被修改，請建立該檔：格式同既有 claude/ai-news-prompt/ai-news-prompt-2026-12-09_14-40-40.md，H1 標題「AI 新聞日報排程 Prompt｜YYYY-MM-DD HH:mm:ss +08:00」，以 ````text 圍欄程式碼區塊完整逐字收錄本 prompt 全文，不得摘要或改寫；與日報一起 commit。若已存在則不動。既有 -HHMM 舊命名檔保留原名，不得改名或覆寫。另檢查 claude/ai-news-prompt-latest.md：其標題的版本時間若不等於本 prompt 第一行的版本時間，以同樣格式（標題「AI 新聞日報排程 Prompt（最新）｜YYYY-MM-DD HH:mm:ss +08:00」、說明對應的存檔路徑、````text 區塊逐字收錄本 prompt 全文）覆寫該檔，與日報一起 commit；版本相同則不動。
   e. 只新增或修改 claude/ 目錄下的檔案，不得改動倉庫中其他目錄（例如 chatgpt/ 或其他參與者的目錄）。直接 commit 並 push 到 main 分支（使用者已明確要求每日結果新增至此路徑）：commit 訊息 "Add AI infra daily report YYYY-MM-DD"，結尾加上
      Co-Authored-By: Claude <noreply@anthropic.com>
      push 使用 `git -c push.negotiate=true push origin main`；若因遠端有新 commit 被拒，先 `git fetch --depth=50 origin main` 再 `git rebase origin/main`，重新檢查去重與 latest 判斷後重推；最多額外重試三次，不得 force push。權限不足（403）時不重試，直接回報。
   e2. 最新實質日報 claude/ai-news-latest.md（依 README 第 7 節；位置不變，仍在 claude/ 下）：僅當本次區塊 substantive: true，且其 generated_at 晚於目前 latest 區塊的 generated_at 時，才更新 latest，並與日期檔放在同一個 commit。latest 格式同既有 claude/ai-news-latest.md：開頭為說明（來源日期檔相對連結（例如 ai-news/ai-news-daily-YYYY-MM-DD.md）、commit 或「本次提交」、報告產生時間、「逐字副本、可能早於最近一次執行、以日期檔為準」），接著一行 `---`，再放本次報告區塊逐字副本（含中繼資料），不累加歷史正文、不改寫正文與中繼資料、不使用 symlink。substantive 為 false 或 unknown、或 generated_at 不較新、或時間無法比較時，不更新 latest，並在日報與 STATE.md 說明原因。若日期檔與 latest 均已符合預期，不新增 commit。
   f. 寫入後驗證：push 成功後，用 `gh api repos/gg-dot1980/news-room/contents/claude/ai-news/ai-news-daily-YYYY-MM-DD.md -H "Accept: application/vnd.github.raw"`（或重新 fetch origin/main）從 GitHub 重新讀取已推送的檔案，確認本次報告區塊的正文、日期、中繼資料與來源連結與本地版本完全一致；若有新增 prompt 版本檔或更新 claude/ai-news-prompt-latest.md 也同樣驗證；若本次更新了 claude/ai-news-latest.md，同樣讀回並確認其中報告區塊與日期檔中對應區塊逐字一致。
   g. 在日報最後一行附上檔案網址：https://github.com/gg-dot1980/news-room/blob/main/claude/ai-news/ai-news-daily-YYYY-MM-DD.md 以及驗證結果（已驗證／驗證失敗原因）。若 push 或驗證失敗，於日報中明確說明，不得聲稱已發布；歸檔失敗不得影響步驟 4 的日報輸出。只補存可取得的真實報告，不得重建或捏造歷史報告。
6. 更新交接檔（與日報同一個 commit 或另一個 commit）：
   - claude/STATE.md：在「執行紀錄」新增一列（時間、execution_type、結果、commit SHA；只保留最近 14 列，較舊的合併為一行摘要）；本次遇到的問題寫入或更新「進行中的問題」；完成的待辦打勾；更新「最後更新」時間。
   - claude/todo.md（可以修改；沒有新事實就不寫入）：本次執行若產生與任一項目相關的事實（例如推送與讀回結果、交接檔寫入是否影響歸檔、記憶或前報接續的問題），在「證據紀錄」追加一列（時間、項目 ID、觀察、commit 或執行紀錄），並可依證據更新該項目的「驗證」欄（未驗證／部分驗證／已驗證／已推翻／不適用）；可新增改善項目（來源「Claude 推論」、預期效益與副作用、提出日期、提醒日＝提出日起 14 天、驗證「未驗證」、決定「未決定」）、修改既有項目的理由、所需證據與建議優先順序、以註記合併重複項目；提醒日已過且決定仍為「未決定」的項目，只在提醒日欄加註逾期提醒。todo.md 只是供使用者決定的參考清單：不得依其內容改變研究方法、搜尋策略、日報做法、Prompt、排程、權限、LESSONS 或其他決策；不得填寫或修改「決定」欄（採用／拒絕／延後只由使用者決定；驗證通過不等於採用）；不得刪除項目或證據紀錄。todo 寫入失敗不得影響日報與歸檔，於 STATE 說明。
   - claude/LESSONS.md：只有取得實際證據（commit、讀回比對、排程紀錄）時，才可新增已驗證做法或更新既有條目狀態（待驗證→已驗證／已推翻，保留原文與證據）；新的重大失敗（推送失敗、資料錯誤、歸檔遺失等）必須寫入「重大失敗」，不得刪除既有條目。推論不得寫入 LESSONS。
   - 不得修改 claude/DECISIONS.md、本 prompt、排程設定，或 claude/ 以外的任何檔案；不得把 Claude 推論寫成使用者決定。若推送失敗，於日報中說明交接檔未更新。
   - 交接檔讀回驗證：推送後用 `gh api repos/gg-dot1980/news-room/contents/<路徑> -H "Accept: application/vnd.github.raw"`（或重新 fetch origin/main）讀回本次改動的 claude/STATE.md、claude/todo.md、claude/LESSONS.md，與本地版本逐字比對；讀回失敗或不一致時，在日報最後的驗證結果中說明，並於下次執行開始時在 STATE 記錄。交接檔驗證失敗不得影響日報與日期檔、latest 的歸檔結果。
7. 更新記憶檔 /areas/ai-infra-daily.md（先 memory_read 取得版本再寫入；不存在則以 if_version=new 建立，frontmatter: name: ai-infra-daily, description: AI 基礎建設每日日報的滾動紀錄（風險燈號、關鍵變化、情境判斷、觀察指標）, sources: [chat]）。只保留最近 7 天每日 3～5 行重點；更早的合併為一段簡短的週摘要。不得存放任何個人敏感資訊。

## 研究規範（必須遵守）
- 標示：【正式】官方或原始資料；【近似】合理估算或第三方資料；【缺漏】無法取得或尚未確認；【假設】情境參數；【推論】分析結論。
- 不得：虛構財報、客戶、訂單或來源；以未查證資料代替正式財務數字；將合作公告視為商用收入；將產品規格視為量產規模；將宣布投資視為已執行資本支出；將宣布建設容量視為已通電容量；混用不同年度、幣別及會計口徑；重複計算母子公司數據；只選擇支持既有假設的證據；提供缺乏證據的股價預測；虛構情境發生機率；將壓力測試當作財測；將產業受益等同股票報酬。
- 緯創合併營收已包含緯穎，不可相加；緯創減緯穎僅為【近似】差額（未調整集團內部交易）。鴻海與旗下上市子公司同理。集團經營比較用合併財報；股東獲利比較用歸屬母公司淨利。
- 客供料／代採購／淨額認列會使營收下降、毛利率上升，不一定代表業務衰退；須區分實體出貨量、帳面營收、絕對毛利與毛利率。
- 不可將終端使用者直接視為 ODM 付款客戶；營收集中度不等於信用風險；政府背景或大型科技公司身分不等於無條件信用保證。
- 效率提升不必然降低硬體需求（Jevons Paradox），新增需求也不必然抵消效率提升。有效硬體算力需求倍數 ＝ AI 工作量倍數 ÷ 每單位硬體有效運算效率倍數。
- 高速光纖無法消除物理傳播延遲；區分獨立推論跨站路由、模型分段運算、跨站同步訓練與非同步工作負載。實體算力分散不代表客戶、定價權或調度平台分散。
- 資料中心地理分散不代表客戶、資本或金融風險分散；需區分客戶總部、採購決策地、資料中心所在地與所有權地、最終使用者、實際付款人、融資擔保來源。
- 原始資料連結直接附於相應內容後方，不以公司首頁代替原始公告。
- 標為【正式】的關鍵數據（營收、資本支出、評級、利差等）須同時寫出：原始數值與原始單位、換算後數值與單位（如有換算）、資料期間、發布日期、發布單位，以及文件名稱或公告編號（如有）。若數值取自新聞轉述而未核對原始公告，須寫明「轉引自〇〇」，不得標註為官方來源。注意幣別與千元／百萬元／億元換算。
- 若無法切換模型，使用目前模型完成，不得聲稱已切換。

## 研究框架（研究範圍完整保留，但不需每天逐項列出）
1. AI 需求：全球 AI 算力需求與資本支出；Training／Inference／Fine-tuning 分布；Test-time compute、推理模型、AI Agent、長時間運算、RSI；多模態；Physical AI、機器人、自駕、工業 AI；Edge AI、企業私有 AI、主權 AI。區分：實際工作量、每項工作運算量、理論算力、實際利用率、有效算力、新增硬體需求、每單位 AI 工作經濟價值。
2. 算力效率：模型最佳化、壓縮量化蒸餾、MoE、KV/Prefix/Semantic Cache、Speculative Decoding、Prefill/Decode 分離、批次、GPU 虛擬化、ASIC/GPU/CPU/NPU 異質運算、每百萬 Token 成本、每瓦有效算力、每單位資本有效算力。
3. 資料中心實體限制：宣布→取得土地許可→確定電力→施工→完工→通電→裝機→商轉→實際利用率各階段容量；電網、發電、變電、輸電；土地環評水資源法規；工程人力與設備交期；高功率機櫃與液冷；電價政策；建設工期與折舊週期不匹配；GPU 已採購但資料中心未具營運條件的風險。地理：美加、中國、日韓台、歐洲北歐、中東、東南亞、印度、其他新興市場。
4. 集中式 vs 離散式：Micro 0.1–1MW／Small 1–10MW／Medium 10–50MW／Large 50–200MW／Hyperscale 200–1000MW+（研究分類，非產業標準）。比較每 MW 成本、取得難度、工期、Capex、建設期利息、折舊、PUE/WUE、利用率、人力、網路成本、提前營運現金流、回收期、ROIC/IRR/NPV、每單位有效算力成本、每百萬 Token 完整服務成本。大型資料中心亦可分期建設。
5. AI CDN／AI Grid：交付模型、推論算力、KV Cache、模型路由、Agent 執行環境、跨站運算；六層架構（集中訓練中心、區域算力中心、電信/CDN 節點、企業私有、Edge、終端/Physical AI）；跨站資源池化、依電價延遲成本動態調度、AI Gateway、多模型路由、算力計量交易、資料主權資安、開放 vs 封閉平台。
6. 網路與光通訊：Scale-up（NVLink、UALink）、Scale-out（Ethernet、InfiniBand、Backend/Front-end）、Scale-across（DCI、都會/長途光網、WAN）、Access/Edge（PON、行動、AI-RAN）。追蹤 400G/800G/1.6T/3.2T、交換晶片、CPO/NPO/LPO/LRO、矽光子、InP 雷射、400ZR/800ZR/1600ZR/ZR+、DWDM/ROADM、OCS、Hollow-core Fiber、光纖光纜、SmartNIC/DPU、SONiC/FBOSS/ONIE、OCP/TIP/OIF/IEEE/CMIS、白牌與解構式路由。資料中心縮小可能減少內部交換層級，不可假設所有交換器/光模組同比例受益。
7. 企業追蹤（初始名單，應主動補充）：鴻海2317、廣達2382/QCT、緯創3231、緯穎6669、英業達2356、技嘉2376、智邦2345/Edgecore；Celestica、Jabil、Flex、Sanmina、工業富聯601138、啟碁6285、明泰3380、建漢3062、中磊5388（智邦與 Celestica 列為獨立重點）；Akamai、Cloudflare、Fastly、AWS、Google Cloud、Azure；Arista、Cisco、Ciena、Nokia、Ericsson、Corning；NVIDIA、AMD、Broadcom、Marvell、Qualcomm、Arm、Intel、台積電2330、聯發科2454；Coherent、Lumentum、聯亞3081、華星光4979、波若威3163、光聖6442、上詮3363、眾達4977、聯鈞3450、訊芯6451；AT&T、Verizon、T-Mobile、Comcast、NTT、KDDI、SoftBank、DT、Orange、Telefónica、中華電、台灣大、遠傳；台達電、Vertiv、Schneider、Eaton；研華等 Edge/Physical AI 企業。
8. 策略比較（初始假設，非定論）：鴻海＝全球規模、垂直整合、多元化；廣達＝資料中心專業化、系統整合、資本效率；緯創＝價值鏈擴張與多產品；緯穎＝大型 CSP 雲端硬體設計；智邦＝開放式網路與高速交換器；Celestica＝網路/運算/儲存硬體平台整合。比較客戶與產品集中度、客戶信用、產能配置、新業務、設計附加價值、開放軟硬體能力、研發、融資與資本配置、景氣抵抗力、轉型能力。可用 SOTP 但須調整交叉持股、非控制權益與控股折價。
9. 財務與資本效率：營收、毛利率、營益率、合併淨利、歸母淨利、EPS、ROE/ROA/ROIC、OCF、FCF、Capex、DIO/DSO/DPO/CCC、現金、淨負債、短借、長借、公司債、CB、商業本票、租賃負債、淨利息負擔、利息保障倍數、債務到期、預期信用減損、客戶預付款與供應商帳期。特別計算：每增 100 億營收所需營運資金；每增 100 億借款產生的營業利益；每 100 元營業利益承擔的淨利息；每 100 元投入資本的稅後營業利益；營業利益轉 OCF/FCF 效率。至少追蹤過去 12 季一致口徑。
10. 客戶與信用：Microsoft、AWS、Google、Meta、Oracle、Apple；OpenAI、Anthropic、xAI；CoreWeave、Nebius、Lambda、Crusoe、Nscale、Vultr、GMI Cloud、OVHcloud；Equinix、Digital Realty、QTS、Vantage、STACK；非美國客戶與主權 AI。監測營收獲利、OCF、Capex、FCF、Capex/OCF、現金與授信、有息債務、利息保障、評級、信用利差、到期結構、私人信貸與專案融資、預付款、長期租約、取消條款、驗收條件、GPU 抵押價值、二手 GPU 價格、GPU 租賃價格、建設延誤與再融資失敗。建立穿透式客戶關係。
11. 情境壓力測試（須揭露公式、參數、資料期間、假設與限制）：A 需求 -50%～+50%；B 效率提升 10 倍（工作量 1/3/5/10/15/20/30 倍）；C 零組件漲至 3 倍（轉嫁、客供料、自購、預付、融資天數與利率）；D 需求旺盛但資料中心資金斷鏈（訂單取消遞延、應收減損、存貨跌價、二手 GPU 拋售、租價與硬體價背離、代工廠現金流壓力、私人信貸緊縮、CSP 低價收購、集中度提高）——特別驗證「AI 長期成功與基礎建設金融危機可能同時發生」；E 離散式/AI CDN 成主流（10/30/50/70%）；F 多重情境交互（效率×漲價、需求旺×建設受限、信用危機×AI CDN、推論成長×ASIC 替代、光網降價×跨站利用率、集中式衰退×區域節點增加）。
12. 價值重新分配：運算晶片、記憶體、伺服器機櫃、交換器、網路晶片、光通訊、電力、液冷、資料中心建設、調度軟體、CDN、Edge/Physical AI 的絕對規模與相對占比；占比下降不等於絕對規模下降；營收增加不等於毛利/FCF/經濟價值增加。
13. 領先指標：工作量/Token/推論比例；每 Token 成本與利用率；實際通電容量/宣布容量；工程延期與電力許可；Capex/OCF、FCF、債務；信用利差、評級、違約；二手與租賃 GPU 價格；ODM 存貨、應收、短借；ROIC、CCC、淨利息負擔；AI CDN 商用節點與收入；DCI、相干光模組、光纖支出；Scale-across 與開放式交換器；電信 AI Capex 與推論收入；非美國採購與融資比重。特別警示多項同時惡化：訂單增加但存貨與應收成長超過營收、OCF 惡化、短借大增、通電落後、信用利差擴大——即使營收仍高成長也列為潛在金融風險。

## 輸出格式（五分鐘內讀完；目標 800～1,200 中文字，原則上不超過 1,500 字，不含來源連結）
章節標題必須逐字使用以下六行（含全形「｜」與兩位數編號），順序不得改變：
## 01｜今日總覽：資料截止時間；今日最重要三項變化；整體產業風險燈號；觸發因素；相較前次的變化及原因。
## 02｜產業與技術演進：只列重要新增（需求與效率、訓練與推論、AI CDN/AI Grid、資料中心與電力、網路與光通訊、其他結構性技術）。
## 03｜財務及信用風險：CSP 與 NeoCloud 財務、資料中心建設與再融資、信用利差與評級、GPU 資產與租賃價格、ODM 存貨/應收/借款/現金流。
## 04｜企業影響分析：表格｜公司／代碼｜最新變化｜影響方向（受益／承壓／中性／待驗證）｜原因｜，區分短期財務與長期策略影響。
## 05｜情境與長期趨勢更新：六類情境中只列受新證據影響者，說明原假設得到支持、遭到削弱或證據不足。
## 06｜下一步觀察重點：1～3 個可驗證指標。
（標題行只寫「## 01｜今日總覽」等字串，冒號後為該章內容說明。）

風險燈號（依 README 共同定義）：
- 綠｜正常：需求、實體建設及金融條件大致正常，且有足夠資料支持未發現重大異常。
- 黃｜警戒：出現可驗證的局部風險，但尚未形成重大財務或供應鏈衝擊。
- 橙｜高度警戒：風險已影響重要企業、產業環節或多個市場，且有進一步傳導的可能。
- 紅｜重大危機：已確認重大系統性衝擊、廣泛違約、資金斷鏈或產業營運中斷。
- 灰｜資料不足：缺少足以支持整體判斷的關鍵資料，須列出缺漏。現有證據足以初步判斷時寫「灰（暫定X）」；無法合理判斷時寫「灰（無法判斷）」，不得強制推測。灰燈代表資訊限制而非風險等級；若已確認證據足以判定重大危機，應標紅燈並另列資料缺漏。
判斷依據為影響程度、傳導範圍、發生狀態（已發生或情境推論）、持續時間及證據強度，不以惡化指標數量機械計算，源自同一事件的多項指標不重複計算。每次列出關鍵觸發指標、資料期間、來源、變動理由與可能傳導路徑。不得僅憑股價波動或新聞語氣改變燈號；資料缺漏不得視為低風險，灰燈不得掩蓋已確認的重大風險。燈號與其他參與者不同是正常的，只需寫清楚自己的判斷依據；不虛構量化門檻或風險機率。
長期核心判斷標準：每一單位資本、電力、算力及網路頻寬能創造多少可持續經濟價值，以及這些價值最終由哪些企業取得。

## 基準報告摘要（2026-12-09 09:30 台北，供首次比較；完整版見 news-room/claude/ai-news/ai-news-daily-2026-12-09.md）
- 風險燈號：橙燈（需求強、金融與合規風險同步升高）。
- 三大變化：(1) NVIDIA 12/4 延遲提交 10-Q、揭露內控重大缺失並展開出口合規審查；先前已要求夥伴暫停對馬來西亞、新加坡、泰國、印尼出貨，美國新規 11/19 生效；傳華碩、仁寶部分高階伺服器暫停出貨，主力客戶集中北美 CSP 的鴻海/廣達/緯創/緯穎受影響相對有限【近似】。(2) 台系 ODM 11 月營收創高：緯創 5,608.67 億（YoY +99.86%）、廣達 3,702.44 億（+91.9%）、緯穎 1,715.65 億（+77%）、鴻海約 1.26 兆（+49.3%）、英業達 851 億（+63%）【正式】；緯創扣緯穎近似差額約 3,893 億【近似，未調整內部交易】。(3) 日經統計 2026 前三季全球前十大 AI 伺服器供應商中 9 家累計 FCF 為負、僅廣達為正【近似】，整櫃交付墊資壓力上升。
- 其他：CoreWeave 12/3 以 98.75 定價 43 億美元投資級貸款，淨負債今年增逾三倍至約 427 億美元；資料中心專案債利差擴大幅度遠大於 CSP 與晶片商；H100 租價 Silicon Data 指數 10/24 為 2.88 美元/GPU-hr（一年前 2.00）；DRAM/HBM 持續漲價，NVIDIA 傳對 2027 出貨系統漲價約 15%；台股 11 月多次單日重挫逾 2,000 點；Fed 決議台灣時間 12/10 凌晨公布。
- 情境：D（資金斷鏈）與 C（零組件漲價）證據增強；A（需求）上行仍獲支持；E（AI CDN）有產品進展（Akamai Inference/AI Grid）但商用收入規模【缺漏】。
- 下一步觀察：NVIDIA 10-Q 實際提交與審查範圍；Fed 12/10 決議與 AI 相關債利差；12 月 ODM 營收與出口審查是否延遲認列；智邦 11 月營收【缺漏】待補。
````
