# Multi-disc albums

[Home](Home) › [Cleaning and organising](Home#cleaning-and-organising)

Tagcast supports both states of iBroadcast's **Combine Multi-Disc Album Sets** option. **Off is recommended for full album editing:** Tagcast can group separate discs visually while keeping the native album records needed for individual disc changes. With combining on, browsing, playback and supported track edits remain available, with the restrictions below.

You can change the setting on [media.ibroadcast.com](https://media.ibroadcast.com/). You can see its current state in Tagcast under **Overview → iBroadcast settings**. After changing it, reload your library in Tagcast.

<a id="combine-multi-disc-album-sets"></a>

## Setting off (recommended)

Discs with the same title, album artist, album year and set of upload dates, but different disc numbers, appear as **one album** in Tagcast.

- One card represents the set, with a CD icon per disc. Its album page lists all discs, and **Play** and **Queue** include them all.
- Duplicate disc numbers stay separate, and so do different titles such as `Album (CD1)` and `Album (CD2)`.
- **Editing a set:** title, album artist, year, genres and composers apply across its discs. The review lists the changes per disc, because iBroadcast receives separate writes. Change a disc number for one disc with **Edit disc 2**, for example.
- A shared cover is uploaded once and applied disc by disc, with a Change history entry and available artwork Undo per disc. Each disc waits for the previous read-back.

## Setting on

iBroadcast combines disc records in the library it returns. Tagcast shows recognized disc headings and readable track numbers while keeping the supplied native IDs and positions unchanged. Missing original disc IDs or album fields are not reconstructed.

- Track titles, artists, years, genres and credits can still use normal review and save.
- Album title, album artist, album year, disc fields and track-number edits remain blocked. Splitting, merging and album-artist cleanup need combining off.
- Per-disc ratings and local favourite identity cannot be reconstructed when iBroadcast has replaced the original disc IDs. Other reviewed operations retain their own guards.
- After you switch the preference off, iBroadcast can keep returning combined data for some albums. Album fields and track numbers stay read-only for those albums only; you can edit the others. Splitting, merging and album-artist cleanup wait until no album is combined any more. Reload explicitly; Tagcast does not poll or change the preference itself.

A dismissible advice banner and an explanation under **Settings → Library & editing → Multi-disc albums** describe the recommendation. Dismissing the banner never hides editor restrictions. To edit album information, turn combining off in iBroadcast, reload Tagcast and prepare a new review. See the [technical limits](https://github.com/cyberdeliaAI/tagcast/blob/main/docs/combined-albums.md).

Track changes have different restrictions. Cleanup that writes album artists needs the setting off too, while genre and track cleanup are not blocked by it; see [Metadata cleanup](Metadata-cleanup).

## How albums are grouped

The upload-date comparison uses active tracks and calendar dates, ignoring the time of day. Unknown years or dates group only with the same unknown values. Different years or dates keep albums separate. These are clues, not release identifiers. The grouping is only a display: it never splits tracks that are already inside one iBroadcast album into separate uploads or releases, and it does not split or combine your local files.

## How albums are counted

The library cache follows this setting, so changing it triggers a fresh download. Tagcast counts a grouped set as **one album**, both in **Overview** and in **Albums**. A note in Overview says how many separate discs are behind that number. iBroadcast's own apps can count each disc separately when the setting is off, so their totals can differ.

If an album appears twice, or discs appear together unexpectedly, see [Troubleshooting](Troubleshooting#saves-duplicates-and-counts).
