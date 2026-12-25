# Workspace controls

<a id="workspace-navigation-sorting-and-side-panel"></a>

[Home](Home) › [Managing your collection](Home#managing-your-collection)

This page covers the controls that shape how you browse and listen: the sidebar, the sort buttons and display choices above your lists, selecting several albums, and the side panel with the queue and the details of the current track.

[Sidebar](#navigation) · [Sort buttons](#fixed-sort-buttons) · [Covers, list and jump index](#covers-list-and-jump-index) · [Select albums](#select-several-albums) · [Up next and Details panel](#up-next-and-details-side-panel)

## Navigation

The sidebar groups its shortcuts:

| Group | Shortcuts |
|---|---|
| **Listen** | Now playing, Favourites and Playlists, plus Recently played when you report plays |
| **Library** | Albums, Artists, Tracks and Browse |
| **Manage** | Health, Overview, Change history and Downloads, plus Uploads when you enable it |

**Artists** has tabs for album artists, track artists and composers. **Browse** has tabs for genres, tags, years and more; see [Browsing and discovery](Browsing-and-discovery#pages-you-can-browse). **Search everything** is above the groups.

The button beside the Tagcast name hides or shows the sidebar. It starts open, and Tagcast remembers your choice for this browser address or Electron profile.

- The button stays outside the hidden sidebar, so **Settings** and the connection controls remain reachable when you reopen it.
- Opening Up next or Details never collapses the navigation, and collapsing it never changes the page or playback.
- Narrow windows keep the mobile menu. Resizing between the two layouts never leaves the mobile navigation hidden by a desktop preference.
- **Settings → Interface → Sidebar** controls which optional shortcuts appear and their order within a group. That is separate from collapsing the whole sidebar. You can add separate shortcuts there for the tabs of Artists and Browse. **Restore default sidebar** returns to the standard set.
- Updating from 1.9.9 or earlier resets your shortcuts and their order once.

## Fixed sort buttons

**Albums** and **Artists** have a row of sort buttons below the search controls. The row stays in the sticky toolbar while you scroll. Very short windows fall back to normal scrolling. Changing the album sort returns to the first results, including in Continuous scroll.

**Albums** offers **Artist**, **Title**, **Year**, **Added**, **Rating** and **Random**. An artist's own page has the same buttons without **Artist**, and the **Artists** list offers **Name**, **Rating** and **Random**. Except for Random, click a button to select it, and click it again to reverse the direction. The pressed state and its arrow show the current order.

| Button | Starts with |
|---|---|
| Artist, Title, Name | A–Z |
| Year, Added | Newest first |
| Rating | Highest first |

Unknown dates and unrated albums keep their usual ordering rules. **Added** is the upload date stored by iBroadcast, not a Tagcast import date.

**Random** shuffles the whole album shelf. Click it again to reshuffle. Random keeps your artist scope, search, filters and selection, and it never starts playback or changes the queue. The Albums page has no separate **Play random album** button; each album keeps its own **Play** action. Inside a group such as a genre, year or decade, the separate [random album playback](Browsing-and-discovery#random-album-playback) is unchanged.

**Filters** is a compact single-column menu; its button shows the filter you chose. Close it with its button, a click outside or **Escape**; Escape returns the keyboard focus to the button. Changing the order keeps the filter and your selection.

## Covers, list and jump index

- **S**, **M** and **L** choose the size of the covers in Albums and Artists. The buttons beside them switch between covers and a list.
- In **Albums**, an index at the side jumps to a section of the list: a letter when you sort by Artist or Title, and a decade when you sort by Year. Letters without albums are greyed out. Other sort orders have no index.
- **Settings → Interface → Long lists** sets how many items a page shows, or turns on [Continuous scroll](Browsing-and-discovery#continuous-scroll).

## Select several albums

Choose **Select** in **Albums**, or on an artist's page, to show checkboxes. Your library must be connected.

1. Tick the albums you want. **Shift-click** selects everything between two checkboxes.
2. To take more at once, use **Select all on this page**, or **Select all N matching** in the bar at the bottom for every album that matches your search and filter.
3. Choose an action in the bar: [**Tag…**](Tags#tag-several-albums-together), [**Download…**](Downloads), [**Merge albums…**](Merge-albums) or [**Move selected albums to trash…**](Trash-and-duplicates#move-complete-albums-to-trash). On an artist's page you can also [edit the selected albums](Editing-metadata#edit-an-album) together.

The selection survives paging and other filters, and the bar says how many albums fall outside the current results. **×** in the bar clears the selection. **Done** or **Escape** ends selecting and clears it as well. Selecting never changes anything by itself: every action has its own review.

<a id="one-playlist--details-side-panel"></a>

## Up next and Details side panel

The **Playlist and details** button at the top right of the page, beside **?**, opens one side panel with two tabs: **Up next** and **Details**. Use the arrow keys, **Home** and **End** to switch tabs, and **Escape** to close it.

**Up next** shows Tagcast's current local play queue, with the usual row actions and **Clear queue & stop**. You can [change the order](Playback-and-queue#change-the-queue-order) here too. It is separate from the native Playlists page. The full [Now playing](Now-playing) page shares the same queue and audio, and adds **Save as playlist…** and the sleep timer. When queue synchronisation is enabled, **Devices** sits beside the **Play queue** heading, including when the queue is empty. Opening it never connects a device or starts playback.

**Details** shows read-only **Album** and **Track** sections for the track that is currently queued and its original native album. It follows playback, not browsing: opening another album does not change it. Pausing keeps the current track. An empty or cleared queue shows a hint instead.

- Details shows what Tagcast already has loaded: artist credits, disc and track numbers, genres, tags and native ratings. Mixed disc ratings are distinguished from unrated albums, and a confirmed zero shows as **Not rated**. Unknown values are left out.
- Album duration and file size appear only when every loaded track has a known value. A partly loaded queue, including repeated tracks, never claims complete-album totals.
- **Last upload** means the latest track upload, not the date the album was created. Dates follow your interface language and do not invent a time zone.
- Library size, play count and stored ReplayGain values are shown for information. ReplayGain affects playback only when you turn on [volume levelling](Playback-and-queue#equalizer-and-volume-levelling). No bit depth or sample rate is guessed from a format label, and no audio is downloaded to inspect it.
- Opening Details never starts a provider lookup, a metadata fetch or a write.

After a restart, Details works from the restored queue without opening the album first. It keeps only limited, temporary data for the queued tracks and does not store it with the playback state or send it to queue synchronisation. Replacing the library or session clears it, and the panel never shows old details from another account.

Details is not another editor, player, library cache or account session.

[Home](Home) · [Tagcast 1.8.0 release notes](https://github.com/cyberdeliaAI/tagcast/releases/tag/v1.8.0)
