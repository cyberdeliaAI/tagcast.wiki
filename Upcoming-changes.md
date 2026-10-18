# Upcoming changes (unreleased)

[Documentation home](Home)

These changes are available in the [current source code on main](https://github.com/cyberdeliaAI/tagcast),
but **are not included in the published 0.60.0 desktop downloads**. No new release
has been published for them yet. Source builds may still display version 0.60.0
while development continues. The other guide pages describe the published version
and link here where the interface is changing.

## Artist favourites

Open an album artist and click the **heart beside their name**. A filled heart
marks that artist as a favourite and also appears on their card. To find them,
choose **Album artists → Favourite artists** in the filter, or use
**Favourites → Album artists**.

Artist hearts are saved locally per iBroadcast account in
`artist-favourites.json`, in the normal Tagcast settings folder (`~/.tagcast/`
unless `TAGCAST_HOME` overrides it). They survive restarts and are shared by
browsers connecting to the same settings folder. They do not sync to another
computer. If one displayed artist name represents several native artist IDs, the
heart applies to that complete group. Renaming an artist retains their saved ID.

Changing the heart never changes artist, album or track stars, tags or playlists.
It does not write to iBroadcast or add a metadata Change history entry.

## One Favourites page

The sidebar has one **Favourites** shortcut, with three tabs:

| Tab | What it shows | Where it is stored |
|---|---|---|
| **Tracks** | Tracks marked with a favourite heart. | Native iBroadcast track ratings: adding sets 5, removing clears to 0. |
| **Albums** | Albums whose independent local hearts are filled. | Local account-specific album favourites. |
| **Album artists** | Artists whose local hearts are filled. | Local account-specific artist favourites. |

Each tab keeps its own search and position when switching or returning from an
album/artist. Use a mouse or touch; keyboard users can select tabs with Left/Right
or Home/End. Existing track and album favourite addresses still work. The former
separate Album favourites sidebar shortcut moves into this page.

## Artist stars and sorting

Below an album artist's name, **iBroadcast rating** offers 1–5 stars and **Clear**
when rated. These stars are saved to iBroadcast and checked again after writing.
The local favourite heart remains independent. Wait for the saved confirmation;
if the result is uncertain, reload before trying again.

One displayed name can represent several native artist IDs. Different ratings are
identified explicitly; choosing a rating applies to the complete named group.
The control and rating sort use the lowest value in a mixed group, rather than
averaging ratings from that artist's albums.

- **Album artists** and the **Album artists favourites tab** can sort by rating,
  highest or lowest first.
- **Albums**, including an artist's album collection, can sort by album rating
  and **Date uploaded**, newest or oldest first.
- Date uploaded uses the latest known upload among active tracks in the displayed
  album, including all discs of a set. It is not the album's release date.
- Unrated items and unknown upload dates stay at the end in either direction.
  Names break ties. There is no upload-date sort for artists.

Sorting reuses the loaded album summaries; it does not download track details.
Stars remain separate from metadata Change history and Undo.

## Optional artist biographies

1. Open **Settings → Artist biographies**.
2. Enable **Show artist biographies from TheAudioDB**, then save Settings.
3. Open an album artist. If a matching English text is available, expand
   **About this artist** to read it and follow the source link.

This option is **off by default**. Enabling it alone does not scan the library or
fetch biographies. Visiting an artist reads the local cache first; missing or
outdated text is fetched in the background while the albums remain usable.
Only that artist's name is sent to TheAudioDB. No account credentials or track
lists are sent, and no iBroadcast metadata is changed.

Public English text is held separately in `artist-biographies.sqlite3` in the
Tagcast settings folder. Available texts are reused for 30 days before checking
again; missing or ambiguous matches are remembered for one day. Existing cached
text stays available during a refresh. The cache is limited to 5,000 records and
20 MiB of stored content, plus SQLite overhead. Turning the feature off stops
future lookups and keeps the existing cache.

After a temporary provider failure, **Try again at …** shows when another attempt
is available. The button becomes usable at that time without fetching automatically;
click it to retry. Cached text stays visible and the biography stays open during
the retry. Artists without a stored name are not looked up using the **Unknown
artist** display placeholder; the page explains that a name is needed.

Exact artist names are matched; ambiguous results are left unresolved. A
same-name result can still describe a different artist, so check the attribution
link. Text may be missing or outdated. The feature uses TheAudioDB's free API;
there is no bundled Premium key or Last.fm sign-in. Additional languages remain
outside this update.

## Settings and Help

**Export changes** moves from the top bar to **Settings → Change history**. It
downloads the same browser-local JSON history and is disabled when there are no
entries. Exporting does not submit Settings or change iBroadcast. The export
action in Change history remains available.

In the Electron app, **Help → Tagcast Help** opens this Wiki. That menu change
will be included when the next desktop app is built; an existing 0.60.0 download
keeps its original menu.

## Appearance refinements

- A speaker cabinet icon opens **Sound**, distinguishing it from the native
  player's volume icon. The native player panel follows the palette where the
  browser supports it, while keeping its standard controls.
- The playing track has a quiet background and a left accent stripe, rounded on
  the left and straight on the right. The `#` heading aligns with the centre of
  the number/play/speaker control, including double-digit track numbers.
- Breadcrumbs use consistent spacing around every `/`.
- Artist hearts use the shared SVG design. Artist biographies and **About this
  album** use a wider, limited reading measure instead of filling the full page.

See [artist profile implementation notes](https://github.com/cyberdeliaAI/tagcast/blob/main/docs/artist-profiles.md)
for local storage, API validation and testing details.
