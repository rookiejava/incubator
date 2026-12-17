# incubator

[English](README.md) | [한국어](README.ko.md)

> 작은 실험, 딥리서치, 데일리 브리핑을 자유롭게 쌓아 두는 개인 인큐베이터 공간

**웹 뷰어 (GitHub Pages):** <https://rookiejava.github.io/incubator/>

## 영역

| 폴더 | 역할 |
| --- | --- |
| [`briefings/`](briefings/) | 매일 아침 생성형 UI 동향 등 데일리 브리핑. `briefings/<주제>/YYYY/MM/YYYY-MM-DD.md`(한국어)로 쌓고 영어 번역을 같은 위치에 `YYYY-MM-DD.en.md`로 둡니다. 날짜별 목록은 [`briefings/index.json`](briefings/index.json)이 관리합니다. |
| [`research/`](research/) | 주제별 딥리서치 노트 |
| [`experiments/`](experiments/) | 토이 프로젝트와 작은 실험 |

## 최근 브리핑 — 생성형 UI 동향

| 날짜 | 제목 | 웹 뷰어 | 원문 |
| --- | --- | --- | --- |
| 2026-12-18 (금) | 2026-12-18 (금) 생성형 UI 동향 | [보기](https://rookiejava.github.io/incubator/#briefings/2026-12-18) | [한국어](briefings/generative-ui/2026/12/2026-12-18.md) · [English](briefings/generative-ui/2026/12/2026-12-18.en.md) |
| 2026-12-17 (목) | 2026-12-17 (목) 생성형 UI 동향 | [보기](https://rookiejava.github.io/incubator/#briefings/2026-12-17) | [한국어](briefings/generative-ui/2026/12/2026-12-17.md) · [English](briefings/generative-ui/2026/12/2026-12-17.en.md) |
| 2026-12-16 (수) | 2026-12-16 (수) 생성형 UI 동향 | [보기](https://rookiejava.github.io/incubator/#briefings/2026-12-16) | [한국어](briefings/generative-ui/2026/12/2026-12-16.md) · [English](briefings/generative-ui/2026/12/2026-12-16.en.md) |
| 2026-12-15 (화) | 2026-12-15 (화) 생성형 UI 동향 | [보기](https://rookiejava.github.io/incubator/#briefings/2026-12-15) | [한국어](briefings/generative-ui/2026/12/2026-12-15.md) · [English](briefings/generative-ui/2026/12/2026-12-15.en.md) |
| 2026-12-14 (월) | 2026-12-14 (월) 생성형 UI 동향 | [보기](https://rookiejava.github.io/incubator/#briefings/2026-12-14) | [한국어](briefings/generative-ui/2026/12/2026-12-14.md) · [English](briefings/generative-ui/2026/12/2026-12-14.en.md) |

## GitHub Pages 뷰어

<https://rookiejava.github.io/incubator/> 에서 날짜별 브리핑을 읽을 수 있습니다. 외부 라이브러리 없이 순수 HTML/CSS/JS로 동작하며, 다크/라이트 테마를 자동으로 맞추거나 우측 상단 버튼으로 바꿀 수 있고, **KO | EN** 토글 버튼으로 한국어·영어를 즉시 전환할 수 있습니다(처음 언어는 저장된 값 또는 `navigator.language` 기준).

- `briefings/index.json` — 날짜(최신순)와 `ko` / `en` 각각의 `weekday`, `title`, `categoryLabel`, `path`, `summary`
- `index.html` — `briefings/index.json`을 읽어 브리핑 목록을 그리고, 고른 날짜의 마크다운(또는 Research / Experiments 안내)을 렌더링하는 뷰어
- 상단 탭: **Briefings** / **Research** / **Experiments**
- 각 폴더에 `README.md`(English)와 `README.ko.md`(한국어)가 함께 있습니다

## 새 브리핑 추가하기

1. `briefings/generative-ui/YYYY/MM/YYYY-MM-DD.md` (한국어, 맨 위 `# YYYY-MM-DD (요일) 생성형 UI 동향`)와 같은 위치의 영어 번역 `YYYY-MM-DD.en.md` (`# YYYY-MM-DD (Day) Generative UI Briefing`)를 추가합니다.
2. `briefings/index.json`의 `items` 맨 앞에 `date`, `category`, `ko`(`weekday`, `title`, `categoryLabel`, `path`, `summary`), `en`(같은 필드의 영어 값)을 담은 항목을 추가합니다.
3. 위 "최근 브리핑" 표를 갱신하고 `main` 브랜치에 커밋·푸시합니다.
