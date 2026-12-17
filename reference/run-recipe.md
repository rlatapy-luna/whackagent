# Run recipe

How to get this project's app running and reachable: install, env, services, seed data, test login, launch, teardown. One skill file in the repo, `.claude/skills/run-<name>/SKILL.md` — place and format Claude Code's `/run-skill-generator` writes, so `/run`, `/verify`, whackagent agents and teammates without whackagent follow the same one. Config `verify.recipe` = its path from repo root (list when several: one per app or platform). Empty or missing key = no recipe: agents work launch out per `verify.platform`.

Recipe says **how to run**, never **whether**: `verify.mode` alone decides who tests.

## Name

`run-<name>`, never `verify`. Project or personal skill named `verify` → Claude Code (2.1.286+) tells Claude to run it before every commit, docs and tests aside. Agent rounds commit each time: app driven every round, against `verify.mode: autopilot` / `off`.

## Setup

Runnable project only (`verify.platform` ≠ `none`). Step 1 = detection, always run; steps 2–5 only when user said yes to draft (**wa-setup → 1. Interactive config**).

1. **Already there** — read each `.claude/skills/run-*/SKILL.md`. **Launch recipe = file whose steps start the app** (`run-tests`, `run-migrations` don't count, whatever the name) → set `verify.recipe`, one line, write nothing. None is → as if nothing found. Unclear → ask, file named.
   `.claude/skills/verify/SKILL.md` holding launch steps (bundled `/verify` records one when it finds no recipe) → _"`verify` already holds your launch steps, but Claude Code runs a skill with that name before every commit. Rename it to `run-<name>`? (recommended: yes — same steps, run only when `verify.mode` or you ask)"_. Yes → `git mv` (plain move when untracked), frontmatter `name:` too. `verify.mode: always` → keeping it is fine, say so. No → `verify.recipe` points at it as is. No launch steps in it → say it runs before every commit, leave it, go on to draft question.
2. **Draft** from what repo states: README, `CLAUDE.md`, `Makefile`, package scripts, CI workflow, `docker-compose`, `.env.example`. `build.command` set → recipe uses it. Content:
   - frontmatter `name: run-<name>`, `description:` (what it launches, when to use)
   - **Setup** — dependencies, env file, services, seed or test data. From fresh checkout: names every git-ignored file launch needs (`.env.local`, local database) and where it comes from
   - **Launch** — exact commands, how to know it is ready (port, log line, first screen)
   - **Reach** — test account, deep links, entry points past onboarding
   - **Teardown** — what to stop, what to reset
   - **Gotchas** — only ones hit while proving it
   Plain English sentences: teammates read it. Platform driver commands (taps, screenshots) stay out: agents know them.
3. **Secrets never in it** — committed file. Name env variable, vault entry or ignored file holding credential, never value.
4. **Prove** — follow it once, top to bottom, on device or port agents would use (device rules: **wa-implementer → Runtime check**). Step wrong → fix recipe, not project. Then teardown, and `git status`: tracked file changed by a step (seed rewriting tracked database) → recipe must write ignored file or copy instead. Can't be proven here (no device, missing credential) → write nothing, key stays empty, say: `type /run-skill-generator, then /wa-setup verify`.
5. Show file, write `verify.recipe` on yes. Never commit: user does, with config — GitHub first setup: board PR carries it (*Project scaffold*). Say it: `commit <path> so teammates and new branches get it`.

## Use

- **Handed, never searched** — orchestrating skill passes absolute path with `verify` block, every fresh `wa-implementer` and `wa-screenshot` spawn. Coding in session → you are the agent: `verify.recipe` counts as handed, any launch.
- **Which one** — list → entry whose platform or app the diff or brick touches. Several touched → each, labelled (`ios: <path>` · `android: <path>`). Can't tell → all, labelled.
- **Which copy** — checkout agent works in. Not there (not committed yet, branch older than recipe) → main checkout's copy, read only, say so once. Nowhere → hand none, say so once.
- **Worktree lacks ignored files** — fresh worktree (task, or screenshot base side) has none of the git-ignored files recipe names. Before launch, **copy** each from checkout being worked in, else main checkout (parent of `git rev-parse --path-format=absolute --git-common-dir`): one allowed read there. Never link (writes would reach original), never print content. Not ignored in task worktree (`git check-ignore` fails: next commit would take it) → don't copy. That, or missing there too → `PROBLEMS:`.
- **Tree left as found** — teardown always. Tracked file clean before setup, changed by a recipe step → restored. File already modified before → step that writes it doesn't run: user's edits never restored away.
- Agents `Read` it as file, no Skill tool needed. Precedence: build command handed and device rules win over recipe; recipe wins over generic per-platform launch.
- **Wrong step** → agent reports it on `PROBLEMS:` (**reference/problems.md**), never edits recipe: not task scope. Task itself changed how app runs (new service, new env var) → recipe is part of task, updated in same diff.
