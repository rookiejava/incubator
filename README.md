# incubator

> 작은 실험, 딥리서치, 데일리 브리핑을 자유롭게 쌓아 두는 개인 인큐베이터 공간

**웹 뷰어 (GitHub Pages):** <https://rookiejava.github.io/incubator/>

## 영역

| 폴더 | 역할 |
| --- | --- |
| [`briefings/`](briefings/) | 매일 아침 생성형 UI 동향 등 데일리 브리핑. `briefings/<주제>/YYYY/MM/YYYY-MM-DD.md`로 쌓고, [`briefings/index.json`](briefings/index.json)이 날짜별 목록을 관리합니다. |
| [`research/`](research/) | 주제별 딥리서치 노트 |
| [`experiments/`](experiments/) | 토이 프로젝트와 작은 실험 |

## 최근 브리핑 — 생성형 UI 동향

| 날짜 | 제목 | 웹 뷰어 | 원문 |
| --- | --- | --- | --- |
| 2026-12-16 (수) | 2026-12-16 (수) 생성형 UI 동향 | [보기](https://rookiejava.github.io/incubator/#briefings/2026-12-16) | [Markdown](briefings/generative-ui/2026/12/2026-12-16.md) |
| 2026-12-15 (화) | 2026-12-15 (화) 생성형 UI 동향 | [보기](https://rookiejava.github.io/incubator/#briefings/2026-12-15) | [Markdown](briefings/generative-ui/2026/12/2026-12-15.md) |
| 2026-12-14 (월) | 2026-12-14 (월) 생성형 UI 동향 | [보기](https://rookiejava.github.io/incubator/#briefings/2026-12-14) | [Markdown](briefings/generative-ui/2026/12/2026-12-14.md) |

## GitHub Pages 뷰어

<https://rookiejava.github.io/incubator/> 에서 날짜별 브리핑을 읽을 수 있습니다. 외부 라이브러리 없이 순수 HTML/CSS/JS로 동작하며, 다크/라이트 테마를 자동으로 맞추거나 우측 상단 버튼으로 바꿀 수 있습니다.

- `briefings/index.json` — 날짜(최신순), 제목, 경로, 한줄 요약 목록
- `index.html` — `briefings/index.json`을 읽어 브리핑 목록을 그리고, 고른 날짜의 마크다운을 렌더링하는 뷰어
- 상단 탭: **Briefings** / **Research** / **Experiments**

## 새 브리핑 추가하기

1. `briefings/generative-ui/YYYY/MM/YYYY-MM-DD.md` 파일을 추가합니다. (맨 위에 `# YYYY-MM-DD (요일) 생성형 UI 동향` 제목)
2. `briefings/index.json`의 `items` 맨 앞에 같은 날짜의 항목을 추가합니다. (`date`, `weekday`, `title`, `category`, `categoryLabel`, `path`, `summary`)
3. 위 "최근 브리핑" 표를 갱신하고 `main` 브랜치에 커밋·푸시합니다.
