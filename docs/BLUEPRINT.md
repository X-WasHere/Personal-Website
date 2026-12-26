# Portfolio Website — Project Blueprint

> Status: **Draft v0.5**. Design decisions are settled. Sections still marked `[Proposed]` (stack, practices, roadmap) stand unless changed.
> This file is the source of truth for *what* we build and *why*. Claude Code reads it as context,
> so keep it accurate and short. When a decision changes, update this file in the same commit.
>
> **Labels:** `[Owner]` = stated by the project owner. `[Proposed]` = suggested by Claude, pending confirmation.

---

## 1. Purpose `[Owner]`

A personal site that shows a multidimensional person: **creative** (photography, video) and **academic**
(PhD in ML for physics). The two sides are kept separate in navigation but share one coherent look,
so a visitor sees the same person throughout.

Two **learning goals** count as much as the site does:

- **Web engineering**: modern TypeScript and a mainstream framework I can reuse in future projects.
- **Agentic engineering**: using Claude Code the way a professional does: linting, agentic loops, context
  management and skills, working up to orchestrator agents that manage other agents.

**Rule:** speed is not the only goal. Every phase should leave me able to explain what was built and why.

---

## 2. Visual design

### 2.1 Direction `[Owner]`

- **Retro / old-school digital look**, minimal in an *aesthetic* sense: no font zoo, no rounded edges,
  no decorative graphics, nothing "lovable" or startup-like.
- **References:**
  - **DVD Studio** (dvd---studio.com): a one-screen layout. On the left is a large index of project titles in a single
    retro digital typeface, each with a small coloured bracketed tag (`[product design/build]`). Hovering a title
    highlights it, dims the others, and shows an image on the right. Near-black background, off-white text,
    tiny text links top right. Simple, unique and stylish.
  - **Ethan Uncurated** (ethanuncurated.com): photographs shown large and uncropped with lots of empty space,
    no captions cluttering them, and a plain text nav. Elegant and quiet.
- **Difference from DVD Studio:** its right side shows a single image. Here **the right side scrolls on its own**,
  so it can hold a whole stream of photos or a full project write-up.

### 2.2 Rules `[Owner]` (enforced by checks where possible)

- **One typeface.** A retro digital / monospace face, used at different sizes. No second decorative font.
- **Square edges.** No `rounded-*`, no soft shadows, no gradients.
- **No fades and no decorative motion.** No fade-ins, crossfades, parallax, scroll-jacking, floating elements or loading animations.
  State changes are instant: the style is mine, not a template's.
- **No decorative graphics.** The photographs and the typography are the only visuals.

### 2.3 Colour and themes `[Owner]`

- **Dark by default.** Near-black background, off-white text.
- **Each mode has its own palette.** Academic and creative use different colour schemes (at minimum a different accent;
  possibly different background/text tones), so switching mode visibly changes the room while the layout and type stay the same.
- **Light theme later (P2).** A dark/light switch will be added after launch.

`[Proposed]` implementation: all colours are **design tokens** (CSS custom properties) set on
`<html data-mode="academic|creative" data-theme="dark|light">`. Components never use raw colour values, and a lint
check enforces it. Then the per-mode palette and the later light switch are just new token sets. The theme choice
is saved in the browser and applied before the first paint, so the page never flashes the wrong theme.

### 2.4 The selector `[Owner]`

- No fades. The current item is marked by a **terminal-style cursor**: a block cursor (`█` or `▌`) appears
  next to the item, and the item **slightly enlarges**.
