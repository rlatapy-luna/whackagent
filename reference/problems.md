## Problems

Problem with **task's environment or harness**, not task itself: tool that fails or fails silently, credential rejected, device or emulator missing, documented command wrong, MCP server absent, skill that won't load, instruction in whackagent that contradicts project. Task ambiguity stays `BLOCKED:` — never here.

- **Reported by** whoever hits it: you, or subagent receipt line `PROBLEMS: <one line each>` (implementer, verifier, screenshot agent).
- **Logged** — append to `{reports}/problems.md` (main checkout, never worktree), one line each: `- YYYY-MM-DD · <task id or slug> · <command> · <problem> · <what it cost: skipped check, workaround, blocked>`. File absent → create it, heading `# Problems`. Same problem already logged today for same task → skip.
- **Shown** — report card, one `⚠️ problem: <problem>` line under status line. Unattended run (`/wa-autopilot`): all of run's problems in final report, own section.
- **Never fix environment silently** to get past it (new credential, edited tool config, installed package): log it, work around only what task scope allows, say so.
- Log is evidence for whoever tunes the harness (`/claude-api harness-audit` reads it). Never trimmed by agents: user's to clear.
