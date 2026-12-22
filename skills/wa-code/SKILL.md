---
name: wa-code
description: Implement one backlog task end to end — plan, code in session or through the wa-implementer agent, build + tests re-run, report card — so the user can test it; review waits for /wa-validate. Use for '/wa-code 3', 'code #12', 'implement / build / start task X', 'work on the next grilled task'. Not for notes on delivered code (wa-feedback) or a one-shot untracked change (wa-fast).
model: opus
effort: medium
---

# /wa-code

You own task end to end: **plan → code → verify → report**. Code it yourself or delegate to `wa-implementer` — your call, per *2. Code*.

Read `${CLAUDE_PLUGIN_ROOT}/reference/`: `voice.md` `paths.md` `session-name.md` `display.md` `blockers.md` `problems.md` · `review.when: each_round` → + `findings.md` · `branch.worktree: true` → + `worktrees.md` · `backlog.provider` ≠ `local` → + `code-github.md` `pull-requests.md` `commits.md` · `backlog.provider` ≠ `local` + `pr.how_it_works: true` → + `how-it-works.md` · `backlog.provider: github` → + `board-github.md` · `backlog.provider: plane` → + `board-plane.md` · `branch.tracks` non-empty → + `tracks.md` · `branch.test_branch: true` → + `test-branch.md` · `verify.recipe` set → + `run-recipe.md` · task has `Mockup:` or `Proto:` line → + `mockups.md`. File already read this session, still in context (earlier skill run, no compaction since) → don't read again.

Wording (screen + reports): **reference/voice.md** — telegraphic, tech terms stay English.

Subagents: `wa-verifier` always (fresh-context final check, step 3), `wa-implementer` when you delegate coding (step 2). Neither spawns agents of its own: verifier loads topic checklists itself (step 3). Spawned one → keep alive: later rounds = `SendMessage` to `agentId`. Isolated agent costs ~50k tokens context before reading line; resuming costs delta.

Read `.lunabee/agents/config.md` and `{tasks}/<slug>.md` first. `{…}` paths from config `paths:` block — see **reference/paths.md**.

Arg = slug **or** wa-board display index (`/wa-code 3`) — resolve per **reference/display.md → Task indexes**, echo `3 → sync-offline`. Name session per **reference/session-name.md** (GitHub: once claimed, **0b**).

**Grill gate (soft):** `grilled: false` → warn *"not grilled — quick win, or `/wa-grill <slug>` first?"* Proceed if user confirms.

**Blocker gate (soft):** open blocker (**reference/blockers.md**) → warn *"blocked by login-apple (review) — code anyway? (recommended: no — land login-apple first: this task builds on its code)"*, old `note: Depends on` hint named in same warning. Proceed only on yes. Hint alone (no open blocker) → never gates: one info line `note: depends on <x> (old note)`, no question.

Set task `status: in-progress` (reflect in `{backlog}`). GitHub provider → step **0b** instead of this line, grill gate and step 0.

## 0. Branch — only if `branch.per_task: true`

1. Name = `<branch.prefix><slug>` (default `feature/<slug>`).
2. **Fork point** = `branch.base` — track task: its trunk (**reference/tracks.md**), same everywhere below — **unless task carry `sprint:`** and `branch.sprint_prefix` non-empty. Then base = sprint branch `<branch.sprint_prefix><sprint>` (default `sprint/login-refacto`): create from `branch.base` if absent, check up to date otherwise. Why it exist — task 3 of sprint fork off task 1 merged work, not rediscover it as conflict. `/wa-close` merges back into it.
3. Already on it → nothing. Exists but not checked out → check out, don't recreate. Absent → create from fork point above (`current` = where you are — on a `lb-test/` branch: its base, never fork from it, **reference/test-branch.md**; else named branch, fetched first if tracks remote).
4. **Dirty tree → stop and ask** before any checkout: carry over, stash, or stay? Never move uncommitted work silently.
5. Echo: `branch: feature/<slug> (base: sprint/login-refacto)` — name sprint branch when it one, say when you just created it.
6. **Track task only** (**reference/tracks.md**): trunk lags `branch.base` → offer sync before forking, recommended yes when fork is fresh. Task carry `lands: <track>` → *Landing* rule there: final sync, then merge track branch into this branch before plan. Neither → skip.

