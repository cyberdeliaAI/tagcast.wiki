# Browsing and discovery

[Documentation home](Home)

> **Upcoming version:** [artist favourites, biographies, album information and new rating/date sorts](Upcoming-changes),
> plus [combined filter/sort menus with hidden empty filters](Upcoming-changes#combined-browse-menus),
> are available in the development source, outside the published 0.60.0 downloads.

Tagcast starts on **Album artists**. Choose an artist to see their albums, or use **Albums** to browse the whole collection. Search, filter, sort, and switch between covers and a compact list. Choose **24, 50, 100 or 200 items per page**; Tracks and Favourites offer 50, 100 or 200.

| Page | What you can do |
|---|---|
| **Album artists** | Search artists, see their photos and album counts, or filter those without an image. Sort by name or choose **Random** for a shuffled list; its order stays the same while searching, paging and going Back. Choose a name sort and then Random again to reshuffle. Open an artist's albums and select several of their albums to edit together. |
| **Track artists / Composers** | Find albums featuring a performer or composer, with album and track counts. Stored iBroadcast artist IDs determine membership. |
| **Genres** | Browse main and additional genres. Click a genre on an album to open the same group. Combined labels such as `Pop;Rock` stay as stored until you choose to split them in the editor or reviewed cleanup. |
| **Tags** | Browse custom iBroadcast labels, including empty tags. Manage assignments on albums or individual tracks, or create, rename and delete labels after review. |
| **Release year** | Browse albums by track year, falling back to album year. Tracks without either appear under **Unknown year**. |
| **Decades** | Choose a period such as **1980s** for a random selection of albums. **Surprise me again** gives you another selection; use the page-size control to choose how many to show. |
| **Tracks** | Search every track by title, artist, album or composer. Case and accents do not matter: `bjork` finds Björk. Searches return at most 1,000 results. Open a result's album or play from that track. |

Track artist, composer, genre and year cards open **matching albums**, rather than a separate track list. One matching active track is enough to include an album. Multi-disc sets stay together and count as one album in these cards. Decades use the same year fallback and omit tracks with unknown years.

Album filters help you find missing years, genres, covers or composers; combined genres; artists without an image; albums with only 1–2 tracks; gaps in track numbering; repeated track numbers; and named editions. **Next album** lets you work through a filtered collection.

Browser **Back** and **Forward** restore the page you came from, including its search, filters and page. Back also preserves a decade's random selection. Collection and artist totals emphasize albums, with track counts below, using existing summaries. On a narrow screen, the hamburger menu keeps navigation, connection controls and source settings accessible.

In **Settings → Sidebar → Choose shortcuts and order**, hide optional shortcuts or
move items up and down. These changes apply immediately and are remembered in this
browser. **Album artists**, **Albums**, **Change history**, Settings and connection
controls remain available. **Restore default sidebar** resets the layout. Hiding a
shortcut does not disable its feature; Recently played and 1001 Albums still require
their separate opt-in settings.

The **Theme** button opens one menu with **Appearance** (Auto, Light or Dark) and **Colour**: **Forest** (the original green), **Ocean**, **Warm** and **iBroadcast inspired**. Colour and light/dark appearance are independent and remembered in this browser. The palette also applies to the sidebar, player and fullscreen Now playing. Switching colours keeps playback running and makes no library requests.

The sidebar header shows **Tagcast.**, with a dot in the palette's accent colour.
**Metadata editor & player** sits directly below the name, alongside the icon.
The version appears in one muted colour beside **Settings** in the footer,
with a compact original Powered by iBroadcast logo on the right.
The account status uses regular text weight.
**Reload library** and **Disconnect** share a row. Album artists uses a microphone,
Genres a label and Tags a hash icon. Album favourites uses a disc with a heart,
distinct from the heart for track favourites.

The cassette-in-sleeve sidebar icon follows the chosen colour palette. The standalone
app icon uses the primary blue and cream design.

## Album pages

Album pages keep the cover aligned with the title and group genres and tags in one
compact row. Click the release year to browse that year in your collection.
**+ Tag** opens tag management; partial and archived assignments remain
visible. Unset hearts/stars stay neutral, and **Clear** appears only when rated.
Use **⋯ → Move to trash…** for the existing track selection and review.
The clickable breadcrumb follows where you opened the album, such as
**Workspace / Tags / Emusic / album**. Return to that context with its filters,
order, page and scroll position; direct album links fall back to **Albums**.

## Compact album tracklists

Ordinary tracks stay on one line. Extra performer or composer credits, tags and format differences appear only when present. The album artist is not repeated. On mobile, the cover fills the available width above the title and details.

## Enlarging covers

Open an album, then double-click its cover to open a lightbox, or focus the cover
button and press Enter. Close with **Escape**, the **×**, or a click outside the
image view. Covers in grids and lists open their album immediately. The compact
player's cover opens Now playing immediately.

Album cards and list rows have a small **Play** button beside the compact **+**
menu. Play starts the complete album/set and replaces the queue without opening
another page. The + menu keeps its queue actions. **Play random album** remains
available in All albums and discovery groups; cleanup filters and manual album
selections hide it.

The viewer contains the full image without cropping. Larger iBroadcast artwork
loads only when you open it; if unavailable, Tagcast falls back to the existing
cover. Playback, the queue and browser history stay unchanged.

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
