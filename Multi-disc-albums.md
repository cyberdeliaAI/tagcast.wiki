# Multi-disc albums

[Home](Home) › [Cleaning and organising](Home#cleaning-and-organising)

Check this setting **before your first album edit**. iBroadcast has a **Combine Multi-Disc Album Sets** option. Tagcast works best with it **off**, because it groups the discs itself while keeping the separate album records it needs to save changes.

You can change the setting on [media.ibroadcast.com](https://media.ibroadcast.com/). You can see its current state in Tagcast under **Overview → iBroadcast settings**. After changing it, reload your library in Tagcast.

<a id="combine-multi-disc-album-sets"></a>

## Setting off (recommended)

Discs with the same title, album artist, album year and set of upload dates, but different disc numbers, appear as **one album** in Tagcast.

- One card represents the set, with a CD icon per disc. Its album page lists all discs, and **Play** and **Add to queue** include them all.
- Duplicate disc numbers stay separate, and so do different titles such as `Album (CD1)` and `Album (CD2)`.
- **Editing a set:** title, album artist, year, genres and composers apply across its discs. The review lists the changes per disc, because iBroadcast receives separate writes. Change a disc number for one disc with **Edit disc 2**, for example.
- A shared cover is uploaded once and applied disc by disc, with a Change history entry and available artwork Undo per disc. Each disc waits for the previous read-back.

## Setting on

iBroadcast then combines disc records in the library it sends and refuses album changes. Tagcast warns you in the review. It can still save supported track changes, but it marks album changes **Not sent · setting**. Turn the setting off, reload, and use **Review the rest again** in the results or in Change history.

Track changes have different restrictions. Cleanup that writes album artists needs the setting off too, while genre and track cleanup are not blocked by it; see [Metadata cleanup](Metadata-cleanup).

## How albums are grouped

The upload-date comparison uses active tracks and calendar dates, ignoring the time of day. Unknown years or dates group only with the same unknown values. Different years or dates keep albums separate. These are clues, not release identifiers. The grouping is only a display: it never splits tracks that are already inside one iBroadcast album into separate uploads or releases, and it does not split or combine your local files.

## How albums are counted

The library cache follows this setting, so changing it triggers a fresh download. **Overview uses iBroadcast's album totals**, which count separate discs when the setting is off. The sidebar and the browsing cards count Tagcast's grouped albums. The totals can therefore differ.

If an album appears twice, or discs appear together unexpectedly, see [Troubleshooting](Troubleshooting#saves-duplicates-and-counts).
