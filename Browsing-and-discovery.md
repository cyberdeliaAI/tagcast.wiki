# Browsing and discovery


**New in 1.8.0:** [Workspace controls and fixed sorting](Workspace-controls). Earlier screenshots below retain their captured version.

[Documentation home](Home)

Tagcast starts on **Album artists**. Choose an artist to see their albums, or use **Albums** to browse the whole collection. Search, filter, sort, and switch between covers and a compact list. Albums and Album artists offer **24, 50, 100 or 200 items per page**; Tracks, Favourites and Recently played offer 50, 100 or 200. 1001 Albums offers 24, 48 or 96.

**Since 1.5.5**, search/filter bars stay reachable while scrolling supported
listings. Changing pages returns to the listing controls rather than leaving the
next page at the bottom. Supported sorting choices are remembered separately in
this browser/desktop profile; they do not reorder your saved music metadata.

| Page | What you can do |
|---|---|
| **Album artists** | Search artists, see their photos and album counts, or filter those without an image. Sort by name or choose **Random** for a shuffled list; its order stays the same while searching, paging and going Back. Click Random again to reshuffle. Open an artist's albums and select several of their albums to edit together. |
| **Track artists / Composers** | Find albums featuring a performer or composer, with album and track counts. Stored iBroadcast artist IDs determine membership. |
| **Genres** | Browse main and additional genres. Click a genre on an album to open the same group. Combined labels such as `Pop;Rock` stay as stored until you choose to split them in the editor or reviewed cleanup. |
| **Tags** | Browse custom iBroadcast labels, including empty tags. Manage assignments on albums or individual tracks, or create, rename and delete labels after review. |
| **Release year** | Browse albums by track year, falling back to album year. Tracks without either appear under **Unknown year**. |
| **Decades** | Choose a period such as **1980s** for a random selection of albums. **Surprise me again** gives you another selection; use the page-size control to choose how many to show. |
| **Overview** | [Collection totals, account settings and Metadata health](#overview-and-metadata-health). This page reads information; editing a setting such as Combine Multi-Disc Album Sets happens in iBroadcast. |
| **Tracks** | Search every track by title, artist, album or composer. Case and accents do not matter: `bjork` finds Björk. Searches return at most 1,000 results. Open a result's album or play from that track. |

[![Tagcast 0.80.0 Genres overview in Forest Light with a search field and cards showing album and track totals](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/2026-10-23/genres-forest-light.jpg)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/2026-10-23/genres-forest-light.jpg)

*0.80.0 sample library: choose a genre card to open matching albums. This Forest Light example also shows the visible keyboard focus on search. Select a screenshot to open the full-size image.*

Track artist, composer, genre and year cards open **matching albums**, rather than a separate track list. One matching active track is enough to include an album. Multi-disc sets stay together and count as one album in these cards. Decades use the same year fallback and omit tracks with unknown years.

Use the page that matches what you know: **Albums** searches album titles/artists/genres; **Album artists** searches artists; **Tracks** searches song metadata across the library. Track results are capped at 1,000 and are not a full-library export.

In **Albums → Filters**, choose **Missing year**, **Missing genre**, **Artist without image**, **Missing cover**, **Combined genres**, **Missing composer**, **1–2 tracks**, **Possibly incomplete**, **Duplicate tracks** or **Named editions**. **Possibly incomplete** detects gaps in stored numbering; it does not prove missing audio. **Next album** in the editor follows the filtered collection.

Browser **Back** and **Forward** restore the page you came from, including its search, filters and page. Back also preserves a decade's random selection. Collection and artist totals emphasize albums, with track counts below, using existing summaries. On a narrow screen, the hamburger menu keeps navigation, connection controls and source settings accessible.

For appearance and shortcut order, see [Settings and help](Settings-and-help#appearance). The version is shown beside **Settings** at the bottom of the sidebar.

In narrow windows, the **Tracks** search table scrolls horizontally so titles and
controls remain readable. Use Tab to focus **Track search results**, then Left/Right
to scroll; focusing a row control brings it into view. Wider windows do not add
this extra Tab stop. Search, filtering and pagination keep their existing behaviour.

**Since 1.0.0:** the [album-merge walkthrough](Merge-albums) shows page-wide selection and combining fragments into an existing album after review.

[![Album artists in Tagcast 1.7.0 with artist photographs, album counts, Random ordering and Continuous scroll.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/8428a6238f6e11f86d7dcdf834f7e51c6dffc10c/docs/screenshots/2026-11-11-interface/album-artists.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/8428a6238f6e11f86d7dcdf834f7e51c6dffc10c/docs/screenshots/2026-11-11-interface/album-artists.png)

*Tagcast 1.7.0, 11 November 2026. Explore album artists.*

[![Tagcast 1.7.0 album grid with Continuous scroll, Random order and album selection controls.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/8428a6238f6e11f86d7dcdf834f7e51c6dffc10c/docs/screenshots/2026-11-11-interface/albums-continuous-random.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/8428a6238f6e11f86d7dcdf834f7e51c6dffc10c/docs/screenshots/2026-11-11-interface/albums-continuous-random.png)

*Tagcast 1.7.0, 11 November 2026. Browse your albums.*

[![The album Filter and sort disclosure with metadata-health filters and the album shelf behind it.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/album-filters.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/album-filters.png)

*Tagcast 1.7.0 guide capture, 11 November 2026. The album Filter and sort disclosure with metadata-health filters and the album shelf behind it.*

## Continuous scroll

**New in 1.7.0.** In the page-size selector, choose **Continuous scroll** instead of
a numeric page size. It is available for **Album artists**, **Albums**, favourite
albums and the supported category/group album shelves, including tags, genres,
track artists, composers, years and upload folders/dates. Decades keep their
bounded random sample; Tracks, favourite artists/tracks and Recently played retain
their existing pagination.

More results appear near the bottom. **Show more** provides an explicit keyboard
alternative. Tagcast keeps nearby result chunks rendered while preserving the
space of distant chunks; the main document still scrolls normally. Search,
filtering and ordering reset the revealed results. Back/Forward restores the
revealed scope and scroll position after visiting an album. Mode choices are
remembered locally for the supported listings; choosing a number returns to
pagination.

On Albums, **Select loaded albums** selects the revealed results, including cards
currently outside the rendered window. It does not select every matching album,
and loading more results does not automatically select them. Every edit, tag or
trash action still requires its usual complete review.

## Random order without playback

**New in 1.7.0:** choose **Random order** beside the album results to shuffle the
complete matching shelf across all pages. Choose it again to reshuffle, including
when the random sort is already active. It preserves search and filters, starts
at the beginning of the reordered results and works with continuous scroll.

The existing **Filter and sort → Random album order** choice remains available.
Browsing in random order never starts music or changes the queue. **Play random
album** chooses and plays one album; **Shuffle album** shuffles that album's tracks.
These are separate controls.

## Cached browsing and library refresh

**Since 1.7.0**, ordinary category/page requests, favourites, tags and history
restoration use the valid, already loaded account library rather than asking
iBroadcast for status on every visit. This lets browsing continue through a
temporary upstream outage when a valid snapshot is available. It does not make
streaming, provider lookups or remote saves work offline.

Use **Reload library** to retrieve changes made elsewhere. Explicit refresh,
fresh checks before remote writes and read-back after successful or uncertain
writes remain in place. A pending check is not confirmation; a failed check does
not turn the cached view into proof of success. Switching or disconnecting an
account invalidates inappropriate cached state. See [save verification](Saving-and-history#read-back-after-an-uncertain-write).

## Upload folders and Date uploaded

**Availability:** included since 1.0.0. These shortcuts remain hidden until enabled
in Settings.

Both shortcuts are **off by default**. Open **Settings → Interface → Sidebar**
and tick **Upload folders** and/or **Date uploaded**. This applies immediately and
is remembered in this browser/profile. Restore default sidebar hides them again.

- **Upload folders** lists the full original upload paths stored by iBroadcast.
  Search the path, sort by name or track count, and open a row. Paths retain their
  stored case and separators. They are historical labels, not folders Tagcast can
  open on this computer, and are separate from playlist folders.
- **Date uploaded** groups tracks by their stored upload day, newest first by
  default. You can choose oldest first or most tracks instead. This date is
  independent of release year. Missing or invalid dates and missing paths appear
  under **Unknown**, after known groups. Dates/times are shown as stored without
  assuming a time zone or inventing missing clock precision.

Opening a group shows **album cards**. An album qualifies
when at least one active track matches the stored folder/day and current search.
If an album was uploaded across several folders or days, it can appear in each.
A displayed multi-disc set is counted once, using the same grouping as Albums.
The card describes the **complete album/set**, not just its matching upload tracks.

Search accepts track titles, artists, albums and composers within the upload group.
Album sorting and 24/50/100/200 cards per page reuse the existing album controls.
**▶** plays the whole album in order; **+ ▾** queues the whole album. Opening a card
visits its complete album; Back restores the group, search, order and page.
Browsing alone changes neither playback nor metadata. These pages do not add
bulk edits, trash actions, uploads or filesystem access.

Browsing uses only the already loaded account library. It does not request another
library download or inspect local music files. Reload the library explicitly to
pick up new uploads; older uploads may not contain complete upload metadata.

## Album pages

See [Album pages](Album-details#album-pages).

## Compact album tracklists

See [Compact album tracklists](Album-details#compact-album-tracklists).

## Enlarging covers

See [Enlarging covers](Album-details#enlarging-covers).

## Random album playback

**Play random album** is available on Albums, an album artist’s collection, and
the album lists within Genres, Release year, Decades, Track artists and Composers.

The button respects the current artist, search and filters and chooses from all
matching albums across every page. Within a decade it uses the whole matching
decade, not just the displayed random sample. It plays the complete album in track
and disc order and replaces the queue. Disc sets have one chance each. When there
is another choice, the currently playing album is skipped. Plays follow your
optional play-reporting setting; starting a random album does not change metadata.

Cleanup/edition filters and active album selections hide random playback.

**Since 0.85.0:** Albums also offers a stable **Random album order** sort, and the shared menu places Sort/Show side by side on desktop. Random browsing changes the displayed order without starting playback. See [the detailed instructions](Upcoming-changes#random-album-order-and-a-shorter-browse-menu).

## Combined browse menus

**Album artists** and **Albums** each have a **Filter and sort** menu. The button shows the current filter and sorting order.
Inside, **Sort** and **Show** are independent choices, each with a checkmark:
changing the order keeps the filter, and changing the filter keeps the order.
Search, page-size and grid/list controls remain separate.

Show filters with no matching artists/albums are omitted. Counts reuse the loaded
artist groups or merged albums within the current album artist, before text search;
opening the menu does not download tracks. **All album artists** / **All albums**
always remains available. If a previously selected filter becomes empty after a
library change, it stays active until you choose another filter.

Use a mouse/touch, or open with Enter/Space or an arrow key. Up/Down and Home/End
move through the menu; Enter/Space chooses an option. Escape, the close button or
an outside click dismisses it. A long menu scrolls on mobile. Choosing an option
returns focus to the button; opening or closing never changes playback or adds
a browser history entry. Back restores the filter and sort together.

## Optional artist biographies

See [Optional artist biographies](Artist-profiles#optional-artist-biographies).

## Optional album information

See [Optional album information](Album-details#optional-album-information).

## Appearance refinements

For themes, Light/Dark/Auto appearance and sidebar layout, see [appearance settings](Settings-and-help#appearance). The playing-row speaker and highlight identify the current track; hovering/focusing rows reveals available actions without starting them.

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
request.

## Playlist duration and image controls

See [Playlist duration and image controls](Playlists#playlist-duration-and-image-controls).

## Overview and Metadata health

**Overview** shows library totals, collection size, playing time, formats, uploads per year and iBroadcast's existing play counts. **Metadata health** links to albums with missing metadata/artwork and to [reviewed Cleanup](Metadata-cleanup). Account and iBroadcast settings appear here too.

Overview uses iBroadcast's album totals, while the sidebar/browser counts grouped displayed albums. [Multi-disc grouping](Saving-and-history#combine-multi-disc-album-sets) explains why those counts can differ. Overview does not start a Cleanup or modify metadata by itself.

For failed loads or confusing results, see [Troubleshooting](Troubleshooting).


#[![Overview totals, service status and metadata health; the maintainer's existing redaction of account details is preserved unchanged.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/overview-redacted.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/overview-redacted.png)

*Tagcast 1.7.0 guide capture, 11 November 2026. Overview totals, service status and metadata health; the maintainer's existing redaction of account details is preserved unchanged.*

## iBroadcast Service Status

Overview includes public status for **Streaming**, **API Server**, **Play Queue**, **Artwork** and **Library Generation**, using the [official status feed](https://status.ibroadcast.com/status.json). Operational, Degraded performance, Service disruption and Unknown states have readable labels alongside their colour indicators. Open the service details to see individual statuses and any reported issues.

The panel refreshes about every five minutes while Overview is visible. It shows the last successful retrieval, the provider report time when available, and stale/unavailable information. Missing or stale information is never shown as confirmed current Operational status. A failed status check does not itself mean iBroadcast is down.

If the standalone app always reports unavailable in 0.85.0, upgrade to [0.85.1](https://github.com/cyberdeliaAI/tagcast/releases/tag/v0.85.1). That update fixes the status check’s HTTPS certificate configuration; no preference or account reset is needed.

This is global service health, separate from your account connection or an individual track. It needs no account credentials and does not start a library reload, queue operation or playback request. Use the **Official status page** link for the provider's own report.
