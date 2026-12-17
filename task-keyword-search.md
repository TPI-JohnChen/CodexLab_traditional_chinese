# 任務關鍵字搜尋功能紀錄

## 使用方式

在 `GET /tasks` 加上選用參數 `q`，即可搜尋任務的標題或描述。搜尋不分大小寫，支援部分文字匹配。如果同時指定 `status`，任務必須符合狀態和關鍵字兩個條件。省略 `q` 時，仍可單獨使用狀態篩選或取得全部任務。

## 修改方式

- [app/service.py](app/service.py#L9) 的 `list_tasks()` 先依狀態篩選，再用 `casefold()` 統一關鍵字、標題和描述的大小寫。只要標題或描述包含關鍵字，就保留該任務。
- [app/main.py](app/main.py#L21) 更新 `q` 的說明，讓 Swagger UI 顯示可搜尋的欄位。

## 驗證結果

重啟本機伺服器後，使用專案的範例資料發送 HTTP 請求。

| 查詢 | 實際回傳的任務 ID | 驗證內容 |
| --- | --- | --- |
| `GET /tasks?q=WoRkShOp` | `[3]` | 標題匹配，大小寫不同也能找到 |
| `GET /tasks?q=OAUTH` | `[2]` | 描述匹配 |
| `GET /tasks?status=open&q=plan` | `[3]` | 同時符合狀態和關鍵字 |
| `GET /tasks?status=open&q=OAuth` | `[]` | 關鍵字符合的任務已完成，因此被狀態篩選排除 |
| `GET /tasks?q=no-such-keyword` | `[]` | 沒有符合關鍵字的任務 |
| `GET /tasks?status=done` | `[2]` | 省略 `q` 時仍可依狀態篩選 |
| `GET /tasks` | `[1, 2, 3, 4]` | 省略兩個條件時回傳全部任務 |
