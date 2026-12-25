# Settings and help

[Home](Home) › [Help and reference](Home#help-and-reference)

Open **Settings** at the bottom of the sidebar. It is a normal page inside the application layout. Its category links work with Back and Forward and stay usable on narrow screens. New to Tagcast? [First setup](First-setup) walks you through the most useful choices.

| Category | Main controls | When changes apply |
| --- | --- | --- |
| [Account](#account) | Your iBroadcast connection and **Disconnect** | Immediate, after you confirm. |
| [Optional features](#optional-features) | Every feature you can switch on or off, on one page | As in the feature's own category; the **Save changes** button appears when needed. |
| [Interface](#interface) | First setup, language, long lists, sidebar shortcuts and order | Immediate local choices; the language is saved for every browser and the desktop app on this computer. |
| [Playback](#playback) | Player labels, Now playing view, lyrics source, player spectrum, visualizations, equalizer and volume levelling, experimental Gapless, streaming quality, play reporting, queue synchronisation | Display, sound and Gapless choices apply immediately or on the next opening or track. Server preferences need **Save changes**. |
| [Library & editing](#library--editing) | Metadata editing and multi-disc guidance | The editing preference applies immediately. |
| [Discovery](#discovery) | Similar music, 1001 Albums, artist biographies, album information | **Save changes**; analyses remain explicit. |
| [Appearance](#appearance) | Light, Dark or Auto, colour palette, custom themes | Immediate local choices; a custom theme applies when you save it. |
| [Sources & keys](#online-sources--keys) | Source selection, keys, automatic editor lookup | **Save changes**; removing a key submits the current server settings. |
| [Data & files](#data--files) | Library metadata export, comparing exports, Change history export, music uploads, reviewed trash emptying | Explicit preparation, download and approval actions. |
| [About & updates](#about--updates) | Community and update controls | Links and manual checks are explicit; the daily automatic-check switch needs Save. The desktop dialog has a separate local automatic-download preference. |

Server-backed preferences need the Tagcast server. **Discard changes** discards only unsaved server preferences; it does not undo browser choices that already applied immediately. Warnings and errors stay visible. For where each setting lives, see [What is saved where](Whats-saved-where).

## Saving settings safely

A server-settings submission is validated in full before the active configuration changes. An invalid key or field, or a failed save to disk, leaves the previous configuration, requested OAuth scopes and running services in place, and omitted fields keep their values. Correct the error, review the form and submit again.

Saved preferences never grant new OAuth permissions: features that need extra scopes still need the explicit reconnect and approval flow. Immediate browser or profile choices stay separate and may already have applied, so Discard changes or a failed server save does not undo them.

## Account

**Settings → Account** shows which iBroadcast account is connected. **Disconnect** removes the sign-in and library cache from this computer; see [Local sign-in data](Connecting-to-iBroadcast#local-sign-in-data). The status button at the bottom of the sidebar opens the same connection details.

## Optional features

**Settings → Optional features** lists everything you can switch on or off. Each feature has a short description of what it does and what it sends. The list is grouped into features that use other online services, use your iBroadcast account, or stay on this computer.

A switch here is the same setting as in its own category. **More in …** opens that category. A feature that your browser, streaming quality or account does not support stays disabled.

<a id="interface-and-playback-settings"></a>

## Interface

Dismiss the library information banner with **×**. Tagcast remembers the dismissal in this browser or desktop profile.

[![Interface settings with language, the library information banner and metadata-editing preferences.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/settings-interface.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/settings-interface.png)

*Tagcast 1.7.0 guide capture, 11 November 2026. Interface settings with language, the library information banner and metadata-editing preferences.*

### Interface language

Choose **English**, **Nederlands**, **Deutsch**, **Français**, **Español** or **日本語** under **Settings → Interface → Language**. **Automatic** uses a supported browser or system language, with English as the fallback. A remembered manual choice takes precedence, so an installation that uses Automatic may start in your system language; choose English explicitly if you prefer it.

Changing the language updates the interface and the local date and number formatting. It does not translate music metadata, tag names, filenames or stored reports. Unsaved dialogs keep their current language and typed values until reopened. Some Python-server and external-provider messages stay in English, and the Wiki is in English. If a language preference cannot be saved, the status says so and you can choose it again without restarting.

<a id="appearance-and-sidebar"></a>

### Long lists

**Show** sets how many albums, artists or other items a page holds: 24, 50, 100 or 200, or **Continuous scroll**. See [Continuous scroll](Browsing-and-discovery#continuous-scroll) for the pages it applies to.

### Sidebar

The sidebar groups its shortcuts under **Listen**, **Library** and **Manage**. Tick the optional shortcuts you want and move them up and down within their group. **Now playing**, **Albums**, **Artists**, **Browse**, **Change history**, Settings and the connection controls always stay available, and **Restore default sidebar** resets the arrangement. Hiding a shortcut does not disable its feature; Recently played, Uploads and 1001 Albums also need their own switches.

The tabs of Artists and Browse, such as **Composers**, **Genres**, **Tags**, **Years** and **Upload folders**, can each get a shortcut of their own. These start hidden; the tabs themselves are always there. See [Workspace controls](Workspace-controls#navigation).

The sidebar scrolls vertically without a horizontal scrollbar, and long labels wrap. On pointer devices the scrollbars appear on hover or keyboard focus, and a subtle fade at the bottom indicates more items. Keyboard navigation and touch scrolling remain available, and system accessibility settings can keep scrollbars visible. The sidebar can also be collapsed; see [Workspace controls](Workspace-controls#navigation).

## Playback

[![Playback settings scrolled to streaming, listening history and devices/queue synchronisation; this is not the upper Gapless switch.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/settings-playback.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/settings-playback.png)

*Tagcast 1.7.0 guide capture, 11 November 2026. Playback settings scrolled to streaming, listening history and devices/queue synchronisation; this is not the upper Gapless switch.*

### Listening and player controls

These are immediate local display preferences. Audio playback, streaming quality and the queue are unchanged.

- **Show file format and stream quality in the player bar** and **Show other track artists alongside the album artist** decide what the player bar shows. Hiding a label does not change the stream or remove information from track and album pages or the expanded view.
- **Listening page visualisation** offers Off (default), Spectrum or Stereo VU meters.
- **Fullscreen visualizations → Visualization** offers Off, Random and eleven effects for the expanded view. Random rotates after 30 seconds of visible playback. It is off by default and independent of the listening page's Spectrum / VU setting. See [effects, rotation and browser limits](Now-playing#optional-music-visualizations).
- **Now playing view** chooses **Fullscreen** (default) or **In app window** for the expanded view. Both keep the same audio and queue, and the desktop **View → Toggle Full Screen** command is independent. **Now playing artwork** chooses **Album cover** (default), **Spinning CD** or **Vinyl**. See [Now playing](Now-playing#fullscreen-now-playing).
- **Now playing lyrics** selects iBroadcast only or the online source order. The choice applies immediately and does not save lyrics. See [the lyrics guide](Lyrics#now-playing-lyrics).
- **Player spectrum** shows live bars next to the title, over the cover or along the top edge of the player bar, or **Off**. See [the spectrum](Now-playing#lyrics-and-optional-spectrum).
- **Equalizer and volume levelling** has the switches for both. They are off by default; the bands and presets are in the [Sound window](Playback-and-queue#equalizer-and-volume-levelling).
- The desktop [Mini Player](Now-playing#desktop-mini-player) keeps its Pin and window size in the desktop profile, separately from the expanded view. Opening it keeps the current audio and queue.

### Streaming, Gapless and play reporting

- **Streaming quality** offers MP3 bitrates or **Original file (Premium)**. Known free accounts see their MP3 128 kbps quality instead of Premium choices. A new quality applies to the next track. File format and streaming quality are separate.
- **Enable gapless playback for albums in order** is experimental and off by default. It requires Premium and **Original file**. Its switch applies on the next track. Starting can take longer, and unsupported transitions use standard playback. Expand **Supported audio and limitations** for details, or read the [Gapless guide](Gapless-playback).
- **Record played tracks in iBroadcast** is off by default. When enabled and saved, Tagcast reports a track after more than ten seconds of actual listening and shows **Recently played** in the sidebar. See [play reporting](Playback-and-queue#play-reporting) and [streaming quality](Playback-and-queue#streaming-quality-and-track-display).

### Devices & queue synchronisation

**Enable queue synchronisation and remote control** is off by default. Save first, then use **Reconnect iBroadcast** to approve the queue permissions. **Devices** controls the connection or the remote-device choice; enabling the setting alone does not start local playback. Read the [experimental remote-control guide](Queue-synchronisation) before using it.

## Library & editing

### Metadata editing

**Apply the album release year to tracks by default** preselects the album editor's track-year checkbox in new drafts. It starts off, applies immediately and is remembered in this browser or app profile. You can untick it for each draft, and review and explicit saving are still required. Existing drafts and saved years do not change. See [the selection rules](Editing-metadata#default-for-applying-album-years-to-tracks).

### Multi-disc albums

The settings explain how to keep every disc editable. The warning is highlighted when iBroadcast is combining albums. To edit album information, turn off **Combine Multi-Disc Album Sets** in iBroadcast and reload the library in Tagcast. See [Multi-disc albums](Multi-disc-albums).

## Discovery

### Similar music

Under **Suggestion source**, choose **ListenBrainz**, **Last.fm** or **Local genres**, then **Save changes**. ListenBrainz is the default when no preference is saved. Open the **Similar** tab on an artist page to start discovery. See [similar music](Artist-profiles#similar-in-your-library).


**Enable 1001 Albums** adds the page as a tab under **Browse** after Save. Use **Open 1001 Albums**, then **Analyse my library** when you choose; saving the switch does not start an analysis. Bundled album background texts stay available even when the discovery page is disabled. See [1001 Albums](1001-Albums).

[![Discovery settings with opt-in 1001 Albums and artist-biography controls.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/settings-discovery.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/settings-discovery.png)

*Tagcast 1.7.0 guide capture, 11 November 2026. Discovery settings with opt-in 1001 Albums and artist-biography controls.*

### Artist biographies

**Show artist biographies from TheAudioDB** is off by default. After Save, visiting an artist can fetch missing or outdated English text. It sends that artist's name, not a library scan. See [artist pages](Artist-profiles#optional-artist-biographies).

### Album information

**Show album information from TheAudioDB** is off by default. After Save, a visited album can use its artist and full title for a strict lookup. Available local 1001 Albums text takes priority and does not contact TheAudioDB for that album. See [album information](Album-details#optional-album-information).

## Appearance

**Settings → Appearance** has independent choices for brightness and colour. **Auto**, **Light** and **Dark** control brightness; Auto follows your system. **Forest**, **Ocean**, **Warm**, **iBroadcast inspired**, **Apple Music Classic** and **Amber** choose the palette, and your saved themes appear under **My themes**. These choices are remembered in this browser or profile and keep the current audio playing.

The custom theme editor offers separate Light and Dark variants, a component preview and JSON import and export. Changes apply only when saved. See [Custom themes](Custom-themes) for the Amber Midnight and Amber Original themes and downloadable JSON files.

[![Light appearance settings with custom-theme selection, import/export and the existing theme preview editor.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/settings-appearance.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/settings-appearance.png)

*Tagcast 1.7.0 guide capture, 11 November 2026. Light appearance settings with custom-theme selection, import/export and the existing theme preview editor.*

<a id="choose-online-sources"></a>

## Online sources & keys

Select the providers used for metadata, image and lyrics suggestions. A selected source that needs a key stays unavailable until you provide one. Disabling a source keeps its saved or environment key. **Remove** deletes a saved key separately from unchecking the source; because it submits the current server-settings form, review other pending preferences first. Keys provided through the environment must be managed outside Tagcast.

**Look up an album in selected sources as soon as you open it** controls automatic editor lookups. With it off, an explicit **Search** still uses the selected sources. The biography and album-information switches above are independent. LRCLIB is contacted by an explicit **Find lyrics**, or by the separately enabled online Now playing mode while its Lyrics view is open; iBroadcast only remains the display default. See [source details and keys](Online-sources).

<a id="complete-library-metadata-exports"></a>

<a id="data--exports"></a>

## Data & files

### Export library metadata

Choose the optional data to include, then **Prepare JSON export** or **Prepare CSV ZIP**. When it is ready, choose **Download**. The export covers the complete loaded library, not filtered results, leaves out audio and images, and has no restore function. See [the export guide](Exporting-library-metadata).

### Compare two exports

See what changed between two JSON exports, or between an export and the loaded library. The files stay on your computer. See [comparing exports](Exporting-library-metadata#compare-two-exports).

### Change history

**Export changes ↓** downloads this browser's history as JSON and is disabled when the history is empty. The same export is available inside Change history. It is separate from a library metadata export and does not change iBroadcast. See [history limits and recovery](Saving-and-history#overview-and-change-history).

### Music uploads

**Enable music uploads** is off by default. Save it first, then use **Approve upload permission…** to reconnect if needed. Once permission is approved the button disappears and Settings confirms the approval. **Open Uploads →** goes to the reviewed selection workflow. Enabling or authorising never sends audio; only an explicit **Start uploads** does. See [Music uploads](Music-uploads).

### iBroadcast trash

**Review iBroadcast trash…** opens a current, separately confirmed review. Emptying needs an acknowledgement and extra confirmation, followed by fresh read-back. It moves files to Unavailable Files rather than deleting them permanently. Opening Settings does not read or empty the trash. See [emptying the trash](Trash-and-duplicates#empty-the-ibroadcast-trash).

## About & updates

### Tagcast updates

**Automatically check for new stable releases** enables public GitHub checks, at most once a day. **Check for updates** checks immediately. **View release & downloads →** opens a newer release's notes inside Tagcast; the dialog also links to the official release page. Supported desktop installations offer an explicit download and confirmed installation; Windows, portable, Homebrew and source copies keep their respective manual routes. Automatic downloading starts off, and ordinary Quit never installs an update. No iBroadcast credentials or library data are sent. From 1.8.0 or earlier, install the latest stable release manually once. See [Updating Tagcast](Updating-Tagcast).

### Community

The project website is **[tagcast.app](https://tagcast.app/)**. Open it from **About & updates → Community** or the desktop **Help** menu. **Join r/Tagcast on Reddit ↗** opens [r/Tagcast](https://www.reddit.com/r/Tagcast/) for questions, ideas and discussion. Report reproducible problems through [GitHub Issues](https://github.com/cyberdeliaAI/tagcast/issues).

### Remembered desktop window size

The desktop app remembers the size of the main and Mini Player windows in its own profile, and whether the main window was maximised or fullscreen. This does not change the Now playing Fullscreen / In app window preference or add another playback engine.

<a id="settings-and-help-1"></a>

## Desktop Help menu

In the desktop app, **Help → Tagcast Help**, **Tagcast Website**, **Tagcast on Reddit** and **Tagcast on GitHub** open the Wiki, the website, the Reddit community or the project home on GitHub in your system browser. They do not save settings or change playback.

## Contextual help

Choose **?** at the top right of a page for help on that page. The **?** in supported dialogs, including the metadata editor, draft review and album chooser, explains that dialog. Use **Previous**, **Next**, **Finish**, **×** or Escape. The tours explain and highlight existing controls without starting playback, analysis or saves, and closing Help restores your focus and scroll position.

<a id="interface-refinements"></a>
<a id="consistent-dialog-controls"></a>

## Keyboard and dialog controls

Use Tab and Shift+Tab to move through controls; a focused button shows an outline. Arrow keys and Home/End operate supported tabs and menus, and Enter or Space choose. Escape dismisses menus or dialogs according to the current workflow, and unsaved imports can ask whether to keep working. Playlist reorder handles also support Up/Down and **Move to position…**.

When the narrow Tracks table needs horizontal scrolling, Tab reaches **Track search results**, then Left or Right scrolls it. On supported browsers and operating systems media keys control playback; availability varies. Native audio controls keep their standard keyboard behaviour. These are contextual controls, not a separate global shortcut system.

See [Troubleshooting](Troubleshooting) for missing controls, an older interface or unexpected save results.
