# Search

Search lets a user type in the Home search box and see matching notes by title, body, or `#tag`, including a clear empty state when nothing matches.

## Sub-features

- `search-live` filters as the user types, after a 120ms debounce.
- `search-title` matches note titles.
- `search-body` matches note bodies.
- `search-tag` treats a `#name` token as a tag filter (`#work packing`).
- `search-empty` shows `No results found` when nothing matches.
- `search-clear` restores folders, notes, and open tasks when the box is emptied.

## How to get to it (user POV)

- Click the `Search notes…` field on Home and type.
- Prefix a token with `#` to filter by tag.
- Clear the field to return to the folder/note/task list.

## Driving it with verify-jotly

Preconditions:

- Isolated Jotly is healthy on `main`.
- `verify-jotly doctor --run-id "$RUN_ID"` reports `doctor: healthy`.
- Home contains a note titled `Grocery list` with body `milk and eggs`. Create it through the notes recipe if the inbox is empty.
- Optional: that note is tagged `recipes` if proving `#recipes`.

- **Title match.** Type `Grocery`. Run `verify-jotly fill --run-id "$RUN_ID" --role search --value 'Grocery'` and `verify-jotly wait --run-id "$RUN_ID" --text 'Grocery list'`. The result row contains `Grocery list`. Folder rows are hidden while a query is active.
- **Body match.** Replace the query with `eggs`. Run `verify-jotly fill --run-id "$RUN_ID" --role search --value 'eggs'` and wait for `Grocery list`.
- **Empty state.** Search for a miss. Run `verify-jotly fill --run-id "$RUN_ID" --role search --value 'zzzz-no-match'` and `verify-jotly wait --run-id "$RUN_ID" --text 'No results found'`.
- **Clear.** Empty the box. Run `verify-jotly fill --run-id "$RUN_ID" --role search --value ''` and `verify-jotly wait --run-id "$RUN_ID" --screen main`. Folders and notes from the unfiltered Home list return.
- **Tag filter.** With a tagged note present, search `#recipes`. Only notes with that tag remain.
- **Proof.** Screenshot the match and the empty state (`search-hit.png`, `search-empty.png`). `dump-db` must still contain `Grocery list`; search does not delete notes.

## Gotchas

- Search is live. Do not look for a Search button; there isn’t one.
- Wait for the result or `No results found`. A 120ms debounce means an immediate `ui` dump can still show the previous list.
- An active query lists notes only. Missing folder rows during search is expected.
- `#tag` search needs the tag on the note (`+ Tag` in the editor). If the seed note has no tags, report `search-tag` blocked rather than skipping it as passed.
- Hyphenated queries are treated as phrases. `zzzz-no-match` is a safe miss string.
- Clearing search uses an empty fill, which immediately refreshes Home (`delay = 0` when the query is blank).
