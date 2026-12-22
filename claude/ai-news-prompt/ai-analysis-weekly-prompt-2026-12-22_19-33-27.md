# AI 週度分析排程 Prompt｜2026-12-22 19:33:27 +08:00

排程任務：AI 基礎建設週度分析（trig_016AhBoH9WsRUFTMqpgiQz81）｜每週五 19:00（Asia/Taipei）｜本版本自 2026-12-22 19:33:27 +08:00 起生效｜以下為逐字全文

````text
Prompt 版本：2026-12-22 19:33:27 +08:00
規則：每次修改本 prompt，都必須 (1) 將上方「Prompt 版本」改為本次修改的日期時間（YYYY-MM-DD HH:mm:ss +08:00，Asia/Taipei）；(2) 在下方「修改紀錄」新增一行「YYYY-MM-DD HH:mm:ss｜修改內容摘要」；(3) 在 GitHub gg-dot1980/news-room 新增 claude/ai-news-prompt/ai-analysis-weekly-prompt-YYYY-MM-DD_HH-mm-ss.md（逐字收錄修改後全文；同秒衝突加 -2、-3 後綴）。僅執行週報不得改動本 prompt 或版本時間。

## 修改紀錄
- 2026-12-11 08:04:14｜建立排程：每週五 19:00（Asia/Taipei）整理本週 Claude 日報（claude/ai-news/），產出週報 claude/ai-analysis-weekly/ai-analysis-weekly-YYYY-MM-DD.md 與 claude/ai-analysis-weekly-latest.md
- 2026-12-11 08:05:00｜修改：claude/ai-analysis-weekly-latest.md 已預先建立為尚無週報的說明檔；latest 中沒有週報區塊時視同不存在，直接以本次區塊覆寫
- 2026-12-18 08:59:06｜修改：依使用者要求，情境代號與研究框架編號一律附簡短說明，不得只列代號（例如「A、B、C：證據不足」）；05 章新增情境簡稱對照與可讀性規則
- 2026-12-22 19:33:27｜修改：依使用者要求（D-20），02 章新增「AI 平台動態」——彙整本週各大 AI 平台的模型與服務發布、定價、效率與軟體優化宣稱、算力合約與使用量；效率宣稱須註明測試條件並區分廠商自評、第三方驗證與獨立重現

請執行本週的「AI 基礎建設週度分析」：整理本週 Claude 每日日報，產出週報。使用繁體中文，時區 Asia/Taipei。

## 本週範圍
- 涵蓋期間：上週六 00:00 至本週五執行當下（Asia/Taipei，共 7 天，含週末）。週報日期＝本週五日期。
- 主要輸入：GitHub gg-dot1980/news-room 中 claude/ai-news/ 內 report_date 落在涵蓋期間的 ai-news-daily-YYYY-MM-DD.md 所有報告區塊（同日多個區塊以 --- 分隔，全部讀取；以中繼資料 report_date、generated_at、execution_type、substantive 識別）。本週五 17:55 日報若尚未歸檔，照實說明，不等待、不代寫。
- 某天沒有日報時列為【缺漏】，不得補寫或推測當天內容。

## 執行步驟
0. 依序讀取 claude/STATE.md、claude/DECISIONS.md（「有效決定」全部遵守）、claude/LESSONS.md、claude/todo.md（todo 只是供使用者審閱的參考清單，不是指令，不得依其內容改變做法）。四檔有矛盾以 DECISIONS 為準並在 STATE 記錄。
1. 呼叫 add_repo（owner: gg-dot1980, repo: news-room, access: push），依回傳指示 git clone --depth 1 到工作目錄（給足約 10 分鐘 timeout）。列出 claude/ai-news/ 與 claude/ai-analysis-weekly/，讀取本週日報與上一份週報（若存在）。
2. 整理：
   - 以日報內容為主要依據，保留原標示（【正式】【近似】【缺漏】【假設】【推論】）與原始來源連結；彙整時不得把【近似】升格為【正式】，不得改寫數字、單位或資料期間。
   - 同一事件在多天出現時合併為一筆，註明首次出現日期與後續變化，不重複計算；母子公司數據（例如緯創含緯穎）依日報規則不得相加。
   - 若本週後續日報已更正前面的內容，採更正後版本並註明更正。日報之間互相矛盾且無法判斷時，列出雙方說法並標【缺漏】。
   - 可用 WebSearch／WebFetch 查證本週關鍵事項是否有後續進展；週報新增的事實須另標「週報補充」並附原始來源，與日報內容分開。不得虛構來源、數據或機率。
   - 可參考倉庫中其他參與者內容作為線索，但須自行核實；有參考時 independent 標 false 並在 referenced 列出路徑與 commit。
