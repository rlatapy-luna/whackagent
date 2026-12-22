# Changelog

All notable changes to whackagent are listed here, newest first. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [4.16.0] - 2026-12-22

### Changed

- The three subagents run at medium effort (`effort: medium`), the recommended starting point on Opus 5.6 and Sonnet 5.6. The verifier ran at high; `wa-implementer` and `wa-screenshot` followed the session's level, so a session at high or xhigh no longer raises their cost.
- `/wa-code`, `/wa-fast`, `/wa-feedback` and `/wa-autopilot` run at medium effort too, whatever the session's level. The other commands keep following the session.

## [4.15.0] - 2026-12-22

### Added

- `review.parallel_lanes` (default `true` in new configs, off when missing): `/wa-code` splits a task into 2 or 3 lanes coded in parallel, one implementer each, when they touch disjoint files, build on their own and share a contract fixed in the plan, such as the iOS and Android sides of a feature. The app runs once every lane is done and the whole build is green; `/wa-feedback` and autofix send each fix to the lane that owns the file. Run `/wa-setup` to add the key.

### Changed

- `/wa-code` hands the implementer the whole plan in one dispatch instead of one brick at a time. The bricks become guidance: the implementer orders, merges or splits them as the code shows, and builds and tests once at the end instead of after every brick. Its receipt lists what became of each brick, `## Implementation` records the bricks as built, and a re-sliced plan gets a new bricks comment on the ticket. `/wa-autopilot` resumes from the bricks marked left.

## [4.14.0] - 2026-12-22

### Changed

- `/wa-validate` is faster. The verifier now starts first and reviews while your build, tests and tools run, so you wait for the slower of the two rather than both. With `pr.screenshots: validation`, the screenshot agent starts as soon as the build is green and the PR base hasn't moved, instead of after the verdict. Autofix rounds re-verify only what the fix changed. Readiness pushes, refreshes the PR body, uploads screenshots and marks the PR ready in one step. The report no longer waits for CI.
- `/wa-code`, `/wa-feedback` and `/wa-validate` show their report without waiting for the board hook to move the ticket. The check runs in the background, and you only hear about it when it fails.
- `/wa-validate` autofix only takes fixes it can prove with a build and tests (plus one app run when `verify.mode: always`). A finding that first needs reproducing or debugging on a device stays open with a `/wa-feedback` recommendation, so validation no longer turns into a long debugging session.

## [4.13.0] - 2026-12-17

### Added

- `verify.recipe` (default empty): point it at a skill file that says how to get your app running (env, services, seed data, test login, launch). The implementer and the screenshot agent follow it instead of working the launch out each time. `/wa-setup` offers to draft one at `.claude/skills/run-<name>/SKILL.md` and runs it once; Claude Code's built-in `/run` and `/verify` follow the same file. The file also says how to start a separate instance (own port, own database), so agents never touch the services, data or files of the app you have running; when a project can't do that, they skip the launch while yours is up and say so. `/wa-setup` proves it in a throwaway worktree. `/wa-setup` also flags a project skill named `verify`, which Claude Code runs before every commit.

### Changed

- When the implementer drives the app, it also tries one input that should fail on the path the task touches, when there is one, and checks that it is handled without a crash or lost data. It then restores whatever it changed, such as the network or a permission.

### Fixed

- `/wa-feedback` and `/wa-fast` log the environment problems their agents report in `{reports}/problems.md` and show them, as the other commands do. A runtime check that couldn't run is no longer silent.

## [4.12.0] - 2026-12-16

### Added

- PR screenshots show the mockup a UI change was built from: the table becomes Before | Expected | After. Give a Figma frame link, an image or a `/wa-proto` prototype in the task, the grill, `/wa-fast` or a feedback note; it is recorded as a `Mockup:` line in the task file, exported when the screens are shot, and linked in the PR body. `wa-backlog screenshots` takes `<caption>.expected` images. Without a mockup the table stays Before | After.
- Agents now report problems with the environment (a tool that fails silently, a rejected credential, no device, a documented command that is wrong) on a `PROBLEMS:` line. Skills log them in `{reports}/problems.md` and show them on the report card; `/wa-autopilot` lists the run's problems in its final report.
- `/wa-autopilot` takes a time window (`until 7:00`, `for 3h`): it shows elapsed and remaining time at each wave, passes the deadline to its implementers, and starts no wave it can't finish. It also states which early stops to avoid and which approvals stay yours even unattended.

- `review.keep_patches` (default `false`): `/wa-validate` saves each review round's base commit and diff to `{reports}/reviews/`, so past reviews can be replayed exactly in evals of the harness.

### Changed

- `/wa-code`, `/wa-feedback`, `/wa-validate` and `/wa-fast` now write code in the session when the change fits its context, and delegate to `wa-implementer` only when an isolated context pays (many files, long build logs, a device to drive). Conventions, build checks and the final verifier apply either way. `review.inline_micro_fixes: false` still sends every change through the implementer. The fixed micro-fix size limits and the `inline` hunk tags are gone.
- The verifier runs at high effort (`effort: high`) instead of being told to judge harder. It no longer sweeps its lenses in a forced order, and skills no longer send it back for a missing lens: a lens it didn't cover is named in the report as not reviewed.
- The implementer and verifier get read costs as signals (file sizes, what a re-sent read costs) instead of a hard 400-line read cap. The implementer no longer re-reads the convention modules every round: build, tools and the final verifier check its work.

### Deprecated

- `review.when: each_round`. It is still honored, but `/wa-setup` no longer offers it: reviewing code that is still moving costs a verifier round per note and adds little to the final review at `/wa-validate`.

## [4.11.0] - 2026-12-09

### Changed

