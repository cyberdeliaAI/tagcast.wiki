# Upcoming changes (unreleased)

[Documentation home](Home)

The latest release is **[Tagcast 0.75.0](https://github.com/cyberdeliaAI/tagcast/releases/tag/v0.75.0)**.
The album lyrics import and player/menu additions below are in development and are not in those downloads.
Earlier features linked farther down this page are already released. Direct native AirPlay playback is not included; the macOS
app continues to use system output.

## Now playing view and desktop Help links

**Settings → Interface → Now playing view** offers **Fullscreen** or **In app
window**. Fullscreen remains the default. The choice is remembered in the current
browser or desktop profile and applies the next time you open the expanded player.
In app window fills the current window without requesting native fullscreen.
Both views reuse the same audio and queue; Escape or Close returns to the library.
The desktop window’s separate View → Toggle Full Screen command is unchanged.

Electron’s **Help** menu also contains **Tagcast on Reddit** and **Tagcast on GitHub**,
alongside **Tagcast Help** (the Wiki). Links open in the system browser without
changing playback or saving preferences.

## Import album lyrics from LRC or TXT files

On an album, **⋯ → Import lyrics…** shows tracks on the left and selected or dropped
LRC/TXT files on the right. Unique track-number/title combinations link automatically;
ambiguous matches remain manual. Select a track and file to adjust a link, unlink
tracks or remove files. Version text is retained and optional disc prefixes distinguish
multi-disc positions.

**Review linked lyrics…** checks fresh native lyrics for linked tracks only. Compare
Before/After; existing text is kept unless you explicitly choose replacement for that
track. Save reviewed lyrics requires Premium, preserves other userdata and confirms
each individual write before proceeding. Stop, conflicts and unconfirmed results leave
remaining changes unsent, without automatic retries. File selection and matching do
not change playback or make LRCLIB requests. LRC timing markers are removed; this
imports ordinary lyrics text.

Supports up to 100 tracks/files, 5 MB total, 500 KB per file and 50,000 text characters.
Files remain in browser memory only; local music files are unchanged. See the
[development guide](https://github.com/cyberdeliaAI/tagcast/blob/main/docs/lyrics-import.md)
with the [four original test captures](Screenshots#unreleased-album-lyrics-import--22-october-2026).

The headings below preserve existing bookmarks and point to the current guide.

## 22 October development screenshots

See the [screenshot gallery](Screenshots#development-captures--22-october-2026).
These captures predate 0.75.0 and retain the earlier 0.70.2 badge; their displayed
playlist, import, editor and lyrics features are now released.

## Search and remove playlist positions

See [Search and remove playlist positions](Ratings-favourites-and-playlists#search-and-remove-playlist-positions).

## Interface refinements

See [Interface refinements](Settings-and-help#interface-refinements).

## Playlist order

See [Playlist order](Ratings-favourites-and-playlists#playlist-order).

## Album and track editor tabs

See [Album and track editor tabs](Editing-metadata-and-artwork#album-and-track-editor-tabs).

## Track lyrics

See [Track lyrics](Editing-metadata-and-artwork#track-lyrics).

## Public playlist URLs

See [Public playlist URLs](Ratings-favourites-and-playlists#public-playlist-urls).

## Choose between matching CSV copies

See [Choose between matching CSV copies](Ratings-favourites-and-playlists#choose-between-matching-csv-copies).

## Pause and resume CSV imports

See [Pause and resume CSV imports](Ratings-favourites-and-playlists#pause-and-resume-csv-imports).

## Protect CSV import progress

See [Protect CSV import progress](Ratings-favourites-and-playlists#protect-csv-import-progress).

## Playlist list view and text-only edits

See [Playlist list view and text-only edits](Ratings-favourites-and-playlists#playlist-list-view-and-text-only-edits).

## Playlist duration and image controls

See [Playlist duration and image controls](Browsing-and-discovery#playlist-duration-and-image-controls).

## Consistent dialog controls

See [Consistent dialog controls](Settings-and-help#consistent-dialog-controls).

## Remove individual play queue entries

See [Remove individual play queue entries](Playback-and-queue#remove-individual-play-queue-entries).

## Subtle activity feedback

See [Subtle activity feedback](Saving-and-history#subtle-activity-feedback).

## Choose online sources

See [Choose online sources](Settings-and-help#choose-online-sources).

<a id="clear-album-artist-search"></a>

## Clear search fields

See [Clear search fields](Browsing-and-discovery#clear-search-fields).

## Shuffle playlist

See [Shuffle playlist](Ratings-favourites-and-playlists#shuffle-playlist).

## Playlist playback marker

See [Playlist playback marker](Ratings-favourites-and-playlists#playlist-playback-marker).

## Connection reliability

See [Connection reliability](Connecting-to-iBroadcast#connection-reliability).

## Complete library metadata exports

See [Complete library metadata exports](Settings-and-help#complete-library-metadata-exports).

## Library loading feedback

See [Library loading feedback](Connecting-to-iBroadcast#library-loading-feedback).

## Import playlists from CSV

See [Import playlists from CSV](Ratings-favourites-and-playlists#import-playlists-from-csv).

## Playlist covers and folders

See [Playlist covers and folders](Ratings-favourites-and-playlists#playlist-covers-and-folders).

## Choose existing artists while editing

See [Choose existing artists while editing](Editing-metadata-and-artwork#choose-existing-artists-while-editing).

## Artist favourites

See [Artist favourites](Ratings-favourites-and-playlists#artist-favourites).

## One Favourites page

See [One Favourites page](Ratings-favourites-and-playlists#one-favourites-page).

## Artist stars and sorting

See [Artist stars and sorting](Ratings-favourites-and-playlists#artist-stars-and-sorting).

## Optional album information

See [Optional album information](Browsing-and-discovery#optional-album-information).

## Optional artist biographies

See [Optional artist biographies](Browsing-and-discovery#optional-artist-biographies).

## Multiple album artists and track credits

See [Multiple album artists and track credits](Editing-metadata-and-artwork#multiple-album-artists-and-track-credits).

## Split combined album artists in Cleanup

See [Split combined album artists in Cleanup](Cleanup-and-duplicates#split-combined-album-artists-in-cleanup).

## Track thumbs-down

See [Track thumbs-down](Ratings-favourites-and-playlists#track-thumbs-down).

## Genre validation

See [Genre validation](Editing-metadata-and-artwork#genre-validation).

## Large playlists

See [Large playlists](Ratings-favourites-and-playlists#large-playlists).

## Settings and Help

See [Settings and Help](Settings-and-help#settings-and-help).

## Combined browse menus

See [Combined browse menus](Browsing-and-discovery#combined-browse-menus).

## Appearance refinements

See [Appearance refinements](Browsing-and-discovery#appearance-refinements).
