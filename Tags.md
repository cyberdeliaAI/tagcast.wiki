# Native iBroadcast tags

[Home](Home) › [Managing your collection](Home#managing-your-collection)

Tags are custom labels stored in iBroadcast itself. They are separate from genres. You can tag one album or track, or several albums at once, and every change is reviewed before it is saved.

[Browse tags](#browse-tags) · [Tag an album or track](#tag-an-album-or-track) · [Tag several albums together](#tag-several-albums-together) · [Create, rename and delete](#create-rename-and-delete-tags)

## Browse tags

**Browse → Tags** shows your custom iBroadcast labels, including empty tags. Open one to browse the albums that contain at least one tagged track. Search, sort and page through tags as in the other overviews. To open them from the sidebar, tick **Tags** under **Settings → Interface → Sidebar**.

[![The native Tags catalogue with search, tag cards and the explicit New tag control.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/tags-catalogue.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/tags-catalogue.png)

*Tagcast 1.7.0 guide capture, 11 November 2026. The native Tags catalogue with search, tag cards and the explicit New tag control.*

[![The Emusic tag's album shelf with search and separate tag edit/delete controls; no mutation is shown.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/tag-albums.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/tag-albums.png)

*Tagcast 1.7.0 guide capture, 11 November 2026. The Emusic tag's album shelf with search and separate tag edit/delete controls; no mutation is shown.*

## Tag an album or track

Album tags share a compact row with the genre chips. **+ Tag** is always available, whether or not tags are assigned, and opens the tag manager. Use the track-row tag icon (tooltip **Manage track tags**) to manage a single track. Row actions appear on hover or focus and stay visible on touch devices.

Album changes apply to all of its tracks, including every disc of the displayed set. The counts show partial assignments. **Keep as is** preserves them; choose **Add to all tracks** or **Remove from all tracks** only for the labels you want to change. Search and paging keep your choices. **Review tag changes** lists the exact actions before you confirm. A review is limited to 500 tracks and 20 tags.

[![Alapalooza tag assignments with Keep as is; no changes are selected and Review tag changes is disabled.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/9b47dae9ba917da0bcdfc93b8d6fa52c0c23c900/docs/screenshots/2026-11-11-manual/tag-manager.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/9b47dae9ba917da0bcdfc93b8d6fa52c0c23c900/docs/screenshots/2026-11-11-manual/tag-manager.png)

*1.7.0 maintainer capture, 11 November 2026. Alapalooza tag assignments with Keep as is; no changes are selected and Review tag changes is disabled.*

[![Tag review listing Add Hoorspel on twelve tracks with Keep editing and Save tag changes buttons](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/tag-review.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/tag-review.png)

*Earlier interface, separate example album: check the label, action and track count before Save tag changes. The review shown here is not a continuation of the chooser above.*

[Album-page example: distinct genre chips, + Tag and native tag assignments](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/album-tags.png) (earlier interface).

## Tag several albums together

In **Albums** or on an artist's page, choose **Select**, tick the albums you want to organise and choose **Tag…** in the selection bar. Selections on other pages, or outside the current search or filter, are included. The manager lists every selected album before review, and all discs of a displayed set stay together.

1. For an existing native tag, choose **Add to all tracks** or **Remove from all tracks**. **Keep as is** preserves partial assignments.
2. To create a label, choose **New tag…**, review the empty tag's creation, then **Return to selected album tags** and assign it. Creating the label and assigning music have separate confirmations.
3. Choose **Review tag changes →**, check the album list and the actions, and confirm **Save tag changes**.

Once every assignment is saved and confirmed, the reviewed albums are deselected automatically. Cancelled, failed or unconfirmed operations keep the selection, and so does creating an empty tag on its own. Playback, the queue and your browsing choices stay intact.

One review supports up to **20 displayed albums, 100 native discs, 500 active tracks and 20 tag operations**. Use smaller selections when needed. Archived tags cannot be added here. Tag writes check current membership and assignments, keep albums outside the selection untouched, read back the results and stop on conflicts or uncertain saves. They are never retried automatically and have no metadata Undo.

[![Selected-album tag manager listing three selected sample albums, assignment counts and Keep as is choices](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/2026-10-24-development/selected-album-tags.jpg)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/2026-10-24-development/selected-album-tags.jpg)

*Earlier interface (0.80.0 badge): check the full album list before choosing tag actions. This image shows existing assignments, with no pending save selected.*

## Create, rename and delete tags

**New tag…** creates an empty label after review; assign it to music afterwards. Inside a tag's overview, **Rename tag…** and **Delete tag…** review changes to that label throughout iBroadcast, including hidden and trashed memberships. Deleting a tag keeps the music. Archived labels are marked, and adding them is blocked because they can hide music; manage archiving in iBroadcast itself.

Tags remain separate from genres. Writes are checked against current data and read back, without automatic retry. **Tags have no Undo in Tagcast.** If a result is uncertain, see [save recovery](Saving-and-history#if-a-save-is-unconfirmed-blocked-or-interrupted). Playback stays unchanged, and existing assignments on other albums and untouched labels are preserved.
