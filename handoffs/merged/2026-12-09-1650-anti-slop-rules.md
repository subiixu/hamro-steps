# Anti Slop UI: write this project's UI rules and wire them in
status: done
agent: claude opus-5.5
brief: handoffs/briefs/2026-12-09-1635-anti-slop-rules.md

## What the user asked
Turn on the Anti Slop UI plugin (T-45): setup steps 1, 2, 3, 5 and 6 — project UI rules, AGENTS.md note, .gitignore block, plugin record. No scan, no UI changes.

## What changed
- New `ui-rules.md` fitted to Hamro Steps: direction lines from the PRD (family shared step goal, celebrate never shame), and the real values: accent `AccentColor` #E2672F / `AccentText` #B5481B, goal green `Goal` #2C9A76 / `GoalText` #1F7A5C (goal-reached only), iOS neutrals `Canvas` #F4F4F6, `Surface` #FFF, `SurfaceMuted` #EEEEF1, `SecondaryText` #6B6B72, `Bento.edge`; web warm neutrals from `web/style.css`; SF Pro + SF Pro Rounded for big figures; Hugeicons stroke-rounded 1.5 via `Icon.swift`; spacing scale with `Bento` margin 16 / gap 12 / padding 20; corners 14 / 24 / 26 continuous (web 14 / 20).
- Rules adapted: hover → press; "no orbs" carves out `OrbLoader`; "no glass" allows system Liquid Glass on floating controls only (as `Card.swift` already says); added 44pt targets, Dynamic Type, light-only-by-design + named colour assets, web dark mode, Devanagari in names/status, no red for failure, photo-only avatars, no SF Symbols.
- AGENTS.md and .gitignore blocks appended exactly as briefed; plugin record written.

## Files
- .araniko/plugins/anti-slop-ui/ui-rules.md — created
- .araniko/plugins/anti-slop-ui.md — created
- AGENTS.md — modified (append only)
- .gitignore — modified (append only)

## Checks run
Acceptance command: PASS. Nothing else (no build/tests needed). No scan run, no findings.json written.

## Libraries used
- Hugeicons — named in the rules as the one icon set (not touched)
- Thinking Orbs — named in the rules as the loading state via `OrbLoader` (not touched)

## Notes for Nayo
- Things the scan will likely flag against these rules (not fixed, out of scope): off-scale spacing (10, 14, 18, 6, 5, 2), `Bento.smallPadding` 18, many `.bold`/semibold headings, web `.code-label` uppercase tracked label, web `header.brand` 700 weight, `AccentText` iOS #B5481B vs web `--accent-text` #B4461A (near-identical, minor).
- Shared files: AGENTS.md, .gitignore (append only).
- Suggested commit: "Turn on the Anti Slop UI plugin: project UI rules, AGENTS.md note, gitignore, record"

## Second opinion
Skipped at merge: docs only: the two shared-file edits are the plugin's exact 3- and 4-line appended blocks, read in full by Nayo (2026-12-09 16:29)
