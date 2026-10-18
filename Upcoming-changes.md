# Upcoming changes (unreleased)

[Documentation home](Home)

These changes are available in the [current source code on main](https://github.com/cyberdeliaAI/tagcast),
but **are not included in the published 0.60.0 desktop downloads**. No new release
has been published for them yet. Source builds may still display version 0.60.0
while development continues. The other guide pages describe the published version
and link here where the interface is changing.

## Connection reliability

Concurrent library/API requests, artwork uploads and audio streams now share one
token refresh for their connection. A delayed rejection of an older token reuses
the newer token instead of starting another refresh. Normal requests still run
in parallel; waiting requests share the outcome if refreshing fails.

New credentials stay on the local server and are saved only for the active
connection. Delayed saves cannot overwrite newer credentials or bring back a
disconnected account. The sign-in steps and stored settings are unchanged.
This improvement is in current source/test builds, not the published 0.60.0 downloads.

## Complete library metadata exports

**Settings → Export library metadata** now offers **Prepare JSON export** and
**Prepare CSV ZIP**. When the file is ready, choose its separate **Download** button.
No Save is needed. This exports the full loaded library, regardless of the current
search, filter or selection. Open drafts and later iBroadcast changes are excluded;
reload the library first if you need a fresh snapshot.

Both formats retain native album/disc and track IDs, separate primary/additional
album artists and track credits, ordered roles and credit phrases, exact main and
additional genres, ratings, artwork IDs and upload dates/times. The ZIP contains
linked `artists`, `albums`, `album_tracks`, `tracks`, `credits` and `genres` CSVs,
plus optional tag, playlist and local-favourite tables. IDs keep the relationships
clear. Native disc records are exported without Tagcast's browser grouping.

Optional loaded tags/playlists and saved local album/artist hearts are selected by
default. They are read only when already available; missing or damaged optional
data is reported in the manifest rather than silently shown as empty. Playlist
order, repeated track IDs and playlists over 10,000 positions are preserved.

Export **schema 2** separates native playlist folders into `playlist_folders` and
`playlist_folder_items`. Folder contents refer to playlist/folder IDs, never music
track IDs; nesting, order, repeated and missing references are preserved. Schema 1
incorrectly placed folder contents in `playlist_tracks`; prepare a new export if
you need folder relationships. The app version remains 0.60.0 during development.
CSV files use UTF-8 and quote multiline text, escape spreadsheet formulas and
preserve null versus empty text; JSON preserves native scalar types.

Preparation uses the server's loaded library and a private temporary file, without
extra iBroadcast requests or loading the complete archive into browser JavaScript.
Close Settings and return to download; files expire 15 minutes after preparation
starts. Library/account/connection changes invalidate an older export. Preparation
can be cancelled. No music metadata, settings, change history or playback is changed.
Audio, image binaries, credentials, signed file URLs and provider prose are excluded.
This metadata archive has no restore function; CSV playlist import is a separate workflow. **Export changes** remains a separate
browser-local change-history download.

See the [format and completeness guide](https://github.com/cyberdeliaAI/tagcast/blob/main/docs/metadata-export.md).
This feature is in current source/test builds, not the published 0.60.0 downloads.

## Library loading feedback

Loading the library now shows a visible message and a moving progress bar beneath
the header, on every page. This appears during startup and **Reload library**, even
when the library information banner is hidden. It clears when loading finishes or
fails. The bar is indeterminate: the current whole-response library request does
not provide reliable intermediate percentages. An ordinary reload keeps audio playing.

## Import playlists from CSV

Open **Playlists → Import CSV…**. The import creates a **new private iBroadcast
playlist** after review. It does not replace an existing playlist or change music
metadata, artwork, favourites or the current play queue.

1. Choose a CSV/TSV file (up to 5 MB), or expand **Or paste CSV / tab-separated text**.
   Choose the separator and whether the first record is a header. UTF-8 and Unicode
   BOMs are detected; Windows-1252 and UTF-16 can also be chosen. Check the preview.
2. Link **Track title** and **Performing artist**, using separate columns. Suggested
   mappings can be changed. Album, album artist, duration, release year/date and track
   number are optional. Choose **Milliseconds** for Spotify's `Duration (ms)`;
   `mm:ss` and `hh:mm:ss` work too. Generic `Date` columns are not assumed to be release
   dates. Semicolons inside artist cells split names only if explicitly selected.
3. Choose **Match tracks**. Only a unique exact full-title and performer match,
   consistent with the mapped optional fields, is selected automatically. Multiple
   library copies, invalid cells and live/remix/remaster title differences remain
   for manual review. Album or year differences can also prevent an automatic choice;
   omit those optional columns if the export uses compilation/remaster metadata you
   do not want to require. **Change columns (resets matches)…** allows a fresh mapping.
4. Results open with **Show → Unresolved records** selected. Use **Show** to inspect
   automatic or manual matches too. **Find / choose a track…** and **Change match…** show up
   to ten suggestions with full title, artists, album, duration, format and native
   track identity. Search the entire loaded library for other copies or spelling
   differences; results are paginated. Choose a track or explicitly **Skip this CSV
   record**. The **Unresolved records** filter helps find remaining decisions.
   **Match explanation** says why a row was not linked automatically, comparing it
   with the first suggestion where available. Each suggestion lists its differences
   from the CSV: title/version, performing artist, album, album artist, year, track
   number or duration. Duration differences up to three seconds are accepted; missing
   library values, invalid CSV fields, multiple matching copies and absent suggestions
   are explained separately. These explanations do not relax the matching rules.
5. You can choose more matches, or immediately continue with the tracks already
   selected. Enter the playlist name/description and choose **Review N matched tracks**
   when unresolved records remain, or **Prepare playlist review** when all are resolved.
   At least one selected track is required. For example, a 1,000-row CSV with 100 matches
   can create a 100-track playlist without reviewing the other 900 rows individually.
   The final review explicitly shows how many unresolved records will be left out;
   **Back to matches** preserves those rows and your choices if you want to add more.
   Check the final ordered list and counts. The importer
   keeps CSV order, omits skipped/blank records and retains repeated selected track IDs
   once, at their first position. It does not sort by a rank/date column.
6. Choose **Create private playlist in iBroadcast** and wait for the read-back
   confirmation. When unresolved records remain, a **Playlist created** screen lets
   you export them before choosing **Open imported playlist**. Otherwise the playlist
   opens immediately. Use the existing cover and folder
   controls to organise it further. If creation is uncertain, check **Playlists** before
   importing again; the same reviewed creation cannot be sent twice.

**Export N unresolved records as CSV** is available beside the matches, in the final
review and after a partial import. It includes every unresolved row across all pages,
with the original columns, cell values and CSV order. Automatically matched, manually
chosen and explicitly skipped records are excluded. You can review the file or import
it again later. Tagcast adds no native track IDs or replacement metadata to the file.

The download uses UTF-8 with a BOM, commas and quoted multiline cells. A short Tagcast
format line allows spreadsheet-safe text escaping to be reversed automatically during
re-import; keep that line when editing the file. Re-import can accept these identified
Tagcast exports up to 12 MB. Confirm column mappings, duration units and artist-name
splitting as usual. Download before closing the import dialog: the draft is held only
in memory, expires after one hour and is not retained for a restart.

Parsing, matching and manual search use only the loaded library on the local server.
CSV cells remain text: URLs, Spotify links, ISRCs, artwork URLs and other unlinked
columns are not fetched or sent to providers. The browser receives small pages,
not the complete track catalogue. Native additional performing artists are considered;
composer credits do not count as performing artists.

Limits are 10,000 data records, 100 columns and 2,000 characters per cell. Quoted
separators, accents, multiline cells, short rows with empty trailing cells and blank
records are supported; malformed or oversized input is rejected visibly. The original
CSV is never changed. Drafts stay in memory, expire after one hour and are cancelled
when the dialog closes; selections are not saved for a restart. A library/account/
connection change requires a new import. These features are in source/test builds,
not the published 0.60.0 downloads.

## Playlist covers and folders

**Playlists** now shows native covers and playlist folders. Open a folder to browse
its contents; **← Playlists** returns to the root. Search from the root also finds
playlists inside folders. Folder pages show up to 100 references at a time.

- **Create folder…** asks for a name, then presents a review. Confirm explicitly
  to create an empty folder in iBroadcast.
- **Rename folder…** changes the name and optional description after review.
- **Add playlists or folders…** offers searchable, paginated existing choices.
  Select up to 100 references per review, including nested folders. A folder cannot
  be placed inside itself or a parent folder.
- **Remove from folder…** removes only that reference. The playlist and its music
  remain available. Other folder references retain their order.
- **Delete empty folder…** is available only after the folder is empty and has
  been removed from its parent folders. It never deletes member playlists or music.

To change a playlist cover, open that playlist and choose **Change cover…**.
Use an image file or image URL, compare **Now** and **New**, then choose **Save to
iBroadcast**. The image uses the existing format/size validation. Only the playlist's
artwork ID is changed; track/album artwork, track order, playback and metadata
Change history are preserved. Covers appear on playlist cards and in their headers.

Folder and cover writes check the reviewed account, session and current native
playlist definition before sending, then read back the result. An uncertain
mutation is never automatically repeated; check Playlists before trying again.
System playlists remain protected, and folders are excluded from track destination
choices. These features are in source/test builds, not the published 0.60.0 downloads.
CSV playlist import is also available in current source/test builds; see below.

## Choose existing artists while editing

The **Album artist**, individual **Track artist**, additional artist/credit name,
**Genres** and **Composers** fields now offer searchable lists of existing library
names. Click the arrow to browse, or type part of a name to filter. Choose with the
mouse or Up/Down and Enter; Escape closes the list and Tab continues through the
form. A new name can still be typed normally. Selection only changes the draft;
review and save are unchanged.

Genres and composers work on the selection-wide fields and on individual tracks.
Selecting a suggestion adds one complete chip. A stored genre such as `Pop;Rock`
stays one label until you explicitly choose **Split**. The first genre remains the
main genre. Free typing still accepts Enter or `;` to add another label, and existing
length/count limits remain in place without silently truncating text.

Artist choices reuse loaded native names, including track-only artists. Genre choices
use exact active labels, and composer choices use existing composer credits. The small
unique catalogues are collected during the existing album-summary pass and refreshed
with confirmed read-backs; no extra iBroadcast or provider request or full track view
is needed. Lists display up to 40 matches at once; type more to narrow a longer list.
Credit phrases keep their existing free-text field.

## Artist favourites

Open an album artist and click the **heart beside their name**. A filled heart
marks that artist as a favourite and also appears on their card. To find them,
choose **Album artists → Favourite artists** in the filter, or use
**Favourites → Album artists**.

Artist hearts are saved locally per iBroadcast account in
`artist-favourites.json`, in the normal Tagcast settings folder (`~/.tagcast/`
unless `TAGCAST_HOME` overrides it). They survive restarts and are shared by
browsers connecting to the same settings folder. They do not sync to another
computer. If one displayed artist name represents several native artist IDs, the
heart applies to that complete group. Renaming an artist retains their saved ID.

Changing the heart never changes artist, album or track stars, tags or playlists.
It does not write to iBroadcast or add a metadata Change history entry.

## One Favourites page

The sidebar has one **Favourites** shortcut, with three tabs:

| Tab | What it shows | Where it is stored |
|---|---|---|
| **Tracks** | Tracks marked with a favourite heart. | Native iBroadcast track ratings: adding sets 5, removing clears to 0. |
| **Albums** | Albums whose independent local hearts are filled. | Local account-specific album favourites. |
| **Album artists** | Artists whose local hearts are filled. | Local account-specific artist favourites. |

Each tab keeps its own search and position when switching or returning from an
album/artist. Use a mouse or touch; keyboard users can select tabs with Left/Right
or Home/End. Existing track and album favourite addresses still work. The former
separate Album favourites sidebar shortcut moves into this page.

## Artist stars and sorting

Below an album artist's name, **iBroadcast rating** offers 1–5 stars and **Clear**
when rated. These stars are saved to iBroadcast and checked again after writing.
The local favourite heart remains independent. Wait for the saved confirmation;
if the result is uncertain, reload before trying again.

One displayed name can represent several native artist IDs. Different ratings are
identified explicitly; choosing a rating applies to the complete named group.
The control and rating sort use the lowest value in a mixed group, rather than
averaging ratings from that artist's albums.

- **Album artists** and the **Album artists favourites tab** can sort by rating,
  highest or lowest first.
- **Albums**, including an artist's album collection, can sort by album rating
  and **Date uploaded**, newest or oldest first.
- Date uploaded uses the latest known upload among active tracks in the displayed
  album, including all discs of a set. It is not the album's release date.
- Unrated items and unknown upload dates stay at the end in either direction.
  Names break ties. There is no upload-date sort for artists.

Sorting reuses the loaded album summaries; it does not download track details.
Stars remain separate from metadata Change history and Undo.

## Optional album information

1. Open **Settings → Album information**.
2. Enable **Show album information from TheAudioDB**, then save Settings.
3. Open an album and expand **About this album · TheAudioDB** to read the
   available English background text and follow its source link.

This option is **off by default** and independent of artist biographies and
1001 Albums. Enabling it does not scan your collection or fetch any text by
itself. Visiting an album first checks the local cache; only missing or expired
information is fetched in the background. Only the stored primary album artist
and full album title are sent to TheAudioDB, without credentials or track lists.
Album controls and playback stay available while text loads or if a lookup fails.

One exact artist/title match is required, allowing differences in case and spacing
while preserving accents, punctuation, numbered volumes and edition/version text.
Uncertain matches are left unresolved; some albums have no English description.
Check the source link, since names alone cannot prove the identity of a release.
**1001 Albums texts take priority even when Settings → Discovery → 1001 Albums
is off.** The setting controls the discovery page/shortcut, not album background
texts. Opening an album checks only its own identity against the local reference;
a unique exact artist/title match or an active manual link can supply its text
without any previous analysis. It does not scan the library, change counts or
read/write the full analysis report. Tagcast shows only that local text, retaining its
Wikipedia attribution and license links. It does not read or request TheAudioDB
text for that album. Tagcast waits for the local identity/text check before choosing
a source; it never starts a 1001 Albums analysis automatically. Albums without an
available unambiguous reference text can still use TheAudioDB.

If the album exists on TheAudioDB but has no English description, Tagcast now
explains that the album was found and provides its source link. This is distinct
from a missing match. For example, **Mambo!** by Yma Sumac is found with the
exclamation mark, but the API currently has no English background text for it.

Public text is stored in `album-information.sqlite3` in Tagcast's settings folder.
Available text is reused for 30 days before checking again when the album is
revisited. Missing or ambiguous results are remembered for one day. The cache
holds at most 5,000 records / 20 MiB of content, plus SQLite overhead. Turning
the option off stops lookups and retains the cache. A multi-disc album makes
one lookup for its displayed identity.

Cached text stays visible while refreshing. After a provider failure, **Try again
at …** shows when a manual retry becomes available; Tagcast does not retry by
itself. Expanding the text adds no history entry, and Back preserves the panel's
open/closed state within the current page session. Nothing is written to
iBroadcast. This uses the free API and does not add a Premium key.

## Optional artist biographies

1. Open **Settings → Artist biographies**.
2. Enable **Show artist biographies from TheAudioDB**, then save Settings.
3. Open an album artist. If a matching English text is available, expand
   **About this artist** to read it and follow the source link.

This option is **off by default**. Enabling it alone does not scan the library or
fetch biographies. Visiting an artist reads the local cache first; missing or
outdated text is fetched in the background while the albums remain usable.
Only that artist's name is sent to TheAudioDB. No account credentials or track
lists are sent, and no iBroadcast metadata is changed.

Public English text is held separately in `artist-biographies.sqlite3` in the
Tagcast settings folder. Available texts are reused for 30 days before checking
again; missing or ambiguous matches are remembered for one day. Existing cached
text stays available during a refresh. The cache is limited to 5,000 records and
20 MiB of stored content, plus SQLite overhead. Turning the feature off stops
future lookups and keeps the existing cache.

After a temporary provider failure, **Try again at …** shows when another attempt
is available. The button becomes usable at that time without fetching automatically;
click it to retry. Cached text stays visible and the biography stays open during
the retry. Artists without a stored name are not looked up using the **Unknown
artist** display placeholder; the page explains that a name is needed.

Exact artist names are matched; ambiguous results are left unresolved. A
same-name result can still describe a different artist, so check the attribution
link. Text may be missing or outdated. The feature uses TheAudioDB's free API;
there is no bundled Premium key or Last.fm sign-in. Additional languages remain
outside this update.

## Multiple album artists and track credits

Open an album and choose **Edit**. Keep the primary **Album artist** in its existing
field; use **Additional album artists → + Add album artist** for each other artist
or band. Names stay separate, including names containing commas or semicolons.
Each credited album artist has the album in their own artist view, with their own
native stars, local favourite heart and artist image. Album pages and the player
show the additional names as links.

Use **Edit** beside an individual track to open **Additional artists and credits**.
Add one person or band per row, choose a role and optionally enter a credit phrase.
The available track roles are Artist, Band, Composer, Lyricist, Conductor, Publisher,
Involved person, Original lyricist and Original artist. Existing unfamiliar roles
remain available on their original rows. Editing a name assigns another artist;
leaving it unchanged preserves its native artist ID. Changing a credit does not
rename that artist throughout the library.

There can be up to **100 additional credits per record**, with names and phrases
up to **1,000 characters**. These are Tagcast safeguards, not confirmed iBroadcast
service limits. New names are created only when a reviewed, allowed save needs
them. Existing IDs, order, roles and phrases are preserved until explicitly changed.

- The album-wide **Composers** shortcut remains available and preserves other roles.
  A track's individual full-credit edit takes precedence over that shortcut for
  that track, including an explicitly empty list.
- Selected albums must share one album artist. Additional-credit replacement is
  opt-in for selections or discs whose credits differ; review every affected album.
- **Various Artists** keeps track artists and track credits, and explicitly clears
  additional **album** artists in the review.
- **Combine Multi-Disc Album Sets** still blocks album metadata changes; track
  credit changes can proceed. Different additional album artists keep discs in
  separate displayed sets.
- All changes use the normal before/after review, current-value checks and read-back.
  Metadata changes have no automatic Undo; Change history records the actual saved
  credit IDs after confirmation.

## Split combined album artists in Cleanup

Open **Overview → Metadata health → Clean up metadata…**, choose **Album artists**,
then **Prepare preview**. This reads the complete active native library; it does not
write to iBroadcast or use a CSV export. Only semicolons split names: commas,
slashes and ampersands stay intact.

For `Caetano Veloso;Gal Costa`, the preview shows **Primary: Caetano Veloso** and
**Additional: Gal Costa**. Review every proposed disc. Existing separate album
artist IDs, roles and credit phrases are preserved; an already separate credit
takes precedence over a duplicate generated from the primary name. Combined
additional performer credits can also be split, preserving their roles and phrases.
Track artists, track credits and other metadata stay unchanged.

Exclude albums to keep their entire displayed sets, check the approval box, then
choose **Start selected albums**. Writes use each original disc's native album ID,
followed by read-back. Processing stops on conflicts, request errors or unconfirmed
results. Stop/resume and JSON report export remain available; progress counts disc
records, while the selection shows affected tracks. No normal metadata History or
automatic batch Undo is added.

**Album artist cleanup in progress:** original screenshot supplied on 18 October
2026, showing an approved run. Confirmed discs have been read back; **Sent / checking**
discs are still awaiting confirmation. This is an unreleased source build.

![Album artist cleanup running with separate primary and additional names and checked disc progress](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/cleanup-album-artists-running.png)

The iBroadcast **Show Additional Artists and Composers** display option may remain
off. It does not remove saved credits or gate Tagcast's native reads. New names
split from the primary field use the **Artist** role, which iBroadcast treats as
another main artist even with additional roles hidden. Other roles, such as
Composer, may be hidden in iBroadcast while remaining available in Tagcast. See
the [official explanation](https://news.ibroadcast.com/?page=1).

**Combine Multi-Disc Album Sets must be disabled in iBroadcast.** Tagcast checks
this setting, complete active disc membership, album identity and artist names/IDs
before writing. Batches affect at most **200 tracks / 20 displayed albums**; a
native disc over 200 tracks must be edited individually. Invalid names, duplicate
primary credits or more than 100 additional credits are blocked visibly. Nothing
starts automatically when opening Cleanup or preparing a preview.

See the [detailed cleanup instructions](https://github.com/cyberdeliaAI/tagcast/blob/main/docs/metadata-cleanup.md).

## Track thumbs-down

The **thumbs-down** button appears beside the track favourite heart, including in
the player. It uses iBroadcast's native track rating **1**. The heart uses **5**;
click the active heart or thumbs-down to clear the rating to **0**. These are choices
for the same native track rating, so a track cannot be both liked and disliked.
Replacing an existing nonzero rating asks for confirmation.

An active or pending thumbs-down remains visible, just like a filled heart. Other
row actions appear on hover/focus and stay visible on touch devices. Wait for the
read-back confirmation before treating the rating as saved. A dislike does not
skip the track, remove it from a playlist, change the queue or move music to trash.
Rating changes remain separate from metadata Change history.

## Genre validation

The editor, server and cleanup now use **200 characters per genre label** and
**20 labels per track**, including the main genre. These are Tagcast's limits.
Overlong input shows a message beside the field and stays editable; it is never
silently shortened. Existing values can remain untouched while editing other fields.
The same length check applies to legacy single-genre writes.

## Large playlists

Existing playlists with **more than 10,000 tracks** can now be opened and browsed,
**100 tracks per page**. Only the current page's details and track IDs are sent to
the browser. The button says **Play this page**: it queues that page, or starts
from the selected row within it, without loading the whole playlist.

You can still append an album, individual tracks or the current queue after review,
and delete the playlist definition after review. Tagcast checks the complete stored
playlist against a compact snapshot before either action; changes made elsewhere
require a new review. Deleting a playlist never deletes its music.

Creating/appending a submitted list and full-content replacement remain limited to
**10,000 tracks per operation**. Full-content editing is disabled for oversized
playlists; use iBroadcast for that. This is a Tagcast write/UI boundary, not an
inferred iBroadcast playlist-size limit.

## Settings and Help

**Export changes** moves from the top bar to **Settings → Change history**. It
downloads the same browser-local JSON history and is disabled when there are no
entries. Exporting does not submit Settings or change iBroadcast. The export
action in Change history remains available.

In the Electron app, **Help → Tagcast Help** opens this Wiki. That menu change
will be included when the next desktop app is built; an existing 0.60.0 download
keeps its original menu.

## Combined browse menus

**Album artists** and **Albums** each have one **Filter and sort** menu instead
of separate dropdowns. The button shows the current filter and sorting order.
Inside, **Sort** and **Show** are independent choices, each with a checkmark:
changing the order keeps the filter, and changing the filter keeps the order.
Search, page-size and grid/list controls remain separate.

Show filters with no matching artists/albums are omitted. Counts reuse the loaded
artist groups or merged albums within the current album artist, before text search;
opening the menu does not download tracks. **All album artists** / **All albums**
always remains available. If a previously selected filter becomes empty after a
library change, it stays active until you choose another filter.

The former album sorts **Most tracks without genre**, **Track count · fewest first**
and **Track count · most first** have been removed. Use **Show** for metadata and
track-count filters. Old history states for these sorts fall back to album artist
order. Other sort choices, including rating and Date uploaded, remain available.

Use a mouse/touch, or open with Enter/Space or an arrow key. Up/Down and Home/End
move through the menu; Enter/Space chooses an option. Escape, the close button or
an outside click dismisses it. A long menu scrolls on mobile. Choosing an option
returns focus to the button; opening or closing never changes playback or adds
a browser history entry. Back restores the filter and sort together.

## Appearance refinements

- A speaker cabinet icon opens **Sound**, distinguishing it from the native
  player's volume icon. The native player panel follows the palette where the
  browser supports it, while keeping its standard controls.
- The playing track has a quiet background and a left accent stripe, rounded on
  the left and straight on the right. The `#` heading aligns with the centre of
  the number/play/speaker control, including double-digit track numbers.
- Breadcrumbs use consistent spacing around every `/`.
- Artist hearts use the shared SVG design. Artist biographies and **About this
  album** use a wider, limited reading measure instead of filling the full page.

See [artist profile implementation notes](https://github.com/cyberdeliaAI/tagcast/blob/main/docs/artist-profiles.md)
for local storage, API validation and testing details.
