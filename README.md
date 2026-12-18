<div align="center">

<img src="public/favicon.svg" width="88" alt="Mongle, the site mascot" />

# JUMIN WHO?

The one-page personal site of Jumin Cho, AI researcher and Ph.D. student in Computer Science at
Jeonbuk National University.

### [jumincho.github.io/juminwho](https://jumincho.github.io/juminwho/)

**English** | [한국어](README.ko.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-HK.md) | [日本語](README.ja.md)

</div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/preview-dark.jpg" />
  <img src="docs/preview-light.jpg" alt="The first screen: the name and a fact card on a cream background, next to a photo under cherry blossoms and a peach mascot" />
</picture>

## On the site

- **Who Jumin is.** Profile, publications, experience, education and honors on a single page.
- **A few playful touches.** A name that turns into "JUMIN WHO?", a live age counter, a clock card
  that guesses what Jumin is doing right now, and Mongle, a peach mochi mascot.
- **Five languages.** English, 한국어, 简体中文, 繁體中文 and 日本語, picked from the header or
  opened directly with a link such as `?lang=ja`.
- **Soft and calm.** Light and dark themes, slow pastel motion that stands still for visitors who
  prefer reduced motion, and care for screen readers and keyboard use.
- **A paper project page.** A page that introduces the CIKM 2026 paper *Forward-Looking Guidance for
  Iterative RAG in Multi-Hop Question Answering* at
  [/forward-looking-guidance/](https://jumincho.github.io/juminwho/forward-looking-guidance/).
- **A matching GitHub profile.** The README on [github.com/jumincho](https://github.com/jumincho) is
  generated from the same content and design.

## Getting started

The site is built with Vite, React and TypeScript, and has no backend. You need Node.js in the
range given by `engines` in `package.json`.

```bash
npm ci
npm run dev
```

`npm run build` type-checks and builds into `dist/`, and `npm run lint` runs ESLint. The other
scripts in `package.json` redraw generated images (icons, link previews, the poster), check the
build in every language and theme, and build the GitHub profile README. They drive Chromium
through Playwright, so run `npx playwright install chromium` once before using them.

## Where things live

```text
src/                        the site
src/data/profile.ts         every fact and every word on the site, in all five languages
forward-looking-guidance/   the paper's project page, a separate entry point in plain TypeScript
public/                     static files copied into the build as they are
scripts/                    image generators, build checks and the GitHub profile builder
docs/                       design and working rules
```

## Making changes

- Content goes in `src/data/profile.ts` and nowhere else. Every text has an entry for each of the
  five languages, and TypeScript points out any that are missing.
- Colours, sizes and timings come from the design tokens in `src/styles/tokens.css`.
- The project page keeps its own text and numbers in `forward-looking-guidance/` and is written in
  English only.
- The detailed rules, and the checks to run after a change, live in
  [docs/DESIGN.md](docs/DESIGN.md) and [docs/CONTRIBUTING.md](docs/CONTRIBUTING.md) (in Korean).
  This README stays an overview, so specifics belong there.

## GitHub profile README

The profile README lives in the [jumincho/jumincho](https://github.com/jumincho/jumincho)
repository and is generated from this one, so the profile and the site always say the same thing.
With that repository cloned next to this one, run `npm run github-profile`, then commit and push
there. Its READMEs and images are never edited by hand. The generator also sets up the small
daily workflow there that keeps the age current.

## Deployment

Every push to `main` builds the site and publishes it to GitHub Pages through GitHub Actions
([.github/workflows/deploy.yml](.github/workflows/deploy.yml)).

## Credits

The December 2026 rewrite of these READMEs was done by Claude in Claude Duet, using the
[Claude Duet promotional credit (December offer)](https://support.claude.com/en/articles/18709048-claude-duet-promotional-credit-december-offer).
