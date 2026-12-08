# Grok 與 GPT 共同遵守的網站規則

本檔是 Grok 與 GPT 更新保險商品搜尋網站（https://momotowowo.github.io/insurance-search/ ，repo `momotowowo/insurance-search`，分支 `main`）時必須共同遵守的規則。提交前請先讀本檔。

## 〇、GPT 接手入口（若 Grok 停下，從這裡續做主約條款）

**不要等使用者轉貼指令。** 請直接讀 repo 裡這份續做交接（本檔只做入口，完整剩餘清單、已試來源、比對規則與提交步驟都在該 JSON，開頭有白話 `summary` 與 `next_steps`）：

`data/sales-audit/handoffs/grok-to-gpt/grok-to-gpt-2026-12-03-main-terms-continue.json`

### 主約可附加附約接手入口（與主約條款分開）

- 本項以保發中心商品明細的「附加保險」清單為準，不用官網推測。驗證由使用者親自輸入及送出。
- 從 2026-12-03 審計的「無附約資料」出發，先對最新 main 的 shard 和現售狀態；主約只核對同底名最新現售版，附約以頁面上的精確代號為準，兩端須現售；不以近似名稱、版本或附約反推。
- 本批查合庫 56 個主約版本，新增 0 筆；3 個主約鏈到已停售版本，不替換為現售版。交接：`data/sales-audit/handoffs/gpt-to-grok/gpt-to-grok-2026-12-04-tii-main-rider-links-batch01.json`。
- 元大批次：查核 59 個主約版本，22 個「無」、37 個僅列批註條款，新增 0 筆配對；既有 e 小額終老配對保留。交接：`data/sales-audit/handoffs/gpt-to-grok/gpt-to-grok-2026-12-04-tii-main-rider-links-batch02-yuanta.json`。
- 使用 `scripts/build_rider_shard.py` 時先隔離執行，僅合併核准的附約索引差異，不以局部證據覆蓋公司完整索引，也不接受腳本的商品新增或狀態變更。更新戳與 release token 仍依共同規則。

- GB-11 交叉查核：安聯 1 個主約補 20 筆、保誠 2 個主約各補 1 筆，僅依相同保發中心代號。交接：`data/sales-audit/handoffs/gpt-to-grok/gpt-to-grok-2026-12-04-tii-main-rider-links-batch03.json`。

- 國泰優先：國泰官網交叉驗證產品，保發中心主約明細確認精確搭配。補安護／自由配意外住院日額兩個現售附約版本，以及 37 筆主附約配對；其餘未確定者留待補。交接：`data/sales-audit/handoffs/gpt-to-grok/gpt-to-grok-2026-12-04-tii-main-rider-links-batch04-cathay.json`。

- 逐家全量首輪（含已有附約清單的現售主約）：中華郵政站內 12 個現售主約已逐筆比對，25 筆既有配對一致，3 個主約保發明列無；新增 0 筆，金采人生 1 筆待查。交接：`data/sales-audit/handoffs/gpt-to-grok/gpt-to-grok-2026-12-04-tii-main-rider-links-batch05-post.json`。

- 富邦全量首輪：242 個現售主約最新版；新增 0 筆，15 個主約待核對。交接：`data/sales-audit/handoffs/gpt-to-grok/gpt-to-grok-2026-12-04-tii-main-rider-links-batch06-fubon.json`。
- 台灣人壽全量首輪：178 個現售主約最新版；新增 0 筆，12 個主約待核對。交接：`data/sales-audit/handoffs/gpt-to-grok/gpt-to-grok-2026-12-04-tii-main-rider-links-batch07-taiwanlife.json`。
- 回報口徑：含已有附約清單的現售主約；每家查完一輪即計完成，另列未解筆數。累計首輪 3 家（中華郵政、富邦、台灣人壽），其餘 18 家。未以本批修改主約條款、附約商品或連結。

- 21 組現售主約首輪完成：2,421 個，1,881 個已核對，540 個待核對，新增 0 筆。各公司總數、待核對商品 ID 及證據在 `data/sales-audit/handoffs/gpt-to-grok/gpt-to-grok-2026-12-04-tii-main-rider-first-pass-21-companies.json`。不修改商品欄位或配對。舊批次數字以此一致口徑總表為準。

- 安達第二輪：經使用者確認，新增現售「重大燒燙傷附加條款」第 70 次部分變更，補 15 個現售主約各 1 筆官方配對。交接：`data/sales-audit/handoffs/gpt-to-grok/gpt-to-grok-2026-12-04-tii-main-rider-chubb-burns-v70.json`。

- GB-12 雙向查核（Grok，使用者 t328u／t329u「少了就直接補上」，2026-12-08）：20 家主約→附約、附約→主約雙向查核。**Grok 已補：合作金庫人壽 1 筆**（主約 44193 合作金庫人壽旅行平安保險(第10次部分變更) → 附約 00956 `222221AZ1A00121A11Z10000004` 傷害醫療保險給付附加條款第4次部分變更，保發主約明細有列、兩端現售），GPT 請勿重複補。其他 19 家 Grok 未新增配對。安聯 01319 的 15 筆因主約端有停售重複紀錄（保發停售日 113/12/31）列疑問不補。審計：`data/sales-audit/main-rider-bidirectional-audit-2026-12-08.json`；交接：`data/sales-audit/handoffs/grok-to-gpt/grok-to-gpt-2026-12-08-gb12-main-rider-bidirectional.json`。

