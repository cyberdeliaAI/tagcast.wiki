# Workspace controls

<a id="workspace-navigation-sorting-and-side-panel"></a>

[Home](Home) › [Managing your collection](Home#managing-your-collection)

The workspace has three controls that shape how you browse and listen: a collapsible sidebar, sort buttons above your albums and artists, and one side panel for the queue and the details of the current track.

[Sidebar](#navigation) · [Sort buttons](#fixed-sort-buttons) · [Playlist and Details panel](#one-playlist--details-side-panel)

## Navigation

The sidebar button in the desktop header hides or shows the left navigation. Navigation starts open, and Tagcast remembers your choice for this browser address or Electron profile.

- The button stays outside the hidden sidebar, so **Settings** and the connection controls remain reachable when you reopen it.
- Opening Playlist or Details never collapses the navigation, and collapsing it never changes the page or playback.
- Narrow windows keep the mobile menu. Resizing between the two layouts never leaves the mobile navigation hidden by a desktop preference.
- **Settings → Interface** still controls which optional shortcuts appear and in which order. That is separate from collapsing the whole sidebar. Required shortcuts, source permission gates and **Restore defaults** are unchanged.

## Fixed sort buttons

**Albums** and **Album artists** have a row of sort buttons below the search controls. The row stays in the sticky toolbar while you scroll. Very short windows fall back to normal scrolling. Changing the album sort returns to the first results, including in Continuous scroll. While albums are selected, their actions stay below the sort controls.

**Albums** offers **Artist**, **Title**, **Year**, **Added**, **Rating** and **Random**. For the first five, click a button to select it, and click it again to reverse the direction. The pressed state and its arrow show the current order.

| Button | Starts with |
|---|---|
| Artist, Title | A–Z |
| Year, Added | Newest first |
| Rating | Highest first |

Unknown dates and unrated albums keep their usual ordering rules. **Added** is the upload date stored by iBroadcast, not a Tagcast import date.

**Random** shuffles the whole album shelf. Click it again to reshuffle. While it is active, a shuffle icon replaces the direction arrow, in both Albums and Album artists. Random keeps your artist scope, search, filters and selection, and it never starts playback or changes the queue. The Albums page has no separate **Play random album** button; each album keeps its own **Play** action. Inside a group such as a genre, year or decade, the separate [random album playback](Browsing-and-discovery#random-album-playback) is unchanged.

**Filters** is a compact single-column menu. Close it with its button, a click outside or **Escape**; Escape returns the keyboard focus to the button. Changing the order keeps the filter and your selection.

## One Playlist / Details side panel

The panel button at the far right of the header, after **Live**, opens one side panel with two tabs: **Playlist** and **Details**. Use the arrow keys, **Home** and **End** to switch tabs, and **Escape** to close it.

**Playlist** shows Tagcast's current local play queue, with the usual row actions and **Save as playlist**. It is separate from the native Playlists page. The full [Now playing](Now-playing) page shares the same queue and audio. **Devices** sits beside the **Play queue** heading, including when the queue is empty. It keeps its opt-in setting and permission checks, and opening it never connects a device or starts playback. The header has no separate Devices button.

**Details** shows read-only **Album** and **Track** sections for the track that is currently queued and its original native album. It follows playback, not browsing: opening another album does not change it. Pausing keeps the current track. An empty or cleared queue shows a hint instead.

- Details shows what Tagcast already has loaded: artist credits, disc and track numbers, genres, tags and native ratings. Mixed disc ratings are distinguished from unrated albums, and a confirmed zero shows as **Not rated**. Unknown values are left out.
- Album duration and file size appear only when every loaded track has a known value. A partly loaded queue, including repeated tracks, never claims complete-album totals.
- **Last upload** means the latest track upload, not the date the album was created. Dates follow your interface language and do not invent a time zone.
- Library size, play count and stored ReplayGain values are shown for information. ReplayGain is not applied to playback. No bit depth or sample rate is guessed from a format label, and no audio is downloaded to inspect it.
- Opening Details never starts a provider lookup, a metadata fetch or a write.

After a restart, Details works from the restored queue without opening the album first. It keeps only limited, temporary data for the queued tracks and does not store it with the playback state or send it to queue synchronisation. Replacing the library or session clears it, and the panel never shows old details from another account.

Details is not another editor, player, library cache or account session.

[Home](Home) · [Tagcast 1.8.0 release notes](https://github.com/cyberdeliaAI/tagcast/releases/tag/v1.8.0)
