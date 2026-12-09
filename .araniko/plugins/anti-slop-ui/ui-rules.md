# UI rules

Read this before adding or changing anything the user sees. The test for every choice: **does it help the user find their way, show them a state, or save them effort?** If it's only there to look impressive, leave it out.

## This project

- **Product:** An iPhone app where a family of 3 to 8 people, often living in different cities and countries, walks toward one shared daily step goal counted from Apple Health, with two small web pages for invites and privacy.
- **Character:** Warm, familial, encouraging (it celebrates a good day and never shames a missed one).
- **World:** The everyday walk and the call home to family in Nepal: warm terracotta orange on plain light grey and white, like a lit window on an ordinary evening.
- **Moments:** The family's goal ring with today's total on Home, and members' real profile photos. Everything else stays plain.
- **Signature:** The one circular goal ring that the whole family fills together (the Shared Stride logo's ring of footprints), used only for the family's daily goal.

## What this project uses

- **Accent:** Terracotta `AccentColor` #E2672F (from the Shared Stride logo) for the main action, the selection and the goal ring's progress; `AccentText` #B5481B for accent text, links and small icons (passes AA). Goal reached uses `Goal` #2C9A76 for fills and large shapes and `GoalText` #1F7A5C for text, and only for that state. There is no red failure colour.
- **Neutrals:** iOS: canvas `Canvas` #F4F4F6, tiles `Surface` #FFFFFF, quiet fills `SurfaceMuted` #EEEEF1, tile edge `Bento.edge` (black at 5%), text `.primary`, `SecondaryText` #6B6B72 for secondary, `SecondaryText` at a lighter weight/size for muted. Web (`web/style.css`): `--bg` #FBF7F2, `--card` #FFFFFF, `--line` #EADFD4, `--text` #2B211B, `--muted` #6B5B50, `--soft` #FCE9DD, with dark values under `prefers-color-scheme: dark`. Views use the named colours in `Palette.swift`, never literals.
- **Font:** SF Pro (the system font, text styles only). SF Pro Rounded is the second, only for large step figures and the goal number. Monospace only for the invite code.
- **Icons:** Hugeicons free set, stroke-rounded, 1.5 stroke, through `Icon.swift` (template images, take the text colour); 24pt by default, 20pt inline beside small text. `Icon.logo` is the brand mark, not a UI glyph.
- **Spacing:** 4, 8, 12, 16, 20, 24, 32, 40. Screen edge to tile `Bento.margin` 16, gap between tiles `Bento.gap` 12, inside a tile `Bento.padding` 20. 2 only between a figure and its own caption.
- **Corners:** Controls and small fills 14, small tiles `Bento.smallRadius` 24, full tiles `Bento.radius` 26, all `.continuous`; sheets and system controls keep the system's corners. Web: buttons and notices 14, cards 20.

## Do

- Keep the frame quiet (navigation, buttons, borders, text) and let the content carry the colour: the ring, the figures, the photos.
- Use one accent, rarely. Green means only "goal reached". Everything else comes from the neutrals above.
- Use three text colours only: main, secondary, muted.
- Separate things with space, a thin line and type size before reaching for a box. Tiles are the flat bento surface (`bentoSurface`): solid fill, hairline edge, no shadow.
- Keep spacing on the scale. Equal things get equal size, and related things sit closer together than unrelated ones.
- Line icons, labels and numbers up in columns.
- Use icons from `Icon.swift` only, in the colour of the text beside them, only where they make something clearer. New icons are Hugeicons stroke-rounded SVGs added to `SharedAssets.xcassets/Icons` as template images.
- Write plain, literal copy: say what the thing does, with short labels ("Invite", not "Invite your loved ones...").
- Use sentence case. Make hierarchy with text style and colour; regular and medium weights, semibold for rare emphasis.
- Show numbers in one format (grouped thousands, `monospacedDigit()` where they change), and say what a change is compared with ("2,140 more than yesterday").
- Show status only when it's unusual or in progress. Plain text is enough for most status.
- Show a missed day or an error in neutral tones and kind words: celebrate, never shame.
- Make inner corners smaller than the corners around them.
- Keep motion short and useful: a quick change on press, a small fade or slide for a sheet. Use the system's default animation; a few durations.
- Use `OrbLoader` (Thinking Orbs) for every loading state, with the activity that matches, never `ProgressView` or a spinner.
- Show real people with their own photos; a member without a photo gets their initial on one neutral fill, the same for everyone (`Avatar`). Avatars are photos only: no colour picker, no generated colours.
- Make every tap target at least 44 by 44pt, even when the icon inside is smaller.
- Use text styles (`.body`, `.subheadline`, `.title3` and so on), never fixed point sizes for text, so Larger Text works. Check each screen at the largest accessibility size: text wraps, nothing clips, rows grow.
- Give icon-only buttons an accessibility label, and keep text readable against its background (about 4.5 to 1; `AccentText`, `GoalText` and `SecondaryText` exist for this). On the web keep focus rings visible.
- The app is light mode only on purpose (`UIUserInterfaceStyle Light`). Add any new colour as a named asset in `SharedAssets.xcassets/Colors` so dark variants can come later. The web pages follow the system's dark mode; give any new web colour a dark value too.
- Let names and status text be Nepali: Devanagari has taller marks above and below the line, so don't fix row or label heights, and count text length by characters, not bytes. The app's own copy is English in v1.

## Don't

- No purple, indigo or violet, no gradient from one colour to another, no gradient text.
- No glow, coloured shadows, blurred colour blobs or neon borders. No custom glass panels: the system's Liquid Glass stays on floating and tappable controls only, never on tiles.
- No orbs except `OrbLoader` while something is loading.
- No emoji in the app's own UI: not in headings, buttons, labels, lists, empty states or the logo. The five feed reactions (PRD F14) and emoji a person types into their own name or status are content, not decoration: they stay.
- No tiny uppercase or monospace labels above headings. Monospace is for the invite code only.
- No copy about how the app is built: its stack, its backend, its build, or words lifted from a prompt.
- No pulsing dots, "Live" or "Online" badges or made-up numbers on things that never change. The "walking now" state shows only while a walk is really running.
- No "New", "Pro" or "Beta" badges.
- No tiles inside tiles, no tabs stuck on a tile's edge, no grid of identical tiles for everything. Bento tiles are for the main screens' summaries, not every list.
- No hype words (supercharge, seamless, unlock, magic, revolutionary, effortless, game-changing), no guilt words ("you failed", "streak lost") and no blanket "AI-powered".
- No exclamation marks except the one goal-reached celebration, no greeting headlines ("Welcome back!"), no full stop at the end of a heading, label or button.
- No hint that repeats its button, and no label that reads like an instruction to the designer.
- No claims or numbers nobody can back up ("Loved by 10,000+ families"), and no placeholder data ("123,456", "Lorem ipsum", "[X]"). Step counts come from Apple Health or nowhere.
- No decorative icons, no icon with its own colour, no SF Symbols or other icon sets mixed with Hugeicons, no hand-drawn SVG icons.
- No heavy headings (bold or heavier) except the system large title and the big rounded step figures, no italic for emphasis, no tight letter spacing on small text.
- No one-off spacing values, no capsule shape on everything (capsules are for small chips and pills only).
- No red for a missed goal, a low day or an error.
- No motion that loops without a reason: pulse, shimmer, floating, breathing glow, parallax. No bouncy springs, no tiles that grow when pressed.
- No stat tile with a decorative sparkline or icon, no rainbow bars, no second chart the same size as the first.
- Don't swap one fashion for another: taking out the purple and adding cream paper, a serif headline, grain or noise is the same mistake.
- Don't rename the product, remove a feature, reorder sections or invent content while tidying the look.

## Exceptions

Things the user chose to keep. Don't raise or change these.

<!-- one line each: what, where, and the user's reason if they gave one -->

---

Written by Anti Slop UI. Rules adapted from "The Motivated Move" by birep and unslop by Damir Sokolovsky (@heydamir), CC BY 4.0.