<!-- GB25 START -->
- GB-25（Grok，2026-12-08 19:07（台北時間），使用者 12/08 18:54 兩項例外）：(1) 安聯 01319 豐收人生變額年金保險**補 15 筆**保發有據主約→附約連結（GB-12 暫緩者；使用者維持 01319 現售，30214 與所有狀態未動），反向 rt 同步，manifest mains_with_riders 46→47；(2) 合庫 33186 美利安心美元養老保險-定期給付型(第1次部分變更)**掛官方 UEI1 條款**（最後備查 2026-10-01 晚於銷售 2025-10-01，使用者例外；官方網域、%PDF、名稱唯一）。主約條款剩 215。交接：`data/sales-audit/handoffs/grok-to-gpt/grok-to-gpt-2026-12-08-gb25-allianz01319-tcb33186.json`
<!-- GB25 END -->

<!-- GB24 START -->
- GB-24（Grok，2026-12-08 18:57（台北時間））：以宏泰官網「5-2 契約條款」總表（2026.11.30）重查宏泰缺條款。**補 12 筆主約**：27784、27752、27798、27776、27539、27874、27876、27877、27878、27872、27618、27794（%PDF、名稱唯一、檔頭最末公司備查／修正日＝銷售日、保發公司文號在檔頭）。仍待補：宏泰主約 17（群鑫報囍 2 未列、15 日期／文號不符）；附約 44314 備查 107.1.29 ≠ 銷售 107.1.10；GB-14 組宏泰附約 16 不變。主約條款剩 216。狀態註記（未改）：5-2 標「暫停銷售」的有骨氣傷害保險、一年定期壽險(不分紅保單) 等，站內較舊版本仍現售。交接：`data/sales-audit/handoffs/grok-to-gpt/grok-to-gpt-2026-12-08-gb24-hontai-52-terms.json`
<!-- GB24 END -->

<!-- GB23 START -->
- GB-23（Grok，2026-12-08 18:49（台北時間），使用者 pt347u「1.2.4.5.7」）：新光、宏泰、中國人壽以外的 145 筆主約缺條款再查一輪，**補 0 筆**。重抓富邦公開揭露頁（482 檔）、保誠條款總表（雜湊未變）、玉山 178 個商品頁、安達 414 個商品頁＋4 個停售頁、第一金 4 個清單頁、安聯 9 個 GUID、全球審閱期 API、凱基條款頁、元大條款清單、國泰 DX4、法巴 a321、遠雄 NJD：沒有新出現的同名同版條款；安聯／第一金／國泰／遠雄／元大／法巴的官方檔仍是較新或較舊版本。主約條款剩 228（其他公司 145、新光 49、宏泰 29、中國人壽 5），附約條款剩 51。交接：`data/sales-audit/handoffs/grok-to-gpt/grok-to-gpt-2026-12-08-gb23-main-terms-pass.json`
<!-- GB23 END -->

<!-- GB22 START -->
- GB-22（Grok，2026-12-08 18:37（台北時間），使用者 pt347u「1.2.4.5.7」）：GB-14 留下的 49 筆較舊現售附約缺條款重查。新光、宏泰本輪可連線（宏泰需重試），**補 0 筆**：宏泰 10 筆在官網「5-2 契約條款」總表對得上名稱，但檔案是之後的修正版（最末日晚於站內銷售日）；宏泰 6 筆、新光 3 筆官網沒有同名條款；新光 3 筆官網條款樣張仍是舊版、缺最新文號。其他公司重查國泰 X93、第一金 1689、玉山 4 檔、南山 SDLR，結論不變。附約條款剩 51 筆（GB-14 組 49＋GB-15 組 2）。新來源：宏泰 `5-2_契約條款.pdf` 總表有 157 個條款連結，可供之後重查宏泰主約。交接：`data/sales-audit/handoffs/grok-to-gpt/grok-to-gpt-2026-12-08-gb22-old-rider-terms.json`
<!-- GB22 END -->

<!-- GB21B START -->
- GB-21 追加（Grok，2026-12-08 18:28（台北時間））：使用者 12/08 18:26 例外決定（比照臺銀 JF）以官網為主，**宏泰 shard 已移除 262 筆**指向 10 個官網「暫停銷售」附約的主約→附約連結（GB-12 的 146 筆＋停售主約上的 116 筆）；保發中心仍為未停售，已註記。反向索引 rt／rk／rb 同步清理；manifest 宏泰 mains_with_riders 88→87、riders_with_mains 74→64。27784 一年定期壽險(第8次) 變為 0 筆附約。商品狀態未改。commit d975a5b，token `sales-20261208-grok-gb21-hontai-clean`。
<!-- GB21B END -->

<!-- GB21 START -->
- GB-21（Grok，2026-12-08 18:24（台北時間），使用者 pt345u「宏泰先處理」）：宏泰 rider shard 站內停售附約的主約→附約連結：**移除 0 筆**。GB-12 所列 146 筆（另有 116 筆掛在停售主約上）指向的 10 個附約，站內因官網「5-2 契約條款」標暫停銷售而標停售，但已存保發中心明細／清單皆為「停售日：未停售」，且不在 GB-15 riders-missing-or-stopped 的宏泰 b 清單內 → 無保發中心停售確認，全部保留，待使用者決定。shard、商品狀態、token 未改。清單：`data/sales-audit/hontai-stopped-rider-links-removed-2026-12-08.json`；交接：`data/sales-audit/handoffs/grok-to-gpt/grok-to-gpt-2026-12-08-gb21-hontai-stopped-links.json`。
<!-- GB21 END -->

