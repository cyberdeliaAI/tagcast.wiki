# Compare an album's track list

[Home](Home) › [Managing your collection](Home#managing-your-collection)

Compare an album in your library with a MusicBrainz edition to spot differences in titles, numbering and track lengths. If you want, prepare corrections for selected titles and artists in the normal metadata editor. **Comparing never writes anything.** Requires Tagcast 1.8.0 or later.

[Compare](#compare-an-album) · [Read the result](#how-to-read-the-comparison) · [Corrections](#explicit-title-and-artist-correction-drafts) · [Privacy](#privacy-and-limits) · [Technical details](#technical-details)

<a id="read-only-album-track-list-comparison"></a>
<a id="user-flow"></a>

## Compare an album

1. Open an album and choose **⋯ → Compare track list…**. Tagcast shows the complete displayed album or disc set with prefilled artist and title fields. This step makes no provider request.
2. Choose **Search MusicBrainz**. The search is explicit and the fields are editable, so a mixed album can be inspected against more than one reference. Search reads 20 editions per page, up to 200 per query. Refine the artist and title for more results. Paging keeps the query you submitted, even if you edited the fields afterwards without submitting.
3. Choose a specific edition. Tagcast never selects one automatically. Use the title and artist, date, country, formats, disc and track totals, label and catalogue number, status and disambiguation to tell editions apart. A direct HTTPS link keeps the source attribution.

Only choosing an edition reads its track list. You can replace the loaded reference with another explicit choice or search. It is not a library-wide scan and is not kept as an account cache.

## How to read the comparison

- The columns compare **displayed positions** in your complete local set with the chosen release, keeping disc and track numbering, vinyl labels, duplicate positions and titles, and version text. Tagcast never infers an audio match.
- Differences show titles, disc and track labels, and known duration differences of more than two seconds. Unknown values are identified separately, and the differences-only checkbox keeps the unknown fields too.
- A title that also appears elsewhere is only a navigation hint, not a proposed mapping. Extra displayed positions mean there is no corresponding row, not proof that a song is missing or wrong.
- The comparison sends no title, order, membership, playlist or audio change. There is no Apply or Save button, and no automatic matching or splitting. Optional explicit choices can fill a separate editor draft, as described below.

**Incomplete MusicBrainz data.** MusicBrainz can have incomplete metadata. Empty media, missing media or track positions, mismatched track counts and extra pregap or data sections are flagged as an incomplete audio track list, and the linked release stays authoritative for inspection. Those extra sections are not silently treated as ordinary audio positions. Local and reference lists are limited to 1,000 audio tracks; larger lists are rejected rather than silently compared in part. Unavailable lengths are never borrowed from recording lengths or treated as zero-length audio.

## Explicit title and artist correction drafts

For each displayed local and reference pair, **Use title** and **Use artist credits** let you adopt the reference value. Clicking confirms your own pairing; no pair or field is preselected.

- **Choose another reference track…** changes the reference for one local row, using one bounded selector with at most 1,000 options. Changing a staged pairing asks before it clears that pairing's choices.
- Duplicate positions and titles remain independent native track IDs, and the same reference track can be used more than once without deduplicating your local tracks.
- **Open corrections in editor…** transfers only the chosen, changed titles and artist fields to the existing editor. It rechecks the complete loaded album snapshot and session before and after opening the editor. It never imports numbers, years, durations, membership or album fields, and it starts no public source suggestions. Lyrics are read only when you explicitly select a track, as in the ordinary editor.
- The normal review, fresh save checks, partial or uncertain outcomes and read-back are unchanged, and you can still edit the draft before saving. Choices, mapping and drafts live in memory only; closing the comparison or replacing the reference asks before discarding them.

**How artist credits are adopted.** MusicBrainz credits arrive as separate names and join phrases, and their MusicBrainz IDs are never treated as iBroadcast IDs. The first name fills the primary track artist. Additional names add neutral artist-role credits with the supplied phrase. All existing credits, native IDs, roles and phrases, including unknown roles, are kept, and existing credits are not duplicated. A primary name that differs only in case reuses the native name. This never renames an artist globally or flattens a `feat.` string into a new artist. If structured credits are invalid or missing, artist adoption is disabled and the display string stays available for comparison. Only explicit track or recording credits enable adoption; the release-artist display text is never imported as track-artist evidence.

## Privacy and limits

Only the artist and title text you enter, or the public release ID you choose, goes to MusicBrainz over HTTPS. iBroadcast credentials, native IDs and session data are never sent. Errors stay visible and are retried only by a new explicit read, never by polling or automatic retry. MusicBrainz availability and edition completeness are external limitations, and comparison cannot establish audio identity or settle an ambiguous edition. No iBroadcast write or playlist append contract is changed, and none was tested against a real account.

<a id="technical-details"></a>
<a id="ownership-transport-and-ui"></a>
<a id="contract-references"></a>

<details>
<summary>Technical details</summary>

**Ownership, transport and UI.** Two GET-only local endpoints, `/api/tracklist/search` and `/api/tracklist/release`, keep the server's Host, Fetch Metadata and shutdown admission protections. They need an active client, a loaded library, an available album and a current playback session. They never call `_current()`, download or refresh the iBroadcast library, read audio, prepare a review or mutate anything. Client, account, session, library identity and the album snapshot are captured and rechecked around the public I/O. MusicBrainz's source switch is checked before and after the request. The Studio lock is not held during network and pacing waits, and the uncertain-write, read-back and fresh-write checks are untouched.

**Public requests.** Only the entered artist and title search and the public release ID go to fixed MusicBrainz HTTPS endpoints. Release IDs are validated UUIDs, and remote fields and links are bounded and allow-listed. The existing User-Agent, shared host pacing and bounded public HTTP cache are reused. Closing, navigation, replacement or source changes discard the local comparison data and invalidate late replies. A provider read already in progress can finish within its existing timeout; closing does not start another request.

**Dialog behaviour.** The dialog keeps its input drafts through language and appearance changes, ordinary playback, the same audio element, history and scrolling. All six languages include its labels, status and errors. Escape and Close return focus and scroll only to the same, still-current album, and navigation, account or library invalidation never restores an old scroll position. Local Help explains search privacy, edition selection and positional observations.

**Contract references.**

- [MusicBrainz Release](https://musicbrainz.org/doc/Release): editions and ordered media track lists are distinct from a release group, and lists may be incomplete.
- [MusicBrainz API](https://musicbrainz.org/doc/MusicBrainz_API): an explicit release search with limit and offset, then a release lookup with `recordings artist-credits labels`.

</details>

[Home](Home) · [Tagcast 1.8.0 release notes](https://github.com/cyberdeliaAI/tagcast/releases/tag/v1.8.0)
