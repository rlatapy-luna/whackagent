---
name: wa-validate
description: Your green light on coded task — verifier over whole diff, verdict recorded. GitHub: marks PR ready. Never merges.
---

# /wa-validate

**Your green light on spec, not code.** You tested feature, does what spec says. That statement unlock verification pass: verifier judge *how* written, over whole diff, once.

Read `${CLAUDE_PLUGIN_ROOT}/reference/`: `voice.md` `paths.md` `session-name.md` `findings.md` `problems.md` · arg is display index → + `display.md` · `branch.worktree: true` → + `worktrees.md` · `backlog.provider` ≠ `local` → + `code-github.md` `pull-requests.md` `commits.md` · `backlog.provider` ≠ `local` + `pr.how_it_works: true` → + `how-it-works.md` · `backlog.provider: github` → + `board-github.md` · `backlog.provider: plane` → + `board-plane.md` · `branch.tracks` non-empty → + `tracks.md` · `branch.test_branch: true` → + `test-branch.md` · `verify.recipe` set → + `run-recipe.md` · task has `Mockup:` or `Proto:` line → + `mockups.md`. File already read this session, still in context (earlier skill run, no compaction since) → don't read again.

Wording (screen + reports): **reference/voice.md** — telegraphic, tech terms stay English.

Does **not** set task `done`, never touch git (GitHub provider: its round commits, pushes, marks ticket PR ready — *GitHub provider* below; test branch rebuild, step 10). You probably retest after review touch things — closing separate deliberate step: **`/wa-close`**.

Where it sit: `/wa-task` → `/wa-grill` → `/wa-code` → *you test, `/wa-feedback`, you test again* → **`/wa-validate`** → verifier → *you retest* → **`/wa-close`**.

## Why it's a command and not a step

Review every round burn one verifier per note, review code about to change anyway. Review before you said "yes, that's feature" review wrong feature well. So review wait for exactly one signal — yours — then run once, over everything.

## Do

1. **Resolve task.** Slug or display index, per **reference/display.md → Task indexes**; echo what you resolved. No arg → most recent `review`. Name session per **reference/session-name.md**. Read `.lunabee/agents/config.md` + task file at `{tasks}/<slug>.md` — `{…}` paths from config's `paths:` block, see **reference/paths.md**.
   - `status: in-progress` → code not finished. Say so, don't review half-task.
   - `status: validated` → already reviewed. Code moved since → re-review delta; untouched → nothing to do, closing is **`/wa-close <slug>`**. Exception: `## Review` holds only `review waived — /wa-fast` line → never reviewed: full pass over whole diff, as `review` task (user asked for it). Waived line stays, verdict appended below it.
   - `status: done` / `canceled` → nothing to do.
2. **Be on right branch.** `branch.per_task` or `/wa-autopilot` delivery → work live on `<branch.prefix><slug>`. Not here → say which branch, switch **only after user confirms** (their tree may be dirty). On `lb-test/` branch → **reference/test-branch.md**, *Leaving it*. `branch.worktree: true` → no switch: review in task worktree, recreated from branch if gone (**reference/worktrees.md**).
3. **State what you take as validated** — the `## Acceptance criteria`, listed back in one block. Criterion they know unmet means they wanted `/wa-feedback`, not this: say so and stop rather than review feature still being finished.
4. **Verifier first, then tools + build, in parallel.** Dispatch step 5's verifier in background before any command below: it reads, you build, wall time = slower of two, not sum. GitHub provider, `pr.screenshots: validation`, UI in diff → fetch here too: base didn't move → screenshot agent starts as soon as build + tests below go green (*GitHub provider*, step 3, *Screenshots*).
   - **Project tools** — `tools` entries whose `when` holds `validation`, each `run` as given, whole project, here in main thread (verifier read-only). Failures in diff files → `tool:<name>` findings, severity `major`. Failures in files diff never touched → pre-existing: one line in report, never findings, never fixed. One exception: **stale baseline entry** (tool says entry now passes or matches nothing — archtest) → finding whatever file it names: diff fixed that violation, so this task deletes entry. No such entry → skip, echo nothing.
   - **Build + tests, yourself** — always: `build.command` + `build.test_command` here in main thread, one Bash call (exit codes + warning grep), plus `git diff --stat` against files `## Implementation` and `## Feedback` record. Their `BUILD:` / tests lines = claims from earlier rounds; this run = fact. Red → 🔴 `tool:build` / `tool:tests` finding, failing lines quoted. Files changed that no round records → say so, verifier gets them anyway (scope = diff).
   - **Open build warnings** — always, tools or not. New warnings rounds left open (`WARNINGS:` lines in `## Implementation` and `## Feedback`, not fixed by later round, not accepted in `## Review`) → `tool:build` findings, severity `minor`, same path as tool findings. Verifier never builds: these lines only warnings record.
