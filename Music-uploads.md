# Music uploads

[Home](Home) › [Advanced features](Home#advanced-features) · [Settings](Settings-and-help#music-uploads)

Uploads add selected local music to your own iBroadcast library. The feature starts **off**. It does not watch folders, synchronise deletions or change your local files. Requires Tagcast 1.2.0 or later.

[Enable](#enable-and-authorize) · [Choose and review](#choose-prepare-and-review) · [Check albums](#check-albums) · [Compare with your library](#compare-with-your-library) · [Start](#start-and-follow-progress) · [Find the new music](#find-the-new-music) · [Privacy and recovery](#privacy-interruption-and-recovery)

## Enable and authorize

1. Open **Settings → Data & files → Music uploads**.
2. Enable **Enable music uploads** and choose **Save changes**.
3. If it is shown, choose **Approve upload permission…** and sign in on iBroadcast to approve the extra upload permission. Your existing preferences are kept.
4. Open **Uploads** in the sidebar, or choose **Open Uploads →** in Settings.

Once the permission is approved, the approval button disappears. Enabling the setting, signing in or opening Uploads never sends music.

## Choose, prepare and review

In the desktop app, use **Choose files…** or **Choose folder…**, or drop files and album folders on the page. To type paths, expand **File and folder paths**. Browser users enter complete paths on the computer running Tagcast, one per line. A folder includes its non-hidden subfolders; hidden files and symbolic links are skipped.

Choose **Prepare & review**. Tagcast reads your selection and checks the supported formats and iBroadcast's list of uploaded file hashes. Audio is not sent yet. The review supports up to 100 chosen paths, 1,000 discovered files and 1.5 GB per file.

The review separates new files, identical copies that are already uploaded, duplicates within your selection, and unreadable or unsupported files. **MD5 matching finds byte-identical files only.** Different tags, artwork or encoding make a different file even if the recording sounds the same. Tagcast does not infer audio identity. It does compare tags with your library; see [below](#compare-with-your-library).

[![Reviewed local music files marked Ready to upload and the explicit Start uploads button; the page states that no music has been uploaded.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/upload-review.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/upload-review.png)

*Tagcast 1.7.0 guide capture, 11 November 2026. Reviewed local music files marked Ready to upload and the explicit Start uploads button; the page states that no music has been uploaded.*

## Check albums

**Check albums** is optional. It reads the tags, covers and disc numbers of your selection on this computer and lists what deserves a look, such as missing tags, different album titles, gaps in track numbers or no embedded front cover. Open a track to see its details.

The report is advice. It sends nothing to iBroadcast, changes no file and does not block an upload. Correct files in your own tag editor and run the check again if you like.

## Compare with your library

**Prepare & review** compares your files with the loaded library by title, artist, album artist, track number, disc and duration. For each possible match you choose:

- **Keep existing** (the default) skips your local file.
- **Replace with local FLAC** uploads your file as a replacement. This makes sense when the copy in your library is an MP3 and your FLAC comes from a lossless source. Converting an MP3 to FLAC does not restore quality.
- **Upload anyway** is offered when Tagcast is not sure that both are the same recording.

**Tagcast does not replace a file itself.** It uploads the new copy, and your duplicate settings in iBroadcast decide what happens to the older one. After processing, choose **Reload library**:

- If only the new copy is active, the result says that the replacement was verified.
- If both are active, **Review old copies on this album** opens the normal trash confirmation for the older copies. Cancel to keep them.

A new copy can have a different track ID. Do not assume that playlists, ratings, play counts or earlier edits move with it. Different spellings or missing tags can hide a match.

## Start and follow progress

Only **Start uploads** sends the files marked **Ready to upload**, one at a time. Results are grouped by source folder. The reviewed selection is locked until you choose **Change selection**, and a review expires after 15 minutes or a library change.

![Tagcast 1.2.0 Uploads page in Amber Original, showing a FLAC file uploading, queued tracks grouped by album folder, a progress bar, Pause after this file and Stop controls](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/2858d30cce7420bc7dc94cc8db080a05c08f5ea4/docs/screenshots/2026-10-31-uploads/upload-progress.png)

*Tagcast 1.2.0 with the Amber · Original custom theme. The current file uploads while the remaining tracks wait in the queue; Pause and Stop stay beside the progress information.*

- **Pause after this file** pauses between files. Resume continues the current job.
- **Stop** interrupts preparation or an active transfer where possible. A file that was already sent may still arrive in iBroadcast.
- **Uploaded** means the server acknowledged the upload or its hash was confirmed. A delayed entry in the uploaded-file list is explained under **Details** and does not undo a clear acknowledgement.
- **Needs checking** means the outcome is genuinely uncertain. Check iBroadcast before you prepare those files again. Uncertain uploads are never retried automatically.

After a fully successful upload the old path selection clears, and the results stay visible until **New upload**. Failed, uncertain or incomplete jobs keep their selection for inspection. Choosing a new selection never sends anything automatically.

## Duplicate checks and a full storage account

Immediately before the first audio request, Tagcast gets a fresh remote MD5 list and skips reviewed files now listed there. If that check fails, no audio is sent and a new preparation is needed. Recent accepted and uncertain outcomes are also remembered within the same account/upload session, so a delayed list does not immediately make those files new again. Uncertainty is never treated as success.

That guard stays in RAM across reviews and clearing results, with a bound of 10,000 unlisted outcomes. It clears on restart, disconnect, disabling uploads or account/session replacement; it is not a permanent upload log. Check iBroadcast before starting a new session for an unresolved upload.

If iBroadcast reports its storage limit, Tagcast stops the queue, keeps earlier outcomes and checks them against a fresh list. It does not send every remaining file or automatically retry uncertain uploads. This depends on the service reporting its machine-readable storage-limit flag.

## Find the new music

iBroadcast processes the uploaded files and reads their embedded metadata. Choose **Reload library** after processing to see the new albums in Tagcast. Tagcast does not reload the whole library during an upload, so playback stays independent.

Edits you made earlier in Tagcast are not embedded in your original local files. Upload files only when the tags already embedded in them are the ones you want iBroadcast to read. Tagcast does not retag, move, delete or adopt those originals.

## Privacy, interruption and recovery

- **What is sent.** Only an explicit start sends the selected audio and relative folder and file names to iBroadcast. Absolute local paths and the hash index stay in Tagcast's private settings directory, and credentials stay in the server. See the [privacy policy](https://github.com/cyberdeliaAI/tagcast/blob/main/PRIVACY.md).
- **What is remembered.** Selections, reviews and results are held in memory and are not restored after the app closes. The local hash index persists, to speed up later preparation.
- **What stops an upload.** Navigating away does not. Disabling uploads, disconnecting, changing account or quitting does; a request that was already accepted may still complete. Later files are not sent.
- **Uncertain results.** An absent hash does not prove a failure, because iBroadcast may take time to list a new file. No uncertain write is sent again automatically. Inspect iBroadcast before you start another explicit review.

<details>
<summary>Stopping an upload: network limits</summary>

DNS lookup, connection and TLS setup cannot always be interrupted immediately. On Windows, **Stop** also cannot always interrupt a read that is already waiting for the server. It may stay pending until a reply, a closed connection or the existing read timeout (up to 600 seconds per read operation). Later files are not sent. For technical details and tested limits, see the [implementation notes](https://github.com/cyberdeliaAI/tagcast/blob/main/docs/music-uploads.md).

</details>
