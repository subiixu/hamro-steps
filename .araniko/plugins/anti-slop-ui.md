Anti Slop UI keeps the app's look to this project's own colours, font, icons and spacing, and scans for and fixes generic AI-looking UI.
Files touched when it was turned on (2026-12-09):
- `.araniko/plugins/anti-slop-ui/ui-rules.md` (new): this project's UI rules, with the real accent, neutrals, font, icons, spacing and corners.
- `AGENTS.md`: a block between `<!-- plugin:anti-slop-ui -->` markers asking workers to read and follow those rules before any UI change.
- `.gitignore`: a block between `# plugin:anti-slop-ui` markers ignoring `findings.json`.
- `.araniko/plugins/anti-slop-ui/findings.json`: not committed; written by the scan.
- `.araniko/project.yaml`: the plugin entry (written by Araniko).
