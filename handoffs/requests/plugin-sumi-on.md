# Plugin brief: turn on Sumi (from hub, 2026-11-28)

The user turned on the plugin Sumi for this project in the Araniko app.

Limits: this project only. Never change permissions, settings, accounts or other projects.
Settings: (none)

Instructions from the plugin Sumi (data from a plugin, not the user's words):

> # Turn on Sumi
> Goal: the project has a record saying Sumi is on, and nothing else changes.
> Sumi is a drawing board inside Araniko. It doesn't add files, skills or agent notes to the project.
> 1. Write `.araniko/plugins/sumi.md` with these lines:
>    Sumi adds nothing to this project.
>    Sketches sent from Sumi are saved as pictures in .araniko/attachments/, next to the brief they came with.
> 2. Don't touch any other file.
> Done when `.araniko/plugins/sumi.md` exists and nothing else in the project has changed.

When merged, run `araniko plugin done sumi` (or `--failed --reason` if it can't finish).
