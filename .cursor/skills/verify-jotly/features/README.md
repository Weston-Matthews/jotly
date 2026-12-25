# Jotly verification map

This directory is the maintained source for verifying the user-facing behavior of Jotly. Read the index before driving the app, then use the matching feature file as the recipe.

Jotly’s primary surface is the Kivy desktop window started by the isolated helper. Android (`buildozer android debug`, package `org.jotly.jotly`) is a secondary surface and is out of scope for this map unless a run is explicitly on a device.

## Baseline preconditions

- Launch with `.cursor/skills/verify-jotly/scripts/verify-jotly launch --run-id "$RUN_ID"`.
- Data dir is `/tmp/jotly-verify/$RUN_ID/data`. Evidence dir is `/tmp/jotly-verify-evidence/$RUN_ID`.
- A fresh launch has an empty inbox: no folders, notes, or tasks. Create whatever the journey needs through the UI.
- Run `verify-jotly doctor --run-id "$RUN_ID"` and require `doctor: healthy`.
- Never drive `python main.py` or `~/.config/jotly`.
- Never drive an instance that was not started by this verification run.

## Driving conventions

- Start every recipe from a healthy isolated home screen unless its preconditions say otherwise.
- Prefer visible button text (`+ Note`, `Save`, `← Back`) and `fill --role` over coordinates.
- Treat every command as literal. Keep quoted names, arrows (`← Back`, `← Up / Home`), and flags unchanged.
- Wait for screen names (`main`, `note_editor`, `task_list`, `task_editor`) or visible text after navigation. Screen slides take 120ms.
- Restore nothing into the real user data dir. Do not remove proof artifacts during cleanup.

## Proof and skip reporting

- Capture the user action and the resulting state, not only the final screen.
- GUI proof includes a PNG with `Jotly` or the editor chrome visible, plus `ui` output.
- Mutation proof includes `dump-db` of the isolated sqlite file.
- Record the feature ID and entry point used with every artifact.
- Report an unreachable path with the attempted command and the unmet precondition.
- Do not report a skipped entry point as verified through a different path.

## Feature entry contract

Each feature file starts with an H1 title and one paragraph describing the user-visible behavior. It then uses exactly four H2 sections in this order.

1. `Sub-features` lists short IDs with one line for each behavior.
2. `How to get to it (user POV)` lists every user entry point.
3. `Driving it with verify-jotly` starts with `Preconditions:` and uses labeled bullets that pair each user action with an exact command and observable result.
4. `Gotchas` lists traps that can waste or invalidate a verification run.

Keep implementation details out of the map. Name only user paths, stable handles, required state, commands, and observable proof.

## Features

- [Notes](./notes.md) covers create, edit, save, back, reopen, and delete.
- [Folders](./folders.md) covers nested notebooks, breadcrumbs, rename, and filing a note.
- [Tasks](./tasks.md) covers create, complete, star, due date, and the Tasks screen.
- [Search](./search.md) covers live title/body search, `#tag` filter, empty results, and clear.
- [Backup](./backup.md) covers export zip, import restore, and sqlite persistence across relaunch.