<!-- GB20 START -->
- GB-20（Grok，2026-12-08 17:54（台北時間），GB-10 銷售日）：安達 01536／01333／01334／01335、國泰 44282、富邦 44141 **0 筆填寫，6 筆仍待補**。已存保發中心清單（11/26 life_rows、t321u 1845 區段）與所有已存明細／附加保險清單皆無對應 productId；相近名（台灣／全球美樂利、友邦創富人生、安達永富傳承、安達悠活人生變額萬能、元大鑫安久久意外還本）皆為不同商品，不可配。未執行 tii_session.py，未碰 tii/details；商品資料、site_updated_at、token 未改。交接：`data/sales-audit/handoffs/grok-to-gpt/grok-to-gpt-2026-12-08-gb20-sale-dates.json`。
<!-- GB20 END -->

<!-- GB19 START -->
- GB-19（Grok，2026-12-08 17:46（台北時間））：使用者 12/08 17:45 例外決定，第一金 **32241** 掛與 **01802** 相同的官網條款 `https://www.firstlife.com.tw/FirstWeb/file/DOCUMENT/1698`（同保發中心 productId 221211RZ1AAMI21A11Z10000014）。32241 以 data/products.js 完整紀錄加入 overlay，只設條款四欄；未合併、未刪除。此例外僅限這兩筆。友邦 4 筆死連結仍未替換。交接：`data/sales-audit/handoffs/grok-to-gpt/grok-to-gpt-2026-12-08-gb19-firstbank-32241.json`。
<!-- GB19 END -->

<!-- GB18 START -->
- GB-18（Grok，2026-12-08 17:42（台北時間），使用者 pt342u「開始」）：新光、宏泰官網恢復可連線後，補現售最新版**主約**官網條款：**Grok 已補 214 筆**（新光 167、宏泰 47）。待補 78 筆：新光 41 官網商品清單未列、8 官網檔版本／日期不符；宏泰 14 官網專區未列、15 官網檔版本／日期不符（明細見交接檔 pending）。現售最新版主約缺條款 442→228。中國人壽仍 TLS 連不上，未處理。死連結重找：第一金 32241、友邦 37597／37622／37611／37576 皆無可唯一對應的官方 PDF，未替換（32241 與 01802 同一保發 productId，疑站內重複，待使用者決定）。GPT 勿重複已補者。交接：`data/sales-audit/handoffs/grok-to-gpt/grok-to-gpt-2026-12-08-gb18-skl-hontai-main-terms.json`。
<!-- GB18 END -->

<!-- GB17 START -->
- GB-17（Grok，2026-12-08 17:10（台北時間），使用者 pt341u「先試試看」）：解除略過後，GB-15 新增附約中新光、宏泰的官網條款：**Grok 已補 17 筆**（新光 16：44364–44380 除 44374；宏泰 1：44315），待補 2 筆（新光 44374、宏泰 44314 官網查無對應商品，不猜）。44364 的 PDF 文字層為亂碼，以 OCR 核對標題與備查文號 1100000023。可連線現況：新光、宏泰官網已可下載 PDF；中國人壽仍 TLS 連不上。主約條款尚未動。GPT 勿重複已補者。交接：`data/sales-audit/handoffs/grok-to-gpt/grok-to-gpt-2026-12-08-gb17-skl-hontai-rider-terms.json`。
<!-- GB17 END -->

<!-- GB16 START -->
- GB-16（Grok，2026-12-08 13:25（台北時間））：GB-15 新增附約 44288–44391（104 筆）找官方條款：**Grok 已補 69 筆**（國泰 4、第一金 1、富邦 1、保誠 7、南山 8、遠雄 15、凱基 30、安達 3），待補 35 筆（台灣 11 官網清單取不到、新光 17／宏泰 2 依指示略過、保誠 44359、南山 44349、遠雄 44306／44311、凱基 44317 各有原因）。GPT 勿重複已補者。交接：`data/sales-audit/handoffs/grok-to-gpt/grok-to-gpt-2026-12-08-gb16-new-rider-terms.json`。
<!-- GB16 END -->
<!-- GB15 START -->
- GB-15（Grok，2026-12-08 11:55（台北時間））：保發主約列了但站內附約未收錄／停售清單 `data/sales-audit/riders-missing-or-stopped-2026-12-08.json`（a 200、b 299）。353 筆已於 11:43–11:48 查保發中心明細。**Grok 已新增附約商品 104 筆、補連結 1125 筆**（已完成：fubon 商品1/連結2、firstlife 商品1/連結4、hontai 商品2/連結35、chubb 商品3/連結6、cathay 商品4/連結4、pca 商品8/連結82、nanshan 商品9/連結46、taiwanlife 商品11/連結301、skl 商品17/連結58、farglory 商品17/連結386、kgi 商品31/連結201；明細見交接 companies_done，GPT 勿重複）。(b) 299 筆保發中心皆明載停售，未改狀態。新增附約條款未填。交接：`data/sales-audit/handoffs/grok-to-gpt/grok-to-gpt-2026-12-08-gb15-riders-fill.json`。
<!-- GB15 END -->
<!-- GB13 START -->
- GB-13（Grok，2026-12-08 11:06（台北時間））：GB-12 待查主約以保發中心明細補抓「附加保險」，已查 13 家；**Grok 已補配對 13 筆**：國泰人壽 1、富邦人壽 1、安達國際人壽 9、保誠人壽 2（明細見交接 grok_filled_companies，GPT 勿重複）。566 個全部查完。交接：`data/sales-audit/handoffs/grok-to-gpt/grok-to-gpt-2026-12-08-gb13-tii-main-riders-fill.json`。
<!-- GB13 END -->

