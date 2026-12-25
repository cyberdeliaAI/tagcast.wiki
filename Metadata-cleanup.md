# Reviewed metadata cleanup

[Home](Home) › [Cleaning and organising](Home#cleaning-and-organising)

Use Cleanup for explicitly reviewed label changes across the library. It stays separate from normal one-album [metadata editing](Editing-metadata).

**Before album-artist cleanup:** turn off **Combine Multi-Disc Album Sets** in iBroadcast and reload Tagcast. [Why this matters](Multi-disc-albums). This restriction concerns album-artist writes; it is not a blanket ban on genre or track cleanup.

A preview makes no changes. Review the selected albums and approve processing explicitly. Jobs are not transactional and have no automatic batch Undo. Export the report, and read [recovery guidance](Saving-and-history#if-a-save-is-unconfirmed-blocked-or-interrupted), before you resume an interrupted job.

[Batch cleanup](#batch-metadata-cleanup) · [Featured artists](#featured-artists-in-track-titles) · [Saved rules](#saved-rules) · [Album and track years](#album-and-track-years) · [Split combined album artists](#split-combined-album-artists-in-cleanup)

## Batch metadata cleanup

1. Open **Health → Clean up metadata…**, or use the shortcut in the **Combined genres** album filter.
2. Prepare a library-wide preview for combined genres, album artists, track artists or composers.
   - The separate **Review genre labels** category lets you choose one exact stored label and enter its replacements, one per line, without guessing slash or comma separators.
   - **Remove this label from matching tracks** explicitly removes only that label. Other genres are kept, and the genre is cleared when it was the only one.
3. Exclude albums, then approve and start.

Changes are saved to iBroadcast in checked batches, with progress, stop and resume, and a downloadable before and after report.

- Semicolon cleanup splits only `;`. Slashes, commas and ampersands are kept.
- Each batch contains at most **200 tracks from 20 displayed albums** and is read back before the next batch. Conflicts, request errors or unconfirmed writes stop the job. Resume is explicit and rechecks the current values.
- Preparing a preview saves nothing. See the [cleanup instructions](https://github.com/cyberdeliaAI/tagcast/blob/main/docs/metadata-cleanup.md) for the complete steps, exact genre replacement and recovery.

## Featured artists in track titles

This category finds titles that end with a marked guest, such as `Song (feat. Guest)`, `Song [ft. Guest]` or `Song feat. Guest`. After your approval the title becomes `Song`, and the guest becomes an additional artist credit with the phrase `feat.`

- If the guest already has a performer credit, only the title changes.
- A guest who is not in your library yet becomes a new artist. The preview marks those names, so check their spelling.
- Titles that may name several artists, such as `Song (feat. A & B)`, are left alone unless that whole text is an artist in your library. The preview lists them, so you can correct them in the track editor.

There is no batch Undo. Start with a few albums, check the result, and then continue.

## Saved rules

**Save as rule** keeps the chosen category, or a genre label with its replacements, for your account. The next time you open Clean up metadata, each rule shows how many tracks it would change in the loaded library, for example after new uploads. **Prepare preview** opens the normal preview; you still review, approve and start it yourself.

Rules stay on this computer. Removing a rule does not change your library.

<a id="album-and-track-years-next-release"></a>

## Album and track years

The **Album and track years** category compares the loaded library and shows different, mixed and missing years. Choose one album and explicitly apply its album year to the tracks, a known track year to the album, or a known track year to both. The usual review and save checks remain required. The comparison stays open and refreshes after the confirmed read-back, and other cleanup drafts stay separate.

See the illustrated [album and track years guide](Album-and-track-years).

## Split combined album artists in Cleanup

1. Open **Health → Clean up metadata…**, choose **Album artists**, then **Prepare preview**. This reads the complete active native library. It does not write to iBroadcast or use a CSV export.
2. Check the preview. Only semicolons split names; commas, slashes and ampersands stay intact. For `Caetano Veloso;Gal Costa`, the preview shows **Primary: Caetano Veloso** and **Additional: Gal Costa**. Review every proposed disc.
3. Exclude albums to keep their entire displayed sets, tick the approval box, then choose **Start selected albums**.

**What is preserved.** Existing separate album artist IDs, roles and credit phrases are kept, and an already separate credit takes precedence over a duplicate generated from the primary name. Combined additional performer credits can also be split, preserving their roles and phrases. Track artists, track credits and other metadata stay unchanged.

**How it is written.** Writes use each original disc's native album ID, followed by read-back. Processing stops on conflicts, request errors or unconfirmed results. Stop and resume and the JSON report export remain available. Progress counts disc records, while the selection shows the affected tracks. No normal metadata History entry or automatic batch Undo is added.

**Earlier-interface example (0.70.0 development build, 18 October 2026):** an approved album-artist cleanup run. Confirmed discs have been read back; **Sent / checking** discs are still awaiting confirmation.

![Album artist cleanup running with separate primary and additional names and checked disc progress](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/cleanup-album-artists-running.png)

**iBroadcast's display option.** The **Show Additional Artists and Composers** option in iBroadcast may stay off. It does not remove saved credits or gate Tagcast's native reads. New names split from the primary field use the **Artist** role, which iBroadcast treats as another main artist even with additional roles hidden. Other roles, such as Composer, may be hidden in iBroadcast while remaining available in Tagcast.

**Safeguards.** **For album-artist cleanup, Combine Multi-Disc Album Sets must be disabled in iBroadcast.** Tagcast checks this setting, the complete active disc membership, the album identity and the artist names and IDs before writing. Batches affect at most **200 tracks / 20 displayed albums**, and a native disc of more than 200 tracks must be edited individually. Invalid names, duplicate primary credits and more than 100 additional credits are blocked visibly. Nothing starts automatically when you open Cleanup or prepare a preview.

See the [detailed cleanup instructions](https://github.com/cyberdeliaAI/tagcast/blob/main/docs/metadata-cleanup.md).

## Possible missing guest credits

Open **Health → Artist cleanup…** and choose **Analyse guest credits**. Tagcast reads the loaded library for explicit credits such as `(feat. Artist)` in track titles. It lists possible omissions by album when the named guest matches one existing artist and has no matching track credit.

Choose **Open track editor** to inspect a result. Changes use the standard review and save. Run the analysis again after the library changes.
