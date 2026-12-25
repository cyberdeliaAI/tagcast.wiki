# Export library metadata

[Home](Home) › [Advanced features](Home#advanced-features)

Create a read-only snapshot of your library's metadata as JSON, or as linked CSV files in a ZIP. You ask for it explicitly in **Settings**, and it never changes your music, settings, Change history or playback. Audio and image files are not included.

## Complete library metadata exports

1. Open **Settings → Data & files → Export library metadata**.
2. Choose the optional data to include, then **Prepare JSON export** or **Prepare CSV ZIP**. No Save is needed.
3. When the file is ready, choose its separate **Download** button.

The export covers the **full loaded library**, whatever your current search, filter or selection. Open drafts and later iBroadcast changes are left out, so reload the library first if you need a fresh snapshot.

**What is included**

- Native album, disc and track IDs; primary and additional album artists and track credits, with ordered roles and credit phrases; exact main and additional genres; ratings; artwork IDs; and upload dates and times. Both formats keep these.
- The ZIP contains linked `artists`, `albums`, `album_tracks`, `tracks`, `credits` and `genres` CSV files, plus optional tag, playlist and local-favourite tables. IDs keep the relationships clear. Native disc records are exported without Tagcast's browser grouping.
- **Optional data:** loaded tags and playlists, and saved local album and artist hearts, are selected by default. They are read only when already available. Missing or damaged optional data is reported in the manifest, never silently shown as empty. Playlist order, repeated track IDs and playlists of more than 10,000 positions are preserved.
- CSV files use UTF-8, quote multiline text, escape spreadsheet formulas and keep null and empty text apart. JSON keeps native scalar types.

**What is not included:** audio, image files, credentials, signed file URLs and provider text.

**How it works**

- Preparation uses the server's loaded library and a private temporary file. It makes no extra iBroadcast requests and does not load the whole archive into the browser.
- You can close Settings and return to download, but the file expires 15 minutes after preparation starts. A library, account or connection change invalidates an older export, and preparation can be cancelled.
- The archive has no restore function. CSV playlist import is a separate workflow. **Export changes** is also separate: it downloads this browser's Change history.

## Compare two exports

**Settings → Data & files → Compare two exports** shows what was added, removed or changed. Choose a JSON export, then choose a second one or **Compare with the library that is loaded now**, and select **Compare**. A useful routine is to export before a large cleanup and compare afterwards.

- The older export is always the starting point, whatever order you choose the files in.
- The comparison covers albums, tracks, artists, playlists, playlist folders, tags and local favourites, including credits, genres, ratings and covers. Durations, file types and upload dates are not compared.
- Records are matched by their iBroadcast ID. Tagcast says so when optional data is missing from one export or when both have no track in common.
- Only JSON exports with schema 2 can be compared, not CSV ZIP files. The files are read in the Tagcast window; nothing is uploaded or changed.

<details>
<summary>Export schema 2 and playlist folders</summary>

Schema 2 separates native playlist folders into `playlist_folders` and `playlist_folder_items`. Folder contents refer to playlist and folder IDs, never to music track IDs, and nesting, order, repeated references and missing references are preserved. Schema 1 incorrectly placed folder contents in `playlist_tracks`; prepare a new export if you need folder relationships.

</details>

See the [format and completeness guide](https://github.com/cyberdeliaAI/tagcast/blob/main/docs/metadata-export.md), and [What is saved where](Whats-saved-where) for the difference between a snapshot, Change history and iBroadcast data.