- **附約條款（現售附約最新版缺條款）已由 Grok 接手（使用者 t333u，2026-12-08 11:09 台北時間）**：Grok 已重新逐筆對官方網域，補 3 筆（國泰 44285、第一金 32017、32060，見 `data/sales-audit/handoffs/grok-to-gpt/grok-to-gpt-2026-12-08-gb14-rider-terms.json`）。其餘仍缺者與原因都在該檔 `still_pending`：三商美邦 9、安達 5、富邦 5 等官網找不到唯一對上的檔，新光／宏泰待流量設定。GPT 請勿重複嘗試已列的來源。

- **GB-26 現售查核（Grok，使用者 pt348u，2026-12-08 19:43（台北時間））**：只查核，未改任何商品。全站現售 4091 筆（主約 3176、附約 915）：A 0、B 16（只有保發中心顯示停售或未銷售）、C 15（宏泰 5-2 暫停銷售）、D 276（有較新版本）、E 56（沒有保發中心代號）、F 735（兩邊確認）、F-TII 2992（只有保發中心 12/04 後確認）、G 1（待即時查）。報告 `data/sales-audit/onsale-verification-2026-12-08.json`，交接 `data/sales-audit/handoffs/grok-to-gpt/grok-to-gpt-2026-12-08-gb26-onsale-verification.json`。**未完成**：B／C／D 是否改停售要等使用者決定；G 的 1 筆（友邦 37500）待即時查；E 的 56 筆無法用保發中心查；多數公司官網未比對。
- **常設規則（使用者要求）**：Grok 每週用量達 90% 時立即停下所有工作（含背景工作），並把停下時的進度、未完成項目與下一步寫進 `data/sales-audit/handoffs/grok-to-gpt/` 交接檔與本入口，讓 GPT 直接接手。每份交接都要明列 `unfinished`。

- **GB-27 現售清理（Grok，使用者決定 2026-12-08 19:52，2026-12-08 19:55（台北時間））**：依使用者明確例外（不受「兩邊都確認」限制），C 宏泰暫停銷售 15 筆、D 舊版已被取代 276 筆改為停售（主約 205、附約 86，共 291）；只改 status 並移除 stop_date「未停售」，不設停售日。B 16 筆使用者略過，未改。未刪任何連結：134 筆「附約已停售、主約仍現售」的連結（新光 75、保誠 26、宏泰 19、台灣 10、友邦 2、法巴 1、富邦 1）待使用者決定。變更清單 `data/sales-audit/onsale-status-changes-2026-12-08.json`，交接 `data/sales-audit/handoffs/grok-to-gpt/grok-to-gpt-2026-12-08-gb27-status-cleanup.json`，token `sales-20261208-grok-gb27-status-cleanup`。**未完成**：連結清理待決定；B 16 筆；友邦 37500 待即時查；條款缺口清單需排除這 291 筆後重算。常設規則：Grok 週用量達 90% 即停並寫交接。

- **GB-29 連結清理（Grok，使用者決定 2026-12-08 20:10，pt353u，2026-12-08 20:13（台北時間））**：移除 GB27 計數的 134 筆「現售主約 → 已停售附約」連結（新光 75、保誠 26、宏泰 19、台灣 10、友邦 2、法國巴黎 1、富邦 1）。比照 GB21 原地修改各公司 shard 的 .json／.js，反向索引只在附約沒有任何主約引用時清除，manifest stats 已更新；未改任何商品狀態。移除清單 `data/sales-audit/onsale-stopped-rider-links-removed-2026-12-08.json`，交接 `data/sales-audit/handoffs/grok-to-gpt/grok-to-gpt-2026-12-08-gb29-link-cleanup.json`，token `sales-20261208-grok-gb29-link-cleanup`。**未完成**：GB27 B 16 筆；友邦 37500 待即時查；56 筆 E；條款缺口需排除 291 筆後重算。

- **GB-28 B 類 16 筆官網交叉比對（Grok，使用者 pt352u「第一個交叉比對」，2026-12-08 20:24（台北時間））**：只查核，未改商品資料。官網顯示停售 6（遠雄 26623、26633、26635、26640、26648 列於「保單條款專區_停售」；友邦 37597 資訊公開檔名含「NISL停售」）；官網顯示仍販售 2（安聯 01317、01319，4-14 契約條款頁首「公司現行銷售商品」）；官網有列但未標示銷售狀態 8（遠雄 02701、富邦 21812、三商美邦／玉山 24294、24295、第一金 32307、32347、全球 44154、44171）；官網未列 0。報告 `data/sales-audit/onsale-b16-official-crosscheck-2026-12-08.json`，交接 `data/sales-audit/handoffs/grok-to-gpt/grok-to-gpt-2026-12-08-gb28-b16-crosscheck.json`。**未完成**：B 16 筆是否改停售待使用者決定。

- **GB-30 B 類 6 筆改停售（Grok，使用者核准 2026-12-08 21:07，2026-12-08 21:09（台北時間））**：遠雄 26623、26633、26635、26640、26648 與友邦 37597 改為停售（依 GB28 官網交叉比對，官網顯示停售）。只改 status，移除 stop_date「未停售」，不設停售日（友邦檔名 2026.12.01 是公開檔版本日期，不採用）。6 筆都是主約；遠雄 26648 帶 1 筆、友邦 37597 帶 4 筆現售附約連結，屬「已停售主約 → 現售附約」，不在 GB29 規則內，保留未刪。Commit `dae6dc8`，token `sales-20261208-grok-gb30-b16-stopped`，交接 `data/sales-audit/handoffs/grok-to-gpt/grok-to-gpt-2026-12-08-gb30-b16-stopped.json`。**未完成**：B 類剩 10 筆（安聯 01317／01319 官網現售 vs 保發停售；8 筆官網未標示狀態）；已停售主約底下現售附約連結待使用者決定；條款缺口需重算。

