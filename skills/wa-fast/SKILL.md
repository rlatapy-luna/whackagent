---
name: wa-fast
description: One prompt → task created, coded, wiki synced, validated — no grill, no verifier. You test, then /wa-close.
model: opus
effort: medium
---

# /wa-fast

One prompt → one tracked task, coded, wiki synced, `validated`. **No grill, no verifier, no `/wa-validate`.** Code yourself or through implementer, as `/wa-code`. You test, `/wa-close` lands it.

Read `${CLAUDE_PLUGIN_ROOT}/reference/`: `voice.md` `paths.md` `session-name.md` `display.md` `milestones.md` `task-types.md` `problems.md` · `branch.worktree: true` → + `worktrees.md` · `backlog.provider` ≠ `local` → + `code-github.md` `pull-requests.md` `commits.md` · `backlog.provider` ≠ `local` + `pr.how_it_works: true` → + `how-it-works.md` · `backlog.provider: github` → + `board-github.md` · `backlog.provider: plane` → + `board-plane.md` · `branch.tracks` non-empty → + `tracks.md` · `branch.test_branch: true` → + `test-branch.md` · `verify.recipe` set → + `run-recipe.md` · task has `Mockup:` or `Proto:` line, or user gives mockup (Figma link, image) → + `mockups.md`. File already read this session, still in context (earlier skill run, no compaction since) → don't read again.

Wording (screen + reports): **reference/voice.md** — telegraphic, tech terms stay English.

For small, clear change user wants now, still tracked: task file, backlog line, report, wiki. Price: spec written by you, not grilled; code reviewed by nobody. Fuzzy or big → `/wa-task` → `/wa-grill` → `/wa-code`.

`/wa-fast <prompt>` — prompt = what to build, free text. Read `.lunabee/agents/config.md`, `{wiki}/index.md`, backlog (`{backlog}`, or `wa-backlog list` under GitHub or Plane) first. `{…}` paths per **reference/paths.md**.

## Do

1. **Gate.**
   - No prompt → say `/wa-fast <what to build>`, stop.
   - Prompt names existing task (slug, display index, ticket id), or backlog already holds same feature → never duplicate: say which, suggest `/wa-code <#>` (or `/wa-grill <#>` when not grilled), stop.
   - **Too big** — several features, spec document (file, URL, several sections), or `large` by **wa-task → Do** sizing → propose `/wa-task <prompt>` (recommended: cut, grilled, reviewed — the two safety nets this path drops matter most at that size). Continue as one task only on explicit yes.
2. **Task.** Per **wa-task → Do** steps 2–4 (title, slug, glossary, task file, backlog line), with:
   - `## Context / Decisions` — prompt in user's words, tightened. Then decisions you settle from code + wiki — where it lives per architecture module (`review.modules`, **reference/paths.md**), what it reuses, behavior prompt leaves open — each tagged `(fast assumption)`, ground cited in line. Mockup in prompt → `Mockup:` lines (**reference/mockups.md**, *Record*).
   - `## Acceptance criteria` — 1–5 observable checks, only what prompt states or plainly implies (YAGNI). No runnable surface (pure lib/logic) → one line naming tests that prove it.
   - `grilled: false`, `size` estimate, `type` inferred (**reference/task-types.md**), `milestone` per **reference/milestones.md**, `sprint` empty unless user names one, `wiki:` pages it touches — wiki-worthy only (**wa-wiki → Update mode**).
   - **No prioritization pass**: task goes straight to work, line under **In progress**, never Todo.
   - **Product intent unknown** and two readings build different things (who sees it, copy, behavior) → one question per **wa-grill → Question format**, before coding. Anything else → never ask: assume, tag.
   Echo `→ login-apple · 🟢 quickwin · type feature · 2 criteria`. Name session per **reference/session-name.md**.
3. **Branch** — **wa-code → 0. Branch** in full (`branch.per_task`, sprint base, dirty tree, worktree). Set `status: in-progress`.
4. **Plan + code** — **wa-code → 1. Plan** and **wa-code → 2. Code** in full: task skills, bricks, yourself or one `wa-implementer` kept alive, runtime proof per `verify.mode`, `PROBLEMS:` per **reference/problems.md**. `RESULT: blocked` → stop and ask the `BLOCKED:` question with your recommendation.
5. **No verifier** — **wa-code → 3. Verify** skipped whatever `review.when`. `## Review` gets one line: `review waived — /wa-fast, no verifier. /wa-validate runs one on demand.` Line = fast-task marker: `/wa-feedback`, `/wa-validate`, `/wa-close` read it. Never edit or drop it.
6. **Wiki** — **wa-wiki → Update mode** scoped to this task (diff + task file + `wiki:` pages), as `/wa-close` step 2b. Local: pages stay uncommitted, `/wa-close` commits them with task. Nothing worth it → `wiki: nothing to sync`.
7. **Validated** — only on your own green build + tests (**wa-code → 2. Code**, *Check receipts*); red → `status: review`, failing lines in card. Green → `status: validated`, backlog line under **Validated**. Save `{reports}/<slug>.md`: card + full file/folder list, fast assumptions, open new warnings. Test branch (`branch.test_branch: true`) → rebuild per **wa-code → 4. Report**.
8. **Report** — **wa-code → Report card**, three changes: status line ends `review waived (/wa-fast)`; wiki line after it (`wiki: [[auth]] updated` / `wiki: nothing to sync`); `Fast assumptions (N)` block after card, one line each, product intent first. Open new `WARNINGS:` named plainly: no verifier turns them into findings later.
   Next: test where 📍 line says. Matches → **`/wa-close <slug>`**. Notes → **`/wa-feedback <slug>`** (stays fast: back to `validated`, no review owed). Review wanted anyway → **`/wa-validate <slug>`**.

