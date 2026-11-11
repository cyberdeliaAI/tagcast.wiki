# Native iBroadcast tags

[Documentation home](Home)

**Since 0.85.0:** [Tag several selected albums together](Upcoming-changes#tag-several-albums-together), including automatic deselection after fully confirmed assignments. The single-album/track workflow below remains available.

**Tags** in the sidebar shows your custom iBroadcast labels, including empty tags.
Open one to browse albums containing at least one tagged track. Search, sort and
page through tags as in the other overviews. Settings can hide or reorder this shortcut.

Album tags share a compact row with the genre chips. **+ Tag** stays available
whether or not tags are assigned and opens the same manager. Use the track-row tag icon (tooltip **Manage track tags**) to manage that track separately; row actions appear on hover/focus and remain visible on touch devices.
Album changes apply to all its tracks, including every disc of the displayed set.
The counts show partial assignments. **Keep as is** preserves them; choose
**Add to all tracks** or **Remove from all tracks** only for labels you want to change.
Search and paging retain your choices. **Review tag changes** lists the exact actions
before you confirm. Assignments are limited to 500 tracks / 20 tags per review.

[![The native Tags catalogue with search, tag cards and the explicit New tag control.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/tags-catalogue.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/tags-catalogue.png)

*Tagcast 1.7.0 guide capture, 11 November 2026. The native Tags catalogue with search, tag cards and the explicit New tag control.*

[![The Emusic tag's album shelf with search and separate tag edit/delete controls; no mutation is shown.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/tag-albums.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/tag-albums.png)

*Tagcast 1.7.0 guide capture, 11 November 2026. The Emusic tag's album shelf with search and separate tag edit/delete controls; no mutation is shown.*

[![Alapalooza tag assignments with Keep as is; no changes are selected and Review tag changes is disabled.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/9b47dae9ba917da0bcdfc93b8d6fa52c0c23c900/docs/screenshots/2026-11-11-manual/tag-manager.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/9b47dae9ba917da0bcdfc93b8d6fa52c0c23c900/docs/screenshots/2026-11-11-manual/tag-manager.png)

*1.7.0 maintainer capture, 11 November 2026. Alapalooza tag assignments with Keep as is; no changes are selected and Review tag changes is disabled.*

[![Tag review listing Add Hoorspel on twelve tracks with Keep editing and Save tag changes buttons](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/tag-review.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/tag-review.png)

*Earlier interface, separate example album: check the label, action and track count before Save tag changes. The review shown here is not a continuation of the chooser above.*

**New tag…** creates an empty label after review; assign it to music afterwards.
Inside a tag's overview, **Rename tag…** and **Delete tag…** review changes to that
label throughout iBroadcast, including hidden and trashed memberships. Deleting a
tag keeps the music. Archived labels are marked; adding them is blocked because
they can hide music. Manage archiving in iBroadcast itself.

Tags remain separate from genres. Writes are checked against current data and
read back, without automatic retry. Tags have no Undo in Tagcast. See [save recovery](Saving-and-history#if-a-save-is-unconfirmed-blocked-or-interrupted) if a result is uncertain. Playback stays unchanged.
Existing assignments on other albums and untouched labels are preserved.

[Album-page example: distinct genre chips, + Tag and native tag assignments](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/album-tags.png).
