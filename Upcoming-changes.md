# Upcoming changes (unreleased)

[Documentation home](Home)

The previously listed features were released in **[Tagcast 0.70.0](https://github.com/cyberdeliaAI/tagcast/releases/tag/v0.70.0)**.
Current instructions for that release have moved to the relevant guide pages;
the links below preserve earlier bookmarks.

## Subtle activity feedback

Reviewed actions now show a small moving bar beside their status text while
working. It is deliberately smaller than the library-loading banner. This includes
selected-album trash, Cleanup and duplicate-copy processing, metadata and artwork
saves, tag operations, CSV playlist import, and playlist/folder saves.

Album trash distinguishes checking/moving a batch from verifying its result.
**Stop after current request** remains available; the indicator stays active while
the current request and its read-back finish. After a metadata or image dialog
closes, **Checking saves…** shows the same activity cue until background read-back
finishes. Finished/error messages stay readable with the animation stopped.

No percentage is invented and no extra requests or polling are introduced. Reduced
motion preferences use a still indicator. Review, stop/resume, partial-result
handling, playback and the queue keep their existing behavior.

This is available in current source/test builds, not the published 0.70.0 downloads.

## Choose online sources

In **Settings → Online sources & keys**, select the providers used for metadata
and image suggestions. All are selected by default. For example, uncheck **Deezer**
and **Apple Music / iTunes**, then choose **Save**. Check them again and save to
restore them. Choices are remembered locally across restarts and browsers using
the same Tagcast settings folder.

Disabled sources are skipped for automatic lookups, manual Search and image
suggestions. Turning off automatic lookup alone still allows manual searches;
turning off a source excludes it from both. Sources requiring keys still need a
key even when selected. Disabling a source keeps its saved or environment key;
**Remove** remains a separate action. Late answers from earlier searches are
ignored after source preferences change; an open editor can use **Search** to
refresh without changing its draft, playback or queue.

The separate **Artist biographies** and **Album information** switches control
TheAudioDB background texts. Source switches apply to suggestions. No music
metadata is changed. This is available in current source/test builds, not the
published 0.70.0 downloads.

<a id="clear-album-artist-search"></a>
## Clear search fields

Search fields show an **×** button at their right edge while text is entered.
This includes Albums, Album artists, browse groups, all three Favourites views,
Tracks, Recently played, Playlists, 1001 Albums and the search fields in dialogs
(tags, Cleanup, manual album links, CSV track matching, playlist destinations and
folders, and online source searches).

Choose **Clear search**, or Tab to it and press Enter or Space. It clears only
that search text and returns focus to the field. Live searches show the first
results page again; the current filters, sort order and page size stay selected.
Where a dialog has an explicit **Search** or **Find** button, clearing only edits
the query: press Search/Find to refresh those results. Existing choices and drafts
stay intact. Metadata editing fields are separate from these search queries.

The button disappears when the field is empty or unavailable and follows restored
Back/Forward search state. Playback and the queue stay intact. Clearing makes no
metadata writes; live searches reuse their usual local filtering or bounded search
request. This is available in current source/test builds, not the published 0.70.0
downloads.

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
This is in current source/test builds, not the published 0.70.0 downloads.

## Playlist playback marker

The current source/test builds mark the playing track in playlist lists with the
same quiet background, left accent stripe and speaker icon as album tracks. The
playlist position becomes Play on hover or keyboard focus, and the speaker while
playing. The marker follows track changes, pause, resume and stopping, including
when returning to a playlist during playback or browsing a large playlist page.
Numbering remains the position in the playlist, not the track number on its album.

This uses the existing player and loaded row IDs, without extra library requests,
metadata writes or replacing the queue when opening a list. The change is not
included in the published 0.70.0 downloads.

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
