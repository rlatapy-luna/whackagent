# Run recipe

How to get this project's app running and reachable: install, env, services, seed data, test login, launch, teardown. One skill file in the repo, `.claude/skills/run-<name>/SKILL.md` — place and format Claude Code's `/run-skill-generator` writes, so `/run`, `/verify`, whackagent agents and teammates without whackagent follow the same one. Config `verify.recipe` = its path from repo root (list when several: one per app or platform). Empty or missing key = no recipe: agents work launch out per `verify.platform`.

Recipe says **how to run**, never **whether**: `verify.mode` alone decides who tests.

## Name

`run-<name>`, never `verify`. Project or personal skill named `verify` → Claude Code (2.1.286+) tells Claude to run it before every commit, docs and tests aside. Agent rounds commit each time: app driven every round, against `verify.mode: autopilot` / `off`.

## Setup

Runnable project only (`verify.platform` ≠ `none`). Step 1 = detection, always run, whatever `verify.mode` and `pr.screenshots`; steps 2–5 only when user said yes to draft (**wa-setup → 1. Interactive config**).

1. **Already there** — read each `.claude/skills/run-*/SKILL.md`. **Launch recipe = file whose steps start the app** (`run-tests`, `run-migrations` don't count, whatever the name) → set `verify.recipe`, one line, write nothing. None is → as if nothing found. Unclear → ask, file named.
   `.claude/skills/verify/SKILL.md` holding launch steps (bundled `/verify` records one when it finds no recipe) → _"`verify` already holds your launch steps, but Claude Code runs a skill with that name before every commit. Rename it to `run-<name>`? (recommended: yes — same steps, run only when `verify.mode` or you ask)"_. Yes → `git mv` (plain move when untracked), frontmatter `name:` too. `verify.mode: always` → keeping it is fine, say so instead of asking. Renamed or kept → `verify.recipe` = its path. No launch steps in it → say it runs before every commit, leave it, go on to draft question.
2. **Draft** from what repo states: README, `CLAUDE.md`, `Makefile`, package scripts, CI workflow, `docker-compose`, `.env.example`. `build.command` set → recipe uses it. Content:
   - frontmatter `name: run-<name>`, `description:` (what it launches, when to use)
   - **Setup** — dependencies, env file, services, seed or test data. From fresh checkout: names every git-ignored config file launch needs (`.env.local`) and where it comes from; local database created by a step, never assumed there
   - **Launch** — exact commands, how to know it is ready (port, log line, first screen)
   - **Own instance** — when recipe starts service or opens local data: port, database path or name, container or compose project name to override on command line, so it runs beside instance already up and never touches its data. Not port from env file: agents copy that file as is. Project can't → **no section**, one line in Gotchas saying why: agents read its absence as one launch at a time, none while user's is up
   - **Reach** — test account, deep links, entry points past onboarding
   - **Teardown** — what to stop, what to reset: only what Setup started
   - **Gotchas** — only ones hit while proving it
   Plain English sentences: teammates read it. Platform driver commands (taps, screenshots) stay out: agents know them.
3. **Secrets never in it** — committed file. Name env variable, vault entry or ignored file holding credential, never value.
4. **Prove** in throwaway worktree, never in user's checkout. Cold build: say so first.
   - No commit in repo yet → nothing to check out: write nothing, say `commit first, then /wa-setup verify`.
   - Draft lives in session temp dir: only copy until step 5. `git worktree add --detach <mktemp -d> HEAD`, then copy in draft, config files it names (`.env.local`), and files it needs that user hasn't committed (`docker-compose.yml`).
   - Follow it once, top to bottom, under rules agents follow (**wa-implementer → Runtime check**, step 2): own instance, data already there never reset or seeded. No **Own instance** section and its services are up → ask user to stop theirs, no → not proven.
   - Step wrong → fix draft, not project. After its teardown `git status --porcelain -uall` there lists only what you copied in: anything else → recipe writes to ignored path instead.
   - **Whatever outcome**: stop what you started, `git worktree remove --force`. Not proven (no device, missing credential) → write nothing in repo, key stays empty, say: `type /run-skill-generator, then /wa-setup verify`.
5. Show proven draft. Yes → write it to `.claude/skills/run-<name>/SKILL.md` in user's checkout, set `verify.recipe`. Never commit: user does, with config — first setup on GitHub or Plane board: setup PR carries it. Say it: `commit <path> so teammates and new branches get it`.

## Use

- **Handed, never searched** — orchestrating skill passes absolute path with `verify` block, every fresh `wa-implementer` and `wa-screenshot` spawn. Coding in session → you are the agent: `verify.recipe` counts as handed, any launch.
- **Which one** — list → entry whose platform or app the work touches: whole plan for an implementer (all bricks, one dispatch; lane: its bricks), whole diff for screenshots. Several → each, labelled (`ios: <path>` · `android: <path>`). Can't tell → all, labelled. Resumed agent reaching platform it holds no entry for → send entry with that message.
- **Which copy** — checkout agent works in. Not there (not committed yet, branch older than recipe) → main checkout's copy, read only, say so once. Nowhere → hand none, say so once.
- **`config from: <path>`** — handed with recipe when agent works in a worktree: main checkout, where user's git-ignored config lives. `c=$(git rev-parse --path-format=absolute --git-common-dir)`; `git -C "$c" config core.worktree` set (submodule) → that path, relative to `$c`; else parent of `$c`. Bare repo → no main checkout: checkout this session started in. Same path for *Which copy*.
- **While running it** — **wa-implementer → Runtime check**, step 2 (`wa-screenshot`: its *Building*). Coding in session → you follow it too. Principle: agent runs own instance, touches nothing it didn't start or write.
- **Parallel runs** — recipe with **Own instance** → launches run side by side. Without, and it starts services or opens local data → every launch using it goes one at a time (**wa-autopilot → 2. Run a wave**, app slot).
- **`recipe wrote <path>`** in `PROBLEMS:` → settled **before round ends**, by session that got it: left dirty, it blocks next rebase and cleanup, and next session commits it. Path also in `FILES:` → task's, keep. Else:
  - Attended → ask: _"A run step changed `<path>`, which isn't part of this task. Discard it, commit it with the task, or gitignore it? (recommended: `<discard — leftover of running the app; keep when modified before: your own edits are in it>`)"_.
  - Autopilot → its own worktree, nobody else edits there: discard (`git restore`, delete when untracked), one line in report.
  - Either way say recipe needs fixing: it should write ignored paths only.
- **Wrong step** reported on `PROBLEMS:` (**reference/problems.md**). Task itself changed how app runs (new service, new env var) → recipe updated in same diff when branch holds it; not there (uncommitted, older branch) → `NOTES: recipe needs <change>`, told to user. Copy outside task's checkout never edited.
