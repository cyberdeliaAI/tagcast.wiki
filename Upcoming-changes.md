# Upcoming changes (unreleased)

[Home](Home) › [Help and reference](Home#help-and-reference)

> **There are no unreleased changes documented here.** This page is kept as an archive so that older links keep working. Every section below describes a feature that has already been released. For a summary by version, see [Release history](Release-history). For current instructions, use the guides linked from [Home](Home).

The latest release is **[Tagcast 1.9.8](https://github.com/cyberdeliaAI/tagcast/releases/tag/v1.9.8)**. Sections are kept at their original addresses for shared links and state which release included them.

## Tagcast 1.9.0

Included in **1.9.0**: [desktop update downloads and confirmed installation](Updating-Tagcast), a Windows per-user installer alongside the portable ZIP, and [Change history actions above the entries](Saving-and-history#overview-and-change-history). Windows remains unsigned and updates manually. Install 1.9.0 manually once from 1.8.0; the updater is for a later stable release. See [Release history](Release-history#tagcast-190).

## Tagcast 1.8.0

See [workspace controls](Workspace-controls), [First setup](First-setup) and
[comparing track lists and preparing reviewed corrections](Comparing-track-lists).
The illustrated 1.7.0 manual and dated screenshots retain their original labels.

## Tagcast 1.7.0

**Included in 1.7.0:** [continuous browsing and Random order](Browsing-and-discovery#continuous-scroll),
[eight visualizations and random rotation](Playback-and-queue#eight-optional-music-visualizations),
[atomic settings](Settings-and-help#saving-settings-safely),
[uncertain-write verification](Saving-and-history#read-back-after-an-uncertain-write),
[playback recovery](Playback-and-queue#playback-error-recovery) and
[reliable shutdown/restart](Getting-started#closing-and-restarting-safely).
The Python/browser interface now has CSP protection. Lyrics-import review is
optimized without weakening fresh save checks; desktop packages use Electron 44.11.0.
See the [release summary and limits](Release-history#tagcast-170).


## Track years in trash selection

**Included in 1.6.5.** Track release years appear in selection and review. Optional
**Less common year** labels and **Select different years** help compare known years
outside a strict majority on each original disc. Nothing is selected or removed
automatically. See [track-year comparisons](Trash-and-duplicates#compare-track-years-before-trashing).

## Manually split an album

**Included in 1.6.0.** [PR #37](https://github.com/cyberdeliaAI/tagcast/pull/37)
adds **More album actions → Split album…**. Choose tracks, enter details for a new
album, review and explicitly confirm. Optional upload-day/year groups help selection;
there is no automatic split by year. Track identities, metadata, numbers and playlist
references are preserved. Creation and movement are checked and sent once, with
read-back and no automatic retry or Undo.

The owner confirmed a real 24-track example separating into thirteen tracks for
1983 and eleven for 1991. See the [illustrated split-album guide](Split-albums)
for screenshots, current limits and failure recovery.

## Corrections to the listening update

**Included in 1.5.5.** Theme and language menus stay above sticky search controls,
the spectrum follows the visible track listing, and queue hover/focus highlights
cover the complete row without hiding its playing indicator. Version 1.5.0 has been
withdrawn; 1.5.5 includes its features and these corrections. Playback and Gapless
use the existing audio engine.

## Listening workspace and browsing preferences

**Included in 1.5.5.** A fixed Now playing shortcut opens the dedicated listening
page, with optional stereo VU meters, a focused lyrics panel and compact queue
menus. Fullscreen has independent Cover/CD and Lyrics controls; the disc's printed
label rotates beside an upright sleeve. Standard and spacious player controls
remain selectable. Search/filter controls stay reachable, pagination returns to
those controls, supported sorting choices are remembered, and the account's local
queue can be restored without starting audio. Elapsed playback time is not restored.
Amber joins the built-in palettes. See [Playback and queue](Playback-and-queue),
[Settings](Settings-and-help) and [Custom themes](Custom-themes#amber).

Existing screenshots and the PDF manual remain labelled with their earlier versions;
new images will follow separately.

## Six interface languages

**Included in 1.4.0.** English, Dutch, German, French, Spanish and Japanese, with
a small header selector and remembered preferences. Long sidebar labels wrap,
History has shorter navigation labels, and subtle scroll cues replace persistent
visual clutter. See [language choices and limitations](Settings-and-help#interface-language).

## Optional spinning CD view

**Included in 1.4.0.**
Expanded Now playing can optionally show the album cover as a rotating CD,
with or without lyrics. The ordinary cover stays the default; the choice is
remembered locally and reduced motion is respected.
See the [illustrated CD-view guide](Playback-and-queue#optional-cd-view).

## Online lyrics, Apple Music Classic and stabilization

**Included in 1.3.0.** Follow [Now playing lyrics](Lyrics#now-playing-lyrics), use
the improved explicit [Find lyrics](Lyrics#find-on-lrclib), or choose
[Apple Music Classic](Custom-themes#apple-music-classic). The optional spectrum
and focused sign-in, queue, Cleanup, artwork and download fixes are included too.
These are released features; the existing sections below keep their shared addresses.

The custom themes and uploads described below shipped in **1.2.0**.
Historical sections remain at their existing addresses for shared links and state
which release included them.

## Custom colour themes

**Included in 1.2.0.**

The **Settings → Appearance** theme editor previews colour changes,
stores separate Light/Dark variants locally and offers explicit **Save theme** or
**Save & use**. JSON import/export shares one theme without account or library data;
imports become new unsaved previews and preserve existing themes.

See the illustrated [Custom themes guide](Custom-themes), including the
**Amber · Original (ibfetch)** screenshot and downloadable theme file.

## Reviewed music uploads

Included in **1.2.0**. Enable uploads explicitly in **Settings → Data & exports**,
approve the additional permission, then choose files or a folder on **Uploads**.
Prepare and review first; only **Start uploads** sends audio. Files are sent one
at a time, byte-identical files are skipped and uncertain results are never
retried automatically. There is no watch-folder synchronization or deletion.
See [Music uploads](Music-uploads).

## Desktop sign-in, performance and signed Mac downloads

Included in **1.2.0**. The desktop app opens a restricted iBroadcast sign-in window
and remembers window sizes. Repeated library responses reuse summaries from the
same loaded snapshot; fresh save checks and read-back remain unchanged. macOS
Apple Silicon and Intel downloads are Developer ID signed and notarized by Apple.
See [installation](Getting-started) and [connection](Connecting-to-iBroadcast).

---

The next four sections shipped in **1.1.0**; use the main guides for current
released instructions.

## Album information with edition labels

Included in **1.1.0**.

Optional TheAudioDB album background text first tries the full stored album title.
If no album matches, Tagcast can try once more without recognised trailing edition
labels such as **(Expanded Edition)**, **(Mono Edition)**,
**(20th Anniversary Deluxe Edition)** or **(2011 Remastered Version)**. Bracketed
and dash-separated recognised edition labels are also supported.

The stored title and metadata stay unchanged. Each lookup still requires one exact
artist/title result; live/remix distinctions, numbered volumes and unknown subtitles
remain significant. Ambiguous matches stay unresolved. Older cached misses for these
editions are checked again on the next visit; there is no collection scan.

See [optional album information](Album-details#optional-album-information) and
[the implementation and tests](https://github.com/cyberdeliaAI/tagcast/pull/10).

## Default for applying album years to tracks

Included in **1.1.0**; see [PR #11](https://github.com/cyberdeliaAI/tagcast/pull/11).

Under **Settings → Interface → Metadata editing**, enable **Apply the album release
year to tracks by default** to preselect the existing album-editor checkbox in new
drafts. The preference starts off and is remembered in this browser/app profile.
No Save is needed for the preference itself; metadata still needs review and explicit
confirmation. You can untick the checkbox for each draft. Individual track edits
continue to take priority, and changing the preference never alters an open draft.

For a selection of albums by one artist, the checkbox is preselected when you enable
**Release year**. Disabling that field clears the checkbox. A disc set with mixed
album years starts unchecked so its blank placeholder cannot clear track years just
because of this preference. Explicitly applying a blank year or **0** still clears
track years in the reviewed selection.

This does not change previously saved album or track years and does not infer which
year is correct. It is included in **1.1.0**; older 1.0.0 downloads do not include it.
See [metadata editing](Editing-metadata), [Settings](Settings-and-help#metadata-editing)
and [the implementation and tests](https://github.com/cyberdeliaAI/tagcast/pull/11).

## Compare album and track years

Included in **1.1.0**; see [PR #12](https://github.com/cyberdeliaAI/tagcast/pull/12).

Tagcast 1.1.0 adds **Overview → Metadata health → Clean up metadata… →
Category → Album and track years**. Explicit analysis compares the already loaded
library and shows differing, mixed and missing years without looking up dates or
choosing which year is correct.

For one album/set at a time, apply the album year to its tracks, a chosen track
year to the album only, or a chosen track year to **the album and all tracks**.
Mixed years require an explicit choice; matching years are not rewritten.
Every action uses the existing before/after review, confirmation, conflict checks
and read-back. The comparison stays open and refreshes after a confirmed save,
preserving search, filter and position where possible. Large libraries can take
time to read back; uncertain writes are never retried automatically.

See the illustrated [album and track years guide](Album-and-track-years).
Included in 1.1.0; older 1.0.0 downloads do not include it.

## Album downloads

Included in **1.1.0**; see the [album downloads guide](Downloads) and
[PR #13](https://github.com/cyberdeliaAI/tagcast/pull/13).

Choose **⋯ → Download album…** or select album cards and choose **Download…**.
Review the destination and quality before starting. Downloads use the existing
connection, preserve existing files and leave the iBroadcast library and playback
queue unchanged. The page links to [ibfetch](https://github.com/cyberdeliaAI/ibfetch)
for individual tracks, playlists and advanced command-line downloads.
Older 1.0.0 downloads do not include this feature.

---

The remaining sections are retained at their existing addresses for shared links.
The next five sections shipped in 1.0.0; earlier sections identify their release.
Use the main guides for current instructions.

## Browse upload folders and dates

Tagcast 1.0.0 includes optional **Upload folders** and **Date uploaded**
pages. Both shortcuts are hidden by default, including for existing profiles.
Enable them under **Settings → Interface → Sidebar**; the choice is remembered
in this browser/profile.

Find an original upload path or stored upload day, then open it to see **album
cards**. At least one matching track qualifies the album; the same album may appear
in several groups. Track/artist/album/composer search finds qualifying albums;
sorting and pagination then operate on those album cards. Opening, playing or
queueing a card uses its **complete album/set**, including tracks uploaded elsewhere.
Missing information appears under **Unknown**. These pages use the loaded library;
they do not open local folders, scan files or convert assumed time zones. See [upload browsing](Browsing-and-discovery#upload-folders-and-date-uploaded).
Included in 1.0.0; older 0.85.1 downloads do not have these shortcuts.

## Desktop Mini Player

Use **View → Open Mini Player**, **Cmd/Ctrl+Shift+M**, or **Mini Player** in expanded
Now playing. Only one Tagcast window is visible; returning to the main interface
closes the compact window. The same audio element and queue keep playing. Pin,
seeking and transport remain available. See [Mini Player](Playback-and-queue#desktop-mini-player).

## More reliable interrupted saves

Since 1.0.0, mutations are sent once. An interrupted reply never triggers a blind
repeat of metadata, cleanup, ratings or artwork assignments. Tagcast stops later
writes and uses read-back where supported, retaining uncertain and partial results.
A new reviewed action still needs fresh conflict checks. Safe reads and explicit
OAuth refresh retain their existing recovery paths. See [save recovery](Saving-and-history#automatic-retries).

## Merge album fragments

Tagcast 1.0.0 includes **Select all on this page**, an accessible **×** to
clear album selections, and **Merge albums…** beside Tag and Move to trash.
Select complete fragments, explicitly choose which existing album to keep, review
all tracks, then confirm. Track artists, credits and numbers remain unchanged;
overlapping numbers require acknowledgement. Fully confirmed merges clear the
reviewed selection. Multi-disc sets and different disc numbers remain blocked.

One merge supports **2–20 complete single-disc entries / 500 active tracks**.
This is a separate reviewed operation, with fresh membership checks, read-back
and no automatic retry or Undo. It does not merge artist identities or create albums.
See the [illustrated album-merge guide](Merge-albums) for the four-step example,
requirements and recovery. These controls are included in 1.0.0.

## Tagcast website shortcuts

Tagcast 1.0.0 includes **Tagcast website ↗** under **Settings → About & updates → Community**, and **Tagcast Website** in the desktop **Help** menu. Both open [tagcast.app](https://tagcast.app/) in your browser without changing settings or playback. These app shortcuts are included in 1.0.0.

The website link is already available in the repository README and this Wiki.


The earlier development sections below are **included in 0.85.0** and retained at their existing addresses for shared links. Development screenshots show the earlier 0.80.0 badge with fictional sample data. See the main guides for [Settings](Settings-and-help), [Gapless playback](Gapless-playback), [album playback](Album-details#playing-an-album), [tags](Tags) and [browsing](Browsing-and-discovery).

## Tag several albums together

In **Albums** or an album artist's collection, tick the albums you want to organise
and choose **Tag…** in the selection bar. Selections on other pages or outside the
current search/filter are included; the manager lists every selected album before
review. All discs of a displayed set stay together.

For an existing native tag, choose **Add to all tracks** or **Remove from all tracks**.
**Keep as is** preserves partial assignments. To create a label, choose **New tag…**,
review the empty tag's creation, then **Return to selected album tags** and assign it.
Creating the label and assigning music have separate confirmations.

Choose **Review tag changes →**, check the album list and actions, and confirm
**Save tag changes**. Once every assignment is saved and confirmed, the reviewed
albums are automatically deselected. Cancelled, failed or unconfirmed operations
retain the selection; creating an empty tag alone also retains it. Playback,
the queue and browsing choices stay intact.

One review supports up to **20 displayed albums / 100 native discs / 500 active
tracks / 20 tag operations**. Use smaller selections when needed. Archived tags
cannot be added here. Tag writes check current membership and assignments, preserve
outside albums, read back the results and stop on conflicts or uncertain saves.
They have no automatic retry or metadata Undo. See [Tags](Tags) and
[save recovery](Saving-and-history#if-a-save-is-unconfirmed-blocked-or-interrupted).

[![Selected-album tag manager listing three selected sample albums, assignment counts and Keep as is choices](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/2026-10-24-development/selected-album-tags.jpg)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/2026-10-24-development/selected-album-tags.jpg)

*Development example: check the full album list before choosing tag actions.
This image shows existing assignments, with no pending save selected.*

## Shuffle the tracks of one album

Album details now place **Shuffle album** beside **Play album**, with the same text
button style as playlist actions. Play album keeps disc/track order; Shuffle album
queues the complete album or displayed multi-disc set in a newly shuffled order
and starts the first queued track. Both replace the current queue. Shuffle leaves
the stored album order and metadata unchanged; it is separate from **Play random
album**, which chooses which complete album to play.

[![Album page with Shuffle album beside Play album and an active compact player](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/2026-10-24-development/shuffle-album.jpg)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/2026-10-24-development/shuffle-album.jpg)

*Development example: Shuffle album changes the play queue; the album tracklist
continues to show its stored order.*

## Random album order and a shorter browse menu

Choose **Albums → Filter and sort → Sort → Random album order** to shuffle the
album cards or list. It uses the complete matching collection across every page,
with each displayed multi-disc set counted once. The same order remains while
searching, filtering, paging or visiting an album and going Back/Forward.
Choose another sort and then Random album order again to reshuffle. Reloading or
replacing the loaded library starts a fresh order; metadata read-backs keep the
remaining albums in place and append newly appearing albums.

Random browsing does not start playback or change the queue. Use **Play random
album** to play a randomly chosen album, or **Shuffle album** to randomise its tracks.

The shared **Filter and sort** menu now places **Sort** and **Show** side by side
above 760px, and stacks them at 760px and below. Both groups retain their independent
checkmarks, filters, keyboard controls and focus return. Long narrow menus scroll
with the title and close button kept visible. The same layout applies to **Album
artists**, retaining its existing Random artist order.

[![Two-column Filter and sort menu with Random album order checked, alongside preserved album selection and playback](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/2026-10-24-development/random-album-order.jpg)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/2026-10-24-development/random-album-order.jpg)

*Development example in Ocean Dark: Sort is on the left and Show on the right.
The selected album and compact player remain intact.*

## Clearer Various Artists editing

When you explicitly select **Various Artists** in the album editor, additional
album-artist fields are now hidden and an explanation says they will be cleared
when the reviewed draft is saved. Unticking restores the draft fields. Track
artists and track credits stay unchanged. The usual before/after review and save
confirmation remain required; ticking the box itself writes nothing.

This clarifies the existing clearing rule. In the earlier 0.80.0 interface,
additional album-artist rows can remain visible after ticking the checkbox.
The [illustrated walkthrough](Various-Artists#3-select-various-artists) retains
its labelled earlier-interface examples.

---

The section addresses below are retained for older bookmarks and point to features
already included in the released guides. Direct native AirPlay playback remains
outside this update; the macOS app uses system output.

<a id="now-playing-view-and-desktop-help-links"></a>

See [Now playing view](Playback-and-queue#fullscreen-now-playing) and
[desktop Help links](Settings-and-help#settings-and-help).

<a id="import-album-lyrics-from-lrc-or-txt-files"></a>

See [Import album lyrics from LRC or TXT files](Importing-lyrics#import-album-lyrics-from-lrc-or-txt-files).

These retained section addresses point to the current guide.

<a id="22-october-development-screenshots"></a>

See the [screenshot gallery](Screenshots#development-captures--22-october-2026).
These captures predate 0.75.0 and retain the earlier 0.70.2 badge; their displayed
playlist, import, editor and lyrics features are included in the released guides.

<a id="search-and-remove-playlist-positions"></a>

See [Search and remove playlist positions](Playlists#search-and-remove-playlist-positions).

<a id="interface-refinements"></a>

See [Interface refinements](Settings-and-help#interface-refinements).

<a id="playlist-order"></a>

See [Playlist order](Playlists#playlist-order).

<a id="album-and-track-editor-tabs"></a>

See [Album and track editor tabs](Editing-metadata#album-and-track-editor-tabs).

<a id="track-lyrics"></a>

See [Track lyrics](Lyrics#track-lyrics).

<a id="public-playlist-urls"></a>

See [Public playlist URLs](Importing-public-playlists#public-playlist-urls).

<a id="choose-between-matching-csv-copies"></a>

See [Choose between matching CSV copies](Importing-playlists#choose-between-matching-csv-copies).

<a id="pause-and-resume-csv-imports"></a>

See [Pause and resume CSV imports](Importing-playlists#pause-and-resume-csv-imports).

<a id="protect-csv-import-progress"></a>

See [Protect CSV import progress](Importing-playlists#protect-csv-import-progress).

<a id="playlist-list-view-and-text-only-edits"></a>

See [Playlist list view and text-only edits](Playlists#playlist-list-view-and-text-only-edits).

<a id="playlist-duration-and-image-controls"></a>

See [Playlist duration and image controls](Playlists#playlist-duration-and-image-controls).

<a id="consistent-dialog-controls"></a>

See [Consistent dialog controls](Settings-and-help#consistent-dialog-controls).

<a id="remove-individual-play-queue-entries"></a>

See [Remove individual play queue entries](Playback-and-queue#remove-individual-play-queue-entries).

<a id="subtle-activity-feedback"></a>

See [Subtle activity feedback](Saving-and-history#subtle-activity-feedback).

<a id="choose-online-sources"></a>

See [Choose online sources](Online-sources#choose-online-sources).

<a id="clear-album-artist-search"></a>

<a id="clear-search-fields"></a>

See [Clear search fields](Browsing-and-discovery#clear-search-fields).

<a id="shuffle-playlist"></a>

See [Shuffle playlist](Playlists#shuffle-playlist).

<a id="playlist-playback-marker"></a>

See [Playlist playback marker](Playlists#playlist-playback-marker).

<a id="connection-reliability"></a>

See [Connection reliability](Connecting-to-iBroadcast#connection-reliability).

<a id="complete-library-metadata-exports"></a>

See [Complete library metadata exports](Exporting-library-metadata#complete-library-metadata-exports).

<a id="library-loading-feedback"></a>

See [Library loading feedback](Connecting-to-iBroadcast#library-loading-feedback).

<a id="import-playlists-from-csv"></a>

See [Import playlists from CSV](Importing-playlists#import-playlists-from-csv).

<a id="playlist-covers-and-folders"></a>

See [Playlist covers and folders](Playlists#playlist-covers-and-folders).

<a id="choose-existing-artists-while-editing"></a>

See [Choose existing artists while editing](Editing-metadata#choose-existing-artists-while-editing).

<a id="artist-favourites"></a>

See [Artist favourites](Ratings-and-favourites#artist-favourites).

<a id="one-favourites-page"></a>

See [One Favourites page](Ratings-and-favourites#one-favourites-page).

<a id="artist-stars-and-sorting"></a>

See [Artist stars and sorting](Ratings-and-favourites#artist-stars-and-sorting).

<a id="optional-album-information"></a>

See [Optional album information](Album-details#optional-album-information).

<a id="optional-artist-biographies"></a>

See [Optional artist biographies](Artist-profiles#optional-artist-biographies).

<a id="multiple-album-artists-and-track-credits"></a>

See [Multiple album artists and track credits](Artists-and-credits#multiple-album-artists-and-track-credits).

<a id="split-combined-album-artists-in-cleanup"></a>

See [Split combined album artists in Cleanup](Metadata-cleanup#split-combined-album-artists-in-cleanup).

<a id="track-thumbs-down"></a>

See [Track thumbs-down](Ratings-and-favourites#track-thumbs-down).

<a id="genre-validation"></a>

See [Genre validation](Editing-metadata#genre-validation).

<a id="large-playlists"></a>

See [Large playlists](Playlists#large-playlists).

<a id="settings-and-help"></a>

See [Settings and Help](Settings-and-help#settings-and-help).

<a id="combined-browse-menus"></a>

See [Combined browse menus](Browsing-and-discovery#combined-browse-menus).

<a id="appearance-refinements"></a>

See [Appearance refinements](Browsing-and-discovery#appearance-refinements).