<!-- GB11 START -->
### GB-11 主約→附約 TII 證據（Grok 只產證據；GPT 下一步轉連結）

- 更新時間：2026-12-04 09:57（台北時間）。交接：`data/sales-audit/handoffs/grok-to-gpt/grok-to-gpt-2026-12-04-gb11-tii-main-riders.json`。
- 三商美邦人壽（mercuries）：主約 138/138 筆 TII 版本已查，有附加保險清單 0、空清單（TII 載「無」）138；證據 `data/riders/evidence/mercuries-tii-main-riders-2026-12-04-grok-0933.json`
- 合作金庫人壽（tcb）：主約 14/14 筆 TII 版本已查，有附加保險清單 10、空清單（TII 載「無」）4；證據 `data/riders/evidence/tcb-tii-main-riders-2026-12-04-grok-0933.json`
- 中華郵政簡易壽險（post）：主約 3/3 筆 TII 版本已查，有附加保險清單 0、空清單（TII 載「無」）3；證據 `data/riders/evidence/post-tii-main-riders-2026-12-04-grok-0933.json`
- 富邦人壽（fubon）：主約 254/254 筆 TII 版本已查，有附加保險清單 21、空清單（TII 載「無」）233；證據 `data/riders/evidence/fubon-tii-main-riders-2026-12-04-grok-0937.json`
- 第一金人壽（firstlife）：主約 105/105 筆 TII 版本已查，有附加保險清單 65、空清單（TII 載「無」）40；證據 `data/riders/evidence/firstlife-tii-main-riders-2026-12-04-grok-0940.json`
- 安達國際人壽（chubb）：主約 152/152 筆 TII 版本已查，有附加保險清單 80、空清單（TII 載「無」）72；證據 `data/riders/evidence/chubb-tii-main-riders-2026-12-04-grok-0940.json`
- 元大人壽（yuanta）：主約 80/80 筆 TII 版本已查，有附加保險清單 56、空清單（TII 載「無」）24；證據 `data/riders/evidence/yuanta-tii-main-riders-2026-12-04-grok-0942.json`
- 友邦人壽（aia）：主約 44/44 筆 TII 版本已查，有附加保險清單 0、空清單（TII 載「無」）44；證據 `data/riders/evidence/aia-tii-main-riders-2026-12-04-grok-0942.json`
- 臺銀人壽（bot）：主約 10/10 筆 TII 版本已查，有附加保險清單 4、空清單（TII 載「無」）6；證據 `data/riders/evidence/bot-tii-main-riders-2026-12-04-grok-0942.json`
- 國泰人壽（cathay）：主約 101/101 筆 TII 版本已查，有附加保險清單 3、空清單（TII 載「無」）98；證據 `data/riders/evidence/cathay-tii-main-riders-2026-12-04-grok-0945.json`
- 南山人壽（nanshan）：主約 79/79 筆 TII 版本已查，有附加保險清單 36、空清單（TII 載「無」）43；證據 `data/riders/evidence/nanshan-tii-main-riders-2026-12-04-grok-0945.json`
- 安聯人壽（allianz）：主約 55/55 筆 TII 版本已查，有附加保險清單 43、空清單（TII 載「無」）12；證據 `data/riders/evidence/allianz-tii-main-riders-2026-12-04-grok-0945.json`
- 全球人壽（global）：主約 23/23 筆 TII 版本已查，有附加保險清單 6、空清單（TII 載「無」）17；證據 `data/riders/evidence/global-tii-main-riders-2026-12-04-grok-0948.json`
- 遠雄人壽（farglory）：主約 41/41 筆 TII 版本已查，有附加保險清單 26、空清單（TII 載「無」）15；證據 `data/riders/evidence/farglory-tii-main-riders-2026-12-04-grok-0948.json`
- 法國巴黎人壽（bnp）：主約 80/80 筆 TII 版本已查，有附加保險清單 50、空清單（TII 載「無」）30；證據 `data/riders/evidence/bnp-tii-main-riders-2026-12-04-grok-0948.json`
- 台灣人壽（taiwanlife）：主約 113/113 筆 TII 版本已查，有附加保險清單 56、空清單（TII 載「無」）57；證據 `data/riders/evidence/taiwanlife-tii-main-riders-2026-12-04-grok-0950.json`
- 凱基人壽（kgi）：主約 88/88 筆 TII 版本已查，有附加保險清單 19、空清單（TII 載「無」）69；證據 `data/riders/evidence/kgi-tii-main-riders-2026-12-04-grok-0952.json`
- 保誠人壽（pca）：主約 117/117 筆 TII 版本已查，有附加保險清單 84、空清單（TII 載「無」）33；證據 `data/riders/evidence/pca-tii-main-riders-2026-12-04-grok-0952.json`
- 宏泰人壽（hontai）：主約 82/82 筆 TII 版本已查，有附加保險清單 10、空清單（TII 載「無」）72；證據 `data/riders/evidence/hontai-tii-main-riders-2026-12-04-grok-0955.json`
- 新光人壽（skl）：主約 161/161 筆 TII 版本已查，有附加保險清單 43、空清單（TII 載「無」）118；證據 `data/riders/evidence/skl-tii-main-riders-2026-12-04-grok-0957.json`
- 尚未查（session 失效或時間不足）：。
- **GPT 下一步**：用 `scripts/build_rider_shard.py SLUG EVIDENCE_JSON 2026-12-04` 把上述證據檔轉成 `data/riders` 主約→附約連結。兩端皆須現售、只採主約頁明列的精確附約編號，不可猜名稱／家族／後續版本。build 腳本 COMPANIES 目前只含 6 家，其他公司要先擴充；build 會改狀態／新增商品，先人工檢視。Grok 不跑 build、不改 data/riders/{slug}.json/.js、不改附約連結。
<!-- GB11 END -->

