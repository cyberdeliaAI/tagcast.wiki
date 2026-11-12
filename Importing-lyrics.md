# Import album lyrics from LRC or TXT files

[Home](Home) › [Advanced features](Home#advanced-features)

Import ordinary lyrics text from your own files into the album’s iBroadcast tracks. Saving requires Premium; local audio files stay unchanged.

<a id="import-album-lyrics-from-lrc-or-txt-files-1"></a>

## Match, review and save

1. On an album, choose **⋯ → Import lyrics…**. Album tracks appear on the left;
select or drop LRC/TXT files on the right. A unique track-number/full-title match
links automatically. Version text is retained and optional disc prefixes distinguish
multi-disc positions. Ambiguous matches stay manual: choose a track and a file,
then **Link selected track and file**. **Unlink** excludes a track; **Remove**
removes a local file from this import.

2. Select a file to preview ordinary lyrics text. LRC timing and common metadata
markers are removed; this does not add synchronised lyrics playback. Supports
up to 100 tracks/files, 5 MB together, 500 KB per file and 50,000 characters per
text, with UTF-8 and BOM-marked UTF-16 decoding.

    [![Crazy World album tracks beside selected LRC/TXT files in the album-local lyrics importer; matching alone saves nothing.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/lyrics-import-matching.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/lyrics-import-matching.png)

    *Tagcast 1.7.0 guide capture, 11 November 2026. Crazy World album tracks beside selected LRC/TXT files in the album-local lyrics importer; matching alone saves nothing.*

3. **Review linked lyrics…** reads fresh native lyrics only for linked tracks.
Check **Before / After**. Existing lyrics are kept by default; replacing them
requires **Replace existing lyrics for this track** on that track. Unlinked tracks
stay unchanged.

    [![The Crazy World lyrics import review with per-track Ready and Before/After disclosures; it is not save progress or a confirmed result.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/lyrics-import-review.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/lyrics-import-review.png)

    *Tagcast 1.7.0 guide capture, 11 November 2026. The Crazy World lyrics import review with per-track Ready and Before/After disclosures; it is not save progress or a confirmed result.*

4. **Save reviewed lyrics to iBroadcast** requires Premium. Saves run one track at
a time, preserve other native userdata and confirm each write before continuing.
**Stop after current request**, conflicts, request errors or unconfirmed results
leave later tracks unsent. Uncertain saves are never automatically retried.

    [![Lyrics import during saving with the first track Saved and confirmed, the second Saving / checking and later tracks Not sent](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/2026-10-22-lyrics-import/lyrics-import-saving.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/2026-10-22-lyrics-import/lyrics-import-saving.png)

    *Earlier test interface, 22 October: one track is confirmed while the next is being checked. This is progress, not confirmation that the entire import finished.*

5. Check the confirmed/kept/unchanged/blocked/not-sent/unconfirmed result for each track. Follow [save recovery](Saving-and-history#if-a-save-is-unconfirmed-blocked-or-interrupted) before preparing another save.

Import review avoids redundant reads by reusing reviewed snapshots.
Fresh save guards, account/session/album checks, preservation of unrelated native
userdata and per-track read-back remain in force. The optimization does not skip
review or retry an uncertain save.

Files and links remain in browser memory. Closing an unsaved import asks before
discarding it; account/library or navigation changes invalidate the draft. This
workflow does not contact LRCLIB, read audio or change local music files.
[Full import guide](https://github.com/cyberdeliaAI/tagcast/blob/main/docs/lyrics-import.md).

See the [four illustrated import steps](Screenshots#album-lyrics-import-test-captures--22-october-2026) and [individual track lyrics](Lyrics).
