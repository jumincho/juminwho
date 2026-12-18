<div align="center">

<img src="public/favicon.svg" width="88" alt="サイトのマスコット、Mongle" />

# JUMIN WHO?

全北大学校コンピュータサイエンス博士課程に在籍する AI 研究者、Jumin Cho の 1 ページの個人サイトです。

### [jumincho.github.io/juminwho](https://jumincho.github.io/juminwho/?lang=ja)

[English](README.md) | [한국어](README.ko.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-HK.md) | **日本語**

</div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/preview-dark.jpg" />
  <img src="docs/preview-light.jpg" alt="最初の画面：クリーム色の背景に名前とプロフィールカード、その横に桜の下で撮った写真と桃のマスコット" />
</picture>

## サイトの内容

- **Jumin の紹介。** プロフィール、論文、経歴、学歴、受賞歴を 1 ページにまとめています。
- **ちょっとした遊び心。** 「JUMIN WHO?」に変わる名前、リアルタイムの年齢カウンター、Jumin が今なにをしていそうかを推測する時計カード、そして桃のお餅のマスコット Mongle。
- **5 つの言語。** English、한국어、简体中文、繁體中文、日本語をヘッダーから選べます。`?lang=ja` のようなリンクで直接開くこともできます。
- **やわらかく、落ち着いて。** ライトとダークのテーマ、ゆっくりとしたパステルのモーション（モーション軽減を設定した訪問者には止まって見えます）、スクリーンリーダーとキーボード操作への配慮。
- **論文のプロジェクトページ。** CIKM 2026 の論文 *Forward-Looking Guidance for Iterative RAG in Multi-Hop Question Answering* を紹介するページが [/forward-looking-guidance/](https://jumincho.github.io/juminwho/forward-looking-guidance/) にあります。
- **おそろいの GitHub プロフィール。** [github.com/jumincho](https://github.com/jumincho) の README も同じコンテンツとデザインから作られます。

## はじめに

サイトは Vite、React、TypeScript で作られていて、バックエンドはありません。Node.js は `package.json` の `engines` にある範囲のバージョンが必要です。

```bash
npm ci
npm run dev
```

`npm run build` は型チェックのあと `dist/` にビルドし、`npm run lint` は ESLint を実行します。`package.json` のほかのスクリプトは、生成画像（アイコン、リンクプレビュー、ポスター）の描き直し、すべての言語とテーマでのビルドの確認、GitHub プロフィール README の生成を行います。これらは Playwright 経由で Chromium を使うので、最初に一度 `npx playwright install chromium` を実行してください。

## どこに何があるか

```text
src/                        サイト本体
src/data/profile.ts         サイトのすべての事実と文言（5 言語すべて）
forward-looking-guidance/   論文のプロジェクトページ（React を使わない TypeScript の別エントリーポイント）
public/                     そのままビルドにコピーされる静的ファイル
scripts/                    画像の生成、ビルドの確認、GitHub プロフィールの生成ツール
docs/                       デザインと作業のルール
```

## 変更するとき

- コンテンツは `src/data/profile.ts` だけに置きます。すべての文言に 5 言語がそろっている必要があり、足りない言語があれば TypeScript が知らせます。
- 色、サイズ、時間の値は `src/styles/tokens.css` のデザイントークンから取ります。
- プロジェクトページは本文と数値を `forward-looking-guidance/` の中に別に持ち、英語だけで書きます。
- 詳しいルールと変更後に行う確認は [docs/DESIGN.md](docs/DESIGN.md) と [docs/CONTRIBUTING.md](docs/CONTRIBUTING.md)（どちらも韓国語）にあります。この README は概要だけを扱い、細かいことはそれらの文書に書きます。

## GitHub プロフィール README

プロフィール README は [jumincho/jumincho](https://github.com/jumincho/jumincho) リポジトリにあり、このリポジトリから生成されます。そのため、プロフィールとサイトはいつも同じ内容になります。そのリポジトリをこのリポジトリの隣に clone してから `npm run github-profile` を実行し、そのリポジトリでコミットして push します。そのリポジトリの README と画像は手で編集しません。年齢を毎日更新する小さなワークフローも、このジェネレーターがそこに用意します。

## デプロイ

`main` に push するたびに、GitHub Actions がサイトをビルドして GitHub Pages に公開します（[.github/workflows/deploy.yml](.github/workflows/deploy.yml)）。

## クレジット

これらの README の 2026 年 12 月の書き直しは Claude が Claude Duet で行い、[Claude Duet promotional credit (December offer)](https://support.claude.com/en/articles/18709048-claude-duet-promotional-credit-december-offer) を利用しました。
