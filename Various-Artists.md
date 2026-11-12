# Set a compilation album to Various Artists

[Home](Home) › [Managing your collection](Home#managing-your-collection)

Use this when a compilation should appear under **Various Artists**, while its individual tracks keep their own performers. For an intentional collaboration between named album artists, keep the [separate artist credits](Artists-and-credits) instead.

These illustrative screenshots show Tagcast 0.80.0. Uploads were still completing during the original session, so library totals and the final image’s track-table total differ; its album-header total was adjusted for this example. Changing the album artist does not add or remove tracks. Check the artist fields in this walkthrough, not differences between the displayed counts.

## 1. Check the album and its discs

Open the compilation. The album heading may currently list a primary artist and several additional album artists. These are album-level labels, separate from the performers of each song.

For a multi-disc set, edit all discs together. In this example, the album contains three discs. If the editor offers **Edit all 3 discs together**, choose that before preparing the change.

![Compilation before editing, showing multiple album artists](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/2026-10-24-various-artists/album-before.png)

## 2. Open Edit album

Choose **Edit** and stay on the **Edit album** tab. The primary **Album artist** is above **Additional album artists**. Leave the **Edit tracks** tab alone unless you also intend to change individual songs.

![Primary and additional album artists in the editor](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/2026-10-24-various-artists/editor-album-artists.png)

## 3. Select Various Artists

Tick **Various Artists** beneath **Album artist**. Tagcast uses iBroadcast's native Various Artists identity, rather than creating an ordinary artist with that name.

**This choice clears additional album artists in the before/after review. Individual track artists and track credits stay unchanged.** In 0.80.0, the additional album artist rows can still remain visible in the editor after ticking the box. You do not need to remove those rows manually: check the proposed **Empty** value in the next step. The lower red arrow points to **Remove**, which is **not needed for this procedure**. Leave those controls alone and continue to Review.

**In current versions** the additional album-artist fields are hidden when you select Various Artists, with an explicit explanation of what will be cleared on saving. Unticking restores the draft fields. Ticking the box itself writes nothing; the usual before/after review and save confirmation remain required. The screenshot below keeps the earlier 0.80.0 presentation.

Untick the checkbox to enter a named album artist again. When editing a selection within one album artist, enable **Change Album artist** first.

![Various Artists checkbox selected in the earlier editor presentation](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/2026-10-24-various-artists/choose-various-artists.png)

## 4. Review every disc before saving

Choose **Review draft**. For each included disc, check:

- **Album artist:** the named artist becomes **Various Artists**.
- **Additional artists and credits:** the previous album-level entries become **Empty**.
- Track artists and track credits have no changes, unless you deliberately edited them separately.

Return to the editor if the review contains an unexpected change. Nothing has been written at this stage.

![Review showing Various Artists and cleared album credits on all three discs](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/2026-10-24-various-artists/review-all-discs.png)

## 5. Save and check the result

Choose **Save N records to iBroadcast** and wait for the read-back result; the number reflects the records in your review. Each disc is saved separately. Metadata mutations are sent once; a lost response is checked through read-back rather than automatically repeating the write. For partial, blocked or unconfirmed results, follow [save recovery](Saving-and-history#if-a-save-is-unconfirmed-blocked-or-interrupted) before doing anything again.

The album heading now shows **Various Artists**. Individual performers remain on their tracks. This changes the iBroadcast library metadata; it does not edit your local MP3 or FLAC files.

![Illustrative result with Various Artists as the album artist](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/2026-10-24-various-artists/album-after-example.png)

The screenshots illustrate the workflow; use the confirmed save result and the current library when checking your own album.

See also [artist credits](Artists-and-credits), [metadata editing](Editing-metadata) and [saving and history](Saving-and-history).
