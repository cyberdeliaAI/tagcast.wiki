# Compare album and track years

[Documentation home](Home) · [Metadata cleanup](Metadata-cleanup)

**Available since Tagcast 1.1.0.** Older 1.0.0 downloads do not include this comparison.

An album's release year and its track years can differ intentionally, especially
on compilations and reissues. Tagcast shows the stored values and lets you decide
what to change. It does not choose the oldest year, the most common year or the
historically correct date for you.

## 1. Find the differences

Open **Overview → Metadata health → Clean up metadata…**, choose
**Category → Album and track years**, then **Analyse years**.

Analysis uses the library already loaded in Tagcast. It does not contact metadata
providers, download audio or save anything. Search by album, artist or year, or
filter for differing, mixed, missing or invalid years. **All differences** omits
albums where every year is missing; **All years missing** shows those separately.
The results are paginated, and complete displayed disc sets stay together.

## 2. Choose exactly what should change

Each album shows its album year and the number of tracks at each stored year.

| Action | What changes |
| --- | --- |
| **Album year → track years…** | Apply the known album year to every track; leave the album year unchanged. |
| **Track year → album year…** | Apply the selected known track year to the album; leave all track years unchanged. |
| **Track year → album + all tracks…** | Apply the selected known track year to the album and every track. Tracks already at that year stay unchanged. |

For example, if the album is **2013** and its tracks are **2007** and **2013**,
choose **2007**, then **Track year → album + all tracks…** to make them all 2007.
If you want to preserve the different track years, choose the album-only action.
If the album is **1958** and all tracks are **2004**, the album-to-tracks action
can apply 1958 to the tracks instead.

Mixed track years require you to choose a year from the list. A single known track
year is preselected. Missing years are never used as a source; an explicit action
can fill missing years with the chosen known year. Invalid stored years require
manual inspection in the album editor.

[![Album and track year comparison showing mixed years, an explicit 1958 choice, and separate album-only and album-plus-all-tracks actions](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/2026-10-28-year-review/year-comparison.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/2026-10-28-year-review/year-comparison.png)

*Development example with fictional metadata, captured before 1.1.0. Choosing a
year only prepares a draft. The older 1.0.0 badge identifies the development build;
this feature is included in 1.1.0.*

## 3. Review and confirm

The action opens the normal [metadata review](Editing-metadata). Check the exact
before/after values, then explicitly confirm **Save N records to iBroadcast**.
Only changed year fields are included. Other metadata remains unchanged.

[![The normal metadata review for The Everly Brothers with proposed album and track years; this is not Cleanup's year-choice interface.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/album-year-review.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/album-year-review.png)

*Tagcast 1.7.0 guide capture, 11 November 2026. A current normal metadata year review for The Everly Brothers. This is a different album from the earlier Cleanup comparison/choice example; it does not show that choice interface or a completed save.*

The chosen action overrides the general [album-to-track year preference](Settings-and-help#metadata-editing)
for this draft only. Your saved preference stays unchanged. One action supports
one complete displayed album/set, up to **20 native discs / 500 tracks**. With
**Combine Multi-Disc Album Sets** enabled in iBroadcast, album-year actions are
blocked; track-year actions remain available. See [the existing save restriction](Saving-and-history#combine-multi-disc-album-sets).

## 4. Continue in the same comparison

The comparison stays open behind the review. After iBroadcast confirms the save,
Tagcast analyses the newly loaded library again and restores your search, filter,
page and position where possible. Resolved differences disappear; intentional or
remaining mixed years stay visible. Keyboard focus returns to the comparison.

**Checking saved years with iBroadcast…** waits for the normal full-library
read-back. This can take time for a large library. It does not mean the write is
being repeatedly sent. Cancel returns without saving; failed or uncertain saves
retain their warnings and are never retried automatically. Use
[History and recovery](Saving-and-history#if-a-save-is-unconfirmed-blocked-or-interrupted)
before deciding what to do next.

The analysis is separate from other cleanup drafts and reports. Reloading or
replacing the library/account invalidates old results. Opening this category does
not automatically analyse or change anything, and no collection-wide year fix is
performed.