## GitHub provider

`backlog.provider: github` — rules **reference/code-github.md** + **reference/board-github.md**. Board stays truthful: agent claims only `grilling` and `coding`, hooks set the rest. Fast path walks every state in one run, no stop between.

**Plane board** (`backlog.provider: plane`, on lb-board, **reference/board-plane.md**) — same steps, card instead of issue: step 2 `create` without `--size`; step 3 plain branch (**reference/board-plane.md**, *Ticket branch*); step 5 PR body carries card link, never `Closes` (**reference/board-plane.md**, *PR link*); every hook move confirmed per **reference/board-plane.md**, *Hooks*, *Confirm card moved*.

0. **Hooks version gate** (**reference/code-github.md**, *Hooks version gate*) before first claim.
1. **Gate** — *Do* step 1 against `wa-backlog list` (row looks close → `get` → `description`, **reference/code-github.md**, *Ticket description*).
2. **Create** — `wa-backlog create --title … --summary … --size … [--milestone …] --note "<prompt>"` per **wa-task → GitHub provider**. Ticket lands `todo`, bottom of board: no reorder.
3. **Spec** — `claim <id> grilling`, branch linked to issue per **wa-grill → GitHub provider** step 2, task file `{tasks}/<id>-<slug>.md` (GitHub frontmatter, content per *Do* step 2), commit `task: spec <#id> <slug>` (**reference/commits.md**), push `-u origin`. Hook sets `grilled`, drops claim — confirm as **wa-grill → GitHub provider** step 4. First push = outward-facing → one-line plan for whole run (`#12 created · spec + code on feature/12-login-apple · PR ready → main`) + yes, once, before it.
4. **Code** — `claim <id> coding` (exit 3 → taken since step 3: say who, stop). **wa-code → 0b. GitHub provider** steps 4–5 (`phase: in-progress`, track check), then *Do* steps 4–6 here: bricks posted as ticket comment (**wa-code → 1. Plan**), no verifier, wiki pages committed on ticket branch. **No push mid-round.**
5. **Deliver ready** — own green build + tests first (**wa-code → 2. Code**, *Check receipts*; red → `phase: review`, PR stays draft, failing lines in body). `phase: validated`, waived line in `## Review`. Commit code + task file + wiki per **reference/commits.md**, push once, open PR per **reference/code-github.md**, *Draft PR* + **reference/pull-requests.md**, settle (**reference/code-github.md**, *Agent round*). Then **`gh pr ready <pr>`**, `pr.reviewers` requested, assignees per **reference/pull-requests.md**. Body status line `Ready — /wa-fast, no verifier. Test, then merge — or /wa-close <id>.` Screenshots: `each_round` → final-state shots from whoever coded; `validation` + UI in diff → `wa-screenshot` before push (**reference/code-github.md**, *Screenshots*). Mockup → Expected column (**reference/mockups.md**). Upload exit checked (*Upload exit checked*). Failed shot or upload never blocks: say so in body.
6. **Blocked / user drops it** — release what you hold: grilling per **wa-grill → GitHub provider** step 5, coding per **wa-code → 0b. GitHub provider** step 8. Nothing pushed yet → offer `wa-backlog cancel <id> --reason "/wa-fast dropped"` (recommended: yes — ticket holds nothing), only on yes.

Report header shows `<#id>` + PR URL. Next: test, then merge on GitHub or `/wa-close <id>`; notes → `/wa-feedback <id>`.

## Asking

Every question — too-big gate, product intent, `BLOCKED:` — carries recommended answer plus one-line reason, format **wa-grill → Question format**. Never bare question.

## Never

- Never run verifier — waived by command choice; `/wa-validate` runs one on demand.
- Never grill — no interview; only question allowed is product intent (step 2).
- Never commit on local provider — `/wa-close` commits code + wiki. GitHub provider: spec commit (step 3) + delivery commit (step 5) only.
- Never set `done`, never merge. Shared board: never set `grilled`, `review` or `done` — hooks.
- Never write to literal `.lunabee/agents/` path when config `paths:` points elsewhere.

## Next step

Test it. Matches → **`/wa-close <slug>`** (GitHub: merge on GitHub or `/wa-close <id>`). Notes → **`/wa-feedback <slug>`**. Review wanted → **`/wa-validate <slug>`**.
