# Import album lyrics from LRC or TXT files

[Documentation home](Home)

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

3. **Review linked lyrics…** reads fresh native lyrics only for linked tracks.
Check **Before / After**. Existing lyrics are kept by default; replacing them
requires **Replace existing lyrics for this track** on that track. Unlinked tracks
stay unchanged.

4. **Save reviewed lyrics to iBroadcast** requires Premium. Saves run one track at
a time, preserve other native userdata and confirm each write before continuing.
**Stop after current request**, conflicts, request errors or unconfirmed results
leave later tracks unsent. Uncertain saves are never automatically retried.

5. Check the confirmed/kept/unchanged/blocked/not-sent/unconfirmed result for each track. Follow [save recovery](Saving-and-history#if-a-save-is-unconfirmed-blocked-or-interrupted) before preparing another save.

Files and links remain in browser memory. Closing an unsaved import asks before
discarding it; account/library or navigation changes invalidate the draft. This
workflow does not contact LRCLIB, read audio or change local music files.
[Current screenshot](Screenshots#tagcast-0800--23-october-2026) ·
[Full import guide](https://github.com/cyberdeliaAI/tagcast/blob/main/docs/lyrics-import.md).

See the [four illustrated import steps](Screenshots#album-lyrics-import-test-captures--22-october-2026) and [individual track lyrics](Lyrics).

![Tagcast 0.80.0 lyrics import with album tracks on the left and matched LRC files on the right](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/2026-10-23/lyrics-import.jpg)

*0.80.0 matching view using a sample album; review is still required before any save.*
