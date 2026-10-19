# Upcoming changes (unreleased)

[Documentation home](Home)

The previously listed features were released in **[Tagcast 0.70.0](https://github.com/cyberdeliaAI/tagcast/releases/tag/v0.70.0)**.
Current instructions for that release have moved to the relevant guide pages;
the links below preserve earlier bookmarks.

## Clear album artist search

The Album artists search field has an **×** button at its right edge while text
is entered. Choose it to clear the search immediately and show the first results
page again. The current Show filter, sort order and page size stay selected.
Keyboard users can Tab to **Clear album artist search** and press Enter or Space;
focus returns to the search field so another query can be typed immediately.
The button disappears when the field is empty and follows restored Back/Forward
search state. This local action makes no library requests or metadata writes and
keeps playback and the queue intact.

This is available in current source/test builds, not the published 0.70.0 downloads.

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
