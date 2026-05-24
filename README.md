# AI/ML Learning Plan — Zero to Production

> A single-file, offline-capable, interactive learning companion for going from absolute beginner to production AI/ML engineer. No account. No server. No tracking. Just open it and start.

---

## What it is

A self-contained HTML file (~128 KB) that works as a full-featured study tool. Every feature saves locally in your browser — progress, notes, bookmarks, streak, and study time persist across sessions automatically.

The curriculum is project-based: every concept is paired with real code you'll ship, and every phase links to hand-picked resources (videos, books, papers, blogs, courses, repos) — not a generic reading list, but the specific things that the field's best engineers actually recommend.

---

## How to use it

1. Goto https://claude.ai/public/artifacts/6a485d50-1342-48cd-abb4-c1915dd93239
2. Start checking off topics — everything auto-saves

No installation. No internet required after the fonts load. No accounts.

---

## Curriculum overview

7 phases, 9–12 months, 10–15 hours per week.

| Phase | Title | Duration | Level |
|-------|-------|----------|-------|
| 00 | Python + Math for ML | 4–6 weeks | Beginner |
| 01 | Classical Machine Learning | 6–8 weeks | Beginner |
| 02 | Deep Learning Foundations | 8–10 weeks | Intermediate |
| 03 | Transformers & Modern NLP | 6–8 weeks | Intermediate |
| 04 | LLMs & Generative AI | 6–8 weeks | Advanced |
| 05 | AI Agents & Modern Systems | 6–8 weeks | Advanced |
| 06 | MLOps & Production Deployment | 4–6 weeks | Advanced |

Each phase includes:
- **Topics to master** — checkable list of specific concepts and skills
- **Projects to ship** — 3–4 real projects per phase with difficulty tags
- **Curated resources** — 10–14 items per phase across videos, books, papers, blogs, courses, and repos, each marked Free/Paid and Essential where applicable
- **Tools & stack** — the specific libraries and platforms you'll use
- **Your notes** — a personal scratchpad that saves as you type

---

## Features

### Progress tracking
- Check off topics and projects individually
- Per-phase completion percentage updates in real time
- Global progress bar in the header
- All progress persists in `localStorage` — closing the tab loses nothing

### Dashboard (live stats)
| Metric | Description |
|--------|-------------|
| 🔥 Streak | Consecutive days you've marked something complete |
| ⏱ Study time | Total minutes tracked via the Pomodoro timer |
| ✓ Completed | Items done out of total across all phases |
| 🎯 ETA | Estimated finish date based on your actual pace |
| ⭐ Bookmarks | Topics and projects you've starred |

### Pomodoro timer
- Floating button (bottom-right) opens a 25-min focus / 5-min break timer
- Live countdown shows in the FAB and the browser tab title
- Completed sessions accumulate into your total study time
- Sessions-today counter resets at midnight

### Universal search
- Open with `⌘K` / `Ctrl+K` or press `/` anywhere on the page
- Searches across phase titles, topics, projects, resources, and glossary terms simultaneously
- Click any result to jump directly to it (phases expand, items highlight)

### Bookmarks
- Star any topic or project with the ★ button
- All starred items appear in the Bookmarks section in reverse-chronological order
- Click any bookmark card to jump back to it in its phase

### Notes
- Each phase has its own freeform textarea
- Saves automatically 400ms after you stop typing
- Character count shown as a save indicator

### Glossary
- 46 AI/ML terms with concise, practitioner-level definitions
- Live search filter — type to narrow results instantly
- Covers everything from Backpropagation to Zero-shot, LoRA to MoE, RAG to MCP

### Communities & Voices
- 24 curated links across Discord servers, subreddits, newsletters, podcasts, forums, and paper trackers
- Direct links, no redirects

### Career & Portfolio guide
- Three career paths (Research Engineer, Applied ML Engineer, AI Product Engineer) with skill requirements and salary ranges
- 18 actionable portfolio-building steps
- Interview prep resources
- Job board recommendations

### Dark mode
- Toggle with 🌙/☀ in the header
- Fully designed dark palette (not just CSS invert)
- Theme preference saves and restores automatically

### Export / Import
- **Export**: downloads your entire state as a dated JSON file (`ai-ml-progress-YYYY-MM-DD.json`)
- **Import**: restores state from any previously exported JSON — use this to sync across devices or back up your progress
- Access both from the ⚙ menu in the header

