# Artwork and artist images

[Home](Home) › [Managing your collection](Home#managing-your-collection)

Images have their own comparison and explicit **Save to iBroadcast**, separate from a metadata draft. Opening a chooser or hovering over an image saves nothing.

## Choose and compare an image

| Image to change | Where to open the chooser | Scope |
| --- | --- | --- |
| Album cover | Open an album, choose **Edit**, then its cover; or choose a cover suggestion in the editor. | Active tracks of that album, or every disc when editing a complete set. |
| Artist image | Hover/focus the photo on the artist page for **Change image** / **Add image**, or use **Artist image** in a single-album editor. | That artist throughout iBroadcast. A collage display preference in iBroadcast can affect where it appears there. |
| Playlist cover | Hover/focus the cover on a playlist page and choose **Change cover**; the action is visible on touch devices too. | Only that playlist's cover; music artwork, order and text are unchanged. |

1. Choose a suggestion, an existing iBroadcast image, or **Your own image**. Album/artist choosers offer suggestions; playlist covers use a file, pasted image or image URL.
2. Check **Now** and **New** in the comparison. To use an image address, enter it and choose **Use**. Supported inputs are **JPEG, PNG, WebP and GIF, up to 15 MB**. Local-computer/network image URLs are refused.
3. Confirm **Save to iBroadcast** and wait for the result. For a multi-disc set, each disc is applied and checked in sequence. A large library's verification can take longer than the image upload.

[![The Now/New artwork comparison for Actually with source-labelled suggestions; the final save control is outside this capture.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/album-cover-review.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/album-cover-review.png)

*Tagcast 1.7.0 guide capture, 11 November 2026. The Now/New artwork comparison for Actually with source-labelled suggestions; the final save control is outside this capture.*

[![The O'Jays artist image chooser comparing no current image with a source-labelled suggestion; selection alone does not save.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/8428a6238f6e11f86d7dcdf834f7e51c6dffc10c/docs/screenshots/2026-11-11-interface/artist-image-review.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/8428a6238f6e11f86d7dcdf834f7e51c6dffc10c/docs/screenshots/2026-11-11-interface/artist-image-review.png)

*Tagcast 1.7.0: no current artist image beside a selected Discogs suggestion. Source, dimensions and image-quality warnings remain visible. Choosing it does not save it.*

## Undo and uncertain results

**Artwork Undo restores a previous image only when one is available.** Album covers and artist images can have an **Undo** action in this browser's Change history. For an album whose tracks had different covers, it restores the available prior artwork per track. Tracks with no previous cover keep the new one; an artist with no previous image cannot have the new image removed through Undo. It does not restore metadata, ratings, tags or trash moves.

**Playlist cover changes have no Change history entry or artwork Undo.** Compare carefully before saving. Check the current playlist if a result is uncertain rather than immediately sending another cover update.

Read [save checks, retries and recovery](Saving-and-history#how-saving-stays-safe), [multi-disc sets](Multi-disc-albums) and [What is saved where](Whats-saved-where). Source keys and automatic image/metadata suggestions are explained in [Online sources](Online-sources).

## An artwork save in progress

The progress message and disabled button show an operation still running. Wait for its explicit result; do not resend merely because verification takes time.

[![A separate artwork operation is Saving disc 2 of 2; Save is disabled while it runs. This is not a final confirmation.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/9b47dae9ba917da0bcdfc93b8d6fa52c0c23c900/docs/screenshots/2026-11-11-manual/artwork-saving.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/9b47dae9ba917da0bcdfc93b8d6fa52c0c23c900/docs/screenshots/2026-11-11-manual/artwork-saving.png)

*1.7.0 maintainer capture, 11 November 2026. A separate artwork operation is Saving disc 2 of 2; Save is disabled while it runs. This is not a final confirmation.*