5. **Dispatch verifier** — point of command. One `wa-verifier`, handed `topics:` (`review.focus`): it runs topic checklist passes itself. Per `/wa-code` step 3 in full.
   - **Scope = cumulative diff**: `branch.base..HEAD` (track task: `<trunk>..HEAD`, **reference/tracks.md**) plus working tree when task has own branch, else every file in `## Implementation` and each `## Feedback` round. Hunks inline.
   - Tool findings never reach it: it starts before step 4's commands. Step 6 merge drops its finding on same `path:line` + same rule as a tool finding.
   - Resume run's verifiers by `agentId` when id still live (hunks + anti-stale warning); fresh spawn otherwise.
   - **`review.keep_patches: true`** → before dispatch, save round input to `{reports}/reviews/<slug>-<round>.patch` (main checkout): first line `# base <full sha of diff base>`, then diff verifier gets (`git diff --binary <base>`, working tree included). Autofix rounds append `-r<n>`. Key off or absent → nothing saved.
   - Any agent's receipt `PROBLEMS:` line (verifier here, screenshot agent below) → **reference/problems.md**.
6. **Check sweep → autofix.** `LENSES:` gap (lens or topic missing or `✗`) → named in report and `## Review` as not reviewed: this pass closes task, so user decides whether that gap matters. Merge tool findings, order by severity, keep lens and `tool:` tags. `review.autofix: true` → fix yourself or through implementer, per **wa-code → 2. Code** (tool findings carry their `run` + `fix` commands: try `fix` first). Fixer checks each verifier finding before fixing (**reference/findings.md**): rejected ones go back to verifier with their evidence, disputed ones leave loop for step 10. Each round: resumed verifier on **fix delta only** (hunks + findings it answers) dispatched first, failing tools + build + tests (yourself, as step 4) meanwhile; loop until clean or no progress, **cap 3 rounds**.
   - **Autofix scope** = fix checkable in code and proven by build + tests (+ step 7 re-drive). Finding whose fix needs reproducing first (device or runtime repro, debugging, root cause unknown) → **leaves loop**: stays open, recommendation `/wa-feedback` (user tests there). Same when step 7 re-drive comes back red: stop, finding open with what re-drive saw. Validation never turns into debugging session.
   - Screenshot agent running (*GitHub provider*, step 3) → fixes wait for its return: same checkout, its builds. Not converging → stop, show what left. Record everything in `## Review` under `validation` round.
