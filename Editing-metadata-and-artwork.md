# Editing metadata and artwork

[Documentation home](Home)

Tagcast 0.80.0 includes [album lyrics file import](#import-album-lyrics-from-lrc-or-txt-files),
[Edit album / Edit tracks tabs](#album-and-track-editor-tabs) and
[track lyrics](#track-lyrics), with separate lyrics review and save controls.

1. Open an album and choose **Edit**. Edit its title, album artist, release year or disc number, and genres or composers for its tracks. Individual tracks can also have their own title, artist, year, track number, genres and composers.
2. Use the online suggestions beside the form if helpful. Click a year or genre to fill the form, Shift-click a genre to add it, or choose **Use all** for the suggested genres. Suggestions do not save anything by themselves.
3. **Review** the before/after values, then choose **Save to iBroadcast**. Tagcast checks the existing values first and downloads the library again to confirm accepted writes. Change history shows the progress and result.

To edit several albums, open **one album artist**, tick their album cards and edit the selection. Only the fields you enable are changed. Album year changes leave track years alone unless you tick **Also apply the release year to tracks**; individual track edits take precedence over album-wide edits.

For compilations, tick **Various Artists** beneath **Album artist**. This uses iBroadcast's native Various Artists album artist and preserves every track's artist and additional credits. Untick it to enter an album artist again. The choice is included in the normal before/after review, also for all discs of a set; when editing a selection, first enable **Change Album artist**.

New album and track years must be **1800–2050**; use **0** or clear the field to remove a year. The editor and server both enforce this range, including online suggestions and album-wide track-year changes. An existing year outside the range can remain untouched while you edit other metadata.

Genres are separate labels: the first is the main genre, and the others become additional genres. **Split** or **Split combined genres** explicitly separates labels such as `Pop;Rock`. Composers are stored as composer credits; other credits, such as featured artists, are preserved.

For covers and artist images, choose an online suggestion, existing iBroadcast artwork, your own file, a pasted image or an image URL. Compare old and new, then explicitly save the artwork. JPEG, PNG, WebP and GIF are supported, up to **15 MB**. Image URLs pointing to this computer or the local network are refused.

**Artwork Undo restores a previous image when one exists.** If an artist had no image before, Undo cannot remove the new image and explains that no previous image is available. Metadata edits, favourites and trash moves do not have automatic Undo. See [how saving stays safe](Saving-and-history#how-saving-stays-safe) and [multi-disc sets](Saving-and-history#combine-multi-disc-album-sets) below.

## Online sources and keys

MusicBrainz (with Cover Art Archive), Deezer, Apple Music / iTunes (iTunes Search) and TheAudioDB work without a key. Apple covers appear directly among the cover suggestions. For the others, open **Settings** in the sidebar:

| Source | What it adds | Key |
|---|---|---|
| Discogs | Styles and genres, original year, covers, artist images | Personal token: Discogs → Settings → Developers |
| Last.fm | Listener tags as genres, covers | API key: [last.fm/api/account/create](https://www.last.fm/api/account/create) |
| fanart.tv | Artist images | Personal API key: [fanart.tv/get-an-api-key](https://fanart.tv/get-an-api-key/) |

Keys are stored in `~/.tagcast/config.json` (readable by you only), or supplied through `DISCOGS_TOKEN`, `LASTFM_API_KEY` and `FANART_API_KEY`. Saved keys stay server-side and are never returned to the page. The Last.fm key is for metadata lookups, not scrobbling.

By default, opening an album's **editor** looks it up in the available sources. Turn automatic lookup off in **Settings** if you prefer to press **Search** yourself. A lookup sends the artist and album name to each source. Requests are spaced per source and responses are cached for an hour.

Matching ignores case, accents, "The", and edition text such as "(2011 Remaster)" or "- Deluxe Edition"; each suggestion shows its title/artist match score. MusicBrainz and Discogs give the **first release** year. Deezer and Apple Music give the date of the edition they have, which may be a later remaster.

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

## Multiple album artists and track credits

Open an album and choose **Edit**. Keep the primary **Album artist** in its existing
field; use **Additional album artists → + Add album artist** for each other artist
or band. Names stay separate, including names containing commas or semicolons.
Each credited album artist has the album in their own artist view, with their own
native stars, local favourite heart and artist image. Album pages and the player
show the additional names as links.

Choose **Edit tracks**, select a track and open **Additional artists and credits**.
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

## Genre validation

The editor, server and cleanup now use **200 characters per genre label** and
**20 labels per track**, including the main genre. These are Tagcast's limits.
Overlong input shows a message beside the field and stays editable; it is never
silently shortened. Existing values can remain untouched while editing other fields.
The same length check applies to legacy single-genre writes.

## Album and track editor tabs

Opening **Edit** keeps the existing album dialog, with **Edit album** and
**Edit tracks** tabs. The album tab contains shared fields
and online suggestions. The tracks tab shows an independently scrolling track
list beside the selected track’s details, credits and lyrics; narrow screens stack
the list above the form. Multi-disc sets retain their disc headings.

Switching tabs keeps typed values, credit choices and drafts. It does not fetch
metadata, save, change playback or add browser history. Arrow keys, Home and End
move between tabs. **Review draft** still includes metadata changes from both tabs;
validation returns to the tab containing the invalid field. Lyrics keep their
separate review/save. Editing several albums by one artist retains its shared
fields and existing save scope.

## Import album lyrics from LRC or TXT files

On an album, choose **⋯ → Import lyrics…**. Album tracks appear on the left;
select or drop LRC/TXT files on the right. A unique track-number/full-title match
links automatically. Version text is retained and optional disc prefixes distinguish
multi-disc positions. Ambiguous matches stay manual: choose a track and a file,
then **Link selected track and file**. **Unlink** excludes a track; **Remove**
removes a local file from this import.

Select a file to preview ordinary lyrics text. LRC timing and common metadata
markers are removed; this does not add synchronised lyrics playback. Supports
up to 100 tracks/files, 5 MB together, 500 KB per file and 50,000 characters per
text, with UTF-8 and BOM-marked UTF-16 decoding.

**Review linked lyrics…** reads fresh native lyrics only for linked tracks.
Check **Before / After**. Existing lyrics are kept by default; replacing them
requires **Replace existing lyrics for this track** on that track. Unlinked tracks
stay unchanged.

**Save reviewed lyrics to iBroadcast** requires Premium. Saves run one track at
a time, preserve other native userdata and confirm each write before continuing.
**Stop after current request**, conflicts, request errors or unconfirmed results
leave later tracks unsent. Uncertain saves are never automatically retried.

Files and links remain in browser memory. Closing an unsaved import asks before
discarding it; account/library or navigation changes invalidate the draft. This
workflow does not contact LRCLIB, read audio or change local music files.
[Current screenshot](Screenshots#tagcast-0800--23-october-2026) ·
[Full import guide](https://github.com/cyberdeliaAI/tagcast/blob/main/docs/lyrics-import.md).

## Track lyrics

Use [album lyrics file import](#import-album-lyrics-from-lrc-or-txt-files) to add your own LRC/TXT files.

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
