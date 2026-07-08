# Playlists

Playlists let you group tracks regardless of their location on disk. Folders let you organize playlists hierarchically.

![Playlist tree](screenshots/playlist-tree.png)

## Create a playlist

1. Right-click in the sidebar's **Playlists** section, or click the **+** button.
2. Choose **New Playlist**.
3. Name it. The playlist appears in the sidebar.

## Create a playlist folder

1. Right-click in the sidebar's **Playlists** section.
2. Choose **New Folder**.
3. Name it. Drag existing playlists into the folder to nest them.

Folders can contain playlists; they cannot contain tracks directly.

## Add tracks to a playlist

Three ways:

- **Drag and drop:** select one or more tracks in the library table, drag them onto a playlist in the sidebar.
- **Context menu:** right-click selected tracks → **Add to Playlist** → pick the destination.
- **From any view:** the same drag-drop / right-click pattern works from search results and artist views.

## Browse a playlist

Click any playlist in the sidebar — its tracks appear in the main table. The current view is reflected in the navigation breadcrumbs.

## Delete a playlist

Right-click a playlist → **Delete**. A confirmation dialog appears (deleting a playlist does NOT delete the underlying audio files; it only removes the playlist grouping).

## Persistence

Playlists and folder hierarchy are saved automatically to `~/.config/musicott/playlists.json` and restored on next launch. See [Architecture](Architecture) for how Musicott persists library, playlist, and waveform data.

## Related pages

- [Browsing](Browsing) — switching between playlists and the other navigation modes
- [Import](Import) — bringing iTunes playlists into Musicott
- [Playback](Playback) — playing and shuffling a selected playlist
