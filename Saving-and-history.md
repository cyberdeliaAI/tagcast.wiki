# Saving, history and recovery

<a id="saving-and-history"></a>

[Home](Home) › [Cleaning and organising](Home#cleaning-and-organising)

This page explains how Tagcast saves changes to iBroadcast, how to read the result, and what to do when a save is not confirmed. Other guides link here instead of repeating these rules.

[How saving stays safe](#how-saving-stays-safe) · [Change history](#overview-and-change-history) · [Unconfirmed or interrupted saves](#if-a-save-is-unconfirmed-blocked-or-interrupted) · [Automatic retries](#automatic-retries) · [Check again](#check-again) · [Read-back](#read-back-after-an-uncertain-write) · [Limits](#limits)

See [what is saved where](Whats-saved-where) for iBroadcast changes, local favourites, remembered queues and browser history.

## How saving stays safe

1. **Conflict check.** The server compares your library with iBroadcast and checks every **before** value. If something changed since you loaded it, the conflicting save is blocked and you are asked to reload. If iBroadcast reports no change, the in-memory copy is used; otherwise the library is downloaded first.
2. **Artist names.** A name is matched to an existing artist by exact name first. A case-insensitive match is reused only when it identifies a single artist. Otherwise the new name is flagged in the review and created only when you save. Check spelling and capitalisation to avoid unwanted near-duplicates.
3. **Only changes are sent.** Only changed, supported fields are sent. Saves are **not transactional**: if a request fails, later metadata requests stop, but earlier accepted changes may already have been applied.
4. **Read-back.** A fresh library download verifies the accepted writes. This runs in the background and is shown as **Checking…**. Change history distinguishes confirmed saves, sent but unconfirmed changes, failures, blocked changes and requests that were not sent.

Closing the editor with Escape, **×** or **Cancel** asks first when you have changes that were not reviewed. Reloading the library asks too.

Refusals and errors are shown in the results and in Change history, and are logged in the terminal and in `~/.tagcast/tagcast.log`. A request error stops later metadata writes. Read the retry and recovery rules below before repeating a change.

[![Before/After review of album and track years and genres, with an explicit Save button; this is not a confirmed save.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/8428a6238f6e11f86d7dcdf834f7e51c6dffc10c/docs/screenshots/2026-11-11-interface/metadata-review.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/8428a6238f6e11f86d7dcdf834f7e51c6dffc10c/docs/screenshots/2026-11-11-interface/metadata-review.png)

*Tagcast 1.7.0 Before/After review for Back On Top: proposed year and genre changes, with the explicit Save button. This is a review, not a saved or confirmed result.*

<a id="a-confirmed-composer-save"></a>

[![Track composer labels and the toast reporting Confirmed by iBroadcast: 37 records saved.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/9b47dae9ba917da0bcdfc93b8d6fa52c0c23c900/docs/screenshots/2026-11-11-manual/composer-confirmed.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/9b47dae9ba917da0bcdfc93b8d6fa52c0c23c900/docs/screenshots/2026-11-11-manual/composer-confirmed.png)

*1.7.0 maintainer capture, 11 November 2026. A checked result, unlike the review above: track composer labels and the toast reporting Confirmed by iBroadcast: 37 records saved. A failed or missing response must never be read as a confirmation.*

## Overview and Change history

**Change history** stores your saves and their results in this browser or desktop profile. The newest **300 iBroadcast entries** are kept across reloads; older entries drop out. It is not a complete iBroadcast audit log.

- It belongs to this browser and local address, including the port. Another browser, profile or port has its own history, and clearing site data removes it. Export a copy before clearing data or switching profiles.
- **Export changes** and **Clear change history…** are directly below the heading, above the entries. Export downloads the history as JSON. **Clear change history** asks for confirmation and removes the local entries, including their artwork Undo information. It does not revert anything saved in iBroadcast. Clearing is available once ongoing saves and read-back checks finish.
- [Overview](Overview-and-metadata-health) shows read-only library totals and metadata health. These are separate from Change history.

[![Change history with export and clear controls above entries, including ongoing Checking results.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/440199a359fd2df2fd615e3222fb36afbc13427c/docs/screenshots/2026-11-13-1.9.0/change-history.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/440199a359fd2df2fd615e3222fb36afbc13427c/docs/screenshots/2026-11-13-1.9.0/change-history.png)

*Tagcast 1.9.0, 13 November 2026. The actions stay above the entries. Some results are still Checking; these are not confirmed saves.*

<details>
<summary>Earlier 1.7.0 Change history layout</summary>

[![Change history for Back On Top with Saved labels on the album and track changes, including the displayed year and genre changes.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/change-history.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/change-history.png)

*Tagcast 1.7.0 guide capture, 11 November 2026. Change history for Back On Top with Saved labels on the album and track changes, including the displayed year and genre changes.*

</details>

## Check again

When a change stays **Not confirmed**, Change history shows **Check again**. It downloads your library once and compares every unconfirmed change with it. Nothing is sent to iBroadcast.

- A change whose new values are in the library becomes **Saved**.
- A change that still has the old value becomes **Failed**. You can prepare it again.
- Anything else stays **Not confirmed**, with the current value beside it. This happens when a value differs from both the old and the new one, when the item left the library, or when it cannot be identified with certainty.

## If a save is unconfirmed, blocked or interrupted

Keep the result, or export the available history or report. Changes that were already accepted are not rolled back when a later request fails.

| Displayed result | What it means | Next safe action |
|---|---|---|
| **Saved** / a workflow's confirmed result | The read-back matched the intended change. | Continue. Each entry in a multi-record job has its own result. |
| **Checking…**, **Checking saves…**, **Sent / checking** | A request was accepted and confirmation is still running. | Leave the check to finish. Do not start another copy of the action. Large-library checks can take time. |
| **Not confirmed**, unconfirmed or sent-but-unverified | The returned library did not confirm every intended value, or the check was interrupted. | Use [Check again](#check-again) in Change history, or inspect the current value in iBroadcast. Use **Reload library**; if it still looks stale, use **Download everything again** in the connected dialog. Reopen the album or playlist to compare what actually changed before you prepare anything else. |
| **Failed** | A request was refused or ended with an error. A network failure can still leave its effect uncertain. | Read the error and check the current values before retrying. Earlier entries may already be saved; later metadata requests stop. |
| **Not sent**, or blocked by changed data | That entry was not sent. The earlier review may no longer match the library. | Reload, inspect the affected entries and prepare a fresh review of only what remains. |
| **Not sent · setting** | The iBroadcast multi-disc setting blocked an album change. | Follow [Multi-disc albums](Multi-disc-albums), reload, then review the remaining album changes. Track changes may already have succeeded. |
| Kept, skipped, unchanged or not selected | The workflow deliberately left that entry alone. | No recovery write is needed. |

For ordinary metadata results, **Review the rest again →** includes failed, not-sent and setting-blocked records. It leaves out confirmed and unconfirmed records. Inspect failed records first, then check the new before/after review; the save still validates current values. The button is not a general resume for lyrics, playlists, tags or trash.

**Workflow-specific recovery:**

- [Metadata Cleanup](Metadata-cleanup) and [library-wide duplicate processing](Trash-and-duplicates#review-suggested-copies-across-the-library) keep account-specific reports. Resume explicitly. **Check outstanding and continue** checks interrupted intent before continuing and does not resend an uncertain request.
- [Selected-album or track trash](Trash-and-duplicates) stops later batches on errors or when closed. Inspect Change history and iBroadcast's trash before selecting tracks again.
- [Playlist creation and imports](Importing-playlists) must be checked in **Playlists** before you recreate anything. An uncertain saved import checkpoint is kept for checking, not for resending.
- [Lyrics file import](Importing-lyrics) keeps per-track results while open. Confirmed tracks stay changed; later tracks can be unsent. Reopen a fresh review only after checking the actual lyrics.
- [Tags](Tags), [playlist edits](Playlists) and [artwork](Artwork-and-artist-images) have their own result checks. No global Undo reverses a partial job.

**Artwork** has its own comparison and explicit save. The current artwork is checked before the new image is uploaded and applied, then read back. Album covers apply to active tracks. Undo keeps the previous artwork IDs per track and restores the available previous images.

## Automatic retries

Mutating requests are **sent once**. A timeout, HTTP 429/5xx or unusable reply can mean the change was applied, so Tagcast never blindly sends that mutation again. This covers ordinary metadata and Cleanup, ratings, artwork assignments, playlist changes, tags, lyrics, trash, album merging and play reporting.

Ordinary metadata saves stop later requests and check the attempted values against a fresh library. A matching result can be confirmed; a mismatch or failed read-back stays unconfirmed. Other reviewed workflows keep their own partial or uncertain result handling. A lost response alone is neither a success nor a definite failure, and read-back establishes current values without making remote saves transactional.

Safe reads of the library, status, artwork and userdata can retry within bounds, after 2 and 6 seconds. An explicit authentication rejection can refresh the sign-in separately. An image upload with a lost reply is not repeated or assigned automatically.

**Do not immediately repeat an uncertain save by hand.** Inspect the current library, then make a fresh review and conflict check before another change.

<details>
<summary>Earlier public releases (0.80.0–0.85.1)</summary>

These downloads predate the send-once transport correction in 1.0.0. The following behaviour is kept for users who have not upgraded.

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

If a write may have reached iBroadcast but its response is lost or unusable, Tagcast starts a safe read-back wherever the operation can be identified. It does not resend the mutation. This covers the relevant playlist, folder, cover, lyrics, album-merge and trash paths as well as ordinary saves. Fresh conflict checks and account and session ownership still apply.

- **Checking** means verification is pending, not success. Leave the check to finish.
- A matching expected read-back can confirm the resulting state. An explicit service rejection is a failure, and a fresh conflict can block sending altogether.
- A differing, failed or interrupted read-back leaves the outcome **unknown or unconfirmed**. It does not prove the write failed: the service may have applied it later, or another client may have changed it.
- A creation without a trustworthy new playlist or folder ID stays **unknown**. Tagcast refreshes the catalogue, but a matching name or even matching contents cannot prove which creation request produced an entry. Inspect iBroadcast and do not create another copy merely because the response was lost.

Completed checks update the current account's library view. Results from an old account or session cannot confirm work in a replacement session. A failed check may leave already-loaded data available for browsing, but it never replaces the fresh checks required before another write. Reviewed creation or import intent stays consumed after uncertainty; reopening a checkpoint is not permission to resend it.

## Limits

Tagcast does not permanently delete tracks or edit existing local music files. [Music uploads](Music-uploads) are a separate, off-by-default reviewed action. Tagcast does not send Last.fm scrobbles. Queue synchronisation and native iBroadcast play reporting are optional and off by default. Playlist changes and metadata suggestions need your review, and automatic updates only notify you.

An artist name change assigns an existing artist or creates a new one; it does not rename the original artist in place. Metadata saves are limited to one album, or the albums of one album artist. Artwork Undo needs a previous image and does not undo metadata, ratings or trash moves.

## Activity feedback

<a id="subtle-activity-feedback"></a>

Reviewed actions show a small moving bar beside their status text while they work. It is deliberately smaller than the library-loading banner. It appears for selected-album trash, Cleanup and duplicate-copy processing, metadata and artwork saves, tag operations, CSV playlist import, and playlist and folder saves.

Album trash distinguishes checking or moving a batch from verifying its result. **Stop after current request** stays available, and the indicator stays active while the current request and its read-back finish. After a metadata or image dialog closes, **Checking saves…** shows the same cue until the background read-back finishes. Finished and error messages stay readable with the animation stopped. With a reduced-motion preference the indicator is still. The bar is not a percentage or a completion confirmation.

## Incomplete creations

A multi-step save can create an artist, upload artwork or create a split destination before a later step fails. Results and Change history/export now report known creations or uncertain outcomes when available. A reported object may remain in iBroadcast; the message is not proof that it is unused.

Tagcast does not automatically delete these objects, roll back other changes or repeat an uncertain request. Inspect iBroadcast before deciding what to do next. These diagnostics do not change the existing per-track lyrics checks, metadata reviews or read-back rules.

## Combine Multi-Disc Album Sets

This explanation has its own page: [Multi-disc albums](Multi-disc-albums). Both states are supported; keep the iBroadcast setting **off for full album editing**, reload Tagcast after changing it, and expect Overview totals to differ from grouped sidebar counts. Combining on retains browsing, playback and supported track edits, with the documented album restrictions.

## Large libraries

This explanation moved to [Connecting to iBroadcast](Connecting-to-iBroadcast#large-libraries).
