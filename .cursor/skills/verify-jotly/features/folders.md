# Folders

Folders lets a user create nested notebooks, open one from Home, see a breadcrumb path, rename a folder, and keep filed notes off the Home list.

## Sub-features

- `folders-create` adds a folder from `+ Folder` and the `New folder` popup.
- `folders-open` enters a folder and updates the breadcrumb from `Home`.
- `folders-nest` creates a child folder inside the current folder.
- `folders-rename` changes a folder name from the row `Rename` button.
- `folders-file-note` creates a note while inside a folder so it does not appear on Home.
- `folders-up` returns to the parent with `← Up / Home`.

## How to get to it (user POV)

- Choose `+ Folder` on the bottom bar.
- Choose a folder row (label starts with `▸`).
- Choose `Rename` on a folder row.
- Choose `← Up / Home` to leave a folder.
- Choose `Move…` in the note editor to file a note (folder picker popup).

## Driving it with verify-jotly

Preconditions:

- Isolated Jotly is healthy on `main` at Home.
- `verify-jotly doctor --run-id "$RUN_ID"` reports `doctor: healthy`.
- No folder is named `Work`.

- **Open create popup.** Choose `+ Folder`. Run `verify-jotly press --run-id "$RUN_ID" --text '+ Folder'` and `verify-jotly wait --run-id "$RUN_ID" --popup 'New folder'`. Popup buttons `Cancel` and `Save` appear. The name field starts as `New Folder`.
- **Name and save.** Replace the name. Run `verify-jotly fill --run-id "$RUN_ID" --role popup --hint 'Folder name' --value 'Work'` and `verify-jotly press --run-id "$RUN_ID" --text 'Save'`. Home lists a folder row containing `Work`.
- **Enter folder.** Choose the `Work` row. Run `verify-jotly press --run-id "$RUN_ID" --text 'Work' --contains`. Breadcrumb text contains `Work` and is no longer the Home hint.
- **File a note.** Inside `Work`, create `Filed Note` with `+ Note`, fill title/body, `Save`, `← Back`. The folder list shows `Filed Note`.
- **Leave folder.** Choose `← Up / Home`. Run `verify-jotly press --run-id "$RUN_ID" --text '← Up / Home'`. Home lists `Work` and does not list `Filed Note`.
- **Rename.** Choose `Rename` on the `Work` row. Run `verify-jotly press --run-id "$RUN_ID" --text 'Rename'`, wait for popup `Rename folder`, fill the popup, save. The row shows the new name.
- **Proof.** Run `verify-jotly screenshot --run-id "$RUN_ID" --path folders-home.png` and `verify-jotly dump-db --run-id "$RUN_ID"`. The PNG shows `▸  Work`. SQLite has folder `Work` and note `Filed Note` with that folder’s id.

## Gotchas

- `+ Folder` does not create a row until the popup `Save` is tapped. Default name is `New Folder`.
- Popup `Save` is a different button from the note editor `Save`. Dismiss or finish the popup before driving Home.
- Home only lists notes whose `folder_id` is empty. A filed note missing from Home is expected; open the folder to see it.
- `← Up / Home` on Home does nothing. Enter a folder first.
- Search hides folder rows. Clear the search box before asserting folders.
- Drag-to-file and the hold-to-browse tray are real user paths, but the helper’s `press` is a tap. Use `Move…` in the note editor when proving filing without a drag gesture.
