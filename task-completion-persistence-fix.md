# 任務完成狀態儲存修正紀錄

## 問題與成因

呼叫 `POST /tasks/1/complete` 標記任務完成時，程式回傳 `done` 和完成時間，但接著透過 `GET /tasks/1` 擷取同一筆任務，會讀到原先的 `open`，完成時間也是空值。

原本的 `complete_task()` 只更新並回傳任務的副本。它沒有更新原任務清單，也沒有將清單寫回 JSON。再次擷取時，`get_task()` 會從磁碟重新讀取，所以得到舊狀態。

## 修改方式

在 `app/service.py` 的 `complete_task()` 中，直接更新清單裡找到的任務，再呼叫既有的 `save_tasks(tasks)` 將清單寫回 JSON，最後回傳更新後的任務。

```python
task["status"] = "done"
task["completed_at"] = datetime.now(timezone.utc).isoformat()
save_tasks(tasks)
return task
```

## 驗證結果

使用範例資料的暫存副本，直接呼叫 API 使用的服務函式。原始 `data/tasks.json` 未被改動。這次驗證未發送 HTTP 請求。

| 檢查項目 | 結果 |
| --- | --- |
| 標記任務 `1` 完成前 | 狀態是 `open` |
| 標記完成後重新讀取 JSON | 狀態是 `done`，完成時間與標記完成時的回傳值相同 |
| 依狀態篩選 | 未完成任務為 `3、4`，已完成任務為 `1、2` |
| 查詢其他任務 | 任務 `2、3、4` 的內容與操作前一致 |
| 標記不存在的任務 `999` | 函式回傳 `None`，JSON 內容維持原樣 |
