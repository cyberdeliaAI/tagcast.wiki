# Trash and duplicate copies

[Home](Home) › [Cleaning and organising](Home#cleaning-and-organising)

Remove unwanted tracks or duplicate copies by moving them to iBroadcast's trash. Every trash operation has its own review. Metadata can suggest copies, but it cannot establish audio identity or sound quality. Tagcast never permanently deletes music, and it never changes your local music files.

[Empty trash](#empty-the-ibroadcast-trash) · [One album](#move-tracks-to-trash) · [Compare years](#compare-track-years-before-trashing) · [Complete albums](#move-complete-albums-to-trash) · [Library-wide suggestions](#review-suggested-copies-across-the-library) · [Interrupted results](Saving-and-history#if-a-save-is-unconfirmed-blocked-or-interrupted)

## Empty the iBroadcast trash

1. Open **Settings → Data & files → Review iBroadcast trash…**. This explicitly checks the current library revision and shows the trashed tracks, 50 per page. Opening Settings alone does not read or empty the trash.
2. Review the list, tick the acknowledgement, then choose **Empty trash…** and accept the extra confirmation. This empties the entire reviewed iBroadcast trash; it is separate from selecting tracks to move there.
3. Wait for the fresh library read-back. Tagcast records confirmed or unconfirmed results in Change history and its export. It never automatically repeats an uncertain request, and there is no Undo or resend action for emptying.

Before sending, Tagcast checks the revision again and rejects a changed trash snapshot. A matching current library is reused; a changed or unknown revision requires a download. A fresh read-back still follows the request even at an unchanged revision. For a large library that final read can take a while, regardless of the number of trashed tracks. Reviews expire after 15 minutes and are limited to 10,000 tracks; use iBroadcast for a larger trash.

**This is not permanent deletion.** iBroadcast moves emptied files to **Unavailable Files** in its Track Dashboard, where they may still count toward storage. Restoration and permanent Dashboard deletion remain in iBroadcast. Tagcast never deletes local music files. See [save and read-back safeguards](Saving-and-history).

## Move tracks to trash

To find candidates, use **Albums → Filters → Duplicate tracks**. It detects repeated positive track numbers on one disc, such as `1, 1, 2, 3, 4, 4`, even when the titles differ. Then follow three reviewed steps:

1. **Open the album and choose ⋯ → Move to trash….** **Duplicated** appears on album cards, list rows and tracks with repeated positive track numbers on the same disc, even when titles differ. Hover over a track badge for the matching reason. Checkboxes appear beside the tracks. Nothing is sent yet.

2. **Select the copies you want to remove.** Nothing is preselected.
   - Track years, upload dates and times, and the labels **Suggested keep**, **Suggested trash** and **Compare manually** help you compare copies. **Upload dates and formats** groups the tracks by day and format on each disc, so two uploads of ten tracks are easier to tell apart.
   - **Select suggested copies** prefers FLAC over MP3, then the newest upload within the same format.
   - **Select extra copies** selects each matching title after the first on its disc, whatever its format or date. It leaves differing titles unselected, so you can compare and select those yourself. The first matching copy stays unselected.
   - Tick tracks individually, and change the selection if you prefer to keep another copy. Listen and compare the displayed duration and file format where available. **Select all** selects the entire album, including tracks without duplicates. The bar shows the selected track count.

3. **Choose Review → and confirm the list.** Check the titles and the count, then choose **Move N tracks to the trash**. Use **Cancel** while selecting, or **Keep them** in the review, to leave the tracks unchanged.

**What happens next.** Tagcast first checks that the selected tracks are still active on their albums, then moves them to **iBroadcast's trash** and reads the result back. Wait for the checking to finish; **Change history** shows the result. The tracks leave the active library in Tagcast and in other iBroadcast apps. Restore them through **iBroadcast's trash**, because Tagcast cannot restore them. An album disappears from Tagcast when it has no active tracks left.

### How copies are compared

- The stricter title comparison ignores case, spacing and quotation marks. For example, `Red Shoes (from the "Dumplin'" Original Motion Picture Soundtrack)` and `Red Shoes (from the Dumplin' Original Motion Picture Soundtrack)` match at the same track number on the same disc, and straight and curly apostrophes also match.
- Version text such as `(Live)` or `(Radio Edit)` stays part of the comparison. At a repeated track number, differing versions get the **Duplicated** label and need manual selection. They are never selected automatically as extra copies.
- A repeated title at track 1 and track 17, or on separate discs, is not a duplicate. Missing track numbers are not matched.
- Audio files and recording quality are not compared. The format preference does not prove recording quality or audio identity.
- The suggestions compare only repeated positive positions on the same disc. Different artists, durations that differ by more than two seconds, unknown or incomparable formats, missing dates and tied newest uploads can need manual comparison. Different titles are flagged even when duration and artist agree. The suggestion keeps unresolved preferred copies and never chooses an arbitrary winner. **Select extra copies** keeps its own, stricter title rule and keeps the first copy.

<details>
<summary><b>Step-by-step screenshots: remove duplicate tracks</b></summary>

**1. Open ⋯ → Move to trash… on the album.** Opening this menu does not select tracks or send a change.

[![The album More menu with Check album lyrics, Import lyrics, Download album, Split album and Move to trash choices.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/album-more-menu.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/album-more-menu.png)

*Tagcast 1.7.0 guide capture, 11 November 2026. The album More menu with Check album lyrics, Import lyrics, Download album, Split album and Move to trash choices.*

**2. Compare repeated track positions.** The Faithless example shows Duplicated badges even when title text or artist credits differ.

![Faithless tracks with Duplicated badges on repeated track numbers and different title or artist credits](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/duplicate-track-positions.png)

**3. Check uncertain copies manually.** Upload timestamps and file formats remain visible. Different artist credits are marked **Compare manually**; the checked rows below were chosen by the user, not by an automatic suggestion.

![Manual track selection with upload timestamps, FLAC formats and Compare manually notices for different artist credits](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/duplicate-tracks-manual.png)

**4. Choose Review → before confirming.** Review the exact tracks and count. Only **Move N tracks to the trash** sends the change; **Keep them** closes the review.

**Automatic suggestions — earlier interface.** This retained BOF Anna example shows upload groups and four suggested copies selected for review. The earlier interface is retained to illustrate the suggestion controls; it is not a new live run.

![Earlier-interface duplicate selection showing upload-date groups and Select suggested copies on BOF Anna](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/duplicate-tracks-upload-suggestions.png)

**Final review — earlier interface.** This retained example lists fourteen selected tracks and the explicit confirmation button. The interface styling is older; the review and confirmation steps remain the same.

![Earlier-interface review of fourteen selected tracks with Keep them and the final Move tracks to trash button](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/duplicate-tracks-review.png)

</details>

## Compare track years before trashing

The track's own stored release year appears beside its upload date in the selection and in the final review. Unknown or invalid years stay unknown, and the album year is never substituted.

- When a known year belongs to more than half of all tracks on the same original disc, tracks with other known years get **Less common year**. The optional **Select different years** button selects those tracks explicitly, and you can adjust the selection before reviewing.
- Separate original discs are compared separately, including in a combined album view. Ties and unknown years are not guessed.
- This is a comparison aid, not a duplicate or deletion verdict. Live recordings, bonus tracks and reissues can legitimately have another year, and it can also flag a track without a repeated number. Opening the view never selects or removes music, and the format and date duplicate suggestions stay separate.

## Move complete albums to trash

1. In **Albums**, use any filter, such as **1–2 tracks**. Choose **Select**, then tick albums in the grid or list, or choose **Select all N matching** in the selection bar.
2. Choose **Move selected albums to trash…**. Albums by different artists can be selected together, and the same action is available on an artist's page.
3. Check the review, which lists every album and lets you expand its tracks, then confirm once.

- Selections survive paging and filter changes. The selection count flags albums outside the current results, and **×** clears the whole selection.
- Larger selections run in batches of up to 20 displayed albums / 500 tracks. Tagcast checks the complete membership and reads back each batch before continuing.
- Stop, or close the review, to prevent later batches. Changed albums or unconfirmed results stop processing. Results go to Change history, and restarting never resumes the operation automatically.
- A single album or set above 500 tracks needs smaller track selections from its album page.

## Review suggested copies across the library

To find candidate albums, open **Albums** and choose **Filters → Duplicate tracks**. Open an album to inspect its tracks. For many albums at once:

1. On that page, choose **Review suggested copies across all albums…**.
2. Choose **Analyse all albums**. This prepares a local draft with the same format and date rules as **Select suggested copies**, across the entire library regardless of search or pagination. Opening the dialog only reads its saved report.
3. Expand an album to compare each proposed copy with the retained copies. Uncheck an album, or an individual proposed track, to keep it. Uncertain copies stay out of the selection, and differing titles carry an explicit comparison notice.
4. After reviewing, tick the approval checkbox and choose **Move selected copies to trash**.

- Tagcast processes up to 200 tracks from 20 displayed albums per batch, checks current metadata and retained copies before writing, and reads the results back. **Stop after current request** prevents later batches.
- Drafts and results survive restarts on this computer and belong to the connected account. **Check outstanding and continue** checks interrupted requests first, and an uncertain request is never resent automatically.
- Export the full report to keep a copy, and use **Refresh album list** afterwards to update the displayed counts. A new analysis replaces the old report. Batch results use this report, separately from metadata Change history.

For uncertain results, use [save recovery](Saving-and-history#if-a-save-is-unconfirmed-blocked-or-interrupted). Keep the workflow's report; it is not an automatic Undo or proof that an interrupted request failed.
