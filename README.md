# whackagent

A Claude Code plugin for your entire development flow.

## Features

- **codebase knowledge**: project knowledge base — a wiki the skills read before searching the code.
- **task management**: create tasks from an idea or cut a whole spec into a few, grill each until it's clear, prioritize and track them.
- **code pipeline**: implement a task, review it, and prove it runs — the implementer exercises what it just built to confirm the task actually works. On by default where it matters most, unattended runs (`verify.mode`); attended, you test it yourself.
- **any stack**: iOS, Android, KMP, web, desktop, server, CLI, library. Build uses your project's own command when it has one (`build.command`), else the build tool it finds (XcodeBuildMCP, `./gradlew`, package scripts, cargo, go, dotnet, …). Your own lint and static-analysis tools (detekt, SwiftLint, ESLint, ruff, …) run where you declare them in `tools:`, see [Project tools](#project-tools). The runtime check picks its driver from `verify.platform`:

| Platform | Driver |
| --- | --- |
| iOS | XcodeBuildMCP (simulator), [mobile-mcp](https://github.com/mobile-next/mobile-mcp) (device) |
| Android | Google's [`android` CLI](https://developer.android.com/tools/agents/android-cli) (emulator or device), mobile-mcp when it isn't installed. The emulator is leased from [berth](https://github.com/LunabeeStudio/berth) when it's on the PATH (screenshots then go through `berth screenshot`, 0.10.0 or later, cropped to an element by its resource-id), else the connected one is used, else one is started headless |
| Web | browser automation MCP (Playwright, Claude in Chrome) |
| Desktop | desktop / computer-use MCP when configured |
| Server | starts it, hits endpoints with `curl`, reads the logs |
| CLI | runs the binary, checks output and exit code |

## Installation

Add the marketplace, then install the plugin:

```bash
/plugin marketplace add rlatapy-luna/whackagent
/plugin install whackagent@whackagent
```

## Commands

| Command | Description |
| --- | --- |
| `/wa-pitch <pitch>` | Kicks off a project from your pitch: grills it (user, core loop, v1 cut, screens, data, stack), writes `{wiki}/pitch.md`, seeds the glossary, optionally previews the screens through `/wa-proto`. Creates no task: `/wa-task <pitch page>` cuts it next |
| `/wa-setup` | Config + scaffolding (`.lunabee/agents/`). On a project already set up: reconfigure, plus migrations of older task files (`/wa-setup migrate` for those alone) |
| `/wa-board` | Dashboard: backlog list, suggests the next action (runs on Haiku) |
| `/wa-board <sprint\|milestone>` | Same, filtered to one sprint or milestone, with its progress |
| `/wa-pane` | Opens the live backlog pane (see below) |
| `/wa-task <idea\|spec>` | Creates the task, then re-prioritizes the backlog and suggests `/wa-grill` (never starts it); a large spec is cut into a few feature-sized tasks (one sprint), each carrying its spec excerpt |
| `/wa-task` | No argument: prioritization pass only — reorders, YAGNI, can split |
| `/wa-grill [task]` | Grills one task until it's clear (grill-me, includes architecture), writes its acceptance criteria |
| `/wa-grill [task] --afk` | Same full grill while you're away: Claude answers every question with its own recommendation and tags each decision `(afk assumption)` in the task (`(afk assumption · product intent)` for a guess about what you want), then lists them for you to check before `/wa-code`. It never splits the task, moves it to a track or opens a proto on its own: it proposes those in its report |
| `/wa-code <task>` | Full pipeline: understand → code + test → review → verify → report |
| `/wa-fast <prompt>` | Fast path for a small, clear change: creates the task from your prompt (acceptance criteria written by Claude, its assumptions tagged and listed), codes it through the same pipeline as `/wa-code`, updates the wiki, and leaves it `validated`. No grill, no verifier: you test, then `/wa-close`. A prompt too big for one task is sent to `/wa-task` first. Under the GitHub or Plane board it walks every board state in one run (ticket, spec, code) and ends with the PR ready |
| `/wa-feedback [task] <notes>` | Applies your notes on what was built — fixed in the session when it fits, through the implementer when it pays, conventions loaded either way |
| `/wa-validate [task]` | Your green light: "this is the feature I asked for" → runs the verifier on the whole diff. Doesn't close; touches git only under the GitHub provider, where a clean verdict marks the ticket PR ready |
| `/wa-close [task]` | Ends the task: commit, land the branch (sprint merge, PR ready for review, or nothing — `close.strategy`), delete branch + worktree, `done`. GitHub provider: merges the ready ticket PR on your yes |
| `/wa-close <sprint>` | Lands a complete sprint later: sprint PR when its branch holds unlanded work, else closes the GitHub sprint parent (asks first) |
| `/wa-release [milestone]` | Ships a milestone: checks its tasks landed, then walks you through the project's own documented release flow, confirming every outward step (finds the doc, or interviews you and writes it first) |
| `/wa-autopilot [tasks\|sprint\|milestone]` | Applies wa-code on 1..n tasks autonomously, one branch per task, independent ones in parallel. A task you name runs from whatever state it's in (grills, codes, validates or refreshes what's left; never closes) |
| `/wa-review [scope]` | Standalone review, 4 lenses (diff / path / project) — audit, optional `--fix` |
| `/wa-wiki` | Updates the wiki |
| `/wa-wiki <feature>` | Looks up info in the wiki, then the code |
| `/wa-proto [idea\|task]` | Prototypes a UI idea as a Claude artifact: light/dark, a controls panel for states and variants, a Copy choices button to paste your current view in the chat, real content, the target platform's look. No argument: what you're talking about. Run alone it touches no task; inside `/wa-grill` the grill records the proto link in the task's decisions and its source ships with the task |

Each step suggests the next one. You never have to figure out what to run.

One skill has no command: `wa-wording` (you never type `/wa-wording`) loads by itself whenever Claude writes or edits UI copy outside the task pipeline, with the same rules as the [wording module](#ui-copy-wording).

### Backlog pane

In a project with `.lunabee/agents/config.md`, a live pane beside the conversation shows the backlog in the `/wa-board` format: one section per state, sprint and milestone progress, and one tab per milestone to filter the board, lowest version first, then **All**. The board opens on the lowest milestone. Each task carries buttons for the moves its state allows (`grill`, `code`, `feedback`, `validate`, `close`, and `merge` on a ready ticket PR under the GitHub provider), plus `autopilot` on every task not done; pressing one types the command into the prompt, it never runs it. The pane refreshes as task files change (local provider). Under the GitHub provider it calls GitHub only when it opens and on `↻ refresh`, to spare the API rate limit; task files of tasks in flight still reload as they change.

🎉 Done and 🚫 Canceled show their three most recent tasks; `+N more` lists them all and `show less` folds them back. **🏁 Sprints**, at the top of the board, lists each sprint (GitHub: every open `lb-sprint` parent, with its `#n` and milestone) with its progress; `▸ N tickets` unfolds its tickets under it, and once all of them are closed it shows `· complete` with a `close` button that fills `/wa-close <sprint>`. On a milestone tab it keeps the sprints of that milestone. A milestone still open whose tasks are all landed (at least one done, none left) shows `🎯 0.4.0 — 5/5 · ready to ship` with a `release` button that fills `/wa-release 0.4.0`; tracks never get one. Under the GitHub provider, an issue closed as not planned shows under 🚫 Canceled, never under 🎉 Done. The pane lists canceled tasks only on a milestone tab, not on **All**. Each state has its emoji on the board's sections, the task tabs and the task details: 📥 todo · 🔥 grilling · 📐 grilled · 🔨 in progress / coding · 👀 review · 👍 validated · 🎉 done · 🚫 canceled.

`[ hide board ]`, first in the pane header (hotkey `b` while the pane has the keyboard), folds the board away down to an open-task count, and `[ show board ]` brings it back, for the session; tasks in flight stay. Below the board, **Tasks in flight** has one tab per task being worked on right now, wherever your terminal is (main checkout on `main`, or a worktree): local tasks in progress; under the GitHub provider, your tickets (assigned to you) in `grilling` or `coding`. The one checked out where the session runs comes first, marked 📍. A tab shows its state and phase, PR (in the terminal a button that opens it in your browser with `gh pr view --web`, so it works in any terminal; a link in the desktop app and VS Code), task type and open blockers, worktree, sprint with each sibling's state, acceptance criteria marked ✅ / ❌ from `## Verification`, bricks, the last review round, verification notes and feedback rounds, with the task's action buttons. Task files are read from the worktree when there is one, else from the ticket branch (`git show`, no fetch).

When a command ends on its `→ next:` line, the command it recommends (`/wa-validate 216`) is offered as the prompt's suggestion: press Tab to take it, edit, Enter. This works with the pane closed. `/wa-pane` opens it. To open it on its own at session start (when the terminal is at least 144 columns wide), turn on **Open backlog pane at start** (`auto_open`) in the plugin's settings in `/config`. The pane is built on Claude Code's function hooks, an early-access API: on a Claude Code build that can't load it, the skills keep working without it.

Task commands (`/wa-grill`, `/wa-code`, `/wa-fast`, `/wa-feedback`, `/wa-validate`, `/wa-close`, `/wa-autopilot`) rename the session after the task they work on, once they have resolved it: the project, the ticket number under the GitHub provider, and the task's short title, such as `shop · #12 Login Apple` (local: `shop · Login Apple`). Two tasks keep both titles; three or more (an autopilot batch) keep only the numbers. The rename goes through the same function hooks, so it works whether the pane is open or not. The plugin also renames a session that has no name yet as soon as it claims a ticket (`grilling` or `coding`, through `wa-backlog`, the project's `.lunabee/board/lb-backlog` or `.lunabee/board/lb-board`), so the session is named even when the agent forgets to; the task command's own rename then replaces it, which is how an autopilot batch gets all its numbers. Turn it off with **Name session after its task** (`rename_session`) in the plugin's settings in `/config`.

Under a GitHub or Plane board, a session that claims a ticket for coding (`/wa-code`, `/wa-fast`, `/wa-feedback`, `/wa-validate`, `/wa-autopilot`) then watches that ticket's PR with `gh`, once a minute, until the PR is merged or closed. When a review is submitted there (changes requested, a comment, an approval with a message), your own included, though not the replies `/wa-feedback` posts and signs, the session offers `/wa-feedback #12` as the prompt's suggestion, with a toast naming the reviewer. Set **Act on PR reviews** (`review_feedback`) in the plugin's settings in `/config` to `run` to have `/wa-feedback` start on its own in that same session, once it is idle, or to `off` to stop watching. Only the session that claimed the ticket last acts on its reviews: no session open on it, nothing runs, and no other session picks it up. Reviews already on the PR when the watch starts are left to the round that claimed it.

### Referring to tasks

`/wa-board` numbers every row (`#` column), continuously across sections. Anywhere a task is expected you can pass that number instead of the slug — single, list, or range:

```
/wa-code 3
/wa-autopilot 2,4,5
/wa-autopilot 2-5
/wa-grill 3
```

The number is display-only: it comes from the current backlog order, so it changes whenever the backlog is reordered (which happens on its own each time a task is added). The command always echoes what it resolved (`3 → sync-offline`) before doing any work, so a stale number can't silently run the wrong task.

### Sprints

A big piece of work rarely fits in one task. Refactoring the login screen is four or five of them, and you want to see them as one thing. That's a **sprint**: an optional label on a task.

```yaml
sprint: login-refacto
```

There is no sprint file and no command to create one. A sprint exists the moment a task names it, and stops existing when its last task closes. Most tasks never get one — it's there for the big ones.

Where it shows up:

- **`/wa-board`** grows a `Sprint` column (only when at least one task has a sprint) and prints progress per sprint: `🏁 login-refacto — 2/5 (1 in review, 2 todo)`. `/wa-board login-refacto` narrows the whole board to that sprint.
- **`/wa-task`** sets it: when you name one, or when the grill splits a `large` task — the children are born into the same sprint, which is the case sprints exist for. On GitHub the split ticket itself becomes the sprint: it keeps its number, history and milestone, and the children become its sub-issues. It never invents one silently; it proposes in one line.
- **Prioritization** keeps a sprint's tasks contiguous in the backlog. The sprint moves as a block, and you order tasks inside it (dependencies first). Pulling one out of the block is allowed, and it says why.
- **`/wa-autopilot login-refacto`** batches the sprint's `todo` tasks — leaving alone the ones already in review or validated, and echoing what it skipped.

- **`/wa-close`** merges the task branch into the sprint branch (with `close.strategy: pr`, it opens a ready-for-review PR onto it instead), and notices when the sprint's last task closes — then it offers to land the sprint branch itself. The sprint branch lands with a merge commit, never squashed, so each ticket's history survives on the target.

Sprints deliberately aren't a status and aren't a backlog section: a sprint cuts across statuses (some tasks done, some in review, some untouched), and status sections are what tells you what to do next. There's no sprint status to set either — a sprint is complete when its tasks are. `/wa-code`, `/wa-feedback`, `/wa-validate` and `/wa-close` stay per task — one task at a time is how you review and merge.

### Milestones

A milestone is a **release scope**: what ships together (`0.3.0`, `sprint 14`). It is not a sprint. A sprint groups the tasks of one feature and gets its own branch; a milestone groups whatever ships in one release and owns nothing. A task can carry both, either, or neither.

```yaml
milestone: 0.3.0
```

You own the list. With the local backlog it's `backlog.milestones` in the config, oldest first; with the GitHub backlog it's the repo's milestones. Agents never create or rename one; `/wa-release` closes it once the release is done, and only on your yes.

**Every new task joins the highest open milestone**, by version order of the titles (`0.3.0` beats `0.2.1`, even when `0.2.1` was opened later; digit runs compare as numbers, so `0.10.0` beats `0.9.0`). The current and past milestones are committed scope, so a new idea never grows them without you saying so. Name another one when you create the task (or later) to override it, or say "no milestone". A task split by the grill keeps its parent's milestone, since it replaces the parent inside the same scope. With no milestone open, tasks get none and nothing changes.

`/wa-board` prints one progress line per milestone, highest first, and marks where new tasks go: `🎯 0.3.0 — 0/3 (3 todo) ← new tasks`. `/wa-board 0.3.0` and `/wa-autopilot 0.3.0` take a milestone like they take a sprint.

### Tracks

A track is a **long-shot feature that lives beside your base branch** on its own long-lived trunk, like a server experiment on `develop_synchro` next to `develop`. It may land one day or never. Without tracks configured, nothing in this section applies and the flow is unchanged.

```yaml
branch:
  tracks:
    server: develop_synchro   # milestone title: branch
```

- **Membership is a milestone.** A task in the `server` milestone forks from `develop_synchro` and opens its PR there, sprint branches included. Every other task forks from `branch.base` as usual.
- **New tasks never join a track by default.** The default milestone skips tracks. When an idea clearly belongs to one, `/wa-task` or `/wa-grill` suggests the track with a reason, and only your yes moves it there.
- **Moving a task that already has a branch** rebases its commits onto the other trunk, resolves conflicts through the implementer, shows you the diff, force-pushes after you confirm and retargets the PR. A move always resets validation, since the same diff now runs on a different codebase.
- **Syncing.** `/wa-board` shows how far the track lags (`🎯 server — 2/6 (2 in review, 4 todo) · 30 behind develop`), and `/wa-code` offers a sync before forking off a stale trunk. A sync merges the base into the track through a `lb-sync/<track>-<date>` PR, never a rebase, and it only runs on your yes.
- **Back-ports.** Shipping part of the track early on the base is a plain task with `ported-from: #<pr>` in its task file. The next sync knows that code is a duplicate and keeps the track version.
- **Landing.** When the long-shot wins, you create a task with `lands: <track>` on the release milestone it ships in. It is grilled like any task, then does a final sync and merges the track into its branch for one PR onto the base, to be merged with a merge commit. After it lands, whackagent offers to remove the track from the config.
- **Abandoning.** On your word, the track's open tasks are canceled and the config entry goes. The branch is kept.
- `/wa-release` refuses a track milestone, and `/wa-autopilot` never moves, syncs or lands a track.

### Releasing

`/wa-release 0.3.0` ships a milestone. With no argument it lists the open milestones and suggests the lowest one, since that's the scope that ships next.

1. **Readiness.** Every task of the milestone must have landed. Unfinished tasks are listed, and you choose: move them to the next milestone, finish them first, or ship anyway. A task merged into a sprint branch that never reached the target branch blocks the release.
2. **Your release flow, not a generic one.** whackagent doesn't know how your app ships (store, registry, deploy, tag, or nothing), so it never guesses. It reads the flow from `release.doc` in the config. If that's empty, it searches your markdown (`RELEASING.md`, the wiki, a *Release* section in `CLAUDE.md`, `CONTRIBUTING.md` or `README.md`) and asks you to confirm what it found. If there's nothing, it offers to interview you and write `{wiki}/release.md` first, suggesting answers from what the repo shows (CI files, fastlane, version files) without assuming them.
3. **Step by step.** It shows the whole plan, then runs the steps in the doc's order. Local steps (version bump, release notes drafted from the milestone's tasks, builds, tests) run after one yes. Every outward step (commit, tag, push, merge, publish, upload) shows its exact command and waits for its own yes. Steps the doc gives to a person (store console, signing) come with instructions, and it waits for you to say done.
4. **Close.** Progress goes to `{reports}/release-<milestone>.md`, so an interrupted release resumes where it stopped. At the end it offers to close the milestone and to fix the doc wherever the real run differed from it.

