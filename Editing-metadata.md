# Editing metadata


[Home](Home) › [Managing your collection](Home#managing-your-collection)

Edit one album, all discs of one set, or a selection within one album artist. Suggestions fill the draft; review and saving remain explicit. Before your first album edit, check [Multi-disc albums](Multi-disc-albums).

[Steps](#edit-an-album) · [Years](#default-for-applying-album-years-to-tracks) · [Editor tabs](#album-and-track-editor-tabs) · [Choose existing artists](#choose-existing-artists-while-editing) · [Genre validation](#genre-validation)

## Edit an album


1. Open an album and choose **Edit**. Edit its title, album artist, release year or disc number, and genres or composers for its tracks. Individual tracks can also have their own title, artist, year, track number, genres and composers.
2. Use the online suggestions beside the form if helpful. Click a year or genre to fill the form, Shift-click a genre to add it, or choose **Use all** for the suggested genres. Suggestions do not save anything by themselves.
3. Choose **Review draft →**, inspect the before/after values, then choose **Save N records to iBroadcast**. Tagcast checks the existing values first and downloads the library again to confirm accepted writes. Change history shows the progress and result.

[![The Back On Top album editor with album fields, additional artist credits and online metadata suggestions.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/8428a6238f6e11f86d7dcdf834f7e51c6dffc10c/docs/screenshots/2026-11-11-interface/editor-album.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/8428a6238f6e11f86d7dcdf834f7e51c6dffc10c/docs/screenshots/2026-11-11-interface/editor-album.png)

*Tagcast 1.7.0 album draft with source suggestions and additional album artists. Fields continue below the visible area; nothing is saved by choosing a suggestion.*

To edit several albums, open **one album artist**. Choose **Edit albums…** for all their albums, or choose **Select**, tick some of them and choose **Edit selected albums**. Only the fields you enable are changed. Album year changes leave track years alone unless you tick **Also apply the release year to tracks**; individual track edits take precedence over album-wide edits.

## Default for applying album years to tracks

An album's release year and its track years can differ on purpose. A [Metadata editing preference in Settings](Settings-and-help#metadata-editing) can preselect the **Also apply the release year to tracks** checkbox in new drafts. It starts off, applies immediately, is remembered in this browser or app profile and needs no Save. You can untick the checkbox for each draft. Individual track edits keep priority, and changing the preference never alters an open draft.

- For a selection of albums by one artist, the checkbox is preselected when you enable **Release year**. Disabling that field clears the checkbox.
- A disc set with mixed album years starts unchecked, so its blank placeholder cannot clear track years because of this preference. Explicitly applying a blank year or **0** still clears track years in the reviewed selection.
- The preference does not change saved years, reconcile earlier differences or decide which year is correct. To compare existing values and prepare a reviewed year change in either direction, use [Album and track years](Album-and-track-years) in Cleanup. It never infers which date is correct or changes years automatically.

## Other things you can edit

For compilations, tick **Various Artists** beneath **Album artist**. This uses iBroadcast's native Various Artists album artist and preserves every track's artist and additional credits. Untick it to enter an album artist again. The choice is included in the normal before/after review, also for all discs of a set; when editing a selection, first enable **Change Album artist**.

New album and track years must be **1800–2050**; use **0** or clear the field to remove a year. The editor and server both enforce this range, including online suggestions and album-wide track-year changes. An existing year outside the range can remain untouched while you edit other metadata.

Genres are separate labels: the first is the main genre, and the others become additional genres. **Split** or **Split combined genres** explicitly separates labels such as `Pop;Rock`. Composers are stored as composer credits; other credits, such as featured artists, are preserved.

Choosing **Various Artists** also clears additional **album** artists in the review, while keeping track artists and track credits. Follow the illustrated [walkthrough](Various-Artists). For an incomplete save, use [recovery guidance](Saving-and-history#if-a-save-is-unconfirmed-blocked-or-interrupted).

To compare an album with a MusicBrainz edition and prepare title or artist corrections, see [Compare track lists](Comparing-track-lists).

## Album and track editor tabs

Opening **Edit** keeps the existing album dialog, with **Edit album** and
**Edit tracks** tabs. The album tab contains shared fields
and online suggestions. The tracks tab shows an independently scrolling track
list beside the selected track’s details, credits and lyrics; narrow screens stack
the list above the form. Multi-disc sets retain their disc headings.

[![The Edit tracks tab with album track selection and individual track fields; no save is shown.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/editor-tracks.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/editor-tracks.png)

*Tagcast 1.7.0 guide capture, 11 November 2026. The Edit tracks tab with album track selection and individual track fields; no save is shown.*

Switching tabs keeps typed values, credit choices and drafts. It does not fetch
metadata, save, change playback or add browser history. Arrow keys, Home and End
move between tabs. **Review draft** still includes metadata changes from both tabs;
validation returns to the tab containing the invalid field. Lyrics keep their
separate review/save. Editing several albums by one artist retains its shared
fields and existing save scope.

## Choose existing artists while editing

The **Album artist**, individual **Track artist**, additional artist/credit name,
**Genres** and **Composers** fields offer searchable lists of existing library
names. Click the arrow to browse, or type part of a name to filter. Choose with the
mouse or Up/Down and Enter; Escape closes the list and Tab continues through the
form. A new name can still be typed normally. Selection only changes the draft;
review and save are unchanged.

Genres and composers work on the selection-wide fields and on individual tracks.
Selecting a suggestion adds one complete chip. A stored genre such as `Pop;Rock`
stays one label until you explicitly choose **Split**. The first genre remains the
main genre. Free typing still accepts Enter or `;` to add another label, and existing
length/count limits remain in place without silently truncating text.

Artist choices reuse loaded native names, including track-only artists. Genre choices
use exact active labels, and composer choices use existing composer credits. The small
unique catalogues are collected during the existing album-summary pass and refreshed
with confirmed read-backs; no extra iBroadcast or provider request or full track view
is needed. Lists display up to 40 matches at once; type more to narrow a longer list.
Credit phrases keep their existing free-text field.

## Genre validation

The editor, server and cleanup use **200 characters per genre label** and
**20 labels per track**, including the main genre. These are Tagcast's limits.
Overlong input shows a message beside the field and stays editable; it is never
silently shortened. Existing values can remain untouched while editing other fields.
The same length check applies to legacy single-genre writes.

See also [artist credits](Artists-and-credits), [online sources](Online-sources), [artwork](Artwork-and-artist-images), [lyrics](Lyrics) and [lyrics file import](Importing-lyrics).
