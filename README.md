# Web 漏洞沙盒：XSS 與 SQL Injection 防禦教學

本地教學沙盒：在故意寫壞的玩具登入（字串拼接 SQL）與玩具留言板（innerHTML）上示範 SQL Injection 與 Stored XSS，再切換修補模式（參數化查詢＋輸出編碼）看同一 payload 被擋下。

- 一切皆為瀏覽器內 JavaScript 模擬：無真實伺服器、資料庫或網路請求；alert 為模擬呈現，從不 eval 使用者輸入。
- 預設 payload：`' OR '1'='1`、`admin'--`、UNION SELECT、`<script>alert(...)</script>`、`<img onerror>`。
- 單一 `index.html`、無外部相依、zh-Hant UI。`window.__app` 暴露純函式供測試。

⚠️ 教育用途。絕勿將 payload 用於未經授權的真實系統。
