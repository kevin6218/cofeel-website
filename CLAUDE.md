# CLAUDE.md — CoFeeL 凱飛官網（www.cofeel.com.tw）

每次在這個專案工作前先讀這份。細節操作看 `tools/SITE-MAINTENANCE.md`。

## 老闆是誰、怎麼合作
- 老闆 Kevin（朝俊），一人經營，時間很少，常用手機。回覆一律繁體中文、直接給結論。
- 能自己做完就自己做完：改好、測好、push 上線，最後用一兩句話回報改了什麼。不要丟步驟給他照做。
- 只有需要登入、帳密、金鑰時才找他。
- 給他東西要給「完整可用的檔案」，不要給 diff 片段叫他自己貼。

## 部署
- GitHub `kevin6218/cofeel-website` → push 到 `main` 就會自動部署到 Vercel（約 1 分鐘）。
- 網址不帶副檔名（cleanUrls），檔案在硬碟上仍是 `.html`。
- 資料夾型頁面（`xxx/index.html`，如課程頁）網址一律寫 `/xxx/`（結尾有斜線）；不帶斜線會轉址、Google 不收錄。內部連結、sitemap、llms.txt 都照這個寫。
- 不要用 GitHub 網頁編輯器改檔，會吃掉換行。

## 資料來源（改這裡，不要直接改產出的頁面）
- 商品：`tools/products.json` → `tools/generate_product_pages.py` 產生 `products/*.html`
- 門市：`data/stores.json`（英業達福利站不對外，不能寫成公開門市）
- 改完商品或門市，跑 `node tools/build-site.mjs` 更新首頁、目錄頁、schema、canonical。
- 品牌介紹給 AI 搜尋引擎看的是 `llms.txt`，門市、營業時間有變也要一起改。

## 門市現況（2026/12）
- 永安門市、福祥門市、台北聯營店（興安街）、英業達福利站（內部）。
- 樂華店 2026/12/1 已結束營業，不能再出現在任何頁面。

## 文章發布
- 照 Skill `.claude/skills/publish-article/SKILL.md` 從頭做到上線（`發布文章SOP.txt` 是舊版手動流程，不用叫 Kevin 跑）。
- 健康、醫療相關的說法要有來源，不要誇大療效。
- 發布日期要寫真實日期，不要為了看起來新而改舊文章日期。

## 品牌口徑
- 品牌：CoFeeL 凱飛鮮烘豆。標語：喝咖啡，選風味，來凱飛，最對味！
- 賣點：SCA 烘焙＋萃取雙認證、自研熱風烘豆機、接單鮮烘、秤重計價 1 克 1 元起、門市自己拉豆自己秤。
- 吉祥物：飛仔（戴飛行護目鏡的咖啡豆）。

## 絕對不能做
- 金鑰、密碼不能進 Git（`email_config.json` 已在 .gitignore）。AI 金鑰只放 Vercel 環境變數。
- 不要用跟本店無關的圖庫照片當門市照片。

## 改完要驗
- `node --test tools/chat.test.mjs`
- 動到版面：`node tools/preview-site.mjs` 開 http://127.0.0.1:4317 看手機和桌機兩種寬度。

## 踩過的坑（之後遇到新的就往下加）
- 舊的 Cloudflare 主機有靜態檔案供應問題，現在已改用 Vercel。
- 桌機版輪播版面、圖片解析度一直是待改項目。


## 收工／開工（交接）
- 開工時先看 repo 根目錄有沒有 `HANDOFF.md`：有的話先讀，用 2～3 行講上次停在哪，再從「下一步」接著做。
- Kevin 說「收工」時，照 `.claude/skills/shougong-handoff/SKILL.md` 收尾：沒有做到一半的事就直接收工；有的話問一句要不要留交接筆記，他說要才寫 HANDOFF.md，並且 commit + push。
- HANDOFF.md 只放短期進度，交接的事做完就刪掉；長期規則才寫進本檔。
