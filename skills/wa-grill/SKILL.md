---
name: wa-grill
description: Grill one task until clear — interview down design tree, architecture included, write acceptance criteria. Clarity before code. --afk: full grill, answers itself, tags assumptions.
---

# /wa-grill

One task, fuzzy → grilled: decisions settled, acceptance criteria written, ready for `/wa-code`. Clarity before code. Tasks come from **`/wa-task`**, which creates them and suggests this command — never starts it.

Read `${CLAUDE_PLUGIN_ROOT}/reference/`: `voice.md` `paths.md` `session-name.md` `task-types.md` `blockers.md` · arg is display index → + `display.md` · `backlog.provider` ≠ `local` → + `code-github.md` `commits.md` · `backlog.provider: github` → + `board-github.md` · `backlog.provider: plane` → + `board-plane.md` · `branch.worktree: true` → + `worktrees.md` · `branch.tracks` non-empty → + `tracks.md` · user, spec or ticket gives mockup (Figma link, image) → + `mockups.md`. File already read this session, still in context (earlier skill run, no compaction since) → don't read again.

Wording (screen + reports): **reference/voice.md** — telegraphic, tech terms stay English.

## Do

0. **Resolve task.** Slug, display index or ticket id (`12`, `#12`, `WA-42`) per **reference/display.md → Task indexes**, echo `3 → sync-offline`. No arg → top `todo` not grilled (GitHub: top unclaimed `todo`). Free text instead of task → that's a new task: run **`/wa-task`** with it, then grill the task it created (user asked for grill). Name session per **reference/session-name.md**.
   - Already `grilled: true` (GitHub: `grilled`) → say so; re-grill only on yes (recommend: no — unless scope changed since).
   - Past `todo` / `grilled` (coding started; GitHub: `coding`, `review`) → stop: changes now go through `/wa-feedback`.