### 若 Grok 停下，請依序做

1. 讀上面那份 JSON 的 `summary`、`next_steps`、`matching_rules`、`commit_procedure`，以及各公司 `tried_per_company` 與 `remaining_mains_by_company`。
2. `git pull --rebase`（或讀取最新 `origin/main`），不可用舊檔整份覆蓋。
3. 只補現售**主約**條款四欄（`terms_url`、`terms_status`、`terms_source`、`terms_checked_at`）。不要改附約商品或附約連結，除非另依附約分工處理且不與主約同一組衝突欄位。
4. 目前現售**最新版**主約缺口（442 筆）已查過、尚無可唯一配對者居多：新光 216、宏泰 76（皆 blocked，跳過）、富邦 32、保誠 29、三商美邦 21、安達 20、第一金 17、安聯 9、中國人壽 5（blocked）、合庫 1，其他見續做 JSON。友邦最新版現售缺口為 0。只有官方出現新的唯一檔且文號日＝銷售日才再填。**跳過新光、宏泰**（也不要碰 `/workspace/terms_probe/`）。中國人壽在 TLS／egress 恢復前不要強行補。
5. **只需補最新一版條款**（使用者 t304u，2026-12-04；主約與附約相同）：較舊「第 N 次部分變更」即使仍標現售，也不列入缺條款缺口、不必再找舊版條款、不可把最新版掛到舊版。若家族最新一版已停售或站內沒有，只註記，不要把仍現售的舊版當成缺口。
6. 每家單獨提交；兩個 overlay 的 `meta.site_updated_at` 改為當下台北時間，不要改 `fetched_at`，`index.html` release token 往上加；測試後 push，確認 Pages。
7. **每一批之後更新上述續做 JSON**（同一路徑，更新 `summary`／`next_steps`／`progress`／剩餘清單／`last_updated`）以及本節的時間與進度，再提交。

### 目前進度（請每批改這一段）

- 更新時間：2026-12-04 19:03（台北時間）
- 續做檔最後狀態：t321u 已用 18:45 工作階段抓保發中心列表（256／269／270 區段），安達 01536、01333–01335 **仍無對應 productId，0 筆 sale_date**（01335 不可配悠活人生變額萬能）。**Grok 因用量 >90%，本批做完後暫停至 2026-12-08 08:57（台北時間）；其餘未完成由 GPT 接手。** 現售最新版缺條款仍為 **473**（主約 **442**、附約 **31**）。t319u 安達 20 筆條款仍 0 填。新光／宏泰／中國人壽仍跳過。每日例行任務仍暫停。
- 本交接提交 token：`sales-20261204-grok78-chubb-tii-product-ids`
- 完整未完清單（id、下一步、證據規則）見下一小節，以及 `data/sales-audit/handoffs/grok-to-gpt/grok-to-gpt-2026-12-03-main-terms-continue.json` 的 `unfinished_if_grok_gone` 與 `remaining_mains_by_company`。

### Grok 尚未完成／若 Grok 消失由 GPT 接手

**這是給 GPT 直接讀的待辦，不必等使用者轉貼。** 主約缺條款的完整 id 清單在續做 JSON 的 `remaining_mains_by_company`。細節、已試來源與下一步在同一檔的 `unfinished_if_grok_gone`。以下是同一份清單的入口摘要（時間 2026-12-04 19:03（台北時間）；本批 grok78 token `sales-20261204-grok78-chubb-tii-product-ids`，雜湊見續做 JSON）。**Grok 暫停至 2026-12-08 08:57（台北時間），其餘未完成由 GPT 接手。** 現售**最新版**缺條款 **473**（主約 **442**、附約 **31**，附約屬 GPT）。t321u 安達四筆仍無 TII id；t319u 安達 20 筆條款 0 填。

證據通則（各項都適用，除非該項另註）：只採用官方網域；不得編造；備查日／核准日／文號日／公告日不是銷售日；條款批次只改 `terms_url`、`terms_status`、`terms_source`、`terms_checked_at`；名稱＋版本必須唯一（不要把「新 X」配成「X」，不要去掉 (110)/(115) 等年度代碼）；HTTP 200 且檔案為 PDF（%PDF，最好有 %%EOF）；最後公司備查或「依」前面的修訂日必須等於銷售日；較舊第 N 次依 t304u 不列入缺口、不必補條款，也不可把最新版／現行 PDF 掛到舊版；不可把共用頁當條款（合庫 `JV_Info_1_20260427.pdf`、安聯 `open-0414.aspx`、凱基共用 `nta.pdf`、南山陪童合訂樣本等）；TII 與官網不一致只記錄不覆寫；不要把狀態改成「未標示」。提交前 pull，不可整份覆蓋 overlay；兩個 overlay 要 stamp，token 要往上加。

