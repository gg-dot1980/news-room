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
