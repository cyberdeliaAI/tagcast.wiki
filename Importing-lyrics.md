# Import album lyrics from LRC or TXT files

[Documentation home](Home)

Available in Tagcast 0.80.0. Open an album and choose **⋯ → Import lyrics…**. Album tracks stay on the left and the selected files on the right.

## Import album lyrics from LRC or TXT files

On an album, choose **⋯ → Import lyrics…**. Album tracks appear on the left;
select or drop LRC/TXT files on the right. A unique track-number/full-title match
links automatically. Version text is retained and optional disc prefixes distinguish
multi-disc positions. Ambiguous matches stay manual: choose a track and a file,
then **Link selected track and file**. **Unlink** excludes a track; **Remove**
removes a local file from this import.

Select a file to preview ordinary lyrics text. LRC timing and common metadata
markers are removed; this does not add synchronised lyrics playback. Supports
up to 100 tracks/files, 5 MB together, 500 KB per file and 50,000 characters per
text, with UTF-8 and BOM-marked UTF-16 decoding.

**Review linked lyrics…** reads fresh native lyrics only for linked tracks.
Check **Before / After**. Existing lyrics are kept by default; replacing them
requires **Replace existing lyrics for this track** on that track. Unlinked tracks
stay unchanged.

**Save reviewed lyrics to iBroadcast** requires Premium. Saves run one track at
a time, preserve other native userdata and confirm each write before continuing.
**Stop after current request**, conflicts, request errors or unconfirmed results
leave later tracks unsent. Uncertain saves are never automatically retried.

Files and links remain in browser memory. Closing an unsaved import asks before
discarding it; account/library or navigation changes invalidate the draft. This
workflow does not contact LRCLIB, read audio or change local music files.
[Current screenshot](Screenshots#tagcast-0800--23-october-2026) ·
[Full import guide](https://github.com/cyberdeliaAI/tagcast/blob/main/docs/lyrics-import.md).

See the [four illustrated import steps](Screenshots#album-lyrics-import-test-captures--22-october-2026) and [individual track lyrics](Lyrics).
