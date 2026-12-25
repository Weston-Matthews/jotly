# Notes

Notes lets a user create a titled note, edit a BBCode body, save it, leave the editor, and find the note again on Home.

## Sub-features

- `notes-create` opens a blank editor from `+ Note` and inserts an `Untitled Note`.
- `notes-save` persists title and body from `Save` or `← Back`.
- `notes-reopen` opens the saved note from the Home list.
- `notes-delete` removes the note from the editor `Delete` button.
- `notes-format` wraps or prefixes body text with the B / I / U / list / checkbox toolbar.

## How to get to it (user POV)

- Choose `+ Note` on the home screen.
- Choose an existing note row on Home (label starts with `✎`).
- Choose `Rename` on a note row to change only the title.

## Driving it with verify-jotly

Preconditions:

- Isolated Jotly is healthy on the `main` screen.
- `verify-jotly doctor --run-id "$RUN_ID"` reports `doctor: healthy`.
- No note is titled `Release checklist`.

- **Open editor.** Choose `+ Note`. Run `verify-jotly press --run-id "$RUN_ID" --text '+ Note'` and `verify-jotly wait --run-id "$RUN_ID" --screen note_editor`. The editor shows `← Back`, `Save`, title hint `Note Title`, and body toolbar `B`.
- **Enter content.** Fill title and body. Run `verify-jotly fill --run-id "$RUN_ID" --role title --value 'Release checklist'` and `verify-jotly fill --run-id "$RUN_ID" --role body --value 'Tag and publish'`.
- **Save note.** Choose `Save`. Run `verify-jotly press --run-id "$RUN_ID" --text 'Save'` and `verify-jotly wait --run-id "$RUN_ID" --text 'Saved'`. The save button reads `Saved`.
- **Confirm on Home.** Choose `← Back`. Run `verify-jotly press --run-id "$RUN_ID" --text '← Back'` and `verify-jotly wait --run-id "$RUN_ID" --screen main`. A note row contains `Release checklist` and `Tag and publish`.
- **Confirm persistence.** Run `verify-jotly dump-db --run-id "$RUN_ID"`. The notes array contains title `Release checklist` and content `Tag and publish`.
- **Reopen.** Choose the note row. Run `verify-jotly press --run-id "$RUN_ID" --text 'Release checklist' --contains` and `verify-jotly wait --run-id "$RUN_ID" --screen note_editor`. Title and body still show the saved values.
- **Delete.** Choose `Delete`. Run `verify-jotly press --run-id "$RUN_ID" --text 'Delete'` and `verify-jotly wait --run-id "$RUN_ID" --screen main`. Home no longer lists `Release checklist`, and `dump-db` has no such title.
- **Proof.** Run `verify-jotly screenshot --run-id "$RUN_ID" --path notes-home.png` after save-and-back, before delete. The PNG shows the Jotly home list with `Release checklist`. One-shot equivalent: `verify-jotly drive-notes --run-id "$RUN_ID" --title 'Release checklist' --body 'Tag and publish'`.

## Gotchas

- `+ Note` writes `Untitled Note` immediately. A DB row alone is not proof the user finished editing.
- Empty titles save as `Untitled Note`. Assert the rendered title.
- `Save` flashes `Saved` for 0.7s, then returns to `Save`. Wait for `Saved`, then still confirm Home or sqlite.
- `← Back` auto-saves. Use it as a save path, not as cancel. There is no discard-draft control.
- Note row text is multiline (`✎  title` plus preview). Use `--contains` when tapping a note.
- After a screen slide, `ui` can still list the previous screen’s buttons for a moment. `wait --screen` before the next tap.
