---
name: verify-jotly
description: Drive and prove Jotly, a Kivy desktop notes-and-tasks GUI (Android APK is a secondary surface). Use when verifying notes, folders, tasks, search, capture, or backup without touching the real ~/.config/jotly data directory.
---

# Verify Jotly

Jotly is a local-first Kivy 2.3.0 desktop app (`python main.py`) that also packages to Android with Buildozer. There is no web UI, HTTP API, or Playwright suite. Drive the live Kivy widget tree through the helper in this skill. Existing pytest files (`tests/`, 9 test modules) are supporting checks, not a substitute for a GUI proof.

Never launch `python main.py` for verification. That process writes `jotly.db` under Kivy’s default user data dir (`~/.config/jotly` on Linux). Always use the isolated helper.

Read [features/README.md](features/README.md) before driving, then open the matching feature file.

## Launch

From the repo root, install once if needed:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt pytest
```

Python must be 3.12.x. Kivy 2.3.0 has no 3.13 wheels.

Pick a unique run id and start an isolated instance:

```bash
export RUN_ID="notes-$(date +%s)"
.cursor/skills/verify-jotly/scripts/verify-jotly launch --run-id "$RUN_ID"
```

What launch does:

- Creates scratch state at `/tmp/jotly-verify/$RUN_ID/` with data dir `/tmp/jotly-verify/$RUN_ID/data`.
- Overrides `JotlyApp.user_data_dir` so SQLite lands at `/tmp/jotly-verify/$RUN_ID/data/jotly.db` and attachments under `.../data/attachments/`.
- Creates the evidence dir `/tmp/jotly-verify-evidence/$RUN_ID/` (this survives cleanup).
- Starts the helper `serve` process and waits until `ready.json` exists.

Ready means the home screen is usable, not merely that a process started:

- `ready.json` reports `"screen": "main"`
- labels include `Jotly`
- buttons include `+ Note`, `+ Task`, and `+ Folder`
- `/tmp/jotly-verify/$RUN_ID/data/jotly.db` exists (schema is created on first launch; there is no seed data)

If `DISPLAY` is unset, launch starts `Xvfb :99` as a stand-in and records `"stand_in_xvfb": true` in `state.json`. Do not set `SDL_VIDEODRIVER=offscreen` for screenshot proofs: on this Kivy/X11 stack that falls back to `WindowX11`, and `Window.screenshot` writes no pixels. The helper captures PNGs with `Widget.export_to_png`.

Two instances can run side by side when each has its own `RUN_ID` and data dir. They do not bind a TCP port. Two processes sharing one data dir will contend on SQLite. Never drive an instance you did not launch, and never point a run at `~/.config/jotly`.

Teardown is `cleanup` (see below). Launch log: `/tmp/jotly-verify/$RUN_ID/logs/app.log`.

## Doctor

One read-only check. Run it before driving, and again whenever the window, data dir, or process looks wrong:

```bash
.cursor/skills/verify-jotly/scripts/verify-jotly doctor
.cursor/skills/verify-jotly/scripts/verify-jotly doctor --run-id "$RUN_ID"
```

Without `--run-id`, doctor confirms Python ≥ 3.12, Kivy 2.3.0, SQLite FTS5, a display or Xvfb, and that `main.py` is present. With `--run-id`, it also confirms the helper pid is alive, `ready.json` exists, the data dir is the isolated `/tmp/jotly-verify/$RUN_ID/data` path, `jotly.db` is there, and the home screen still shows `Jotly` and `+ Note`. Exit code 0 and a final `doctor: healthy` line mean the instance is worth driving.

## Drive

Harness name: `verify-jotly`. All commands talk to the isolated process over `/tmp/jotly-verify/$RUN_ID/control.sock`. Prefer visible button text and field roles over coordinates.

```bash
H=.cursor/skills/verify-jotly/scripts/verify-jotly

