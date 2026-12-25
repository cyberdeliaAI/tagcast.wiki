# Artist pages and biographies

<a id="artist-profiles-and-biographies"></a>

[Home](Home) › [Managing your collection](Home#managing-your-collection)

Open an album artist to browse their albums using the usual search, filters, sort and paging. The breadcrumb/Back returns to the collection you came from.

- Use the **heart** for an account-specific favourite saved locally in Tagcast; use **iBroadcast rating** stars for that artist's rating in iBroadcast. See [ratings and favourites](Ratings-and-favourites).
- Hover/focus the artist photo to choose **Change image** or **Add image**. It changes the image throughout iBroadcast after a separate comparison/save; see [artwork](Artwork-and-artist-images).
- Select albums to edit shared fields within this artist, or review complete albums for trash. Editing still uses [metadata review](Editing-metadata); trash has a [separate confirmation](Trash-and-duplicates).
- Optional biographies are described below. They do not replace album browsing or start collection-wide lookups.

[![Pet Shop Boys' artist page with About this artist expanded and TheAudioDB identified as the source.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/artist-biography.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/artist-biography.png)

*Tagcast 1.7.0 guide capture, 11 November 2026. Pet Shop Boys' artist page with About this artist expanded and TheAudioDB identified as the source.*

## Appears on

Below an artist's own albums, **Appears on** lists albums by others on which the artist is credited as a performer, such as compilations. Open or play them like any other album. **Select** and **Edit albums…** apply only to the artist's own albums.

## Similar in your library

Open the **Similar** tab on an artist page to find up to six albums by related artists already in your loaded iBroadcast library. Open, Play and Queue use the normal album controls; discovery itself changes neither playback nor metadata. A suggested album's breadcrumb reads **Discover from [artist]**, and Back restores the artist page and completed suggestions.

Choose **ListenBrainz**, **Last.fm** or **Local genres** under **Settings → Discovery → Similar music**. ListenBrainz is the default when no choice is saved.

- **ListenBrainz** uses a MusicBrainz artist match to find related artists. It needs no account or API key. If Tagcast cannot identify the artist or get usable results, it shows local genre suggestions.
- **Last.fm** uses the source and API key you configure under **Settings → Sources & keys**. A successful lookup without library matches falls back to local genres. Missing keys and provider errors are shown.
- **Local genres** uses the genre labels in your loaded library.

Only opening the tab or choosing **Refresh suggestions** starts a lookup. The source label identifies the results and the provider credit appears below the cards. See the [technical discovery guide](https://github.com/cyberdeliaAI/tagcast/blob/v1.9.8/docs/discover.md) for matching and privacy details.

## Optional artist biographies

1. Open **Settings → Discovery → Artist biographies**.
2. Enable **Show artist biographies from TheAudioDB**, then save Settings.
3. Open an album artist. If a matching English text is available, expand
   **About this artist** to read it and follow the source link.

This option is **off by default**.

- **Privacy.** Enabling it alone does not scan the library or fetch biographies. Only the visited artist's name is sent to TheAudioDB. No account credentials or track lists are sent, and no iBroadcast metadata is changed.
- **Lookup.** Visiting an artist reads the local cache first. Missing or outdated text is fetched in the background while the albums remain usable.
- **Cache.** Public English text is held separately in `artist-biographies.sqlite3` in the Tagcast settings folder. Available texts are reused for 30 days before checking again, and missing or ambiguous matches are remembered for one day. Existing cached text stays available during a refresh. The cache is limited to 5,000 records and 20 MiB of stored content, plus SQLite overhead. Turning the feature off stops future lookups and keeps the existing cache.
- **If a lookup fails.** After a temporary provider failure, **Try again at …** shows when another attempt is available. The button becomes usable at that time without fetching automatically; click it to retry. Cached text stays visible and the biography stays open during the retry.
- **Unnamed artists.** Artists without a stored name are not looked up using the **Unknown artist** display placeholder. The page explains that a name is needed.
- **Accuracy.** Exact artist names are matched, and ambiguous results are left unresolved. A same-name result can still describe a different artist, so check the attribution link. Text may be missing or outdated.
- **Source.** The feature uses TheAudioDB's free API and provides English text. There is no bundled Premium key or Last.fm sign-in.
