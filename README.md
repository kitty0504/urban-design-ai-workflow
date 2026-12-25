# Urban Design AI Workflow

Two small prototypes built with conversational AI coding ("vibe coding") from daily practice in an urban design institute:

1. **Urban design Skills** — reusable Markdown workflow instructions for an AI assistant, covering site research and concept derivation.
2. **Urban design competition dashboard** — a single-file browser tool for planning tasks, schedules and team roles.

Both are early-stage working tools rather than finished software. The Skills support the thinking of a designer; they do not replace design judgement.

---

## Contents

| Path | What it is |
|------|------------|
| `skill/urban-site-analysis.SKILL.md` | Skill 1 — site and background research. Reads the project brief, searches for multi-scale context, studies the site (history, culture, ecology, transport, industry, population, built environment), benchmarks cases, and outputs a structured site analysis report with SWOT and a "uniqueness anchor". |
| `skill/urban-concept-derivation.SKILL.md` | Skill 2 — concept derivation. Given the site analysis, works through eight derivation paths, produces 2–3 differentiated concepts per path (16–24 in total), checks each concept's derivation chain, and compiles a comparison matrix. |
| `skill/methodology/城市设计概念生成方法论_基于35个国内竞赛方案的研究.md` | Research note behind Skill 2 — a review of 35 domestic urban design competition schemes (2018–2026), seven concept-generation directions and the key decision points. |
| `skill/methodology/城市设计概念诞生推导方法论.md` | Earlier research note — 70+ competition cases, ten derivation paths and a five-step derivation chain. |
| `index.html` | Urban design competition planning dashboard (v6). Open directly in a browser. |

## How the Skills fit together

```
Brief & existing materials
        │
        ▼
[Skill 1] urban-site-analysis ──► structured site report (facts, case studies, SWOT, uniqueness anchor)
        │
        ▼
[Skill 2] urban-concept-derivation ──► 8 paths × 2–3 concepts = 16–24 candidate concepts
                                       + derivation-chain check + comparison matrix
```

The Skills are plain Markdown files with YAML front matter (`name`, `description`, `triggers`), following the SKILL.md convention used by AI assistants such as WorkBuddy / Claude. To use them, place the files in the assistant's skills directory, or simply paste the relevant one into a conversation as working instructions.

## Dashboard (`index.html`)

A self-contained HTML/CSS/JS page (no build step):

- Project basics: name, deadline, location, site area, description; countdown and progress
- Work breakdown into editable sections (default: 前期调研与分析 → 概念方案设计 → 方案深化设计 → 中期汇报与方案调整 → 成果制作与排版 → 最终提交与准备)
- Gantt chart: create tasks by dragging on the timeline, move/resize bars, parallel tracks, task status and priority
- Team panel: multiple companies/teams, roles (项目主管 / 项目经理 / 项目主创 / 设计师), drag a person onto a task to assign
- Multiple "看图节点" milestones, draggable on the timeline
- Data is saved in the browser (`localStorage`); reset button clears it
- Export: timeline to PNG (html2canvas), task list to Excel (SheetJS), standard plan template import
- Light/dark theme

Note: PNG and Excel export load two JavaScript libraries from a CDN, so those two buttons need an internet connection. Everything else works offline.

## Limitations

- The Skills are structured prompts, not trained models. Their output depends on the material provided and should be reviewed by a designer.
- The dashboard stores data only in the local browser; it is single-user and has no server or multi-user sync.
- Neither tool has automated tests or formal evaluation metrics yet. Building proper evaluation is part of what I hope to learn.

## Author

Qin Wenqian · 2026
