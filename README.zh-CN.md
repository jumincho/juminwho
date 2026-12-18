<div align="center">

<img src="public/favicon.svg" width="88" alt="网站吉祥物 Mongle" />

# JUMIN WHO?

全北大学计算机科学博士生、AI 研究员 Jumin Cho 的单页个人网站。

### [jumincho.github.io/juminwho](https://jumincho.github.io/juminwho/?lang=zh-CN)

[English](README.md) | [한국어](README.ko.md) | **简体中文** | [繁體中文](README.zh-HK.md) | [日本語](README.ja.md)

</div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/preview-dark.jpg" />
  <img src="docs/preview-light.jpg" alt="首屏：奶油色背景上的名字和信息卡片，旁边是在樱花树下拍的照片和桃子吉祥物" />
</picture>

## 网站内容

- **关于 Jumin。** 个人简介、论文、经历、教育背景和荣誉，全部在一个页面上。
- **一些小趣味。** 会变成“JUMIN WHO?”的名字、实时年龄计数器、猜测 Jumin 此刻在做什么的时钟卡片，以及桃子麻糬吉祥物 Mongle。
- **五种语言。** English、한국어、简体中文、繁體中文和日本語，可以在页头选择，也可以用 `?lang=zh-CN` 这样的链接直接打开。
- **柔和而安静。** 浅色和深色主题，缓慢的粉彩动效（对偏好减少动态效果的访客保持静止），并照顾读屏软件和键盘操作。
- **论文项目主页。** 在 [/forward-looking-guidance/](https://jumincho.github.io/juminwho/forward-looking-guidance/) 介绍 CIKM 2026 论文 *Forward-Looking Guidance for Iterative RAG in Multi-Hop Question Answering*。
- **风格一致的 GitHub 个人主页。** [github.com/jumincho](https://github.com/jumincho) 上的 README 由同样的内容和设计生成。

## 快速开始

网站使用 Vite、React 和 TypeScript 构建，没有后端。Node.js 版本需在 `package.json` 的 `engines` 所写的范围内。

```bash
npm ci
npm run dev
```

`npm run build` 先做类型检查，再构建到 `dist/`。`npm run lint` 运行 ESLint。`package.json` 中的其他脚本用于重新绘制生成的图片（图标、链接预览图、海报），在所有语言和主题下检查构建结果，以及生成 GitHub 个人主页 README。这些脚本通过 Playwright 使用 Chromium，首次使用前请运行一次 `npx playwright install chromium`。

## 目录一览

```text
src/                        网站
src/data/profile.ts         网站上的所有事实和文字（五种语言）
forward-looking-guidance/   论文项目主页（不使用 React 的 TypeScript，独立入口）
public/                     原样复制到构建产物中的静态文件
scripts/                    图片生成、构建检查和 GitHub 个人主页生成工具
docs/                       设计规则和工作规则
```

## 修改时

- 内容只放在 `src/data/profile.ts` 中。每段文字都要有五种语言，缺少时 TypeScript 会提示。
- 颜色、尺寸和时长都取自 `src/styles/tokens.css` 中的设计令牌。
- 项目主页的正文和数字放在 `forward-looking-guidance/` 中，只用英文书写。
- 详细规则以及修改后要做的检查写在 [docs/DESIGN.md](docs/DESIGN.md) 和 [docs/CONTRIBUTING.md](docs/CONTRIBUTING.md) 中（均为韩文）。本 README 只做概览，细节写在这些文档里。

## GitHub 个人主页 README

个人主页 README 位于 [jumincho/jumincho](https://github.com/jumincho/jumincho) 仓库，由本仓库生成，因此个人主页和网站的内容始终一致。把那个仓库 clone 到本仓库旁边，运行 `npm run github-profile`，然后在那个仓库中提交并推送。不要手动修改那个仓库中的 README 和图片。生成器还会在那里设置一个每天更新年龄的小工作流。

## 部署

每次推送到 `main`，GitHub Actions 都会构建网站并发布到 GitHub Pages（[.github/workflows/deploy.yml](.github/workflows/deploy.yml)）。

## 致谢

这些 README 的 2026 年 12 月重写由 Claude 在 Claude Duet 中完成，使用了 [Claude Duet promotional credit (December offer)](https://support.claude.com/en/articles/18709048-claude-duet-promotional-credit-december-offer)。