- It appears on **hover** and also **follows the scroll position** (the scroll-spy's active item has the cursor).
- `[Owner]` The cursor **blinks** like a real terminal. `[Proposed]` Enlargement around 5%, applied instantly. Blinking stops
  for visitors whose system asks for reduced motion, and keyboard focus shows the same cursor.

### 2.5 Font `[Owner]`

**Departure Mono** (SIL Open Font License), self-hosted from `public/fonts/` and used for everything.

---

## 3. Information architecture `[Owner: one pager, split academic/creative, scrollable right side]` `[Proposed: details]`

### 3.1 Layout (desktop)

```
┌──────────────────────────────────────────────────────────────────────┐
│ NormanWasHere         [ academic ]  [ creative ]        about  contact │  ← top bar, fixed
├───────────────────────────────────┬──────────────────────────────────┤
│                                   │                                  │
│  INDEX (fixed, does not scroll)   │  DETAIL PANEL (scrolls on its own)│
│                                   │                                  │
│  Item title  [tag]                │  ┌──────────────┐                │
│  Item title  [tag]   ← active     │  │   photo /    │                │
│  Item title  [tag]                │  │   project /  │                │
│  …                                │  │   video      │                │
│                                   │  └──────────────┘                │
│                                   │  ↓ scroll                        │
└───────────────────────────────────┴──────────────────────────────────┘
```

- **One page, two modes.** The top bar switches between **academic** and **creative**. Switching mode swaps the
  index on the left and the content on the right. The page itself never scrolls; only the right panel does.
- **Creative mode:** the right panel is **one continuous stream** of the photo portfolio (25–50 images) and the videos.
  **Photos carry no context** `[Owner]`: no titles, captions, places or dates on screen.
  `[Owner]` The creative index therefore shows bare sequence numbers for photos (`001`, `002`, …) and titles for videos,
  so the cursor still has something to sit on as you scroll.
  - Clicking an index item scrolls the right panel to it.
  - Scrolling the right panel highlights the matching index item ("scroll-spy").
- **Academic mode:** the index lists projects, talks, posters, teaching and CV. Selecting an item shows its
  write-up in the right panel (text, figures, links to code and slides).
- **Deep links:** every mode and item has its own URL (e.g. `/creative#hong-kong-2025`,
  `/academic/thesis-project`), so the browser back button works and items can be shared.
- **Identity** `[Owner]`: the site is signed **NormanWasHere** (artistic name) in the top bar. The real name appears in the
  short biography (about) and becomes clear in academic mode through the CV.
  `[Owner]` Academic pages also put the real name in their page title and metadata, so the site shows up when
  someone searches for your name.
- **About / contact:** a short panel or overlay in the same style. No separate page design.
- **Mobile:** the split collapses into one column: the mode switch, then a compact index, then the content stream.

### 3.2 Content `[Owner]`

| Type | Volume | Source | Notes |
|---|---|---|---|
| Photographs | 25–50, one global portfolio for now | 4K originals on an external SSD | Published at **2K (2048 px long edge)** |
| Videos | A few | **YouTube** | Embedded with a lightweight "click to load" facade so YouTube's scripts only load on demand |
| Academic items | Projects, talks, posters, CV | Markdown files | **No publications yet.** The schema has a `publication` type ready for later |

Each item is **one Markdown/MDX or data file validated by a Zod schema**. Adding content never means editing page code.

---

## 4. Non-functional requirements `[Proposed unless marked]`

| Area | Requirement | How it's checked (deterministic) |
|---|---|---|
| Cost | £0/month; free `*.vercel.app` domain `[Owner]` | — |
| Image budget | 2K exports, JPEG quality ~85, aim for ≤ 1 MB each (~50 MB total in the repo) | Script fails if an export is over budget |
| Vercel image usage | Stay well inside the Hobby allowance (see below) | Vercel usage dashboard; fixed widths in `next.config` |
| Privacy | GPS/EXIF stripped on export | Test scans `public/photos` for EXIF location |
| Performance | Lighthouse Performance ≥ 90 on mobile; first photo loads fast, the rest lazy-load | Lighthouse CI |
| Accessibility | Alt text required by the schema (invisible, so photos still show no context on screen); mode switch and index keyboard-operable; visible focus; readable contrast on dark | axe in Playwright, keyboard-navigation test |
| Design rules | No `rounded-*`, `shadow-*`, gradients, transitions/fades, raw colour values or second font | Custom lint/test check with an instructive message |
| SEO / sharing | Title, description and Open Graph image per mode/item; sitemap | Test over the built site |
| Correctness | No broken internal links or anchors | Link check in CI |

**Image capacity on Vercel Hobby:** the free plan includes 5,000 image transformations a month. Fifty photos at about four sizes each
need roughly 200 transformations, and Vercel caches them, so 2K images fit comfortably. Past the allowance, new
optimizations fail rather than charge you. A fallback is to pre-generate the sizes in the export script and turn off
Vercel optimization.

---

## 5. Stack `[Proposed]`: the mainstream default

| Layer | Choice | Why |
|---|---|---|
| Language | **TypeScript** (strict) | Industry standard; types are a free deterministic check on agent output |
| Framework | **Next.js** (App Router) + **React** | Most widely used React framework; skills transfer to future projects |
| Styling | **Tailwind CSS** | Default in `create-next-app`. No built-in look; the design rules above become lintable class bans |
| Content | Markdown/MDX + **Zod** schemas | Content as data; schemas constrain agents |
| Images | `next/image` + an export script using **sharp** (SSD → 2K → strip EXIF → `public/photos`) | One command to publish photos |
| Package manager | npm | Already installed |
| Lint / format | **ESLint** (Next.js + typescript-eslint + jsx-a11y), **Prettier** | Standard |
| Tests | **Vitest** (logic), **Playwright** (end-to-end, screenshots, accessibility) | Screenshots are how we verify UI |
| CI | **GitHub Actions** | Free |
| Hosting | **Vercel Hobby** `[Owner]`, preview deploy per PR | Zero config for Next.js |

---

## 6. Who writes what `[Owner]`

| I write (to learn engineering) | Claude writes (I review via screenshots) |
|---|---|
| Content schemas and TypeScript types | Visual styling: typography, spacing, colours |
| Content loaders (files → typed data) | Layout and responsiveness |
| Routing and URL/state logic (modes, deep links) | Visual components and their CSS |
| Scroll-spy logic (index ↔ panel sync) and the cursor selector state | Fine-tuning hover/active states |
| Image export script (sharp, EXIF stripping) |
| Theme/mode token system and the saved theme preference | |
| Tests, CI workflow, lint rules | |
| Claude Code config: `CLAUDE.md`, hooks, skills, subagents | |

Claude acts as a **tutor** on the left column: it explains the concept, reviews my code and suggests tests,
and writes the code itself only when I ask.

---

## 7. Engineering practices `[Proposed]`

Based on Lauren Tan's (SpaceX, Grokbot) account of running agents at scale:

1. **Inverse pyramid of trust.** Deterministic checks (types, lint, tests) first, then verification (screenshots,
   preview deploys), then prose in `CLAUDE.md` only for matters of judgement.
2. **Fix the code, not the prompt.** Each correction to the agent becomes a lint rule, type, schema field or test where
   possible, logged in `docs/DECISIONS.md`. First example: the design-rule check in section 4.
3. **Instructive errors.** Failure messages say what to do instead.
4. **Clean codebase first.** Agents copy the patterns they see.
5. **One way to do each thing.** E.g. images only via `next/image`; Server Components unless interactivity is needed.
6. **Verification is the review.** UI changes come with Playwright screenshots (mobile and desktop) plus a preview URL.
7. **Feature map.** `docs/FEATURES.md` names every user-facing feature: "index", "detail panel", "mode switch",
   "scroll-spy", "bracket tag".
8. **Small, reversible steps.** One concern per PR, conventional commits, `main` always deployable.
9. **Measure outcomes.** Track reverts and fixes, not volume.

---

## 8. Claude Code setup `[Owner: topics]` `[Proposed: structure]`

| Concept | What it is | Where |
|---|---|---|
| `CLAUDE.md` | Short project memory: commands, conventions, pointers. Under ~100 lines | `/CLAUDE.md` |
| Plan mode | Agent proposes a plan before editing; I approve it | Habit |
| Permissions | Allow-list of commands the agent may run without asking | `.claude/settings.json` |
| Hooks | Deterministic scripts on agent events (format and lint after edits; block secrets) | `.claude/settings.json` |
| Linting | Static analysis enforcing correctness and conventions without running code | `eslint.config.mjs` |
| Skills | Reusable procedures: `/add-photos`, `/add-project`, `/verify` | `.claude/skills/` |
| Subagents | Specialists with their own context: `reviewer`, `design-auditor`, `a11y-auditor` | `.claude/agents/` |
| Context management | One task per session, `/clear` between tasks, `/compact` on long ones, knowledge in files | Habit |
| Agentic loop | plan → implement → `npm run verify` → screenshots → fix → commit | `npm run verify` |
| Headless agents | `claude -p` in CI, e.g. PR review against this blueprint | `.github/workflows/` |
| Orchestration | Parallel agents on git worktrees, coordinated by an orchestrator | Phase 7 |

---

## 9. Roadmap `[Proposed]`

| Phase | Web concept | Agentic concept | Exit criteria |
|---|---|---|---|
| 0. Foundations | git, GitHub, repo structure | Specs; first `CLAUDE.md` | Blueprint agreed; repo on GitHub |
| 1. Walking skeleton | npm, Next.js, TypeScript, React basics | Plan mode; reading generated code | "Hello" page live on Vercel from a git push |
| 2. Guardrails | Lint, format, types, CI | Hooks; permissions; corrections log | `npm run verify` runs all checks; CI blocks bad PRs; design-rule check exists |
| 3. Content model | Zod schemas, loaders, MDX | Schemas as agent constraints | Photos, videos and academic items load as typed data *(I write this)* |
| 4. One-page shell | Layout, routing, URL state, Tailwind | Screenshot verification; tutor mode | Two modes, fixed index, scrolling panel, deep links |
| 5. Creative mode | Images, lazy loading, IntersectionObserver | Writing own skills (`/add-photos`) | Photo stream + scroll-spy + terminal cursor + YouTube facade; export script live |
| 6. Academic mode + review | GitHub Actions in depth | Subagents; headless PR reviewer | Academic items live; every PR auto-reviewed |
| 7. Orchestration | Light theme (P2) | Parallel agents in worktrees; orchestrator | Light theme built by coordinated agents (tokens, toggle, tests, screenshots in parallel) |

### Repo layout `[Proposed]`

```
portfolio_website/
├── CLAUDE.md
├── docs/            BLUEPRINT.md · FEATURES.md · DECISIONS.md
├── .claude/         settings.json · skills/ · agents/
├── content/         photos.yaml · videos/ · academic/      (data, not code)
├── scripts/         export-photos.ts                       (SSD → public/photos)
├── src/
│   ├── app/         layout.tsx · page.tsx · [mode]/…
│   ├── components/  TopBar · Index · DetailPanel · PhotoStream · VideoFacade
│   └── lib/         content loaders + Zod schemas · scroll-spy
├── public/          photos/ · cv.pdf · fonts/
├── tests/           vitest + playwright
└── .github/workflows/
```

---

## 10. Open questions

None. All design questions were answered on 2026-12-13 (v0.5). Next step: Phase 0.
