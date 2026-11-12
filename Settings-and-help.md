# Settings and help


**New in 1.8.0:** [First setup](First-setup). Earlier screenshots below retain their captured version.

[Documentation home](Home)

Open **Settings** at the bottom of the sidebar. Since 0.85.0 it is a normal page inside the existing application layout. Category links work with Back/Forward and remain usable on narrow screens. Existing saved preferences are retained.

| Category | Main controls | When changes apply |
| --- | --- | --- |
| Interface | Language, library banner, metadata-editing preference and sidebar shortcuts/order | Immediate local choices; language also synchronises with server settings when available. |
| Playback | Compact-player labels, Now playing view, experimental Gapless, streaming quality, play reporting and queue synchronisation | Display/Gapless choices apply immediately or on the next opening/track. Server preferences require **Save changes**. |
| Discovery | 1001 Albums, artist biographies and album information | **Save changes**; analyses remain explicit. |
| Sources & keys | Source selection, keys and automatic editor lookup | **Save changes**; key removal submits the current server settings. |
| Data & exports | Library metadata export and Change history export | Explicit preparation/download actions. |
| About & updates | Community and update controls | Links/manual checks are explicit; the automatic-update switch requires Save. |

Gapless is off by default. Server-backed preferences need the Tagcast server. **Discard changes** only discards unsaved server preferences; it does not undo browser choices already applied immediately. Warnings and errors stay visible. See [What is saved where](Whats-saved-where).

## Saving settings safely

**Since 1.7.0**, a server-settings submission is validated in full before active
configuration changes. An invalid key/field or failed persistence leaves the
previous configuration, requested OAuth scopes and runtime services in place;
omitted fields retain their existing values. Correct the error and review the
form before submitting again. Saved preferences do not grant new OAuth permissions:
features needing extra scopes still require the explicit reconnect/approval flow.

Immediate browser/profile choices remain separate and may already have applied;
Discard changes or a failed server save does not undo those local choices.

<a id="interface-and-playback-settings"></a>

## Interface

- Hide the library information banner with its **×**; restore it using **Show library information banner**. Save errors and review warnings remain visible.

#[![Interface settings with language, the library information banner and metadata-editing preferences.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/settings-interface.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/settings-interface.png)

*Tagcast 1.7.0 guide capture, 11 November 2026. Interface settings with language, the library information banner and metadata-editing preferences.*

## Interface language

**Since 1.4.0**, choose **English**, **Nederlands**, **Deutsch**, **Français**,
**Español** or **日本語** using the small globe/language button in the header or
**Settings → Interface → Language**. **Auto · follow system** uses a supported
browser or system language, with English as the fallback. A remembered manual
choice takes precedence. Existing installations using Auto can therefore start
in their system language after upgrading; choose English explicitly if preferred.

Language changes update the interface and local date/number formatting. They do
not translate music metadata, tag names, filenames or stored reports. Unsaved
dialogs retain their current language and typed values until reopened. Some
Python-server and external-provider messages remain in English. The Wiki stays
in English. See the saved/saving status if a language preference cannot be
persisted; it can be selected again without restarting the app.

### Metadata editing

