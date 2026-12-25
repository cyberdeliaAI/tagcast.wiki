# Release history

[Home](Home) › [Help and reference](Home#help-and-reference)

A short summary of each public release, newest first, with links to the full release notes and to the guides that describe the feature today. The guides always describe the **current** release. The release notes on GitHub list downloads, checksums and known limitations for each version.

[2.2.0](#tagcast-220) · [2.1.0](#tagcast-210) · [2.0.0](#tagcast-200) · [1.9.9](#tagcast-199) · [1.9.8](#tagcast-198) · [1.9.7](#tagcast-197) · [1.9.5](#tagcast-195) · [1.9.0](#tagcast-190) · [1.8.0](#tagcast-180) · [1.7.0](#tagcast-170) · [1.6.5](#tagcast-165) · [1.6.0](#tagcast-160) · [1.5.5](#tagcast-155) · [1.4.0](#tagcast-140) · [1.3.0](#tagcast-130) · [1.2.0](#tagcast-120) · [1.1.0](#tagcast-110) · [1.0.0](#tagcast-100) · [0.85](#tagcast-0851) · [0.80.0](#tagcast-0800)

## Tagcast 2.2.0

[Work through a Health check](Overview-and-metadata-health#work-through-a-check) album by album and keep a [Fix later](Overview-and-metadata-health#fix-later) list of tracks you marked while listening. Cleanup can move [featured artists from titles to credits](Metadata-cleanup#featured-artists-in-track-titles) and keeps [saved rules](Metadata-cleanup#saved-rules). [Check again](Saving-and-history#check-again) compares unconfirmed saves with a fresh library, and [two exports can be compared](Exporting-library-metadata#compare-two-exports). [Uploads](Music-uploads#check-albums) inspect local albums and [compare them with your library](Music-uploads#compare-with-your-library). Artist pages show where an artist [appears on](Artist-profiles#appears-on) other albums, and [Optional features](Settings-and-help#optional-features) lists every opt-in feature on one page. [Release notes](https://github.com/cyberdeliaAI/tagcast/releases/tag/v2.2.0).

## Tagcast 2.1.0

Artist radio from an artist's **Similar** tab, playing and shuffling track search results, a sleep timer in Now playing, and a ten-band equalizer with volume levelling under **Sound**. Albums can be added to a playlist from their **+** menu. [Release notes](https://github.com/cyberdeliaAI/tagcast/releases/tag/v2.1.0).

## Tagcast 2.0.0

A redesigned interface: a sidebar grouped under **Listen**, **Library** and **Manage**, **Search everything** (⌘K or Ctrl+K), a separate [Health page](Overview-and-metadata-health), tabs on artist pages and one responsive player bar. Sidebar shortcuts reset once when you upgrade from 1.9.9. See the [2.0.0 screenshots](Screenshots#tagcast-200--2-december-2026) and the [release notes](https://github.com/cyberdeliaAI/tagcast/releases/tag/v2.0.0).

## Tagcast 1.9.9

With a saved library, the [restored queue](Playback-and-queue#keeping-a-queue) can play while the album overview loads and Tagcast checks for changes. In [gapless album playback](Gapless-playback#preparation-and-controls), the first Original FLAC can start while it downloads. [Release notes](https://github.com/cyberdeliaAI/tagcast/releases/tag/v1.9.9).

## Tagcast 1.9.8

[Vinyl](Now-playing#vinyl-view) and three new effects for the expanded player, [ListenBrainz for similar music](Artist-profiles#similar-in-your-library) and [Artist cleanup for possible missing guest credits](Metadata-cleanup#possible-missing-guest-credits). Album sorting returns to the first results and selection actions stay in the sticky toolbar. This release also updates Settings, adds seek buffering for eligible MP3 streams and improves large-library browsing and Queue Sync. [Release notes](https://github.com/cyberdeliaAI/tagcast/releases/tag/v1.9.8).

## Tagcast 1.9.7

[Review and empty the iBroadcast trash](Trash-and-duplicates#empty-the-ibroadcast-trash), with acknowledgement, extra confirmation and fresh read-back. Emptying moves files to Unavailable Files; it is not permanent deletion. [Uploads](Music-uploads) remember recent outcomes within a session, check the remote hash list again before sending and stop at a reported storage limit. [Similar in your library](Artist-profiles#similar-in-your-library) is a disclosure beside the biography, [update notes](Updating-Tagcast#checks-and-release-notes) are formatted safely, and [incomplete creations](Saving-and-history#incomplete-creations) are reported without automatic cleanup or retries. [Release notes](https://github.com/cyberdeliaAI/tagcast/releases/tag/v1.9.7).

## Tagcast 1.9.5

Last.fm artist discovery matched against albums already in the loaded library, with a local-genre fallback and a Settings option for local-only matching. Both states of [Combine Multi-Disc Album Sets](Multi-disc-albums) are supported for browsing/playback and supported track edits; album editing remains restricted when combining is on. Healthy metadata sources with no matches no longer leave large empty result blocks. [Release notes](https://github.com/cyberdeliaAI/tagcast/releases/tag/v1.9.5).

## Tagcast 1.9.0

[Desktop update downloads and confirmed installation](Updating-Tagcast) for supported signed macOS and installed Debian/Ubuntu copies. Windows remains unsigned and uses manual updates; Homebrew and portable/source installations keep their own routes. **1.8.0 users install 1.9.0 manually once.** Downloads are optional, ordinary Quit never installs an update, and accepted saves/read-back finish before installation. The [Change history actions](Saving-and-history#overview-and-change-history) now sit above the entries. Includes a Windows per-user installer alongside the portable ZIP, and [fourteen new screenshots](Screenshots#tagcast-190--13-november-2026). [Release notes](https://github.com/cyberdeliaAI/tagcast/releases/tag/v1.9.0).

## Tagcast 1.8.0

A more compact workspace: [workspace controls](Workspace-controls) with fixed sort buttons, one Playlist / Details panel that follows the current track, and the Amber Midnight theme. [First setup](First-setup) makes existing playback, lyrics and workspace preferences easier to find. [Track-list comparison](Comparing-track-lists) compares an album with a MusicBrainz edition and can prepare selected title and artist corrections for the normal review. macOS packages are Developer ID signed and notarized; Windows signing, physical Linux Wayland testing and exhaustive audio-hardware coverage remain limitations. [Release notes](https://github.com/cyberdeliaAI/tagcast/releases/tag/v1.8.0).

## Tagcast 1.7.0

Continuous browsing, the Random order shortcut and eight visualizations, together with corrections to settings, read-back, browsing performance, shutdown, browser security and audio recovery. Lyrics import review avoids redundant work without removing fresh save checks. Desktop packages use Electron 44.11.0. See [continuous scroll](Browsing-and-discovery#continuous-scroll), [visualizations](Now-playing#eight-optional-music-visualizations), [safe settings](Settings-and-help#saving-settings-safely), [read-back](Saving-and-history#read-back-after-an-uncertain-write), [playback recovery](Playback-and-queue#playback-error-recovery) and [safe shutdown](Getting-started#closing-and-restarting-safely).

Known limits: [appending to a playlist that already contains repeated positions](Playlists#appending-and-duplicate-positions) has not been verified against the real service. Physical Linux Wayland coverage is incomplete, Windows downloads are unsigned and hardware audio compatibility cannot be established exhaustively. [Release notes](https://github.com/cyberdeliaAI/tagcast/releases/tag/v1.7.0), five platform downloads and SHA-256 checksums. The historical [1.7.0 PDF manual](PDF-manual#historical-170-edition) describes this release.

<a id="tagcast-165"></a>

## Tagcast 1.6.5

[Compare track years before trashing](Trash-and-duplicates#compare-track-years-before-trashing). Track years stay visible in the selection and review. Optional minority-year labels and a selection button help compare versions without selecting or removing anything automatically. [Release notes](https://github.com/cyberdeliaAI/tagcast/releases/tag/v1.6.5).

## Tagcast 1.6.0

[Manually split an album](Split-albums), with reviewed track selection, optional upload-group suggestions and checks of both albums afterwards. Track metadata, artwork and playlist references stay intact. An empty Now playing workspace shows a **Browse albums** action. [Release notes](https://github.com/cyberdeliaAI/tagcast/releases/tag/v1.6.0).

<a id="tagcast-150"></a>

## Tagcast 1.5.5

A dedicated [listening page](Now-playing#listening-page) combining artwork, track details, optional live visualisation, timed lyrics and the queue. The [fullscreen view](Now-playing#fullscreen-now-playing) offers Cover / CD and Lyrics independently, with a rotating printed disc beside an upright sleeve. Choose compact or spacious player controls. Search and filter bars stay reachable, page changes return to the listing controls, and supported sort choices and the account's local queue are remembered; a restored queue waits for Play and elapsed time is not restored. The [Amber](Custom-themes#amber) palette joins the built-in palettes.

Version 1.5.5 **replaces the withdrawn 1.5.0 release**, fixing header menu layering, visible playing-track indicators and full-width queue hover and focus highlights. [Release notes](https://github.com/cyberdeliaAI/tagcast/releases/tag/v1.5.5).

## Tagcast 1.4.0

Choose English, Dutch, German, French, Spanish or Japanese without changing music metadata ([language](Settings-and-help#interface-language)). An optional rotating CD in the expanded Now playing view, with or without lyrics; the album cover stays the default. Shorter navigation labels, sidebar scroll cues and better Light-mode player contrast. [Release notes](https://github.com/cyberdeliaAI/tagcast/releases/tag/v1.4.0).

## Tagcast 1.3.0

Optional Unison → LRCLIB lyrics in expanded Now playing ([Now playing lyrics](Lyrics#now-playing-lyrics)), with line and word highlighting where supplied, an optional cover-coloured background, improved explicit LRCLIB searches and a fifth built-in palette. Also the optional player spectrum, and focused security, queue, Cleanup, artwork and download fixes. [Release notes](https://github.com/cyberdeliaAI/tagcast/releases/tag/v1.3.0).

## Tagcast 1.2.0

[Custom colour themes](Custom-themes) with JSON import and export, optional reviewed [music uploads](Music-uploads), faster repeated album summaries, a dedicated desktop sign-in window and remembered window sizes. The macOS packages are Developer ID signed and notarized. [Release notes](https://github.com/cyberdeliaAI/tagcast/releases/tag/v1.2.0).

## Tagcast 1.1.0

Reviewed [album downloads](Downloads), practical release-year reconciliation ([album and track years](Album-and-track-years)), an optional album-to-track year default ([metadata editing](Editing-metadata#default-for-applying-album-years-to-tracks)) and better background-information matching for editions. [Release notes](https://github.com/cyberdeliaAI/tagcast/releases/tag/v1.1.0).

## Tagcast 1.0.0

A compact [Mini Player](Now-playing#desktop-mini-player), reviewed [album merging](Merge-albums), optional [upload folder and day browsing](Browsing-and-discovery#upload-folders-and-date-uploaded), safer interrupted saves and the patched Electron 44.9.3 runtime. Gapless remains experimental and off by default. [Release notes](https://github.com/cyberdeliaAI/tagcast/releases/tag/v1.0.0).

<a id="tagcast-0851"></a>

## Tagcast 0.85

**0.85.1** restores the official iBroadcast Service Status panel in the standalone app, with all 0.85.0 features and preferences. **0.85.0** adds optional [experimental gapless album playback](Gapless-playback), a dedicated [Settings page](Settings-and-help) and official [iBroadcast service health on Overview](Overview-and-metadata-health#ibroadcast-service-status), plus tagging several albums together, confirmed-selection clearing, Shuffle album, stable random browsing and clearer Various Artists drafts. Release notes: [0.85.1](https://github.com/cyberdeliaAI/tagcast/releases/tag/v0.85.1), [0.85.0](https://github.com/cyberdeliaAI/tagcast/releases/tag/v0.85.0).

## Tagcast 0.80.0

[Album lyrics file import](Importing-lyrics#import-album-lyrics-from-lrc-or-txt-files) and a choice of [Now playing view](Now-playing#fullscreen-now-playing), with focused improvements to browsing, editing and keyboard access. See the [release notes](https://github.com/cyberdeliaAI/tagcast/releases/tag/v0.80.0) and the [0.80.0 screenshots](Screenshots#tagcast-0800--23-october-2026). Python and browser use remains available. Direct native AirPlay is not included; the macOS app uses system audio output.

[Upcoming changes](Upcoming-changes) keeps the historical section links from before this page existed.
