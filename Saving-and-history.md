# Saving, history and recovery

<a id="saving-and-history"></a>

[Documentation home](Home)

[Save checks](#how-saving-stays-safe) · [Automatic retries](#automatic-retries) · [Unconfirmed or interrupted saves](#if-a-save-is-unconfirmed-blocked-or-interrupted) · [Multi-disc albums](#combine-multi-disc-album-sets)

See [what is saved where](Whats-saved-where) for iBroadcast changes, local favourites, remembered queues and browser history.

## Overview and Change history

Open [Overview](Browsing-and-discovery#overview-and-metadata-health) for library totals, metadata health and account settings. Read-only totals are separate from this browser's Change history.

**Change history** stores saves and their results in this browser. The newest **300 iBroadcast entries** are retained across reloads; older entries drop out of the saved history. Clearing site data or changing browser/desktop profile or local port can make this history unavailable. Export a copy before clearing or switching profiles. It is not a complete iBroadcast audit log. Export it as JSON with **Export changes**. **Clear change history** asks for confirmation and removes the local entries, including their artwork Undo information; it does not revert saved changes in iBroadcast. Clearing is available after ongoing saves and read-back checks finish. Change history belongs to this browser and local address, so another browser or port has its own history.

[![Change history for Back On Top with Saved labels on the album and track changes, including the displayed year and genre changes.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/change-history.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/change-history.png)

*Tagcast 1.7.0 guide capture, 11 November 2026. Change history for Back On Top with Saved labels on the album and track changes, including the displayed year and genre changes.*

## How saving stays safe

1. The server checks your library against iBroadcast and compares every **before** value. If something changed since you loaded it, the conflicting save is blocked and you are asked to reload. If iBroadcast reports no change, the in-memory copy is used; otherwise the library is downloaded first.
2. Artist names match existing artists by exact name first. A case-insensitive match is reused only when it identifies one artist; otherwise a new name is flagged in the review and created only when you save. Check spelling and capitalisation to avoid unwanted near-duplicates.
3. Only changed, supported fields are sent. Saves are **not transactional**: if a request fails, later metadata requests stop, but earlier accepted changes may already have been applied.
4. A fresh library download verifies accepted writes. Change history distinguishes confirmed saves, sent but unconfirmed changes, failures, blocked changes and requests not sent. Read-back runs in the background, shown as **Checking…**.

[![Before/After review of album and track years and genres, with an explicit Save button; this is not a confirmed save.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/8428a6238f6e11f86d7dcdf834f7e51c6dffc10c/docs/screenshots/2026-11-11-interface/metadata-review.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/8428a6238f6e11f86d7dcdf834f7e51c6dffc10c/docs/screenshots/2026-11-11-interface/metadata-review.png)

*Tagcast 1.7.0 Before/After review for Back On Top: proposed year and genre changes, with the explicit Save button. This is a review, not a saved or confirmed result.*

Refusals and errors are shown in the results and Change history and logged in the terminal and `~/.tagcast/tagcast.log`. A request error stops later metadata writes. See the retry and recovery rules below before repeating a change.

## Automatic retries

**Since 1.0.0:** mutating requests are sent once. A timeout, HTTP 429/5xx or
unusable reply can mean the change was applied, so Tagcast never blindly sends that
mutation again. This includes ordinary metadata and Cleanup, ratings, artwork
assignments, playlist changes, tags, lyrics, trash, album merging and play reporting.

Ordinary metadata saves stop later requests and check attempted values against a
fresh library. A matching result can be confirmed; a mismatch or failed read-back
stays unconfirmed. Other reviewed workflows retain their own partial/uncertain
result handling. A lost response alone is neither success nor definite failure.
Read-back establishes current values; it does not make remote saves transactional.

Safe library/status/artwork/userdata reads can retain bounded retries after 2 and
6 seconds. Explicit authentication rejection can refresh the sign-in separately.
An image upload with a lost reply is not automatically repeated or assigned.

**Do not immediately repeat an uncertain save manually.** Inspect the current
library, then make a fresh review and conflict check before another change.

<details>
<summary>Earlier public releases (0.80.0–0.85.1)</summary>

These downloads predate the 1.0 send-once transport correction. The
following historical behaviour is retained for users who have not upgraded:

**A retry within a running request is different from repeating a finished save.** For selected operations, temporary network errors, HTTP 429 and 5xx responses trigger at most two further attempts, after **2 and 6 seconds**. Other operations send once because an ambiguous response could otherwise duplicate an action or overwrite a newer state.

| Operation | Temporary-error retry behaviour in 0.80.0 |
| --- | --- |
| Normal album/track metadata edits, including reviewed metadata Cleanup | Up to two retries. Creating a missing artist name is a separate request and is **not** retried. |
| Track hearts/dislikes and album stars | Up to two retries. **Artist stars are not retried.** Local album/artist hearts make no iBroadcast write. |
| Applying/restoring album covers or artist images | The artwork-assignment request can retry. This does not promise that every image download or upload is repeated. |
| Full playlist replacement after unticking tracks in **Edit playlist…** | Up to two retries. |
| Playlist creation, append, deletion, name/description-only edits, cover changes, folder operations, reordering and removal of one position | No automatic temporary-error retry. |
| Lyrics saves and lyrics-file import saves; tag operations; trash moves; play reporting | No automatic temporary-error retry. |

After an operation finishes with an uncertain result, Tagcast does not schedule it to run again by itself. **Do not immediately repeat it manually.** Read the result and inspect the current library first. A new review is required for any further change. These transport rules are separate from refreshing an expired sign-in.

</details>


## Read-back after an uncertain write

**Extended in 1.7.0.** If a write may have reached iBroadcast but its response is
lost or unusable, Tagcast starts a safe read-back where the operation can be
identified. It does not resend the mutation. This covers the relevant playlist,
folder, cover, lyrics, album-merge and trash paths as well as ordinary saves.
Fresh conflict checks and account/session ownership still apply.

- **Checking** is pending verification, not success. Leave the check to finish.
- A matching expected read-back can confirm the resulting state. An explicit
  service rejection is a failure; a fresh conflict can block sending altogether.
- A differing, failed or interrupted read-back leaves the outcome **unknown or
  unconfirmed**. It does not prove the write failed: the service may have applied
  it later, or another client may have changed it.
- A creation without a trustworthy new playlist/folder ID stays **unknown**.
  Tagcast refreshes the catalogue, but a matching name or even matching contents
  cannot prove which creation request produced an entry. Inspect iBroadcast;
  do not create another copy merely because the response was lost.

Completed checks update the current account's library view. Old-account/session
results cannot confirm work in a replacement session. A failed check may leave
already-loaded data available for browsing, but never substitutes for the fresh
checks required before another write. Reviewed creation/import intent stays
consumed after uncertainty; reopening a checkpoint is not permission to resend it.

## If a save is unconfirmed, blocked or interrupted

Keep the result or export the available history/report. Already accepted changes are not rolled back when a later request fails.

| Displayed result | What it means | Next safe action |
| --- | --- | --- |
| **Saved** / a workflow's confirmed result | The read-back matched the intended change. | Continue; remember that each entry in a multi-record job has its own result. |
| **Checking…**, **Checking saves…**, or **Sent / checking** | A request was accepted and confirmation is still running. | Leave the check to finish. Do not start another copy of the action. Large-library checks can take time. |
| **Not confirmed**, unconfirmed or sent-but-unverified | The returned library did not confirm every intended value, or the check was interrupted. | Inspect the current value in iBroadcast. Use **Reload library**; if it still looks stale, use **Download everything again** in the connected dialog. Reopen the album/playlist to compare what actually changed before preparing anything else. |
| **Failed** | A request was refused or ended with an error. A network failure can still leave its effect uncertain. | Read the error and check current values before retrying. Earlier entries may already be saved; later metadata requests stop. |
| **Not sent** or blocked by changed data | That entry was not sent. The earlier review may no longer match the library. | Reload, inspect the affected entries and prepare a fresh review of only what remains. |
| **Not sent · setting** | The iBroadcast multi-disc setting blocked an album change. | Follow [Combine Multi-Disc Album Sets](#combine-multi-disc-album-sets), reload, then review the remaining album changes. Track changes may already have succeeded. |
| Kept, skipped, unchanged or not selected | The workflow deliberately left that entry alone. | No recovery write is needed. |

For normal metadata results, **Review the rest again →** includes failed, not-sent and setting-blocked records. It excludes confirmed and unconfirmed records. Inspect failed records first, then recheck the new before/after review; the save still validates current values. The button is not a general resume for lyrics, playlists, tags or trash.

Workflow-specific recovery remains important:

- [Metadata Cleanup](Metadata-cleanup) and [library-wide duplicate processing](Trash-and-duplicates#review-suggested-copies-across-the-library) keep account-specific reports. Resume explicitly; **Check outstanding and continue** checks interrupted intent before continuing. It does not automatically resend an uncertain request.
- [Selected-album or track trash](Trash-and-duplicates) stops later batches on errors or close. Inspect Change history and iBroadcast's trash before selecting tracks again.
- [Playlist creation and imports](Importing-playlists) must be checked in **Playlists** before recreating anything. An uncertain saved import checkpoint is retained for checking, not for resending.
- [Lyrics file import](Importing-lyrics) keeps per-track results while open. Confirmed tracks stay changed; later tracks can be unsent. Reopen a fresh review only after checking the actual lyrics.
- [Tags](Tags), [playlist edits](Playlists) and [artwork](Artwork-and-artist-images) have their own result checks. No global Undo reverses a partial job.


Artwork has its own comparison and explicit save. The current artwork is checked before uploading and applying the new image, then read back. Album covers apply to active tracks; Undo retains previous artwork IDs per track and restores the available previous images.

## Combine Multi-Disc Album Sets

**Keep this iBroadcast setting off.** Tagcast groups the discs itself while retaining the separate album records needed to save changes. You can change the setting on [media.ibroadcast.com](https://media.ibroadcast.com/), then reload your library in Tagcast.

- **Setting off:** discs with the same title, album artist, album year and set of upload dates, and different disc numbers appear as one album in Tagcast. One card represents the set, with a CD icon per disc; its album page lists all discs, and Play/Add to queue includes them all. Duplicate disc numbers remain separate, as do different titles such as `Album (CD1)` and `Album (CD2)`.
- **Editing a set:** title, album artist, year, genres or composers apply across its discs. The review lists changes per disc because iBroadcast receives separate writes. Change a disc number individually with **Edit disc 2**, for example. A shared cover is uploaded once and applied disc by disc, with a Change history entry and available artwork Undo per disc. Each disc waits for the previous read-back.
- **Setting on:** iBroadcast combines disc records in the library it sends and refuses album changes. Tagcast warns in the review, can still save supported track changes, and marks album changes **Not sent · setting**. Turn the setting off, reload, and use **Review the rest again** in the results or Change history.

The upload-date comparison uses active tracks and calendar dates, ignoring time of day. Unknown years or dates only group with the same unknown values. Different years or dates keep albums separate; these are clues, not release identifiers. This display grouping never splits tracks already inside an iBroadcast album into separate uploads or releases.

The library cache follows this setting, so changing it triggers a fresh download. **Overview uses iBroadcast's album totals**, counting separate discs when the setting is off; the sidebar and browsing cards count Tagcast's grouped albums. These totals can therefore differ.

## Large libraries

Tagcast caches library metadata locally and sends compact album summaries to the browser. Track details load when you open an album; track search and favourites search run on the server. Browse indexes are built lazily, and group selections send album IDs so the browser can reuse the summaries.

Each library load checks iBroadcast's `lastmodified` value. If it matches, Tagcast uses memory or `~/.tagcast/library-cache.json.gz`; otherwise it downloads the library. The cache is tied to your account and the multi-disc setting, contains library metadata rather than account details, and is deleted on Disconnect.

As an earlier example measurement (not a new 0.80.0 benchmark), a tested library of roughly **286,000 tracks** required a full download of about **92 MB**, taking **20–30 seconds**, while a cached restart took about **2 seconds**. The browser received about **5 MB** of summaries for 18,000 albums. These are example measurements, not guaranteed timings; network, computer and library size affect them. Read-back after a save needs a full download, and the server held roughly **750 MB** in memory for this library.

## Limits

Tagcast does not permanently delete tracks or edit existing local music files. [Music uploads](Music-uploads) are a separate, off-by-default reviewed action. It does not send Last.fm scrobbles. Queue synchronisation and native iBroadcast play reporting are optional and off by default. Playlist changes and metadata suggestions require your review; automatic updates only notify you and do not install software.

An artist name change assigns an existing artist or creates a new one; it does not rename the original artist in place. Metadata saves stay limited to one album or albums by one album artist. Artwork Undo needs a previous image; it does not undo metadata, ratings or trash moves.

## Subtle activity feedback

Reviewed actions show a small moving bar beside their status text while
working. It is deliberately smaller than the library-loading banner. This includes
selected-album trash, Cleanup and duplicate-copy processing, metadata and artwork
saves, tag operations, CSV playlist import, and playlist/folder saves.

Album trash distinguishes checking/moving a batch from verifying its result.
**Stop after current request** remains available; the indicator stays active while
the current request and its read-back finish. After a metadata or image dialog
closes, **Checking saves…** shows the same activity cue until background read-back
finishes. Finished/error messages stay readable with the animation stopped.

Reduced-motion preferences use a still indicator. The status text remains available when the animation stops; the indicator is not a percentage or a completion confirmation.

## A confirmed composer save

This supplied capture shows a checked result, unlike the earlier review. A failed or missing response must not be read as a confirmation; inspect history and read-back before repeating any operation.

[![Track composer labels and the toast reporting Confirmed by iBroadcast: 37 records saved.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/9b47dae9ba917da0bcdfc93b8d6fa52c0c23c900/docs/screenshots/2026-11-11-manual/composer-confirmed.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/9b47dae9ba917da0bcdfc93b8d6fa52c0c23c900/docs/screenshots/2026-11-11-manual/composer-confirmed.png)

*1.7.0 maintainer capture, 11 November 2026. Track composer labels and the toast reporting Confirmed by iBroadcast: 37 records saved.*
