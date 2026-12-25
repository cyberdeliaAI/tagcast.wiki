# Album pages, covers and background information

[Home](Home) › [Managing your collection](Home#managing-your-collection)

Open an album from your current browse view. Use the breadcrumb or Back to return with your previous filters and position.

[Album pages](#album-pages) · [Details and checks](#details-and-album-checks) · [Playing](#playing-an-album) · [Tracklists](#compact-album-tracklists) · [Covers](#enlarging-covers) · [Background information](#optional-album-information)

## Album pages

Album pages keep the cover beside the title, with genres and tags in one compact
row. Click the release year to browse that year in your collection.
**+ Tag** opens tag management; partial and archived assignments remain visible.
The buttons below play, shuffle, queue or edit the album, and **⋯** holds the other
actions. Use the stars to rate the album in iBroadcast and the heart for a local
Tagcast favourite. **Clear** appears for a rated album and removes its rating.
Choose **⋯ → Move to trash…**, select tracks and review them before confirming. See
[trash and duplicates](Trash-and-duplicates).

The clickable breadcrumb above the album follows where you opened it, such as an
artist or a tag. Return to that context with its filters, order, page and scroll
position; direct album links fall back to **Albums**.

[![Full House by Wes Montgomery with genres, a native tag, ratings, album actions and attributed TheAudioDB background information.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/8428a6238f6e11f86d7dcdf834f7e51c6dffc10c/docs/screenshots/2026-11-11-interface/album-full-house.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/8428a6238f6e11f86d7dcdf834f7e51c6dffc10c/docs/screenshots/2026-11-11-interface/album-full-house.png)

*Tagcast 1.7.0: Full House with genre/tag chips, ratings, album actions and attributed album information. The biography text is separate from editable metadata.*

[![Seventh Tree album page with compact Play, shuffle icon and More actions.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/440199a359fd2df2fd615e3222fb36afbc13427c/docs/screenshots/2026-11-13-1.9.0/album-details.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/440199a359fd2df2fd615e3222fb36afbc13427c/docs/screenshots/2026-11-13-1.9.0/album-details.png)

*Tagcast 1.9.0, 13 November 2026. Album controls use Play, the Shuffle album icon and the More menu.*

## Details and album checks

Beside the tracks, or below them in a narrow window:

- **Details** shows the release year, number of discs, format, size, plays and upload date, as far as they are known.
- **Album checks** shows whether the album has a genre, year, cover, artist image and composers. It says how many tracks miss a composer or genre. **Fix…** opens the editor; nothing changes until you review and save.
- **About this album** appears when a [background text](#optional-album-information) is available.

To go through many albums with the same problem, use [Health](Overview-and-metadata-health).

## Playing an album

Album cards and list rows have a play button beside the compact **+** menu. Play starts the complete album or set and replaces the queue without opening another page. The **+** menu offers **Add to queue**, **Play next** and **Add to playlist…**. On an album page the same choices are under **Queue**, and **Add to playlist…** is also in the **⋯** menu.

On an album page, the **Shuffle album** icon beside **Play** queues this album's tracks in random order and starts the first one. **Play** keeps disc and track order. Both replace the current queue, and Shuffle leaves the stored album order and metadata unchanged. Optional [Gapless playback](Gapless-playback) applies only to **Play** in normal album order.

To play a randomly chosen album instead, use **Play random album** inside a group such as a genre, year or decade; see [random playback](Browsing-and-discovery#random-order-and-random-playback).

Use **⋯ → Download album…** to save separate local audio copies. See [album downloads](Downloads) for the reviewed workflow, quality choices and the ibfetch companion. Playback and the iBroadcast library stay unchanged. Other actions in the **⋯** menu include **Check album lyrics**, **Import lyrics…**, **Compare track list…** (see [Compare track lists](Comparing-track-lists)), **Split album…** and **Move to trash…**.

## Compact album tracklists

Album tracklists keep ordinary tracks on one line. A second line shows distinct
performers, composer credits, assigned tags or a file-format exception; the album
artist is not repeated as a track performer. The line under the album artist shows the
year, track count, known duration and most common stored format. Different formats get
an amber label; ties list all known formats, and incomplete format data is identified as
known files. These labels describe stored metadata, not the stream's bitrate or audio quality.

On mobile, the cover fills the available width, followed by the album title,
album artist, metadata and controls. Desktop keeps the cover alongside this information.

The playing row uses a speaker instead of its number and a subtle background.
On a mouse, hovering or focusing a row reveals Play, track tags, queue and empty
heart controls. A filled favourite heart stays visible. Touch devices always show
actions. Cleanup mode retains upload advice, individual format labels and checkboxes.


A narrow window is shown [at the end of this page](#a-narrow-light-album-window).

## Enlarging covers

Open an album, then click its cover to open a larger view, or focus the cover
and press Enter. Close with **Escape**, the **×**, or a click outside the
image. Covers in grids and lists open their album immediately. The cover in the
player bar opens Now playing.

The viewer contains the full image without cropping. Larger iBroadcast artwork
loads only when you open it; if unavailable, Tagcast falls back to the existing
cover. Playback, the queue and browser history stay unchanged.

## Optional album information

1. Open **Settings → Discovery → Album information**.
2. Enable **Show album information from TheAudioDB**, then save Settings.
3. Open an album. When an English background text is available, **About this album**
   appears beside the tracks with a link to its source. Choose **Read full review**
   for the complete text.

This option is **off by default** and independent of artist biographies and 1001 Albums.

- **Privacy and lookup.** Enabling it does not scan your collection or fetch any text by itself. Visiting an album first checks the local cache, and only missing or expired information is fetched in the background. Only the stored primary album artist and full album title are sent to TheAudioDB, without credentials or track lists. Album controls and playback stay available while text loads or if a lookup fails.
- **Matching.** One exact artist and title match is required. Differences in case and spacing are allowed, while accents, punctuation, numbered volumes and edition or version text are preserved. Uncertain matches are left unresolved, and some albums have no English description. Check the source link, since names alone cannot prove the identity of a release.
- **Edition labels.** Recognised edition suffixes can be omitted in one second lookup when the full title finds nothing. Examples include (Expanded Edition), (Mono Edition), (20th Anniversary Deluxe Edition) and (2011 Remastered Version). The stored title stays unchanged. Unknown subtitles, live and remix distinctions and numbered volumes remain significant, and ambiguous matches stay unresolved.
- **1001 Albums texts take priority**, even when Settings → Discovery → 1001 Albums is off. That setting controls the discovery page and shortcut, not album background texts. Opening an album checks only its own identity against the local reference: a unique exact artist and title match, or an active manual link, can supply its text without any earlier analysis. It does not scan the library, change counts or read or write the full analysis report. Tagcast then shows only that local text, with its Wikipedia attribution and license links, and does not read or request TheAudioDB text for that album. It waits for this local check before choosing a source and never starts a 1001 Albums analysis automatically. Albums without an unambiguous reference text can still use TheAudioDB.
- **Found, but no description.** If the album exists on TheAudioDB but has no English description, Tagcast explains that the album was found and provides its source link. This is different from a missing match. A previous **Mambo!** by Yma Sumac lookup matched the title including its exclamation mark but returned no English background text. Provider content can change.
- **Cache.** Public text is stored in `album-information.sqlite3` in Tagcast's settings folder. Available text is reused for 30 days before checking again when the album is revisited, and missing or ambiguous results are remembered for one day. The cache holds at most 5,000 records / 20 MiB of content, plus SQLite overhead. Turning the option off stops lookups and keeps the cache. A multi-disc album makes one lookup for its displayed identity.
- **If a lookup fails.** Cached text stays visible while refreshing. After a provider failure, **Try again at …** shows when a manual retry becomes available; Tagcast does not retry by itself. Reading the full text adds no history entry. Nothing is written to iBroadcast. This uses the free API and does not add a Premium key.

For edits, see [metadata](Editing-metadata), [Various Artists compilations](Various-Artists), [artwork](Artwork-and-artist-images), [lyrics](Lyrics) or [tags](Tags).

[![So by Peter Gabriel with attributed local album background text.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/440199a359fd2df2fd615e3222fb36afbc13427c/docs/screenshots/2026-11-13-1.9.0/album-background.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/440199a359fd2df2fd615e3222fb36afbc13427c/docs/screenshots/2026-11-13-1.9.0/album-background.png)

*Tagcast 1.9.0, 13 November 2026. The bundled background text retains its Wikipedia contributor attribution and CC BY-SA license link.*

## A narrow Light album window

The cover stacks above the title and actions. The maintainer supplied this complete 840 × 1784-pixel capture; physical image dimensions alone are not a browser viewport measurement.

[![Tagcast 1.7.0 in a narrow Light window: full-width cover above the album details and actions.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/9b47dae9ba917da0bcdfc93b8d6fa52c0c23c900/docs/screenshots/2026-11-11-manual/album-mobile.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/9b47dae9ba917da0bcdfc93b8d6fa52c0c23c900/docs/screenshots/2026-11-11-manual/album-mobile.png)

*1.7.0 maintainer capture, 11 November 2026. Tagcast 1.7.0 in a narrow Light window: full-width cover above the album details and actions.*