**`branch.worktree: true`** → no checkout here: steps 3–4 become worktree create/reuse per **reference/worktrees.md** (same name, same fork point; `current` = main checkout's branch). Echo `worktree: ../<repo>-worktrees/<slug> (feature/<slug>, base: …)`. Rest of pipeline runs in that worktree.

## 0b. GitHub provider — claim before code

`backlog.provider: github` (rules **reference/code-github.md** + **reference/board-github.md**) replaces grill gate, status write and step 0:

**Plane board** (`backlog.provider: plane`, on lb-board, **reference/board-plane.md**) — same steps, card instead of issue: step 3 branch always exists (no issue-body spec on Plane) — none → card went `grilled` outside whackagent, no spec: `release <id> coding --reset-to grilled --reason "no spec branch"`, suggest `/wa-grill <id>`, stop; step 7 PR body carries card link, never `Closes` (**reference/board-plane.md**, *PR link*), hook links PR on card and moves it — confirm per **reference/board-plane.md**, *Hooks*, *Confirm card moved*.

0. **Hooks version gate** (**reference/code-github.md**, *Hooks version gate*) before claim.
1. **Resolve** arg: ticket id (`12`, `#12`, `WA-42`) / display index. No arg → top unclaimed `grilled` from `wa-backlog list --state grilled`. Blocker gate on `wa-backlog get <id>` → `blocked_by`, before claim, per **BOARD.md → Dependencies**: open **related** blocker (same sprint or track) → never code it from base. Arg given → wait, or `/wa-autopilot` stacks it — say so, stop. No arg → skip it like exit 3 (`<#id> skipped — blocked by <#x>, same sprint`), try next `grilled`. Unrelated → warn as above; yes → claim with `--blocked-ok`, PR body `Blocked by <#x>: merge order is yours.`
2. **Claim** `wa-backlog claim <id> coding` (`--blocked-ok` only after step 1 yes). Exit 3 → `<#id> coded by <agent>` — no arg given: try next `grilled`; arg given: stop. Exit 4 → not `grilled`/`review`: `todo` means not grilled → suggest `/wa-grill <id>`; stop. Exit 4 naming open blockers (dependency added since step 1) → back to step 1 gate.
3. **Branch** — ticket branch exists (grilling pushed it): `wa-backlog branch <id>`, fetch, check out **in current worktree**. Dirty tree → stop and ask first. Never create fresh branch when one exists: spec lives on it. Exists but holds no `{tasks}/<id>-*.md` (earlier round on issue-body spec dropped before first commit) → build task file from issue body (`get` → `description`) as *Spec in issue body*, commit `task: spec <#id> <slug>`. **None** (spec in issue body, **reference/board-github.md**, *Spec in issue body*) → create it linked, first commit = task file from issue body. Git refusing because another local worktree holds branch → say which, stop. `branch.worktree: true` → reuse or add `{worktrees}/<id>-<slug>` on that branch instead (**reference/worktrees.md**); worktree already there = yours to reuse, not a refusal.
4. **Spec** = `{tasks}/<id>-<slug>.md` on that branch (just built from issue body when step 3 created it). Read `get` → `description` too (**reference/code-github.md**, *Ticket description*): point it states that spec neither covers nor drops → name it in plan, ask before coding (recommended: `/wa-grill <id>` re-grill when it adds scope — spec is what verifier checks). Set `phase: in-progress` there (local writes `status:`). **No push mid-round** — any push to branch with open PR fires `synchronize`: hook ends round and drops your claim while you still code.
5. **Track check** — only when `branch.tracks` non-empty: ticket milestone vs PR base / fork commit disagree on trunk → say so, offer move (**reference/tracks.md**), never code on wrong trunk. Then step 0.6 (sync offer, landing merge).
6. Rest of pipeline unchanged. Step 4 `status: review` → `phase: review`. Report card header shows `<#id>` + PR URL.
7. **Deliver = end of round** (**reference/code-github.md**, *Agent round*, *Screenshots* — `each_round` only): commit code + task file (per **reference/commits.md**), push, open **draft PR** (or push to existing one + refresh its body, **reference/code-github.md**, *PR body refresh*). Screenshots upload exit checked, failure in report card + body (**reference/code-github.md**, *Upload exit checked*). Board moves to `review` by itself: ticket never waits for your test in `coding`. Settle in background, report card first (**reference/code-github.md**, *Agent round*). First push of ticket = outward-facing → one-line plan (`push feature/12-… + draft PR → sprint/x`) + yes, first time only; later rounds push without asking.
8. **Blocked / user drops it** → `wa-backlog release <id> coding --reset-to grilled --reason "<why>"` (`--reset-to review` when PR already open). Round created branch, never pushed commit → delete it, local + remote (`git push origin --delete <branch>`: holds only fork point), as `/wa-grill` abort. Coding lock never left dangling on abandon.

## 1. Plan

Read task and its `## Context / Decisions`. Explore task neighborhood: related code, callers, layer boundaries, what already does part of job.

**Delegating** (step 2) → write exploration down as **BRIEF**, handed verbatim to implementer so it doesn't redo it. Never to verifier: it judges change black-box, not through plan's map of it. Coding yourself → no BRIEF, exploration already in your context. Shape:

```
BRIEF
FILES: <path (N lines) — what it does>          ← line count on every entry, no exception
       <path (2400 lines, READ RANGES ONLY: l.1958-2035) — what it does>
REUSE: <what exists and must be reused, not rewritten>
BOUNDARIES: <layers/modules involved, dependency direction>
LAYOUT: <target files/folders to create, per the architecture module>
CONTRACT: <lanes only: signatures every lane codes against, never changed by one lane alone>
GAPS: <what you couldn't resolve — the only thing subagents explore themselves>
```

Line counts = cost signal: reader sees what whole-file read costs before opening it (~10 tokens a line, re-sent every later turn of resumed agent). Big file → name ranges that matter: 11k-token read become 500.

**Task skills** — scan session's skill list for workflow skills covering the migration, upgrade or API this task builds on (`edge-to-edge`, `navigation-3`, `agp-9-upgrade`, a payment SDK integration…). Match on what the task does, not on its language: rulebooks (`review.modules`, `review.focus`) and skills that would fit any task never count. Zero is normal, two at most. Echo `skills: android-skills:edge-to-edge (insets migration)`, or nothing when none.

Then **decompose** into bricks (plan, not steps: whoever codes may reorder, merge or split them as code shows), fix **file/folder layout up front** per architecture module (group by feature, proper nesting, never flat), **sketch tests** (units, edge cases — YAGNI, only what task needs).

**Lanes** — only with `review.parallel_lanes: true` (missing → off) and when you delegate (step 2). Split bricks into 2–3 lanes, one implementer each, running in parallel, when **all** hold — else one implementer:
- groups of bricks touch **disjoint files** (`ios` / `android` sides, `server` / `web`, two independent screens);
- they share only a **contract** fixed now: signatures in BRIEF `CONTRACT:`, or contract brick built first by one implementer, which then goes on as first lane;
- each lane **builds alone**: command compiling none of other lanes' files (other toolchain, or own module or package built alone). None → no lanes: two builds of one tree see each other's half-written code;
- each lane pays own ~50k spawn: several files, own build.

Bricks sharing types or helpers → same lane: DRY across bricks is why one implementer is default. Echo `lanes: ios (3 bricks) · android (2 bricks)`, nothing when one.

**Post bricks** — provider `comment` on ticket, after decomposition, before first dispatch (GitHub: multi-line text → `wa-backlog comment <id> --body-file <file>`, `-` = stdin). One line per brick, what it builds + key file:

```
🧱 3 bricks
1. Apple auth provider — `AuthService`
2. Sign in with Apple button — `LoginView`
3. Button → provider wiring, error toast
```

Lanes → lane name on own line above its bricks, numbering runs on (`ios`, `1.`, `2.`, `android`, `3.`). Local provider → `comment` is no-op, nothing to do. Later round re-plans bricks, or coding re-sliced them (receipt `BRICKS:`: merged, split, added or left brick) → new comment after round, never edit old one, never touch issue body (human's).

## 2. Code

**Yourself or implementer — judge by context, not habit.**
- **Yourself** when task fits your context: few files, build output short, you already hold neighborhood from step 1. No ~50k spawn, no second read of same files. Work exactly as **wa-implementer → How you work** says (convention modules loaded per **reference/paths.md**, build, new warnings, `code`-stage tools, runtime proof per `verify.mode`; `verify.recipe` set → followed for every launch, proof or not, **reference/run-recipe.md**, *Use*); record same receipt lines in `## Implementation`. Domain a session skill covers → load it yourself, as implementer would (**wa-implementer → How you work**).
- **Implementer** when its own context pays: many files or bricks, long build/test logs, device driving, or slice better kept out of your thread so later rounds stay cheap. `review.inline_micro_fixes: false` in config → implementer always.
- Echo choice once: `code: yourself (2 files)`, `code: implementer (4 bricks, device check)` or `code: 2 lanes (ios: 3 bricks, android: 2 bricks)`. Can switch mid-task (task grew → hand rest to implementer with BRIEF).

Delegating → **one implementer, one dispatch, whole plan** (nothing else builds meanwhile — builds collide otherwise; lanes below are the one exception):

- **Dispatch** — spawn `wa-implementer`, **note `agentId`**. Pass: task path, BRIEF, numbered bricks + target files/folders of each, task skills (step 1, as `skill:<plugin>:<skill>`, only when any), modules (`review.modules` per **reference/paths.md**: path-scoped groups matched against plan — BRIEF `FILES` + `LAYOUT` + bricks' targets — unmatched ones handed `deferred:`, echo line in `## Implementation`), test plan, `build.command` / `build.test_command` when config sets them (it never reads config — hand it commands), `tools` entries whose `when` holds `code` (name, `run`, `fix`), `verify` block **including `mode`** (it never reads config — say plainly whether it owes runtime proof) and `recipe` when set (which entry, which copy: **reference/run-recipe.md**, *Use*), `autopilot: false`. Worktree mode → plus worktree path and its *work only under* line (**reference/worktrees.md**).
- **Glossary** — `{wiki}/glossary.md` exists → dispatch also gets its path (step 3 verifier too). Absent → nothing passed.
- **Screenshots** — GitHub provider + `pr.screenshots: each_round` (or key missing) → dispatch asks: *diff changes UI → return final-state `SCREENSHOTS:`* (**reference/code-github.md**, *Screenshots*). Receipt's shots = upload, beside mockup when task has one (**reference/mockups.md**). `validation`, `off` or local provider → never asked.
- **Bricks = guidance, not steps.** Implementer orders, merges or splits them as code shows, builds when it judges; green build + tests owed once, at end, over whole change. No round trip between bricks: it returns once, `done` or `BLOCKED:`, its `BRICKS:` line saying what became of each. Why: you slice before any code exists, and per-brick dispatch re-proved build and re-sent its context every brick while you checked nothing in between.

**Lanes** (step 1 kept 2 or more) → one implementer per lane, **all spawned in one message**, each `agentId` noted against its lane. Each dispatch = *Dispatch* narrowed to its lane: its bricks only, BRIEF with `CONTRACT:`, modules matched against its own targets (Kotlin lane never loads Swift pack), its lane build (step 1) instead of `build.command`, and *lane `<name>`: other lanes code beside you in this checkout — never edit or build their files; contract change needed → `BLOCKED:`*.
- **No app launch in lanes** — no runtime proof, no `SCREENSHOTS:` asked: half-built app proves nothing. *Check receipts* green on whole tree → `SendMessage` lane owning each platform's UI (else first lane) proof and/or `SCREENSHOTS:` ask, one at a time (device queue, **wa-autopilot → 2. Run a wave**).
- **`BLOCKED:` from one lane** → ask user as usual. Answer touches `CONTRACT:` → `SendMessage` it to every lane before any codes further.
- **Check receipts** runs once, after every lane's `done`: full `build.command` + tests on whole tree, `git diff --stat` against union of lanes' `FILES:`. Failing line → lane owning its file.
- `## Implementation` → one block per lane: lane name, its bricks (numbering runs on), files, receipt lines.

Receipts:
- `RESULT: done` → record bricks as built in `## Implementation`, numbered list from `BRICKS:` (pane's Task tab reads it; left ones tagged `(left)`), files + build/test/tools/run proof + `NOTES:` worth keeping in `## Implementation`, continue. `WARNINGS:` line recorded too, open new warnings verbatim: `/wa-validate` turns them into findings. `PROBLEMS:` line → **reference/problems.md**.
- `RESULT: blocked` → **stop and ask** the `BLOCKED:` question. Dispatch nothing further until resolved.

**Check receipts** (delegated). Receipt = claim, never proof. After its `done`, before any `build ✅` / `tests ✅` lands in `## Implementation` or card — **you** run, one Bash call in main loop: `build.command` + `build.test_command` (none set → tool receipt's `BUILD:` names), exit codes + warning grep (**wa-implementer → How you work**, warnings step), plus `git diff --stat` + `git status --short` against receipt `FILES:` (path it reports as `recipe wrote` = no mismatch: settled before round ends, **reference/run-recipe.md**, *Use*). Record your run, not its lines. Red, new warning or file mismatch → `SendMessage` implementer failing lines, once, re-run; still red → card says `build ❌` / `tests ❌` + failing lines, never ✅.

**Runtime proof — `verify.mode` decides, and here you attended** (coding yourself → "implementer" below = you):
- `always` → implementer exercises what it built (app, web, server, CLI — per `verify.platform`) after green build; holds build session, so proof cost it almost nothing. Its `CHECKS:` lines land in `## Verification`.
- `autopilot` (default) or `off` → **it doesn't.** You at keyboard: build + tests are receipt, and **you** validate by testing app. Say it in report — `run: yours` — so nobody mistake unrun app for passing one. Write that in `## Verification` too: *"manual validation — not run by agent"*.
- Either way implementer may launch app **because it needs to** (reproduce bug, judge layout) — lands in its `NOTES:`, not `CHECKS:`, and don't turn into proof pass.

## 3. Verify — only when `review.when: each_round`

`review.when: on_validation` (default) → **skip this step entirely.** Echo `review: at /wa-validate`, go to step 4.

Why it wait: feature not feature until user say so. Reviewing now review code three feedback rounds about to move — well-reviewed, still wrong thing. **`/wa-validate` is user green light on spec, and that fires verifier**, once, over whole diff. Nothing escape review; just happen when reviewing worth something.

Build + tests green (*Check receipts*) → spawn **one `wa-verifier`**. Note its `agentId`.

**Hand it change, not repo.** It gets: modules (`review.modules` per **reference/paths.md**, path-scoped groups matched against diff's changed files, echo line in `## Review`), changed-file list with line counts (`wc -l`) **and diff hunks inline** (worktree mode: diffed in the worktree), task path (acceptance criteria), toggles — **never BRIEF**: verifier judges diff black-box, not through author's map of it (`review.public_doc`, `lint` and `archtest` when ≠ `none`). It judges diff — don't hunt for what moved.
Plus glossary path when step 2 passed one.

**Topic passes** — topics single sweep keep missing, long rulebook dilute attention. **Verifier loads their checklists itself**, one extra pass each in own context, no agents: each `review.focus` entry whose `when` match diff, plus session's review checklist skills for domains diff touches. You hand `topics:` = `review.focus` entries, `modules` resolved per **reference/paths.md** (path-scoped against same files), `when` as is. Empty or no key → hand nothing; it may still run session checklist skills.

Then:
1. **`LENSES:` line** = what review covered. Lens or topic missing or `✗` → name it in report and `## Review` as not reviewed; no re-dispatch.
2. **Order** findings by severity (lens- or topic-tagged; keep tags).
3. **Autofix** (`review.autofix: true`) → all findings in one batch to whoever coded (implementer by `SendMessage`, or you; lanes → each lane its files' findings, one message, finding spanning lanes → one lane after others return), then re-verify. Findings = claims (**reference/findings.md**): fixer checks each before fixing, says fixed or rejected with evidence (implementer: `FINDINGS:` block). Rejected → back to verifier next round; disputed → out of loop, to user. Loop until clean or no progress, **cap 3 rounds**. Not converging → stop, show what left. `BLOCKED:` → stop and ask.
4. Record final findings + what autofix changed + withdrawn and disputed findings in `## Review`.

**Resuming, rounds 2+** — `SendMessage`, never respawn:
- **Implementer** → findings, nothing else (held ones with verifier's new evidence).
- **Verifier** → fix diff hunks (fix touched file of path-scoped group not handed yet → its modules too, **reference/paths.md**) **plus its previous findings**, implementer's rejections with their evidence, ask it to re-state every one as *fixed*, *still open* or *withdrawn* before hunting new ones. Topic findings included.
- **Say it each time:** *"files changed since your last turn — re-read the ones listed; your memory of their content is stale."* State signal, not ritual: agent can't see edits made outside its context.
- Past 3-round cap, respawn fresh: transcript full of build logs outweigh re-read it saves.

**`agentId` is handle, not name.** Spawn returns id like `a2f42843b98bdce70`; no way to name agent, label you see = its type plus your description. **Note each id as you spawn it**, mapped to role. Lost ids → spawn fresh. That fallback, not failure: resuming is optimization, never prerequisite.

## 4. Report

- **Show** the **Report card** below — `review → /wa-validate` in status line when step 3 skipped, so user know what still owed.
- **Save** to `{reports}/<slug>.md`: same card, plus full file/folder list, key decisions, review findings, open new warnings.
- Set `status: review` — means *waiting for user to test it*, nothing more.
- **Test branch** (`branch.test_branch: true`) — rebuild for this task's base per **reference/test-branch.md**, after delivery (GitHub: after push). Git only, no build. Built → checked out last, clean tree only (*Checkout* there). Result goes in card's 📍 line.
- **Say what to do next, in this order**: test it where 📍 line says. Notes → **`/wa-feedback`**. Matches spec → **`/wa-validate <slug>`**, which fires verifier; **`/wa-close <slug>`** ends it after your retest. GitHub: `/wa-validate` syncs wiki + readies PR; merge on GitHub or `/wa-close <id>`.
- **Iteration after report is `/wa-feedback` job**: it logs each round in `## Feedback`, updates criteria, keeps cumulative diff for `/wa-validate`. Touch-up here after report escapes that record.
- `done` and commit not yours: `review` → `/wa-validate` → `validated` → `/wa-close` → `done`; user "ok that's it" = spec approval, not close.

### Report card

Canonical end-of-task report — here, each delivered task of `/wa-autopilot`, each `/wa-feedback` round (variant there). Same skeleton every time, wording per **reference/voice.md**:

```
## 🟢 Login Apple · `login-refacto`

**Problem** — email-only login, onboarding friction.
**Goal** — Sign in with Apple on login screen.

**Done**
- Sign in with Apple button on login (`LoginView`)
- Apple login creates/finds user (`AuthService`)
- Apple provider registered in auth config

**To test**
- [ ] Cancel sheet → stays on login
- [ ] Regression: email login still works

✅ verified by agent: tap Apple → sheet, login OK → Home

build ✅ · tests ✅ · run ✅ · review → /wa-validate
📍 you're on feature/login-apple
→ next: test it, then `/wa-validate login-apple` (or `/wa-feedback login-apple <notes>`)
```

- **Header** = size + title + sprint tag, as in wa-board list (**reference/display.md → Display format**).
- **Problem / Goal** — one line each, from `## Context / Decisions`. Empty (non-grilled quick win) → from `title` + ticket `description` (local: task file). Why the task exists, what it aims for — not how.
- **Done** — what changes for the user, key file as short ref. **5 bullets max.** Full file list only in saved report.
- **To test** — checklist: acceptance criteria agent did **not** prove, plus regression zones the diff touches. Agent proved everything → `nothing required` + one optional smoke test. Never empty silently.
- **✅ verified by agent** — one line, criteria the runtime check proved (+ screenshot path or command). Omit when nothing proven.
- **Status line** — build · tests · tools (only when `code`-stage tools configured) · run (`✅` / `yours`) · review (`clean` / `→ /wa-validate`). Never claim check nobody ran: build + tests = your own run (step 2, *Check receipts*), not receipt's line. `build ✅` = compiled, no new warning; open new ones → `build ⚠️ <n> new warnings`. Screenshots upload failed (**reference/code-github.md**, *Upload exit checked*) → `⚠️ screenshots upload failed: <error>` line right under it.
- **📍 Where line** — where user tests, after status line. Main checkout → `📍 you're on <branch>` (`git branch --show-current` at report time). Worktree mode → `📍 test in <worktree> (<branch>)`. Test branch built → its line instead, plus its `⚠️` lines (**reference/test-branch.md**, *Where line*).
- Headings follow `discussion_language` (translated when not `en`).

## 5. Closing — not yours

Commit, branch landing and `status: done` belong to **`/wa-close`**. Nothing in this file commits or moves branch after step 0 — **except GitHub provider** step 0b.7: delivery commit + push + draft PR, so ticket leaves `coding`; and test branch rebuild + checkout (step 4): merges on local throwaway `lb-test/` branch only, never task, sprint or base branch. Ready PR = `/wa-validate`; merge = human, or `/wa-close` on their yes.

## Asking

Every question you put to user — `BLOCKED:`, architecture fork, failed check — **carries your recommended answer** plus one-line reason. Never relay bare `BLOCKED:`: read it, form opinion, propose it.

## Boundaries

Commit = `/wa-close` (GitHub provider: round-end commit + push, 0b.7; test branch merges, step 4) — keeps landing one deliberate step. Dirty tree → no branch switch: user's uncommitted work. Backlog, wiki, reports = yours, never subagents': one writer, no conflicting edits. Config `paths:` decide where files go, never literal `.lunabee/agents/`.

## Next step

Test it. Notes → **`/wa-feedback`**. Matches spec → **`/wa-validate <slug>`** (verifier), then **`/wa-close <slug>`** after retest (syncs wiki itself). GitHub: `/wa-validate` syncs wiki + readies PR; merge on GitHub or `/wa-close <id>`.