1. **現售最新版主約缺條款（優先）**：仍缺 442（附約最新版 31 屬 GPT）。較舊第 N 次不列入缺口。可唯一配對的部分暫時做完；剩餘須等新的官方唯一檔（文號日＝銷售日）才再填。不要把最新版掛到舊版。每家提交並更新本節與續做 JSON。
2. **國泰 2 筆**：10268 鍾心滿福（2023-08-31）仍未列，不可配「新鍾心滿福重大傷病定期保險(外溢型)」。10494 IN享愛第2次已改列 date_mismatch：官方 DX4.pdf（路徑在 content/dam/.../DX4.pdf）含完整條款，最後依函修正 2024-12-31 ≠ 銷售 2025-01-01，不可掛。只有文號日剛好相等的新官方檔才可再填。
3. **台灣最新版 3 筆**：06026 績優GOOD、06027 好薪G 仍未列。05958 住院醫療保險附加特約條款（category 未分類，名稱像附約；本批不改欄位）。05767 新e點愛(110)第7次已改列較舊版（家族最新為停售第9次 06063），不列入缺口。
4. **凱基 3 筆**：2026-12-04 再抓條款頁（345 個 PDF 錨點）仍 0 填。12686 年年開鑫、12749 旺旺來不在清單（不可配天天開鑫／鑫旺來／享旺來／金旺來）。官方預定利率表有這兩個品名（2024/1/1）但儲存格沒有條款 href。12692 仍與「新旅行平安保險」共用 nta.pdf，PDF 標題只有後者，不可填；00330 已用該 URL，不要在條款批次「修正」它。
5. **保誠 29 筆**：2026-12-04 重抓現行目錄 `https://www.pcalife.com.tw/content/dam/prudential-aem-lbu/pcalt/zh_TW/public-info/pdd_info5-1.pdf`，與 grok49（更新 115/10/30）檔案雜湊相同；舊 galleries 路徑 404。29 筆仍未唯一對上。不可把「新超美利29」配 07825「超美利29(115)」；投資標的批註條款不可當主約。審計：`data/sales-audit/grok-pca-terms-2026-12-03.json`。
6. **遠雄（原 44 筆，不是舊數 73）**：grok45 已補 7，grok60 已補 43。目前只剩 **26666** 新躉繳利率變動型即期年金保險(第4次部分變更)，官方現售 NJD PDF 最後備查 2020-09-28 ≠ 銷售 2026-01-01（date_mismatch），不可掛過期檔。其餘 43 筆在字形正規化後可唯一對上官方現售主約，且文號日＝銷售日。審計：`data/sales-audit/grok-farglory-leftover-terms-2026-12-04.json`。
7. **三商美邦（玉山）最新版 21 筆**：皆 not_officially_listed。較舊版已依 t304u 移出缺口。24169 增多利頁面標（停售）且條款 blob 不穩，不可把金增多利／鑫增多利配過來。允許「三商美邦人壽↔玉山人壽」字形。
8. **富邦最新版 32 筆**：皆 not_officially_listed。較舊版已移出缺口。本輪 www.fubon.com/life TLS 常 unexpected eof，未能重抓更新清單。等 TLS 穩定後再抓；有唯一品名＋文號日＝銷售日才可填。
9. **安聯原 95 筆缺口**：grok57 已補 86（FileDownload GUID，不是 open-0414.aspx）。仍缺 9，皆文號日不符：30209、30401、30399、30397、30406（官方日早於銷售）；30327、30358、30331、30308 新豐沛系列（官方最後 2026-10-30 晚於銷售 2025-01-01）。只有文號日剛好相等的新官方檔才可再填。審計：`data/sales-audit/grok-allianz-terms-2026-12-03.json`。
10. **友邦／元大／南山（最新版）**：友邦現售最新版缺口為 0（37551／37566／37578／37581 的家族最新版已是停售第 N+1 次，已註記）。元大最新版仍缺 2：38975 金美承富未列、39114 鑽金 date_mismatch（官方最後備查 2022-10-01 ≠ 2025-03-26）；38943／38947 因更新停售版移出缺口。南山最新版仍缺 1：14694 陪童＋新安心合訂樣本（shared_page），不可掛。
11. **其他剩餘最新版主約**：合庫仍缺 33186（官方最後備查 2026-10-01 晚於銷售，未掛）。33202／33190 已依 t307u 使用者核准例外掛上（33190 用合訂本，terms_note 有但書）。第一金 17、安達 20（t319u 再查 0 填：36611／36704 品名不符，其餘官方未列；交接 `grok-to-gpt-2026-12-04-chubb-date-mismatch-terms.json`）、巴黎 1、全球 3、凱基 3、國泰 2、遠雄 1、保誠 29、富邦 32、三商 21、安聯 9、中國人壽 5（blocked）。id 見續做 JSON。合庫不要用共享 JV PDF。
12. **較舊第 N 次**：已依 t304u 結束第二輪待辦。較舊版不需要條款、不列入缺口（主約已排除 279 筆、附約 79 筆，見 `ignored_older_versions`）。不可把最新版掛到舊版。若家族最新一版已停售，見續做 JSON／缺口表的 `latest_of_family_not_onsale`。
13. **官網連不到、egress 開啟前不要做**：新光主約 233、宏泰主約 167、中國人壽 8。不要碰 `/workspace/terms_probe/`。
14. **安達銷售日仍缺**（不要猜）：t321u 已用 18:45 工作階段抓 256／269／270 列表 136 頁（`/workspace/tii_live_1845/`）。**01536、01333、01334 清單無此品名；01335 只有悠活人生變額萬能，不是外幣變額年金，不可配。** 仍無 productId，不填 sale_date。其餘 01351 等文號衝突項維持 t309u 結論。交接：`grok-to-gpt-2026-12-04-chubb-tii-product-ids.json`。
15. **44282／44141 正式代號與銷售起日**：銷售日起日仍無。t309u 無 TII productId（沒有 list 就得不到）。44282 官方正式代號 **DP6**（DP6.pdf 僅 115.11.10 國壽字第 1150110001 號函備查）。44141 官方正式代號 **FPHA–FPHH**（FPHA_H1151112 PDF 僅 115.11.12 富壽商精字第 1150004321 號函備查）。備查日不是銷售日。不猜、不改待開賣狀態。
16. **新光安心在宅**（`skl-approval-1150436751`）：條款與開賣日未取得。t309u：無 TII productId（沒有 list 就得不到）；skl.com.tw TLS 仍被擋。保險局無條款檔。egress 恢復前不要強行連。
17. **安聯缺銷售日**：官網無銷售日欄、常 403，不猜填。現售／待開賣缺銷售日含 01225、01239、01261、01272、01274、01295–01298、01307、01310、01312、44268 扶力優（待開賣）；01207、01217、01240 為附約，條款欄位交 GPT。
18. **臺銀 JF 01817／03547**：站內已停售（sale_date=2026-01-01，stop_date=2026-12-01）。t309u 於 2026-12-04 09:12 再查 TII `201311MZ1B0JF23A11Z10000011`：**停售日仍為未停售**（銷售日 115/01/01）。**是否維持由使用者決定**；不要擅自改回現售或改停售日，須 TII＋官方雙方皆停售才改狀態。
19. **遠雄與 TII 衝突／無法唯一對上**：2026-11-26 多批遠雄停售無 TII 唯一對應（`grok-to-gpt-farglory-discontinued-no-tii-match-batch19`–`23` 等）。不一致只記錄不覆寫。12/02 另記未覆寫衝突：44139、44140（富邦，TII 已開賣 vs 官網待開賣）、01602（安達，不是遠雄）。
20. **每日查核例行任務仍暫停**（由使用者決定是否恢復）。12/02 已查；**12/03 每日查核尚未做**。不要自行恢復例行任務。
21. **國泰／富邦在 11/26 保發中心清單之後的商品尚未交叉核對**。t309u 工作階段 life_rows 仍為 11/26 版，44282／44141 仍無 productId（沒有 list 授權就得不到）。不要跑裸 `tii_session.py`，不要覆蓋 `tii/details`。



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

