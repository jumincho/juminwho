<div align="center">

<img src="public/favicon.svg" width="88" alt="사이트 마스코트 몽글이" />

# JUMIN WHO?

전북대학교 컴퓨터공학 박사과정생이자 AI 연구자인 조주민의 한 페이지 개인 사이트입니다.

### [jumincho.github.io/juminwho](https://jumincho.github.io/juminwho/?lang=ko)

[English](README.md) | **한국어** | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-HK.md) | [日本語](README.ja.md)

</div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/preview-dark.jpg" />
  <img src="docs/preview-light.jpg" alt="첫 화면: 크림색 배경 위의 이름과 정보 카드, 그 옆에 벚꽃 아래에서 찍은 사진과 복숭아 마스코트" />
</picture>

## 사이트에 담긴 것

- **조주민 소개.** 프로필, 논문, 경력, 학력, 수상을 한 페이지에 담았습니다.
- **소소한 재미.** "JUMIN WHO?"로 바뀌는 이름, 실시간 나이 카운터, 지금 주민이 무엇을 하고 있을지
  짐작해 보여 주는 시계 카드, 그리고 복숭아 모찌 마스코트 몽글이가 있습니다.
- **다섯 가지 언어.** English, 한국어, 简体中文, 繁體中文, 日本語를 헤더에서 고르거나 `?lang=ko` 같은
  링크로 바로 열 수 있습니다.
- **포근하고 차분하게.** 라이트와 다크 테마, 모션 줄이기를 켠 방문자에게는 멈춰 있는 느린 파스텔 모션,
  스크린 리더와 키보드 사용에 대한 배려를 갖췄습니다.
- **논문 프로젝트 페이지.** CIKM 2026 논문 *Forward-Looking Guidance for Iterative RAG in Multi-Hop
  Question Answering*을 소개하는 페이지가
  [/forward-looking-guidance/](https://jumincho.github.io/juminwho/forward-looking-guidance/)에 있습니다.
- **같은 모습의 GitHub 프로필.** [github.com/jumincho](https://github.com/jumincho)의 README도 같은
  콘텐츠와 디자인으로 만듭니다.

## 시작하기

사이트는 Vite, React, TypeScript로 만들었고 백엔드는 없습니다. Node.js는 `package.json`의 `engines`에
적힌 범위의 버전이 필요합니다.

```bash
npm ci
npm run dev
```

`npm run build`는 타입을 확인한 뒤 `dist/`에 빌드하고, `npm run lint`는 ESLint를 실행합니다.
`package.json`의 나머지 스크립트는 생성 이미지(아이콘, 링크 미리보기, 포스터)를 다시 그리고, 모든 언어와
테마에서 빌드를 확인하고, GitHub 프로필 README를 만듭니다. 이 스크립트들은 Playwright로 Chromium을 쓰므로,
처음 한 번 `npx playwright install chromium`을 실행해 둡니다.

## 어디에 무엇이 있나

```text
src/                        사이트
src/data/profile.ts         사이트의 모든 사실과 문구(다섯 언어 모두)
forward-looking-guidance/   논문 프로젝트 페이지(React 없이 TypeScript로 만든 별도 진입점)
public/                     빌드에 그대로 복사되는 정적 파일
scripts/                    이미지 생성, 빌드 확인, GitHub 프로필 생성 도구
docs/                       디자인 규칙과 작업 규칙
```

## 고칠 때

- 콘텐츠는 `src/data/profile.ts`에만 둡니다. 모든 문구에는 다섯 언어가 모두 있어야 하고, 빠진 언어가
  있으면 TypeScript가 알려 줍니다.
- 색, 크기, 시간 값은 `src/styles/tokens.css`의 디자인 토큰에서 가져옵니다.
- 프로젝트 페이지는 본문과 숫자를 `forward-looking-guidance/` 안에 따로 두고, 영어로만 씁니다.
- 자세한 규칙과 고친 뒤에 할 확인은 [docs/DESIGN.md](docs/DESIGN.md)와
  [docs/CONTRIBUTING.md](docs/CONTRIBUTING.md)에 있습니다. 이 README는 개요만 담고, 세부 사항은 그 문서들에
  둡니다.

## GitHub 프로필 README

프로필 README는 [jumincho/jumincho](https://github.com/jumincho/jumincho) 저장소에 있고, 이 저장소에서
만듭니다. 그래서 프로필과 사이트는 언제나 같은 내용을 말합니다. 그 저장소를 이 저장소 옆에 clone한 뒤
`npm run github-profile`을 실행하고, 그 저장소에서 커밋하고 push합니다. 그 저장소의 README와 이미지는 직접
고치지 않습니다. 나이를 매일 갱신하는 작은 워크플로도 이 생성기가 그 저장소에 만들어 둡니다.

## 배포

`main`에 push할 때마다 GitHub Actions가 사이트를 빌드해 GitHub Pages에 올립니다
([.github/workflows/deploy.yml](.github/workflows/deploy.yml)).

## 크레딧

이 README들의 2026년 12월 재작성은 Claude가 Claude Duet에서 작업했으며,
[Claude Duet promotional credit (December offer)](https://support.claude.com/en/articles/18709048-claude-duet-promotional-credit-december-offer)를 사용했습니다.
