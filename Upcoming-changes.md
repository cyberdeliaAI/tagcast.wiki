# Upcoming changes (unreleased)

[Documentation home](Home)

This page covers changes ahead of the next desktop release. The latest published version is
**[Tagcast 0.70.2](https://github.com/cyberdeliaAI/tagcast/releases/tag/v0.70.2)**.

Public playlist URLs, CSV copy preferences, paused imports, close confirmation,
playlist caching/list view/text-only edits, image controls, queue removal, editor
tabs, lyrics, playlist-card durations, playlist reordering, playlist track search,
reviewed row removal and order-editor search are available in the public source
on `main`. They are not yet included in the downloadable desktop release. The guide
pages retain the released interface below their availability notes. Earlier
screenshots illustrate the version named in their captions.

## 22 October development screenshots

The refreshed [screenshot gallery](Screenshots#development-captures--22-october-2026)
includes the album/track tabs, artist images, lyrics and a public Deezer import
sequence through a paused checkpoint and a resumed import retaining its manual
choice. The seven import images demonstrate a fetched 50-record Deezer list and
shared matching; they do not show final creation or establish ListenBrainz live success.

The captured local test build also has **playlist track search**, a reviewed
**remove-from-playlist cross per position**, and **search inside Reorder tracks**.
These additions are now available in the public source on `main`, ahead of the
desktop release.
Track search covers every page, while a removed occurrence leaves the library
track, other copies and the current play queue intact. Order search retains local
moves and always uses positions in the complete draft, including hidden positions.
Save order and Cancel retain their separate roles. The version badge in these
screenshots does not mean the additions are in the 0.70.2 desktop download.

## Search and remove playlist positions

**Available in current source builds on `main`; not yet in the desktop release.**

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

## Interface refinements

The sidebar's WORKSPACE caption is replaced by a subtle line aligned with the main
header divider. Track disclosures in metadata review have more space above their
separator. Library loading retains its clear heading and progress indicator, with
one of eight approved playful messages per load; messages cycle without repeating
until all eight have appeared. These changes add no iBroadcast requests.

## Playlist order

**Available in current source builds on `main`; not yet in the desktop release.**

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

## Album and track editor tabs

Opening **Edit** keeps the existing album dialog, with **Edit album** and
**Edit tracks** tabs styled like Favourites. The album tab contains shared fields
and online suggestions. The tracks tab shows an independently scrolling track
list beside the selected track’s details, credits and lyrics; narrow screens stack
the list above the form. Multi-disc sets retain their disc headings.

Switching tabs keeps typed values, credit choices and drafts. It does not fetch
metadata, save, change playback or add browser history. Arrow keys, Home and End
move between tabs. **Review draft** still includes metadata changes from both tabs;
validation returns to the tab containing the invalid field. Lyrics keep their
separate review/save. Editing several albums by one artist retains its shared
fields and existing save scope.

## Track lyrics

**Now playing** shows ordinary lyrics from the selected track's native iBroadcast
lyrics field, with its line breaks. A visited/current track reuses saved text or
reads that track's native lyrics lazily. Checking a complete album is a separate
explicit action below. Tagcast does not scan your library or read embedded tags
from audio files.

Once text is known from the current read or saved local cache, a small **Lyrics**
label appears after
the track title on its album page. Select it to read the text and its source in a
separate window, without starting playback or requesting lyrics. Opening albums
does not check every track. No label may mean that the track has not been checked
yet; missing results and text from an older account/library are not marked.

To check an album without starting playback, choose **… → Check album lyrics** on
its album page. Tagcast checks the loaded album/disc set one track at a time and
adds labels as text becomes available. Successful and empty native results are
saved locally in `native-lyrics.sqlite3`, separately for each account and exact
track/album identity. They survive restarts without a timed expiry. Opening an
album restores known labels from this local cache, without iBroadcast requests.
The cache keeps up to 5,000 tracks / 20 MiB of text plus SQLite overhead; older
entries may be evicted when full. Use **Check iBroadcast again** on a track to
explicitly refresh text changed elsewhere. Confirmed lyrics saves also refresh
that track; uncertain saves invalidate its cached text. Checks cover up to 100
distinct album tracks, within
the existing bounded memory cache; larger albums can use individual track reads.
**Stop checking** stops before the next request; the current read may finish.
Navigation, library/account replacement or a request error also stop further reads.
Already-read results remain available. This action makes no LRCLIB searches and is
not offered for playlists. Opening an album or its menu does not start a check.

When no native text is available, **Find lyrics on LRCLIB** explicitly sends the
track's title, performing artist and known duration to the free public service.
Full title/version and artist must match; known durations must be within two seconds.
A missing result is kept visible, and instrumental recordings are labelled.
LRCLIB can be disabled under **Settings → Online sources & keys**. Public results
are cached separately on this computer in `lyrics.sqlite3`, up to 1,000 entries /
10 MB. Found text lasts 30 days; missing results last one day. Native lyrics take
priority over a public cached result. There is no synchronized scrolling yet.

In the existing album editor, choose **Edit tracks** and select a track. A separate
**Track lyrics in iBroadcast** field
lets you enter text. For a public result, choose **Use these lyrics** to copy it
into that field. **Review lyrics** shows Before and After; **Save lyrics to
iBroadcast** requires Premium and affects only this track's lyrics. Empty After
explicitly removes lyrics. Other additional metadata, including unknown custom
fields, is preserved. This save is separate from the normal metadata draft and
has no automatic Undo. **Check iBroadcast again** refreshes the native text while
retaining your typed draft.

Free accounts can read native lyrics and search/read LRCLIB results. The editable
field, **Use these lyrics**, review and save controls appear only when saving is
available. Settings also hides Premium streaming choices for known free accounts
and shows their MP3 128 kbps playback quality.

Before sending, Tagcast checks current track membership and the complete native
userdata snapshot. It sends once and reads back both the lyrics and unchanged
custom data. Changed userdata blocks the save; an uncertain request is not
resent automatically. Check iBroadcast before preparing a new review. Native
custom userdata and review tokens stay in memory, bound to the account and playback
session. Only native lyrics text and empty results enter the separate private cache;
they are not written into the public LRCLIB cache or original music files. Editing
cached text first rereads the current lyrics; if they changed elsewhere, your typed
draft is retained and you must review the refreshed text before continuing.

Capture examples: [Check album lyrics in More](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/2026-10-22/album-lyrics-menu.png),
[completed labels](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/2026-10-22/album-lyrics-checked.png) and
[the native lyrics viewer](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/2026-10-22/lyrics-viewer.png).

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

## Playlist duration and image controls

Playlist overview cards also show total time after the track count, for example
**267 tracks / 18:42:37**, including cards inside folders. Missing durations remain
labelled; these totals reuse the loaded library without extra requests. Cards and
list rows count active positions, including repeats, and show unavailable positions
separately so the count and total time describe the same playable selection.

Playlist details show the duration of the whole active playlist beside its track
count, including repeated positions and tracks on other pages. The total uses the
already-loaded library and adds no iBroadcast requests. Missing durations are
reported separately; a partial known time is labelled **known**.

Hover the playlist cover or focus it with the keyboard to choose **Change cover**.
This replaces the separate toolbar button and opens the same comparison and
explicit save. The action remains visible on touch devices, including when there
is no cover yet. Playlist folders keep their existing folder display.

Album artist cards and the artist-page photo now use squares with slightly rounded
corners. Overview cards retain their size and spacing and only open the artist's
albums; they have no image-editing overlay. The artist-page photo is larger
(160 pixels on desktop, 96 on narrow screens). Hover/focus that photo to choose
**Change image** or **Add image**; touch devices show the action persistently.
The repeated album/track counts beside the photo have been removed; the album
count stays above the album list. The same artwork comparison still explains
that an artist image changes everywhere in iBroadcast; nothing saves just by hovering.

## Consistent dialog controls

Playlist-cover Help sits beside Close in the top-right action group. Playlist
reviews and Devices use the same heading and circular Close control as other
dialogs. Close crosses are drawn with centered strokes rather than a font glyph,
so their alignment is independent of the browser's font rendering. Long headings
can wrap while Help and Close stay together. Keyboard labels and dismissal remain
unchanged.

## Remove individual play queue entries

In **Now playing → Play queue**, hover a row or focus it with the keyboard to
replace its number with **×**. On touch devices the remove button is always
visible. Its tooltip is **Remove from play queue**; Tab to the button and press
Enter or Space to remove that one queue position. The title/artist part of the row
remains a separate Play button.

Removing a track before or after the current one keeps the current audio and
listening position intact. Removing the current entry selects the following
track, preserving a paused state. If no track follows, playback pauses on the
preceding retained entry so the player and queue remain reachable without starting
audio again. Removing the only entry stops the
player. Repeated track IDs are separate positions: only the chosen occurrence is
removed, including an entry in Up next. Focus moves to the next available remove
button and the queue stays at the same scroll position.

This changes only the play queue, never a saved playlist, library metadata or music
files. It uses already-loaded queue metadata; no extra library requests are needed.
An optional queue-sync player publishes the changed queue through its existing
bridge. Remote controllers keep their existing device controls.

**Play next** already adds tracks or albums to a separate FIFO Up next block before
returning to the ordinary queue. This update adds no extra row menu or shortcut
for moving an existing queue position to that block.

The features under the following headings were released in 0.70.2 or earlier;
their links preserve existing bookmarks.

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
