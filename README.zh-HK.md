<div align="center">

<img src="public/favicon.svg" width="88" alt="網站吉祥物 Mongle" />

# JUMIN WHO?

全北大學計算機科學博士生、AI 研究員 Jumin Cho 的單頁個人網站。

### [jumincho.github.io/juminwho](https://jumincho.github.io/juminwho/?lang=zh-HK)

[English](README.md) | [한국어](README.ko.md) | [简体中文](README.zh-CN.md) | **繁體中文** | [日本語](README.ja.md)

</div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/preview-dark.jpg" />
  <img src="docs/preview-light.jpg" alt="網站第一個畫面：奶油色背景上的名字和資料卡，旁邊是在櫻花樹下拍的相片和桃子吉祥物" />
</picture>

## 網站內容

- **關於 Jumin。** 個人簡介、論文、經歷、學歷和榮譽，全部在一個頁面上。
- **一些小趣味。** 會變成「JUMIN WHO?」的名字、即時年齡計數器、猜猜 Jumin 此刻在做甚麼的時鐘卡，以及桃子麻糬吉祥物 Mongle。
- **五種語言。** English、한국어、简体中文、繁體中文和日本語，可以在頁首選擇，也可以用 `?lang=zh-HK` 這樣的連結直接打開。
- **柔和而安靜。** 淺色和深色主題，緩慢的粉彩動態效果（對偏好減少動態效果的訪客保持靜止），並照顧螢幕閱讀器和鍵盤操作。
- **論文項目主頁。** 在 [/forward-looking-guidance/](https://jumincho.github.io/juminwho/forward-looking-guidance/) 介紹 CIKM 2026 論文 *Forward-Looking Guidance for Iterative RAG in Multi-Hop Question Answering*。
- **風格一致的 GitHub 個人主頁。** [github.com/jumincho](https://github.com/jumincho) 上的 README 由同樣的內容和設計生成。

## 快速開始

網站以 Vite、React 和 TypeScript 建置，沒有後端。Node.js 版本須在 `package.json` 的 `engines` 所寫的範圍內。

```bash
npm ci
npm run dev
```

`npm run build` 先做型別檢查，再建置到 `dist/`。`npm run lint` 執行 ESLint。`package.json` 中的其他腳本用來重新繪製生成的圖片（圖示、連結預覽圖、海報），在所有語言和主題下檢查建置結果，以及生成 GitHub 個人主頁 README。這些腳本透過 Playwright 使用 Chromium，第一次使用前請執行一次 `npx playwright install chromium`。

## 目錄一覽

```text
src/                        網站
src/data/profile.ts         網站上的所有事實和文字（五種語言）
forward-looking-guidance/   論文項目主頁（不使用 React 的 TypeScript，獨立入口）
public/                     原樣複製到建置結果中的靜態檔案
scripts/                    圖片生成、建置檢查和 GitHub 個人主頁生成工具
docs/                       設計規則和工作規則
```

## 修改時

- 內容只放在 `src/data/profile.ts` 裏。每段文字都要有五種語言，缺少時 TypeScript 會提示。
- 顏色、尺寸和時長都取自 `src/styles/tokens.css` 裏的設計令牌。
- 項目主頁的正文和數字放在 `forward-looking-guidance/` 裏，只用英文書寫。
- 詳細規則以及修改後要做的檢查寫在 [docs/DESIGN.md](docs/DESIGN.md) 和 [docs/CONTRIBUTING.md](docs/CONTRIBUTING.md) 裏（均為韓文）。本 README 只做概覽，細節寫在這些文件裏。

## GitHub 個人主頁 README

個人主頁 README 位於 [jumincho/jumincho](https://github.com/jumincho/jumincho) 存放庫，由本存放庫生成，因此個人主頁和網站的內容始終一致。把那個存放庫 clone 到本存放庫旁邊，執行 `npm run github-profile`，然後在那個存放庫裏提交並推送。不要手動修改那個存放庫裏的 README 和圖片。生成器還會在那裏設定一個每天更新年齡的小工作流程。

## 部署

每次推送到 `main`，GitHub Actions 都會建置網站並發佈到 GitHub Pages（[.github/workflows/deploy.yml](.github/workflows/deploy.yml)）。

## 鳴謝

這些 README 的 2026 年 12 月重寫由 Claude 在 Claude Duet 中完成，使用了 [Claude Duet promotional credit (December offer)](https://support.claude.com/en/articles/18709048-claude-duet-promotional-credit-december-offer)。