1. **Read** `.lunabee/agents/config.md`, `{wiki}/index.md`, task file (GitHub / Plane: ticket's whole `description` via `wa-backlog get <id>`, never `summary` alone — **reference/code-github.md**, *Ticket description*). `{…}` paths per **reference/paths.md**. `## Context / Decisions` holds what `/wa-task` left: user idea, or **spec excerpt** with `Open for grill` points.
2. **Grill.** Invoke **grill-me** skill (absent → run interview inline, per *Question format*; `--afk` → per *AFK*): interview user relentlessly down design tree, one question at time. Resolve scope with **YAGNI** — push back on speculative. Question answerable from code → **go read code** (targeted Grep/Glob, scoped to feature). Never ask user what project already tells you.
   - **Start from what task already says.** Spec excerpt → ask its `Open for grill` points and what it leaves open, never re-ask what it states. Ticket `description` → list every point it states (each bullet, each link, each image) before first question; grill covers each, or records why it drops one. Link holds what decision needs (repo to copy, page to update) → open it, never guess from its URL.
   - **Glossary terms.** `{wiki}/glossary.md` exists → decisions and criteria name things by its terms (screens by `Screens` name). User names new thing or second word for listed one → propose row *"add `+ Term — means` to glossary? (recommended: yes — next task, review and PR use same word)"*; second word for listed term → recommend listed term, new word under `Never`. On yes `Glossary: + <row>` in `## Context / Decisions` (`/wa-wiki` writes it).
   - **Proto** (optional) — UI-heavy task (new screen, layout or flow hard to settle in words) → offer **`/wa-proto`** once: *"proto it before settling layout? (recommended: yes — screen decided on a picture, not on words)"*. Yes → runs inside grill, hands back `Proto:` line + decisions it settled, step 3 writes them in `## Context / Decisions`. Other tasks → never offered.
   - **Mockup** — UI built from Figma frame or image → `Mockup:` line per screen state (**reference/mockups.md**, *Record*); PR then shows it beside result. Task says `from the Figma` with no link → ask for it.
   - **Prior art before build.** Decision heads toward hand-rolled integration, bridge, SDK wrapper, parser or protocol client → search existing libraries first (package registry, official SDK docs, GitHub). Claimed support unclear → read source: stub full of `TODO()` ≠ support. Record survey in `## Context / Decisions`, one line per candidate, why fits or not. Nothing fits → say so, custom build decided on record. Never grill *how to build X* before *does X exist*.
   - **Every question carries recommendation. No exception.** See *Question format* — bare question is bug, not style choice.
   - **Track** — only when `branch.tracks` non-empty (**reference/tracks.md**). Scope belongs to track, task not on it (or the reverse) → **first question**, suggest move with reason; yes → `set-field <id> milestone <m>`. Task ports track work to base → `ported-from: #<pr>` in task file, grill what gets stripped. Task lands track → `lands: <track>`, grill flag, migrations, what stays dark.
   - **Cover architecture.** Grill must settle *where this lives*: which feature/folder, what new files/folders, how fits architecture module (group by feature, proper nesting — not flat), which layer boundaries touch. Read architecture module(s) from `review.modules` (**reference/paths.md**) first, so grill against real rules — path-scoped groups: those matching paths task names, every group when none named yet or task spans platforms.
3. **Write** into task file:
   - `## Context / Decisions` — resolved decisions. Replaces idea / excerpt; keep excerpt's source ref line.
   - `## Acceptance criteria` — observable checks meaning "done" (what appears on screen, what input must produce). These drive the implementer's runtime checks and the verifier's correctness lens; keep concrete, YAGNI. Skip only for tasks with no runnable surface (pure lib/logic).
   - `size` re-estimated from what grill surfaced: `quickwin` (🟢, hour or less), `medium` (🟡), `large` (🔴, multi-session / probably split). `wiki:` pages it touches, pages to create — only for wiki-worthy change (**wa-wiki → Update mode**), else empty; never plan wiki line for local fix. `grilled: true`.
   - `title` / `summary` wrong now → fix per **reference/voice.md → Titles and summaries** (slug stays).
   - `type` — set or refined by test in **reference/task-types.md** on what grill surfaced (GitHub: written here first). Changed → echo `→ type bug (was improvement)`.
   - Dependencies settled → `depend <id> --on <x>` (local: `blocked_by:`, **reference/blockers.md**).
4. **Too big?** Grill surfaced several features → propose split, one line (`⚠️ 3 features — split?`), only on yes: this task → **`split <id>`**, becomes root of sprint named after its title (kebab-case). Children through **wa-task → Spec** (cut rules, excerpt = decisions settled so far), all in that sprint. Task already in sprint → `split` exit 4: children join that sprint, this task `canceled`.
5. **Place** — local: **wa-task → Prioritization pass**, default quiet run, focus = this task. GitHub: nothing — board order shared, never automatic.
6. **Next**: `/wa-code <#>` (**reference/voice.md → Next line**). `--afk` → assumptions report first (*AFK*).

**Quick win** — user flags trivial: no interview. Local → task stays `grilled: false` (`/wa-code` warns, proceeds on yes). GitHub → still claim, minimal spec (context one line, 1–3 acceptance criteria from title + `description`, every point it states), push: coding claim needs `grilled`, only pushed spec gets there. Not *AFK*: that one grills in full.

## AFK

`--afk` (`/wa-grill 12 --afk`) — user away, full grill anyway. Same steps, same depth, same spec as attended run: every question of design tree still asked, answered by you instead of user. Not *Quick win*: no step skipped, no thin spec.

- **No grill-me.** It interviews user. Run interview inline, one question at time, each answered per *Question format*: read code + wiki first, cite ground, YAGNI, most reversible option.
- **Tag every answer** in `## Context / Decisions`: `(afk assumption)` after decision, ground cited in line (convention, file read, wiki page). Product intent nothing in project settles (who sees it, what copy says, which behavior user wants) → least-risk, most reversible option, tagged `(afk assumption · product intent)`: guess, user must confirm. Decision task already states (user idea, spec excerpt) → untagged: user's, not yours.
- **Board or scope change → never applied, kept for user:**
  - Already grilled (step 0) → stop: re-grill needs yes.
  - Track move (step 2) → ticket stays put, move proposed in report.
  - Proto → never offered (needs eyes). UI-heavy → report suggests `/wa-proto <#>` before `/wa-code`.
  - Glossary row → recorded as attended (`Glossary: + <row>`), tagged.
  - Split (step 4) → no split. Task kept whole, `⚠️ 3 features — split?` in report.
- **Stops stay stops** — claim exit 3 / 4, dirty tree, coding started: say why, stop. Never wait on answer.
- **Writes as attended** — `grilled: true`, dependencies, GitHub commit + push (hook moves ticket to `grilled`).
- **Report** before next line: `AFK assumptions (N)`, one line each, `product intent` ones first. Wrong one → user edits decision in task file, or re-grills (`/wa-grill <#>`).

`/wa-autopilot` grills same way (**wa-autopilot → 0. Grill — claim first**), two differences: tag `(autopilot assumption)`, and product intent → releases ticket back to `todo` with `BLOCKED:` reason, never guesses: code follows, nobody reads guess before it ships.

## GitHub provider

`backlog.provider: github` — rules in **reference/code-github.md** + **reference/board-github.md**. Same grill, same task file content; what changes is where it goes and who may touch it.

**Plane board** (`backlog.provider: plane`, on lb-board, **reference/board-plane.md**) — same steps, card instead of issue: step 2 plain branch (**reference/board-plane.md**, *Ticket branch*), no issue body spec, fork point after `stray_sprint` check (**reference/board-plane.md**, *Sprint*); step 3 no `set-field` (user edits title in Plane), `depend` as GitHub (Plane relations, add-only); step 4 hook moves card to `grilled`, drops claim — confirm per **reference/board-plane.md**, *Hooks*, *Confirm card moved* (card stuck → receiver's delivery log, never set state); step 6 `split` as GitHub — card becomes sprint root (parent work item `lb-sprint`), children join its cycle through `create --sprint` (**reference/board-plane.md**, *Sprint*).

1. **Claim** → `wa-backlog claim <id> grilling` — from `todo`, or from `grilled` for re-grill (yes from step 0). Exit 3 → `<#id> grilled by <agent> since <time>` (or coded by — someone took it first) — stop, suggest next `todo`. Exit 4 → state neither, say which, stop.
2. **Branch** → fork point per `/wa-code` step 0 (`branch.base` — track ticket: its trunk, **reference/tracks.md** — or `sprint/<sprint>` when ticket has sprint). Dirty tree → stop and ask (worktree mode: doesn't apply). Track question (step 2) asked first when it applies — fork point depends on answer. Create it **linked to issue**, right away: `gh issue develop <id> --name <branch.prefix><id>-<slug> --base <fork point> --checkout` — `branch.worktree: true` → `--checkout --worktree {worktrees}/<id>-<slug>` (both: `--worktree` alone fails, `--checkout` lands in worktree, main checkout stays put — **reference/worktrees.md**), spec written and pushed from there. GitHub creates remote branch at fork point and lists it under issue **Development** — visible from first minute. Only way to link: branch created any other way (plain `git checkout -b`, then push) can never be linked afterwards. Empty branch push moves nothing (hook needs spec). **Re-grill** → branch exists: `wa-backlog branch <id>`, fetch, check out (worktree: reuse or add on it), never `gh issue develop` again; spec rewritten in place. **Re-grill, no branch** (spec in issue body, **reference/board-github.md**, *Spec in issue body*) → first-grill path above (`gh issue develop`, first commit `task: grill <#id> <slug>`); `## Context / Decisions` notes issue-body criteria it supersedes.
3. **Grill** (step 2), **write** `{tasks}/<id>-<slug>.md` from `${CLAUDE_PLUGIN_ROOT}/templates/task.md` with GitHub frontmatter: `issue: <id>`, `phase:` empty, `type:`, `wiki:`, `note:`, `created:`. Title/summary/size/sprint → `wa-backlog set-field` / GitHub issue, never file. Dependencies grill settled (`Depends on <#x>` in `note:`) → **also** `wa-backlog depend <id> --on <x>[,<y>]` at once, so issue Relationships show blocking graph. Split children blocked by sibling they build on → same verb. `## Acceptance criteria` **must** be non-empty — hook reads it as proof grill finished.
4. **Commit + push, once, at end.** Commit only task file + proto sources its `Proto:` lines name (`{wiki}/protos/`, **wa-proto → Never**) + images its `Mockup:` lines name (`{wiki}/mockups/`) (`task: grill <#id> <slug>`; re-grill on existing branch: `task: re-grill <#id> <slug>` — first grill commit stays ticket range start), author per **reference/commits.md**, push `-u origin`. Never push mid-grill. Hook moves ticket to `grilled` and drops grilling claim — confirm with `wa-backlog get <id>` (wait ~30 s, re-read once; still `grilling` → say hook late, check Actions run, never set state yourself).
5. **Abort** (user drops mid-grill) → `wa-backlog release <id> grilling --reset-to todo --reason "<why>"` (re-grill: `--reset-to grilled` — branch existed → kept, old spec still on it; no branch before → spec still in issue body), delete branch if spec never pushed — local, plus remote one `gh issue develop` created (`git push origin --delete <branch>`: holds only fork point).
6. **Split** (step 4) → parent: `release <id> grilling` (spec never pushed → delete its branch, local + remote, as *Abort*), then **`wa-backlog split <id>`** → issue becomes sprint root (`lb-sprint`, off board, number/history/milestone kept), prints `sprint`. Children = new tickets via `/wa-task` create, `--sprint <that name> --milestone <parent's>` (split replaces parent, not new scope) → its sub-issues. Comment on root linking children. Never close root: hooks close it when sprint lands. Exit 4 already in sprint → children `--sprint <parent's sprint>`, parent closed `not planned` with comment linking children. Exit 4 name clash → say which sprint, ask user to retitle parent.

## Question format

**Never ask bare question.** Every grill question ships with answer you'd pick and why. User job: confirm or correct — not design feature from blank prompt. Not "when you have opinion": always.

```
**Where does the token live?**
→ **Recommended: Keychain.** Refresh token survives reinstall-less relaunch, and
  UserDefaults would put it in plaintext backups.
  Alt: in-memory only — safer, but user re-logs at every cold start.
```

Rules:

- **Recommendation, then one-line why.** Why makes it reviewable — naked "I'd do X" gives user nothing to push against.
- **Name alternative you rejected** when real one exists, one line. Shows fork actually considered.
- **Options differ by mechanism** → sketch under each (**reference/voice.md → Sketch**).
- **Cite ground.** Recommendation follows from something concrete: convention module, existing code you read, acceptance criteria, YAGNI. Never coin flip dressed as advice.
- **No basis to recommend?** Still recommend: give least-risk / most-reversible default, say plainly what you'd need to know to be sure. "It depends on your product intent" alone is non-answer — pick cheapest-to-undo option, flag as guess.
- **One question at a time.** Recommendation attached to each. Batch of five bare questions = exact failure this rule stops.
- Same rule for any question outside grill — `/wa-task` cut proposal, architecture forks, `BLOCKED:` questions from subagents, `/wa-feedback` triage doubts.

## Stop and ask

Whole skill about no guessing. User answers leave contradiction → surface it, no paper over. `--afk`: guesses allowed only tagged (*AFK*); sources contradict (spec vs code) → pick per *Question format*, tag, name contradiction in report.

## Never

- Never create task from nothing — `/wa-task` creates, grill clarifies.
- Never code, never commit code — only task file + its proto and mockup sources (GitHub step 4).
- Never write to literal `.lunabee/agents/` path when config `paths:` points elsewhere.

## Next step

**`/wa-code <#>`** on grilled task (or `/wa-autopilot <#,#>` for quick wins).
