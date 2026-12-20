# calfix1｜楊梅四維親子館活動行事曆

管理平台的圖片網址會導向二階段驗證頁。課表圖片與原圖連結改用桃園育兒資源網的公開網域 `babycare.tycg.gov.tw`。

## 修改檔案

- `scripts/update_announcements.py` 接受公告內容中的公開及管理網域，支援 HTTP、HTTPS 與網域大小寫。保留圖片路徑，統一輸出公開 HTTPS 網址，再依原順序去重。公告內容無圖時，去除 `pic_loc` 前後空白後以公開網址回退。沿用當月選取與同步失敗時的月份判斷。
- `data/announcements.json` 恢復 115 年 12 月的兩張課表 `4fe9afa0.jpg` 和 `e0d6fef4.jpg`，依序標為課表 1 與課表 2。
- `index.html` 將兩張內建 10 月課表的預覽與原圖連結改用公開網域。
- `app.js` 渲染行事曆時，把舊快取的管理網域網址轉成公開 HTTPS，並將同一網址用於圖片和原圖連結。
- `sw.js` 的快取版本升為 `parenting-prefiller-v22`。`index.html` 和 `app.js` 沒有對應的版本字串需要調整。
- `scripts/test_update_announcements.py` 新增公開網域抽圖、管理網域正規化與依序去重，以及 `pic_loc` 回退測試。

## 驗證結果

- `python3 -m unittest discover -s scripts -p 'test_*.py'` 通過全部 10 項測試。
- `node --check app.js` 和 `node --check sw.js` 均通過。
- 以 Node.js 模擬舊 `localStorage` 和公告更新回應，確認兩個階段渲染的 `src` 與 `href` 都指向公開圖片，更新後顯示兩張 12 月課表。
- 比對 JSON 確認變更僅在 `calendar.images`，並確認兩張 10 月預設圖的 `src` 與 `href` 各自一致。檢查差異後確認沒有多餘的變更、死碼或新增除錯輸出，`git diff --check` 通過。

## 剩餘疑慮

- 圖片站的 HTTP 回應依據派工提供的實測。本次為離線驗證，未重測外站或實機 PWA 的快取接管。
- 手機若只載入舊的一張圖快取，該圖會使用公開網址，第二張會在載入新版公告資料後顯示。
