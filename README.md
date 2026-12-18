# AI Playground 部落格

AI 新聞、工具、自動化與實作。Astro 架站，部署到 GitHub Pages。

上線網址（建好 repo、開好 Pages 後）：https://jarvis-coding-agent.github.io/ai-playground-blog/

## 本地開發

```sh
npm install
npm run dev
```

## 寫新文章

在 `src/content/blog/` 新增一個 `.md` 檔，開頭 frontmatter：

```md
---
title: '文章標題'
description: '一句話簡介'
pubDate: 'Dec 18 2026'
---

內文……
```

推到 `main` 就會自動部署到 GitHub Pages。

## 部署設定

1. 在 GitHub 建一個公開 repo，名字 `ai-playground-blog`
2. Settings → Pages → Build and deployment → Source 選 **GitHub Actions**
3. 推程式碼到 `main`，等 Actions 跑完就上線
