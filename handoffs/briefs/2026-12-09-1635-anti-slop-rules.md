# Anti Slop UI: write this project's UI rules and wire them in
worker: claude
started: 2026-12-09 16:27 · terminal: s_b2df7dd5
Tasks: T-45

## Goal
`.araniko/plugins/anti-slop-ui/ui-rules.md` exists and names Hamro Steps' real colours, font, icons, spacing and corners, the agent note and gitignore blocks are in place, and the plugin record is written. No UI file changes.

## Done so far
nothing yet

## Remaining
The user turned on the Anti Slop UI plugin. This phase is its setup steps 1, 2, 3, 5 and 6 (the scan, step 4, is a later worker: do not scan and do not write `findings.json`).

1. Look at the UI and note what is already chosen on purpose. It lives in:
   - iOS app (SwiftUI): `ios/Shared/UI/Palette.swift` (colours), `ios/Shared/UI/Icon.swift` (icons), `ios/HamroSteps/Components/Card.swift` and `OrbLoader.swift` (shared components), screens under `ios/HamroSteps/Features/{Activity,History,Home,Me,Onboarding,Profile,Settings,Setup}/`.
   - Web (two static pages): `web/style.css`, `web/invite/index.html`, `web/privacy/index.html`.
   - Brand: `design/logo/`, `design/app-icon/`. Product: `docs/PRD.md`.
   Grep for the values (`grep -rn "\.font(\|cornerRadius\|RoundedRectangle\|padding(\|spacing:" ios --include=*.swift | head -80` and the like) instead of reading every screen.
2. Write `.araniko/plugins/anti-slop-ui/ui-rules.md` from the template at `~/.araniko/plugins/anti-slop-ui/0.1.0/templates/ui-rules.md` (70 lines; read it whole, it is the one file to copy). Keep its headings, its "Do" and "Don't" lists and its last attribution line, and fit them to this project:
   - Fill in "This project": the five direction lines (product, character, world, moments, signature), worked out from what the product does (a family step-sharing app, see the PRD), not from trends. No generic words such as clean, modern, sleek, minimal or premium.
   - Fill in "What this project uses": the real accent colour, neutral colours, font, icon set, spacing scale and corner sizes found in step 1, with their actual values (hex or asset/token names). Where the project hasn't chosen one, pick one that fits the direction and say "chosen by Anti Slop UI".
   - A real brand colour, logo or font stays. Purple-to-blue gradients, sparkles and glow don't count as a brand.
   - Drop a rule only when it can't apply here (hover rules on a phone, say). Add rules this kind of project needs: an iOS app's touch target sizes (44pt), Dynamic Type / Larger Text, dark mode, and Nepali (Devanagari) text if the app shows any.
   - Leave "Exceptions" empty (keep the heading, its line and the comment).
3. In `AGENTS.md`, append after the `<!-- /plugin:idea-build -->` line (end of file), exactly:

   ```
   <!-- plugin:anti-slop-ui -->
   Before adding or changing anything the user sees (screens, components, styles, copy), read `.araniko/plugins/anti-slop-ui/ui-rules.md` and follow it. Check your change against its "Don't" list before you finish. When a brief from Anti Slop UI asks for a scan, use the `find-slop` skill; when it asks for fixes, use the `fix-slop` skill.
   <!-- /plugin:anti-slop-ui -->
   ```
4. Append to `.gitignore`, exactly:

   ```
   # plugin:anti-slop-ui
   .araniko/plugins/anti-slop-ui/findings.json
   # /plugin:anti-slop-ui
   ```
5. Write the record `.araniko/plugins/anti-slop-ui.md` in the style of `.araniko/plugins/idea-build.md` (5 lines: one sentence on what the plugin does, then "Files touched when it was turned on (2026-12-09):" and one bullet per file). List: `ui-rules.md` (new), the `AGENTS.md` block, the `.gitignore` block, `.araniko/plugins/anti-slop-ui/findings.json` (not committed; written by the scan), and `.araniko/project.yaml` (the plugin entry, written by Araniko).

