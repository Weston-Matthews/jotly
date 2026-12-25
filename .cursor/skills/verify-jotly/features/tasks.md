# Tasks

Tasks lets a user add a titled task for the current folder, edit it, mark it done, star it, set a due date, and review completed tasks on the Tasks screen.

## Sub-features

- `tasks-create` opens the task editor from Home `+ Task` or Tasks `+ New Task`.
- `tasks-save` persists a non-empty title; an empty new task is discarded.
- `tasks-complete` toggles done from the Tasks list checkbox or the editor `Done` box.
- `tasks-star` marks priority from `☆ Priority` / `★ Priority`.
- `tasks-due` sets a date from the `Due date` calendar popup.
- `tasks-list` opens the Tasks screen, which shows completed tasks that Home hides.

## How to get to it (user POV)

- Choose `+ Task` on Home.
- Choose an open task row on Home (label starts with `☐`).
- Choose `Tasks` on the bottom bar, then `+ New Task` or a task title.
- On the Tasks screen, use the checkbox, star, `Due`, drag handle `≡`, or `X` delete.

## Driving it with verify-jotly

Preconditions:

- Isolated Jotly is healthy on `main`.
- `verify-jotly doctor --run-id "$RUN_ID"` reports `doctor: healthy`.
- No task is titled `Pay rent`.

- **Open editor.** Choose `+ Task`. Run `verify-jotly press --run-id "$RUN_ID" --text '+ Task'` and `verify-jotly wait --run-id "$RUN_ID" --screen task_editor`. The title hint is `What needs doing?`.
- **Save task.** Fill the title and save. Run `verify-jotly fill --run-id "$RUN_ID" --role task_title --value 'Pay rent'` and `verify-jotly press --run-id "$RUN_ID" --text 'Save'`. Wait for `main`. Home lists a row containing `Pay rent`.
- **Open Tasks screen.** Choose `Tasks`. Run `verify-jotly press --run-id "$RUN_ID" --text 'Tasks'` and `verify-jotly wait --run-id "$RUN_ID" --screen task_list`. The heading reads `Tasks · Home` and the row `Pay rent` is listed.
- **Complete.** The list checkbox is the complete control. After toggling, `dump-db` shows `completed: 1`. Home no longer lists the completed task; the Tasks screen still does, with strikethrough markup.
- **Star.** On the task editor or list, choose priority. `dump-db` shows `starred: 1`, and starred tasks sort above others.
- **Due date.** Choose `Due date` / `Due`, pick Today or a day, save. `dump-db` shows `due_date` as `YYYY-MM-DD`.
- **Proof.** Run `verify-jotly screenshot --run-id "$RUN_ID" --path tasks-home.png` after returning to Home, and `verify-jotly dump-db --run-id "$RUN_ID"`. The PNG shows `☐  Pay rent`. SQLite contains that title.

## Gotchas

- Saving a new task with an empty title does not create a row. The hint becomes `Give the task a title`.
- `← Back` on a new empty task discards it. `← Back` with a title keeps the edits.
- Home hides completed tasks. Prove completion on the Tasks screen or in sqlite, not by expecting the Home row to remain.
- Task editor `Save` / `← Back` / `Delete` use release handlers. The helper tap still works; do not call `save_and_close` directly.
- Due-date proof needs the calendar popup (`Clear` / `Today` / day cells). If the popup never opens, report that path blocked rather than writing `due_date` through sqlite.
