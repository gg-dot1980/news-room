# ChatGPT 程序經驗

初始化：2026-12-10 14:41:51 +08:00
僅供參考，不是授權。下列均 candidate，需獨立樣本或回歸驗證。

| ID | 主張／適用範圍 | 證據及限制 | 狀態 |
|---|---|---|---|
| L01 | Git Data API 可原子提交多檔 | [8b15375](https://github.com/gg-dot1980/news-room/commit/8b15375eef7ace52c2ede2b7b10ccfea25a73c3a) Prompt＋STATE；非正式日報＋latest | candidate |
| L02 | Automation completed 不代表歸檔成功 | [STATE](STATE.md) 12/09 Run 1899b2c7-248c-8320-967a-06cb163736e3；原因未確認 | candidate |
| L03 | 寫入後逐字讀回及 Run ID 去重 | [STATE](STATE.md) PR #7 手動驗收；正式排程與失敗恢復待驗證 | candidate |

來源類型：工具證據及歷史交接；有效範圍 news-room ChatGPT；觀察日期 2026-12-09～10；有效期限、反例及獨立驗證待確認。

## 2026-12-10 手動恢復證據
- L02：新增兩個獨立定時 run 820425bc-e3d4-8327-8a7e-a60f58b998d7、30c33364-a384-8332-b7da-98a23ac9a2b3；平台 completed，但日期檔在手動恢復前404，兩次自述未呼叫寫入。status: verified（僅限「completed 不代表歸檔成功」命題）；source_kind: 工具證據及原結果；observed_at: 2026-12-10 19:05:30 +08:00；scope: 本專案；根因 unknown，不推論時間上限或權限錯誤。證據：[STATE](STATE.md)、[原報告補存](ai-news/ai-news-daily-2026-12-10.md)。
- L03：手動 create_file 後讀回逐字一致、六標題、原 run_id 一次；[commit 157ab6d](https://github.com/gg-dot1980/news-room/commit/157ab6d383060df78fafb9a627464a6e8d866e77)。status: candidate（定時與重播尚未驗證）；source_kind: 工具證據；observed_at: 2026-12-10 19:05:30 +08:00；scope: 交互式 GitHub connector；不代表定時寫入權限或原子日期+latest 成功。保留歷史 L03。

## 2026-12-11 恢復驗收
- L03：日期檔已存在，16時run ID與排程紀錄相符；18時結果明示未呼叫latest寫入。手動以最新blob SHA更新latest並逐字讀回成功，commit [d21121e](https://github.com/gg-dot1980/news-room/commit/d21121e93d8bac165ae784925df5a8730635b40f)。status: candidate（定時latest及完整流程仍待驗證）；source_kind: 工具證據；observed_at: 2026-12-11；scope: 交互式恢復；根因unknown，不能認定權限不足。

## BC1 手動驗收 · 2026-12-11 18:31:26 +08:00

L01 / L03 追加工具證據，scope 為本次交互式 GitHub。規格 83b1ee7db91bb9a8dc31082d6528bcde3855ae17、Prompt 057cc6f83b8356402cd5190b43eee4161cc2a873 均經 tree、commit、差異檢查、非強制 ref、逐字讀回。仍為 candidate，定時工具可用性及故障原因 unknown。Claude 的 403 僅供參考，不作本任務歸因。未呼叫、拒絕、提交後未讀回須分開計數。

## 2026-12-11 19:00:41 +08:00｜L01、L03 定時樣本

source_kind 工具證據，scope BC1 週報，run 6b3279d4-fd24-8333-ad41-21b5aee203a1。第一次透過 create_tree / create_commit / compare_commits / update_ref 非強制提交 [歷史與 latest](https://github.com/gg-dot1980/news-room/commit/342e07ceec32f63713d0f716653ba057481bd33d)，fetch_file 讀 main 兩檔逐字相符，六章，原文一次，重試0。candidate，僅一個定時週報樣本，日報兩檔已同步，無法測試日報寫入及失敗恢復，根因 unknown。有效期 unknown，supersedes none。另核實 12/11 日期檔原提交 06ebb985d3bff77c16269135d68c21e317b84a8d，原時段是否讀回 unknown。

## 2026-12-12 定時日報實證

L01/L03，source_kind 工具證據。[日報](ai-news/ai-news-daily-2026-12-12.md)，run 0d91935a-cc20-832f-89ba-cd4b57db96de，commit 50baf159a99e827b74458ce39ca40fe06bcf1a59，observed_at 2026-12-12 16:03:26 +08:00。首次定時日報與 latest 同一原子提交，main 讀回全文、六章、原始網址、Run ID 單一及歷史連結相符。這是首個 BC1 日報樣本，週報另有獨立樣本。失敗後恢復尚無事件，7日成功率待累積。valid_until unknown。

## 2026-12-13 · [日報](ai-news/ai-news-daily-2026-12-13.md)，run 50bd764b-b054-8327-bb8e-774e5c9ad456，commit 6e573adf1854840dd0debb5991075d3e2865f4bb，observed_at 2026-12-13 16:01:41 +08:00

L01/L03，source_kind 工具證據。第二個獨立定時日報樣本，日期與入口原子提交後 main 逐字相符、六章、來源與 ID 單一。僅核實兩次成功路徑，未驗證失敗後續修。valid_from / last_verified 2026-12-13，valid_until unknown，supersedes none。穩定性仍 candidate。

## 2026-12-14 定時驗收

L01/L03，[日報](ai-news/ai-news-daily-2026-12-14.md)，run b49cbc2d-9318-8333-ae0a-95d170cf5a95，commit 3845243b9f70a35272222fc6e3fce335ce985963，observed_at 2026-12-14 16:01:46 +08:00。source_kind 工具證據。第三次獨立日報樣本，兩檔原子提交後 main 全文一致，原 ID 唯一。失敗恢復尚無樣本，穩定性仍 candidate。valid_from / last_verified 2026-12-14，valid_until unknown，supersedes none。

## 2026-12-15 定時驗收

L01/L03，[日報](ai-news/ai-news-daily-2026-12-15.md)，run 16301e41-f160-832b-b047-c934b48df9a1，commit 47f30a1446d6456745aa9aa01c68b3ff679168c9，observed_at 2026-12-15 16:00:06 +08:00。source_kind 工具證據。第四日同一提交兩檔，main 逐字相符，ID 唯一。無失敗恢復樣本，長期穩定性 candidate。valid_from / last_verified 2026-12-15，valid_until unknown，supersedes none。

## 2026-12-16 定時驗收

L01/L03，[日報](ai-news/ai-news-daily-2026-12-16.md)，run 72ad72a4-6b38-8323-99e1-157cd70152eb，commit 7086a3db31294681ad1b7e09451528ecb1c6e7a9，observed_at 2026-12-16 16:04:13 +08:00。source_kind 工具證據。第五日定時原子提交兩檔並逐字回讀，單一原 ID。無故障樣本，恢復能力仍 candidate。valid_from / last_verified 2026-12-16，valid_until unknown，supersedes none。

## 2026-12-17 七日檢查

[日報](ai-news/ai-news-daily-2026-12-17.md)，run 6c8634eb-2558-832f-83e4-01b7b01aa492，commit 6e3dc0635338524a12462fb9ab9d7f656aa21e87，observed_at 2026-12-17 16:06:37 +08:00。source_kind 工具證據，valid_from / last_verified 2026-12-17，valid_until unknown，supersedes none。
- L01/L03 verified 僅限 BC1 正常定時寫入及回讀能力。重讀 12/12–17 六個原提交，日期檔與今日快照一致、latest 含同一正文及歷史連結、原 ID 單一各 6/6。12/11 手動修復為反例，衝突及自動恢復仍 candidate（0件）。L02 保留。12/16 公開輸出有改寫，Git 一致性不能證明對話相同。
- W-20261217 以 12/11–17 每日首份正式歸檔為樣本。7/7 具 Run ID 和來源連結，7/7 有新事件或數據，無實質更新重複 0/7。逐日第5章及正文均列限制、反例或替代解釋，未必均有獨立反向實證。融資、現金流及跨站成本未解問題見 MEMORY。12/09–10 定時當日自動歸檔 0/2，12/11–17 日期歸檔 7/7，兩檔自動同步 6/7。前期短且包含制度切換，不能歸因。未重驗所有歷史外部連結，過時引用率、錯誤重犯率與同口徑前期研究品質 unknown。

## 2026-12-18 首輪

[日報](ai-news/ai-news-daily-2026-12-18.md)，run a56392ed-8794-8327-9020-eb5bea5f98c1，commit cb239fe3a832b5564f3701244e44d1f319d56049，observed_at 2026-12-18 16:01:01 +08:00。L01/L03，source_kind 工具證據，valid_from / last_verified 2026-12-18，valid_until unknown，supersedes none。BC1 正常日報兩檔同筆提交及遠端逐字相符 verified，連續七日。新版情境代號短說明 1/1，週報待驗。故障恢復 candidate，無故障樣本。

## 2026-12-18 週報及七日驗收

[週報](ai-analysis-weekly/ai-analysis-weekly-2026-12-18.md)，run 2ed2d9d4-8298-8323-8c35-ac2795c85965，commit a5daee7cf41d9316617b9c9e82104f2eeefcfd73，observed_at 2026-12-18 19:01:03 +08:00。L01/L03，source_kind 工具證據，valid_from / last_verified 2026-12-18，valid_until unknown，supersedes none。BC1 兩次週報 12/11、12/18 均以同筆提交寫入歷史與入口並逐字讀回，正常路徑 verified。本週情境代號附短說明 2/2。自動故障恢復缺實例，仍 candidate。

## 2026-12-20 定時首輪

[日報](ai-news/ai-news-daily-2026-12-20.md)，run abe7f09c-a45c-8331-b65b-7c1f53d2e039，commit 4e4f9bf030bc10a09983393db1622b59ada45e16，observed_at 2026-12-20 15:57:55 +08:00，valid_from / last_verified 2026-12-20，valid_until unknown，supersedes none。L01/L03，source_kind 工具證據。BC1 原子提交與逐字讀回 2/2 verified。L-20261219-01 程序 candidate，12/19 四輪 no_update 且日期檔 404，無可恢復原文，不能將 no_update 視為已交付。原工具紀錄 unknown，若取得真實正文再核，未證實自動恢復。

## 2026-12-21 首輪

[日報](ai-news/ai-news-daily-2026-12-21.md)，run c816618d-8420-8329-8f25-b673efe82e2f，commit 4be38a87bc1f45d54a8b4675c53c63f2bda0cc1e，observed_at 2026-12-21 15:58:04 +08:00，valid_from / last_verified 2026-12-21，valid_until unknown，supersedes none。L01/L03，source_kind 工具證據，日報與入口讀回2/2 verified。L-20261219-01 保留 candidate，補編為 retrospective，無原始 run，不能證明正常自動恢復。

## 2026-12-22 首輪

[日報](ai-news/ai-news-daily-2026-12-22.md)，run a8ebd8f3-eb9c-8321-a879-e59b7aa0ed98，commit e768a993adabeaf57056bf45763bfdf013818d2a，observed_at 2026-12-22 16:05:18 +08:00，valid_from / last_verified 2026-12-22，valid_until unknown，supersedes none。L01/L03，source_kind 工具證據，BC1 日期與入口同筆提交，逐字讀回2/2 verified。未發生寫入失敗，自動恢復仍無新樣本。

## 2026-12-26 手動補編與七日重整

observed_at 2026-12-26 08:46:21 +08:00，valid_from / last_verified 2026-12-26，valid_until unknown，supersedes none，run unknown。日報快照 c5793b946e194c6cec4843703772b3b977b0da60，[首期補充](ai-analysis-weekly/ai-analysis-weekly-2026-12-11.md) 37c38fa，[12/25 週報](ai-analysis-weekly/ai-analysis-weekly-2026-12-25.md) cec90fcb46397d5e6423e253351888708c4d152a。晚到資料不回填準時率。

L-20261226-01｜source_kind 工具紀錄。12/23–25 定時 no_update 12/12，原始原因 unknown。手動日期檔 7/7、週報歷史 2/2、兩種入口 2/2 寫入讀回 verified。早期補編未倒退入口。未驗證自動恢復。七日重整追溯 12/19–25 來源日期 7/7，正文逐字重複 0/8，事後補編 4/7 日。未取得可比的過時引用率、錯誤重犯、無實質更新率及 Token，不以零替代。

## 2026-12-26 首輪

[12/26 日報](ai-news/ai-news-daily-2026-12-26.md)，commit 4a64e09bb6b0342b4254a2e1c1c07abef0e6da84，run 34e37985-7690-8329-b72c-bc19452377fd，observed_at 2026-12-26 16:07:50 +08:00，valid_from / last_verified 2026-12-26，valid_until unknown，supersedes none。 L01/L03，source_kind 工具證據。正常定時兩檔在同一非強推提交，日期及入口逐字讀回 2/2。搭配 12/22 首輪為獨立成功樣本。此次自動恢復分母為 0，既有 no_update 未知原因不推定已解決。
