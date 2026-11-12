# Album artists and track credits

[Home](Home) › [Managing your collection](Home#managing-your-collection)

Keep album-level artists separate from individual performers and other track credits. For compilation albums, see [Various Artists](Various-Artists).

## Multiple album artists and track credits

### Additional album artists

1. Open an album and choose **Edit**.
2. Keep the primary **Album artist** in its existing field. Use **Additional album artists → + Add album artist** for each other artist or band.

Names stay separate, including names that contain commas or semicolons. Each credited album artist has the album in their own artist view, with their own native stars, local favourite heart and artist image. Album pages and the player show the additional names as links.

### Track credits

1. Choose **Edit tracks**, select a track and open **Additional artists and credits**.
2. Add one person or band per row, choose a role and optionally enter a credit phrase.

- The available track roles are Artist, Band, Composer, Lyricist, Conductor, Publisher, Involved person, Original lyricist and Original artist. Existing unfamiliar roles stay available on their original rows.
- Editing a name assigns another artist. Leaving it unchanged preserves its native artist ID. Changing a credit does not rename that artist throughout the library.

[![Track editor showing a separate primary Track artist field and an additional Composer credit with its own role and phrase](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/2026-10-23/editor-tracks.jpg)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/2026-10-23/editor-tracks.jpg)

*0.80.0 sample track: the primary performer stays above Additional artists and credits; each added person or band has a separate role. Select a screenshot to open the full-size image.*

### Limits and rules

- There can be up to **100 additional credits per record**, with names and phrases of up to **1,000 characters**. These are Tagcast safeguards, not confirmed iBroadcast service limits.
- New names are created only when a reviewed, allowed save needs them. Existing IDs, order, roles and phrases are preserved until you change them explicitly.

- The album-wide **Composers** shortcut remains available and preserves other roles.
  A track's individual full-credit edit takes precedence over that shortcut for
  that track, including an explicitly empty list.
- Selected albums must share one album artist. Additional-credit replacement is
  opt-in for selections or discs whose credits differ; review every affected album.
- **Various Artists** keeps track artists and track credits, and explicitly clears
  additional **album** artists in the review.
- [**Combine Multi-Disc Album Sets**](Multi-disc-albums) blocks album metadata changes; track
  credit changes can proceed. Different additional album artists keep discs in
  separate displayed sets.
- All changes use the normal before/after review, current-value checks and read-back.
  Metadata changes have no automatic Undo; Change history records the actual saved
  credit IDs after confirmation.

## Reviewing a composer change

Composer metadata uses the ordinary metadata review. Inspect every affected track before saving; a review is not a confirmed result.

[![Before/After composer review for 37 tracks; the Save button is still the explicit decision.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/9b47dae9ba917da0bcdfc93b8d6fa52c0c23c900/docs/screenshots/2026-11-11-manual/composer-review.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/9b47dae9ba917da0bcdfc93b8d6fa52c0c23c900/docs/screenshots/2026-11-11-manual/composer-review.png)

*1.7.0 maintainer capture, 11 November 2026. Before/After composer review for 37 tracks; the Save button is still the explicit decision.*