**Since 1.1.0:** **Apply the album release
year to tracks by default** preselects the album editor's existing track-year
checkbox in new drafts. It starts off, applies immediately and is remembered in
this browser/app profile. You can untick it per draft; review and explicit saving
remain required. Existing drafts and saved years are unchanged. Read the
[availability and selection rules](Upcoming-changes#default-for-applying-album-years-to-tracks).

<a id="appearance-and-sidebar"></a>

## Sidebar

Sidebar choices are directly visible under Interface. Hide optional shortcuts or move them up/down. **Album artists**, **Albums**, **Change history**, Settings and connection controls remain available. **Restore default sidebar** resets the arrangement. Hiding a shortcut does not disable its feature; Recently played and 1001 Albums also need their separate switches.

**Since 1.0.0**, Settings also offers [Upload folders and Date uploaded](Browsing-and-discovery#upload-folders-and-date-uploaded).
These two shortcuts start hidden for both new and existing profiles. Tick either
to show it; Restore default sidebar hides both again.

Since 1.4.0, the sidebar scrolls vertically without a horizontal scrollbar; long
labels wrap. On pointer devices, scrollbars appear on hover or keyboard focus.
A subtle bottom fade indicates more sidebar items. Keyboard navigation and touch
scrolling remain available; system accessibility settings can keep scrollbars
visible.

Since 1.5.5, **Now playing** stays above the scrolling shortcuts. **Sound** beside
Settings opens the existing volume/output controls.

## Listening and player controls

Under **Playback**, **Open Now playing from the cover** chooses **Listening page**
(default) or **Side panel**. **Player controls** chooses **Compact (default)** or
**Spacious**. **Listening page visualisation** offers Off (default), Spectrum or
Stereo VU meters. These are immediate local display preferences; audio playback,
streaming quality and the queue are unchanged. Existing fullscreen/windowed,
artwork, lyrics-source and experimental Gapless settings remain available.
See [the listening guide](Playback-and-queue#listening-page).

**New in 1.7.0:** **Fullscreen visualizations → Visualization** offers Off, Random
and eight effects for expanded Now playing. Random rotates after 30 seconds of
visible playback. This off-by-default, immediate local choice is independent of
the listening page's Spectrum/VU setting. See [effects, rotation and browser limits](Playback-and-queue#eight-optional-music-visualizations).

## Appearance

The top-bar **Theme** menu has independent **Appearance** and **Colour** choices. **Auto · follow system**, **Light** and **Dark** control brightness. **Forest**, **Ocean**, **Warm**, **iBroadcast inspired**, **Apple Music Classic** (since 1.3.0) and **Amber** (since 1.5.5) choose the palette. Opening the menu alone changes nothing; Escape or clicking outside closes it. These choices are remembered in this browser/profile and keep the current audio playing.

**Since 1.2.0:** the custom theme editor offers separate Light/Dark variants, a component preview and JSON import/export. Changes apply only when saved. See [Custom themes](Custom-themes) for the illustrated Amber Original example and downloadable JSON.

<a id="complete-library-metadata-exports"></a>

[![Light appearance settings with custom-theme selection, import/export and the existing theme preview editor.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/settings-appearance.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/settings-appearance.png)

*Tagcast 1.7.0 guide capture, 11 November 2026. Light appearance settings with custom-theme selection, import/export and the existing theme preview editor.*

## Export library metadata

Choose optional included data, then **Prepare JSON export** or **Prepare CSV ZIP**. When ready, choose **Download**. It exports the complete loaded library rather than filtered results, excludes audio/images and has no restore function. See [the export guide](Exporting-library-metadata).

## Change history

**Export changes ↓** downloads this browser's history as JSON and is disabled when empty. The same export is available inside Change history. It is separate from a library metadata export and does not change iBroadcast. Read [history limits and recovery](Saving-and-history#overview-and-change-history).

## Community

The project website is **[tagcast.app](https://tagcast.app/)**. In 1.0.0, open it from **About & updates → Community** or the desktop **Help** menu.

**Join r/Tagcast on Reddit ↗** opens [r/Tagcast](https://www.reddit.com/r/Tagcast/) for questions, ideas and discussion. Report reproducible problems through [GitHub Issues](https://github.com/cyberdeliaAI/tagcast/issues).

## Playback

- **Show file format and stream quality in the compact player** and **Show track artists in the compact player** are enabled by default. Hiding a label does not change the stream or remove information from track/album pages or expanded Now playing.
- **Now playing view → Fullscreen** (default) or **In app window** chooses how the expanded player opens next time. Both keep the same audio and queue. The desktop **View → Toggle Full Screen** command is independent. See [Now playing](Playback-and-queue#fullscreen-now-playing).

**Since 1.4.0:** **Now playing artwork → Album cover** (default) or
**Spinning CD** changes only the expanded artwork presentation. The choice is local
and immediate. See the [illustrated CD-view guide](Playback-and-queue#optional-cd-view).

Compact-player information and **Now playing view** are under Playback in 0.85.0; the earlier Interface section addresses remain for existing links. **Gapless playback for albums in order** is experimental and off by default. Its switch applies on the next track; use Original quality for the measured FLAC path. Starting can take longer, and unsupported transitions use standard playback. Expand **Supported audio and limitations** for details, or read the [Gapless guide](Gapless-playback).

**Streaming quality** offers MP3 bitrates or **Original file (Premium)**. Known free accounts see their MP3 128 kbps quality instead of Premium choices. A new quality applies to the next track; file format and streaming quality are separate.

**Record played tracks in iBroadcast** is off by default. When enabled and saved, Tagcast reports a track after more than ten seconds of actual listening and shows **Recently played** in the sidebar. See [play reporting](Playback-and-queue#play-reporting) and [streaming quality](Playback-and-queue#streaming-quality-and-track-display).

Tagcast 1.0.0 includes the desktop [Mini Player](Playback-and-queue#desktop-mini-player).
Its Pin and window size are desktop-profile choices, separate from the expanded
Now playing view. Opening it preserves the current audio and queue.

**Since 1.3.0**, **Now playing lyrics** selects native-only or the online source
order, with a separate optional cover background. These browser/profile choices
apply immediately and do not save lyrics. See [the lyrics guide](Lyrics#now-playing-lyrics).
The optional live spectrum also belongs to Playback and can be switched off.

[![Playback settings scrolled to streaming, listening history and devices/queue synchronisation; this is not the upper Gapless switch.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/settings-playback.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/settings-playback.png)

*Tagcast 1.7.0 guide capture, 11 November 2026. Playback settings scrolled to streaming, listening history and devices/queue synchronisation; this is not the upper Gapless switch.*

## Devices & queue synchronisation

**Enable queue synchronisation and remote control** is off by default. Save first, then use **Reconnect iBroadcast** to approve queue permissions. **Devices** controls connection or remote-device choice; enabling the setting alone does not start local playback. Read the [experimental remote-control guide](Queue-synchronisation) before using it.

## Discovery

**Enable 1001 Albums** shows its optional sidebar page after Save. Use **Open 1001 Albums**, then **Analyse my library** when you choose. Saving this switch does not start an analysis. Bundled album background texts remain available even with the discovery page disabled. See [1001 Albums](1001-Albums).

[![Discovery settings with opt-in 1001 Albums and artist-biography controls.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/settings-discovery.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/settings-discovery.png)

*Tagcast 1.7.0 guide capture, 11 November 2026. Discovery settings with opt-in 1001 Albums and artist-biography controls.*

## Artist biographies

**Show artist biographies from TheAudioDB** is off by default. After Save, visiting an artist can fetch missing/outdated English text. It sends that artist name, not a library scan. See [artist pages](Artist-profiles#optional-artist-biographies).

## Album information

**Show album information from TheAudioDB** is off by default. After Save, a visited album can use its artist/full title for a strict lookup. Available local 1001 Albums text takes priority without contacting TheAudioDB for that album. See [album information](Album-details#optional-album-information).

<a id="choose-online-sources"></a>

## Online sources & keys

Select the providers used for metadata, image and lyrics suggestions. A selected source requiring a key stays unavailable until a key is provided. Disabling a source keeps its saved/environment key. **Remove** deletes a saved key separately from unchecking the source; because it submits the current server-settings form, review other pending preferences before using it. Environment-provided keys must be managed outside Tagcast.

**Look up an album in selected sources as soon as you open it** controls automatic editor lookups. Turning this off still permits explicit **Search** with selected sources. The biographies/album-information switches above are independent; LRCLIB is contacted by explicit Find lyrics or the separately enabled online Now playing mode while its Lyrics view is open. iBroadcast only remains the display default. See [source details and keys](Online-sources).

## Tagcast updates

**Automatically check for new stable releases** enables public GitHub checks, at most once a day. **Check for updates** runs a manual check. **View release & downloads →** appears when an update is available. Updating is manual; no iBroadcast credentials or library data are sent. See [installation and updates](Getting-started#updating-tagcast).

<a id="settings-and-help-1"></a>

## Desktop Help menu

In the desktop app, **Help → Tagcast Help**, **Tagcast on Reddit** and **Tagcast on GitHub** open the Wiki, community and project home in your system browser. They do not save settings or change playback.

## Contextual help

Choose **?** in the top bar for help on the current page. The **?** in supported dialogs, including the metadata editor, draft review and album chooser, explains that dialog. Use **Previous**, **Next**, **Finish**, **×** or Escape. Tours explain/highlight the existing controls without starting playback, analysis or saves. Closing Help restores focus and scroll.

<a id="interface-refinements"></a>
<a id="consistent-dialog-controls"></a>

## Keyboard and dialog controls

Use Tab/Shift+Tab to move through controls; focused buttons show an outline. Arrow keys and Home/End operate supported tabs/menus, and Enter/Space choose. Escape dismisses menus or dialogs according to the current workflow; unsaved imports can ask whether to keep working. Playlist reorder handles also support Up/Down and **Move to position…**.

When the narrow Tracks table needs horizontal scrolling, Tab reaches **Track search results**, then Left/Right scrolls it. On supported browsers/operating systems, media keys control playback; availability varies. Native audio controls keep their standard keyboard behaviour. These are contextual controls, not a separate global shortcut system.

See [Troubleshooting](Troubleshooting) for missing controls, an older interface or unexpected save results.

## Music uploads

**Since 1.2.0**, **Data & exports → Music uploads** offers an off-by-default
**Enable music uploads** setting. Save it first, then use **Approve upload
permission…** to reconnect if needed. Once permission is approved, the button is
hidden and Settings confirms approval. **Open Uploads →** goes to the reviewed
selection workflow. Enabling or authorizing does not send audio; only explicit
**Start uploads** does. See [Music uploads](Music-uploads).

## Remembered desktop window size

The desktop app remembers resized main and Mini Player windows in its own profile.
This does not change the Now playing Fullscreen / In app window preference or add
another playback engine.
