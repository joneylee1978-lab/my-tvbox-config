# TVBox 片源健康檢測

檢測時間：2026-12-08 11:55 UTC
關鍵字測試：流浪地球

> 僅檢查 CMS API 回應，不會驗證影片能否播放、版權授權或播放器相容性。
> 本工具不會更改、停用或刪除原本 JSON 的任何片源。

| 來源 | 片庫列表 | 關鍵字搜尋 | 說明 |
|---|---|---|---|
| 索尼資源 | 正常 | 異常 | 片庫：回傳 20 筆（total=150734）；搜尋：JSONDecodeError: Expecting value: line 1 column 1 (char 0) |
| 火狐資源 | 正常 | 正常 | 片庫：回傳 20 筆（total=119485）；搜尋：回傳 5 筆（total=5） |
| 百度資源 | 異常 | 異常 | 片庫：TimeoutError: The read operation timed out；搜尋：TimeoutError: The read operation timed out |
| 無盡資源（部分可播放） | 正常 | 正常 | 片庫：回傳 20 筆（total=126875）；搜尋：回傳 5 筆（total=5） |
| 最大資源 | 正常 | 正常 | 片庫：回傳 20 筆（total=126854）；搜尋：回傳 20 筆（total=126859） |
| 魔都資源 | 正常 | 正常 | 片庫：回傳 20 筆（total=93102）；搜尋：回傳 4 筆（total=4） |

注意：短暫失敗可能是連線或網站限制，請結合多天報告與人工播放測試判斷。
