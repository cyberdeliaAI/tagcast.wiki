# Troubleshooting

[Home](Home) › [Help and reference](Home#help-and-reference)

Start with the exact message and the version beside **Settings**. The checks below do not require deleting your settings folder. If an action may have been sent, read [save recovery](Saving-and-history#if-a-save-is-unconfirmed-blocked-or-interrupted) before repeating it.

[Sign-in and loading](#sign-in-or-library-loading) · [Saves, duplicates and counts](#saves-duplicates-and-counts) · [Playback and lyrics](#playback-and-lyrics) · [Closing and restarting](#closing-and-restarting) · [Missing data or an older interface](#missing-local-data-or-an-older-interface) · [Reporting a problem](#reporting-a-problem)

## Sign-in or library loading

| What you see | What to check |
| --- | --- |
| The demo library after authorising | Return to the same Tagcast window, leave the sign-in dialog open and follow [If Tagcast still shows the demo](Connecting-to-iBroadcast#if-tagcast-still-shows-the-demo). A success page grants access; loading your library happens afterwards. |
| **Loading library…** with a moving bar | A large first download or read-back may take time. The bar is not a percentage. Wait for completion or an error; an ordinary reload keeps current audio/queue running. |
| A sign-in/session error | Note the message. Tokens usually refresh in the background, but an expired/rejected connection can require reconnecting. Repeated approval is not a fix for a different library-loading error. |
| Changes made in another app are missing | Choose **Reload library**. **Download everything again** in the connected dialog bypasses the library cache. Reopen an affected album after the load. |

## Saves, duplicates and counts

- **A save is checking, failed or not confirmed:** use [the result table](Saving-and-history#if-a-save-is-unconfirmed-blocked-or-interrupted). Do not assume a network error means nothing changed.
- **An album edit says Not sent · setting:** turn off **Combine Multi-Disc Album Sets** in iBroadcast, reload, inspect the [per-disc rules](Multi-disc-albums), then review only the remaining changes.
- **An album appears twice, or discs appear together:** Tagcast groups compatible discs using title, album artists, album year, upload-date sets and distinct disc numbers. Different editions/dates or duplicate disc numbers can keep cards separate. This display does not split or combine your local files.
- **Overview shows fewer albums than iBroadcast:** Tagcast counts a grouped disc set as one album; the note below the number says how many discs are behind it. See [multi-disc counts](Multi-disc-albums#how-albums-are-counted).
- **Tracks moved to trash are missing:** restore them in iBroadcast's trash, then reload Tagcast. Tagcast cannot restore them. [Trash and duplicate-copy reports](Trash-and-duplicates) are separate from a general Undo.
- **Deleting a tag or playlist:** Tagcast has no Undo for that deletion. A deleted playlist does not delete its music. This guide does not promise that iBroadcast can recover a deleted label or playlist definition.

## Playback and lyrics

- **Audio is reconnecting or cannot reconnect:** Tagcast makes one bounded automatic
  recovery attempt after a transient failure. Check the connection and exact message, then
  press Play explicitly if needed. Pause, seeking or a changed track/account takes
  precedence over stale recovery; read [playback recovery](Playback-and-queue#playback-error-recovery).
- **An effect shows artwork instead:** check reduced-motion settings and browser
  support. MilkDrop needs WebGL2 and audio capture. A visualization failure does not
  stop music; choose Cover/CD or another effect. The listening page's Spectrum/VU
  choice is separate from [fullscreen visualizations](Playback-and-queue#eight-optional-music-visualizations).

- **No sound or the wrong speaker:** check the mute button and volume in the player bar, or **Sound → Player volume / Mute** behind the quality label. Then check the selected output and your system/speaker volume. In the macOS desktop app, use **System default** and select AirPlay in macOS Sound controls. [Output availability](Playback-and-queue#audio-output) depends on the browser and operating system.
- **Original will not play:** codec support varies. Tagcast tries MP3 128 kbps once if Original is unsupported and labels the fallback. Network or sign-in failures do not silently downgrade quality. It does not prove a file's quality. See [streaming quality](Playback-and-queue#streaming-quality-and-track-display).
- **Higher streaming choices or lyrics-save controls are missing:** known free accounts use MP3 128 kbps and cannot save lyrics. Reading native/LRCLIB lyrics is still available. See [Premium boundaries](Whats-saved-where#limits-to-know-before-editing).
- **LRCLIB returned HTTP 503:** the service is temporarily unavailable or declined that request; the status alone does not establish a personal block. Wait and try the explicit lookup later, or [import your own LRC/TXT text](Importing-lyrics). Do not repeatedly run album-wide provider searches; **Check album lyrics** reads iBroadcast, not LRCLIB.
- **No Lyrics label beside a track:** it may not have been checked yet. Use **⋯ → Check album lyrics** for the open album, or [check one track again](Lyrics#track-lyrics) after changes elsewhere. Opening an album restores known local text; it does not scan every track.
- **A playlist import has unresolved rows:** full title/version, performer and every mapped optional field must qualify for automatic matching. Use [match explanations and manual choice](Importing-playlists#import-playlists-from-csv); omit optional album/year columns only if you do not want those constraints.

## Closing and restarting

- **Finishing Tagcast stays open:** read the displayed phase. Accepted changes,
  read-back and local storage can take time, especially during a provider outage.
  Do not force-quit as a shortcut while an accepted write is being verified.
- **You need to return to the app:** use **Keep Tagcast open** when offered. The
  same session and drafts return; playback, transfers and Cleanup remain stopped.
  Already sent files can still arrive in iBroadcast, and uncertain writes must not
  be resubmitted automatically or by repeated clicks.
- **A second launch shows the finishing window:** this is intentional. Wait for
  completion or return to the existing instance; do not start a competing backend.
- **Progress appears stuck or an unknown outcome is shown:** retain the phase,
  elapsed information, exact message and relevant redacted log/report. Check the
  remote result before another reviewed write and [report the problem](#reporting-a-problem).
  Tagcast has no blanket timeout that forcibly abandons a critical write.

See [closing and restarting safely](Getting-started#closing-and-restarting-safely).

## Missing local data or an older interface

- **Album/artist hearts are absent on another computer:** these hearts are saved in Tagcast's account-specific settings files. Track hearts are iBroadcast ratings. See [what is saved where](Whats-saved-where).
- **The queue disappeared after reload or restart:** it is remembered per account, browser/desktop profile and local address, subject to storage limits and tracks still present in the loaded library. Check the same account/profile/port and whether site data was cleared. Restored queues wait for Play and do not restore elapsed time. **Save as playlist…** keeps a native list across devices; [queue memory and sync](Playback-and-queue#keeping-a-queue) are separate.
- **Change history is empty or different:** check the browser/desktop profile and local port. Site-data clearing and the 300-entry saved-history limit also matter. Exported history is a record, not a restore file.
- **Tagcast shows an older version:** quit older Tagcast instances and their source/terminal servers, then start the complete new package. Closing only a browser tab does not stop its server. Check the footer version. For source use, reload an already-open page after updating; save or explicitly pause work first because a reload discards temporary drafts; any restored queue waits for Play.
- **A system warning blocks installation:** use the [official download and checksum steps](Getting-started#verify-and-open-the-download). Do not treat a checksum or an unsigned-app exception as proof that an arbitrary download is safe.

## Reporting a problem

Include your Tagcast version, operating system, desktop app or browser name, exact message, action attempted and whether the result was sent/checking/confirmed. For an import, use a small example with fictional metadata if possible. A redacted screenshot or report can help; remove account details, tokens, source keys and private library information. Report through [GitHub Issues](https://github.com/cyberdeliaAI/tagcast/issues), or ask a general question on [r/Tagcast](https://www.reddit.com/r/Tagcast/).

For the control itself, see [Settings and help](Settings-and-help); for data locations, see [What is saved where](Whats-saved-where).
