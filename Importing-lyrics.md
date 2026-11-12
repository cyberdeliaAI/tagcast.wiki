# Import album lyrics from LRC or TXT files

[Home](Home) › [Advanced features](Home#advanced-features)

Import ordinary lyrics text from your own files into the album's iBroadcast tracks. Saving requires Premium. Local audio files stay unchanged, and this workflow does not contact LRCLIB or read audio. For lyrics of a single track, see [Lyrics](Lyrics).

<a id="import-album-lyrics-from-lrc-or-txt-files-1"></a>

## Match, review and save

1. **Link files to tracks.** On an album, choose **⋯ → Import lyrics…**. The album's tracks appear on the left. Select or drop LRC/TXT files on the right.
   - A unique track-number and full-title match links automatically. Version text is kept, and optional disc prefixes distinguish multi-disc positions.
   - Ambiguous matches stay manual: choose a track and a file, then **Link selected track and file**. **Unlink** excludes a track, and **Remove** removes a local file from this import.

2. **Preview the text.** Select a file to preview its ordinary lyrics text. LRC timing and common metadata markers are removed; this does not add synchronised lyrics playback. The limits are 100 tracks and files, 5 MB together, 500 KB per file and 50,000 characters per text, with UTF-8 and BOM-marked UTF-16 decoding.

    [![Crazy World album tracks beside selected LRC/TXT files in the album-local lyrics importer; matching alone saves nothing.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/lyrics-import-matching.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/lyrics-import-matching.png)

    *Tagcast 1.7.0 guide capture, 11 November 2026. Crazy World album tracks beside selected LRC/TXT files in the album-local lyrics importer; matching alone saves nothing.*

3. **Review.** Choose **Review linked lyrics…**. Tagcast reads fresh native lyrics only for the linked tracks. Check **Before / After**. Existing lyrics are kept by default; to replace them, tick **Replace existing lyrics for this track** on that track. Unlinked tracks stay unchanged.

    [![The Crazy World lyrics import review with per-track Ready and Before/After disclosures; it is not save progress or a confirmed result.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/lyrics-import-review.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/lyrics-import-review.png)

    *Tagcast 1.7.0 guide capture, 11 November 2026. The Crazy World lyrics import review with per-track Ready and Before/After disclosures; it is not save progress or a confirmed result.*

4. **Save.** **Save reviewed lyrics to iBroadcast** requires Premium. Saves run one track at a time, keep other native userdata and confirm each write before continuing. **Stop after current request**, conflicts, request errors or unconfirmed results leave later tracks unsent. Uncertain saves are never retried automatically.

    [![Lyrics import during saving with the first track Saved and confirmed, the second Saving / checking and later tracks Not sent](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/2026-10-22-lyrics-import/lyrics-import-saving.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/2026-10-22-lyrics-import/lyrics-import-saving.png)

    *Earlier test interface, 22 October: one track is confirmed while the next is being checked. This is progress, not confirmation that the entire import finished.*

5. **Check the result.** Each track ends as confirmed, kept, unchanged, blocked, not sent or unconfirmed. Follow [save recovery](Saving-and-history#if-a-save-is-unconfirmed-blocked-or-interrupted) before you prepare another save.

## Good to know

- Import review avoids redundant reads by reusing reviewed snapshots. Fresh save guards, account, session and album checks, preservation of unrelated native userdata and per-track read-back all stay in force. The optimisation never skips the review or retries an uncertain save.
- Files and links stay in browser memory. Closing an unsaved import asks before discarding it, and an account, library or navigation change invalidates the draft.
- See the [full import guide](https://github.com/cyberdeliaAI/tagcast/blob/main/docs/lyrics-import.md) and the [four illustrated import steps](Screenshots#album-lyrics-import-test-captures--22-october-2026).