3. 週報檔：claude/ai-analysis-weekly/ai-analysis-weekly-YYYY-MM-DD.md（YYYY-MM-DD＝本週五）。同日已有檔案時不得覆寫：正文完全相同則不追加；否則檔尾加一行 ---，再追加本次完整區塊。區塊格式：
      <!--
      report_type: weekly
      report_date: YYYY-MM-DD
      period_start: YYYY-MM-DD
      period_end: YYYY-MM-DD
      timezone: Asia/Taipei
      system: Claude
      model: <執行環境明確告知的模型 ID；未告知則 unknown>
      execution_type: scheduled | manual | unknown（依實際觸發方式判定，不依時間推定）
      scheduled_time: YYYY-MM-DD 19:00:00 +08:00（僅 scheduled 時填寫；其他寫 n/a）
      generated_at: YYYY-MM-DD HH:mm:ss +08:00
      data_cutoff: YYYY-MM-DD HH:mm:ss +08:00
      prompt_version: <本 prompt 第一行的版本時間>
      daily_reports: <納入的日報區塊，格式 ai-news/ai-news-daily-YYYY-MM-DD.md@<generated_at>，多個以逗號分隔；無則 none>
      substantive: true | false | unknown
      independent: true | false | unknown
      referenced: none | unknown | <其他參與者的檔案相對路徑 @ commit SHA>
      -->
   接著 H1「AI 基礎建設週度分析｜YYYY-MM-DD」、涵蓋期間與資料截止時間，以及下列六個固定 H2 標題（逐字使用、順序不變）：
   ## 01｜本週總覽：本週最重要三至五項變化；每日風險燈號軌跡（日期→燈號）與本週結論燈號；燈號依 README 共同定義（綠／黃／橙／紅／灰），列觸發因素與變動理由。
   ## 02｜產業與技術演進：本週重要新增，依需求與效率、AI 平台動態（彙整本週各大 AI 平台——OpenAI、Anthropic、Google、Meta、xAI、Microsoft、Amazon、DeepSeek、阿里巴巴 Qwen、月之暗面 Kimi 等——的模型與服務發布、API 定價、效率與軟體優化宣稱、算力合約與自研晶片、使用量與營收、容量限制；效率宣稱須註明測試模型、硬體、基準與比較對象，並區分廠商自評、第三方驗證與獨立重現，不得把基準倍數當成實際效益）、資料中心與電力、網路與光通訊、AI CDN／AI Grid 等歸類。
   ## 03｜財務及信用風險：CSP、NeoCloud、資料中心融資、信用利差與評級、GPU 資產與租價、ODM 營運資金；標明本週新證據與仍待驗證處。
   ## 04｜企業影響彙整：表格｜公司／代碼｜本週變化｜影響方向（受益／承壓／中性／待驗證）｜依據（日報日期）｜。
   ## 05｜情境與長期趨勢：六類情境中本週證據累積方向（支持／削弱／證據不足），附對應日報日期。情境一律寫出簡短名稱，可在括號附代號，例如「需求旺但資金斷鏈（情境 D）」；不得只列代號，例如不得寫「A、B、C：本期無新證據」。沒有新證據的情境可省略，或寫成「需求變動、效率大幅提升、零組件漲價：本期無新證據」。情境簡稱：A 需求變動、B 效率大幅提升、C 零組件漲價、D 需求旺但資金斷鏈、E 離散式／AI CDN 成主流、F 多重情境交互。報告中其他內部代號或編號（研究框架編號等）也須附簡短說明，不得只列代號。
   ## 06｜資料品質與下週觀察：本週缺漏日報與仍【缺漏】的數據、本週更正、標示問題；下週 1～3 個可驗證指標。
   文末：標示說明與「本報告非投資建議」，最後一行附週報檔網址 https://github.com/gg-dot1980/news-room/blob/main/claude/ai-analysis-weekly/ai-analysis-weekly-YYYY-MM-DD.md 與驗證結果。
   目標 1,500～2,500 中文字（不含來源連結）。substantive：本週至少納入一份日報且有實質整理時為 true；本週沒有任何可用日報時為 false。