- **Breaking:** the verifier no longer spawns reviewer agents. For each matching `review.focus` entry, and for each review checklist skill in your session that covers what the diff touches (the Lunabee plugin's `kotlin-concurrency-review`, `compose-recomposition-review`), it loads the checklist itself and runs one extra pass on that topic after its four lenses. Same findings on our eval's planted concurrency and recomposition bugs, 30–40% cheaper per review. `DROPPED:` lines are gone from `## Review`; focus-mode verifiers and specialist reviewer agents are no longer started.
- The verifier now judges the change black-box: it gets the diff, the task, the conventions and a line-counted file list, no longer the plan's BRIEF.
- **Breaking:** the implementer no longer hands a slice to a specialist agent (`vulkan-engineer`…). It loads the matching domain skill (`vulkan-backend`, `metal-backend`, `web-native`…) and writes that part itself. The `DELEGATED:` line is gone from `## Implementation`.
- `/wa-code`, `/wa-validate`, `/wa-fast` and `/wa-autopilot` re-run the build and tests themselves and check `git diff --stat` against the files the implementer listed before writing `build ✅`, setting `validated` or marking an autopilot PR ready. A red build or test run is a 🔴 finding at `/wa-validate` and is never accepted away.
- `/wa-code` and `/wa-feedback` descriptions now say what they do today and when to pick them.

## [4.10.0] - 2026-12-08

### Added

- PR screenshots on Android now cover a component or screen the app doesn't show yet (nothing calls it, no navigation reaches it): the screenshot agent renders its `@Preview` with `android preview render`, before | after when it changed, with no emulator. Flavored modules use the variant of the project's build command. Other platforms list it as skipped.
- On Android, a changed component whose `@Preview` needs no real data (no ViewModel, repository or network) is now shot from that preview rather than cropped from an emulator screenshot: faster, and no device needed when no screen changed. It falls back to the emulator when the preview is missing or fails to render.

### Changed

- On an emulator leased from berth (0.10.0 or later), the screenshot agent and the implementer capture with `berth screenshot`: already downscaled for reading, and a component is cropped to its resource-id in the same call. They also build with Gradle `assemble…` and install with `android run --apks`, never a Gradle `install…` task, which can restart the shared adb server and drop other agents' emulators.

## [4.9.1] - 2026-12-08

### Fixed

- `wa-backlog screenshots` no longer leaves a PR body with a bare list of image links when the last write fails after the upload (a GitHub `HTTP 307`, say). It retries that write once, then puts the previous screenshots section back, exits non-zero, and prints every `<caption>=<url>` with the command that finishes the job without uploading again. Reading back screenshots, and `--keep`, now also recover a section an earlier run left half written.
- Skills now check the exit status of the screenshots upload instead of piping it through `tail`, so a failed upload shows in the report card and in the PR body as `screenshots upload failed: <error>` rather than passing silently.

## [4.9.0] - 2026-12-07

### Added

- `/wa-fast <prompt>` takes a small, clear change from one prompt to a `validated` task: it creates the task (Claude writes the acceptance criteria and lists the assumptions it made), codes it through the usual implementer pipeline, and updates the wiki. There is no grill and no verifier; you test it, then `/wa-close`. A prompt too big for one task is sent to `/wa-task` first. Under a GitHub or Plane board it creates the ticket, pushes the spec, codes it and leaves the PR ready. `/wa-feedback` on such a task keeps it `validated`, and `/wa-validate` still runs a full review when you ask for one.

## [4.8.1] - 2026-12-07

### Fixed

- The verifier now looks for a specialist reviewer agent (the Lunabee plugin's `kotlin-concurrency-reviewer`, say) before spawning a focused `wa-verifier` for a `review.focus` topic. When one covers the topic, it reviews that topic instead of a generic verifier loaded with the checklist skill.

## [4.8.0] - 2026-12-04

### Added

- `review.modules` items can be path-scoped groups, `{when: '<regex>', modules: [...]}`: their modules load only when the change touches a file whose path matches, so a Kotlin-only diff in a KMP + iOS project no longer loads the Swift pack. The verifier matches the diff's changed files; the implementer matches the planned files and loads a skipped group before its first edit of a matching file. `review.focus` modules accept the same groups, each run prints which groups loaded, and `/wa-setup` offers one group per pack on polyglot projects. Lists without groups load as before.

## [4.7.1] - 2026-12-04

### Fixed

- `/wa-grill`, `/wa-code` and `/wa-autopilot` read a ticket's whole description on a GitHub or Plane board, not only its first line, so every point and link the ticket states reaches the grill and the spec. `wa-backlog get` prints it as `description` (the issue body, or the Plane card converted to Markdown with links kept and uploaded images linked to the card). A Plane board needs lb-board 0.8.0: run `/lb-board-setup` to update `.lunabee/board/lb-board`.

## [4.7.0] - 2026-12-04

### Added

- `/wa-grill <task> --afk` runs the full grill while you are away: Claude asks itself every question, answers with its own recommendation, and tags each decision `(afk assumption)` in `## Context / Decisions` (`(afk assumption · product intent)` when it had to guess what you want). The report lists them for you to check before `/wa-code`. It never splits the task, moves it to a track or offers a proto on its own; it proposes those instead. Unlike a quick win, the spec is complete.

## [4.6.0] - 2026-12-02

### Added

- `/wa-proto` protos carry a **Copy choices** button that copies the current view (screen, device, states, variants, theme, sizes) as text. Paste it in the chat so Claude sees exactly what you are looking at, since it cannot read the page's live state.

## [4.5.0] - 2026-11-25

### Added

- `/wa-pitch <pitch>` kicks off a project: it grills the pitch (user, core loop, v1 cut, screens, data, stack), writes the wiki's `pitch.md`, seeds the glossary and can preview the v1 screens. It creates no task: `/wa-task` cuts the page into tasks and a sprint, through its usual proposal.
- `/wa-proto [idea|task]` prototypes a UI idea as a Claude artifact, with light and dark themes, a controls panel for states and variants, real content and the target platform's look. Run alone it touches no task; `/wa-grill` offers it on UI-heavy tasks and records the proto link in the task's decisions. The proto source is versioned with its task: committed with the task file by the grill on a shared board, with the task work by `/wa-close` on the local backlog. A standalone proto stays uncommitted.
- UI copy rules for UI projects: `/wa-setup` copies the `wording.md` module (ladder, blacklist, situations and tones, native phrasing, localization, visuals) and asks up to three questions about your app's voice. The implementer writes every string against it and the verifier checks the copy a diff adds. Outside a task, the same rules load by themselves whenever Claude writes UI copy. On an existing project, `/wa-setup` offers it as new.
- `ui_strings_language` config key: language of user-facing strings. Empty follows `discussion_language`.
- Strict linter, off by default (`lint: none`). When a Swift, Kotlin or TypeScript project runs no linter, `/wa-setup` offers to install one built from the conventions (SwiftLint, detekt with ktlint rules, or ESLint `strictTypeChecked`), registered as a `tools:` entry for `code` and `validation`. Old code is autofixed on your yes and the rest frozen in a baseline; running it inside the build is offered separately. Convention sections the linter enforces carry a `lint:` line: with `lint` set, the verifier skips those rules and flags any disable comment or edit to the linter config or baseline.
- Architecture tests, off by default (`archtest: none`). `/wa-setup` offers a Harmonize package (`Architecture/`, Swift) or a Konsist module (`architecture/`, Kotlin) built from the architecture modules, registered as a `tools:` entry `archtest` run at `/wa-validate`. Kotlin rules read your own layer names (`Layers.kt`) instead of assuming a pattern. Old violations sit in a baseline that only shrinks; a stale entry counts as the task's failure and is deleted by it. Convention sections the tests prove carry an `arch:` line the verifier then skips.
- iOS screenshot replay, off by default (`pr.screenshots_replay: off`). On yes, `/wa-setup` adds a `<App>Screenshots` UI test target with its own scheme; the screenshot agent then writes one XCUITest per ticket into its git-ignored `Generated/` folder and replays it on the base and the branch instead of driving the app twice. Every other platform, and iOS without the target, keeps driving by hand.
- PR screenshots show a changed view used by two or more screens alone, cropped, before | after (at most three), in the existing `## Screenshots` section.
- New `pr.how_it_works` key (`/wa-setup` writes `true` for new projects): in a ticket PR, each non-trivial `Changes` line folds open on how the change works (before and now, the main type, callers, a diagram only for branches or states, parts, links into the diff), with one overview scenario when the diff adds three or more types and an optional Vocabulary fold pointing to your glossary. Fold size comes from `scripts/pr-check signals`, which reads the ticket's diff for Swift, Kotlin and TypeScript. Without the key, Changes lines stay plain.
- PR bodies are checked before they are published: when a session creates or edits its own ticket PR, the backlog pane runs `scripts/pr-check check` on the body file and refuses the call while it fails (banned words, `→` chains, a mermaid node that is a bare type name, and with `pr.how_it_works: true` a new type missing from the folds). Commit messages get the same wording check as a warning only. Other PRs are not checked.

### Changed

- Swift conventions: no `Bool?` (three states become an enum), no deliberate crash (`!`, `try!`, `as!`, implicitly unwrapped optionals; `fatalError` only on impossible paths, with a message), no GCD, no leftover `TODO` / `FIXME`, one OSLog `Logger` per type instead of `print`. Tests never crash (`#require`, `#expect(throws:)`, exit tests), and XCTest is allowed for UI tests. Extension files are named `<Type>Extension.swift` everywhere.
- Text a teammate reads cold (PR body, commit messages, task context and acceptance criteria) follows new human text rules: short full sentences, everyday words, no recap or announce, no calques, no dash as separator, a table of tics to avoid and a list of banned words (`seamless`, `robust`, `leverage`…). Terminal output stays telegraphic.
- PR wording: each Changes line says what changes for the user, never a `<thing>: <action noun>` label; each How to test check is an action plus what the screen shows, never an untestable negation; a repo prefix like `[iOS]` adds to the title, never shortens it.
- Grill questions whose options differ by mechanism show a small sketch under each option (arrow line, ASCII of 8 lines at most, or 6 lines of code), never mermaid.
- Kotlin and TypeScript conventions: no `TODO` left behind; TypeScript logs through the project logger. Existing projects get the module diffs offered by `/wa-setup` reconfigure.
- The implementer never silences a project tool: no disable comment, no edit to its config or baseline. A rule it can't meet stops the round with a question.
- PR bodies are always published from a file (`--body-file`); an inline `--body` or a body on stdin is refused for the session's ticket PR.

### Fixed

- With `pr.screenshots: each_round` (or the key missing), PRs get their screenshots when `verify.mode` is `off` or `autopilot` in an attended run: the implementer launches the app to shoot even when it owes no proof pass. These shots are not proof.

## [4.4.0] - 2026-11-25

### Changed

- The verifier spawns focused reviewers itself instead of the commands spawning one verifier per topic: a reviewer per `review.focus` entry whose `when` matches, plus any specialist reviewer agent of the session whose domain the diff touches (`compose-recomposition-reviewer`, `kotlin-concurrency-reviewer`, `vulkan-engineer`), with no config entry needed. It merges their findings into one report, drops duplicates and findings without evidence (listed as dropped), and resumes them on later rounds. `review.focus` keeps its format.

## [4.3.0] - 2026-11-25

### Added

- The implementer hands the part of a brick that falls in a specialist agent's domain (a `vulkan-engineer`, a Room schema expert, any project or user agent whose description covers it) to that agent, with your conventions, and stays owner of the result: it checks the specialist's diff and proves build, warnings, tools and runtime itself. `## Implementation` records what was delegated.

## [4.2.0] - 2026-11-23

### Added

- `wa-backlog settle <id> --pr <pr>`: after a round's push, one call waits for GitHub to compute `mergeable` and for the hooks to move the ticket out of `coding`, then says `moved`, `conflicting` or `stuck` (with the board workflow runs, or the Plane hooks log). Agent rounds use it instead of polling turn by turn, so a round no longer re-sends its whole context every 15 seconds while the hooks run.

### Changed

- Fewer tokens per round:
  - The implementer proves acceptance criteria from the UI tree and takes a screenshot only for what a tree can't show (layout, color, theme, images), shrunk to about 900 px before it looks at it. The screenshot agent also shrinks each shot before looking at it.
  - The implementer runs each build, test or tool step in one shell call (build, exit code and filtered warnings together).
  - The verifier reads a patch file once, in order, instead of reopening it for each lens.
  - Focused verifiers (`review.focus`) run on Sonnet. The main verifier stays on Opus.
  - Skills skip a reference file they already read earlier in the same session, and wait on hooks, `mergeable` and CI in one blocking call instead of one turn per check.

## [4.1.0] - 2026-11-18

### Changed

- The session is renamed after its ticket as soon as it claims one (`grilling` or `coding`), even when the agent skips the rename: `shop · #12 Login Apple`, title from the board. A claim made by calling `.lunabee/board/lb-backlog` or `.lunabee/board/lb-board` directly counts too, and a `coding` claim made that way now also starts the review watch (`review_feedback`). A session that already has a name keeps it, and the task command's own rename still wins.

## [4.0.0] - 2026-11-16

### Changed

- **Breaking:** new projects keep everything in `.lunabee/agents/` instead of `.whackagent/`: `/wa-setup` writes `.lunabee/agents/config.md`, and missing `paths:` keys default to `.lunabee/agents/BACKLOG.md`, `.lunabee/agents/tasks`, `.lunabee/agents/wiki`, `.lunabee/agents/reports` and `.lunabee/agents/conventions`. A project set up before stops every skill, the backlog pane and `wa-backlog` with a pointer to `/wa-setup`, which offers to move it into `.lunabee/agents/` (migration 0003; under a GitHub or Plane board the move lands through a PR, and the tasks folder stays where it is, since ticket branches and the board files name it).
- **Breaking:** the default task branch prefix is now `feature/` instead of `wa/` (`branch.prefix`, and the hooks caller's `branches:` filter for new GitHub boards). Configs that already set `branch.prefix` are unchanged; moving an old project to `.lunabee/agents/` pins `wa/` when the key was missing.
- **Breaking:** whackagent writes only Lunabee names into your project, so teammates who don't run it see only Lunabee tooling. The plugin, its commands and its agents keep their names. On a GitHub or Plane board:
  - Repository settings are `LB_*` instead of `WA_*` (`LB_PROJECT_NUMBER`, `LB_BRANCH_PREFIX`, `LB_TASKS_PATH`, …). The hooks secret is `LB_PROJECT_TOKEN`, and the agent id override is `LB_AGENT`.
  - On a GitHub board, labels are `lb-ignore` and `lb-sprint`, and claim locks are `refs/lb-claims/`. The board CLI is `.lunabee/board/lb-backlog`. The hooks caller is `.github/workflows/lunabee-board.yml`, named "Lunabee board". It is now caller template version 17 on the new `hooks-v3` tag, and the board contract is 3.0.
  - PR sections are `<!-- lb-agents -->`, `<!-- lb-report -->` and `<!-- lb-screenshots -->`, and PR replies are signed `_— <AI tool> · lb-agents_`. The test and track sync branches are `lb-test/` and `lb-sync/`.
  - The backlog script refuses to run while an old `WA_*` setting has no `LB_*` twin. Callers at version 16 keep the frozen `hooks-v2`, and agent rounds stop until you upgrade.
  - `/wa-setup` reconfigure does the whole rename: it asks you to set the same token again as `LB_PROJECT_TOKEN` (secrets can't be read), copies the variables, and opens the board PR. Right after the merge, it renames the labels, claim refs and open PR markers, then deletes the old names.
- Comments in config, task, backlog and wiki templates, and the convention module headers, name steps (code step, verifier) instead of `/wa-*` commands and `wa-*` agents. Migration 0004 rewords them in existing projects.
- On a Plane board, `wa-backlog` refuses to run without `LB_TASKS_PATH` and `LB_BRANCH_PREFIX`. New Plane setups write them, and `/wa-setup` reconfigure offers to set them from your config.
- Test branches and PR markers of the old names are renamed by `/wa-setup` (migration 0005 for local branches and local-provider PRs, the *Lunabee names* step for board PRs). Skills stop and point to `/wa-setup` when they meet an old test branch, PR marker or hooks caller name.

### Removed

- **Breaking:** the move of a Plane board set up before 2.0.0 (whackagent's own Plane provider, `WA_PLANE_*` variables) onto lb-board. Live Plane boards must already run on lb-board.

## [3.4.0] - 2026-11-12

### Changed

- PR review watch: your own review on a ticket's PR now brings up (or runs) `/wa-feedback` too, so a solo developer can review their own PR and have it applied. The replies `/wa-feedback` posts in review threads, signed `_— <AI tool> · whackagent_`, never count, so `run` mode doesn't loop on its own answers.

## [3.3.0] - 2026-11-12

### Changed

- Kotlin conventions: the Compose module now flags any `@Composable` in a presenter, reducer or UiState. The ViewModel layer produces plain state, and the Screen calls the composables, SDK ones such as a paywall placement included. The presenter's mandatory `content`, which only calls the Screen with the state, stays allowed.

## [3.2.0] - 2026-11-12

### Added

- GitHub or Plane board: once a session claims a ticket for coding, it watches the ticket's PR. A review someone else submits there brings up `/wa-feedback #12` as the prompt's suggestion in that same session, never in another one. Set **Act on PR reviews** (`review_feedback`) in `/config` to `run` to start the feedback round on its own once the session is idle, or `off` to stop watching.

## [3.1.0] - 2026-11-09

### Changed

- Ticket PRs on a GitHub or Plane board always start their title with the ticket id (`#12`, `RM-152`). A `pr.title` that does not start with `{n}` gets the id prefixed, and a body refresh repairs an open PR whose title lacks it.

## [3.0.0] - 2026-11-05

### Changed

- **Breaking:** Plane board: `wa-backlog` runs lb-board from `.lunabee/board/lb-board`, where lb-board 0.3.0 vendors it, and no longer from `.github/board/lb-board`. The board contract moves with it to `.lunabee/board/BOARD.md`. Refresh the board with `/lb-board-setup` (lb-board 0.3.0 or later) before updating whackagent.

## [2.0.0] - 2026-11-03

### Changed

- **Breaking:** the Plane board now runs on **lb-board**, Lunabee's internal Plane board plugin (LunabeeStudio/Lunabee-Plane). whackagent keeps its workflow on top and holds no Plane code any more.
  - `wa-backlog` forwards every board verb (`list`, `get`, `create`, `claim`, `release`, `move`, `cancel`, `set-field`, `milestones`, `close-milestone`, `split`, `comment`, `depend`, `link-pr`, `claims`, `whoami`, `check-integration`) to the repository's `.github/board/lb-board`. It keeps the same output, and adds `phase` and `branch` where skills and the pane read them.
  - Claims on Plane become `refs/lb-claims/…`, and the labels become `lb-ignore` and `lb-sprint`.
  - The hooks run on the "Lunabee Plane board" GitHub App. A push without a claim is no longer reported on the PR. A PR closed unmerged goes back to `grilled` only when its branch holds the task file, otherwise to `todo`.
  - The Plane board is Lunabee-only. The GitHub Projects board and the local board are unchanged.
- `/wa-setup` sets up a Plane board through `/lb-board-setup`, with `{tasks}` as the spec path, and adds its scaffold to the same PR.
- A board set up before 2.0.0 moves with the new *Plane board → lb-board* step. It needs no live claim. It adopts the same project and columns by id, renames the labels, and opens one PR that swaps `.github/board/wa-backlog` for lb-board.

### Removed

- **Breaking:** whackagent's own Plane provider is removed:
  - `PlaneBoard`, its hooks (`wa-backlog hook`), the reusable `board-plane.yml` workflow and its caller, and the `actions` hooks mode with its self-hosted runner;
  - the config keys `backlog.hooks` and `backlog.hooks_app`;
  - `wa-backlog migrate`, so a GitHub board can no longer move to Plane;
  - `providers/plane/` and `docs/plane-architecture.md`.

  The Plane API facts and the local Plane rig moved to Lunabee-Plane. The `hooks-v2` tag keeps the old commit, so projects still on the Actions caller run as before until they move.

### Fixed

- `wa-backlog branch`, `get` and the review phase no longer crash when GitHub answers the branch lookup with an error.

## [1.15.0] - 2026-11-03

### Added

- Experimental Plane board: `backlog.hooks_app`, the GitHub App installation of your webhook receiver. `/wa-setup` now recommends `webhook` hooks when your team runs a receiver, and turns them on by having the repository added to that App. It disables any Actions caller first, so no event runs twice, then gives the installation link where an organization owner adds the repository (a `gh` login can't change an installation), and offers right away to clean up the runner label, the hooks secret and the runners.

## [1.14.0] - 2026-11-03

### Added

- `/wa-setup` reconfigure lists every board leftover in the repository and cleans them on one yes: settings, secrets, caller workflows and runners the current board no longer uses (the GitHub board's after a move to Plane, the Actions hooks' on a `webhook` Plane project, the Plane board's on a GitHub one). It disables a caller first when other hooks are live, removes workflow files through a PR, and never touches the settings both boards share.
- Experimental Plane board: the board hooks can run on your own webhook receiver instead of GitHub Actions. Answer `webhook` to `/wa-setup`'s new hooks question (`backlog.hooks`, default `actions`): setup then installs no caller workflow, sets no `WA_RUNNER_LABEL` and no `WA_PLANE_API_KEY` secret, and a later refresh doesn't put them back. It still vendors `.github/board/wa-backlog`, which your receiver runs. whackagent ships no receiver: `wa-backlog hook --event --payload` is now a stable interface for one, documented in `providers/plane/README.md` → *Webhook receiver* (events, default-branch checkout, environment, result). `BOARD.md` says where the hooks run, and `/wa-setup` reconfigure flags a caller left on a `webhook` project, since both would move each card twice.

### Removed

- `PLANE.md`: the to-do for hosting Plane and the runner on a shared Mac. The first team deployment went to a server with a webhook receiver instead.

## [1.13.2] - 2026-10-30

### Fixed

- Experimental Plane board: a card a human drops into a sprint's cycle without making the sprint card its parent no longer goes unnoticed. `wa-backlog get` names that sprint as `stray_sprint`, `/wa-grill` asks whether it joins before it branches the ticket (so it forks from the sprint branch, not the base), `/wa-autopilot` joins it and says so, and the board check reports the card (`cycle-no-parent`). Joining with `set-field <id> sprint <name>` keeps the card in its cycle.

## [1.13.1] - 2026-10-30

### Fixed

- `/wa-autopilot` claims a `todo` ticket for grilling before it reads anything about it, and grills before it plans the batch. It used to start investigating first, leaving the ticket in `todo` and free for another agent to grill at the same time.

## [1.13.0] - 2026-10-29

### Added

- Task skills: `/wa-code` and `/wa-autopilot` look in the session's skill list for a workflow skill that covers the migration or API the task builds on (Google's `edge-to-edge`, `navigation-3`, `agp-9-upgrade`, …) and hand at most two to the implementer. It follows them only as far as the task goes, and your convention modules win on conflict (Koin over the Hilt a Google skill suggests).

### Changed

- Android device choice for the runtime check and PR screenshots: a device handed to the agent, else an emulator leased from [berth](https://github.com/LunabeeStudio/berth) when it is on the PATH (released after, never started or stopped by the agent), else the one connected (an emulator unless `verify.target: device`), else an AVD started headless and stopped after. With berth, `/wa-autopilot` drops its device lock for Android: each implementer leases its own emulator, so runtime checks run in parallel.

## [1.12.0] - 2026-10-29

### Changed

- Android runtime check and PR screenshots now drive the app with Google's [`android` CLI](https://developer.android.com/tools/agents/android-cli) instead of mobile-mcp: `android run` installs and launches the built APK, `android layout` reads the UI tree, `android input` taps and types by `id=` / `desc=` / `text=` selector rather than screen coordinates, `android screen capture` shoots. It runs through Bash, so there is no MCP server to install. mobile-mcp stays the fallback when `android` is not on the PATH. `/wa-setup` checks for the CLI when `verify.platform` includes `android`.
- Kotlin Compose convention: an Android app root sets `testTagsAsResourceId = true`, so device tools see test tags. Missing it is a style finding. Existing projects: `/wa-setup` reconfigure shows the module diff and copies it on your yes.

## [1.11.0] - 2026-10-28

### Changed

- The code and review loop now reads the build log for warnings, green builds included. In `/wa-code`, `/wa-feedback` (inline fixes too), the autofix rounds of `/wa-validate`, `/wa-review --fix` and `/wa-autopilot`, a new warning on a line the task wrote or changed counts as a red build and is fixed in the same round. Warnings are never silenced to get there (suppression annotation, pragma, lowered warning level) unless a convention module allows it. Warnings already in the code are counted in the receipt, not fixed. A new warning the implementer can't fix within the task stays open: the report shows `build ⚠️ <n> new warnings`, and `/wa-validate` turns it into a `tool:build` finding you accept or send back. The verifier flags a warning the diff silences.

## [1.10.0] - 2026-10-28

### Added

- Focused reviewers: `review.focus` gives a topic the single verifier keeps missing (concurrency, Compose recomposition…) a verifier of its own. Each entry names the topic, its rulebook modules (files or `skill:` entries) and a `when` regex; when the regex matches the diff, one more verifier runs in parallel with the main one, loads only that rulebook, reports only that topic with the mechanism behind each finding, and the main verifier leaves the topic to it. Works in `/wa-code`, `/wa-feedback`, `/wa-validate`, `/wa-autopilot` and `/wa-review`. `/wa-setup` offers entries when an installed plugin ships one-topic review checklists. No key, or `[]`, keeps the single verifier.

### Changed

- Kotlin `compose.md` convention: no `ImmutableList`, `@Immutable` or `@Stable` by reflex. Strong skipping (default since Kotlin 2.0.20) already skips an unstable parameter that is the same instance, so the fix is to keep the instance across emissions; per the Compose stability guide, `equals` on a large list runs on every recomposition and can cost more than recomposing.

## [1.9.0] - 2026-10-28

### Added

- Experimental Plane board: move an existing GitHub-board project to Plane. `/wa-setup` reconfigure (switching `backlog.provider` from `github` to `plane`) provisions the Plane project, then runs `wa-backlog migrate`: a dry run first lists every card it will create, branch it will rename and issue it will close, and it refuses while any ticket is in grilling, coding or review, holds a claim or has an open PR. On your yes it recreates every todo and grilled ticket in Plane in the same order, with its body, comments (under a line naming the original author, with the original date), sprint and milestone (modules created from your GitHub milestones) and dependencies, renames each ticket branch to the new id with its task file in one commit (pushed only on a second yes), and closes each GitHub issue as not planned with a link to its card and a `wa-moved` label. Size and assignees are not copied, and the report lists which tickets had them. The GitHub Project stays as a read-only archive. A run that stops halfway picks up where it left off when run again, without duplicates. The setup PR then switches the config, swaps the hooks caller for the Plane one and renders `BOARD.md` for Plane.
- Experimental Plane board: a step-by-step guide, [PLANE.md](PLANE.md), next to the GitHub one. It covers installing Plane CE (pinned release, storage image fix, rate limit), the self-hosted runner, `/wa-setup`, a ticket's whole life on the board, sprints and modules, the board check, moving from a GitHub board, and what to do when a card doesn't move. The README's Plane section now gathers the requirements, the limits and the server footprint in one place, the workflow cheat sheet has a Plane board section (states, hook events, board check), and `providers/README.md` explains how to add another board tool.

### Changed

- Review findings are now checked before they are fixed. In the autofix loop (`/wa-code`, `/wa-validate`, `/wa-autopilot`, `/wa-review --fix`, `/wa-feedback`), the implementer checks each verifier finding against the code first, fixes only the ones that hold, and rejects the others with evidence (file, line, and what the code, convention or acceptance criterion actually says). The verifier re-checks each rejection and withdraws the finding or holds it with new evidence; a finding still rejected after that is disputed, leaves the loop and is shown to you with both sides. The verifier now names the proof behind each finding. `/wa-feedback` has a new triage bucket, **invalid**, for PR review comments that don't hold up against the code: nothing changes, and the reply gives the evidence. The README shows the whole code and verify loop as a diagram.
- Board hooks keep assignees in step with the work, on GitHub and Plane boards. A ticket that moves to review with nobody assigned now gets the developer behind it: on GitHub, the account that opened the PR or pushed the round (else the PR's author), if it can push; on Plane, the Plane user whose claim ran the round, which every claim now records. A PR opened on Plane without a claim leaves the card unassigned. A merged ticket loses every assignee as it moves to done. Board contract 2.5: `/wa-setup backlog` offers the PR that updates `BOARD.md` and the other board files; on a Plane board, that PR also brings the new hook rules, which live in the project's copy of `wa-backlog`.

### Fixed

- Experimental Plane board: card descriptions and comments now render their Markdown in Plane (headings, task lists, code blocks, tables, italics, links) instead of showing raw `##`, `**` or `[ ]`. This covers new tickets, sprint cards, the claim trail, board check comments, and the bodies and comments `wa-backlog migrate` copies from GitHub. Cards written before keep their raw text.
- Experimental Plane board: `wa-backlog provision --plane-url …` reports the Plane project URL and leaves the GitHub board's cache alone in a project still configured for another board, and the script rebuilds its per-clone cache when `backlog.provider` changes instead of reading the previous board's settings.

## [1.8.0] - 2026-10-21

### Added

- Experimental Plane board: board hooks. They run as GitHub Actions on a self-hosted runner next to the Plane server (label from the `WA_RUNNER_LABEL` repository variable, default `self-hosted`; the runner needs `python3` and `gh` and must reach Plane), through a caller workflow `/wa-setup` installs (`.github/workflows/whackagent-board-plane.yml`). Pushing a task file with acceptance criteria on the ticket branch moves the card to Grilled and drops the grilling claim. Pull requests now move the card too, with the same rules as a GitHub board: opened or pushed to by an agent round → Review (the coding claim is dropped), merged → Done, closed unmerged → back to Grilled, and the hook adds the PR as a link on the card. The hook finds the ticket from the branch name, or from the card link in the PR body for a PR on another branch, and skills write that card link in the PR body instead of `Closes #n`. So a whole `/wa-code` → `/wa-feedback` → `/wa-validate` → `/wa-close` round now works on a Plane ticket. When a sprint lands (its sprint branch PR merged, or its last ticket merged when sprints have no branch), the hook moves the sprint's parent card to Done. `wa-backlog link-pr` repairs a missing card link. When a card does not move, the skill that waited reports the hook run's URL, a queued run (runner offline) or "not triggered"; a run on a repository without the `WA_PLANE_URL` variable now fails with a clear message instead of passing without moving anything. A scheduled board check (weekdays, or `gh workflow run whackagent-board-plane.yml`) reports contract breaks as on a GitHub board, such as a card in Grilling or Coding with no claim, a stale claim, a card in Review with no open PR or an open PR on a card still in Todo or Grilled: one comment per problem on the card, never posted twice, turned to resolved once fixed, and every problem in the run's job summary. It never moves a card.
- Experimental Plane board: `BOARD.md` now has a Plane section. The file keeps the shared rules, identical on every board tool, and `/wa-setup` keeps only the section for the project's tool: on Plane it says where the board is, that humans reorder cards but never move them between columns, that only the task file pushed on the ticket branch counts as a spec (a spec written in the card description does not move the card to Grilled yet), that the PR body carries exactly one card link, how sprints (parent card plus cycle), modules and relations work, and that the hooks run on a self-hosted runner. The Plane setup PR now installs `BOARD.md`, the pointers in `AGENTS.md` and `CLAUDE.md`, and the PR template sections, as on GitHub.
- Experimental Plane board: `/wa-setup` checks that Plane's own GitHub integration is off before provisioning (`wa-backlog check-integration`), so only the board hooks move cards. While it is on, setup stops and tells you where to disconnect it; Community Edition has none, so setup goes on.

### Changed

- PR screenshots at validation (`pr.screenshots: validation`) are now taken by a dedicated `wa-screenshot` agent instead of the implementer. It names screens from the glossary's Screens table when there is one, and the PR body says which states it skipped or failed to shoot.
- Board contract 2.4 (GitHub and Plane boards): `BOARD.md` is split into shared rules and a section per board tool; on a GitHub board the rules themselves are unchanged. `wa-backlog` warns while a project's `BOARD.md` still carries 2.3, and `/wa-setup backlog` offers the PR that updates `BOARD.md` and the other board files together.

### Fixed

- Experimental Plane board: `wa-backlog provision --plane-url …` works on a first setup, before the project config exists, instead of falling back to the GitHub board and refusing the Plane project.

## [1.7.0] - 2026-10-21

### Added

- Experimental Plane board: `backlog.provider: plane` keeps the backlog in a project on your own Plane Community Edition server while code, branches and PRs stay on GitHub. `/wa-setup` asks for the Plane URL, workspace and project and provisions the states (six board states plus Canceled, in board order, Todo default) and labels, again and again without duplicates; settings go to repository variables, the API key stays in `PLANE_API_KEY` (agents) and the `WA_PLANE_API_KEY` Actions secret (hooks). `/wa-task` creates cards in `todo`, `/wa-board` and the backlog pane show them with their Plane key (`WA-42`), in Plane's card order. The server must lift Plane's per-key rate limit (`API_KEY_RATE_LIMIT=1000000/second`). Agents claim Plane tickets the same way as on GitHub (atomic, one winner, exit 3 when taken): the card moves to Grilling or Coding, is assigned to the Plane user owning the API key, and `release --reset-to` moves it back; `whoami` shows the Plane account and the GitHub one; a card assigned to another user is reserved even when that user has the same display name. Card order is priority: `/wa-task` reorders with `wa-backlog move`, which writes the order a drag in the Plane UI would, and a drag in Plane shows in `list`. Dependencies are Plane relations (Plane's API cannot remove one: do it in the Plane UI), agent comments appear on the card with lists and links, and a canceled ticket goes to the Canceled column, off the board and never counted done. Sprints are a parent work item plus a Plane cycle of the same name: splitting a ticket makes it the sprint's parent, its children land in the cycle, and `list` shows each child's sprint. Milestones are Plane modules (no paid Plane feature needed): new tickets join the highest open module, a ticket sits in one module at a time, and `/wa-release` closes the module of a shipped milestone. Setup turns on the project's cycles and modules. Hooks are not built yet, and a Plane board has no size (Plane CE cannot create estimates over its API).
- New config key `vcs.provider` (only value `github`, the default): the code host under a `github` or `plane` backlog. Configs without it behave as before; `/wa-setup` reconfigure offers it.
- `wa-backlog cancel <n> --reason "…"` closes a ticket as not planned with the reason as a comment (GitHub: issue closed as not planned; Plane: Canceled column). `/wa-task` uses it to cancel a ticket on your yes, instead of `gh issue close`.
- `wa-backlog` refuses a ticket id of the other board's shape (`WA-42` on a GitHub board, `12` on a Plane board) with a clear message instead of an API error.

### Changed

- `/wa-feedback` under a GitHub or Plane board now replies to every PR comment it took as feedback, once the round is pushed: a short explanation of what changed (or why not) plus the short SHA of the fix commit when there is one, and any precision you or the reviewer added on that comment during the round, signed with the AI tool and whackagent (`— Claude · whackagent`). Inline comments get the reply in their thread, conversation comments a quoting PR comment. It posts only on comments you wrote yourself; a reply to anyone else's comment is drafted in the chat, with a link to the comment, for you to post. It never resolves a thread: the reviewer does, after checking the fix.
- GitHub and Plane boards: `wa-backlog claim <n> coding` on a `grilled` ticket whose blocker is still open now exits 4 and names the blockers, instead of starting the round. `--blocked-ok` claims anyway: `/wa-code` passes it only after you said yes to an unrelated blocker, `/wa-autopilot` only when it stacks the ticket on its blocker or the blocker is unrelated. Rounds on a ticket already in `review` (feedback, validate, stack rebases) are not checked. Board contract 2.3: `/wa-setup backlog` offers the PR that updates `BOARD.md` and the board files together, so other agents on the board learn the flag.

## [1.6.0] - 2026-10-20

### Added

- Your company's coding rules can be the rulebook: `review.modules` accepts `skill:<plugin>:<skill>` entries (e.g. `skill:lunabee-android:android-development`), loaded by name from another installed plugin, so every project, machine and developer reviews against the same rules with no copy and no local path. Rules `/wa-feedback` captures go to a project file listed after it. `/wa-setup` detects such skills and offers them, dropping the whackagent modules they cover. A missing plugin stops the run with the plugin to install. Existing configs keep working unchanged.

### Changed

- Kotlin conventions: the app architecture checklist now asks for database entity → domain model mapping to live on the entity (`toModel(…)`, `fromModel()` in its companion), not in a private mapper inside the data source.

## [1.5.0] - 2026-10-20

### Added

- Test branch: with branches per task, two or more coded tasks waiting for your test on the same sprint branch or trunk are merged into a local, throwaway `wa-test/<base>` branch (its own worktree in worktree mode), rebuilt after each round, so you test them in one launch. Outside worktree mode it is checked out only at the end of an attended `/wa-code`, `/wa-feedback` or `/wa-validate` on a clean tree; `/wa-autopilot` and `/wa-close` never move your checkout. Never pushed or landed; a conflicting task is left out and named. New config key `branch.test_branch`, on in new setups with branches per task, off when missing.
- Every report card ends with a 📍 line saying where to test: the branch you're on, the task worktree, or the test branch.
- GitHub provider: new `pr.screenshots` setting. `validation` (the new default written by `/wa-setup`) shoots the screens a ticket touched once, at a clean `/wa-validate`, before the PR goes ready: a new screen as is, a changed screen as a Before | After pair built from the ticket's fork point. A later validation re-shoots only the screens whose code moved. `each_round` keeps the old behavior (final-state shots after every coding round), and is what a config without the key gets; `off` takes none.
- GitHub provider: `wa-backlog screenshots` uploads with `gh pr edit --attach` when `gh` is 2.102 or later, so the `gh image` extension is no longer needed there. It still falls back to `gh image`, then to the browser. It lays out `<caption>.before` / `<caption>.after` pairs as a table, records the shot commit with `--sha`, keeps images not re-shot with `--keep` (sections written by older versions included), removes the section with `--clear`, and prints the current section when given no file. A failed upload no longer edits the PR body when nothing was attached, and every write re-reads the body first so edits made meanwhile survive.
- Project glossary: `/wa-setup` creates `glossary.md` in your wiki (Concepts and Screens, with the words to avoid). Tasks, grills, code, review and PR test steps use its terms, and new terms are proposed for your yes. Existing projects get it offered on the next `/wa-setup`; without the file nothing changes.
- Swift: with Xcode 27+, `/wa-setup` can export Apple's SwiftUI guidance from your Xcode into `conventions/apple/` (new `swift/apple.md` module). Agents open only the page for the API they touch. You choose to commit or gitignore the folder; `/wa-setup` refreshes it after an Xcode update.
- Optional task `type:` (`feature`, `improvement`, `bug`, `refactor`), set by `/wa-task` and refined by `/wa-grill`. It picks the Conventional Commits prefix when your repo uses them, the kind label for the PR among your repo's labels, and the title verb (`Fix …` for a bug). Tasks without it behave as before. Under the GitHub provider it lives in the task file on the ticket branch; nothing new on the issue or board.
- `/wa-setup` on a project already set up now runs migrations: it detects older task formats, shows a plan and applies each one on your yes (`/wa-setup migrate` for migrations alone). First two: `note: Depends on …` becomes `blocked_by:`, and an optional `type:` backfill for open tasks. Migrations never touch the GitHub board, `BOARD.md` or the hooks, and never commit.
- The pane's task tab shows the task type and, for local tasks too, open blockers. A blocked row's buttons offer the blocker's next step first and no longer offer `/wa-code` or `/wa-autopilot` on the blocked task.

### Changed

- The wiki only records what outlives a task and the code doesn't tell: subsystems, boundaries, cross-cutting decisions and constraints. Local changes (a color, spacing, wording, a one-spot bug fix) no longer add a wiki line, and `/wa-grill` no longer plans one for them.

- Each command now loads only the shared rules it needs instead of the whole rule set: the rules moved from `/wa-board` into one file per topic under `reference/`, and the GitHub provider rules load only in GitHub projects. Runs read less, rules unchanged. Commit rules (author, message, trailers) are gathered in one place: whackagent adds no trailer of its own and stops when no git identity is set rather than inventing one.
- Shorter command descriptions in the `/` menu.
- GitHub provider: a new board (created without a template) gets exactly the six state columns in lifecycle order, without GitHub's default `In Progress`. On a template copy or an adopted board, `/wa-setup` asks about each column no state maps to (recommending to drop GitHub's defaults and keep your team's) and runs `wa-backlog provision --prune-status <column>` for the ones you drop. Only named, empty columns go; dropping one puts the state columns back in lifecycle order. Every card keeps its Status. The `provision` output now reports `status_options_changed`; `status_options_added` stays as an alias.
- GitHub provider: after each push, the agent checks that the hooks moved the card out of `coding`. When they didn't, it tells you whether the board workflow run failed, is still queued or never started, with the run link, and leaves the state to the hooks.
- PR bodies now carry a `Changes` list: one user-visible change per line, starting with Add, Change (before → after), Fix, Remove or Improve, rewritten on every refresh. It goes into the template's own changes section when it has one. Sprint and track landing PRs list one line per landed ticket.
- `/wa-code` warns before coding a task whose blocker hasn't landed and recommends the blocker first. Under the GitHub provider it no longer codes a ticket from the base while a blocker in its sprint or track is open, as `BOARD.md` asks.
- Local provider: dependencies are now structured. `/wa-task` and `/wa-grill` record them as `blocked_by: [<slug>, …]` in the task file instead of a free-text `Depends on …` note. A blocked task shows `⛔ <blocker>` on the board and in the pane, is never suggested next, stays below its blocker when prioritized, and `/wa-autopilot` leaves it out until the blocker is done.

### Fixed

- The session name carries the task's title from the board, never the command or state a task command runs (`shop · #324 validate` becomes `shop · #324 Offline sync`).

## [1.4.0] - 2026-10-15

### Added

- PR bodies now carry numbered manual test steps under `How to test`: setup, the navigation path from launch to the feature (screens, URL, endpoint or command, named as in the code), then each action with its expected result. They go into the template's own testing section when it has one.

## [1.3.0] - 2026-10-15

### Added

- GitHub provider: `/wa-setup backlog` can start the board from a GitHub Project template. `wa-backlog templates` lists the owner's templates, and `wa-backlog provision --title <name> --template [<owner>/]<number>` copies one (views, fields, Project workflows) before wiring it like any new board. Setup recommends the template when the owner has one.

## [1.2.0] - 2026-10-15

### Changed

- GitHub provider: only tickets of the same sprint or track stack. A ticket blocked by one from another sprint or track (or none) works from its own base with its own PR, whose body says `Blocked by #<x>: merge order is yours`; `wa-backlog stack` refuses such a pair. Board contract 2.2: `BOARD.md` says the same, `/wa-setup backlog` offers the refresh PR.

## [1.1.0] - 2026-10-14

### Added

- GitHub provider: `wa-backlog merge <pr>` merges one ticket PR through GitHub's async merge API, the only one that accepts a stacked PR. It refuses while a PR below it in the stack is still open, never bypasses repository rules, and waits for GitHub's result.

### Changed

- GitHub provider: stacked tickets now form a real [GitHub stack](https://docs.github.com/en/pull-requests/get-started/about-stacked-prs) instead of PRs merely chained by base branch. `/wa-autopilot` links each dependent PR on top of its blocker with the new `wa-backlog stack` verb, and a round that pushes to a lower ticket rebases the tickets above so the stack stays mergeable. The hooks mark a ticket merged mid-stack `done` on the stack's base.
- GitHub provider: `/wa-close` merges with `wa-backlog merge` instead of `gh pr merge`, which GitHub refuses for stacked PRs.
- Board contract 2.1: `BOARD.md` tells every agent to merge with the board CLI's `merge`, to put a stacked PR in its blocker's GitHub stack, and to rebase the tickets above after pushing a lower one (claiming each first). `/wa-setup backlog` offers the refresh PR, which also updates the CLI copy in `.github/board/`.

## [1.0.0] - 2026-10-09

### Added

- GitHub provider: a `BOARD.md` board contract, so devs using other agents or work loops (Codex, Cursor, other skills, plain git) share the board safely. `/wa-setup backlog` installs it in one PR with a copy of the board CLI (`.github/board/wa-backlog`), pointer blocks in `AGENTS.md`, `CLAUDE.md` and the Copilot and Cursor instruction files, `## Ticket`, `## Acceptance criteria` and `## Status` sections appended to the PR template, and the project's whackagent config. A human decides every merge: on GitHub, or by asking their agent to merge that PR (ready, no check failing, reviews in, never an admin override).
- GitHub provider: a spec written in the issue body (non-empty `## Acceptance criteria`, by someone who can push to the repo) moves the ticket to `grilled`. Criteria written by anyone else are reported and wait for a maintainer's edit. `/wa-code` and `/wa-autopilot` pick such a ticket up: they create its linked branch and copy the spec into the task file.
- GitHub provider: the hooks find a PR's ticket through the issue it links, the one `Closes #n` in its body, or its `wa/<n>-…` branch, and add the Development link themselves, whatever the base branch.
- GitHub provider: a report-only board check runs once a day on weekdays (06:17 UTC), or by hand (`gh workflow run whackagent-board.yml`). It comments on tickets whose card disagrees with the repository (lock without claim, claim with nothing new for `WA_STALE_AFTER_HOURS`, review without PR, merged or closed as completed but not done, …), and on PRs pushed without a claim or linking several tickets. It never moves cards.
- GitHub provider: `/wa-close` on a ticket merges its ready PR for you, on your yes every time: squash (a merge commit for a track landing), only when no check is failing, required reviews are in and the base has landed, never with an admin override. When that was the sprint's last ticket, it opens the sprint PR and offers merging it once it can merge. The backlog pane offers it as **merge** on ready PRs.
- GitHub provider: `/wa-grill` can re-grill a `grilled` ticket, on your yes. `claim grilling` now also starts from `grilled`, and a re-grill and a `/wa-code` claiming the same ticket at once never both win.
- GitHub provider: `/wa-setup` flags GitHub's built-in Project workflow "Pull request linked to issue", which moves cards out of the board's states, and asks you to switch it off. While it stays on, the hooks take a card back when a `coding` claim is held, and for about 30 seconds after a PR opens.
- `wa-backlog list` and `get` report the task file's `phase` for tickets in review, so `/wa-board` and the backlog pane know whose turn it is. `wa-backlog` warns when the project's `BOARD.md` carries another contract version than the script.
- `WORKFLOW.md`: a one-page cheat sheet of the workflow, with diagrams.

### Changed

- **Breaking:** the board hooks move to the `hooks-v2` tag with caller template version 16 (new triggers: issue edited, PR edited, schedule, `workflow_dispatch`). Agent rounds stop with an upgrade message on projects whose caller is older than version 16, because `hooks-v1` never links PRs to their tickets. Run `/wa-setup backlog` to take the v2 PR. `hooks-v1` stays frozen for callers not yet upgraded.
- **Breaking:** GitHub provider: a clean `/wa-validate` now gets the ticket PR ready to merge: it syncs the wiki, rebases when the base moved, marks the PR ready and requests `pr.reviewers`. When autofix changed code since your test, the PR stays a draft until you retest and run `/wa-validate` again. `/wa-close` no longer marks PRs ready.
- `/wa-validate` sets `validated` only on a clean verdict, or when you accept the remaining findings; findings left open keep the task in `review`.
- GitHub provider: under the GitHub provider, `branch.base` is the same branch as `close.target`, so every agent forks from and lands on one base. A sprint branch missing on GitHub is pushed before its first ticket uses it.
- GitHub provider: `/wa-setup` sets the board token secret before opening the board PR, says plainly what a `repo`-scoped token can reach, and offers to move imported issues that already carry acceptance criteria to `grilled`. Its reconfigure mode flags a board workflow or `BOARD.md` older than the plugin's.
- `/wa-autopilot` on a validated draft PR now refreshes and marks it ready. It never changes the repository's `delete_branch_on_merge` setting on its own any more.
- PRs whackagent opens are always assigned to you; `pr.assignees` only adds people.
- Local provider: `status: review` and `validated` now count as the contract's `review` state (a human is on turn), and only `in-progress` counts as `coding`, the same split as the GitHub provider. The provider contract gains a *Who's on turn* table.
- The `wa-verifier` subagent always runs on Opus. It used to follow the main conversation's model, so `/wa-validate`, `/wa-review` and `/wa-feedback` could review on a weaker model than `/wa-code` did, or than the Sonnet implementer it judges.
- `/wa-feedback` runs on Opus, like `/wa-code`: it triages your notes and writes micro-fixes itself, in the main thread.
- `wa-backlog claim` answers `0` when you already hold that claim, so a retry after a failed run no longer reports the ticket as taken by yourself.

### Removed

- **Breaking:** support for board workflows older than caller template version 16, including the partial support for versions below 6.
- Agents no longer run `wa-backlog link-pr` after opening a PR (it stays as a repair command), and PRs no longer get the ticket's milestone: the linked issue carries it.
- Config keys `code_language`, `ui_strings_language`, `autopilot.on_blocker` and `yagni`: no command ever read them. `/wa-setup` reconfigure stops offering them; leaving them in your config does nothing.

### Fixed

- GitHub provider: a PR closing another repository's issue (`Closes acme/lib#12`) no longer moves or closes this repository's issue with the same number.
- GitHub provider: closing a superseded PR no longer sends its ticket back to `grilled` and drops another round's claim while a coding claim or another open PR keeps the ticket going.
- GitHub provider: releasing a stale claim (`/wa-task release`) resets the ticket to `review` when its PR is open, and a re-grill's claim back to `grilled`.
- GitHub provider: every agent round releases its claim when it ends without a push (`/wa-validate`, `/wa-feedback`, `/wa-autopilot`), and `/wa-close` re-claims after a rebase before it merges.
- `wa-backlog` no longer crashes or leaves a lock behind when GitHub errors in the middle of a claim, refuses to claim issues labeled `wa-ignore`, and stops before resetting a card when it couldn't delete the claim.
- `/wa-release` on the local provider with `close.strategy: pr` no longer counts tasks whose PR is still open as landed.
- `/wa-close` no longer contradicts itself on force pushes: `--force-with-lease` on the task's own branch after the ticket-range rebase is allowed, a plain force push never is.

## [0.42.0] - 2026-10-08

### Added

- Task commands (`/wa-grill`, `/wa-code`, `/wa-feedback`, `/wa-validate`, `/wa-close`, `/wa-autopilot`) rename the Claude Code session after the task they work on: project, ticket number and short title, such as `shop · #12 Login Apple`. Turn it off with **Name session after its task** (`rename_session`) in the plugin's settings in `/config`.

## [0.41.0] - 2026-10-07

### Changed

- **Breaking:** `/wa-close` with `close.strategy: pr` now leaves the task's PR ready for review and never merges it. A draft PR already open for the branch is marked ready (body refreshed, `pr.reviewers` requested); with no PR, one is opened ready. Sprint tasks get a PR onto their sprint branch instead of a local merge, and the sprint PR waits until those task PRs are merged.

## [0.40.0] - 2026-10-07

### Added

- GitHub provider: `wa-backlog comment <n> --body-file <file>` (`-` reads stdin) posts multi-line comments such as the bricks list.
- GitHub provider: `wa-backlog screenshots` accepts `<caption>=<url>` for images already uploaded, and agents fall back to uploading through the browser when `gh image` can't get an upload token (org repos with SAML SSO). Images are still never pushed to a branch.

### Fixed

- `/wa-grill` with worktrees on the GitHub provider: the ticket branch is created with `gh issue develop --checkout --worktree`, since `--worktree` alone fails with `--worktree requires --checkout`.

## [0.39.0] - 2026-10-07

### Added

- The command a skill recommends on its last `→ next:` line (`/wa-validate 216`) is offered as the prompt suggestion: Tab puts it in the prompt, ready to edit or send. Every skill writes that command complete and in backticks, recommended one first.

### Fixed

- GitHub board hooks: merging a PR whose body says `Closes #n` no longer fails the board run with `422 Validation Failed` when GitHub closes the issue at the same moment as the hook. The ticket still moves to Done and gets its 🎉 comment and run report.

## [0.38.0] - 2026-10-07

### Changed

- Backlog pane, GitHub provider: the pane calls GitHub only when it opens and on `↻ refresh`, no more polling every 30 seconds or after `wa-backlog` / `gh` commands, so it no longer eats the API rate limit.
- Backlog pane no longer opens on its own at session start: run `/wa-pane`, or turn on **Open backlog pane at start** (`auto_open`) in `/config` to get it back.

## [0.37.0] - 2026-10-07

### Changed

- Backlog pane: milestone tabs run from the lowest version up, with **All** last, and the board opens on the lowest milestone instead of **All**.

## [0.36.0] - 2026-10-06

### Changed

- A sprint branch lands with a merge commit, never squashed: the sprint PR body says so, an agent asked to merge it runs `gh pr merge --merge`, and `close.strategy: merge` uses `--no-ff`.

## [0.35.0] - 2026-10-06

### Added

- `/wa-close <sprint>` lands a complete sprint later: the sprint PR when its branch still holds unlanded work, else (GitHub) closes the sprint parent issue after asking. Not complete → says what's left.
- Backlog pane: a **🏁 Sprints** section at the top of the board, one row per sprint (GitHub: every open `wa-sprint` parent, with its `#n` and milestone) with its progress, a `▸ N tickets` toggle that unfolds its tickets under it, and a `close` button (`/wa-close <sprint>`) once all its tickets are closed. It replaces the 🏁 progress lines under the board.
- Backlog pane: `+N more` under 🎉 Done or 🚫 Canceled lists every task of that section; `show less` folds it back to the three most recent.

### Fixed

- Backlog pane: a milestone ready to ship no longer also shows its progress line.
- Backlog pane: a GitHub milestone is ready to ship once every ticket on the board is landed; its sprint parent issues (`wa-sprint`) and `wa-ignore` issues no longer hide the `release` button.

## [0.34.0] - 2026-10-06

### Added

- Backlog pane: an open milestone whose tasks are all landed (at least one done, none left, not a track) shows `· ready to ship` with a `release` button that types `/wa-release <milestone>`.

## [0.33.0] - 2026-10-06

### Changed

- Every PR whackagent opens (ticket draft, `/wa-close` PR, sprint PR) carries at least one label picked from the repo's existing labels (best fit for the change: bug, feature, docs, area), on top of `pr.labels`. Labels are never created.

## [0.32.0] - 2026-10-06

### Added

- GitHub provider: `wa-backlog list` rows carry `not_planned` (issue closed as not planned).

### Changed

- Backlog pane: a task's buttons sit on their own line under its summary, aligned left.

### Fixed

- GitHub provider: an issue closed as not planned shows under 🚫 Canceled in `/wa-board` and the backlog pane instead of 🎉 Done (the pane shows 🚫 Canceled on milestone tabs only, not on **All**), takes no action buttons and no longer counts as done in sprint and milestone progress.

## [0.31.1] - 2026-10-06

### Added

- Backlog pane: a `feedback` button on GitHub tickets in review whose PR is ready, as on drafts.

## [0.31.0] - 2026-10-06

### Added

- Backlog pane: a ticket's PR opens from its board row and its tasks in flight tab: in the terminal its tag is a button that opens it in the browser (`gh pr view --web`, any terminal), in the desktop app and VS Code a link.

## [0.30.0] - 2026-10-06

### Added

- Backlog pane: one emoji per state (📥 todo · 🔥 grilling · 📐 grilled · 🔨 in progress / coding · 👀 review · 👍 validated · 🎉 done · 🚫 canceled) on the board's sections, the tasks in flight tabs and the task details. `/wa-board` section headings carry the same emoji.

## [0.29.1] - 2026-10-06

### Fixed

- Backlog pane: the board toggle could be cut off at the end of the header line in a narrow docked pane. It is now a `[ hide board ]` / `[ show board ]` button first in the header (hotkey `b`), and the header wraps.

## [0.29.0] - 2026-10-06

### Added

- Backlog pane: a `▾ board` toggle in the header hides the board (an open-task count stays) to keep only the tasks in flight; `▸ board` shows it again.

## [0.28.0] - 2026-10-06

### Added

- Backlog pane: an `autopilot` button on every task not done, next to its other moves.
- Backlog pane: **Tasks in flight** below the board, one tab per task being worked on right now (local: in progress; GitHub: your tickets in grilling or coding), even from the main checkout. Each tab shows the task's workflow data: state and phase, PR and open blockers (GitHub), worktree, sprint siblings, acceptance criteria marked from verification, bricks, last review round, verification notes and feedback rounds, with its action buttons.

### Changed

- `/wa-autopilot` takes a task you name in any state and runs only what's left: grills a `todo` one unattended (GitHub too, outside AFK mode), resumes `in-progress`, validates `review`, refreshes `validated` (rebase + checks, never closes), keeps a ready PR mergeable, and skips claimed or done tasks. Sprint, milestone and no-argument batches still take only `todo` / `grilled`.

### Removed

- Backlog pane: the `next:` button is gone; pick the move from each task's own buttons.

### Fixed

- Backlog pane: in a worktree, the local backlog and task files are read from the main checkout instead of the worktree's stale copies.
- Backlog pane: Done and Canceled show the three most recent tasks, not the three oldest.

## [0.27.0] - 2026-10-06

### Added

- Live backlog pane beside the conversation: the `/wa-board` list per state, with milestone tabs, per-task action buttons (`grill`, `code`, `feedback`, `validate`, `close`) and a `next:` button that type the command into the prompt. Works for the local and GitHub providers and refreshes on its own. Opens at session start in a whackagent project (turn off with the `auto_open` plugin option), or anytime with `/wa-pane`.

### Changed

- `/wa-board` lists sections in lifecycle order, earliest first: Todo → In progress → Review → Validated → Done → Canceled (GitHub provider: Todo → Grilling → Grilled → Coding → Review → Done). Task numbers follow the new order. The suggested next action is unchanged.

### Fixed

- `/wa-setup` no longer writes user-specific values into the versioned config: `commit.author_name` / `author_email` stay empty (each committer's own git identity) and paths stay relative (`paths.worktrees` is `../<repo>-worktrees` even when setup runs from a worktree). Reconfigure flags existing home-dir paths and personal identities and offers the fix.

## [0.26.0] - 2026-10-05

### Added

- Tracks: a long-shot feature can live on its own long-lived trunk beside your base branch (`branch.tracks: {server: develop_synchro}`, keyed by milestone title). Tasks in that milestone fork from and land on the track branch, new tasks never join it unless you say so, `/wa-board` shows how far the track lags and `/wa-code` offers a sync PR, back-ports carry `ported-from:`, and a `lands:` task merges the track back. Moving a coded task between trunks rebases it and resets its validation. GitHub provider: `wa-backlog provision --track` stores the list in the new `WA_TRACKS` repo variable; re-run `/wa-setup backlog` after adding a track. Projects without `branch.tracks` see no change.

## [0.25.0] - 2026-10-05

### Added

- GitHub provider: PR bodies now carry the task's run report in a collapsed section, and when the PR merges the hook posts that report on the ticket. Tasks without a report post nothing extra. Ships through the `hooks-v1` tag.

## [0.24.2] - 2026-10-05

### Changed

- The verifier now flags duplicated or re-implemented logic under its `structure` lens, for every language, and searches the codebase for existing code the diff rewrites instead of relying only on the plan's reuse list.

## [0.24.1] - 2026-10-02

### Changed

- GitHub provider: feedback round comments on the ticket and PR now hold a line permalink to the round in the task file, which GitHub shows as an embedded snippet, instead of a copy of the text. The task file stays the source of truth.

## [0.24.0] - 2026-10-02

### Added

- GitHub provider: each `/wa-feedback` round is posted as a comment on the ticket and on its PR (your notes, triage, what changed, verdicts), from the task file's new `### Round <n>` block in `## Feedback`. Ships through the `hooks-v1` tag. Hooks template version 15 grants `pull-requests: write` so the PR comment comes from github-actions; older callers post it with `WA_PROJECT_TOKEN`. Run `/wa-setup backlog` to upgrade.

## [0.23.0] - 2026-10-02

### Changed

- GitHub board hooks are now a reusable workflow in the whackagent repo: projects keep a small caller (hooks template version 14) and get hook fixes with every whackagent release, without a PR. Run `/wa-setup backlog` once to replace the old full copy.

## [0.22.0] - 2026-10-02

### Changed

- `/wa-grill` searches for existing libraries and SDKs before settling on a hand-rolled integration, parser or protocol client, and records the survey in `## Context / Decisions`.
- A grill split on GitHub keeps the split ticket: it becomes the sprint's parent issue (new `split` verb), keeping its number, history and milestone, and the child tickets become its sub-issues. It used to be closed and replaced by a new sprint issue. Sprint names are now the kebab-case of the parent issue title, so a parent can keep a readable title. Hooks template version 13: run `/wa-setup backlog` to upgrade.

## [0.21.0] - 2026-10-01

### Changed

- New tasks join the open milestone with the highest title in version order (digit runs compared as numbers, so `0.10.0` > `0.9.0`), creation order breaking ties, instead of the most recently created one. A late patch milestone (`0.2.1` opened after `0.3.0`) stays current scope. Same rule for the local and GitHub providers; `milestones` lists highest first; `/wa-release` suggests the lowest open one.

## [0.20.0] - 2026-10-01

### Added

- `pr:` config block shapes every PR whackagent opens (ticket draft, `/wa-close` PR, sprint PR): repo PR template filled from the task file, title, labels, assignees, reviewers and a rules doc. whackagent's part of the body sits in a marked block that refreshes rewrite alone, so human edits stay. Reviewers are requested when the PR goes ready, never on a draft.
- `/wa-setup` detects lint tools applied through Gradle plugins (detekt, ktlint, spotless, company wrappers included) in build files or the version catalog.

### Changed

- Reports are gitignored, never versioned. `/wa-setup` adds `{reports}` to `.gitignore` at scaffold; reconfigure offers it and offers to untrack reports already committed.

### Fixed

- `/wa-validate` appends a validation round to the task report (tool and verifier findings, autofix changes, final status), so the report no longer shows unreviewed code.

## [0.19.1] - 2026-10-01

### Fixed

- GitHub board hooks run on `actions/github-script` v9 (hooks template version 12).

## [0.19.0] - 2026-10-01

### Added

- `tools:` config key declares project commands (detekt, SwiftLint, ESLint, ruff…) with a `when` stage. At `code`, the implementer runs them after build and tests, and failures in touched files count as a red build. At `validation`, `/wa-validate` runs them before the verifier and feeds failures into the autofix loop as `tool:<name>` findings. Failures in untouched files are reported as pre-existing, never fixed. `/wa-setup` detects tool configs and proposes entries.
- `GITHUB.md`: walkthrough of the GitHub provider across the whole workflow.
- GitHub provider: after decomposition, `/wa-code` posts the bricks as one ticket comment.

### Changed

- `/wa-board` runs on Haiku; `/wa-code` and `/wa-autopilot` run on Opus.
- GitHub provider: a winning claim assigns the current account, and an issue assigned to another account is reserved (`claim` exits 3 naming the assignee). `release` removes the assignment only when the claim made it. `list`/`get` expose `assignees` and `reserved`; new `whoami` verb.

## [0.18.0] - 2026-09-30

### Changed

- GitHub provider: a sprint is a parent issue labeled `wa-sprint` with its tickets as sub-issues, so GitHub shows sprint progress natively. The parent stays off the board and can't be claimed. Hooks (template version 11) skip it on open and close it when the sprint lands. New repo variable `WA_SPRINT_PREFIX`, set by `provision`.

## [0.17.0] - 2026-09-30

### Added

- Milestones as release scope, for both backlogs (local: `backlog.milestones` in config; GitHub: repo milestones). New contract verbs: `milestones`, `list`/`create --milestone`, `set-field milestone`, `close-milestone`. New tasks join the newest open milestone.
- `/wa-release <milestone>`: checks the milestone's tasks landed, then follows the project's documented release flow (`release.doc`, found in Markdown, or written with the user first), confirming every outward step.

### Changed

- GitHub provider: the sprint moves to a `sprint:<name>` label, and the hooks no longer close milestones (template version 10).

## [0.16.0] - 2026-09-29

### Changed

- `wa-implementer` runs on Sonnet.

## [0.15.1] - 2026-09-29

### Fixed

- `/wa-task` never starts `/wa-grill`: it creates the task, then suggests `/wa-grill <#>`. An existing task passed to `/wa-task` is no longer forwarded to `/wa-grill`.
- GitHub provider: `/wa-feedback`, `/wa-validate`, `/wa-close` and later `/wa-code` rounds rewrite the PR description from the task file after pushing (current decisions, acceptance criteria checklist, status line). The Screenshots section is kept.
- README flow and plugin descriptions show the grill step.

## [0.15.0] - 2026-09-28

### Changed

- **Breaking:** `/wa-task` is split in two. `/wa-task` creates, cuts and places tasks: an idea becomes one task, a spec is cut into a few feature-sized tasks carrying their spec excerpt, no argument runs the prioritization pass. `/wa-grill` grills one existing task, writes its acceptance criteria and owns the GitHub grilling claim, branch and spec push.

### Removed

- `/wa-spec`: folded into `/wa-task`.

## [0.14.2] - 2026-09-28

### Changed

- `/wa-spec-to-tasks` renamed to `/wa-spec`. `/wa-task` given a spec document (file, URL or pasted doc) follows the `/wa-spec` rules.

## [0.14.1] - 2026-09-28

### Changed

- Plugin author set to Rémi Latapy, with the original author credited in the README and an MIT `LICENSE` carrying both copyrights.

## [0.14.0] - 2026-09-28

### Added

- `/wa-spec-to-tasks`: cuts a large spec at feature seams into a few tasks sharing one sprint, each carrying its spec excerpt. A focused spec becomes one task, whose grill starts from the excerpt.

## [0.13.0] - 2026-09-28

### Added

- Optional git worktree per task, at `{worktrees}/<slug>` (`paths.worktrees`, default `../<repo>-worktrees`, refused inside the repo). The main checkout never switches branch. Rules live in `wa-board → Worktrees`.
- GitHub provider: the grilled board comment links the spec file (hooks template version 9).

## [0.12.0] - 2026-09-26

### Added

- Pluggable backlog provider layer. `local` stays the default; `github` moves the backlog onto a GitHub Project so several agents in different worktrees share one board.
  - `providers/CONTRACT.md`: provider-neutral verbs, six states (`todo`, `grilling`, `grilled`, `coding`, `review`, `done`) and exit codes.
  - `providers/github/wa-backlog` (Python 3 stdlib + `gh`): atomic claims through `refs/wa-claims/<issue>/<phase>`, board listing in priority order, create/move/size/sprint, dependencies (`depend`, `blocked_by`), `link-pr`, PR screenshots through the `gh-image` extension, stale-claim detection and `provision`.
  - `providers/github/whackagent-board.yml`: hooks workflow that moves `grilled`, `review` and `done` from repository events.
  - GitHub sections in every skill, and `backlog.provider` config key. `/wa-setup` asks for the provider first, provisions the board and migrates a local backlog.
- `/wa-autopilot` on GitHub: draft PR delivery, stacking on an unlanded blocker, conflicting PRs rebased at round end, `/wa-validate` run before delivery (a validated ticket ships as a ready PR carrying the wiki update), and an AFK mode that runs the whole backlog with chain siblings coded in parallel.
- `WORKFLOW.md`: the ticket state machine, with Mermaid graphs.
- Kotlin convention pack (`conventions/kotlin/`: style, elegance, architecture global/app/package, compose, testing).
- `CLAUDE.md` for contributors.

### Changed

- Platform-neutral pipeline. Build uses whatever tool the repo uses (XcodeBuildMCP, `./gradlew`, SwiftPM, package scripts, cargo, go, dotnet, mvn, make). The runtime check picks its driver from `verify.platform` (`ios`, `android`, `web`, `desktop`, `server`, `cli`, `none`, or a list). `/wa-setup` detects Kotlin/Gradle, project kinds and UI toolkit, and supports two packs in a polyglot repo. Config defaults are neutral.
- Every prompt is English. `discussion_language` defaults to `en`, and task file headings stay English whatever the chat language.
- Marketplace points at the `rlatapy-luna/whackagent` fork.

### Fixed

- Commit author defaults to the repo's git identity instead of a hardcoded name.
- `wa-implementer` never prints credentials during runtime checks.

## [0.11.1] - 2026-09-21

### Fixed

- Task titles read as short labels, not narrative sentences, and summaries state the goal. The prioritization pass rewrites broken titles too.

## [0.11.0] - 2026-09-18

### Added

- Unified report card (`wa-code → Report card`), reused by `/wa-autopilot` and `/wa-feedback`.
- Voice rules (`wa-board → Voice`), referenced from every skill.

### Changed

- Tasks render as a two-line list (index, size, title, sprint tag, summary) instead of tables.

## [0.10.0] - 2026-09-15

### Added

- Sprints: an optional `sprint:` label grouping the tasks a big piece of work splits into. `/wa-board` filters by sprint; `/wa-autopilot` batches a sprint's todo tasks. Tasks of a sprint fork off `sprint/<sprint>`.
- `/wa-close`: commits, lands the branch (sprint merge, or `close.strategy`: `nothing`, `pr` or `merge`) and ends the task, always showing the git plan first.

### Changed

- `/wa-validate` no longer closes tasks or touches git.
- Skills, agents and templates are caveman-compressed.

## [0.9.0] - 2026-08-03

### Added

- `paths:` config block for backlog, tasks, wiki, reports and conventions, so a team can keep them in a folder it already shares.
- `/wa-validate`.
- `/wa-setup` on a configured project reconfigures: it diffs the config against the template, edits in place and moves files when a path changes.

### Changed

- One verifier sweeps four lenses (style, elegance, structure, correctness) and reports the lenses it covered.

## [0.8.0] - 2026-07-28

### Added

- `review.when`: `on_validation` (new default) runs the review once, over the cumulative diff, when the user validates; `each_round` keeps the previous behavior.
- `review.inline_micro_fixes`: `/wa-feedback` applies a micro-fix itself (≤2 files, ≤~20 lines, no new file or API change); anything bigger still goes to `wa-implementer`.

### Changed

- Pipeline collapsed to two subagents. `wa-reviewer` is deleted; `wa-verifier` becomes the read-only reviewer. `wa-implementer` drives the app it just built for the runtime check.
- `/wa-code` acts as a PM: plan, dispatch, never write code.
- `/wa-autopilot` runs independent tasks in parallel waves, one git worktree each.

### Removed

- `review.gate` and `review.conventions_model`.

## [0.7.0] - 2026-07-26

### Added

- `build.command` / `build.test_command`: the project's own build wrapper wins over the plugin default.
- `review.conventions_model` to run the checklist reviewer on a smaller model.

### Changed

- Review categories go from five to three: `conventions`, `structure`, `correctness`.
- Hard read budget for the implementer and reviewers, and line counts in the brief.
- Agents are resumed by the `agentId` returned at spawn.

## [0.6.0] - 2026-07-26

### Added

- `review.gate: auto` drops review lenses a round's diff cannot trigger.
- `branch.*` config block for per-task branches.

### Changed

- Rounds resume the same subagents with only the delta, and one implementer serves a whole task brick by brick.
- The understand phase emits a neighborhood brief handed to every subagent.

### Removed

- graphify exploration.

## [0.5.0] - 2026-07-25

### Changed

- Every grill question carries a recommended answer and a one-line reason.

## [0.4.0] - 2026-07-25

### Added

- `#` index on board rows, accepted by every skill that takes a task (`/wa-code 3`, `/wa-autopilot 2-5`).
- `/wa-feedback`: applies notes on a coded task through the same isolated pipeline as `/wa-code`.
- `/wa-setup` writes `.xcodebuildmcp/config.yaml` with incremental builds for Xcode projects.

### Changed

- `/wa-task` re-prioritizes the backlog after every new task; a bare `/wa-task` runs the pass alone.

### Removed

- `/wa-prio`: folded into `/wa-task`.

## [0.3.0] - 2026-07-08

### Added

- `wa-verifier` runtime check: installs the built app on a simulator, emulator or device through mobile-mcp, drives the UI against the acceptance criteria and captures screenshots.
- `verify` config block and acceptance criteria in the task template.

## [0.2.0] - 2026-07-01

### Changed

- Reworked README and skills; new Swift `architecture-global.md` module (YAGNI, SOLID, DRY, DI).

## [0.1.0] - 2026-07-01

### Added

- Initial release: `/wa-setup`, `/wa-task`, `/wa-prio`, `/wa-code`, `/wa-review`, `/wa-board`, `/wa-wiki`, `/wa-autopilot`, the `wa-implementer` and `wa-reviewer` subagents, Swift and TypeScript convention modules, and project templates.
