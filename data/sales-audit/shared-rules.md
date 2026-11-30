# Grok 與 GPT 共同遵守的網站規則

本檔是 Grok 與 GPT 更新保險商品搜尋網站（https://momotowowo.github.io/insurance-search/ ，repo `momotowowo/insurance-search`，分支 `main`）時必須共同遵守的規則。提交前請先讀本檔。

## 一、發布與提交（既有規則，摘要）

- 提交前先讀取最新 `main`（`git pull origin main`）。只修改自己查核的商品，不能用舊檔整份覆蓋。
- 同一筆商品若對方已修改，先核對差異，保留有官方證據的內容。
- 只 stage 本次要改的檔案。不 force push。
- 更新後確認正式網站（GitHub Pages）部署成功，並回報商品、修改筆數及 Commit。
- 查不確定的保留待補充，不猜日期；不處理 preview。
- 只採用官方證據，不得編造資料。備查日、核准日或文號日不是銷售日。新聞僅在有點名該商品並寫出販售日時才可採用。狀態變更通常須保發中心與官網雙方都有明示證據，或經使用者明確核准。不要把原本銷售狀態改成「未標示」。
- 兩個 overlay 檔 `data/riders/product_updates.json` 與 `data/riders/product_updates.js` 都要原地修改，不可用 JSON 重產 JS（JS 另有 00615）。
- 每次改網站都要把 `index.html` 的 `const release = '...'` token 往上加，否則瀏覽器可能仍載入舊資料。

## 二、網站更新時間（右上角）— 必須遵守（完整規則）

- 右上角顯示「網站更新時間：」來自 overlay `meta.site_updated_at`（`data/riders/product_updates.json` 與 `data/riders/product_updates.js` 都要有，值必須一致）。
- 每次推上 `main` 更新網站，都要把 `site_updated_at` 改成該次提交當下的台北時間，格式 `YYYY-MM-DD HH:MM（台北時間）`（用 `date '+%Y-%m-%d %H:%M'`，時區 Asia/Taipei）。
- 包括每日早上查核：即使當天只保存 `data/source-checks/` 查核紀錄、沒有改任何商品，也要一起更新 `site_updated_at` 並提交。
- 兩個 overlay 檔都要原地修改，不可用 JSON 重產 JS（JS 另有 00615）。
- 不要改、不要刪 `meta.fetched_at`（2026-11-08 全量抓取紀錄，已不再顯示在右上角）。
- 同時把 `index.html` 的 `const release = '...'` token 往上加，否則瀏覽器可能還載入舊的 `product_updates.js`，右上角時間不會變。
- 提交前 pull 最新 `main`；若對方剛改過 `site_updated_at`，用自己這次提交的較新時間。只改自己查核的商品。不 force push。更新後確認 Pages 部署成功。
