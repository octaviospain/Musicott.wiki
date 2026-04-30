# Import

Musicott can import audio files individually, by folder, or in bulk from an existing iTunes library XML.

## Import from iTunes

If you have an `iTunes Library.xml` (or `Music Library.xml`) file from a Mac:

1. **File → Import from iTunes**.
2. Browse to your `iTunes Library.xml` file and open it.
3. Pick which iTunes playlists to import — Musicott reads the XML and shows you the playlist tree.
4. Confirm. Import progress shows in the status bar.
5. A summary dialog appears when import completes.

![iTunes import dialog](screenshots/import-itunes-dialog.png)

## Import individual files

For ad-hoc additions:

- **File → Open** to import individual audio files into the library.
- Drag-and-drop audio files (or folders of audio files) directly onto the Musicott window.

Supported formats: **mp3, m4a, wav** (constrained by JavaFX MediaPlayer).