7. **Runtime.** `verify.mode: always` and autofix touched code → whoever fixed re-drives app. Any other mode → **say plainly code moved since user tested it** and name files, so nobody treat stale test as proof.
8. **Set `status: validated`** (reflect in `{backlog}`) **only** when your last build + tests run is green (after final autofix round) **and** verdict clean, or user explicitly accepts remaining findings (record which in `## Review`). Red build or tests never accepted away: stays `review`. Otherwise stays `review`. Never `done` here — that's user's second look, not yours.
9. **Refresh `{reports}/<slug>.md`** (main checkout, never worktree) — append `validation` round: tool + verifier findings, what autofix changed, status line `review ✅ clean` or open findings. Report predating this pass otherwise still show unreviewed code.
10. **Report + hand back** — test branch (`branch.test_branch: true`) rebuilt first for task's base (**reference/test-branch.md**; GitHub: after push), its 📍 line in report (**wa-code → Report card**). One of three:
   - **Clean, autofix changed nothing** → code they tested *is* code reviewed. Nothing to retest: *"`/wa-close <slug>` whenever you want."*
   - **Clean, autofix changed code** → list what changed, in their terms. *"Retest, then `/wa-close <slug>`."*
   - **Findings still open** → show severity-ordered, with recommendation per item (fix now / accept and close / spin off `/wa-task`). Disputed ones (**reference/findings.md**) carry both sides, one line each. Don't hand off to `/wa-close` with findings open — say which ones you'd accept. Status stays `review`: next is `/wa-feedback`, then `/wa-validate`. User accepts every finding left → record them in `## Review`, set `validated` (step 8), then `/wa-close <slug>`.

## GitHub provider

`backlog.provider: github`: task file `phase:` plays `status:` (`review` → `validated`). Resolve ticket id (`12`, `#12`, `WA-42`) / index (**reference/code-github.md**, *Ticket id*). One **agent round** (**reference/code-github.md**, *Agent round*): `claim <id> coding` from `review` only once *Do* steps 1–3 and *Entry* (step 1 below) pass — in-progress, branch switch declined, criterion unmet, PR already ready → stop, nothing claimed (exit 3 → someone mid-round, say who, stop). **Every exit after claim without push** (rebase declined or red, user drops round, nothing to push) → `release <id> coding --reset-to review --reason "<why>"`. **Scope = ticket range** (`git diff $start^` + working tree, **reference/code-github.md**, *Squash merge*), not `branch.base..HEAD`: squash-merged parent or stack makes that diff drag in already-landed code. `validated` stays whackagent-internal (task file), board never shows it.

**Clean verdict = ready PR.** Here ticket PR leaves draft; `/wa-close` only merges.

**Plane board** (`backlog.provider: plane`, on lb-board, **reference/board-plane.md**) — same round, card instead of issue: body keeps card link (**reference/board-plane.md**, *PR link*); step 5 hook sets `review`, drops claim, `✅ ready` lands on card — confirm per **reference/board-plane.md**, *Hooks*, *Confirm card moved*.

