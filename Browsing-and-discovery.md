# Browsing and discovery

[Home](Home) › [Managing your collection](Home#managing-your-collection)

Tagcast starts on **Artists**. Choose an artist to see their albums, or use **Albums** to browse the whole collection. Search, filter, sort, and switch between covers and a compact list.

[Pages](#pages-you-can-browse) · [Search everything](#search-everything) · [Search, filter and sort](#search-filter-and-sort) · [Continuous scroll](#continuous-scroll) · [Random order](#random-order-and-random-playback) · [Upload folders](#upload-folders-and-date-uploaded) · [Library refresh](#cached-browsing-and-library-refresh) · [Related pages](#related-pages)

## Pages you can browse

**Artists** and **Browse** in the sidebar each hold several pages as tabs.

| Page | What you can do |
|---|---|
| **Artists → Album artists** | Search artists, see their photos and album counts, or filter those without an image. Sort by name or rating, or choose **Random** for a shuffled list; its order stays the same while searching, paging and going Back. Click Random again to reshuffle. Open an artist to see their [artist page](Artist-profiles). |
| **Artists → Track artists / Composers** | Find albums featuring a performer or composer, with album and track counts. Stored iBroadcast artist IDs determine membership. |
| **Browse → Genres** | Browse main and additional genres. Click a genre on an album to open the same group. Combined labels such as `Pop;Rock` stay as stored until you choose to split them in the editor or in reviewed cleanup. |
| **Browse → Tags** | Browse custom iBroadcast labels, including empty tags. Manage assignments on albums or individual tracks, or create, rename and delete labels after review. See [Tags](Tags). |
| **Browse → Years** | Browse albums by track year, falling back to album year. The years are grouped by decade. Tracks without either appear under **Unknown year**. |
| **Browse → Years → Explore the 1980s →** | A random selection of albums from that decade. **Surprise me again ↻** gives you another selection. |
| **Browse → Compilations** | Browse the albums credited to Various Artists. |
| **Browse → Latest uploads** | Albums grouped by the day of their most recent upload, newest first. |
| **Browse → Upload folders / Date uploaded** | Find albums by their original upload path or upload day. See [below](#upload-folders-and-date-uploaded). |
| **Health / Overview** | What is missing, and your collection in numbers. See [Health and Overview](Overview-and-metadata-health). |
| **Tracks** | Search every track by title, artist, album or composer. Case and accents do not matter: `bjork` finds Björk. With an empty search you see **Recently added tracks**. Above the results of a search, **Play** and **Shuffle** play them across all pages. Searches return at most 1,000 results. |

To give a tab its own place in the sidebar, use **Settings → Interface → Sidebar**. **1001 Albums** joins the Browse tabs when you [switch it on](1001-Albums).

Track artist, composer, genre and year cards open **matching albums**, not a separate track list. One matching active track is enough to include an album. Multi-disc sets stay together and count as one album. Decades use the same year fallback and leave out tracks with unknown years.

[![Album artists in Tagcast 1.7.0 with artist photographs, album counts, Random ordering and Continuous scroll.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/8428a6238f6e11f86d7dcdf834f7e51c6dffc10c/docs/screenshots/2026-11-11-interface/album-artists.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/8428a6238f6e11f86d7dcdf834f7e51c6dffc10c/docs/screenshots/2026-11-11-interface/album-artists.png)

*Tagcast 1.7.0, 11 November 2026. Explore album artists.*

<a id="combined-browse-menus"></a>

[![Album artist grid with search, filters and fixed Name, Rating and Random controls.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/440199a359fd2df2fd615e3222fb36afbc13427c/docs/screenshots/2026-11-13-1.9.0/album-artists.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/440199a359fd2df2fd615e3222fb36afbc13427c/docs/screenshots/2026-11-13-1.9.0/album-artists.png)

*Tagcast 1.9.0, 13 November 2026. Album artists with the fixed sort controls below search.*

## Search everything

Press **⌘K** on macOS or **Ctrl+K** on Windows and Linux, type at least two characters and press Enter. The first page shows the best result, a few songs and matching albums. Open the **Artists**, **Albums** or **Songs** tab, or choose **Show all**, to go through every match. Case and accents do not matter.

## Search, filter and sort

Use the page that matches what you know: **Albums** searches album titles, artists and genres; **Artists** searches artists; **Tracks** searches song metadata across the library. Track results are capped at 1,000 and are not a full-library export.

**Sorting.** Albums and Artists have sort buttons below the search box, and Albums has an index to jump to a letter or decade. See [Workspace controls](Workspace-controls#fixed-sort-buttons). Sorting changes only what you see; it never reorders your saved music metadata. Supported sort choices are remembered separately in this browser or desktop profile.

**Filters.** Under **Albums → Filters**, choose **Missing year**, **Missing genre**, **Artist without image**, **Missing cover**, **Combined genres**, **Missing composer**, **1–2 tracks**, **Possibly incomplete**, **Duplicate tracks** or **Named editions**. **Possibly incomplete** detects gaps in stored numbering; it does not prove missing audio. **Next album** in the editor follows the filtered collection.

- Filters with no matching artists or albums are left out. Counts reuse the loaded artist groups or merged albums within the current album artist, before text search, and opening the menu does not download tracks. **All album artists** and **All albums** are always available.
- If a selected filter becomes empty after a library change, it stays active until you choose another one.
- The menu works with mouse, touch or keyboard: open it with Enter, Space or an arrow key, move with Up/Down and Home/End, choose with Enter or Space. Escape dismisses it and returns focus to its button. Clicking the Filters button again or outside also closes it. Opening or closing it never changes playback or adds a browser history entry.

[![The album Filter and sort disclosure with metadata-health filters and the album shelf behind it.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/album-filters.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/album-filters.png)

*Tagcast 1.7.0 guide capture, 11 November 2026. This earlier layout combined sorting and filters in one menu; Tagcast 1.8.0 moved the sort choices to buttons below the search box.*

**Search stays in place.** Search and filter bars stay reachable while you scroll the supported listings, and changing pages returns you to the listing controls. Browser **Back** and **Forward** restore the page you came from, including its search, filters and page, and a decade's random selection. On a narrow screen the hamburger menu keeps navigation, connection controls and source settings reachable. In narrow windows the **Tracks** table scrolls horizontally: press Tab to focus **Track search results**, then Left or Right to scroll.

<a id="clear-search-fields"></a>

**Clear a search.** A search field shows an **×** button while it contains text. This covers Albums, Album artists, browse groups, the Favourites views, Tracks, Recently played, Playlists, 1001 Albums and the search fields in dialogs (tags, Cleanup, manual album links, CSV track matching, playlist destinations and folders, and online source searches). **Clear search** (or Tab to it, then Enter or Space) clears only that text and returns focus to the field. Filters, sort order and page size stay selected. Where a dialog has an explicit **Search** or **Find** button, clearing only edits the query; press the button to refresh the results. Clearing never changes playback, the queue or metadata.

[![Album list with compact queue actions, filtering and sort controls.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/440199a359fd2df2fd615e3222fb36afbc13427c/docs/screenshots/2026-11-13-1.9.0/albums-list.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/440199a359fd2df2fd615e3222fb36afbc13427c/docs/screenshots/2026-11-13-1.9.0/albums-list.png)

*Tagcast 1.9.0, 13 November 2026. Albums in list view. Sorting, filtering and continuous browsing use the loaded library.*

## Continuous scroll

**Settings → Interface → Long lists** sets how many items a page shows: **24**, **50**, **100** or **200 per page**, or **Continuous scroll**. The choice applies to Albums, Artists, Browse, Favourites, Recently played and 1001 Albums. A list that does not offer your choice uses the closest one.

Continuous scroll works for **Albums**, **Artists**, favourite albums and the groups under Browse. Decades keep their bounded random sample. Favourite artists and tracks, Recently played and 1001 Albums use their largest page. **Tracks** has its own choice of 50, 100 or 200 per page above the list.

- More results appear near the bottom. **Show more** is an explicit keyboard alternative.
- Tagcast keeps nearby results rendered and reserves the space of distant ones, so the page still scrolls normally.
- Search, filtering and ordering reset the revealed results. Back and Forward restore the revealed results and your scroll position after you visit an album.
- The choice is remembered in this browser or desktop profile. Choosing a number returns to pages.
- While selecting on Albums, **Select loaded albums** selects the results revealed so far, including cards outside the rendered window. Loading more results does not select them. **Select all N matching** selects every album that matches. Every edit, tag or trash action still needs its usual complete review.

## Random order and random playback

<a id="random-order-without-playback"></a>

**Random** in the fixed sort row below search shuffles the whole matching shelf across all pages. Click it again to reshuffle, even when Random is already active. It keeps your search and filters, starts at the beginning of the reordered results and works with continuous scroll. The order stays the same while you search, filter, page or visit an album and go Back. Reloading or replacing the library starts a fresh order; read-backs after a save keep the remaining albums in place and append new ones. Random order never starts music or changes the queue.

<a id="random-album-playback"></a>

**Play random album** is a different control. It is offered inside a group's album list, for example a genre, year, decade, track artist or composer, but not for upload folders or dates. It chooses one album at random from **all** matching albums across every page (inside a decade it uses the whole decade, not only the displayed sample), plays it in track and disc order and replaces the queue. Each disc set has one chance. When there is another choice, the currently playing album is skipped. Plays follow your play-reporting setting, and starting a random album does not change metadata. Cleanup or edition filters and active album selections hide it. **Shuffle album** on an album page is separate again: it shuffles that one album's tracks.

## Upload folders and Date uploaded

Open **Browse** and choose the **Upload folders** or **Date uploaded** tab. Their separate sidebar shortcuts are **off by default**: open **Settings → Interface → Sidebar** and tick them to add them. The choice applies immediately and is remembered in this browser or profile. **Restore default sidebar** hides them again.

- **Upload folders** lists the full original upload paths stored by iBroadcast. Search the path, sort by name or track count, and open a row. Paths keep their stored case and separators. They are historical labels, not folders Tagcast can open on this computer, and they are separate from playlist folders.
- **Date uploaded** groups tracks by their stored upload day, newest first by default; you can also choose oldest first or most tracks. This date is independent of release year. Missing or invalid dates and missing paths appear under **Unknown**, after the known groups. Dates and times are shown as stored, without assuming a time zone.

Opening a group shows **album cards**. An album qualifies when at least one active track matches the stored folder or day and your search. An album uploaded across several folders or days can appear in each. A multi-disc set counts once, as on Albums, and the card describes the **complete album or set**, not only its matching tracks.

Search accepts track titles, artists, albums and composers within the group. The play button on a card plays the whole album in order, and **+** queues it. Opening a card visits the complete album, and Back restores the group, search, order and page. These pages add no bulk edits, trash actions, uploads or filesystem access. They use only the loaded account library and never inspect local music files. Reload the library to pick up new uploads; older uploads may lack complete upload metadata.

## Cached browsing and library refresh

Ordinary category and page requests, favourites, tags and history restoration use your already loaded library instead of asking iBroadcast for its status on every visit. Browsing therefore continues through a short iBroadcast outage when a valid snapshot is available. This does not make streaming, provider lookups or remote saves work offline.

Use **Reload library** to retrieve changes made elsewhere. Explicit refreshes, fresh checks before remote writes and read-back after successful or uncertain writes remain in place. A pending check is not a confirmation, and a failed check does not turn the cached view into proof of success. Switching or disconnecting an account invalidates cached state that no longer applies. See [save verification](Saving-and-history#read-back-after-an-uncertain-write).

## Related pages

Several topics that used to be sections of this page have their own guides:

| Topic | Where it is now |
|---|---|
| <a id="album-pages"></a><a id="compact-album-tracklists"></a><a id="enlarging-covers"></a>Album pages, tracklists and covers | [Album pages, covers and background information](Album-details) |
| <a id="optional-album-information"></a>Optional album information | [Album details](Album-details#optional-album-information) |
| <a id="optional-artist-biographies"></a>Optional artist biographies | [Artist pages](Artist-profiles#optional-artist-biographies) |
| <a id="overview-and-metadata-health"></a><a id="ibroadcast-service-status"></a>Overview, metadata health and service status | [Overview and metadata health](Overview-and-metadata-health) |
| <a id="playlist-duration-and-image-controls"></a>Playlist duration and image controls | [Playlists](Playlists#playlist-duration-and-image-controls) |
| <a id="appearance-refinements"></a>Appearance, themes and sidebar layout | [Settings and help](Settings-and-help#appearance) |