### Project tools

Lint, static analysis and format checks are your project's, not the plugin's. Declare them in the `tools:` block of `.lunabee/agents/config.md`, and `/wa-setup` proposes entries when it finds a tool config (`detekt.yml`, `.swiftlint.yml`, eslint, ruff, golangci-lint, clippy…):

```yaml
tools:
  - name: detekt
    run: ./gradlew detekt
    fix: ./gradlew detekt --auto-correct   # optional
    when: [code, validation]
```

- **`code`**: the implementer runs the tool after build and tests, at the end of every `/wa-code` and `/wa-feedback` round. A failure in a file the task touched counts as a red build, so it gets fixed with the code.
- **`validation`**: `/wa-validate` (and `/wa-autopilot`) runs the tool before the verifier. Failures join the autofix loop as `tool:<name>` findings, and the implementer tries the tool's own `fix` command before fixing by hand. The verifier is handed the tool output, so it doesn't spend its review re-reporting what the tool already enforces.

Each `run` covers the whole project. A failure in a file the task never touched is pre-existing: it's reported, never fixed, since it's not the task's scope. No `tools:` entry means no tool runs.

**Strict linter** (`lint`, default `none`). When a Swift, Kotlin or TypeScript project runs no linter, `/wa-setup` offers to install a strict one built from the convention modules: SwiftLint (`.swiftlint.yml`, every rule an error: explicit types, `.init()`, member order, header, `Logger` not `print`, no Combine, no force unwrap, Swift Testing, previews, style accessors), detekt with ktlint rules through `detekt-formatting` (`maxIssues: 0`: docs, member order, expression bodies, no `TODO`, trailing commas, `GlobalScope`), or ESLint `strictTypeChecked`. It becomes one more `tools:` entry run at `code` and `validation`, so nothing new in the flow. Old code is autofixed on your yes, the rest frozen in a baseline that only shrinks, with a task offered to clear it. Running it inside the build itself (SwiftLint build plugin, `prebuild` script, `preBuild` depending on detekt) is a separate question, never forced. Each convention section the linter enforces carries a `lint:` line naming its rules; with `lint` set, the verifier skips those rules and reports any disable comment or edit to the linter config or baseline as critical. The implementer never disables a rule: when one can't be met, it stops and asks. The config is yours; `/wa-setup` reconfigure offers new template rules, never removes yours.

