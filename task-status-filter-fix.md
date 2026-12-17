# 任務狀態篩選修正紀錄

## 問題與成因

`GET /tasks` 有指定 `status=open` 或 `status=done` 時，篩選結果是空清單。[API 路由](app/main.py#L21) 正確地把查詢參數傳給 `list_tasks()`，但[服務層](app/service.py#L9) 把任務狀態和固定字串 `"status"` 比對。資料中的狀態是 `open` 或 `done`，所以每筆任務都被跳過。

## 修改方式

在 `app/service.py` 的 `list_tasks()` 中，將比對對象改成查詢參數 `status`，並移除描述原錯誤的註解。

```diff
-        if status and task["status"] != "status":
+        if status and task["status"] != status:
             continue
```

有指定狀態時，函式會跳過狀態不符的任務。省略狀態時，函式會回傳完整清單。

## 驗證結果

使用 [data/tasks.json](data/tasks.json) 的原有資料，直接呼叫 `list_tasks()` 並比對回傳的任務 ID。

| 呼叫方式 | 修正前 | 修正後（符合預期） |
| --- | --- | --- |
| `list_tasks()` | `[1, 2, 3, 4]` | `[1, 2, 3, 4]` |
| `list_tasks(status="open")` | `[]` | `[1, 3, 4]` |
| `list_tasks(status="done")` | `[]` | `[2]` |

驗證範圍為服務層，未發送 HTTP 請求。
