# Tagcast documentation

Tagcast lets you browse, play and tidy your iBroadcast music library. It runs on your computer and saves the changes you approve to your iBroadcast account. Your existing local music files stay unchanged; optional album downloads create separate copies. Choose the desktop app for macOS, Windows or Linux, or run the shared application from source in your browser.

[Tagcast website](https://tagcast.app/) · [Download Tagcast 1.8.0](https://github.com/cyberdeliaAI/tagcast/releases/tag/v1.8.0) · [Source code](https://github.com/cyberdeliaAI/tagcast) · [Report a problem](https://github.com/cyberdeliaAI/tagcast/issues)

**[Tagcast 1.8.0](https://github.com/cyberdeliaAI/tagcast/releases/tag/v1.8.0) is the current stable release.**

- Use the compact [workspace controls](Workspace-controls), Amber Midnight theme,
  fixed sorting and one Playlist/Details panel. Details follows the current track;
  Devices is in Playlist. Navigation starts open and is manually collapsible.
- Discover playback quality, lyrics sources and other existing preferences in
  [First setup](First-setup), also available from Settings on existing profiles.
- [Compare an album track list](Comparing-track-lists) with a chosen MusicBrainz
  edition and explicitly prepare selected title/artist corrections for the normal
  metadata editor and before/after review. Comparison never writes automatically.
- Continuous browsing, eight visualizations, recovery, CSP and all six interface
  languages remain included. Existing write checks and read-back are preserved.

See the [1.8.0 release notes](https://github.com/cyberdeliaAI/tagcast/releases/tag/v1.8.0)
for downloads and limitations, including the still-unverified duplicate-position
playlist append contract. The illustrated PDF remains the labelled 1.7.0 edition.

[See the 32 additional current guide captures](Screenshots#guide-screenshots), including imports, settings, Saved history and the Mini Player.

[See current browsing, editing and playback screenshots](Screenshots#interface-screenshots). The [capture checklist](https://github.com/cyberdeliaAI/tagcast/blob/main/docs/screenshot-checklist.md) records the 59 archived current originals and optional later replacements. The illustrated 1.7.0 PDF is now available.

[See all eight visualization effects and an extra lyrics capture](Screenshots#visualization-screenshots), supplied by the maintainer on 11 November 2026.

<details>
<summary>Highlights from earlier releases</summary>

**Tagcast 1.5.5** adds a dedicated [Now playing listening page](Playback-and-queue#listening-page),
a redesigned [fullscreen Cover/CD and Lyrics view](Playback-and-queue#fullscreen-now-playing),
optional stereo VU meters and larger player controls. Search/filter bars stay reachable,
paging returns to the listing controls, and queues and sorting choices are remembered.
[Amber](Custom-themes#amber) joins the built-in palettes. All six interface languages,
existing editing tools and experimental Gapless Playback remain included. Mac downloads
are Developer ID signed and notarized by Apple.

Version **1.5.5 replaces the withdrawn 1.5.0 release**, fixing header menu layering,
visible playing-track indicators and full-width queue hover/focus highlights.

**New in [Tagcast 1.6.0](https://github.com/cyberdeliaAI/tagcast/releases/tag/v1.6.0):**
[Manually split an album](Split-albums), with reviewed track selection, optional
upload-group suggestions and checks of both albums afterwards. Track metadata,
artwork and playlist references stay intact. An empty Now playing workspace now
shows a clear **Browse albums** action. Both additions are available in all six languages.

**New in [Tagcast 1.6.5](https://github.com/cyberdeliaAI/tagcast/releases/tag/v1.6.5):**
[Compare track years before trashing](Trash-and-duplicates#compare-track-years-before-trashing).
Track years stay visible in the selection and review. Optional minority-year labels
and a selection button help compare versions without selecting or removing anything
automatically. All controls are translated into the six interface languages.

</details>

Linux users can choose a [Debian/Ubuntu DEB installer](Getting-started#standalone-downloads--no-python-required) as well as the portable archive.

Watch the [2:42 feature walkthrough](https://tagcast.app/#walkthrough) for a quick tour.

## Start here

You need an iBroadcast account to use your own library. You can browse the sample library and preview metadata drafts without connecting; sample edits are never sent to iBroadcast. [Lyrics saving and extra streaming qualities require Premium](Whats-saved-where#limits-to-know-before-editing).

1. [Install the package for your computer](Getting-started), or choose the Python/browser route.
2. [Connect iBroadcast](Connecting-to-iBroadcast). Keep Tagcast open while you approve access on the iBroadcast website.
3. Open **Album artists**, **Albums** or **Tracks** to find music, then choose **Play** or ▶ beside a track. You can use Tagcast as a player without editing anything.
4. To edit, open an album and choose **Edit → Review draft →**. Check the before/after values before confirming **Save N records to iBroadcast**. First check the [multi-disc setting](Saving-and-history#combine-multi-disc-album-sets).

Not sure what changes where? Read [What is saved where](Whats-saved-where). If something goes wrong, start with [Troubleshooting](Troubleshooting) or [save recovery](Saving-and-history#if-a-save-is-unconfirmed-blocked-or-interrupted).

## User guide

Prefer an offline guide? [Download the illustrated Tagcast 1.7.0 PDF manual](PDF-manual) (English, 52 pages).

Find your task below.

| I want to… | Guide |
| --- | --- |
| Browse albums or read background information | [Album details](Album-details) · [Artist profiles](Artist-profiles) · [1001 Albums](1001-Albums) |
| Play music or manage a queue | [Playback and queue](Playback-and-queue) · [Optional remote control](Queue-synchronisation) |
| Organise my music | [Ratings and favourites](Ratings-and-favourites) · [Tags](Tags) · [Playlists and folders](Playlists) |
| Import a playlist | [CSV and matching](Importing-playlists) · [Public Deezer/ListenBrainz URLs](Importing-public-playlists) |
| Edit album or track metadata | [Metadata editor](Editing-metadata) · [Artist credits](Artists-and-credits) · [Various Artists walkthrough](Various-Artists) |
| Find metadata or change images | [Online sources and keys](Online-sources) · [Artwork and artist images](Artwork-and-artist-images) |
| Read or import lyrics | [Track and album lyrics](Lyrics) · [Import LRC/TXT files](Importing-lyrics) |
| Clean up or remove copies | [Metadata cleanup](Metadata-cleanup) · [Trash and duplicates](Trash-and-duplicates) |
| Save album audio to this computer | [Album downloads and ibfetch](Downloads) |
| Check a save or export my metadata | [Saving and history](Saving-and-history) · [Metadata export](Exporting-library-metadata) |
| Change settings or use the keyboard | [Settings and help](Settings-and-help) |
| Create or share colour themes | [Custom themes and Amber Original JSON](Custom-themes) |
| Add local music to iBroadcast | [Reviewed music uploads](Music-uploads) |
| Find Overview, check stored data or solve a problem | [Overview](Browsing-and-discovery#overview-and-metadata-health) · [What is saved where](Whats-saved-where) · [Troubleshooting](Troubleshooting) |
| See the interface or contribute | [Screenshots](Screenshots) · [Development](Development) |

## Tagcast 1.8.0

Compact [workspace controls](Workspace-controls), [First setup](First-setup) and
[track-list comparison with reviewed correction drafts](Comparing-track-lists)
are included. macOS production packages are Developer ID signed and notarized;
Windows signing, physical Wayland and exhaustive audio hardware coverage remain
limitations. See [release notes](https://github.com/cyberdeliaAI/tagcast/releases/tag/v1.8.0).

## Tagcast 1.7.0

The release combines continuous browsing, the Random order shortcut and eight
visualizations with the completed settings, read-back, browsing-performance,
shutdown, browser-security and audio-recovery corrections. Lyrics import review
avoids redundant work without removing fresh save checks. Desktop packages use
Electron 44.11.0. [Release notes, five platform downloads and SHA-256 checksums](https://github.com/cyberdeliaAI/tagcast/releases/tag/v1.7.0).

Known limits remain: [playlist append with existing repeated positions](Playlists#appending-and-duplicate-positions)
has not been verified against the real service; physical Linux Wayland coverage is
incomplete; Windows downloads are unsigned; hardware audio compatibility cannot be
exhaustively established. Existing moderate npm build-dependency findings remain
documented in the release notes. Passing automated tests is not a guarantee for
every device or provider. The illustrated **1.7.0 PDF** is available with current screenshots and labelled earlier examples.

<a id="tagcast-150"></a>

## Tagcast 1.5.5

A dedicated listening workspace combines artwork, track details, optional live
visualisation, timed lyrics and the queue. Fullscreen offers Cover/CD and Lyrics
independently, with a rotating printed disc beside its upright sleeve. Choose compact
or spacious player controls. Search/filter bars remain reachable, page changes return
to the listing controls, and supported sorting choices and the account's local queue
survive restarts. A restored queue waits for Play; elapsed time is not restored.
[Release notes and standalone downloads](https://github.com/cyberdeliaAI/tagcast/releases/tag/v1.5.5).
At that release, the illustrated PDF manual was the **1.4.0** edition; screenshots would
be updated separately.

## Tagcast 1.4.0

Choose English, Dutch, German, French, Spanish or Japanese without changing music
metadata. Optionally show a rotating CD in expanded Now playing, with or without
lyrics; the usual album cover remains the default. Includes shorter navigation
labels, sidebar scroll cues and improved Light-mode player contrast.
[Release notes and standalone downloads](https://github.com/cyberdeliaAI/tagcast/releases/tag/v1.4.0).

## Tagcast 1.3.0

Optional Unison → LRCLIB lyrics in expanded Now playing, line/word highlighting
where supplied, an optional cover-coloured background, improved explicit LRCLIB
searches and a fifth built-in palette. Includes the optional player spectrum and
focused security, queue, Cleanup, artwork and download fixes.
[Release notes and standalone downloads](https://github.com/cyberdeliaAI/tagcast/releases/tag/v1.3.0).

## Tagcast 1.2.0

Custom colour themes, JSON import/export, optional reviewed music uploads, faster
repeated album summaries, dedicated desktop sign-in and remembered window sizes.
The macOS packages are Developer ID signed and notarized; Windows signing is pending.
[Release notes and standalone downloads](https://github.com/cyberdeliaAI/tagcast/releases/tag/v1.2.0).

## Tagcast 1.1.0

Reviewed album downloads, practical release-year reconciliation, an optional
album-to-track year default and better background-information matching for editions.
[Release notes and standalone downloads](https://github.com/cyberdeliaAI/tagcast/releases/tag/v1.1.0).

## Tagcast 1.0.0

A compact Mini Player, reviewed album merging, optional upload-folder/day browsing
with album cards, safer interrupted saves and the patched Electron 44.9.3 runtime.
Gapless remains experimental and off by default. [Release notes and standalone downloads](https://github.com/cyberdeliaAI/tagcast/releases/tag/v1.0.0).

## Tagcast 0.85.1

Restores the official iBroadcast Service Status panel in the standalone app, while retaining all 0.85.0 features and preferences. [Release notes and standalone downloads](https://github.com/cyberdeliaAI/tagcast/releases/tag/v0.85.1).

## Tagcast 0.85.0

Enable optional [experimental gapless album playback](Gapless-playback), find preferences on the dedicated [Settings page](Settings-and-help), and see official [iBroadcast service health on Overview](Browsing-and-discovery#ibroadcast-service-status). This release also includes selected-album tags, confirmed-selection clearing, Shuffle album, stable random browsing and clearer Various Artists drafts. [Release notes and standalone downloads](https://github.com/cyberdeliaAI/tagcast/releases/tag/v0.85.0).

## Tagcast 0.80.0

This release adds [album lyrics file import](Importing-lyrics#import-album-lyrics-from-lrc-or-txt-files)
and a [choice of Now playing view](Playback-and-queue#fullscreen-now-playing),
with focused improvements to browsing, editing and keyboard access. See the
[release notes](https://github.com/cyberdeliaAI/tagcast/releases/tag/v0.80.0)
and [current screenshots](Screenshots#tagcast-0800--23-october-2026).
Python/browser use remains available. Direct native AirPlay is not included;
the macOS app continues to use system audio output.

Tagcast is an independent project, not made or endorsed by iBroadcast. [Media kit](https://github.com/cyberdeliaAI/tagcast/tree/main/media) · [MIT license](https://github.com/cyberdeliaAI/tagcast/blob/main/LICENSE).
