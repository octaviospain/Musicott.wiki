# Import

Musicott can import audio files individually, by folder, or in bulk from an existing iTunes library XML.

## Import from iTunes

If you have an `iTunes Library.xml` (or `Music Library.xml`) file from a Mac, Musicott imports it through a four-step wizard. Open it with **File → Import from iTunes**.

Import progress is reported in the status bar at the bottom of the main window, and a summary dialog appears when the import finishes.

![iTunes import wizard flow](images/itunes-import-wizard.svg)

### Step 1 — Choose iTunes library

Pick the `iTunes Library.xml` (or `Music Library.xml`) file via the file chooser. Musicott parses the XML in place; if the file is malformed or unreadable, an error dialog explains the problem and the **Next** button stays disabled until a valid file is picked.

### Step 2 — Choose playlists to import

Once the library is parsed, the wizard shows two lists side by side: **iTunes playlists** on the left (everything Musicott found in the XML) and **Playlists to import** on the right (initially empty). Move playlists between the lists with the `>` / `>>` / `<` / `<<` buttons, or by double-clicking a playlist. **Next** stays disabled until at least one playlist is in the right-hand list.

### Step 3 — Choose how metadata is imported

This step controls how the imported tracks are populated:

- **Metadata source** (radio): choose between **Use file metadata** (read tags directly from the audio files — slower, but reflects the most recent tagging) and **Use iTunes database metadata** (read from the iTunes XML — faster, matches what iTunes shows).
- **Preserve existing play counts** (toggle): when on, iTunes play counts and ratings are kept; when off, imported tracks start with zero counts.
- **Write metadata back to audio files** (toggle): when on, Musicott writes the resolved metadata back into the audio file tags (so other apps see the same values); when off, changes stay inside Musicott's library only.

All three controls are pre-filled with sensible defaults — the same behaviour Musicott uses out of the box.

### Step 4 — Review and import

A read-only recap of every choice — library file path, the playlists to import (with track counts), the three policy choices in plain language, and a total ("Importing 247 tracks across 3 playlists"). Click **Back** to revisit a step, **Cancel** to abort, or **Import** to dispatch the import.

![iTunes import dialog](screenshots/import-itunes-dialog.png)

## Import individual files

For ad-hoc additions:

- **File → Open** to import individual audio files into the library.
- Drag-and-drop audio files (or folders of audio files) directly onto the Musicott window.

Supported formats: **mp3, m4a, wav** (constrained by JavaFX MediaPlayer).

## Related pages

- [Browsing](Browsing) — where imported tracks appear
- [Playlists](Playlists) — organizing imported tracks
- [Logs](Logs) — inspecting warnings if some files are skipped during import
