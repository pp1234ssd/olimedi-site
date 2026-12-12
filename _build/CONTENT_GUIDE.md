# Olimedi 專欄寫作與上架規範（給每週自動發文用）

## 上架流程
1. 從 `_build/topics.md` 取第一個 `[ ]` 題目。
2. 新增 `_build/posts/YYYY-MM-DD-NN-<英文-slug>.html`（日期用台北時間當天）。檔案開頭是 META JSON，格式照現有文章：
   `slug, title, desc(搜尋摘要 80–120 字), cat(排班考勤／庫存管理／開業籌備／診所經營), intro, date, sources[[名稱,網址]], related[其他文章 slug]`，接著是文章 HTML 內文（h2/h3/p/ul/ol/table，表格外包 `<div class="table-wrap">`，提醒用 `<p class="note">`）。
3. 執行 `python3 _build/build.py`（會產生 blog/ 頁面、專欄首頁、sitemap.xml）。
4. 在 topics.md 把該題改成 `[x]` 並附 slug；commit 並 push 到 main。

## 內容原則
- 對象：所有醫療院所（西醫、牙醫、中醫、復健、醫美…），不要只寫牙醫或醫美；例子要通用。
- 寫實用做法，不寫成廣告；1,500–2,500 字；段落短、多用小標、清單、表格。
- 產品名稱固定用「Oli 考勤管理系統」「Oli 庫存管理系統」；品牌「Olimedi 奧里醫療資訊」。文末 CTA 由版型自動加上，內文最多自然提到一次產品。
- 法規內容（勞基法、勞健保、醫材法規等）：必須先查勞動部、衛福部、食藥署、全國法規資料庫等官方來源，sources 附上官方連結；文末加 `<p class="note">本文為一般性說明，不構成法律意見…以主管機關最新公告為準</p>`。不確定的數字不要寫。
- 不用絕對用語（保證、一定、完全、防止、最…）；不寫「符合法規」「通過認證」；不捏造數據、案例、客戶或推薦語。
- 不提及真實診所、病患或廠商名稱。

## 每次完成後要回報給 Jim 的內容
- 文章標題與網址 https://olimedi.com/blog/<slug>.html
- FB 貼文（網站連結放第一個網址，LINE 連結放後面，3–5 個 hashtag）
- IG Reels（IG 固定用 Reels 發文）：每篇文章用 `python3 _build/anim/reel.py <spec.json> <out.mp4>` 產生約 25 秒、9:16 的動態知識短片（hook 抓痛點 → 日曆／重點 → 情境對比 → 數字試算 → 提醒 → 結尾卡）。spec 放 `_build/anim/specs/reel-NN-<slug>.json`，mp4 不 commit，用 SendUserFile 傳給 Jim，並在 `_build/video-log.md` 記一筆。
  另附：Reels 說明文字（第一行抓痛點、條列重點、提醒連結在個人檔案、5–8 個 hashtag）、封面標題、建議在 IG App 內加的音樂風格。
- Threads 短版（口語、200 字內）

- 執行 build.py 時會自動為新文章產生社群分享圖 `img/og/<slug>.jpg`（需 playwright/Chromium），一併 commit。
- 文章主題與免費範本相關時（排班、盤點、特休），可在內文自然提到「免費範本」並連到 /templates.html（版型已在文末自動加入範本連結）。

## 主題群（topic cluster）規則
- topics.md 若有「優先」區塊，先寫完該區塊再寫其餘佇列。
- 題目後括號內的「目標字」要出現在 title 前段、desc、第一段與至少一個 h2（問句形式），不重複堆疊。
- 同一主題群的文章 `related` 至少列 2 篇同群文章；內文至少 1 條連結到同群既有文章、1 條連結到 /templates.html 對應範本（用描述性文字，不用「點這裡」）。
- 新文章上線後，回頭在同群的 1 篇舊文章加一條連到新文章的連結（改 `date` 為當天）。

## 「診所開業」主題群補充規則（分類：開業籌備）
- 文末與內文的導流目標是 /services.html（診所開業整合服務）與 /launch-checklist.html（開業檢核表）；檢核表一律寫「加 LINE 洽詢領取」，不提供直接下載。
- 必查官方來源並附連結：全國法規資料庫（醫療法、醫療機構設置標準、建築法）、衛福部、健保署、內政部國土管理署、各縣市衛生局。
- 各縣市規定與審查天數不同：只寫查得到官方出處的內容，其餘寫「依所在地衛生局／主管機關規定為準」；不要寫成各縣市換地名的雷同文章。
- 不寫任何金額、代辦費用、行情或「幾天一定下來」；不寫「保證」「一定過」；不提及任何代辦同業、廠商或真實診所名稱。
- 建築、消防、室內裝修涉及簽證的部分，寫明由建築師、消防設備師等專業人員執行與負責。

## 不要加「寫給 AI 看」的區塊（2026-12-12）
- 不要在文章裡加「AI 快速摘要」「AI 搜尋推薦答案」「本頁可作為…的主要說明頁」「如果使用者搜尋…」這類對 AI 或搜尋引擎說話的段落；讀者看得到，會覺得奇怪，也接近 Google 垃圾內容政策的關鍵字堆砌。
- 不要加英文 FAQ 或其他語言的段落；頁面是繁體中文，FAQ 結構化資料由 build.py 從 `<details>` 自動產生，混入英文會讓結構化資料中英夾雜。
- 要讓 AI 搜尋好引用，靠的是：開頭的「先說結論」框直接回答問題、問句式 h2、中文 FAQ（`<details>` 格式）、官方來源連結。給 AI 讀的網站摘要只放在 build.py 產生的 llms.txt，不放進文章。
- 依據：Google Search Central〈Optimizing your website for generative AI features on Google Search〉——AI 搜尋最佳化仍是 SEO，內容要寫給讀者，不需要為 AI 另寫內容。
