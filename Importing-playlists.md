# Import playlists from CSV

[Home](Home) › [Advanced features](Home#advanced-features)

Import a track list by matching it to music already in your loaded iBroadcast library. Nothing downloads audio or changes track metadata. For a public Deezer or ListenBrainz URL, start with the [public playlist guide](Importing-public-playlists), which then uses the matching steps on this page.

[Import steps](#import-playlists-from-csv) · [Walkthrough](#csv-import-walkthrough) · [Matching copies](#choose-between-matching-csv-copies) · [Pause and resume](#pause-and-resume-csv-imports) · [Protect progress](#protect-csv-import-progress)

## Import playlists from CSV

The route is **read the file → link columns → resolve and check matches → review and create**. If you stop between steps, use [Pause import](#pause-and-resume-csv-imports). For a result that may have been sent, use [save recovery](Saving-and-history#if-a-save-is-unconfirmed-blocked-or-interrupted).

Open **Playlists → New → Import CSV…**. The import creates a **new private iBroadcast playlist** after review. It does not replace an existing playlist or change music metadata, artwork, favourites or the current play queue.

1. **Choose the file.** Pick a CSV or TSV file (up to 5 MB), or expand **Or paste CSV / tab-separated text**. Choose the separator and whether the first record is a header. UTF-8 and Unicode BOMs are detected, and Windows-1252 and UTF-16 can also be chosen. Check the preview.

2. **Link the columns.** Link **Track title** and **Performing artist**, each from its own column. Suggested mappings can be changed.
   - Album, album artist, duration, release year or date, and track number are optional.
   - Choose **Milliseconds** for Spotify's `Duration (ms)`. `mm:ss` and `hh:mm:ss` work too.
   - Generic `Date` columns are not assumed to be release dates, and semicolons inside artist cells split names only if you select that.

3. **Match tracks.** Choose **Match tracks**. Only a unique exact full-title and performer match, consistent with the mapped optional fields, is selected automatically. Multiple library copies, invalid cells and live, remix or remaster title differences stay for manual review. Album or year differences can also prevent an automatic choice; omit those optional columns if the export uses compilation or remaster metadata you do not want to require. **Change columns (resets matches)…** allows a fresh mapping.

4. **Resolve the unresolved records.** Results open with **Show → Unresolved records** selected. Use **Show** to inspect automatic and manual matches too.
   - **Find / choose a track…** and **Change match…** show up to ten suggestions with full title, artists, album, duration, format and native track identity. You can search the entire loaded library for other copies or spelling differences, and the results are paginated. Choose a track, or explicitly **Skip this CSV record**.
   - **Match explanation** says why a row was not linked automatically, comparing it with the first suggestion where available. Each suggestion lists its differences from the CSV: title or version, performing artist, album, album artist, year, track number or duration. Duration differences of up to three seconds are accepted. Missing library values, invalid CSV fields, multiple matching copies and absent suggestions are explained separately. The explanations never relax the matching rules.

5. **Name and review.** You can choose more matches, or continue at once with the tracks already selected. Enter the playlist name and description, then choose **Review N matched tracks** if unresolved records remain, or **Prepare playlist review** if all are resolved.
   - At least one selected track is required. A 1,000-row CSV with 100 matches can create a 100-track playlist without reviewing the other 900 rows individually.
   - The final review states how many unresolved records will be left out. **Back to matches** keeps those rows and your choices if you want to add more.
   - Check the final ordered list and the counts. The importer keeps CSV order, omits skipped and blank records, and keeps a repeated selected track ID once, at its first position. It does not sort by a rank or date column.

6. **Create.** Choose **Create private playlist in iBroadcast** and wait for the read-back confirmation.
   - If unresolved records remain, a **Playlist created** screen lets you export them before you choose **Open imported playlist**. Otherwise the playlist opens at once. Use the existing cover and folder controls to organise it further.
   - If creation is uncertain, check **Playlists** before importing again. The same reviewed creation cannot be sent twice.

### Export the unresolved records

**Export N unresolved records as CSV** is available beside the matches, in the final review and after a partial import.

- It includes every unresolved row across all pages, with the original columns, cell values and CSV order. Automatically matched, manually chosen and explicitly skipped records are excluded. Tagcast adds no native track IDs or replacement metadata.
- The file uses UTF-8 with a BOM, commas and quoted multiline cells. A short Tagcast format line lets spreadsheet-safe text escaping be reversed automatically on re-import, so keep that line when editing the file. Re-import accepts these identified Tagcast exports up to 12 MB. Confirm column mappings, duration units and artist-name splitting as usual.
- Download before you discard the import dialog, or choose **Pause import** to keep a checkpoint across restarts. Ordinary unpaused drafts expire after one hour.

### Privacy and limits

- Parsing, matching and manual search use only the loaded library on the local server. CSV cells stay text: URLs, Spotify links, ISRCs, artwork URLs and other unlinked columns are never fetched or sent to providers. The browser receives small pages, not the whole track catalogue. Native additional performing artists are considered; composer credits do not count as performing artists.
- Limits are 10,000 data records, 100 columns and 2,000 characters per cell. Quoted separators, accents, multiline cells, short rows with empty trailing cells and blank records are supported. Malformed or oversized input is rejected visibly, and the original CSV is never changed.
- Ordinary unpaused drafts stay in memory and expire after one hour, and closing asks before discarding progress. Explicitly paused checkpoints persist across restarts and are revalidated on resume. A library, account or connection change invalidates the active draft, and paused imports stay bound to their original account.

### CSV import walkthrough

The first four captures show **1.7.0**, supplied on 11 November. The last three are explicitly retained **0.70.0 historical examples** of naming, final review and a confirmed result. They are a different import, not a continuation of the new capture sequence.

**1. Choose the export.** Select the file, encoding, separator and header setting.

[![The initial playlist CSV import dialog with file, encoding, delimiter and pasted-text controls before a file is loaded.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/playlist-import-file.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/playlist-import-file.png)

*Tagcast 1.7.0 guide capture, 11 November 2026. The initial playlist CSV import dialog with file, encoding, delimiter and pasted-text controls before a file is loaded.*

**2. Link the columns.** Check title, performing artist and optional album and duration fields against the preview. This export stores numeric durations in seconds.

[![Playlist import column mapping and the local CSV preview, including the explicit Match tracks step.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/playlist-import-columns.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/playlist-import-columns.png)

*Tagcast 1.7.0 guide capture, 11 November 2026. Playlist import column mapping and the local CSV preview, including the explicit Match tracks step.*

**3. Review unresolved records.** Inspect automatic matches and unresolved records. The new example explains album differences; counts describe this library only.

[![Playlist import unresolved records and explanations of album differences, with explicit manual-match controls.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/playlist-import-unresolved.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/playlist-import-unresolved.png)

*Tagcast 1.7.0 guide capture, 11 November 2026. Playlist import unresolved records and explanations of album differences, with explicit manual-match controls.*

**4. Choose a library copy.** Compare the candidate's artist, album and duration before selecting it. A different album or duration remains a manual decision.

[![Candidate library tracks for The Day Begins with their edition and identity differences before a manual choice.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/playlist-import-choose.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/playlist-import-choose.png)

*Tagcast 1.7.0 guide capture, 11 November 2026. Candidate library tracks for The Day Begins with their edition and identity differences before a manual choice.*

**5. Name the playlist.** In this earlier 0.70.0 example, all 767 records are resolved. One repeated selected track is kept once, leaving 766 distinct tracks in CSV order.

![Ready to prepare the playlist review](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/playlist-import-ready.png)

**6. Check the final list.** The review is paginated; use Next to inspect later tracks. Create the playlist only after confirming the order and counts.

![Final ordered playlist review](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/playlist-import-review.png)

**7. Open the confirmed playlist.** The playlist appears after read-back. Use **Change cover** for the [separate image comparison](Artwork-and-artist-images).

![Imported playlist in the library](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/playlist-import-created.png)

## Choose between matching CSV copies

In **Link columns**, **When multiple tracks match** defaults to **Choose manually**. You can instead choose **Prefer FLAC**, **Prefer oldest year**, **Choose first match**, or **FLAC first, then oldest year**. These options select only among active tracks that already match every mapped field: title and version, performing artist, and any mapped album, year, track number or duration (within three seconds). Invalid CSV fields and different versions still need your attention.

- **FLAC** is preferred when available.
- **Oldest year** uses the stored track year, falling back to the album year, with unknown years last. This may be a compilation or reissue year.
- **First match** and any remaining ties use the lowest native track ID, for a stable choice.
- The explanation identifies preference selections, and **Change match** lets you choose another copy. The final review and explicit creation are still required.
- Paused imports keep the preference and reapply it on resume; older saved imports keep manual selection. Changing the preference and matching again resets your choices.

Mapping **Album title** makes matching stricter: a non-empty album value must match for automatic selection. Choose **do not use** to allow matching copies on other albums or compilations.

## Pause and resume CSV imports

After reading a CSV, choose **Pause import** in its heading to save your work locally for the current account. Reopen it with the **paused import** button at the top of **Playlists**. Tagcast keeps up to **10 imports and 64 MB per account**, including after restarting Tagcast. Pausing, listing or resuming creates no playlist. Saved copies do not expire after one hour; ordinary unsaved drafts still do.

**To resume:** upload missing tracks to iBroadcast, then choose **Refresh library & resume**. Tagcast refreshes the shared library and matches the original CSV again.

- Unchanged manual choices and skipped records are kept, together with the playlist name, description, filter and matching page. If a chosen track changed or disappeared, its row returns to unresolved with an explanation.
- New or ambiguous copies follow the same conservative matching rules. Changing column mappings resets earlier choices.
- Resuming returns to matching (or unfinished column mapping) and needs a new final review before creation.
- Closing a resumed draft leaves its last saved checkpoint. Choose **Pause import** again to replace that checkpoint with your latest choices.
- **Remove…** separately reviews deleting the local saved copy, without changing existing playlists or music. Full storage and write errors leave the open draft intact.

Creation consumes a saved import before its request is sent. A confirmed read-back removes its checkpoint. An uncertain request stays visible so you can check Playlists, and it cannot be resumed or sent again, even after a restart.

A [resumed Deezer import](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/2026-10-22/deezer-import-resumed.png) shows the resume notice and one retained manual choice, alongside two automatic matches and 47 unresolved records. This is matching progress, not a created playlist.

## Protect CSV import progress

After you choose or paste CSV input, or start a draft, **Close**, **Cancel** and **Escape** ask before discarding the import. Choose **Keep importing**, close that confirmation, or press Escape in it to continue with the same column mapping, matches, manual choices, text, filter, page and scroll position. **Discard import** closes the draft.

While playlist creation is running, the confirmation explains that closing does not cancel the accepted request. Empty and finished imports close directly. An account or library replacement still clears an invalid draft automatically, and successful creation and single-use save protection are unchanged.

If you see an older interface after an update, use [the version checks](Troubleshooting#missing-local-data-or-an-older-interface) before reloading an unsaved draft.
