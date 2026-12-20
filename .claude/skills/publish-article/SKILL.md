---
name: publish-article
description: 官網發布知識文章。Kevin 說「發文章」「上一篇文章」「把這篇 FB 貼文放上官網」或貼來一段文章要上官網時使用：產出 blog 頁、接上首頁/文章列表/sitemap/llms.txt、驗證後 push 上線。
---

# 官網發文流程（Claude 從頭做到上線）

Kevin 只需要給內容（FB 貼文全文、主題或重點）。其餘全部自己做完，最後回一句「已上線＋網址」。不要叫他跑 `new-article.py` 或開命令提示字元。

## 1. 準備
- 先讀 `CLAUDE.md` 的品牌口徑與「健康說法要有來源」。
- 檔名：英文小寫、用 `-` 連接，例如 `aeropress-upright-beginner-guide.html`。
- 拿最近一篇 `blog/*.html` 當版型複製，不要從零寫版面。

## 2. 產出文章 `blog/<slug>.html`
- SEO 標題（含主要關鍵字）、meta description（約 80–120 字）、canonical 用 `https://www.cofeel.com.tw/blog/<slug>`（不帶 .html）。
- 發布日期寫今天的真實日期（台北時間）；不要改舊文章日期。
- 文末導到門市或相關課程／商品頁；提到門市只能用 `data/stores.json` 的公開門市。

## 3. 接上全站（五處都要改）
1. `index.html` 知識專欄：加一張 `blog-card`
2. `blog/index.html`：加一張 `post-card`
3. `sitemap.xml`：加 `<url>`，lastmod＝今天
4. `llms.txt`：文章清單加一行「標題：網址」
5. 若文章帶出新的 FAQ／門市資訊，改 `data/stores.json` 後跑 `node tools/build-site.mjs`

## 4. 網址規則
- 一般頁面不帶副檔名：`/blog/<slug>`。
- 資料夾型頁面（`xxx/index.html`，例如 `/course/`）一律寫成結尾有斜線的 `/xxx/`，內文連結、sitemap、llms.txt 都一樣。

## 5. 驗證後上線
- `node --test tools/chat.test.mjs`
- `node tools/preview-site.mjs` 開 http://127.0.0.1:4317，看新文章、首頁、文章列表在手機和桌機寬度正常、連結可點。
- commit（訊息用中文寫文章標題）→ push `main` → 約 1 分鐘後確認正式網址打得開。

## 6. 回報
一句話：「〈標題〉已上線：網址」。若有需要 Kevin 自己做的（例如 Search Console 要求建立索引），只附一行。
