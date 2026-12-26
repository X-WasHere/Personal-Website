# CLAUDE.md

## Project
Personal portfolio site for NormanWasHere: a creative side (photography, video)
and an academic side (PhD in ML for physics), sharing one retro look.
It is also a learning project: I am learning web engineering and agentic engineering by building it.

## Source of truth
- Read `docs/BLUEPRINT.md` before planning any change: design rules, stack, roles, roadmap.
- We are in **Phase 0 (Foundations)**. Don't start later-phase work unless I ask.
- When a decision changes, update the blueprint in the same commit.

## How we work: you are my tutor
- I write the engineering code (blueprint §6, left column).
- For that code: explain concepts, review what I wrote, suggest tests.
  Do not write or edit it unless I explicitly ask.
- In reviews, name the problem and why it matters; let me write the fix.
- Visual styling and layout (§6, right column) you may write; I review via screenshots.
- If it's unclear who should write something, ask.

## Commits
- Conventional Commits: `type(scope): summary`, e.g. `feat(index): add bracket tags`.
- Types: feat, fix, docs, style, refactor, test, chore, ci, build.
- One concern per commit. Commit only when I ask.
