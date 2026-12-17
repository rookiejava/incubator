# incubator

[English](README.md) | [한국어](README.ko.md)

> A personal incubator for freely collecting small experiments, deep research, and daily briefings

**Web viewer (GitHub Pages):** <https://rookiejava.github.io/incubator/>

## Areas

| Folder | Role |
| --- | --- |
| [`briefings/`](briefings/) | Daily briefings such as the morning Generative UI briefing. Stored as `briefings/<topic>/YYYY/MM/YYYY-MM-DD.md` (Korean) with English translations alongside as `YYYY-MM-DD.en.md`; [`briefings/index.json`](briefings/index.json) manages the list by date. |
| [`research/`](research/) | Deep-research notes by topic |
| [`experiments/`](experiments/) | Toy projects and small experiments |

## Latest briefings — Generative UI

| Date | Title | Viewer | Original |
| --- | --- | --- | --- |
| 2026-12-18 (Fri) | 2026-12-18 (Fri) Generative UI Briefing | [Open](https://rookiejava.github.io/incubator/#briefings/2026-12-18) | [English](briefings/generative-ui/2026/12/2026-12-18.en.md) · [한국어](briefings/generative-ui/2026/12/2026-12-18.md) |
| 2026-12-17 (Thu) | 2026-12-17 (Thu) Generative UI Briefing | [Open](https://rookiejava.github.io/incubator/#briefings/2026-12-17) | [English](briefings/generative-ui/2026/12/2026-12-17.en.md) · [한국어](briefings/generative-ui/2026/12/2026-12-17.md) |
| 2026-12-16 (Wed) | 2026-12-16 (Wed) Generative UI Briefing | [Open](https://rookiejava.github.io/incubator/#briefings/2026-12-16) | [English](briefings/generative-ui/2026/12/2026-12-16.en.md) · [한국어](briefings/generative-ui/2026/12/2026-12-16.md) |
| 2026-12-15 (Tue) | 2026-12-15 (Tue) Generative UI Briefing | [Open](https://rookiejava.github.io/incubator/#briefings/2026-12-15) | [English](briefings/generative-ui/2026/12/2026-12-15.en.md) · [한국어](briefings/generative-ui/2026/12/2026-12-15.md) |
| 2026-12-14 (Mon) | 2026-12-14 (Mon) Generative UI Briefing | [Open](https://rookiejava.github.io/incubator/#briefings/2026-12-14) | [English](briefings/generative-ui/2026/12/2026-12-14.en.md) · [한국어](briefings/generative-ui/2026/12/2026-12-14.md) |

## GitHub Pages viewer

Read briefings by date at <https://rookiejava.github.io/incubator/>. It runs on plain HTML/CSS/JS with no external libraries, follows the dark/light theme automatically or switches it with the top-right button, and supports Korean and English through the **KO | EN** toggle (the first language is taken from the saved choice or `navigator.language`).

- `briefings/index.json` — newest-first list with `date`, `category`, and `ko` / `en` entries (`weekday`, `title`, `categoryLabel`, `path`, `summary`)
- `index.html` — reads `briefings/index.json`, draws the briefing list, and renders the selected date's Markdown (or the folder guide for Research / Experiments)
- Top tabs: **Briefings** / **Research** / **Experiments**
- Each folder has `README.md` (English) and `README.ko.md` (한국어)

## Adding a new briefing

1. Add `briefings/generative-ui/YYYY/MM/YYYY-MM-DD.md` (Korean, starting with `# YYYY-MM-DD (요일) 생성형 UI 동향`) and its English translation `YYYY-MM-DD.en.md` (`# YYYY-MM-DD (Day) Generative UI Briefing`).
2. Add an entry at the top of `briefings/index.json` with `date`, `category`, `ko` (`weekday`, `title`, `categoryLabel`, `path`, `summary`), and `en` (the same fields with English weekday, title, category label, path, and summary).
3. Update the "Latest briefings" table above and commit/push to `main`.
