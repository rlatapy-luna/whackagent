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
   - **Setup** — dependencies, env file, services, seed or test data. From fresh checkout: names every git-ignored file launch needs (`.env.local`, local database) and where it comes from
   - **Launch** — exact commands, how to know it is ready (port, log line, first screen)
   - **Reach** — test account, deep links, entry points past onboarding
   - **Teardown** — what to stop, what to reset: only what Setup started
   - **Gotchas** — only ones hit while proving it
   Plain English sentences: teammates read it. Platform driver commands (taps, screenshots) stay out: agents know them.
3. **Secrets never in it** — committed file. Name env variable, vault entry or ignored file holding credential, never value.
4. **Prove** — follow it once, top to bottom, on device or port agents would use (device rules: **wa-implementer → Runtime check**). Step wrong → fix recipe, not project. Service already up → leave it alone, as agents do (*Use*). Then teardown, and `git status --porcelain -uall` same as before: tracked file changed or untracked file left by a step (`db/dev.sqlite`) → recipe writes to ignored path instead, or its teardown removes it. Can't be proven here (no device, missing credential) → write nothing, key stays empty, say: `type /run-skill-generator, then /wa-setup verify`.
5. Show file, write `verify.recipe` on yes. Never commit: user does, with config — first setup on GitHub or Plane board: setup PR carries it. Say it: `commit <path> so teammates and new branches get it`.

## Use

- **Handed, never searched** — orchestrating skill passes absolute path with `verify` block, every fresh `wa-implementer` and `wa-screenshot` spawn. Coding in session → you are the agent: `verify.recipe` counts as handed, any launch.
- **Which one** — list → entry whose platform or app the work touches: whole plan for an implementer (all bricks, brick 1 gets them all), whole diff for screenshots. Several → each, labelled (`ios: <path>` · `android: <path>`). Can't tell → all, labelled. Resumed agent reaching platform it holds no entry for → send entry with that message.
- **Which copy** — checkout agent works in. Not there (not committed yet, branch older than recipe) → main checkout's copy, read only, say so once. Nowhere → hand none, say so once.
- **While running it** — **wa-implementer → Runtime check**, step 2 (`wa-screenshot` has its own version, *Building*): ignored files copied into worktree, services already up left alone, teardown, tree put back before any code edit, precedence, wrong step. Coding in session → you follow it too.
- **Parallel runs** — recipe starting services on fixed port, container name or database → **every launch** using it (runtime check, `SCREENSHOTS:`, necessity run, `wa-screenshot`) goes one at a time, whatever device pool allows (**wa-autopilot → 2. Run a wave**). Recipe giving each checkout its own (port from env, compose project name) → parallel fine.
- **Wrong step** reported on `PROBLEMS:` (**reference/problems.md**). Task itself changed how app runs (new service, new env var) → recipe is part of task, updated in same diff.
