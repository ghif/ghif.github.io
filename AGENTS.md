# Project agent memory

This file is the project's committed home for project-intrinsic agent knowledge: build, test, release, architecture, and sharp-edge notes that should travel with the code.

## Quarto Website Architecture
- Configuration: `_quarto.yml` (website type, MathJax 3 with AMS tags, Dracula code highlighting, dark mode).
- Theme styling: `custom-dark.scss` layered on top of Bootstrap `cyborg`.
- Pages: `index.qmd` (listing with categories/search), `about.qmd` (profile with Jolla template), `archive.qmd` (table listing).
- Posts: `posts/<date>-<slug>/index.qmd`. Each post maintains backwards-compatible URL redirection via `aliases: ["/<slug>/"]`.
- Deployment: GitHub Pages via `.github/workflows/publish.yml` on push to `main`.
- Build & Validation: `quarto render` (must build cleanly to `_site/`). Local preview via `quarto preview`.
- Activity logging: `Journal/<date_time>_<title>.md` (ignored in `.gitignore`).
- Notion migration: use `scripts/migrate-notion.sh <export-directory> <target-post-directory> [category ...]`; imported articles are visible by default. Pass `--draft` only when deliberately keeping an import hidden.

## Blog Writing & Visual Style
- **Voice & pacing**: Write in a cohesive tech-blog style—keep full technical depth (equations, benchmarks, code), keep the intro to the headline takeaway instead of a wall of numbers, and minimize `"I"` by using passive or subject-focused phrasing for procedural/benchmark steps (reserving `"I"` for authorial framing/decisions; do not mix `"I"` and `"we"`).
- **Prose over listicle/AI patterns**: Use 2–4 sentence narrative paragraphs instead of long analytical bullet lists; avoid meta-narration, transition filler (`"Moreover,"`, `"Taken together..."`), and recap endings—close on concrete open gaps or next steps.
- **Concept over codebase**: When explaining implementation or conversion strategies, omit internal source file names (`.py`, `src/...`) and internal artifact/CLI paths; use self-contained code snippets.
- **Figures & tables**: Number `Figure 1..N` and `Table 1..N` sequentially, cite every figure in its explanatory paragraph, and avoid tables that duplicate a figure.
- **Dark-mode Mermaid diagrams**: Style `{mermaid}` blocks for `#0a0c10` (`custom-dark.scss`) with `theme: 'base'`, `darkMode: true`, `lineColor: '#8b949e'`, `edgeLabelBackground: '#161b22'`, dark-surface node fills, and explicit subgraph `style` rules.

## Maintaining this file

Keep this file for knowledge useful to almost every future agent session in this project.
Do not repeat what the codebase already shows; point to the authoritative file or command instead.
Prefer rewriting or pruning existing entries over appending new ones.
When updating this file, preserve this bar for all agents and keep entries concise.
