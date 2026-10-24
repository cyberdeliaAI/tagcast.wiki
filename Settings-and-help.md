# Settings and help

[Documentation home](Home)

## Interface and playback settings

**Settings → Interface → Now playing view** chooses **Fullscreen** or **In app
window**. Fullscreen is the default. The choice is remembered in this browser or
desktop profile and applies the next time you open the expanded player. Both
views keep the same audio and queue. See [Now playing](Playback-and-queue#fullscreen-now-playing).

**Settings** in the sidebar contains playback recording, online sources and keys,
automatic lookups and Tagcast update checks. Use the **×** at the right of the
library information banner to hide it. This preference is remembered in the
current browser. Restore it through **Settings → Interface → Show library information
banner**. Hiding this banner does not hide save errors or review warnings, and
changing these preferences does not restart the player.

**Settings → Interface** also lets you show or hide **file format and stream quality**
and **track artists** in the compact player. Both are shown by default. These choices
apply immediately and are remembered in the current browser. The title, album artist
and album stay visible; track and album pages and fullscreen Now playing keep their
information. Hiding the quality label does not change the streaming quality.

## Community

Join [r/Tagcast on Reddit](https://www.reddit.com/r/Tagcast/) for questions, ideas
and discussions with other listeners. Report bugs through
[GitHub Issues](https://github.com/cyberdeliaAI/tagcast/issues).
The Reddit link is also available under **Settings → Community** in Tagcast 0.75.0.
It opens externally without saving preferences or changing playback.

## Contextual help

Choose **?** in the top bar to start help for the page you are viewing. Album
artists explains that artist list; 1001 Albums explains its analysis and matching.
There is no topic chooser or unrelated tour. The **?** inside the album editor,
draft review, Settings and album chooser explains that dialog specifically.

Use **Previous**, **Next**, **Finish**, or **×** / Escape. Tours highlight controls
within the current page or dialog. If content is not available yet, the explanation
stays readable without opening another page. Tours never start playback, analysis
or saves, change preferences, or add browser history. Open drafts stay intact;
closing Help returns focus and the previous scroll position.

## Appearance and sidebar

See [Browsing and discovery](Browsing-and-discovery) for colour palettes, light/dark appearance and sidebar shortcuts. See [Playback and queue](Playback-and-queue) for stream quality and optional play reporting.

## Complete library metadata exports

See [Complete library metadata exports](Exporting-library-metadata#complete-library-metadata-exports).

## Settings and Help

**Export changes** moves from the top bar to **Settings → Change history**. It
downloads the same browser-local JSON history and is disabled when there are no
entries. Exporting does not submit Settings or change iBroadcast. The export
action in Change history remains available.

In the Electron app, **Help → Tagcast Help** opens this Wiki. **Tagcast on Reddit**
and **Tagcast on GitHub** open the community and project home in your system browser,
without changing playback or saving preferences.

## Choose online sources

See [Choose online sources](Online-sources#choose-online-sources).

## Interface refinements

The sidebar's WORKSPACE caption is replaced by a subtle line aligned with the main
header divider. Track disclosures in metadata review have more space above their
separator. Library loading retains its clear heading and progress indicator, with
one of eight approved playful messages per load; messages cycle without repeating
until all eight have appeared. These changes add no iBroadcast requests.

## Consistent dialog controls

Playlist-cover Help sits beside Close in the top-right action group. Playlist
reviews and Devices use the same heading and circular Close control as other
dialogs. Close crosses are drawn with centered strokes rather than a font glyph,
so their alignment is independent of the browser's font rendering. Long headings
can wrap while Help and Close stay together. Keyboard labels and dismissal remain
unchanged.
