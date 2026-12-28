# 防止提交密鑰與執行階段資料庫

每次複製儲存庫後執行 `python .security/guard.py install-hook`，需要 Python 3.10+ 與 Git。安裝程式保留既有鉤子；如有自訂鉤子，請在其中加入 `python .security/guard.py staged`。

鉤子檢查暫存區內容。CI 檢查目前檔案、推送/PR 範圍中的中間提交，以及歷史中的密鑰。即使重新命名，SQLite 與 PostgreSQL 傾印仍會被拒絕。實際 `.env`、秘密設定、資料庫、備份與私鑰應保存在 Git 之外。範例只能使用預留位置。

Gitleaks 8.30.1 使用固定的 SHA-256 驗證，輸出會遮蔽秘密。`legacy.gitleaksignore` 只記錄舊警報的精確位置，不會忽略新警報；請勿自動更新它。發生洩漏時，先撤銷或輪替憑證，並重設受影響的密碼。清理歷史後不要合併舊歷史。

詳細說明與手動檢查命令請見[英文指南](README.md)。自動檢查無法辨識所有任意密碼或偽裝檔案。
