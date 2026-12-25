# Playlists and folders

[Home](Home) › [Managing your collection](Home#managing-your-collection)

Play, organise and edit your iBroadcast playlists. For imports, see [CSV and matching](Importing-playlists) or [public Deezer/ListenBrainz URLs](Importing-public-playlists).

[Browse](#playlist-list-view-and-text-only-edits) · [Play/shuffle](#shuffle-playlist) · [Edit tracks or text](#choose-the-right-edit) · [Remove one position](#search-and-remove-playlist-positions) · [Reorder](#playlist-order) · [Folders/covers](#playlist-covers-and-folders) · [Large playlists](#large-playlists)

**Playlists** in the sidebar lists your iBroadcast playlists and folders. Open one to play from its first track or from any selected position, rename it, or uncheck tracks in an edit.

- **New** at the top of the page holds **Create playlist…**, **Create folder…**, **Import CSV…** and **Playlist URL…**. Paused imports appear beside it.
- On a playlist's page, **•••** (More playlist actions) holds **Edit playlist…**, **Reorder tracks…**, **Add current queue…** and **Delete playlist…**.

**Add music to a playlist**

- **Add to playlist…** in an album's **+** or **⋯** menu includes all of its discs in order. In a track's **+** menu it adds that one track, without loading its whole album.
- **Save as playlist…** in Now playing saves the entire queue, and **Add to playlist…** there adds only the track that is playing.
- Choose a new private playlist, or find an existing one by name. **••• → Add current queue…** on a playlist page appends directly to that playlist after review. Selected track IDs are reduced to their first occurrence.
- Appending to a playlist that already has repeated positions has an [unverified service contract](#appending-and-duplicate-positions); do not assume an append preserves those positions.

**Good to know**

- System playlists cannot be edited, and folders have their own reference-management controls.
- Nothing is sent until **Save to iBroadcast**, and a stale preview is rejected before anything is written. A failed or uncertain creation or append is never retried automatically; inspect Playlists first.

**Delete a playlist.** Open it and choose **••• → Delete playlist…** to review its name and track count, then confirm **Delete playlist**. The playlist is removed from iBroadcast, but its music stays in your library and the current play queue keeps running. System playlists and folders are protected, and a changed name or track list needs a new review. Deletion is read back, cannot be undone in Tagcast and is never retried automatically.

[![The Jared Hess Soundtrack playlist with native track positions, playback, editing, reordering and creation controls.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/playlist-details.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/playlist-details.png)

*Tagcast 1.7.0 guide capture, 11 November 2026. The Jared Hess Soundtrack playlist with native track positions, playback, editing, reordering and creation controls.*

## Choose the right edit

| Goal | Control | What is saved |
| --- | --- | --- |
| Change only name/description | **••• → Edit playlist…**, leaving all tracks checked | Changed text fields only; every stored position and cover stays intact. |
| Remove several chosen tracks | Untick tracks in **••• → Edit playlist…**, then review | A full replacement list, preserving the order of retained choices. Up to 10,000 tracks. |
| Remove one occurrence | The row's **×** beside its **+** menu | Only that stored position; repeated copies and unavailable positions elsewhere are retained. |
| Change order without adding/removing | **••• → Reorder tracks…** | The complete stored permutation, including repeated/unavailable positions. |

All routes require review, current-data checks and read-back. All remote mutations follow the [send-once rules](Saving-and-history#automatic-retries); full replacement is not an exception. After any final uncertain result, inspect the current playlist before a new review.

## Playlist list view and text-only edits

The playlist catalogue and folders offer card/list icon buttons (accessible labels **Show playlist cards** and **Show playlist list**).
This browser remembers the choice independently of album layout. List rows show a
small cover, name, active track count and total duration. Folder rows count playlist
references instead of tracks. Unavailable tracks and missing duration are labelled.
Switching uses the current page; the totals come from the already-loaded library.
The view choice keeps search and pagination.

Opening, searching and paging playlists or folders use the loaded account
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
results need inspection before a new review. Neither full-content replacement nor text-only writes automatically retry an ambiguous response. See [automatic retries and recovery](Saving-and-history#automatic-retries).

This earlier-interface [266-track replacement review](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/2026-10-22/playlist-replacement-review.png)
shows the ordered review after unticking tracks, rather than a name/description-only review.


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



## Playlist playback marker

Tagcast marks the playing track in playlist lists with the
same quiet background, left accent stripe and speaker icon as album tracks. The
playlist position becomes Play on hover or keyboard focus, and the speaker while
playing. The marker follows track changes, pause, resume and stopping, including
when returning to a playlist during playback or browsing a large playlist page.
Numbering remains the position in the playlist, not the track number on its album.

This uses the existing player and loaded row IDs, without extra library requests,
metadata writes or replacing the queue when opening a list.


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

[![Remove from playlist review naming one track, its album and original playlist position, with Keep track and Remove from playlist buttons](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/2026-10-22/playlist-remove-review.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/2026-10-22/playlist-remove-review.png)

*Earlier development interface, 22 October (0.70.2): this review removes one occurrence at position 33. The library track and current play queue are retained. Select a screenshot to open the full-size image.*

**Reorder tracks** has its own search field. It searches title, artist and album
across the complete draft, retaining any unsaved moves. Result numbers, drag,
Up/Down and **Move to position** refer to that full draft, including hidden rows.
Clear the search to see every position again. **Save order** still saves the full
permutation; **Cancel** discards the local moves, independently of the search.

Capture examples: [search at original position 33](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/2026-10-22/playlist-search-results.png)
and [single-occurrence removal review](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/2026-10-22/playlist-remove-review.png).


[![Add to playlist with New private playlist selected, empty name/description fields and zero tracks; no valid review or creation is shown.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/playlist-create-draft.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/playlist-create-draft.png)

*Tagcast 1.7.0 guide capture, 11 November 2026. Add to playlist with New private playlist selected, empty name/description fields and zero tracks; no valid review or creation is shown.*

## Playlist order

Open a playlist and choose **••• → Reorder tracks…**. Drag a handle to the insertion line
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

[![Playlist order draft showing Over De Muur moved to position one, original-position labels, three changed positions and Save order](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/2026-10-22/playlist-order-moved.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/2026-10-22/playlist-order-moved.png)

*Earlier development interface, 22 October (0.70.2): the move is still local. Was #3 and the changed-position count help check the new order before Save order.*

Earlier-interface examples show [original order](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/2026-10-22/playlist-order-original.png),
[an unsaved move](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/2026-10-22/playlist-order-moved.png),
[the checking phase](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/2026-10-22/playlist-order-checking.png) and
[the resulting playlist](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/2026-10-22/playlist-order-result.png). The checking capture
alone is not a success confirmation; the later detail view shows the new first track.


[![The playlist-order dialog with original positions, zero changed positions and the disabled Save order control; no unsaved move is shown.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/playlist-order.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/playlist-order.png)

*Tagcast 1.7.0 guide capture, 11 November 2026. This capture shows the existing order and zero changes. Save order is disabled. The earlier unsaved-move example above illustrates a state not present in this new capture.*

## Playlist covers and folders

**Playlists** shows native covers and playlist folders. Open a folder to browse
its contents; **← Playlists** returns to the root. Search from the root also finds
playlists inside folders. Folder pages show up to 100 references at a time.

- **New → Create folder…** asks for a name, then presents a review. Confirm explicitly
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
choices. See [CSV playlist import](Importing-playlists) for the separate importer.

Changing a cover sends one artwork-only playlist update, regardless of playlist
length. The dialog then waits for verification through a fresh full-library download.
For a large iBroadcast library, this check can take much longer than the image
upload. It does not upload a cover for each playlist track. If the library changed
elsewhere, a pre-save check can also need a full download. The dialog shows [compact activity feedback](Saving-and-history#subtle-activity-feedback)
while saving/checking; this does not shorten the verification itself.

[![Playlist cover comparison with no current image, a selected new cover and the explicit Save to iBroadcast button](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/playlist-cover-compare.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/playlist-cover-compare.png)

*Earlier interface: Now shows no existing cover; New is the selected replacement. Save changes only this playlist’s cover, not its tracks or their artwork.*


## Appending and duplicate positions

**Known limitation.** Tagcast's append check assumes that duplicates are suppressed across the whole list. The [official playlist guide](https://help.ibroadcast.com/en/developer/components/playlists) describes suppressing an incoming
track already in the destination, but does not establish whether append preserves
intentional repeated positions already stored there, or every repeated-input case.
Tagcast's tests use a simulated service, which is not proof of how the real service behaves. No real-account write test was performed, so append behaviour is not changed on speculation.

If repeated positions matter, retain the original ordered list and avoid appending
to that playlist until the contract is verified. Inspect fresh library data after
an append, and do not repeat an uncertain mutation. Reordering or removing one
stored position uses its separate reviewed path, not this append assumption.

**Creation without an ID:** after a lost response, Tagcast refreshes Playlists but
keeps the creation unknown if no trustworthy new ID was returned. A matching name
or contents is not proof of that creation. Check the catalogue and iBroadcast
before any new review; the old review is not offered as a resend. See [read-back and outcomes](Saving-and-history#read-back-after-an-uncertain-write).

## Large playlists

Existing playlists with **more than 10,000 tracks** can be opened and browsed,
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
This opens the cover comparison and explicit save. The action remains visible on touch devices, including when there
is no cover yet. Playlist folders keep their existing folder display.

For album/artist images and the difference in artwork Undo support, see [Artwork and artist images](Artwork-and-artist-images). Playlist cover changes have no Change history entry and no artwork Undo. For an incomplete result, see [save recovery](Saving-and-history#if-a-save-is-unconfirmed-blocked-or-interrupted).
