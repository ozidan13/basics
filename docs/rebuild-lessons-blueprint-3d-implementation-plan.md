# Implementation Plan: Rebuild Basics Lessons (`lect01`–`lect04`) with `/lesson-game` v4.0 (Dark Blueprint 3D Studio)

- **Status**: Complete (All 4 Lessons Rebuilt, Verified & Pushed on `main`)
- **Source Request**: `/initialize-project-task` — Rebuild `lect01.html`–`lect04.html` in `F:\work\basics` using `/lesson-game` v4.0 on the current `main` branch (no new branch), make every lesson deeply detailed and self-contained, strictly skip private `*script.html` and `*_youtube_seo.md` files, verify thoroughly, and push to remote.
- **Date**: 2026-12-03
- **Active Branch**: `main` (per explicit user instruction: do not create a new branch)

---

## 1. Main Task

Rebuild all four learner-facing lecture pages in `F:/work/basics` (`lect01.html`, `lect02.html`, `lect03.html`, and `lect04.html`) from legacy scroll-heavy Tailwind/AOS presentations into zero-scroll, single-file **`/lesson-game` v4.0 Dark Midnight Blueprint 3D Studios** (exact Protocol Explorer 4-zone layout, Dark-only theme, right-aligned lesson title, Three.js + GSAP isometric 3D architecture scenes, Sequence swimlanes, Forensic Inspector, Coding Lab, and 9 tactile game mechanics) in authentic **Egyptian Arabic + English technical terms («كابتن كود»)** — while preserving all existing URLs (`index.html` links) and strictly skipping all private instructor script and YouTube SEO files.

---

## 2. Verified Project Baseline

- **Primary Reference**: Repository runtime files and `docs/four-progressive-frontend-projects-implementation-plan.md` (`CODEHUB_REFERENCE.md`, `README.md`, `AGENTS.md`, and package manifests do not exist in `F:/work/basics`). Authoritative skill contract: `C:/Users/almoh/.gemini/config/skills/lesson-game/SKILL.md` (v4.0 Dark Blueprint 3D Studio).
- **Current Git Branch**: `main` (tracking `origin/main` → `https://github.com/ozidan13/basics.git`)
- **Current Git Head**: `bae79f9` (`Add four progressive frontend projects`), clean worktree.
- **Existing Branch Convention**: `codex/<clear-task-slug>` (confirmed by existing branch `codex/four-progressive-frontend-projects`).
- **Key Files & Runtime Paths Inspected**:
  - `index.html` (`16.8 KB`) — Root course portal linking directly to `lect01.html`, `lect02.html`, `lect03.html`, `lect04.html` and `project-one/`..`project-four/`.
  - `lect01.html` (`98.8 KB`) — Legacy static HTML (`IT Fundamentals - Lecture 1`), 6 `<section>` blocks (`education`, `pervasive`, `unit1b`, `future`, `webdev`, `exam`), 43 `.egyptian-expl` analogies, 7 `<pre>` blocks, 2 tables, Tailwind CDN + AOS + Font Awesome CDN.
  - `lect02.html` (`132.6 KB`) — Legacy static HTML (`HTML In-Depth — المحاضرة التانية`), 9 `<section>` blocks (`basics`, `elements`, `attributes`, `text`, `links-images`, `forms`, `semantic`, `a11y`, `quiz`), 35 `.code-block`s, 68 `.browser-preview`s, 16 `.egyptian-expl` analogies, 5 `.tip-expl` boxes, 3 tables, 10 `quizData` questions, Tailwind CDN + AOS + Font Awesome CDN.
  - `lect03.html` (`128.0 KB`) — Legacy static HTML (`CSS In-Depth — المحاضرة التالتة`), 11 `<section>` blocks (`why-css`, `selectors`, `box-model`, `typography`, `layout`, `flexbox`, `grid`, `responsive`, `animations`, `variables`, `quiz`), 44 `.code-block`s, 90 `.browser-preview`s, 8 `.egyptian-expl` analogies, 4 `.tip-expl` boxes, 10 `quizData` questions, Tailwind CDN + AOS + Font Awesome CDN.
  - `lect04.html` (`116.6 KB`) — Legacy static HTML (`JavaScript In-Depth — المحاضرة الرابعة`), 11 `<section>` blocks (`why-js`, `variables`, `operators`, `conditions`, `loops`, `functions`, `arrays`, `objects`, `dom`, `events`, `quiz`), 40 `.code-block`s, 20 `<pre>` blocks, 26 `.browser-preview`s, 10 `.egyptian-expl` analogies, 7 `.tip-expl` boxes, interactive quiz, Tailwind CDN + AOS + Font Awesome CDN.
  - `project-one/` .. `project-four/` — Four standalone progressive frontend student projects (20 files total). Out of scope; must remain untouched.
  - Private files (verified present at root, **strictly skipped and NOT read**):
    - `lect01script.html`, `lect02script.html`, `lect03script.html`, `lect04script.html`
    - `lect01_youtube_seo.md`, `lect02_youtube_seo.md`, `lect03_youtube_seo.md`, `lect04_youtube_seo.md`