$H ui --run-id "$RUN_ID"
$H press --run-id "$RUN_ID" --text '+ Note'
$H wait --run-id "$RUN_ID" --screen note_editor
$H fill --run-id "$RUN_ID" --role title --value 'Release checklist'
$H fill --run-id "$RUN_ID" --role body --value 'Tag and publish'
$H press --run-id "$RUN_ID" --text 'Save'
$H wait --run-id "$RUN_ID" --text 'Saved'
$H screenshot --run-id "$RUN_ID" --path notes-editor.png
$H press --run-id "$RUN_ID" --text '← Back'
$H wait --run-id "$RUN_ID" --screen main
$H dump-db --run-id "$RUN_ID"
```

Roles for `fill`: `title`, `body`, `search`, `task_title`, `task_body`, `popup`. Popup fields can also be selected with `--hint 'Folder name'`.

`press` taps with Kivy `UnitTestTouch` at the widget center, matching `tests/test_touch_targets.py`. Note rows use multiline labels such as `✎  Release checklist`; pass `--contains` or rely on substring fallback.

Screen names: `main`, `note_editor`, `task_list`, `task_editor`. Home controls: `Search notes…`, `+ Note`, `+ Task`, `Clip`, `Attach`, `Export`, `Import`, `← Up / Home`, `Tasks`, `+ Folder`.

One-shot notes proof (same user path as the notes feature file):

```bash
$H drive-notes --run-id "$RUN_ID" --title 'Release checklist' --body 'Tag and publish'
```

Feature recipes live in `features/`. Drive the mapped entry points; do not call managers or write SQLite by hand to fake a user journey.

Pytest remains useful after a GUI proof:

```bash
SDL_VIDEODRIVER=offscreen LIBGL_ALWAYS_SOFTWARE=1 .venv/bin/python -m pytest tests/ -v
```

Smoke and touch tests already isolate data with a temp `user_data_dir`. Manager tests use in-memory SQLite.

## Evidence

Put proof under `/tmp/jotly-verify-evidence/$RUN_ID/`. The helper writes there when `--path` is relative.

Capture:

- PNG of the action and of the resulting state (`screenshot`)
- `ui` JSON (screen name, button texts, labels, popups)
- `dump-db` JSON (notes, tasks, folders, tags from the isolated sqlite file)
- helper stdout and exit code
- launch `ready.json` / `state.json` copied into the evidence dir if the run is disputed

Proof standards:

- Exercise the real user path: tap `+ Note`, fill the editor, tap `Save` / `← Back`. Do not insert rows through `NoteManager` and call that a UI proof.
- Capture the action and the resulting state, not only the last screen.
- Confirm side effects in sqlite (`dump-db`) as well as on-screen labels.
- A `Saved` flash lasts 0.7s. Wait for it, then still reopen or re-list the note.
- `+ Note` inserts an `Untitled Note` row immediately. Persistence proof is the edited title and body after save.
- Search is live with a 120ms debounce. Wait for the result row or `No results found`.
- Do not treat pytest success as GUI proof.

## Cleanup

Stop only the process this run started. Do not `killall python` or kill by process name.

```bash
.cursor/skills/verify-jotly/scripts/verify-jotly cleanup --run-id "$RUN_ID"
ls -la /tmp/jotly-verify-evidence/"$RUN_ID"
```

Cleanup asks the helper to stop, then SIGTERM/SIGKILL that pid if needed, stops an Xvfb stand-in this run started, and deletes `/tmp/jotly-verify/$RUN_ID/`. It does not delete `/tmp/jotly-verify-evidence/$RUN_ID/`. After cleanup, confirm the evidence files are still present. Leave `~/.config/jotly` untouched.

## Helpers

Executable: `.cursor/skills/verify-jotly/scripts/verify-jotly`

The script re-execs into `.venv/bin/python` when that interpreter exists.

| Command | Purpose |
| --- | --- |
| `verify-jotly doctor [--run-id ID]` | Read-only environment / instance check |
| `verify-jotly launch --run-id ID` | Start isolated Jotly and wait until home is usable |
| `verify-jotly ui --run-id ID` | Dump screen, buttons, labels, popups |
| `verify-jotly press --run-id ID --text TEXT [--contains]` | Tap a button |
| `verify-jotly fill --run-id ID --value TEXT [--role ROLE] [--hint HINT]` | Fill a field |
| `verify-jotly wait --run-id ID [--screen NAME] [--text TEXT] [--popup TITLE]` | Wait for UI state |
| `verify-jotly screenshot --run-id ID --path PATH` | Write a PNG |
| `verify-jotly dump-db --run-id ID [--path PATH]` | Write isolated sqlite rows as JSON |
| `verify-jotly drive-notes --run-id ID [--title T] [--body B]` | Notes feature proof recipe |
| `verify-jotly cleanup --run-id ID` | Stop the run; keep evidence |

`verify-jotly serve --run-id ID` is internal; `launch` starts it.