### Keyboard shortcuts

| Shortcut | Action |
|----------|--------|
| `⌘K` / `Ctrl+K` | Open search |
| `/` | Open search (when not in a text field) |
| `Esc` | Close any open modal |

### Filtering
Filter the roadmap by level using the pill buttons: **All**, **Beginner**, **Intermediate**, **Advanced**.

### Print / PDF
The ⚙ menu includes a Print option that expands all phases before printing, giving you a complete reference document. Use your browser's "Save as PDF" to archive it.

---

## Resources included (sample)

The plan links directly to real, specific resources — not just "check YouTube." A sample:

**Videos**
- Andrej Karpathy — Neural Networks: Zero to Hero
- Andrej Karpathy — Let's build GPT from scratch
- 3Blue1Brown — Essence of Linear Algebra / Calculus / Neural Networks
- fast.ai — Practical Deep Learning for Coders
- StatQuest — ML & Statistics playlists

**Books**
- Mathematics for Machine Learning — Deisenroth et al. (free PDF)
- Hands-On Machine Learning — Aurélien Géron
- Deep Learning — Goodfellow, Bengio, Courville (free online)
- Designing Machine Learning Systems — Chip Huyen
- Build a Large Language Model From Scratch — Sebastian Raschka

**Papers**
- Attention Is All You Need — Vaswani et al. 2017
- BERT — Devlin et al. 2018
- GPT-3 — Brown et al. 2020
- LoRA — Hu et al. 2021
- InstructGPT — Ouyang et al. 2022
- DPO — Rafailov et al. 2023
- ReAct — Yao et al. 2022
- Reflexion — Shinn et al. 2023

**Blogs**
- Lilian Weng's blog (lilianweng.github.io)
- Jay Alammar — The Illustrated Transformer
- Eugene Yan (eugeneyan.com)
- Hamel Husain (hamel.dev)
- Chip Huyen (huyenchip.com)

**Repos**
- karpathy/nanoGPT
- unslothai/unsloth
- huggingface/smolagents
- All-Hands-AI/OpenHands

---

## Design

- **Font stack**: Bricolage Grotesque (headings), Plus Jakarta Sans (body), JetBrains Mono (code/labels)
- **Theme**: Warm cream base (`#F5F2EA`) with sharp 2px borders and offset box shadows — readable, high-contrast, non-generic
- **Dark mode**: Deep charcoal (`#0E0D0B`) with adjusted accent colors tuned for dark backgrounds
- **Mobile-first responsive** across four breakpoints (1000px, 900px, 768px, 480px)
- Touch targets sized for thumbs (22px+ checkboxes on mobile)
- Horizontally scrollable filter bar on narrow screens
- Print stylesheet baked in

---

## Technical notes

| Detail | Value |
|--------|-------|
| File size | ~128 KB (single file) |
| Dependencies | Google Fonts (loaded from CDN; graceful fallback) |
| Storage | `localStorage` under key `ai-ml-plan-v2` |
| Browser support | All modern browsers (Chrome 90+, Firefox 90+, Safari 14+, Edge 90+) |
| Framework | Vanilla HTML/CSS/JS — zero runtime dependencies |
| Offline | Fully functional offline after first load (fonts may fall back) |

---

## Curriculum philosophy

**Project-based, not lecture-based.** Most people quit ML courses because they're all consumption and no production. This plan forces you to ship something in every phase. The projects are real — not toy examples, but things you can put on GitHub.

**Resources are specific, not general.** "Check YouTube" is useless advice. Every resource linked here is the specific video/chapter/paper that actually teaches the concept. Resources are marked Essential where the community broadly agrees they're the best starting point.

**Build first, theory second.** The curriculum is sequenced so you're always building before you fully understand the math. When you hit a wall, the math makes sense. This is how Jeremy Howard's fast.ai teaches, and it works.

**The capstone is the resume.** The final deliverable isn't a certificate — it's one end-to-end project that demonstrates the full stack. Six ideas are suggested; the best one is the one you care about enough to finish.

---

## Designed & built by

Created as a companion study tool for serious AI/ML learners. Built with [Claude](https://claude.ai).

---

*Happy learning 😄📚*