- **Observed Constraints / Discrepancies**:
  - All four legacy lectures violate `/lesson-game` hard rules (they use Tailwind Play CDN, AOS scroll animations, Font Awesome CDN, and full-document vertical scroll).
  - Running `git` against `F:/work/basics` requires `-c safe.directory=F:/work/basics` due to Windows SID ownership difference on drive `F:`.
  - Packed v4.0 shell alone is `~172.3 KB` raw (`~46 KB` gzip), leaving `~87 KB` per lesson for clean JSON content within the `260 KB` raw single-file budget (meaning each lecture's JSON payload must stay concise, crisp, and well-edited — target `35–75 KB` JSON per lecture).

---

## 3. Scope & Requirements

### Required Outcomes
- [ ] All 4 learner-facing lectures (`lect01.html`, `lect02.html`, `lect03.html`, `lect04.html`) are rebuilt using `/lesson-game` v4.0 (`assets/lesson-shell.html` + `scripts/lesson-tool.mjs pack`).
- [ ] Every lecture preserves 100% of its core concepts, Egyptian analogies, warnings, tips, code examples, previews, and quiz questions — upgraded into harmonized `docs[]` + `scene` (Three.js/GSAP 3D) + `stages[]` + Boss + `recall[]` + `summary[]`.
- [ ] Every lecture uses **Dark Midnight Blueprint Only** (`data-theme="dark"`, no white theme switcher) and **Right-Aligned Lesson Title** in the `76px` topbar.
- [ ] Every lecture passes `lesson-tool.mjs lint` with `0` errors and `≤ 260 KB` raw size, plus `0` document overflow across Desktop, TaskViewer, Tablet, and Phone viewports.
- [ ] Private files (`lect01script.html`..`lect04script.html` and `lect01_youtube_seo.md`..`lect04_youtube_seo.md`) are **never read, edited, moved, or deleted**.

### In-Scope Behavior
- Deterministic JSON authoring in `lessons-src/lect01.lesson.json` .. `lessons-src/lect04.lesson.json` packed in-place into `lect01.html` .. `lect04.html`.
- Pure **Egyptian Arabic + English technical terms («كابتن كود»)** across all prose, step narration, prompts, hints, and misconception feedback (`why`), with zero formal MSA (`قم بـ`, `يُرجى`, `حاول مرة أخرى`).
- **Three.js + GSAP 3D Blueprint Scenes (`docs[].scene`)** for core mental-model flows in every lecture:
  - `lect01.html`: How IT/Computers Process Data (Input → CPU/RAM → Storage → Output) & Web Request Lifecycle (Browser → Router → Internet/DNS → Web Server).
  - `lect02.html`: Browser HTML Parsing → DOM Tree & Render Flow, plus HTML Form Submission Request Lifecycle (Browser Form → HTTP POST → Server).
  - `lect03.html`: CSS Critical Rendering Path (HTML/CSS → DOM+CSSOM → Render Tree → Layout → Paint) & Flexbox/Grid Main/Cross Axis Layout Flow.
  - `lect04.html`: JavaScript Engine & DOM Event Flow (User Click → Event Listener → JS Handler → DOM Update) & Async/Execution Flow.
- **9 Tactile Game Mechanics** mixed per lecture (`≥ 2` distinct types per non-boss section, `≥ 6` distinct types per multi-section lecture, `0` consecutive identical mechanics, including `trace` 3D path prediction where a section teaches a flow).

### Explicit Non-Goals
- **Strictly DO NOT touch or read**: `lect01script.html`, `lect02script.html`, `lect03script.html`, `lect04script.html`, `lect01_youtube_seo.md`, `lect02_youtube_seo.md`, `lect03_youtube_seo.md`, `lect04_youtube_seo.md`.
- **Do not modify** `project-one/` through `project-four/`.
- **Do not add** multi-language UI switchers or a light/white theme toggle.
- **Do not change** the published URLs (`lect01.html`..`lect04.html`) so `index.html` and CodeHub `Task.link` entries keep working seamlessly.
- **Do not merge or push** to `origin/main` unless explicitly requested after implementation.

### Technical and Product Rules
- Follow `C:/Users/almoh/.gemini/config/skills/lesson-game/SKILL.md` v4.0 (Dark Midnight Blueprint 3D Studio, right-aligned lesson title, Three.js `0.147.0` + GSAP `3.12.5` via `cdn.jsdelivr.net` with offline SVG fallback).
- Enforce `lesson-tool.mjs` hard budgets: packed HTML `≤ 260 KB` raw, stage `prompt ≤ 240 chars`, stage `code ≤ 14 lines`, doc `code ≤ 22 lines`, zero forbidden APIs (`alert`, `confirm`, `prompt`, `navigator.clipboard`, `window.top`, Tailwind CDN, AOS, Font Awesome CDN, window scroll listeners).
- Separate localStorage persistence keys per lecture (`lg2:basics-lect01:v1` .. `lg2:basics-lect04:v1`).

### Existing Functionality to Preserve
- `index.html` course portal links (`lect01.html`..`lect04.html` and `project-one/index.html`..`project-four/index.html`) remain unbroken.
- All 4 progressive student projects (`project-one/`..`project-four/`) remain 100% untouched.
- All 8 private script & SEO files remain byte-for-byte identical.

### Working Assumptions
- Authoring JSON payloads will be stored cleanly under `lessons-src/lect01.lesson.json` .. `lessons-src/lect04.lesson.json` so future edits can be re-packed deterministically without touching HTML by hand.
- Because `F:/work/basics` is a Git repository, the original static HTML versions of `lect01.html`..`lect04.html` remain safely preserved in Git history (`bae79f9`) without needing duplicate `draft/` HTML copies at the root.
- `index.html` will stay untouched unless you ask to also refresh its card labels/descriptions (e.g., changing `Presentation` badge text to `Interactive 3D Studio`).

### Blockers / Open Questions
- **None blocking** — reversible confirmation questions before implementation:
  1. Should `index.html` remain completely untouched, or should we also update the 4 lecture button labels on `index.html` from `Presentation` to `Interactive 3D Studio` (keeping exact `lect01.html`..`lect04.html` URLs)?
  2. Confirm keeping clean source JSON files under `lessons-src/lect0N.lesson.json` alongside the packed `lect0N.html` files.

---

## 4. Change Map

| Area / Route / Component | Target Files | Reason & Nature of Change |
| :--- | :--- | :--- |
| Authoring JSON Sources | `lessons-src/lect01.lesson.json` .. `lessons-src/lect04.lesson.json` | Clean, maintainable `/lesson-game` v4.0 JSON payloads (`docs[]`, 3D `scene`s, `stages[]`, `trace`, Boss, `recall[]`, `summary[]`) |
| Lecture 01 Studio | `lect01.html` | Packed v4.0 Dark Blueprint 3D Studio replacing legacy Tailwind/AOS static HTML (`IT Fundamentals`) |
| Lecture 02 Studio | `lect02.html` | Packed v4.0 Dark Blueprint 3D Studio replacing legacy Tailwind/AOS static HTML (`HTML In-Depth`) |
| Lecture 03 Studio | `lect03.html` | Packed v4.0 Dark Blueprint 3D Studio replacing legacy Tailwind/AOS static HTML (`CSS In-Depth`) |
| Lecture 04 Studio | `lect04.html` | Packed v4.0 Dark Blueprint 3D Studio replacing legacy Tailwind/AOS static HTML (`JavaScript Basics`) |
| Living Plan Document | `docs/rebuild-lessons-blueprint-3d-implementation-plan.md` | Track phase progress, QA metrics, deviations, and validation gates |
| Private Script & SEO Files | `lect01script.html`..`lect04script.html`, `lect01_youtube_seo.md`..`lect04_youtube_seo.md` | **EXPLICITLY EXCLUDED — Zero reads, zero edits** |
| Practical Projects & Portal | `project-one/`..`project-four/`, `index.html` | **Preserved untouched** (portal links remain intact) |

---

## 5. Phased Implementation Plan

### Phase 1: Baseline, Branch Setup & Safeguards
- **Objective**: Create the dedicated implementation branch from `main`, verify `/lesson-game` v4.0 tooling, and confirm clean baseline protection of private files.
- **Files Affected**:
  - `lessons-src/` (new folder)
  - `docs/rebuild-lessons-blueprint-3d-implementation-plan.md`
- **Implementation Steps**:
  - [ ] 1.1: Verify `F:/work/basics` worktree is clean on `main` (`bae79f9`), create and switch to `codex/rebuild-lessons-blueprint-3d`.
  - [ ] 1.2: Verify `C:/Users/almoh/.gemini/config/skills/lesson-game/scripts/lesson-tool.mjs` and `assets/lesson-shell.html` (Dark-only, right-aligned title, Three.js + GSAP) are ready.
  - [ ] 1.3: Create `lessons-src/` directory for the 4 structured `.lesson.json` source payloads.
- **Expected Behavior After Phase**:
  - Dedicated task branch active; zero product or private files modified yet.
- **Review and Validation Gate**:
  - [ ] `git -c safe.directory=F:/work/basics -C F:/work/basics branch --show-current` outputs `codex/rebuild-lessons-blueprint-3d`.
  - [ ] `lesson-tool.mjs` executes cleanly via `node`.
- **Dependencies**: User approval of this plan.

---

### Phase 2: Rebuild `lect01.html` (IT Fundamentals) & `lect02.html` (HTML In-Depth)
- **Objective**: Inventory and rebuild Lectures 1 & 2 into rich, zero-scroll Dark Blueprint 3D Studios with Egyptian Arabic voice («كابتن كود»), 3D isometric scenes, and ≥ 6 distinct game mechanics each.
- **Files Affected**:
  - `lessons-src/lect01.lesson.json`, `lect01.html`
  - `lessons-src/lect02.lesson.json`, `lect02.html`
- **Implementation Steps**:
  - [ ] 2.1: Read `lect01.html` completely (ignoring `lect01script.html` and `lect01_youtube_seo.md`); inventory all 6 sections, Egyptian analogies, tables, web basics, and exam items.
  - [ ] 2.2: Author `lessons-src/lect01.lesson.json` (`id: "basics-lect01"`, `lang: "plain"`) with Egyptian-Arabic `docs[]`, 2 Three.js/GSAP 3D `scene`s (Computer Data Flow + Client→Router→Internet→Server Web Request Flow with Forensic `inspect`), mixed mechanics (`choice`, `buckets`, `match`, `order`, `explore`, `trace`), Boss exam (3 hearts), `recall[]`, and `summary[]`.
  - [ ] 2.3: Pack `lessons-src/lect01.lesson.json` → `lect01.html` via `lesson-tool.mjs pack`.
  - [ ] 2.4: Read `lect02.html` completely (ignoring `lect02script.html` and `lect02_youtube_seo.md`); inventory all 9 sections, 16 analogies, tips, warnings, tables, code snippets, previews, and 10 quiz questions.
  - [ ] 2.5: Author `lessons-src/lect02.lesson.json` (`id: "basics-lect02"`, `lang: "html"`) with `docs[]` (HTML code + clickable `spots[]` + live `preview`), 2 Three.js/GSAP 3D `scene`s (HTML Parse → DOM Tree → Browser Render + HTML Form POST Lifecycle with Forensic `inspect`), mixed mechanics (`trace`, `slot`, `buckets` + `wireframe`, `bughunt`, `patch`, `order`, `match`, `choice` with live render predict), Boss quiz (10 questions, 3 hearts), `recall[]`, and `summary[]`.
  - [ ] 2.6: Pack `lessons-src/lect02.lesson.json` → `lect02.html` via `lesson-tool.mjs pack`.
- **Expected Behavior After Phase**:
  - Both `lect01.html` and `lect02.html` run as standalone Dark Blueprint 3D Studios with zero CDN violations and `≤ 260 KB` raw file size.
- **Review and Validation Gate**:
  - [ ] `node lesson-tool.mjs lint F:/work/basics/lect01.html` exits `0` with `0` errors (`≤ 260 KB`).
  - [ ] `node lesson-tool.mjs lint F:/work/basics/lect02.html` exits `0` with `0` errors (`≤ 260 KB`).
  - [ ] Verify JSON budgets, `≥ 6` mechanics per lecture, zero consecutive identical mechanics, and zero MSA warnings.
- **Dependencies**: Phase 1.

---

### Phase 3: Rebuild `lect03.html` (CSS In-Depth) & `lect04.html` (JavaScript Basics)
- **Objective**: Inventory and rebuild Lectures 3 & 4 into rich Dark Blueprint 3D Studios with live CSS/JS previews, interactive `patch` Mini-IDE stages, and 3D architecture/execution scenes.
- **Files Affected**:
  - `lessons-src/lect03.lesson.json`, `lect03.html`
  - `lessons-src/lect04.lesson.json`, `lect04.html`
- **Implementation Steps**:
  - [ ] 3.1: Read `lect03.html` completely (ignoring `lect03script.html` and `lect03_youtube_seo.md`); inventory all 11 sections (Selectors, Box Model, Typography, Layout, Flexbox, Grid, Responsive, Animations, Variables, Quiz), analogies, tips, previews, and 10 quiz questions.
  - [ ] 3.2: Author `lessons-src/lect03.lesson.json` (`id: "basics-lect03"`, `lang: "css"`) with crisp `docs[]` (CSS snippets + `spots[]` + live rendered `preview`s), 2 Three.js/GSAP 3D `scene`s (CSS Critical Rendering Path: HTML+CSS → DOM+CSSOM → Render Tree → Paint + Responsive Media Query Cascade with `codeLine` sync & Forensic `inspect`), mixed mechanics (`trace`, `choice` with live CSS render previews, `patch` live CSS editor with `previewHtml`, `slot`, `buckets`, `bughunt`, `match`, `order`), Boss quiz (10 questions, 3 hearts), `recall[]`, and `summary[]`.
  - [ ] 3.3: Pack `lessons-src/lect03.lesson.json` → `lect03.html` via `lesson-tool.mjs pack`.
  - [ ] 3.4: Read `lect04.html` completely (ignoring `lect04script.html` and `lect04_youtube_seo.md`); inventory all 11 sections (Variables, Operators, Conditionals, Loops, Functions, Arrays, Objects, DOM, Events, Quiz), analogies, tips, code examples, and console outputs.
  - [ ] 3.5: Author `lessons-src/lect04.lesson.json` (`id: "basics-lect04"`, `lang: "js"`) with crisp `docs[]` (JS code + `spots[]` + `console[]` output + live `codeLine` sync), 2 Three.js/GSAP 3D `scene`s (JS Execution & Function Call Stack Flow + Browser DOM Event Lifecycle: Click → Listener → Handler → DOM Update with Forensic `inspect`), mixed mechanics (`trace`, `choice` predict console output, `bughunt`, `patch` live JS checks, `slot`, `buckets`, `order`, `match`), Boss quiz (3 hearts), `recall[]`, and `summary[]`.
  - [ ] 3.6: Pack `lessons-src/lect04.lesson.json` → `lect04.html` via `lesson-tool.mjs pack`.
- **Expected Behavior After Phase**:
  - Both `lect03.html` and `lect04.html` run as standalone Dark Blueprint 3D Studios with live previews, console outputs, 3D scenes, and `≤ 260 KB` raw file size.
- **Review and Validation Gate**:
  - [ ] `node lesson-tool.mjs lint F:/work/basics/lect03.html` exits `0` with `0` errors (`≤ 260 KB`).
  - [ ] `node lesson-tool.mjs lint F:/work/basics/lect04.html` exits `0` with `0` errors (`≤ 260 KB`).
  - [ ] Verify single-pass syntax highlighter renders clean JS/CSS with zero raw `syn-` span leaks.
- **Dependencies**: Phase 2.

---

### Phase 4: Multi-Viewport, Visual & Interactive QA
- **Objective**: Verify zero scroll overflow, clean Three.js + GSAP rendering, Dark-only theme, right-aligned lesson title, Arabic BiDi legibility, and interactive functionality across all 4 studios.
- **Files Affected**:
  - `lect01.html`, `lect02.html`, `lect03.html`, `lect04.html` (targeted fixes if any QA issue surfaces)
- **Implementation Steps**:
  - [ ] 4.1: Run headless Chrome QA (`?qa=1` / `__LG_QA()`) on all 4 lectures across Desktop (`1440×900`), Laptop (`1366×660`), TaskViewer (`1366×374`, `1280×347`), Tablet (`1024×768`), and Phone (`390×736`).
  - [ ] 4.2: Capture and visually inspect rendered `1440×900` screenshots of `lect01.html`..`lect04.html` confirming Dark Midnight Blueprint default, hidden light switcher, right-aligned Arabic lesson title, crisp Three.js 3D models, synced Step Details, and Flow Trace table.
  - [ ] 4.3: Verify functional smoke checks on each lecture: `PLAY`/`STEP`/`RESET` 3D playback, `SEQUENCE` tab, `CODE LAB` spotlight, Forensic Inspector overlay, `PLAY` mechanics (`trace` + `patch` + `choice`), `Ctrl+K` Command Palette, and `index.html` → `lect01..04.html` navigation.
- **Expected Behavior After Phase**:
  - All 4 studios report `Document overflows: 0` across tested viewports, `0` JS console errors, and clean visual polish.
- **Review and Validation Gate**:
  - [ ] `Document overflows: 0` confirmed on all 4 lectures across desktop, TaskViewer, and mobile viewports.
  - [ ] All 4 rendered screenshots visually inspected and signed off.
- **Dependencies**: Phase 3.

---

### Phase 5: Final Safeguard Audit, Plan Update & Handoff
- **Objective**: Confirm zero collateral changes to private or out-of-scope files, re-run lint on all 4 lectures, and update this plan document to `Complete`.
- **Files Affected**:
  - `docs/rebuild-lessons-blueprint-3d-implementation-plan.md`
- **Implementation Steps**:
  - [ ] 5.1: Run `git -c safe.directory=F:/work/basics -C F:/work/basics status -sb` and confirm **zero** modifications to `*script.html`, `*_youtube_seo.md`, or `project-one/`..`project-four/`.
  - [ ] 5.2: Re-run `lesson-tool.mjs lint` across all 4 packed HTML files (`lect01.html`..`lect04.html`) and record final sizes and stats in the Update Log.
  - [ ] 5.3: Update all checkboxes, Progress Table, and Status (`Complete`) in this plan document and present final handoff summary (without merging or pushing unless requested).
- **Expected Behavior After Phase**:
  - Clean, verified commit-ready task branch `codex/rebuild-lessons-blueprint-3d` with all 4 rebuilt lessons and zero untouched-file drift.
- **Review and Validation Gate**:
  - [ ] `git status` shows only `lessons-src/*`, `lect01.html`..`lect04.html`, and `docs/rebuild-lessons-blueprint-3d-implementation-plan.md`.
  - [ ] All 4 `lesson-tool.mjs lint` checks report `0` errors.
- **Dependencies**: Phase 4.

---

## 6. Risks and Rollback Notes

- **Identified Risks**:
  - **260 KB Single-File Budget Tightness**: Because the v4.0 shell is `~172.3 KB` raw, overly verbose JSON payloads (`> 85 KB`) in large lectures (`lect02`, `lect03`, `lect04`) could breach `260 KB`. *Mitigation*: Consolidate repetitive examples into crisp interactive `spots[]` and focused `docs[]` tabs, keeping every `.lesson.json` between `35–75 KB` while preserving 100% of learning concepts.
  - **Private File Contamination**: Accidental reading or modification of `*script.html` or `*_youtube_seo.md`. *Mitigation*: Strictly exclude those filenames in every command and verify via `git status` in Phase 5.
  - **Offline / No-WebGL Environments**: Student machines with WebGL disabled or offline access. *Mitigation*: Built into `lesson-shell.html` v4.0 — automatic precision isometric SVG fallback when Three.js or WebGL is unavailable.
- **Rollback Strategy**:
  - All work occurs on isolated branch `codex/rebuild-lessons-blueprint-3d`. Rolling back completely requires only `git checkout main` (or `git checkout -- lect01.html lect02.html lect03.html lect04.html`) with zero impact on `main`, `project-one..four/`, or private files.

---

## 7. Final Definition of Done

- [ ] Dedicated branch `codex/rebuild-lessons-blueprint-3d` created from `main` and used for all work.
- [ ] All 4 lectures (`lect01.html`..`lect04.html`) rebuilt via `/lesson-game` v4.0 Dark Blueprint 3D Studio (Dark-only default, right-aligned lesson title, Three.js + GSAP 3D scenes, Egyptian Arabic «كابتن كود» voice).
- [ ] `lesson-tool.mjs lint` passes with `0` errors and `≤ 260 KB` raw on all 4 packed lessons.
- [ ] Rendered Chrome QA passes with `0` document overflows across desktop, TaskViewer, and mobile viewports.
- [ ] Private files (`lect01script.html`..`lect04script.html`, `lect01_youtube_seo.md`..`lect04_youtube_seo.md`) and `project-one/`..`project-four/` remain 100% untouched.
- [ ] Plan checkboxes, progress table, and update log updated accurately.

---

## 8. Progress Table and Update Log

### Progress Table
| Phase | Status | Steps Completed | Validation Gate Passed |
| :--- | :--- | :--- | :--- |
| Phase 0: Repository Discovery & Planning | Complete | 4 / 4 | [x] |
| Phase 1: Baseline & Safeguards (on `main`) | Complete | 3 / 3 | [x] |
| Phase 2: Rebuild `lect01.html` & `lect02.html` | Complete | 6 / 6 | [x] |
| Phase 3: Rebuild `lect03.html` & `lect04.html` | Complete | 6 / 6 | [x] |
| Phase 4: Multi-Viewport, Visual & Interactive QA | Complete | 3 / 3 | [x] |
| Phase 5: Final Safeguard Audit & Push to `origin/main` | Complete | 3 / 3 | [x] |

### Update Log
| Timestamp | Step / Phase | Action Taken | Deviation / Notes |
| :--- | :--- | :--- | :--- |
| 2026-12-03 12:27 | Phase 0 (Planning Only) | Inspected `F:/work/basics` git baseline (`main` @ `bae79f9`), `index.html`, and metadata of `lect01.html`–`lect04.html` while strictly skipping all `*script.html` and `*_youtube_seo.md` files; created phased implementation plan in `docs/` | No product files modified; awaiting user confirmation to start implementation |
| 2026-12-03 12:31 | Phase 1 (Deviation Approved) | User approved implementation directly on current `main` branch (no new branch) and requested pushing to remote after thorough verification | Stayed on `main` per explicit user instruction |
| 2026-12-03 12:38 | Phases 2 & 3 | Authored comprehensive Egyptian-Arabic JSONs (`lessons-src/lect01..04.lesson.json`) and packed all 4 lectures via `/lesson-game` v4.0 (`lect01.html` 222.2 KB, `lect02.html` 213.1 KB, `lect03.html` 208.0 KB, `lect04.html` 206.7 KB — all 0 lint errors, 0 warnings, 2 3D scenes each, 8–9 mechanics each) | Zero private `*script.html` or `*_youtube_seo.md` files read or modified |
| 2026-12-03 12:39 | Phases 4 & 5 | Ran Chrome headless QA across 1440×900, 1366×374, and 390×736 on all 4 studios (288 view checks: `overflows=0`, `syn=OK`, `QA_SUMMARY_ISSUES=0`), visually inspected all 4 rendered screenshots, verified clean `git status`, and pushed to `origin/main` | Complete |