**Architecture tests** (`archtest`, default `none`). What a linter can't see, a unit test can. For Swift and Kotlin, `/wa-setup` offers a suite built from the architecture modules, one file per subject and one test per rule, each failure saying why and how to fix it with the convention it comes from:

- **Swift** (`harmonize`): an `Architecture/` package of [Harmonize](https://github.com/perrystreetsoftware/Harmonize) tests. View models behind a protocol with a UI and a mock implementation, views generic over their view model and never holding a store, stores `@MainActor @Observable`, coordinators as views, no class inheritance, errors as enums, no global `Models/` folder, extensions in `Extensions/` (packages: no flat target, tests mirror sources). Runs on macOS in seconds: `swift test --package-path Architecture`.
- **Kotlin** (`konsist`): an `architecture/` Gradle module of [Konsist](https://docs.konsist.lemonappdev.com) tests that reads the sources without building them. No type-bucket packages (`viewmodels`, `repositories`, `models`…), no `Context`, `View` or UI toolkit type in a view model, UI code never importing the data layer, no inheritance from a project class (sealed parents excepted), every `…Error` type sealed. Layer names aren't hard-coded: `Layers.kt` holds your own (presentation suffix such as `ViewModel` or `Presenter`, UI and data packages), filled at setup from the pattern your project already follows. `./gradlew :architecture:test`.

It becomes a `tools:` entry named `archtest` run at `validation`, so its failures join the review as `tool:archtest` findings. Old code is frozen in a baseline that only shrinks: an entry whose rule now passes fails the run, and that counts as the task's own failure (the task fixed it, so it deletes the entry), even though the baseline file isn't in its diff. Convention sections the tests prove carry an `arch:` line; with `archtest` set, the verifier no longer judges those rules by eye. Agents never edit the suite or the baseline beyond deleting a stale entry. Add the run to your CI.

### Pull requests

Every PR whackagent opens (the ticket's draft, the `/wa-close` PR, a sprint PR) follows your repo's conventions, set in the `pr:` block of `.lunabee/agents/config.md`. `/wa-setup` proposes it from what it finds: your PR template, CODEOWNERS, a PR section in `CONTRIBUTING.md`, the title style of recent merged PRs, your labels.

```yaml
pr:
  template: auto            # your repo's PR template, sections filled from the task file
  title: "[#{n}] {title}"   # {title} {n} {slug}
  labels: [whackagent]      # added when the PR opens
  assignees: ["@me"]
  reviewers: [my-org/android]   # requested when the PR goes ready, never on a draft
  doc: CONTRIBUTING.md#Pull requests   # rules the keys can't express (changelog line, size limit)
  screenshots: validation   # GitHub provider: when UI screenshots are taken (validation | each_round | off)
  screenshots_replay: off   # iOS: replay one XCUITest per ticket on base and branch (needs the target /wa-setup adds)
  how_it_works: true        # ticket PR: Changes lines fold open on how the change works
```

- **Every PR gets at least one label from your repo's own labels**, on top of `pr.labels`: the best fit for the change (bug, feature, docs, then an area label if you have them; the task's `type` decides the kind when set), named in the report. Labels are never created; a repo with no labels at all gets PRs without one.
- **The template is filled, not replaced.** Its headings stay, each section is written from the task file, and its checkboxes are ticked only when a round proved them (build, tests, tools, runtime check) or the diff shows them.
- **whackagent's part sits in its own marked block**: `Closes #n`, a `Changes` list (one user-visible change per line: Add, Change, Fix, Remove, Improve), the acceptance criteria checklist, numbered manual test steps (setup, navigation path from launch to the feature, then each action with its expected result), the status line. A template with its own testing or changes section gets the steps or the list there instead. Each round rewrites that block only, so whatever a human added to the body stays.
- **Reviewers aren't pinged on drafts.** A draft is your turn to test; reviewers are requested when the PR goes ready.
- **Screenshots** (GitHub provider, diff that changes UI): with `screenshots: validation`, `/wa-validate` shoots the touched screens once the verifier is clean, before the PR goes ready. A new screen is shown as is; a changed screen gets a before | after pair, the before side built from the ticket's fork point in a temporary worktree. When the change was built from a mockup, the table becomes before | expected | after: give the Figma frame link, the image or the `/wa-proto` prototype in the task, the grill or a feedback note, it is recorded as a `Mockup:` line in the task file, and the agent exports it next to the shots and links it in the PR body (Figma needs its MCP server, or `FIGMA_TOKEN`). At most six states, one device, fixed status bar; a later validation re-shoots only the screens whose code moved. `each_round` shoots the final state after every coding round (what happens with no `screenshots` key); `off` takes none. A changed view used by two or more screens is also shot alone, cropped to its bounds, before | after (at most three, a few variants each), in the same section. On Android, a component whose `@Preview` needs no real data, and a view the app doesn't show yet (a component nothing calls, a screen no navigation reaches), are rendered from their `@Preview` with `android preview render`, no emulator needed; on other platforms a view the app doesn't show is listed as skipped. On iOS, `screenshots_replay: on` (default `off`) has `/wa-setup` add a `<App>Screenshots` UI test target with its own scheme, run by nothing else: the screenshot agent then writes one XCUITest per ticket (in the git-ignored `Generated/` folder, never committed) and `xcodebuild` replays it on the base and the branch, for identical before/after paths and fewer tokens; components use `snap(_:of:)`. Without the target, and on every other platform, the agent drives the app by hand as before. Images are uploaded as GitHub attachments (`gh pr edit --attach`, gh 2.102 or later, else the `gh image` extension), never pushed to a branch.
- **How it works** (`how_it_works: true`, what `/wa-setup` writes for new projects): in a ticket PR, each non-trivial `Changes` line folds open on how the change works, for a reviewer who never saw the task: before and now, the main type, the callers that change, a diagram only when there are branches or states (nodes are steps or states, never type names), the parts in execution order, and links into the PR diff. A diff adding three or more types gets one overview scenario above the list, and an optional Vocabulary fold points to your glossary terms. The size of each fold comes from `scripts/pr-check signals`, which reads the ticket's diff (Swift, Kotlin and TypeScript; other languages are judged from the diff). Without the key, the lines stay plain.
- **The body is checked before it is published.** PR bodies always go through a file (`--body-file`). When a session publishes the body of its own ticket PR, the backlog pane runs `scripts/pr-check check` first and refuses the call while it fails: banned words, `→` chains, a mermaid node that is a bare type name and, with `how_it_works: true`, a new type missing from the folds. Commit messages get the same wording check as a warning only. PRs of other branches (sprint, sync, release, setup migrations) are not checked.
- No `pr:` block keeps the previous behavior: no template, title = task title, assigned to you.

### Other settings

`/wa-setup` writes `.lunabee/agents/config.md` from [`templates/config.md`](templates/config.md), where every key carries a comment. The ones not covered above:

| Key | Default | What it does |
| --- | --- | --- |
| `discussion_language` | `en` | Language Claude talks to you in. Files and code stay in English |
| `ui_strings_language` | `""` | Language of user-facing strings (UI copy, protos). Empty follows `discussion_language`. Asked by `/wa-setup` only for a UI project when your strings don't already tell |
| `primary_language` | `generic` | Picks the convention pack: `swift`, `kotlin`, `typescript`, or `generic` for anything else |
| `review.inline_micro_fixes` | `true` | `/wa-code`, `/wa-feedback`, `/wa-validate` and `/wa-fast` may write code in the session when the change fits its context, instead of spawning the implementer. `false` sends every change through the implementer |
| `review.parallel_lanes` | `true` | `/wa-code` may split a task into 2 or 3 lanes, one implementer each, running in parallel: only when the lanes touch disjoint files, each builds without the others, and they share a contract fixed up front (the iOS and Android sides of a feature, a server and its web client). `false` or missing keeps one implementer per task |
| `review.public_doc` | `true` | The verifier requires doc comments on public API |
| `review.keep_patches` | `false` | `/wa-validate` saves each review round's base commit and diff to `{reports}/reviews/` (gitignored), so a past review can be replayed exactly when you evaluate changes to the harness |
| `build.test_command` | `""` | Test command; empty uses the build tool's own test task |
| `verify.target` | `local` | Where the runtime check runs: `simulator`, `emulator`, `device`, `browser` or `local` |
| `verify.recipe` | `""` | Path (or list) of the skill file that says how to get your app running, usually `.claude/skills/run-<name>/SKILL.md`. Agents follow it when they launch the app. Empty: they work the launch out from `verify.platform` |
| `branch.checkout_next` | `true` | After `/wa-close`, check out the next task's branch (with `branch.per_task` and `commit.auto_commit_after_validation`) |
| `backlog.provider` | `local` | Where tickets live: `local` (files), `github` (GitHub Project, [below](#shared-backlog-on-github)), or `plane` (Lunabee's Plane through the lb-board plugin, code on GitHub, [below](#board-on-plane-lunabee)) |
| `vcs.provider` | `github` | Code host (branches, PRs, claims) under a `github` or `plane` backlog. `github` is the only value; a config without the key behaves the same |

## Typical flow

Bootstrap once, then loop: describe → grill → code → you test → you validate → verifier → closed. Prioritization isn't a step you run — it happens on its own every time a task is added.

**0. Setup (once per project)**

```
/wa-setup
```

Detects language + project kind, scaffolds `.lunabee/agents/`.

**1. Describe a task — `/wa-task`, then `/wa-grill`**

```
/wa-task Sign in with Apple on the login screen
```

Creates `.lunabee/agents/tasks/login-apple.md` and stops there, suggesting `/wa-grill <#>`. You run `/wa-grill`: it grills the idea (grill-me) until it's clear, plans the architecture, and writes the spec + a size (🟢 quickwin / 🟡 medium / 🔴 large). Hand `/wa-task` a spec document instead and it first cuts it into a few feature-sized tasks, each carrying its excerpt of the spec — one proposal, created on your yes — then you grill them one at a time with `/wa-grill <#>`.

Before stopping, `/wa-task` prioritizes on its own — there's no separate command for it: a product-owner pass slots the new task where it belongs, applies YAGNI, and flags anything too big to split (asking first). You end up looking at a fresh, ordered board — top of the list is what to code next:

```
### 📥 Todo

1 · 🟢 **Login Apple**
    Sign in with Apple on login screen
2 · 🟡 **Offline cache** · `feed-offline`
    Cache the feed for offline reads
3 · 🔴 **Payments** ⚠
    Stripe checkout + receipts

🟢 quick win · 🟡 medium · 🔴 large · ⚠ not grilled
```

**2. Code it — `/wa-code <task>`**

```
/wa-code 1
```

A single command runs the whole coding cycle:

1. **Plan**: read the task, search the existing code to avoid rewriting, write a **BRIEF** (existing files + their sizes, what to reuse, layer boundaries, target layout) handed to the implementer so it doesn't re-explore the same ground (never to the verifier, which judges the change black-box), break it into bricks, plan the tests. The bricks are posted on the ticket as one comment, one line each (GitHub provider; nothing with local files). `/wa-code` and `/wa-autopilot` run on Opus, since this planning is where judgment pays.
2. **Code**: `/wa-code` codes the task itself when it fits its context (a few files, short build output), or hands it to one `wa-implementer` (runs on Sonnet) for the whole task, in one dispatch, when an isolated context pays (many files or bricks, long build logs, driving a device). It echoes which, and the rules are the same either way: it writes the feature *and* the tests and proves the build. It reads the build log even when the build is green: a new warning on a line the task wrote counts as a red build and gets fixed, never silenced (no suppression annotation, no lowered warning level) unless your conventions allow it. Warnings already in the code are counted, not fixed. One it can't fix within the task stays open, shows as `build ⚠️` on the report and comes back as a finding at `/wa-validate`, where you decide. The bricks of the plan are guidance, not steps: the implementer gets them all at once, orders, merges or splits them as the code shows, and owes one green build and test run at the end rather than one per brick. Its receipt says what became of each brick, and a re-sliced plan gets a fresh bricks comment on the ticket. With `review.parallel_lanes`, a task whose bricks fall into independent lanes (disjoint files, a build per lane, a contract fixed in the BRIEF) gets one implementer per lane, all running at once; the app is launched only once every lane is done and the whole build is green, and later fixes go to the lane that owns the file. When the session has a domain skill for part of the task (a Vulkan backend guide, a Room schema skill), whoever codes loads it rather than handing the slice to another agent; your conventions win where they disagree. `review.inline_micro_fixes: false` sends every change through the implementer. Once the implementer is done, `/wa-code` re-runs the build and tests itself and checks `git diff --stat` against the files the implementer listed: the card's `build ✅` is that run, not the implementer's word.

   **Who tests it is a setting** (`verify.mode`). Default `autopilot`: unattended runs get driven by the agent — taps and screenshots, a browser, `curl` against the service, or a CLI run, acceptance criteria checked against what it sees, because nobody else is there — while an attended `/wa-code` stops at build + tests and **you** validate by using it. `always` drives it every time; `off` never. Whatever the mode, the implementer may still launch the app when it can't write the feature without seeing it run (reproduce a bug, judge a layout) — that's implementation, and it says so rather than passing it off as proof. When the agent does drive the app, it also tries one input that should fail, where the task has one.

   **How the app starts is yours to write down once** (`verify.recipe`). If getting it running takes an env file, a database, seed data or a test login, `/wa-setup` can draft those steps, run them once in a throwaway worktree to prove them, and save them as `.claude/skills/run-<name>/SKILL.md`. The file also says how to start a separate instance, with its own port and database, so agents never touch the one you have running. If your project can't run two, agents skip the launch while yours is up and say so. The implementer and the screenshot agent then follow that file. It is the format Claude Code's own `/run-skill-generator` writes, so the built-in `/run` and `/verify` use it too: typing `/verify` before you test is a good extra check in attended runs. Don't name the file's skill `verify`: Claude Code asks for a project skill with that name before every commit, so the app would be driven on each round whatever `verify.mode` says.
3. **Report**: same card every time — **Problem**, **Goal**, **Done**, **To test** (checklist of what the agent didn't prove + regression zones), then a build · tests · tools · run · review status line (`tools` only when you declared some). Saved in `.lunabee/agents/reports/login-apple.md`, task moved to `review` — meaning *waiting for you to test it*. `/wa-autopilot` and `/wa-feedback` use the same card.

**3. Test it, iterate — `/wa-feedback`**, then **4. give the green light — `/wa-validate`**

The order matters, and it's the whole point of the flow: **code → you test → you validate → the verifier runs.** A review that happens before you've said "yes, that's the feature" reviews code three feedback rounds are about to move.

`/wa-validate <task>` is that green light. It says *"this matches my spec"* — nothing more. It does **not** close the task:

1. It dispatches one `wa-verifier`, which sweeps four lenses over the diff — **style**, **elegance**, **structure** (layers, boundaries, file tree) and **correctness** (real bugs, plus whether the diff meets the acceptance criteria) — and reports which ones ran (a lens it didn't cover is named in the report as not reviewed). It runs at medium effort, whatever the session's level. It's handed the diff hunks, so it judges the change instead of hunting for it, then autofix loops until clean. One agent rather than one per lens is a measured call: an isolated agent costs ~50k tokens of context before it reads a line, and every lens judges the same diff against the same rulebook — paying that twice bought nothing but duplicate findings to dedupe. And every round resumes the *same* agent rather than spawning a new one — it already holds its modules and the code, so round 2 costs a diff instead of a full re-read. A topic that single verifier keeps missing can get a checklist pass of its own, which the verifier runs itself ([Focused reviewers](#focused-reviewers)). The verifier judges black-box: it gets the diff, the task, the conventions and a line-counted file list, never the plan's map of the change.

2. The scope is the **whole diff** — the code plus every feedback round, in one pass. Sending three notes costs three fixes, not three reviews.
3. Findings are severity-ordered, autofixed in a loop, and written to the task's `## Review`. A clean verdict (or findings you explicitly accept) moves the task to `validated`, **not** `done` — the autofix may have changed code you'd tested, so you get to retest. Findings left open keep it in `review`.

   The autofix never fixes on the verifier's word alone. A finding is a claim: whoever fixes (the session or the implementer) checks each one against the code first, fixes the ones that hold, and rejects the others with evidence (the file and line, and what the code, the convention or the acceptance criterion actually says). The verifier then re-checks every rejection on its next round: it withdraws the finding, or holds it with new evidence. If the fixer still rejects it, the finding is **disputed**: it leaves the loop and comes to you with both sides, and you decide. Withdrawn and disputed findings are recorded in `## Review` with their evidence.
4. `/wa-validate` never closes anything. On the local provider it never touches git: retest, then **`/wa-close`** — next section. Under the GitHub provider a clean verdict syncs the wiki and marks the ticket PR ready (it stays a draft when autofix changed code since your test, until you retest and run `/wa-validate` again).

The whole loop, from code to a clean review:

```mermaid
flowchart TD
    code(["/wa-code"]) --> impl["wa-implementer<br/>bricks · build · tests · runtime check"]
    impl --> you{"you test it"}
    you -->|notes| fb["/wa-feedback<br/>defect · adjustment · rule → fixed<br/>new scope → /wa-task · invalid → evidence"]
    fb --> you
    you -->|"matches the spec"| val(["/wa-validate"])
    subgraph loop ["verify loop · up to 3 rounds"]
        ver["wa-verifier<br/>style · elegance · structure · correctness"]
        ver -->|findings| check{"wa-implementer checks<br/>each finding against the code"}
        check -->|holds| fix["fixed"]
        check -->|"doesn't hold"| rej["rejected<br/>file:line evidence"]
        fix --> ver
        rej --> ver
        ver -->|"rejection wrong:<br/>still open + new evidence"| check
    end
    val --> ver
    ver -->|"clean: fixed or withdrawn"| validated(["validated → you retest → /wa-close"])
    check -->|"rejected twice: disputed"| decide["you decide<br/>both sides shown"]
```

`review.when: each_round` (deprecated, still honored) adds a review after `/wa-code` and after every `/wa-feedback`. Reviewing code that is still moving costs a verifier round per note and adds little to the final pass, so `/wa-setup` no longer offers it. **No task closes unreviewed either way: `/wa-close` refuses a task the verifier never saw.**

Iterating before that green light is `/wa-feedback`:

```
/wa-feedback the button should be secondary, and the error toast is too aggressive
```

Feedback is where quality usually leaks: the change looks small, so it gets patched with no conventions loaded, nothing re-run and nobody reviewing. Here each note is fixed in the session when it fits there, so a one-liner doesn't cost an agent, or through `wa-implementer` when its own context pays (many files, long build logs, a device to drive) or when the implementer from the coding run is still alive and holding the code. Either way the governing convention modules are loaded first, build, tests and tools are re-run, the runtime check runs when `verify.mode` puts it on the agent, and every hunk ends up in front of the verifier at `/wa-validate`.

It also triages what you said: a **defect** gets fixed, an **adjustment** updates the acceptance criteria too, a **new feature** in disguise is sent back to `/wa-task` instead of being silently built — and a **rule** ("always do X") is offered up for your conventions file, so it stops being forgotten on the next task. A PR reviewer's comment is checked against the code like a verifier finding: one that doesn't hold is **invalid**, nothing changes, and the reply shows the file and line that prove it. Your own notes are never dismissed that way: when the code contradicts one, you're told what the code shows and asked.

**5. Close it — `/wa-close <task>`**

```
/wa-close login-apple
```

Retested and still good? This ends the task and puts the branch where it belongs. It's a separate command from `/wa-validate` because it answers a different question — not *"is this code good"* but *"where does this work land"* — and half of what it does to git can't be undone.

So it always shows the plan first and waits for a yes:

```
Closing login-apple

commit    : 2 uncommitted files → commit (Jane Doe)
sprint    : merge feature/login-apple → sprint/login-refacto
branch    : feature/login-apple deleted (merged)
worktree  : ../<repo>-worktrees/login-apple removed
after     : 🏁 login-refacto — 3/5

ok? [y/n]
```

Where the work lands depends on one thing: whether the task is in a sprint.

- **In a sprint** → merged into the sprint branch, unless `close.strategy` is `pr`: then it gets a PR onto the sprint branch, like a standalone task gets one onto `target`.
- **Standalone** → `close.strategy` in your config, asked at `/wa-setup`:

```yaml
close:
  strategy: nothing   # nothing | pr | merge
  target: main        # where pr/merge lands
  delete_branch: auto # auto = only once the code lives elsewhere
```

`nothing` is the default and stops after the commit — the branch stays, you open the PR yourself. `pr` pushes and leaves a PR ready for review onto `target`: a draft PR already open for the branch is marked ready (body refreshed, reviewers requested), otherwise a PR is opened ready. It never merges the PR; that stays a human's call on GitHub. It asks every single time, because a PR is visible to other people the moment it opens. `merge` merges locally without pushing. Under the GitHub backlog provider, `close.strategy` doesn't apply to tickets: `/wa-validate` marks the PR ready and `/wa-close` offers to merge it.

A branch is only deleted once its code exists somewhere else: merged into its sprint branch, or merged into `target`. `pr` and `nothing` keep it — a PR needs its branch, and so do you. The task's worktree (an autopilot leftover, or any task under `branch.worktree`) gets removed with it, and if it's dirty the command stops and asks.

When the **last task of a sprint** closes, the sprint branch becomes the thing to deliver, so the same `close.strategy` is offered for it — proposed, never done silently:

```
🏁 login-refacto — 5/5, last task closed.
→ Recommended: PR sprint/login-refacto → main   (close.strategy: pr)
  Otherwise: keep the branch, you ship it yourself.
```

**6. Keep knowledge fresh — `/wa-wiki`**

```
/wa-wiki
```

Updates the wiki. `/wa-close` runs it on every close (under the GitHub provider, a clean `/wa-validate` or autopilot delivery does), so the wiki lands in the same commit/PR as the code it describes; run it yourself only for a catch-up sync.

> Prefer autonomy? `/wa-autopilot` runs the `/wa-code` cycle across the top backlog tasks on its own, one branch per task — and tasks whose files don't overlap run **at the same time**, each implementer in its own git worktree. Give it a time window (`/wa-autopilot until 7:00`, `for 3h`) and it shows elapsed and remaining time at each wave, passes the deadline to its implementers, and starts no wave it can't finish; without one it runs what the batch needs. Problems with the environment (a tool that fails silently, a rejected credential, no device) are logged in `{reports}/problems.md` and listed in the report, as evidence for tuning the harness. It delivers **reviewed code**: built, run, then `/wa-validate` run by autopilot itself — its runtime check stands in for your green light — committed on its branch, task left at `validated`. You test it, then `/wa-close` (GitHub provider: the PR is already ready; merge it on GitHub or with `/wa-close`). Findings the autofix couldn't clear stay open: task left at `review`, listed in the report.

> **Branch per task.** Set `branch.per_task: true` (asked at `/wa-setup`) and `/wa-code` codes on `feature/<slug>` instead of your current branch. Combine it with `commit.auto_commit_after_validation` and `/wa-close` commits the task, then checks out the next task's branch for you — chain tasks without touching git.
>
> **Worktree per task.** Add `branch.worktree: true` (the third answer to the branch question at `/wa-setup`) and each task branch gets its own git worktree at `../<repo>-worktrees/<slug>` instead of being checked out in your repo. Your main checkout never switches branch, so several tasks can stay open side by side, and a dirty tree never blocks the next task. The folder is `paths.worktrees` and must sit outside the repo, so the nested checkout never gets indexed, searched or picked up by a build. The backlog and reports stay in the main checkout. The cost: each worktree builds from cold once, and you test from it (open your IDE, simulator or dev server there). `/wa-autopilot` uses the same folder.
>
> **Branch per sprint.** A task carrying a `sprint:` doesn't fork off `branch.base` — it forks off `sprint/<sprint>`, created from the base the first time a task of that sprint is coded (by `/wa-code` or by an `/wa-autopilot` wave). `/wa-close` merges each task back into it (with `close.strategy: pr`, through a PR you merge). That's the point: the third task of a login refacto starts from the first two instead of rediscovering them as a merge conflict. Nothing lands on a sprint branch before its task is reviewed and closed, so the base of the sprint stays code you approved. `branch.sprint_prefix: ""` turns it off.
>
> **Test branch.** With branches per task, two or more coded tasks waiting for your test on the same base (a sprint branch, or the trunk for standalone tasks) get merged into one local, throwaway branch, `lb-test/<base>` (`lb-test/sprint-login-refacto`), so you build and launch once and test them all instead of switching branches. `/wa-code`, `/wa-feedback` and `/wa-validate` rebuild it after their round, `/wa-autopilot` at the end of its run (one per base it touched), and `/wa-close` rebuilds it without the closed task or deletes it once fewer than two are left. It only takes committed work: on the local provider an attended round leaves its code uncommitted until `/wa-close`, so that task stays on its own branch. With `branch.worktree: true` it gets its own worktree (`../<repo>-worktrees/lb-test-<base>`); otherwise it is checked out in your repo only at the end of an attended `/wa-code`, `/wa-feedback` or `/wa-validate`, when the tree is clean (the 📍 line then names the coded branch too). `/wa-autopilot` and `/wa-close` only update the branch and never move your checkout. A task that conflicts with the others is left out and named in the report, never resolved there. The branch is never pushed, never landed and never the base of a PR, so teammates and the board never see it; each task branch stays the unit you validate and close. Every report ends with a 📍 line saying where to test: the branch you're on, the worktree, or the test branch. `branch.test_branch: false` turns it off (a config written before the key existed has it off).

## Shared backlog on GitHub

By default the backlog is files in your repo, for one agent at a time. Set `backlog.provider: github` (asked at `/wa-setup`) and it moves to a **GitHub Project** (or, at Lunabee, to a Plane board run by lb-board: [Board on Plane](#board-on-plane-lunabee)), so several agents in different worktrees, or on different machines, share one board without taking the same ticket.

The board doesn't require whackagent behind it. `/wa-setup` installs a **`BOARD.md`** contract in the project, plus pointers to it in `AGENTS.md`, `CLAUDE.md` and the Copilot and Cursor instruction files, a copy of the board CLI, and board sections in the PR template. `BOARD.md` holds the shared rules, the same on every board tool, plus one section for the project's tool (GitHub Project or Plane). Any dev, using any agent or work loop, follows that one file and the board stays right. See [GITHUB.md → One board, any work loop](GITHUB.md#one-board-any-work-loop).

Every ticket goes through six states. Agents only ever *take* a ticket; the rest is moved by what happens in the repo:

| State | Who moves it there |
| --- | --- |
| `todo` | an issue is opened (by `/wa-task`, or by hand on GitHub) |
| `grilling` | an agent claims it with `/wa-grill #12`, a lock, so no other agent grills it |
| `grilled` | the hooks workflow, when branch `feature/12-<slug>` is pushed with its spec and non-empty acceptance criteria |
| `coding` | an agent claims it for one round (`/wa-code 12`, `/wa-autopilot`, `/wa-feedback`, `/wa-validate`, `/wa-close`), a lock held only while the agent works |
| `review` | the hooks workflow, when a round's push opens the draft PR or updates it. Draft = your turn to test; a clean `/wa-validate` marks it ready = your turn to merge (on GitHub, or `/wa-close`) |
| `done` | the hooks workflow, when the PR is merged. The issue is closed. |

A closed-unmerged PR sends the ticket back to `grilled`.

- **Locks** are git refs (`refs/lb-claims/<issue>/<phase>`) created through the GitHub API. Creating a ref that already exists fails server-side, so when N agents claim the same ticket exactly one wins. The losers move on to the next ticket. The ref points at a commit naming the agent (`host:worktree`), so the board shows who holds what. Stale locks are flagged by `/wa-board` and cleared only by you (`/wa-task release 12`).
- **Reserve a ticket by assigning it.** An issue assigned to another GitHub account than the one your agent runs as can't be claimed by it. Assign yourself on GitHub, and other devs' agents leave the ticket alone; unassigned tickets stay open to everyone. Claiming assigns your account too, so a ticket your agent started stays yours until it's done; an aborted claim gives back only the assignment it made. The hooks handle the rest: a ticket reaching review with nobody assigned gets the dev who opened the PR or pushed the round, and a merged ticket is unassigned.
- **Where data lives:** the issue holds title and summary; the Project holds Status, priority (card order) and Size; a sprint is a parent issue (label `lb-sprint`, sprint name = its title in kebab-case) whose sub-issues are its tickets, so GitHub shows its progress bar. The parent stays off the board and closes when the sprint lands. The spec is the task file on the ticket branch, merged with the code. There is no local mirror.
- **Milestones are the repo's GitHub milestones** (see [Milestones](#milestones)). You create them on GitHub; "highest" is the open one with the highest title in version order. The hooks never touch a milestone, and the script never creates one; it closes one only when `/wa-release` asks, on your yes.
- **Order is yours.** New tickets land at the bottom. Agents reorder only when you run `/wa-task` with no argument, and apply the new order on your yes.
- **Setup:** `/wa-setup backlog` creates or adopts the Project, adds the columns without touching existing ones, installs the hooks workflow through a PR (a small caller of whackagent's reusable workflow, so hook fixes reach every project with each release, no new PR), and walks you through the `LB_PROJECT_TOKEN` secret (a classic PAT with `project` + `repo`, needed because the Actions token can't write to Projects). That token reaches every repository its account can, and any collaborator with write access can read it, so create it on a dedicated bot account. It can migrate an existing local backlog.
- **Workflow at a glance:** [WORKFLOW.md](WORKFLOW.md), short notes and diagrams: board states, whose turn it is, any work loop, the whackagent loop, merge, hook events.
- **Full walkthrough:** [GITHUB.md](GITHUB.md) explains what every command does on GitHub, the agent round, PRs, sprints, stacking and the gotchas.
- **Another tracker** (Jira, Linear, Trello, Notion) means a new board adapter in the backlog script implementing the same contract (`providers/CONTRACT.md`); the skills don't change. [providers/README.md](providers/README.md) lists the steps.

### Board on Plane (Lunabee)

Set `backlog.provider: plane` and the board lives in a project on Lunabee's Plane (https://projects.lunabee.ovh), while code, branches and pull requests stay on GitHub. whackagent doesn't hold the Plane board itself: **lb-board**, Lunabee's internal Plane board plugin ([LunabeeStudio/Lunabee-Plane](https://github.com/LunabeeStudio/Lunabee-Plane)), does. lb-board owns the cards, the claims, sprints (cycles), milestones (modules), dependencies, priority, and the hooks, which run on the "Lunabee Plane board" GitHub App, with no Actions runner. whackagent adds its workflow on top: `wa-backlog` forwards every board verb to the repository's `.lunabee/board/lb-board`, so the skills, the pane and the six states work as on a GitHub board.

**Needs:** the lb-board plugin (`/plugin marketplace add LunabeeStudio/Lunabee-Plane`, `/plugin install lb-board@lunabee-plane`, Lunabee GitHub access) and `PLANE_API_KEY` exported on each machine running agents.

**Setup.** `/wa-setup` runs `/lb-board-setup` (it adopts the Plane project, writes the `PLANE_*` repository variables, opens a setup PR with `.lunabee/board/lb-board` and `.lunabee/board/BOARD.md`, and has the repository added to the App) with `{tasks}` as the spec path, then commits whackagent's scaffold onto the same PR. A task file pushed on the ticket branch moves the card to Grilled, a PR to Review, a merge to Done, as on GitHub; `.lunabee/board/BOARD.md` has the rules, and `.lunabee/board/lb-board check` reports drift.

Not available: moving a local file backlog or a GitHub board to Plane, a Plane board set up before 2.0.0 on whackagent's own Plane provider (live boards run on lb-board), and the Plane board outside Lunabee.

## File tree created in your project

```
.lunabee/agents/
  config.md            # language, coding language, project_kind, review timing + modules, paths, commit + branch + close policy
  conventions/         # copied convention modules (only the useful ones) + project rules on top of a company skill
  BACKLOG.md           # task index (order = priority)
  tasks/<slug>.md      # one task = one file (frontmatter + body)
  wiki/index.md        # wiki summary
  wiki/glossary.md     # one word per thing (concepts, screens), used in UI, code, tasks and PRs
  wiki/pitch.md        # /wa-pitch only: what we build, for whom, v1 scope
  wiki/protos/         # /wa-proto sources (HTML), each also published as a Claude artifact
  wiki/<page>.md       # domain pages, [[wikilink]] links (Obsidian-compatible)
  reports/<slug>.md    # run reports, local only: /wa-setup gitignores them
```

A GitHub board adds `BOARD.md`, `.lunabee/board/lb-backlog` (the board CLI), `.github/workflows/lunabee-board.yml` (the hooks caller), the board pointers and the PR template sections. Everything whackagent writes into a project uses Lunabee names: `LB_*` repository variables, the `LB_PROJECT_TOKEN` secret, `lb-ignore` and `lb-sprint` labels, `refs/lb-claims/` locks, `lb-test/` and `lb-sync/` branches, `<!-- lb-agents -->` PR sections, and step names instead of command names in file comments. A teammate who doesn't run whackagent only sees Lunabee tooling. The one exception is the caller's `uses:` line, which names this repository.

That's the default layout. Every one of those paths is configurable — `paths:` in `config.md`, asked at `/wa-setup`:

```yaml
paths:
  backlog: docs/BACKLOG.md
  tasks: docs/tasks
  wiki: docs/wiki          # committed and browsable on GitHub, for teammates who don't run whackagent
  reports: .lunabee/agents/reports
  conventions: .lunabee/agents/conventions
  worktrees: ../<repo>-worktrees   # task worktrees, must be outside the repo
```

Relative resolves from the repo root (`{worktrees}` from the main checkout root, even inside a worktree); a sibling repo is a relative path too (`../team-wiki/docs`). The config is versioned and shared, so never put a user-specific absolute path (`/Users/<name>/…`, `~/…`) or your personal commit identity in it: leave `commit.author_*` empty and each committer's own `git config` identity is used. Only `.lunabee/agents/config.md` is fixed — it's the file that carries the paths. Omit a key and it takes the default above, so a config written before `paths:` existed keeps working. A project set up before `.lunabee/agents/` still has its `.whackagent/config.md`: every skill, the backlog pane and `wa-backlog` stop and point to `/wa-setup`, which offers to move everything into `.lunabee/agents/` (migration 0003). Moving a path after setup means moving the files yourself; nothing back-fills. Reports aren't versioned: everything in them already lives in the task file and the wiki, so `/wa-setup` adds them to `.gitignore` (and offers to untrack ones already committed). A shared wiki is also a good reason to set `compress_wiki: false` — caveman compression saves the agents tokens and costs your teammates readability.

## Task

```markdown
---
title: Login Apple          # short, explicit — the feature at a glance
summary: Sign in with Apple on the login screen   # one line, for the board
size: quickwin             # quickwin 🟢 | medium 🟡 | large 🔴
type: feature              # optional — feature | improvement | bug | refactor
sprint: login-refacto       # optional — groups the tasks of one bigger piece of work
milestone: 0.3.0            # release scope — set on creation to the highest open milestone
status: todo                # todo | in-progress | review | validated | done | canceled
                            # review = coded, waiting for your test · validated = spec approved,
                            # verifier passed, waiting for your retest
grilled: false             # true once it went through /wa-grill (grill-me)
wiki: [[auth]], [[onboarding]]
note:                       # trigger / free context (optional)
blocked_by: [sync-offline]  # optional — tasks whose code must land first
---

## Context / Decisions
## Acceptance criteria
## Implementation
## Review
## Verification
## Feedback
```

Two fields are optional, and a task file without them works exactly as before:

- **`type`** (`feature`, `improvement`, `bug`, `refactor`) is set by `/wa-task` from your request (it echoes `→ type bug`, correct it in one word) and refined by `/wa-grill`. It gives the commit prefix when your repo uses Conventional Commits (`feat:`, `fix:`, `refactor:`), the kind label picked among your repo's labels for the PR, and the title verb (a bug reads `Fix …`). Without it, all three are inferred from the change, as before. Under the GitHub provider it lives in the task file on the ticket branch, like `phase:`, and is set at the first grill; nothing changes on the issue or the board.
- **`blocked_by`** lists the tasks whose code must land first, written when `/wa-task` or `/wa-grill` records a dependency. A task with an open blocker (not done; a canceled blocker no longer counts) shows `⛔ <blocker>` on the board and in the pane, is never suggested as the next action, stays below its blocker when the backlog is prioritized, makes `/wa-code` warn before starting, and is left out of a `/wa-autopilot` batch until its blocker is done. Under the GitHub provider dependencies stay issue relationships (Plane: relations), and `wa-backlog claim <n> coding` refuses (exit 4) to start a `grilled` ticket while a blocker is open, unless `--blocked-ok` is passed: `/wa-code` passes it only after your yes, `/wa-autopilot` only when it stacks the ticket on its blocker or the blocker is unrelated.

Older projects pick these up through `/wa-setup`: on a project already set up it detects formats the plugin changed since and offers a migration for each, applied only on your yes. Today: old `note: Depends on …` lines become `blocked_by:`, and open tasks can get a `type:` backfilled from their titles. Migrations only edit task files; they never touch the GitHub board, `BOARD.md` or the hooks, and they don't commit.

## Conventions

Conventions are **modular**, one file per rule set, and **self-contained** (no dependency on another plugin). Two languages ship as multi-module packs with the same layout:

```
conventions/swift/                    conventions/kotlin/
  style.md                              style.md                 # file layout, naming, member order, doc/comments, format
  elegance.md                           elegance.md              # idiomatic code, not another language ported over; concurrency
  architecture-global.md                architecture-global.md   # YAGNI · SOLID · DRY, composition, DI, testability
  architecture-app.md                   architecture-app.md      # app tree: iOS (Coordinator → ViewModel → Store → View) / Android + KMP (UI → ViewModel → Repository)
  architecture-package.md               architecture-package.md  # library / CLI / server tree
  swiftui.md                            compose.md               # UI toolkit rules — copied ONLY if the project uses it
  testing.md                            testing.md               # Swift Testing / JUnit + coroutines-test, fakes
```

Single-file packs: `typescript.md` (front end and back end) and `generic.md` — the fallback for every other language (Rust, Go, Python, C#, Java, Dart, …). Generic is a starting point to grow with your team's rules, not a lesser mode: the pipeline, the runtime check and the review work the same whatever pack is loaded.

`/wa-setup` detects the language, the **kind** (`app` · `web` · `server` · `cli` · `package`) and the UI toolkit, then copies **only the useful modules** into `.lunabee/agents/conventions/` (no `swiftui.md` in a package without SwiftUI, no `compose.md` in a Ktor server). You edit these copies to adapt per project (e.g. drop public doc). A polyglot repo (KMP shared code + iOS app) can load two packs.

### Your company's rulebook

If your team already ships its coding rules as a skill in a Claude Code plugin (for example `lunabee-android:android-development`), `/wa-setup` finds it and offers to use it as the rulebook instead of copying whackagent modules that cover the same ground:

```yaml
review:
  modules: [skill:lunabee-android:android-development, android-development.md, architecture-global.md]
```

- `skill:<plugin>:<skill>` loads that skill by name on each machine, wherever and however the plugin was installed. There's no file path or local clone, so every project, machine and developer uses the same rulebook, and it updates with that plugin.
- Rules your team adds for one project (captured by `/wa-feedback`) go to a small project file listed right after it (`android-development.md` above), which wins on conflict. The skill itself is never edited.
- Every developer needs that plugin installed. If it's missing, whackagent stops and names the plugin to install rather than reviewing without it.
- On an existing project, `/wa-setup review` offers the skill when it shows up, and moves your team's own lines out of the copies it replaces.

The verifier and the implementer load exactly `review.modules`, in order, and nothing else in the tree.

### Rules scoped by path

A project with two packs (KMP shared code plus an iOS app, say) would otherwise load every pack on every spawn, so a Kotlin-only change pays for the whole Swift rulebook. A `review.modules` item can be a group with a `when` regex instead of a plain name; its modules load only when the change touches a file whose path matches:

```yaml
review:
  modules:
    - skill:lunabee-kmp:kmp-development
    - when: '\.kts?$'
      modules: [skill:lunabee-android:android-development, kotlin/style.md, kotlin/elegance.md]
    - when: '\.swift$|iosApp/'
      modules: [skill:lunabee-ios:ios-development, swift/style.md, swift/elegance.md, swift/apple.md]
    - wording.md
```

- `when` is matched with `grep -E` against repo-relative file paths, never file content. Plain items load always, so a list without groups behaves as before. A group keeps its place in the load order, where later modules win on conflict. A reference library follows its module: `apple/` pages are opened only when `apple.md` loaded.
- The verifier matches the diff's changed files, and a later round that touches a new pack gets that pack's modules then. `/wa-review` on a path with no diff matches the target files.
- The implementer starts before any diff exists, so it matches the plan: the files the brief lists, the target layout and every brick's targets. Groups the plan doesn't touch are handed as deferred, and the implementer loads one before its first edit of a matching file, so a file the plan missed still gets its rules.
- `review.focus` entries accept the same groups in their `modules`.
- `/wa-grill` reads the architecture modules of the groups matching what the task names, or of every group when nothing is named yet.
- Each dispatch prints one line, such as `modules: 9 loaded · skipped: \.swift$ (6)`, also recorded in the task, so a rulebook that didn't load is visible.
- A missing plugin only stops the run when its skill is in a group that loaded: a developer without the iOS plugin can still review a Kotlin change.

`/wa-setup` offers one group per pack when it sets up a polyglot project, and `/wa-setup` on an existing one offers to group a list that holds two packs.

With Xcode 27 or later, `/wa-setup` can also export Apple's own SwiftUI guidance from your Xcode (`xcrun agent skills export`) into `conventions/apple/`, indexed by the `swift/apple.md` module. The pages are a reference library, not rules: agents open only the page for the API they touch. Setup asks whether to commit the folder (about 170 KB, so teammates without Xcode 27 get it too) or gitignore it (better on a public repo, since it is Apple's text). Run `/wa-setup` again after an Xcode update to refresh it.

### UI copy (wording)

For a UI project (kind `app` or `web`, or SwiftUI / Compose detected), `/wa-setup` copies `wording.md` and its reference pages (`wording/`) into your conventions and lists it in `review.modules`. Every string the implementer writes goes down a ladder: remove it, show it (icon, button state, native empty state), shorten it, then tune its tone. A blacklist rejects the usual marks of AI-written copy (narrating what the app did, explaining the UI, filler politeness, dev jargon), and fixed guardrails cover destructive actions, errors, payment, permissions and legal text. Strings are written natively in each language, never translated, with each language's typography. The verifier checks the copy the diff adds, and existing copy the diff doesn't touch is never a finding.

Setup asks up to three questions about your app's voice, each with a recommended answer detected from your existing strings: base tone (`neutral`, `sober`, `complice`, `premium`, `energetic`, or your own), formal or informal address for languages that have one, and audience. Answers land in the module's **Project voice** block, yours to edit; strings you rewrite can become **Validated examples** the agents copy. On an existing project, `/wa-setup` (or `/wa-setup wording`) offers the module as new. No module means no UI copy rules, as before.

### Focused reviewers

One verifier sweeping every lens is the right default, but a long rulebook dilutes its attention: a topic like coroutines or Compose recomposition gets a skim among style, architecture and correctness. `review.focus` gives such a topic a pass of its own, which the verifier runs itself:

```yaml
review:
  modules: [skill:lunabee-android:android-development, android-development.md]
  focus:
    - name: concurrency
      modules: [skill:lunabee-android:kotlin-concurrency-review]
      when: 'suspend|Flow\b|Channel\b|\blaunch|\basync\b|Deferred|CoroutineScope|Dispatchers|withContext|flowOn|Mutex|Semaphore|stateIn|shareIn|collect|runBlocking|runInterruptible|runCatching|withTimeout|GlobalScope|launchWhen|LaunchedEffect|rememberCoroutineScope|produceState|snapshotFlow|runTest'
    - name: recomposition
      modules: [skill:lunabee-android:compose-recomposition-review]
      when: '@Composable|UiState|Presenter|Reducer|Mapper|remember|derivedStateOf|computedStateOf|Lazy(Column|Row|Vertical|Horizontal)|CompositionLocal|@Stable|@Immutable|onSizeChanged|onGloballyPositioned'
```

- After its four lenses, the verifier loads that entry's `modules` and runs one more pass on that topic alone, only when `when` (a regex) matches the diff's changed lines or file paths. A diff that never touches the topic costs nothing.
- The pass reports only that topic, with the mechanism behind each finding (what leaks, races or recomposes, and when). A clean verdict is a valid answer.
- It reads the whole diff, not just the matching files, because the cause often sits elsewhere: the mapper behind a recomposition, the caller behind a race.
- Review checklist skills installed in your session (the Lunabee plugin's `kotlin-concurrency-review` and `compose-recomposition-review`) get the same pass when the diff touches their domain, with no entry needed.
- No extra agent is spawned: the verifier already holds the diff, so a topic pass costs the checklist and the findings, not a second ~50k-token context. Findings come back in the verifier's one report, tagged with the topic.

`/wa-setup` offers entries when an installed plugin ships one-topic review checklists (the Lunabee plugin's `kotlin-concurrency-review` and `compose-recomposition-review`, for example), with the trigger regex the checklist carries. `review.focus: []`, or no key, keeps the single verifier, plus a pass for any session review checklist the diff calls for.

## Glossary

`/wa-setup` creates `glossary.md` in your wiki (`{wiki}/glossary.md`): one term per thing, with a `Never` column for the synonyms to avoid and a `Code` column for its name in source. Two tables, **Concepts** and **Screens** (dropped for projects with no UI). It is plain Markdown for the whole team. `/wa-task` and `/wa-grill` name things with its terms and propose a row when you name something new (added on your yes, written by `/wa-wiki`), the implementer uses its names in UI strings and new code, the verifier flags a `Never` word in new UI copy or identifiers, and PR test steps name screens from it. No glossary file means everything works as before.

## Skill dependencies

- **grill-me**: task clarification in `/wa-grill`
- **caveman**: config and wiki compression at setup and on each `/wa-wiki` (`compress_wiki: true`, saves re-reading tokens)

## Credits

Originally created by Benjamin Pisano. Maintained by Rémi Latapy. MIT licensed, see [LICENSE](LICENSE).