0. **Hooks version gate** (**reference/code-github.md**, *Hooks version gate*) before claim.
1. **Entry.** `phase: validated`, code untouched since its review: PR draft (validated before this rule, or autofix touched code since user's test) → straight to step 3 readiness, no verifier; PR ready → nothing to do, nothing claimed, say `/wa-close <id>` merges it.
2. **Verify + autofix** — steps 3–7 above.
3. **Clean** (no finding open, or user accepted the rest — step 8) → readiness, same round:
   - **Wiki** — `/wa-wiki` update mode scoped to ticket (ticket-range diff + task file + `wiki:` pages), committed on ticket branch: docs ride ticket PR, never land separately.
   - **Commit** task file (`phase: validated`, `## Review`), autofix code, wiki pages — per **reference/commits.md**.
   - **Base moved** — fetch. PR base (`gh pr view --json baseRefName`) holds commits fork point lacks → rebase ticket range: `git rebase --onto origin/<base> $start^` (plain `git rebase <base>` replays squashed parents' commits). Stacked PR whose parent landed: GitHub retargets once parent branch deleted, else `gh pr edit --base <base>`. Base still another ticket's open branch → leave it: stacked PR goes ready, merges after parent. Conflicts mechanical (wiki index lines, imports, generated files) → resolve yourself; logic → stop and ask with recommended resolution. Rebased → build + tests again, log read for new warnings (**wa-implementer → How you work**, warnings step); red or new warning → stop, back to `/wa-feedback`.
     **Rebase = force-push** → attended run shows one-line plan first (`rebase onto origin/<base>, push --force-with-lease, #42 → ready, reviewers @team`), gets yes; no → skip rebase, push plain (no force) — mergeable check after push catches conflicts. Marking ready without rebase needs no extra confirm: invoking `/wa-validate` is the yes.
   - **Screenshots** — `pr.screenshots: validation` + UI in diff → `wa-screenshot`, delta only (**reference/code-github.md**, *Screenshots*). **Started early**: base didn't move (step 4 fetch) → dispatched in background once step 4 build + tests green (head build warm, checkout free), runs while verifier reviews. Autofix then touched files of shot screens → re-shoot those (`only`) before upload. Base moved → here, after rebase. Findings left open → shots dropped, nothing uploaded. Task has mockup → exported first, handed to it, gaps expected / after said in report (**reference/mockups.md**). Upload (`wa-backlog screenshots … --sha`) right after body refresh below, exit checked (**reference/code-github.md**, *Upload exit checked*). Failed shot or upload never blocks readiness: say so in body.
   - **Close-out = one Bash call.** Body file written first (pane guard checks it before call runs), then `set -e` chain: push → `gh pr edit --body-file` → screenshots upload → `gh pr ready` + reviewers (clean, autofix changed nothing). Each command prints one line. Never one turn per command.
   - **Push** (`--force-with-lease` when rebased), **refresh body** (**reference/code-github.md**, *PR body refresh*) — checklist from final `## Verification`, status line `Ready — validated, verifier clean. Test, then merge — or /wa-close <id>.` (autofix case: below)
   - **Autofix changed code since user's test** → PR stays **draft**, status line `Draft — validated; autofix touched <files> since your test. Retest, then /wa-validate <id> to mark ready.` Next `/wa-validate` = step 1 readiness only.
   - **Autofix changed nothing** → **`gh pr ready <pr>`** + `pr.reviewers` requested, assignees per **reference/pull-requests.md** (`@me` always).
4. **Findings open** (not accepted) → `phase: review`. Commit task file (`## Review`) + autofix code only — no wiki sync, no rebase —, push, refresh body. PR **stays draft**; was ready → `gh pr ready --undo`. Status line `Draft — verifier findings open: <list>. /wa-feedback · /wa-validate.`
5. Hook sets `review`, drops claim; `ready_for_review` comments `✅ ready`. Settle in background, report (step 10) first (**reference/code-github.md**, *Agent round*).
6. **Never wait for CI** (`gh pr checks`): CI gates merge (`/wa-close`), not readiness.

Report (step 10) names PR + state. Hand-back: clean → `Ready #42 — test, then merge on GitHub or /wa-close <id>`; clean, autofix touched code → `Draft #42 — retest, then /wa-validate <id> to mark ready`; findings open → same three-way recommendation, PR draft.

## Interaction with the rest

- **`/wa-feedback` on `validated` task** → code moved after its review: status go back to `review`, task need `/wa-validate` again. Never close on review predating last edit.
- **`review.when: each_round`** → rounds already reviewed; this pass still run, over cumulative diff, and it's one that counts. Short: most findings already fixed.
- **`/wa-autopilot`** runs this command's steps 3–8 itself, unattended, its runtime check standing in for your green light — tasks arrive `validated` (clean) or `review` (findings open). Clean → nothing to do here unless code moved; `/wa-close` after your test.

## Never

- Never mark task `done` — that's `/wa-close`, after user retests reviewed code.
- Never review task user hasn't validated: without their yes, you review feature still moving. Only exception: `/wa-autopilot`, where its green runtime check is the yes.
- Never commit, merge, push, open PR or delete branch — **git belong to `/wa-close`**. Test branch rebuild aside (throwaway `lb-test/` branch, step 10). GitHub provider exception: round-end commit, ticket-range rebase, push to ticket PR, mark it ready when clean or back to draft when findings open (above) — never merge.

## Asking

Every question carry recommended answer + one-line reason — finding worth accepting, branch worth switching, fix worth spinning off. Never bare question.

## Next step

Retest what review changed, then **`/wa-close <slug>`** — it commit, land branch (merge into sprint, PR, or nothing per `close.strategy`) and mark task `done`, wiki synced in same commit. GitHub provider: PR already ready, wiki inside — merge on GitHub, or `/wa-close <id>` merges it for you.