# Grok 與 GPT 共同遵守的網站規則

本檔是 Grok 與 GPT 更新保險商品搜尋網站（https://momotowowo.github.io/insurance-search/ ，repo `momotowowo/insurance-search`，分支 `main`）時必須共同遵守的規則。提交前請先讀本檔。

## 〇、GPT 接手入口（若 Grok 停下，從這裡續做主約條款）

**不要等使用者轉貼指令。** 請直接讀 repo 裡這份續做交接（本檔只做入口，完整剩餘清單、已試來源、比對規則與提交步驟都在該 JSON，開頭有白話 `summary` 與 `next_steps`）：

`data/sales-audit/handoffs/grok-to-gpt/grok-to-gpt-2026-12-03-main-terms-continue.json`

### 若 Grok 停下，請依序做

1. 讀上面那份 JSON 的 `summary`、`next_steps`、`matching_rules`、`commit_procedure`，以及各公司 `tried_per_company` 與 `remaining_mains_by_company`。
2. `git pull --rebase`（或讀取最新 `origin/main`），不可用舊檔整份覆蓋。
3. 只補現售**主約**條款四欄（`terms_url`、`terms_status`、`terms_source`、`terms_checked_at`）。不要改附約商品或附約連結，除非另依附約分工處理且不與主約同一組衝突欄位。
4. 建議順序：安聯（必須拿到單一商品 PDF，不可把 `open-0414.aspx` 當 `terms_url`）→ 元大剩餘 → 友邦剩餘 → 南山／國泰／台灣／凱基／保誠／遠雄／三商美邦／合庫／巴黎／全球／富邦／其他剩餘。**跳過新光、宏泰**（也不要碰 `/workspace/terms_probe/`）。中國人壽在 TLS 恢復前不要強行補。
5. 較舊「第 N 次」只有在官方明文點名該版本時才可掛檔。
6. 每家單獨提交；兩個 overlay 的 `meta.site_updated_at` 改為當下台北時間，不要改 `fetched_at`，`index.html` release token 往上加；測試後 push，確認 Pages。
7. **每一批之後更新上述續做 JSON**（同一路徑，更新 `summary`／`next_steps`／`progress`／剩餘清單／`last_updated`）以及本節的時間與進度，再提交。

### 目前進度（請每批改這一段）

- 更新時間：2026-12-03 22:02（台北時間）
- 續做檔最後狀態：Grok 已完成 grok54 第一金 76、grok55 安達 93、grok57 安聯 86、grok58 元大剩餘 12（條款為 yuantalife resource/pdf，文號日等於銷售日）。現售缺條款 982（主約 768、附約 214）。元大主約仍缺 26（22 較舊版本、3 官方未列、1 文號日不符）。下一優先：友邦剩餘主約。新光／宏泰跳過。
- 本交接提交 token：`sales-20261203-grok58-yuanta-leftover-terms`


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

## 三、主約／附約分工（2026-12-03，使用者 t293u）

自本次起 Grok 與 GPT 拆開範圍，避免同時改同一筆商品或同一組欄位。完整交接見 `data/sales-audit/handoffs/grok-to-gpt/grok-to-gpt-2026-12-03-rider-split.json`。現售附約筆數、缺條款附約 id、以及「無附約資料」的現售主約 id，以 `data/sales-audit/terms-rider-audit-2026-12-03.json` 為基準（審計時現售附約 818 筆、無官方附約清單的現售主約 2159 筆）；handoff 另標出分工當下仍缺條款的附約。

### 範圍

- **GPT**：（a）現售附約的官方契約條款；（b）現售主約的官方附約連結（只在官網明示該主約可附加該附約、且該附約在站內為現售時才可填，不得猜測配對）。附約連結使用既有 `data/riders/{slug}.js`／`.json` 與 `manifest.js`／`json`（mt／mk／mp／rt／rk／rb）。
- **Grok**：只補現售主約的官方契約條款（`terms_url`、`terms_status`、`terms_source`、`terms_checked_at`）。含「第 N 次部分變更」先找出同底名最新現售版本。不再改附約商品紀錄，也不再改附約連結。

### 撞車規則

- 每次提交前先 `git pull --rebase`（或讀取最新 `origin/main`）。不可用舊檔整份覆蓋 overlay 或其他共用檔。
- GPT 只改附約商品紀錄的條款欄位，以及附約連結相關檔與欄位；不要改主約的條款欄位。
- Grok 只改主約的條款欄位；不要改附約商品紀錄，也不要改附約連結檔。
- 同一筆商品若對方已修改，先核對差異，保留有官方證據的內容。
- 每次推上 `main`（即使只提交 handoff 或本規則檔、沒有改商品）都要把兩個 overlay 的 `meta.site_updated_at` 改成該次提交當下的台北時間 `YYYY-MM-DD HH:MM（台北時間）`，並把 `index.html` 的 `const release = '...'` token 往上加。不要改 `meta.fetched_at`。
- 每批變更後寫交接 JSON（公司、商品 id、欄位、來源、commit hash、剩餘待辦）。商品變更與 hash 分兩次提交。回報商品、修改筆數及 Commit，並確認 GitHub Pages 部署。

### 第 N 次部分變更（使用者 t292u）

同底名若有多筆現售「第 N 次部分變更」，先找出最新一次（最高 N；無後綴視為 N=0；若無後綴的銷售日比最高 N 更晚，無後綴可能是新發行）。為最新一次找官方條款。當商品名相符、文號或銷售日一致、且站內沒有更新的現售版本時，可把官方現行 PDF 掛到該最新版。較舊的第 N 次即使仍標現售，除非官方明文對應該版，否則不要把現行 PDF 掛上去；審計註記 `older version, latest = X`。不要把「新 X」配成「X」。

### 證據（摘要，與第一節一致）

只採用官方證據，不得編造。備查日、核准日、文號日、公告日不是銷售日。條款批次只改條款四欄，不改 status 或銷售日。名稱／代碼／版本必須唯一對上，官方網域，核對 HTTP 200 且檔案為 PDF。不要把無關或共用總覽頁（例如合庫 `JV_Info_1_20260427.pdf`、安聯共用 `open-0414.aspx`）當作單一商品條款。不要把任何商品的 status 改成「未標示」。保發中心與官網不一致時不要覆寫，只紀錄衝突。

### 目前連不到或不要強行補的官網

- **新光人壽**、**宏泰人壽**：官網 TLS 無法在本環境穩定連線；跳過。
- **安聯人壽**：不要把共用公開資訊頁 `open-0414.aspx` 填成個別商品條款。
- **中國人壽**：官網 TLS 曾出現 unexpected eof，連線恢復前不要強行補。

