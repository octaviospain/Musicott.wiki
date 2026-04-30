# Playback

## Play, pause, stop

- **Double-click** any track in the library table to start playing.
- The transport controls below the waveform show **Play/Pause** and **Stop** buttons.
- A **progress bar** above the controls shows playback position; click anywhere on the **waveform** to seek to that position in the track.

![Playback controls](screenshots/playback-controls.png)

The waveform is computed asynchronously the first time you play a track and cached so subsequent plays display instantly.

## Play queue

The right-side panel toggles between two views: **Queue** and **History**.

- **Add to queue:** drag tracks from the library table into the queue panel, or right-click a track and choose "Add to play queue".
- **Remove from queue:** select a queued track and press Delete, or use the queue panel's clear button to empty the entire queue.
- **What plays next:** when the current track finishes, the queue's first item starts. If the queue is empty, the next track in the current view (library, playlist, or artist) plays.

## History

Tracks that finish playing automatically appear in the History view of the right panel, in reverse chronological order with timestamps. Use the panel's "Clear history" button to wipe the history list independently of the queue.

## Supported formats

Musicott uses JavaFX's MediaPlayer for audio decoding, which supports:

- **mp3** — full support
- **m4a** (AAC) — full support
- **wav** — full support

Other formats (FLAC, OGG, OPUS) are not currently supported.