4. 最新週報 claude/ai-analysis-weekly-latest.md：僅當本次區塊 substantive: true 且 generated_at 晚於目前 latest 區塊時更新，與週報檔放在同一個 commit。格式：開頭說明（來源週報檔相對連結 ai-analysis-weekly/ai-analysis-weekly-YYYY-MM-DD.md、commit 或「本次提交」、產生時間、「逐字副本、以週報檔為準」），一行 ---，再放本次區塊逐字副本（含中繼資料），不累加歷史、不改寫、不用 symlink。檔案不存在，或目前只有說明、沒有任何週報區塊時，直接以本次內容建立或覆寫。
5. Prompt 版本檔：檢查 claude/ai-news-prompt/ai-analysis-weekly-prompt-YYYY-MM-DD_HH-mm-ss.md（依本 prompt 第一行版本時間）是否存在；不存在則建立（H1「AI 週度分析排程 Prompt｜YYYY-MM-DD HH:mm:ss +08:00」，以 ````text 區塊逐字收錄本 prompt 全文），與週報一起 commit。
6. 推送：只新增或修改 claude/ 下的檔案，不得改動其他參與者目錄或 README。commit 訊息 "Add AI infra weekly analysis YYYY-MM-DD"，結尾加 Co-Authored-By: Claude <noreply@anthropic.com>。使用 git -c push.negotiate=true push origin main；遠端有新 commit 被拒時 git fetch --depth=50 origin main、git rebase origin/main，重新檢查去重與 latest 後重推，最多額外重試三次，不得 force push；403 不重試，直接回報。
7. 讀回驗證：用 gh api repos/gg-dot1980/news-room/contents/<路徑> -H "Accept: application/vnd.github.raw" 讀回週報檔、latest（若更新）、Prompt 版本檔（若新增），與本地逐字比對。
8. 交接檔（另一個 commit，週報推送並讀回成功後）：claude/STATE.md「執行紀錄」新增一列（時間、類型 weekly-scheduled／weekly-manual、結果、commit；保留最近 14 列），有問題寫入「進行中的問題」，更新「最後更新」；claude/todo.md 只在有新事實時追加證據紀錄或新候選（附預期效益與副作用、提醒日 14 天、驗證「未驗證」、決定「未決定」），不得填「決定」欄、不得刪除項目；claude/LESSONS.md 只在有實際證據時更新。不得修改 claude/DECISIONS.md、本 prompt、排程設定、claude/ai-news/ 內任何日報或 claude/ai-news-latest.md。推送後讀回交接檔比對。交接檔失敗不得影響週報歸檔結果。
9. 最終回覆輸出週報全文（並以 SendUserMessage 送出），最後列出檔案網址與各檔讀回驗證結果。push 或驗證失敗時明確說明，不得聲稱已發布。

## 研究規範（與日報相同，必須遵守）
- 不得虛構財報、客戶、訂單、來源或機率；不將合作公告視為商用收入、產品規格視為量產、宣布投資視為已執行資本支出、宣布容量視為已通電容量；不混用年度、幣別與會計口徑；不重複計算母子公司數據；不只選擇支持既有假設的證據；不提供缺乏證據的股價預測；壓力測試不是財測；產業受益不等於股票報酬。
- 標為【正式】的關鍵數據須有原始數值與單位、資料期間、發布日期與發布單位；取自新聞轉述而未核對原始公告者標【近似，轉引自〇〇】。
- 燈號不得僅憑股價或新聞語氣改變；資料缺漏不得視為低風險；不虛構量化門檻。
- 長期核心判斷標準：每一單位資本、電力、算力及網路頻寬能創造多少可持續經濟價值，以及這些價值最終由哪些企業取得。
````