## Dead ends
none known

## Acceptance
`f=.araniko/plugins/anti-slop-ui/ui-rules.md; test -f "$f" && ! grep -qE '^- \*\*[A-Za-z]+:\*\* <' "$f" && grep -q '^## Exceptions' "$f" && grep -q '<!-- plugin:anti-slop-ui -->' AGENTS.md && grep -q '^# plugin:anti-slop-ui' .gitignore && test -f .araniko/plugins/anti-slop-ui.md && git diff --quiet -- ios web design`

## File scope
- .araniko/plugins/anti-slop-ui/ui-rules.md
- .araniko/plugins/anti-slop-ui.md
- AGENTS.md
- .gitignore

## Context
- Project library rules (they are choices already made; the rules file must agree with them): Hugeicons is the one icon set (check how `Icon.swift` wraps it and say what is really used); Thinking Orbs for loading states (`OrbLoader.swift`); no emoji and no hand-drawn SVG icons.
- User notes that matter: profile avatars are photos only (no colour picker).
- Read narrowly: `grep -n` then line ranges (`sed -n`, Read with offset/limit); never cat a whole source file, the PRD or a handoff. The template is the only file to read whole.
- Never wait on a long background job; nothing here needs a build or a test run.

## Libraries and design rules
<!-- written by nayo spawn from `araniko knowledge show`; replaced on every spawn -->
### Libraries

- **Transitions.dev** (motion): Use Transitions.dev for UI transitions such as modals, toasts, tooltips, accordions, toggles and card resizes, instead of hand-rolling animations. Pick the matching effect from its library (CSS or React) and keep it consistent across the project. iOS: Not supported; the page mentions only CSS and React. Mac: Not supported; the page mentions only CSS and React. Web: Some effects are Pro only and need a subscription. Web, Mac and iOS projects only.
- **Hugeicons** (icons): Use Hugeicons for every icon in the UI, keeping one style and stroke weight throughout and colouring with currentColor. No emoji and no hand-drawn SVG icons. iOS: The page lists no native iOS package (no Swift Package Manager or CocoaPods). Mac: The page lists no native macOS package (no Swift Package Manager or CocoaPods). Web: Pro icons need a paid licence; only part of the set is free.
- **Thinking Orbs** (loading): Use Thinking Orbs for every AI "thinking" or loading state instead of a spinner. On web render <ThinkingOrb state="..." size={64|20} /> and pick the state that matches the activity (e.g. searching, composing). Set up: Web: `npm install thinking-orbs`; Mac: `Swift Package Manager: add https://github.com/Jakubantalik/Libraries.dev (branch main), product ThinkingOrbsKit`; iOS: `Swift Package Manager: add https://github.com/Jakubantalik/Libraries.dev (branch main), product ThinkingOrbsKit`. iOS: The page doesn't explicitly say the Swift package supports iOS or macOS, and it gives no CocoaPods option. Mac: The page doesn't explicitly say the Swift package supports macOS; SwiftUI support is implied only. Web: Requires React 18 or newer; the page lists only an npm install line.

### Security basics

- No secrets in code, logs or commit history. Use the environment or a keychain.
- Check every input that crosses a boundary: forms, files, network, other processes.
- Give each part only the access it needs.
- Never turn off a security check to make something work.

## Scope
- Must not touch: `ios/**`, `web/**`, `design/**`, `backend/**`, `.araniko/project.yaml`, permissions, settings, accounts, anything outside this repo.
- Shared files (edit minimally, name in handoff): `AGENTS.md`, `.gitignore` (append only).

## Phase
One phase: rules and wiring. The scan is the next brief.

## Checks
none
**Scoped checks only.** Run the Acceptance command and nothing wider: no test suite, no `araniko check`.
