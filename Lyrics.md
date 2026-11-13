# Track and album lyrics

[Home](Home) › [Listening to music](Home#listening-to-music)

Read saved lyrics, explicitly look up a track on LRCLIB, or use the separate reviewed lyrics editor. To bring your own files, see [LRC/TXT import](Importing-lyrics).

## Now playing lyrics

Open expanded **Now playing → Lyrics** for optional online lyrics
and timing. The dedicated [listening page](Now-playing#listening-page) also has a focused lyrics
panel beside the artwork and track details. The existing side panel and album
Lyrics labels remain available for known native text.

Under **Settings → Playback → Now playing lyrics**, choose:

- **iBroadcast only** — default; no public lyrics lookup.
- **iBroadcast first · Unison → LRCLIB fallback** — saved text takes priority.
- **Unison → LRCLIB first · iBroadcast fallback** — online text first, then saved text.

Public lookup runs while the listening-page or expanded lyrics view is open and an online mode is
selected. Unison has priority over LRCLIB when it returns usable text, including
line-timed or untimed lyrics. The LRCLIB switch under **Sources & keys** also
controls its fallback. Missing coverage or rate limits may leave no result; use
the offered Retry when available. Merely enabling a mode does not scan albums.

Line timing follows the active line; supported word/segment timing adds a moving
underline. Plain lyrics remain readable without timing. Seeking, pause/resume,
playback speed and compatible Gapless Playback follow the existing player clock.
Scroll manually to stop following, then use the **Follow** switch to rejoin in the
listening page or expanded view. These views use artwork-derived
background colours while respecting Light/Dark appearance. Active lines are brighter
and heavier; surrounding lines fade towards the edges. The source footer remains
visible. No Save to tags action is added to these display views.

[![Pet Shop Boys in Now playing with album artwork, stereo meters, synchronised LRCLIB lyrics, the queue and compact player.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/8428a6238f6e11f86d7dcdf834f7e51c6dffc10c/docs/screenshots/2026-11-11-interface/now-playing-lyrics-queue.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/8428a6238f6e11f86d7dcdf834f7e51c6dffc10c/docs/screenshots/2026-11-11-interface/now-playing-lyrics-queue.png)

*Tagcast 1.7.0: LRCLIB lyrics with the current line highlighted beside artwork, meters and the queue. The capture shows line timing; it does not establish word timing.*

Online results show their source attribution and stay in bounded temporary memory.
They are not automatically saved to iBroadcast, a lyrics database or the editor.
Title, track artist, album and known duration are sent to the chosen public sources;
no audio, account credentials or saved native lyrics text is sent. Closing the
lyrics view, hiding the app or choosing iBroadcast only stops new lookups.
Existing requests may finish, but obsolete results cannot replace the current track.
Provider coverage and contributed timing may be imperfect; no universal timing
accuracy is promised. Reading online lyrics does not require saving them.

For deliberately saving ordinary text, use [Find on LRCLIB](#find-on-lrclib) and
the separate reviewed editor workflow. Unison remains display-only.

## Track lyrics

[Read known text](#read-known-lyrics) · [Check an album](#check-an-album) · [Find on LRCLIB](#find-on-lrclib) · [Edit and save](#edit-and-save-lyrics)

### Read known lyrics

Use [album lyrics file import](Importing-lyrics#import-album-lyrics-from-lrc-or-txt-files) to add your own LRC/TXT files.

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

[![The album More menu with Check album lyrics, Import lyrics, Download album, Split album and Move to trash choices.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/album-more-menu.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/album-more-menu.png)

*Tagcast 1.7.0 guide capture, 11 November 2026. The explicit album menu provides Check album lyrics and Import lyrics. Opening it performs no lyrics scan or save.*

## Check an album

To check an album without starting playback, choose **… → Check album lyrics** on its album page. Tagcast checks the loaded album or disc set one track at a time and adds a **Lyrics** label as text becomes available. Opening an album or its menu never starts a check. This action makes no LRCLIB searches and is not offered for playlists.

- **Saved locally.** Successful and empty native results are stored in `native-lyrics.sqlite3`, separately for each account and exact track and album identity. They survive restarts without a timed expiry, and opening an album restores known labels from this cache without iBroadcast requests.
- **Cache size.** The cache keeps up to 5,000 tracks and 20 MiB of text, plus SQLite overhead. Older entries may be evicted when it is full.
- **Refresh.** Use **Check iBroadcast again** on a track to refresh text that changed elsewhere. Confirmed lyrics saves also refresh that track, and uncertain saves invalidate its cached text.
- **Limits.** A check covers up to 100 distinct album tracks, within the existing bounded memory cache. Larger albums can use individual track reads.
- **Stopping.** **Stop checking** stops before the next request, although the current read may finish. Navigation, a library or account replacement, or a request error also stops further reads. Results already read remain available.

[![Album track list after an explicit lyrics check, with Lyrics labels beside known tracks and a seven-track status message](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/2026-10-22/album-lyrics-checked.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/2026-10-22/album-lyrics-checked.png)

*Earlier development interface, 22 October (0.70.2): the check found text for seven tracks. A Lyrics label opens known text; these counts describe this example only. Select a screenshot to open the full-size image.*

### Find on LRCLIB

When no native text is available, **Find lyrics on LRCLIB** explicitly sends the track's title, performing artist, album and known duration to the free public service. You can disable LRCLIB under **Settings → Sources & keys**.

- **Matching.** Bounded search requests try the full names and conservative variants, then an exact get request if needed. Known durations must be within two seconds. Recognised release labels and whole artist credits may be matched, while live, acoustic, remix and other recording distinctions stay meaningful. Unknown durations require full names, album identity and an unambiguous result.
- **Results.** Temporary service failures offer recovery instead of being kept as a permanent missing match. A missing result stays visible, and instrumental recordings are labelled.
- **Caching.** Public results are cached separately on this computer in `lyrics.sqlite3`, up to 1,000 entries and 10 MB. Found text lasts 30 days and missing results last one day. Native lyrics take priority over a public cached result.
- **Plain text.** The editor prefers ordinary text, or converts supported timed results to plain text. Timecodes are never saved to iBroadcast.
- **Nothing is saved by finding.** Finding does not fill the draft or save anything: **Use these lyrics → Review → Save** remains explicit. The separate Now playing display can follow timing.

### Edit and save lyrics

In the album editor, choose **Edit tracks** and select a track. A separate
**Track lyrics in iBroadcast** field
lets you enter text. For a public result, choose **Use these lyrics** to copy it
into that field. **Review lyrics…** shows Before and After; **Save lyrics to
iBroadcast** requires Premium and affects only this track's lyrics. Empty After
explicitly removes lyrics. Other additional metadata, including unknown custom
fields, is preserved. This save is separate from the normal metadata draft and
has no automatic Undo. **Check iBroadcast again** refreshes the native text while
retaining your typed draft.

[![Separate track lyrics review with Before and After disclosures, Back to track and an explicit Save lyrics to iBroadcast button](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/2026-10-22/lyrics-review.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/2026-10-22/lyrics-review.png)

*Earlier development interface, 22 October: review the text before choosing Save lyrics to iBroadcast. This review changes only this track’s lyrics and requires Premium.*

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

For service errors, see [Troubleshooting](Troubleshooting#playback-and-lyrics). Uncertain lyrics saves follow [save recovery](Saving-and-history#if-a-save-is-unconfirmed-blocked-or-interrupted). Lyrics and ordinary metadata mutations both follow the send-once rules.
