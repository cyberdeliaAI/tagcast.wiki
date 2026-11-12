# Read-only album track-list comparison

Tagcast 1.8.0 offers **Compare track list…** in the album's More menu.

## User flow

Opening shows the already loaded complete displayed album/disc set and prefilled
artist/title fields. It makes no comparison/provider request. **Search MusicBrainz**
is explicit and editable, so a mixed album can be inspected against more than one
reference. No edition is selected automatically. Choose a specific release using
its title/artist, date, country, formats, disc/track totals, label/catalogue number,
status and disambiguation. A direct HTTPS link retains source attribution.

Search reads 20 editions per page, up to 200 per query. Refine the artist/title for
more results. Paging retains the submitted query even if the input fields were
edited without submitting. Only choosing an edition reads its track list. The
loaded reference can be replaced by another explicit choice/search; it is not a
library-wide scan or a retained account cache.

The columns compare displayed positions in the complete local set and chosen
release, retaining disc/track numbering, vinyl labels, duplicate positions/titles
and version text. They never infer an audio match. Differences show titles,
disc/track labels and known duration differences over two seconds. Unknown values
are identified separately. A title also appearing elsewhere is only a navigation
observation, not a proposed mapping. Extra displayed positions mean there is no
corresponding row, not proof of a missing/wrong song. The differences-only checkbox
also retains unknown fields. No title, order, membership, playlist or audio changes
are sent by comparison. There is no Apply/Save button or automatic matching/splitting.
Optional explicit field choices can fill a separate editor draft, as described below.

MusicBrainz can have incomplete metadata. Empty media, missing media/track positions, mismatched
track counts and additional pregap/data sections are flagged as an incomplete audio
track list; the linked release remains authoritative for inspection. Those additional
sections are not silently treated as ordinary audio positions. Native and reference
lists are limited to 1,000 audio tracks; oversized lists are rejected rather than
silently compared in part. Unavailable lengths are not borrowed from recording
lengths or interpreted as zero-length audio.

## Ownership, transport and UI

Two GET-only local endpoints, `/api/tracklist/search` and `/api/tracklist/release`,
retain the server's Host/Fetch Metadata/shutdown admission protections. They require
an active client, loaded library, available album and current playback session.
They never call `_current()`, download/refresh the iBroadcast library, read audio,
prepare a review or mutate anything. Capture/recheck client, account, session,
library identity and the album snapshot around public I/O. MusicBrainz's source
switch is checked before and after the request. The Studio lock is not held during
network/pacing waits. Uncertain-write/read-back and fresh-write checks are untouched.

Only the entered public artist/title search and public release ID go to fixed
MusicBrainz HTTPS endpoints, without iBroadcast credentials, native IDs or session
data. Release IDs are validated UUIDs; remote fields/links are bounded and
whitelisted. Reuse the existing User-Agent, shared host pacing and bounded public
HTTP cache. Errors are visible/retryable by a new explicit read, never polled or
retried automatically. Closing/navigation/replacement/source changes discard local
comparison data and invalidate late replies. A provider read already in progress
can finish within its existing timeout; closing does not create another request.

The modal preserves input drafts on language/appearance changes, ordinary playback,
the same audio element, history and scrolling. All six languages include its labels,
status and errors. Escape/Close return focus and scroll only to the same still-current
album. Navigation/account/library invalidation never restores an old scroll position.
Local Help explains search privacy, edition selection and positional observations.

## Contract references

- [MusicBrainz Release](https://musicbrainz.org/doc/Release): editions and ordered
  media track lists are distinct from a release group; lists may be incomplete.
- [MusicBrainz API](https://musicbrainz.org/doc/MusicBrainz_API): explicit release
  search with limit/offset, then release lookup with `recordings artist-credits labels`.

No iBroadcast write or playlist append contract is changed or tested against a real
account. Public service availability and data quality remain external limitations.


## Explicit title and artist correction drafts

Tagcast 1.8.0 offers **Use title** and **Use artist
credits** for each displayed local/reference pair. Clicking confirms the user's own
pairing; no pair or field is preselected. **Choose another reference track…** changes
one local row's reference with one bounded selector (at most 1,000 options, never a
selector per row). Changing a staged pairing asks before clearing its choices.
Duplicate positions/titles remain independent native track IDs. The same reference
can be explicitly used more than once without deduplicating local tracks.

**Open corrections in editor…** transfers only chosen changed titles and artist
fields. It rechecks the complete loaded album/set snapshot and session before and
after opening the existing editor. It never imports numbers, years, durations,
membership or album fields. No public source suggestions start on this handoff;
initial lyrics reads are deferred until explicit track selection, which retains
the ordinary editor's lazy native-lyrics behavior.
Normal review, fresh save checks, partial/uncertain outcomes and read-back are
unchanged. Choices, mapping and drafts are memory-only; closing/replacing a chosen
reference asks before discarding, while invalid ownership clears stale work.

MusicBrainz artist credits are returned as bounded separate names/join phrases,
without treating public MusicBrainz IDs as native iBroadcast IDs. The first name
fills the primary track artist; additional names add neutral artist-role credits
with the supplied phrase. All existing credits, native IDs, roles and phrases are
kept, including unknown roles. Existing artist credits are not duplicated and
case-only primary names reuse the native name. This operation does not globally
rename artists or flatten a `feat.` display string into one new artist. Invalid or
missing structured credits disable artist adoption; the display string stays
available for comparison. Only explicit track/recording credits enable adoption;
the release-artist display fallback is never imported as track-artist evidence.
The ordinary review remains editable before saving.


[Documentation home](Home) · [Tagcast 1.8.0 release notes](https://github.com/cyberdeliaAI/tagcast/releases/tag/v1.8.0)
