# incubator

[English](README.md) | [한국어](README.ko.md)

> A personal incubator for freely collecting small experiments, deep research, and daily briefings

**Web viewer (GitHub Pages):** <https://rookiejava.github.io/incubator/>

## Areas

| Folder | Role |
| --- | --- |
| [`briefings/`](briefings/) | Daily briefings on two tracks: **Generative UI** [`briefings/generative-ui/`](briefings/generative-ui/) (`category: "generative-ui"`) and **AI OS & Autonomous/Proactive Agents** [`briefings/agentic-ai/`](briefings/agentic-ai/) (`category: "agentic-ai"`). Stored as `briefings/<track>/YYYY/MM/YYYY-MM-DD.md` (Korean) with English translations alongside as `YYYY-MM-DD.en.md`; [`briefings/index.json`](briefings/index.json) manages the list by date and `category`. |
| [`research/`](research/) | Deep-research notes by topic |
| [`experiments/`](experiments/) | Toy projects and small experiments |

## Latest briefings

### Generative UI — `category: "generative-ui"`

| Date | Title | Viewer | Original |
| --- | --- | --- | --- |
| 2026-12-25 (Fri) | 2026-12-25 (Fri) Generative UI Briefing | [Open](https://rookiejava.github.io/incubator/#briefings/generative-ui/2026-12-25) | [English](briefings/generative-ui/2026/12/2026-12-25.en.md) · [한국어](briefings/generative-ui/2026/12/2026-12-25.md) |
| 2026-12-24 (Thu) | 2026-12-24 (Thu) Generative UI Briefing | [Open](https://rookiejava.github.io/incubator/#briefings/generative-ui/2026-12-24) | [English](briefings/generative-ui/2026/12/2026-12-24.en.md) · [한국어](briefings/generative-ui/2026/12/2026-12-24.md) |
| 2026-12-23 (Wed) | 2026-12-23 (Wed) Generative UI Briefing | [Open](https://rookiejava.github.io/incubator/#briefings/generative-ui/2026-12-23) | [English](briefings/generative-ui/2026/12/2026-12-23.en.md) · [한국어](briefings/generative-ui/2026/12/2026-12-23.md) |
| 2026-12-22 (Tue) | 2026-12-22 (Tue) Generative UI Briefing | [Open](https://rookiejava.github.io/incubator/#briefings/generative-ui/2026-12-22) | [English](briefings/generative-ui/2026/12/2026-12-22.en.md) · [한국어](briefings/generative-ui/2026/12/2026-12-22.md) |
| 2026-12-21 (Mon) | 2026-12-21 (Mon) Generative UI Briefing | [Open](https://rookiejava.github.io/incubator/#briefings/generative-ui/2026-12-21) | [English](briefings/generative-ui/2026/12/2026-12-21.en.md) · [한국어](briefings/generative-ui/2026/12/2026-12-21.md) |

### AI OS & Autonomous/Proactive Agents — `category: "agentic-ai"`

| Date | Title | Viewer | Original |
| --- | --- | --- | --- |
| 2026-12-25 (Fri) | 2026-12-25 (Fri) AI OS & Agents Briefing | [Open](https://rookiejava.github.io/incubator/#briefings/agentic-ai/2026-12-25) | [English](briefings/agentic-ai/2026/12/2026-12-25.en.md) · [한국어](briefings/agentic-ai/2026/12/2026-12-25.md) |
| 2026-12-24 (Thu) | 2026-12-24 (Thu) AI OS & Agents Briefing | [Open](https://rookiejava.github.io/incubator/#briefings/agentic-ai/2026-12-24) | [English](briefings/agentic-ai/2026/12/2026-12-24.en.md) · [한국어](briefings/agentic-ai/2026/12/2026-12-24.md) |
| 2026-12-23 (Wed) | 2026-12-23 (Wed) AI OS & Agents Briefing | [Open](https://rookiejava.github.io/incubator/#briefings/agentic-ai/2026-12-23) | [English](briefings/agentic-ai/2026/12/2026-12-23.en.md) · [한국어](briefings/agentic-ai/2026/12/2026-12-23.md) |
| 2026-12-22 (Tue) | 2026-12-22 (Tue) AI OS & Agents Briefing | [Open](https://rookiejava.github.io/incubator/#briefings/agentic-ai/2026-12-22) | [English](briefings/agentic-ai/2026/12/2026-12-22.en.md) · [한국어](briefings/agentic-ai/2026/12/2026-12-22.md) |
| 2026-12-21 (Mon) | 2026-12-21 (Mon) AI OS & Agents Briefing | [Open](https://rookiejava.github.io/incubator/#briefings/agentic-ai/2026-12-21) | [English](briefings/agentic-ai/2026/12/2026-12-21.en.md) · [한국어](briefings/agentic-ai/2026/12/2026-12-21.md) |

## GitHub Pages viewer

Read briefings by date at <https://rookiejava.github.io/incubator/>. It runs on plain HTML/CSS/JS with no external libraries, follows the dark/light theme automatically or switches it with the top-right button, and supports Korean and English through the **KO | EN** toggle (the first language is taken from the saved choice or `navigator.language`).

- **Category filter** at the top of the briefing list: **All** / **Generative UI** (`category: "generative-ui"`) / **AI OS & Agents** (`category: "agentic-ai"`). Each briefing card in the list carries its category badge, and the open briefing shows a matching category chip above the title. A category with no briefings yet shows that track's guide (`briefings/<category>/README`) instead.
- `briefings/index.json` — newest-first list with `date`, `category`, and `ko` / `en` entries (`weekday`, `title`, `categoryLabel`, `path`, `summary`)
- `index.html` — reads `briefings/index.json`, draws the filtered briefing list, and renders the selected date's Markdown (or the folder guide for Research / Experiments). Briefing links are `#briefings/<category>/<date>` (e.g. `#briefings/generative-ui/2026-12-18`); older date-only links such as `#briefings/2026-12-18` still resolve.
- Top tabs: **Briefings** / **Research** / **Experiments**
- Each folder has `README.md` (English) and `README.ko.md` (한국어)

## Adding a new briefing

1. Pick the track's folder — `generative-ui` or `agentic-ai` — and add `briefings/<track>/YYYY/MM/YYYY-MM-DD.md` (Korean) plus its English translation `YYYY-MM-DD.en.md` in the same folder. Headings follow the track, e.g. `# YYYY-MM-DD (요일) 생성형 UI 동향` / `# YYYY-MM-DD (Day) Generative UI Briefing`, or `# YYYY-MM-DD (요일) AI OS·에이전트 동향` / `# YYYY-MM-DD (Day) AI OS & Agents Briefing`.
2. Add an entry at the top of `briefings/index.json` with `date`, `category` (`generative-ui` or `agentic-ai`), `ko` (`weekday`, `title`, `categoryLabel`, `path`, `summary`), and `en` (the same fields with English weekday, title, category label, path, and summary). Both tracks can have an entry for the same date; the viewer keeps them apart by category.
3. Update the matching track's table under **Latest briefings** above and commit/push to `main`.
