# Album downloads

[Home](Home) › [Advanced features](Home#advanced-features) · [Album pages](Album-details)

Save an album's audio as separate local copies on the computer that runs Tagcast. Tagcast never changes your existing local music files, and downloading changes nothing in iBroadcast. Requires Tagcast 1.1.0 or later. For single tracks, playlists and command-line downloads, use [ibfetch](https://github.com/cyberdeliaAI/ibfetch).

[Download an album](#download-albums) · [Quality](#quality-and-embedded-metadata) · [Files and folders](#files-folders-and-interruption-handling) · [Tracks and playlists](#track-and-playlist-downloads)

## Download albums

1. Connect and load your library with the normal Tagcast sign-in.
2. Open an album's **⋯ → Download album…**, or choose **Select** in **Albums**, tick the albums and choose **Download…** in the selection bar. A displayed multi-disc album contributes every disc. **Downloads** in the sidebar shows your selection.
3. On **Downloads**, check the selection and choose a destination on the computer running Tagcast. A mounted drive also works. In browser mode this is the server computer, which may differ from the computer that shows the browser.
4. Choose **Review download →**. Tagcast prepares filenames from the already loaded library and shows counts and example paths. No audio is fetched yet.
5. Choose **Start N downloads** to create the local copies. **Stop** keeps completed files and matching streaming partials. Starting again needs another review.

The playing queue and metadata drafts are independent of downloads. Downloading does not edit or delete anything in iBroadcast, change ratings or tags, or report a play. It shares Tagcast's account connection and token-refresh gate.

[![Album download options and reviewed filenames/track count with an explicit Start downloads button; nothing has been downloaded yet.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/download-review.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/download-review.png)

*Tagcast 1.7.0 guide capture, 11 November 2026. Album download options and reviewed filenames/track count with an explicit Start downloads button; nothing has been downloaded yet.*

## Quality and embedded metadata

**Premium** accounts can choose Original, or MP3 at 96, 128, 192, 256 or 320 kbps. **Free** accounts use 128 kbps MP3, matching iBroadcast's access restrictions.

- **Original → iBroadcast download service** is the default for Premium. It reads one streamed ZIP per track from iBroadcast's official download service. To include current embedded tags, enable **Download Updated Metadata** in iBroadcast. Tagcast does not change that account setting and does not rewrite tags locally. The service, not Tagcast, decides which metadata fields it embeds. Rebuilt files are not necessarily byte-identical to the upload, even when FLAC audio is lossless.
- **Fallback.** After bounded download-service failures, Tagcast can use the original upload from the streaming server. A visible, saved **Fallback** note then tells you that iBroadcast's later tag edits are not embedded in that file. To get the uploaded bytes and tags directly, choose **Original upload · streaming server**. Converted MP3 always uses the streaming route.
- **Existing files.** Completed files are kept whichever source created them. Changing the source does not retag or replace them. If you deliberately want another copy with different metadata, use a different output folder.
- **Bandwidth limit.** If iBroadcast reports that your download bandwidth is used up, Tagcast stops the remaining downloads and shows the message. Files that are already complete are kept.

## Files, folders and interruption handling

**Files and folders**

- Default naming is `{albumartist}/{album} ({year})/{disctrack} {title}`. Filenames are sanitised, disc prefixes are kept and collisions are resolved using track identity. More fields appear under advanced options.
- Existing unverified or locally modified files are preserved, with an explanation. Tagcast never adopts, overwrites or deletes existing music automatically.
- An optional **work folder** completes files locally before moving them to the destination and keeps recovery receipts. It must be outside the destination.
- Downloads run **one file at a time** by default, with up to four available. They share network and disk capacity with playback, so raise the number carefully.

**If a download is interrupted**

- Options persist when you start a download. The selection, reviews and progress stay in the current session. After a restart, select the albums and review again; the integrity manifests recognise completed files and resumable partials.
- Closing Tagcast or changing the account stops the task. Cancelling can wait for a request or read that is in flight to finish, and network operations have connect and read timeouts. There is no automatic restart after reopening or reconnecting.

<details>
<summary>Integrity checks, resuming and locks</summary>

- SHA-256 baselines are generated while downloading. Completed files normally reuse their saved size and modification-time baseline. **Recheck checksums** explicitly reads previously completed files for a full checksum verification.
- A hidden `.ibfetch.json` manifest sits beside the downloaded music. Matching `.part` files can resume over validated HTTP byte ranges on the streaming route. ZIP downloads restart their own incomplete attempt and validate the archive's end marker, directory, CRC and size before completion.
- Local operating-system locks serialise matching targets inside the same Tagcast settings profile. They are deliberately not stored on the destination NAS. Use separate destinations when you run ibfetch or another Tagcast profile at the same time, because independent applications do not share these locks.

</details>

## Track and playlist downloads

Downloads stays focused on albums. Use [ibfetch](https://github.com/cyberdeliaAI/ibfetch) for individual tracks, playlists, advanced filters and command-line workflows; the Downloads page links to it. One Tagcast task supports up to **200 native discs and 10,000 tracks**.

Metadata JSON and CSV export is [a separate feature](Exporting-library-metadata). For implementation and validation details, see the [source guide](https://github.com/cyberdeliaAI/tagcast/blob/main/docs/audio-downloads.md).
