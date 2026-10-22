# Ratings, favourites and playlists

[Documentation home](Home)

Tagcast 0.75.0 includes public playlist URL import, paused imports, copy preferences,
playlist search and reordering, reviewed row removal and text-only playlist edits.
See the workflow sections below and [track lyrics](Editing-metadata-and-artwork#track-lyrics).

## Album hearts and stars

The album page has native **0–5 star ratings** and a separate **album favourite**
heart. Stars are saved to iBroadcast. The heart is saved locally per account in
`~/.tagcast/album-favourites.json` (or `TAGCAST_HOME`); it survives restarts and is
shared by browsers using that Tagcast settings folder. It does not sync to other
computers or change album/track ratings, tags or playlists. **Favourites → Albums**
lists these hearts using existing summaries. A merged set appears once when every
disc is a favourite, independently of its stars.

On first use for each account, existing five-star albums are imported as local
favourites once. After that, adding/removing a heart leaves stars unchanged, and
rating an album or clearing its stars leaves its heart unchanged. Existing star
values are preserved; Tagcast cannot recover a rating replaced by an earlier
rating-based heart. Native combined views retain the original disc IDs for hearts.

A merged set is rated disc by disc. Mixed ratings are shown explicitly. Each write checks the current rating
and reads it back; ratings stay separate from metadata Change history. The requested
stars appear immediately with **Saving rating…**, followed by **Checking iBroadcast…**
and a confirmation or error. The cached rating changes only after read-back, and
the page updates automatically. Large libraries can still take time to verify.
Track hearts also show the requested choice while saving/checking.

**Playlists** lists your editable iBroadcast playlists. Open one to play from its
first track or any selected position, rename it or uncheck tracks in an edit.
**Add to playlist…** on an album includes all of its discs in order. **Save as
playlist…** in Now playing saves the entire queue; **Add this track to playlist…**
adds only the currently playing track. A track's **+ ▾ → Add to playlist…** does the
same for a selected track without loading its entire album. Choose a private new playlist
or find an existing playlist by name; **Add current queue…** on a playlist page
appends directly to that playlist after review. Repeated track IDs are retained
once in their first position, as iBroadcast's append operation does. System
playlists cannot be edited; folders have separate reference-management controls. Nothing is sent until **Save to
iBroadcast**, and a stale preview is rejected before writing. A failed/uncertain
creation or append is never retried automatically; inspect Playlists first.

Open a playlist and choose **Delete playlist…** to review its name and track count.
Confirm **Delete playlist** to remove that playlist from iBroadcast. Its music stays
in your library and the current play queue keeps running. System playlists and
folders are protected; a changed name or track list requires a new review. Deletion
is read back, cannot be undone in Tagcast and is never retried automatically.

## Track favourites

Click the **heart** on an album track, a track search result or the player to add or remove a favourite. **Favourites → Tracks** gives you a searchable, paginated list of your liked tracks; you can play them or add them to the queue.

Favourites use **iBroadcast's native track ratings**: adding sets the rating to **5**, and removing clears it to **0**. Tracks rated 5 or higher are already included. Replacing a lower nonzero rating asks for confirmation first. These changes save directly, check the displayed rating against iBroadcast and read the result back. They are separate from metadata Change history and Undo.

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

To change a playlist cover, open that playlist and use the cover image control.
Use an image file or image URL, compare **Now** and **New**, then choose **Save to
iBroadcast**. The image uses the existing format/size validation. Only the playlist's
artwork ID is changed; track/album artwork, track order, playback and metadata
Change history are preserved. Covers appear on playlist cards and in their headers.

Folder and cover writes check the reviewed account, session and current native
playlist definition before sending, then read back the result. An uncertain
mutation is never automatically repeated; check Playlists before trying again.
System playlists remain protected, and folders are excluded from track destination
choices. CSV playlist import is described below.

Changing a cover sends one artwork-only playlist update, regardless of playlist
length. The dialog then waits for verification through a fresh full-library download.
For a large iBroadcast library, this check can take much longer than the image
upload. It does not upload a cover for each playlist track. If the library changed
elsewhere, a pre-save check can also need a full download. Tagcast 0.70.2
shows [compact activity feedback](Saving-and-history#subtle-activity-feedback)
while saving/checking; this does not shorten the verification itself.

![Compare the current and new playlist cover](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/playlist-cover-compare.png)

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
splitting as usual. Download before discarding the import dialog, or explicitly choose **Pause import**
to keep a checkpoint across restarts. Ordinary unpaused drafts expire after one hour.

Parsing, matching and manual search use only the loaded library on the local server.
CSV cells remain text: URLs, Spotify links, ISRCs, artwork URLs and other unlinked
columns are not fetched or sent to providers. The browser receives small pages,
not the complete track catalogue. Native additional performing artists are considered;
composer credits do not count as performing artists.

Limits are 10,000 data records, 100 columns and 2,000 characters per cell. Quoted
separators, accents, multiline cells, short rows with empty trailing cells and blank
records are supported; malformed or oversized input is rejected visibly. The original
CSV is never changed. Ordinary unpaused drafts stay in memory and expire after one
hour; closing asks before discarding progress. Explicitly paused checkpoints persist
across restarts and are revalidated on resume. Library/account/connection changes
invalidate the active draft; paused imports remain bound to their original account.

### CSV import walkthrough

These screenshots were supplied on 19 October 2026 and show the 0.70.0 interface.
Tagcast 0.70.2 adds shuffle, playback markers and compact activity feedback;
the import steps below remain the same.

**1. Choose the export.** Select the file, encoding, separator and header setting.

![Choose a playlist CSV](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/playlist-import-file.png)

**2. Link the columns.** Check title, performing artist and optional album/duration
fields against the preview. This export stores numeric durations in seconds.

![Link CSV columns and duration units](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/playlist-import-columns.png)

**3. Review unresolved records.** This example finds 716 automatic matches among
767 records and leaves 51 choices for manual review. Reasons identify differences.

![Unresolved records and matching explanations](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/playlist-import-unresolved.png)

**4. Choose a library copy.** Compare the candidate's artist, album and duration
before selecting it. A different album or duration remains a manual decision.

![Compare library tracks and choose a match](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/playlist-import-choose-track.png)

**5. Name the playlist.** After the manual choices, all 767 records are resolved.
One repeated selected track is kept once, leaving 766 distinct tracks in CSV order.

![Ready to prepare the playlist review](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/playlist-import-ready.png)

**6. Check the final list.** The review is paginated; use Next to inspect later
tracks. Create the playlist only after confirming the order and counts.

![Final ordered playlist review](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/playlist-import-review.png)

**7. Open the confirmed playlist.** The playlist appears after read-back. Use
Change cover to open the separate image comparison shown above.

![Imported playlist in the library](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/playlist-import-created.png)

## Shuffle playlist

Open a playlist and choose **Shuffle playlist**, beside **Play playlist**, to start
all of its entries in a newly mixed play queue. Each stored position is included
once per pass, with no extra repetitions. Choosing Shuffle again makes another
random order. A small playlist can happen to receive the same order by chance.
Previous/Next follows that mixed queue; **Now playing** shows its order.

The stored playlist and its displayed row positions keep their original order.
**Play playlist** starts ordinary ordered playback again. Neither opening a
playlist nor changing its display reshuffles or replaces the current queue.
Above 10,000 tracks, the button is **Shuffle this page** and mixes only the
current page, just like **Play this page**. Empty playlists disable both buttons.

Track metadata is read in the existing bounded batches. Stop, a newer Play or
Shuffle choice, library replacement or a connection change cancels a pending
load; failed loads retain the previous audio and queue. Remote controllers use
the connected device controls. No native playlist definition or metadata is saved.
Available in Tagcast 0.70.2.

## Playlist playback marker

Tagcast 0.70.2 marks the playing track in playlist lists with the
same quiet background, left accent stripe and speaker icon as album tracks. The
playlist position becomes Play on hover or keyboard focus, and the speaker while
playing. The marker follows track changes, pause, resume and stopping, including
when returning to a playlist during playback or browsing a large playlist page.
Numbering remains the position in the playlist, not the track number on its album.

This uses the existing player and loaded row IDs, without extra library requests,
metadata writes or replacing the queue when opening a list. Available in Tagcast 0.70.2.

## Search and remove playlist positions

A playlist's search field matches **title, artist or album** across every page,
using the already-loaded library. Results retain their original playlist position
numbers, including repeated track IDs. The full track count and duration remain
visible. Clearing the search restores the complete list; it does not change
playback or the saved playlist. An empty search field has space above the table.

The cross beside a track's **+** menu opens a short removal review. Confirming
removes only that stored occurrence, preserving other copies, unavailable positions,
remaining order, playlist details and artwork. The track stays in your music
library and current play queue. This action supports user playlists with up to
10,000 saved positions; folders and system lists are excluded. A fresh check blocks
changes made elsewhere, and read-back confirms the complete result. Uncertain
writes are never automatically repeated. Search and paging remain after success.

**Reorder tracks** has its own search field. It searches title, artist and album
across the complete draft, retaining any unsaved moves. Result numbers, drag,
Up/Down and **Move to position** refer to that full draft, including hidden rows.
Clear the search to see every position again. **Save order** still saves the full
permutation; **Cancel** discards the local moves, independently of the search.

Capture examples: [search at original position 33](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/2026-10-22/playlist-search-results.png)
and [single-occurrence removal review](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/2026-10-22/playlist-remove-review.png).

## Playlist order

Open a playlist and choose **Reorder tracks…**. Drag a handle to the insertion line
for a small move, or choose **Move to position…** and enter a number for a larger
jump, including another page. A focused handle also supports Up/Down. The editor
shows 100 positions per page and reveals the moved position. Touch users can use
Move to position. Repeated tracks and unavailable positions stay separate and are
retained; this does not remove, add or deduplicate tracks.

Changes stay local until **Save order**. **Cancel**, Close or Escape discards the
unsaved draft. The playing queue stays as it was. Save order checks that the
playlist has not changed elsewhere, sends only its new track order and verifies
both that order and unchanged playlist details/cover. An uncertain save is never
repeated automatically: close and reload the playlist before preparing another
change. Reordering is available for user playlists with 2–10,000 saved positions;
folders and iBroadcast-managed lists are excluded.

The supplied follow-up sequence shows [original order](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/2026-10-22/playlist-order-original.png),
[an unsaved move](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/2026-10-22/playlist-order-moved.png),
[the checking phase](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/2026-10-22/playlist-order-checking.png) and
[the resulting playlist](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/2026-10-22/playlist-order-result.png). The checking capture
alone is not a success confirmation; the later detail view shows the new first track.

## Public playlist URLs

**Playlists → Playlist URL** accepts public Deezer playlists and public ListenBrainz
playlists **as an experimental test source**. Paste a full playlist link and choose
**Fetch playlist**. Deezer short links are also supported. No provider login or API key
is required. Deezer must be enabled in Settings. Opening the dialog or Help does not
contact either service; only Fetch requests playlist metadata, never audio or artwork.

Fetched lists enter the existing column mapping, matching, copy preferences, manual
choices and final private-playlist review. Title, performing artist and duration are
mapped by default; Album stays available without making matching stricter unless
selected. Artist credits are kept as supplied; collaborations may need manual choices.
The playlist name is prefilled and editable. Order and repeated source positions are
retained; repeated selected library IDs still collapse once at their first position.
Missing source metadata remains visible for review rather than dropping the track.

**Pause import** saves the fetched snapshot with the same ten-import/account limits.
Resuming refreshes iBroadcast for matching, without fetching the provider again.
Manual choices, skips, copy preference and source identity survive restart. A new final
review is still required. Unresolved rows can also be exported as CSV.

Only complete, nonempty playlists of up to 10,000 tracks are accepted. Requests have
bounded duration, size and pagination; malformed, private, changed or incomplete lists
produce an error without preparing a partial import. Browser checks and rate limits
are reported with a CSV fallback. ListenBrainz returned a browser check during our
earlier live test: its adapter is covered against the official JSPF schema and
mocks, but a live successful fetch is not confirmed here. Deezer was verified against
a complete public 60-track playlist. There is no Spotify, Apple Music or TIDAL URL input.
CSV cells containing links remain plain text and are never fetched.

### Public Deezer import screenshots

These original 22 October development captures show **Cinematic Classical** from
URL input through a locally paused checkpoint. Automatic match counts reflect
this contributor's library, not a provider-wide success rate. Review alternatives
before choosing: a similar title may have a different performer, version or duration.

**Public Deezer playlist URL before the explicit fetch.**

![Public Deezer playlist URL before the explicit fetch](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/2026-10-22/deezer-import-url.png)

**Fetched 50-track Deezer snapshot with title, artist and duration mapped and Album left optional.**

![Fetched 50-track Deezer snapshot with title, artist and duration mapped and Album left optional](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/2026-10-22/deezer-import-columns.png)

**Copy preferences, duration units and preview of fetched Deezer records.**

![Copy preferences, duration units and preview of fetched Deezer records](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/2026-10-22/deezer-import-options.png)

**Two automatic matches and 48 unresolved source records with match explanations.**

![Two automatic matches and 48 unresolved source records with match explanations](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/2026-10-22/deezer-import-matches.png)

**Manual library-track comparison with title, performer and duration differences.**

![Manual library-track comparison with title, performer and duration differences](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/2026-10-22/deezer-import-choose-track.png)

**Saved Deezer and CSV checkpoints with explicit Refresh library and resume controls.**

![Saved Deezer and CSV checkpoints with explicit Refresh library and resume controls](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/2026-10-22/paused-imports.png)

## Choose between matching CSV copies

In **Link columns**, **When multiple tracks match** defaults to **Choose manually**.
You can instead choose **Prefer FLAC**, **Prefer oldest year**, **Choose first match**,
or **FLAC first, then oldest year**. These options select only among active tracks
that already match every mapped field, including title/version, performing artist
and any mapped album, year, track number or duration (within three seconds).
Invalid CSV fields and different versions still require attention.

FLAC is preferred when available. Oldest year uses the stored track year, falling
back to album year, with unknown years last; this may be a compilation or reissue
year. First match and remaining ties use the lowest native track ID for a stable
choice. The explanation identifies preference selections and **Change match** lets
you choose another copy. The final review and explicit creation remain required.
Paused imports retain the preference and reapply it on resume; older saved imports
keep manual selection. Changing the preference and matching again resets choices.

The Album title field now explains that mapping it makes matching stricter: a
nonempty album value must match for automatic selection. Choose **do not use** to
allow matching copies on other albums or compilations.

## Pause and resume CSV imports

After reading a CSV, choose **Pause import** in its heading to save your work locally
for the current account. **Playlists → Paused imports** keeps up to **10 imports /
64 MB per account**, including after restarting Tagcast. No playlist is created by
pausing, listing or resuming. Saved copies do not expire after one hour; ordinary
unsaved active drafts still do.

Upload missing tracks to iBroadcast, then choose **Refresh library & resume**.
Tagcast refreshes the shared library and matches the original CSV again. Unchanged
manual choices and skipped records are retained, along with the playlist name,
description, filter and matching page. If a chosen track changed or disappeared,
its row returns to unresolved with an explanation. New or ambiguous copies use the
same conservative matching rules. Changing column mappings resets previous choices.

Resuming returns to matching (or unfinished column mapping), requiring a new final
review before creation. Closing a resumed draft leaves its last saved checkpoint;
choose Pause again to replace that checkpoint with your latest choices. **Remove…**
separately reviews deletion of the local saved copy, without changing existing
playlists or music. Full storage and write errors leave the open draft intact.

Creation consumes a saved import before its request is sent. A confirmed read-back
removes its checkpoint. An uncertain request remains visible for checking Playlists
and cannot be resumed or sent again, including after restart.

A [resumed Deezer import](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/2026-10-22/deezer-import-resumed.png) shows the resume
notice and one retained manual choice, alongside two automatic matches and
47 unresolved records. This is matching progress, not a created playlist.

## Protect CSV import progress

Local HTML, JavaScript and CSS are now served fresh rather than reused from the
browser cache. This prevents an updated Close button from calling older import
code. If a tab was already open during a source update, restart the source server
and hard-reload that tab once (Command–Shift–R on macOS). Reloading discards its
current temporary import. Library/reference-data caching and music files are unchanged.

After choosing/pasting CSV input or starting a draft, Close, Cancel and Escape ask
before discarding the import. Choose **Keep importing**, close that confirmation,
or press Escape in it to continue with the same column mapping, matches, manual
choices, text, filter, page and scroll position. **Discard import** closes the draft.
While playlist creation is running, the confirmation explains that closing does
not cancel the accepted request. Empty and finished imports close directly.
Account/library replacement still clears an invalid draft automatically; successful
creation and single-use save protection are unchanged.

## Playlist list view and text-only edits

The playlist catalogue and folders offer **Cards** and **List** view buttons.
This browser remembers the choice independently of album layout. List rows show a
small cover, name, active track count and total duration. Folder rows count playlist
references instead of tracks. Unavailable tracks and missing duration are labelled.
Switching uses the current page; the totals come from the already-loaded library.
It adds no iBroadcast requests and preserves playback, search and pagination.

Opening, searching and paging playlists or folders now use the loaded account
library, without a remote status check on each visit. Destination choices share
the same copy. **Reload library** retrieves changes made in another app; Tagcast's
existing save read-backs also refresh this copy. An older cache without playlists
is upgraded on first use. Write preconditions and verification still check fresh
iBroadcast data, so caching does not bypass stale-review checks.

When editing a playlist, leave all track choices checked to change only its name
or description. The review shows **Before** and **After** for changed text only.
Saving sends only those fields, without a track list; repeated, missing or trashed
stored positions and the cover remain intact. Empty descriptions are supported.
No changes means no write. Returning to Edit review preserves typed text and choices.

Unchecking a track still prepares the existing full replacement, with its ordered
track review and 10,000-track limit. Both routes check the current playlist first
and read back afterwards. Name and description are verified explicitly; uncertain
writes are not automatically repeated. This does not establish a cause for the
separately reported iBroadcast artwork/sharing errors.

The supplied [266-track replacement review](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/2026-10-22/playlist-replacement-review.png)
illustrates the membership replacement route. It is not an example of a text-only
name or description review.
