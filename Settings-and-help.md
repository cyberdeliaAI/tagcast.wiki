# Settings and help

[Documentation home](Home)

Open **Settings** at the bottom of the sidebar. On a narrow screen, open the navigation menu first. The table follows the dialog's order.

| Section | Main controls | When changes apply |
| --- | --- | --- |
| [Interface](#interface) | Banner, compact-player information, Now playing view | Immediately; remembered in this browser/profile. View mode applies on next opening. |
| [Sidebar](#sidebar) | Show/hide shortcuts and order | Immediately; remembered here. |
| [Export library metadata](#export-library-metadata) | Prepare JSON or CSV ZIP, then Download | Explicit action; no Settings Save needed. |
| [Change history](#change-history) | Export changes | Explicit download; no Settings Save needed. |
| [Community](#community) | Reddit link | Opens externally. |
| [Playback](#playback) | Quality and play reporting | **Save**; quality applies to the next track. |
| [Devices & queue synchronisation](#devices--queue-synchronisation) | Enable remote control and Reconnect iBroadcast | **Save** the switch, then reconnect/approve separately. |
| [Discovery](#discovery) | Enable 1001 Albums | **Save**, then start analysis explicitly. |
| [Artist biographies](#artist-biographies) | Optional TheAudioDB artist text | **Save**. |
| [Album information](#album-information) | Optional TheAudioDB album text | **Save**. |
| [Online sources & keys](#online-sources--keys) | Source selection, keys, automatic editor lookup | **Save**. A key's **Remove** action also submits the form's current server settings. |
| [Tagcast updates](#tagcast-updates) | Automatic checks, manual Check for updates | **Save** the automatic switch; manual check is explicit. |

Playback and server-backed sections need the Tagcast server. **Cancel** does not undo Interface/Sidebar changes already applied immediately. These local display choices do not change playback quality or save music metadata. See [What is saved where](Whats-saved-where) for their storage scope.

<a id="interface-and-playback-settings"></a>

## Interface

- Hide the library information banner with its **×**; restore it using **Show library information banner**. Save errors and review warnings remain visible.
- **Show file format and stream quality in the compact player** and **Show track artists in the compact player** are enabled by default. Hiding a label does not change the stream or remove information from track/album pages or expanded Now playing.
- **Now playing view → Fullscreen** (default) or **In app window** chooses how the expanded player opens next time. Both keep the same audio and queue. The desktop **View → Toggle Full Screen** command is independent. See [Now playing](Playback-and-queue#fullscreen-now-playing).

<a id="appearance-and-sidebar"></a>

## Sidebar

Expand **Choose shortcuts and order** to hide optional shortcuts or move them up/down. **Album artists**, **Albums**, **Change history**, Settings and connection controls remain available. **Restore default sidebar** resets the arrangement. Hiding a shortcut does not disable its feature; Recently played and 1001 Albums also need their separate switches.

## Appearance

The top-bar **Theme** menu has independent **Appearance** and **Colour** choices. **Auto · follow system**, **Light** and **Dark** control brightness. **Forest**, **Ocean**, **Warm** and **iBroadcast inspired** choose the palette. Opening the menu alone changes nothing; Escape or clicking outside closes it. These choices are remembered in this browser/profile and keep the current audio playing.

<a id="complete-library-metadata-exports"></a>

## Export library metadata

Choose optional included data, then **Prepare JSON export** or **Prepare CSV ZIP**. When ready, choose **Download**. It exports the complete loaded library rather than filtered results, excludes audio/images and has no restore function. See [the export guide](Exporting-library-metadata).

## Change history

**Export changes ↓** downloads this browser's history as JSON and is disabled when empty. The same export is available inside Change history. It is separate from a library metadata export and does not change iBroadcast. Read [history limits and recovery](Saving-and-history#overview-and-change-history).

## Community

**Join r/Tagcast on Reddit ↗** opens [r/Tagcast](https://www.reddit.com/r/Tagcast/) for questions, ideas and discussion. Report reproducible problems through [GitHub Issues](https://github.com/cyberdeliaAI/tagcast/issues).

## Playback

**Streaming quality** offers MP3 bitrates or **Original file (Premium)**. Known free accounts see their MP3 128 kbps quality instead of Premium choices. A new quality applies to the next track; file format and streaming quality are separate.

**Record played tracks in iBroadcast** is off by default. When enabled and saved, Tagcast reports a track after more than ten seconds of actual listening and shows **Recently played** in the sidebar. See [play reporting](Playback-and-queue#play-reporting) and [streaming quality](Playback-and-queue#streaming-quality-and-track-display).

## Devices & queue synchronisation

**Enable queue synchronisation and remote control** is off by default. Save first, then use **Reconnect iBroadcast** to approve queue permissions. **Devices** controls connection or remote-device choice; enabling the setting alone does not start local playback. Read the [experimental remote-control guide](Queue-synchronisation) before using it.

## Discovery

**Enable 1001 Albums** shows its optional sidebar page after Save. Use **Open 1001 Albums**, then **Analyse my library** when you choose. Saving this switch does not start an analysis. Bundled album background texts remain available even with the discovery page disabled. See [1001 Albums](1001-Albums).

## Artist biographies

**Show artist biographies from TheAudioDB** is off by default. After Save, visiting an artist can fetch missing/outdated English text. It sends that artist name, not a library scan. See [artist pages](Artist-profiles#optional-artist-biographies).

## Album information

**Show album information from TheAudioDB** is off by default. After Save, a visited album can use its artist/full title for a strict lookup. Available local 1001 Albums text takes priority without contacting TheAudioDB for that album. See [album information](Album-details#optional-album-information).

<a id="choose-online-sources"></a>

## Online sources & keys

Select the providers used for metadata, image and lyrics suggestions. A selected source requiring a key stays unavailable until a key is provided. Disabling a source keeps its saved/environment key. **Remove** deletes a saved key separately from unchecking the source; because it submits the current server-settings form, review other pending preferences before using it. Environment-provided keys must be managed outside the dialog.

**Look up an album in selected sources as soon as you open it** controls automatic editor lookups. Turning this off still permits explicit **Search** with selected sources. The biographies/album-information switches above are independent; LRCLIB is only contacted by explicit lyrics lookup. See [source details and keys](Online-sources).

## Tagcast updates

**Automatically check for new stable releases** enables public GitHub checks, at most once a day. **Check for updates** runs a manual check. **View release & downloads →** appears when an update is available. Updating is manual; no iBroadcast credentials or library data are sent. See [installation and updates](Getting-started#updating-tagcast).

<a id="settings-and-help-1"></a>

## Desktop Help menu

In the desktop app, **Help → Tagcast Help**, **Tagcast on Reddit** and **Tagcast on GitHub** open the Wiki, community and project home in your system browser. They do not save settings or change playback.

## Contextual help

Choose **?** in the top bar for help on the current page. The **?** in supported dialogs, including the metadata editor, draft review, Settings and album chooser, explains that dialog. Use **Previous**, **Next**, **Finish**, **×** or Escape. Tours explain/highlight the existing controls without starting playback, analysis or saves. Closing Help restores focus and scroll.

<a id="interface-refinements"></a>
<a id="consistent-dialog-controls"></a>

## Keyboard and dialog controls

Use Tab/Shift+Tab to move through controls; focused buttons show an outline. Arrow keys and Home/End operate supported tabs/menus, and Enter/Space choose. Escape dismisses menus or dialogs according to the current workflow; unsaved imports can ask whether to keep working. Playlist reorder handles also support Up/Down and **Move to position…**.

When the narrow Tracks table needs horizontal scrolling, Tab reaches **Track search results**, then Left/Right scrolls it. On supported browsers/operating systems, media keys control playback; availability varies. Native audio controls keep their standard keyboard behaviour. These are contextual controls, not a separate global shortcut system.

See [Troubleshooting](Troubleshooting) for missing controls, an older interface or unexpected save results.
