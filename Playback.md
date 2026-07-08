# Playback

## Play, pause, stop

- **Double-click** any track in the library table to start playing.
- The transport controls below the waveform show **Play/Pause** and **Stop** buttons.
- A **progress bar** above the controls shows playback position; click anywhere on the **waveform** to seek to that position in the track.

![Playback controls](screenshots/playback-controls.png)

The waveform is computed asynchronously the first time you play a track and cached so subsequent plays display instantly.

## Random playback

Musicott supports contextual random playback — it uses whatever is currently in view as the source pool:

- **From all tracks:** while in the library view, click the **Shuffle** button in the table info bar or press **Play** with an empty queue to start a randomly ordered playback session drawn from your entire library.
- **From a playlist:** select a playlist and click its **Shuffle** button to play its tracks in random order.
- **From the play/pause button:** if no track is loaded and the queue is empty, pressing **Play** triggers contextual random playback automatically, so you can start listening immediately without selecting a track.
- **Empty pool:** if the current context has no playable tracks, a status message is shown instead of starting playback silently.

Artist-view random playback is handled separately — use the play-random button inside the artist detail panel.

## Play queue

The queue opens from the player bar as a popover anchored to the queue button, and that popover toggles between **Queue** and **History** views. It dismisses itself when you click elsewhere in the window, click the queue button again, or when the Musicott window loses focus, so it behaves like part of the player instead of a detached desktop window.

- **Add to queue:** drag tracks from the library table into the queue panel, or right-click a track and choose "Add to play queue".
- **Remove from queue:** select a queued track and press Delete, or use the queue panel's clear button to empty the entire queue. The clear button is shown only when the visible queue contains items.
- **What plays next:** when the current track finishes, the queue's first item starts. If the queue is empty, the next track in the current view (library, playlist, or artist) plays.

## History

Tracks that finish playing automatically appear in the History view of the right panel, in reverse chronological order with timestamps. Use the panel's "Clear history" button to wipe the history list independently of the queue.

## Supported formats

Musicott uses JavaFX's MediaPlayer for audio decoding, which supports:

- **mp3** — full support
- **m4a** (AAC) — full support
- **wav** — full support

Other formats (FLAC, OGG, OPUS) are not currently supported.

## Related pages

- [Browsing](Browsing) — the views random playback draws its pool from
- [Playlists](Playlists) — building the collections you play from
- [Glossary](Glossary) — waveform, play queue, history, contextual random playback
