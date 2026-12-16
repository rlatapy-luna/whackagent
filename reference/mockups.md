## Mockups

UI built from a picture (Figma frame, image, proto) → PR shows it: screenshots table gets **Expected** column, Before | Expected | After. Reviewer compares result to design, not to words. Screenshots themselves: **reference/code-github.md**, *Screenshots*.

- **Record** — source given at any step (idea, spec, ticket `description`, grill answer, feedback note) → one line per screen state in `## Context / Decisions`:
  `Mockup: <screen> · <state> — <ref>`
  - Screen = glossary **Screens** name when listed, else its type. State omitted = default. Component → its name, variant.
  - `<ref>` = Figma URL **with `node-id`** (frame, not whole file), image URL, or image path in repo. Figma URL without `node-id`, or node holding several screens → list its frames, one line each; can't read it → ask for frame links.
  - Image pasted in chat or sitting outside repo → copy to `{wiki}/mockups/<slug>-<screen>.png`, ref = that path. Source ships with task, committed like proto sources. No file to copy (paste gives no path) → ask for path or link.
  - `Proto:` line = mockup too (**wa-proto → Do**): no second line. Same screen has `Mockup:` → `Mockup:` wins.
  - Mockup is reference only when change is built from it. Inspiration, competitor app, screenshot of bug → no line.
  - Superseded by later decision → drop or replace line: stale mockup makes right code look wrong.
- **Export** — by session holding the tools, never by `wa-screenshot`. Before shots, only states of screens diff touches, into `<out dir>/mockups/<screen>-<state>.png`, longest side ≤ 900 px (`sips -Z 900 <png>` macOS, `magick <png> -resize '900x900>' <png>` else):
  - **Figma** → Figma MCP: screenshot of node (`get_screenshot`, `fileKey` + `nodeId` from URL, `-` → `:`), download link it returns. No MCP → REST `GET https://api.figma.com/v1/images/<fileKey>?ids=<nodeId>&format=png&scale=2` when `FIGMA_TOKEN` set.
  - **Image** → copy or download (GitHub attachment of private repo: `curl -L -H "Authorization: token $(gh auth token)"`, only to `github.com` URL).
  - **Proto** → open source html in browser automation, set its controls to that state, shoot device frame alone, controls panel out.
  - Fails (no access, no tool, node gone) → no Expected for that state, said in PR body: `mockup not exported: <screen> · <state> — <reason>`. Never blocks round. Never redraw mockup, never pass app shot as expected.
- **Shots** — `<caption>.expected` beside `<caption>.before` / `<caption>.after`, same caption, same state, same theme. New screen → `<caption>.expected` + `<caption>.after`, Before shows `—`.
  - `pr.screenshots: validation` → `wa-screenshot` handed `mockups:`, one `<screen> · <state> = <png>` per line. It shoots those states and names files.
  - `each_round` → implementer returns final state only: you rename its shot `<caption>.after`, add `<caption>.expected`.
  - Expected without after → not uploaded.
  - Mockup line added or changed since last upload, screen didn't move → export + upload that `.expected` alone, `--keep` (plus `.after` when screen sits there as single shot).
- **PR body** — agents block, right after summary: `Mockups: [<screen> · <state>](<ref>), …`. URL refs only; repo path → link to file on ticket branch. Proto → artifact link.
- **Gap** — expected and after differ on something criteria or decisions don't explain → say it in report, one line per gap. Never fix silently at validation, never hide it.