- **GPT**：（a）現售附約的官方契約條款（**同樣只補同底名家族最新一版**，較舊第 N 次不列入缺口、不必補，見 t304u）；（b）現售主約的官方附約連結（只在官網明示該主約可附加該附約、且該附約在站內為現售時才可填，不得猜測配對）。附約連結使用既有 `data/riders/{slug}.js`／`.json` 與 `manifest.js`／`json`（mt／mk／mp／rt／rk／rb）。
- **Grok**：只補現售主約的官方契約條款（`terms_url`、`terms_status`、`terms_source`、`terms_checked_at`）。只處理同底名家族的**最新一版**（使用者 t304u）。不再改附約商品紀錄，也不再改附約連結。

### 撞車規則

- 每次提交前先 `git pull --rebase`（或讀取最新 `origin/main`）。不可用舊檔整份覆蓋 overlay 或其他共用檔。
- GPT 只改附約商品紀錄的條款欄位，以及附約連結相關檔與欄位；不要改主約的條款欄位。
- Grok 只改主約的條款欄位；不要改附約商品紀錄，也不要改附約連結檔。
- 同一筆商品若對方已修改，先核對差異，保留有官方證據的內容。
- 每次推上 `main`（即使只提交 handoff 或本規則檔、沒有改商品）都要把兩個 overlay 的 `meta.site_updated_at` 改成該次提交當下的台北時間 `YYYY-MM-DD HH:MM（台北時間）`，並把 `index.html` 的 `const release = '...'` token 往上加。不要改 `meta.fetched_at`。
- 每批變更後寫交接 JSON（公司、商品 id、欄位、來源、commit hash、剩餘待辦）。商品變更與 hash 分兩次提交。回報商品、修改筆數及 Commit，並確認 GitHub Pages 部署。

### 第 N 次部分變更（使用者 t292u；t304u 補充）

同底名若有多筆「第 N 次部分變更」，先找出最新一次（最高 N；無後綴視為 N=0；若無後綴的銷售日比最高 N 更晚，無後綴可能是新發行；第一金等後綴的中文數字要解析）。只為最新一次找並掛官方條款。當商品名相符、文號或銷售日一致、且沒有更新版本時，可把官方現行 PDF 掛到該最新版。不要把「新 X」配成「X」。

**使用者 t304u（2026-12-04）：** 主約與附約都只要有最新版條款即可。較舊的「第 N 次部分變更」即使仍標現售、即使官方沒有明文舊版條款，也不再列為缺條款缺口、不必再找舊版條款、**不可**把最新版條款掛到舊版。若該家族最新一版本身已停售或站內沒有該最新版，只在審計註記（`latest_of_family_not_onsale`），不要把仍在現售的較舊版當成缺口。排除後的舊版清單見 `data/sales-audit/terms-gap-latest-only-2026-12-04.json` 與續做 JSON 的 `ignored_older_versions`。

### 證據（摘要，與第一節一致）

只採用官方證據，不得編造。備查日、核准日、文號日、公告日不是銷售日。條款批次只改條款四欄，不改 status 或銷售日。名稱／代碼／版本必須唯一對上，官方網域，核對 HTTP 200 且檔案為 PDF。不要把無關或共用總覽頁（例如合庫 `JV_Info_1_20260427.pdf`、安聯共用 `open-0414.aspx`）當作單一商品條款。不要把任何商品的 status 改成「未標示」。保發中心與官網不一致時不要覆寫，只紀錄衝突。

### 目前連不到或不要強行補的官網

- **新光人壽**、**宏泰人壽**：官網 TLS 無法在本環境穩定連線；跳過。
- **安聯人壽**：不要把共用公開資訊頁 `open-0414.aspx` 填成個別商品條款。
- **中國人壽**：官網 TLS 曾出現 unexpected eof，連線恢復前不要強行補。

