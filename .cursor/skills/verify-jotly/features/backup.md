# Backup

Backup lets a user export a zip of folders, notes, tasks, tags, and attachments, import that zip later, and keep data in the local sqlite file across relaunch.

## Sub-features

- `backup-persist` keeps notes after the isolated app is stopped and launched again on the same data dir.
- `backup-export` writes a zip (`jotly.json` plus attachment files) from the `Export` popup.
- `backup-import` restores archive contents from the `Import` file chooser.
- `backup-clip` creates a note from `Clip` (plain text, or a URL tagged `#clip`).
- `backup-attach` files a document into a new inbox note tagged `#inbox`.

## How to get to it (user POV)

- Choose `Export` on Home, confirm or edit the filename, Save. The hint line reports `Exported to …`.
- Choose `Import` on Home, pick a `.zip` from app storage, choose `Import`.
- Choose `Clip` and paste text or a URL.
- Choose `Attach` on Home to create an inbox note from a file.
- Relaunch Jotly; previously saved notes are still on Home.

## Driving it with verify-jotly

Preconditions:

- Isolated Jotly is healthy on `main`.
- `verify-jotly doctor --run-id "$RUN_ID"` reports `doctor: healthy`.
- At least one note exists, for example `Release checklist` from the notes recipe.

- **Export.** Choose `Export`. Run `verify-jotly press --run-id "$RUN_ID" --text 'Export'` and `verify-jotly wait --run-id "$RUN_ID" --popup 'Export archive'`. The filename field defaults to `jotly-backup.zip`. Choose popup `Save`. The drag hint contains `Exported to` and `/tmp/jotly-verify/$RUN_ID/data/jotly-backup.zip` exists.
- **Confirm zip.** Copy the zip into the evidence dir. It must be a zip containing `jotly.json` with the exported note title.
- **Import.** Choose `Import`, select `jotly-backup.zip`, choose `Import`. The hint reports imported note/task counts, and Home refreshes. Import adds rows; it does not wipe the current database first.
- **Clip text.** Choose `Clip`, fill `Paste a link or a thought` with `Buy oat milk`, Save. The editor opens on a note titled `Buy oat milk`.
- **Clip URL.** Clip `https://example.com/weeknight-pasta`. The note body is the URL and the note is tagged `#clip`.
- **Relaunch persistence.** `dump-db`, `cleanup` is the wrong tool here because cleanup deletes the data dir. Stop by cleanup only after copying evidence. To prove relaunch, launch a second run only after copying `jotly.db` — or, within one run, `dump-db` after save is the persistence check the helper supports without destroying isolation. For a true relaunch, start a new isolated run only with a copied data dir; do not reuse `~/.config/jotly`.
- **Proof.** Keep `backup-export.png`, the zip, `jotly.json` excerpt, and `dump-db` JSON under `/tmp/jotly-verify-evidence/$RUN_ID/`.

## Gotchas

- Export writes under the isolated data dir, not the repo root. Look for `/tmp/jotly-verify/$RUN_ID/data/jotly-backup.zip`.
- Import merges into the current database. Counts can be higher than the archive if the inbox was not empty.
- The Import chooser starts in the app data dir and filters `*.zip`. If export never ran, there is no archive to pick; report `backup-import` blocked.
- Attach and Import use Kivy `FileChooserListView`. If the helper cannot select a file by tap, report that entry point blocked; do not call `BackupManager.import_archive` and mark the UI path verified.
- `cleanup` deletes the isolated data dir. Copy zips and `dump-db` output into the evidence dir before cleanup.
- Default `python main.py` persistence uses `~/.config/jotly`. A relaunch proof against that path is invalid for this skill.
