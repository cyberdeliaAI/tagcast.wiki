# Playback and queue


**New in 1.8.0:** [Playlist and current-playback Details panel](Workspace-controls). Earlier screenshots below retain their captured version.

[Documentation home](Home)

Open an album and choose **Play album**, or use ▶ beside a track to start there and continue through the album. Playback continues while you browse or edit.

[Controls](#player-controls) · [Remembered queue](#keeping-a-queue) · [Remove a position](#remove-individual-play-queue-entries) · [Sound and output](#audio-output) · [Streaming quality](#streaming-quality-and-track-display) · [Now playing views](#fullscreen-now-playing) · [Play reporting](#play-reporting) · [Recently played](#recently-played)

## Player controls

| Control | What happens |
|---|---|
| **Play album / ▶ on a track** | Starts that album, from the chosen track, and replaces the existing queue. Clicking the already-current track toggles pause/play. |
| **+ ▾** on an album card / **Queue ▾** on its page | Opens a menu for the entire album, including every disc of a set. Opening the menu does not change playback. |
| **+ ▾** beside a track | Opens the same menu for just that track. Use the arrow keys to choose, Escape to close, or click outside. |
| **Add to queue** in the menu | Appends the chosen track or album without interrupting the current track. An empty queue starts playing when you add to it. |
| **Now playing in the sidebar / player cover** | The sidebar opens the listening page. The cover opens the listening page or side panel according to your preference. Click a queue entry to jump to it. |
| **Play next** in the menu | Adds a track or a full album to Up next in click order, preserving disc/track order. Up next is consumed before returning to the original queue. |
| **Add to playlist…** in a track's **+ ▾** menu | Reviews adding only that track to a private new playlist or an existing playlist. Available in album tracks, Tracks, Favourites, Recently played and playlist tracks. |
| **Repeat (↻ / ↻ Queue / ↻ Track)** | Cycles Off → Queue → Track. Queue repeat preserves album order; Track repeat applies when a track ends naturally. |
| **Save as playlist…** | Prepares a review of the queue before creating a private native playlist or appending to an existing playlist. |
| **Clear queue & stop** | Stops playback and removes the entire queue, including the current track. |

Use previous/next, seek and volume controls while browsing. The player's album artist and album title link to their pages. A distinct track performer appears separately and opens albums featuring that performer.

The player stays at the bottom of the window. Previous and Next surround the
playback controls, with Like/Dislike beside the player. **Settings → Playback →
Player controls** offers **Compact (default)** and **Spacious** layouts. The
expanded-view icon opens a focused cover/CD view, either fullscreen or inside
the window, as [described below](#fullscreen-now-playing).

[![Tagcast 0.80.0 track search with the compact player and its playback, output and queue controls](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/2026-10-23/tracks-compact-player.jpg)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/2026-10-23/tracks-compact-player.jpg)

*0.80.0 compact player, shown with a sample library. Select a screenshot to open the full-size image.*

## Listening page

With an empty queue, **1.6.0** shows one **Browse albums** action. The empty lyrics
panel and queue controls stay hidden until there is something to play. This does
not start playback automatically.

**Since 1.5.5**, the fixed **Now playing** shortcut above the scrolling sidebar
opens a dedicated page. Artwork, linked performer/album details, format information
and **Edit tags… / Add to playlist** sit beside the lyrics panel. Only the queue
and lyrics need to scroll on a suitably sized desktop window; narrow windows adapt
the layout. The background follows the artwork and respects Light/Dark appearance.

**Settings → Playback → Open Now playing from the cover** chooses **Listening page**
(default) or the existing **Side panel** for the player-cover shortcut. The fixed
sidebar shortcut still opens the page. **Listening page visualisation** offers
Off, Spectrum or Stereo VU meters, off by default. These observe the existing
player where supported, without starting another audio engine. The meters are
uncalibrated digital visualisations, not measurements of speaker loudness.

Queue rows show artwork and an actions menu (**…**), including track actions and
**Remove from play queue**. **Save as playlist…** and **Clear queue & stop** remain
beside the queue heading. Editing tags still opens the existing reviewed editor;
online lyrics on this page are display-only.

## Desktop Mini Player

**Included since 1.0.0.** Choose **View → Open Mini
Player**, press **Cmd/Ctrl+Shift+M**, or choose **Mini Player** in expanded Now
playing. Artwork and track information sit above transport and a track-relative
seek bar. Pin keeps the window on top where supported; it is unavailable on
Linux/Wayland. Window bounds and Pin are remembered in the desktop profile.

Opening it hides the main window. **Open Tagcast**, closing the Mini Player or
returning to the main window restores the full interface and closes the compact
window. Playback continues through the same audio element and queue, including
supported experimental Gapless playback. It does not create a second player.
Normal Quit still stops the app; existing unsaved-change warnings apply.
Python/browser use retains its existing player.

[![The compact native Mini Player with artwork, transport, seek, pin and return-to-window controls in Light appearance.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/mini-player.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/mini-player.png)

*Tagcast 1.7.0 guide capture, 11 November 2026. The compact native Mini Player with artwork, transport, seek, pin and return-to-window controls in Light appearance.*

## Keeping a queue

**Since 1.5.5, the local queue is remembered** in the same browser/desktop profile
and local address, separately for each account. Tagcast restores track order,
repeated occurrences, Up next, the selected track, Repeat and Shuffle against current
library metadata. It never starts audio automatically. Press Play to start the
selected track from the beginning; elapsed playback time is not restored.

Recovery is bounded to 10,000 queue entries and depends on available browser storage.
Missing library tracks are omitted. Clearing the queue also clears its saved list.
A different browser/profile/address has separate storage; clearing site data removes
it. **Save as playlist…** remains the way to keep a native iBroadcast playlist
available on other devices. Optional queue synchronisation takes priority while it
owns playback and is separate from local recovery.

**Play next** puts new tracks or whole albums in **Up next**, ahead of the regular queue, in the order you added them. After these entries play, Tagcast returns to the regular queue. Optional [queue synchronisation](Queue-synchronisation) is a separate, opt-in mode.

[![Pet Shop Boys in Now playing with album artwork, stereo meters, synchronised LRCLIB lyrics, the queue and compact player.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/8428a6238f6e11f86d7dcdf834f7e51c6dffc10c/docs/screenshots/2026-11-11-interface/now-playing-lyrics-queue.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/8428a6238f6e11f86d7dcdf834f7e51c6dffc10c/docs/screenshots/2026-11-11-interface/now-playing-lyrics-queue.png)

*Tagcast 1.7.0: Now playing with lyrics, queue and compact transport controls. LRCLIB attribution and the temporary-display label remain visible.*

## Remove individual play queue entries

In **Now playing → Play queue**, open a row's **…** menu and choose
**Remove from play queue** to remove that occurrence. The title/artist part of
the row remains a separate Play button. Menus support keyboard navigation and
Escape to dismiss.

Removing a track before or after the current one keeps the current audio and
listening position intact. Removing the current entry selects the following
track, preserving a paused state. If no track follows, playback pauses on the
preceding retained entry so the player and queue remain reachable without starting
audio again. Removing the only entry stops the
player. Repeated track IDs are separate positions: only the chosen occurrence is
removed, including an entry in Up next. The queue stays at the same scroll position.

This changes only the play queue, never a saved playlist, library metadata or music
files. It uses already-loaded queue metadata; no extra library requests are needed.
An optional queue-sync player publishes the changed queue through its existing
bridge. Remote controllers keep their existing device controls.

Removing an existing queue entry does not move it into Up next. Use the track/album **Play next** action when you want to insert a new entry there.

## Audio output

Open **Sound** beside **Settings** in the sidebar footer for **Player volume** and **Mute**. These remain available separately from the native audio controls. It adjusts the same
audio element without restarting playback or changing the queue, and follows
volume changes made through the native controls. It controls this player, separately
from system or speaker volume. Outputs or browsers that refuse volume changes show
a message to use the system or device controls.

Below the volume controls, **Audio output** offers a browser device picker or a list of
permitted outputs when supported. In Safari and compatible wrappers, **AirPlay…**
opens the native route picker when available. Otherwise, choose an output in your
computer's sound settings; compatible AirPlay speakers, including supported Sonos
models, may appear there. Available devices depend on your browser and system.
Tagcast does not request microphone access to discover speakers. Changing an output
keeps the existing audio element, track position and queue; the choice is not saved
as a Tagcast preference. This does not add direct Sonos or Chromecast control.

On macOS, the standalone Electron app does not expose Safari's native AirPlay
picker. Keep **System default** selected in Tagcast, then choose the speaker through
**macOS Control Centre → Sound → AirPlay**. This routes system audio, including
other apps; direct native AirPlay playback has not been added. The browser version
can use its native picker where supported. Now playing also offers
[track lyrics](Lyrics#track-lyrics).


## System media controls

On supported browsers and operating systems, media keys and system playback controls can pause, skip tracks and seek. The system receives the current track artist, album, cover and playback progress through browser media support. **Stop** clears the queue, like **Clear queue & stop**. Availability varies by browser/platform; a remote queue controller does not claim local system playback.

## Streaming quality and track display

**Settings → Playback → Streaming quality** chooses MP3 96/128/192/256/320 kbps
or **Original**. The preference applies to the next track. [Free accounts use 128 kbps](https://help.ibroadcast.com/playing-music); all other choices, including 96 kbps and Original, require Premium; a free account uses 128 kbps for a selected
Premium option. The player displays **File: FLAC · Stream: MP3 128 kbps**, for
example: the uploaded file format and this playback request are different things.
If Original cannot play in the browser, Tagcast tries MP3 128 kbps once and labels
the fallback. It does not infer bit depth, sample rate or audio identity.

For stored format labels and row controls, see [album tracklists](Album-details#compact-album-tracklists).

## Playback error recovery

**New in 1.7.0.** A recoverable temporary network failure permits one automatic
source reload for the same queue occurrence and streaming quality. Tagcast
preserves the track position, queue, listening-history watch and your latest
Pause/seek intent. Mini Player and system controls use the same player. A failed
recovery stops visibly; restoring the connection alone does not start an endless
retry loop. Follow the message and press Play explicitly when ready.

Authentication/permission failures, certificate problems, unavailable tracks and
decode errors are not treated as transient network failures. Original falls back
to MP3 128 kbps only for the existing unsupported-format path, not as a hidden
response to a network or sign-in failure. Gapless retains its own fallback; the
ordinary player does not launch a competing recovery. Neither path resends an
uncertain play-reporting write or counts buffering time as listening.

Stopping, changing the selected track/account/library or beginning application
shutdown cancels stale recovery. **Keep Tagcast open** does not automatically
restart interrupted playback. See [shutdown](Getting-started#closing-and-restarting-safely)
and [troubleshooting](Troubleshooting#playback-and-lyrics).

## Gapless album playback

**Experimental and off by default, available since 0.85.0.** Select **Settings → Playback → Original file (Premium)** and Save changes, then enable **Gapless playback for albums in order** and start a fresh run with **Play album**. This keeps compatible consecutive FLAC album tracks on a continuous buffer while preserving a separate time bar for each track.

Shuffle, Random Album, playlists and active queue synchronisation use standard playback. Starting and near-end seeking may wait for preparation; unsupported transitions fall back safely. See [Gapless playback](Gapless-playback) for formats, controls and limitations.

## Fullscreen Now playing

Choose **Settings → Playback → Now playing view → Fullscreen** or **In app
window**. Fullscreen remains the default. In app window fills the current window
without requesting operating-system fullscreen. The preference is remembered in
this browser or desktop profile and applies the next time you open the view.
The desktop **View → Toggle Full Screen** command remains independent.

The fullscreen icon in the player opens a focused view. **Cover / CD** is one
segmented choice; **Lyrics** is an independent toggle. Without lyrics, artwork and
track details are centred vertically. With lyrics, artwork and details sit on the
left and timed text uses the available space on the right. The top bar shows the
queue position and next track when available, with separate Mini Player and Exit
icons. The player controls remain centred below, without duplicate file-format text.

Playback and the queue continue without restarting. Press **Escape** or use either
**Exit full screen** icon to return. Where native browser fullscreen is unavailable,
the view fills the browser window. No extra album or track details are downloaded
for this view.


[![Expanded cover view with synchronised LRCLIB lyrics and an album-coloured background; provider attribution remains visible.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/8428a6238f6e11f86d7dcdf834f7e51c6dffc10c/docs/screenshots/2026-11-11-interface/fullscreen-cover-lyrics.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/8428a6238f6e11f86d7dcdf834f7e51c6dffc10c/docs/screenshots/2026-11-11-interface/fullscreen-cover-lyrics.png)

*Tagcast 1.7.0 expanded cover view beside LRCLIB lyrics. The shared controls remain below; the source label identifies temporary display.*

<a id="optional-cd-view-unreleased"></a>

### Optional CD view

**Available since 1.4.0.**
The regular album cover remains the default.

Since **1.5.5**, choose **CD** in the **Cover / CD** control. The sleeve stays upright
and readable while a tinted, printed disc rotates partly outside it. Only the printed
label rotates; reflections and the centre hub stay still. Choose **Cover** to return.
**Settings → Playback → Now playing artwork → Spinning CD** or **Album cover**
provides the same remembered choice, independently of Fullscreen / In app window.
The screenshot below shows the current **1.7.0** sleeve-and-disc presentation.

[![Expanded CD view with Pet Shop Boys artwork, track information, synchronised LRCLIB lyrics and the shared playback controls.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/8428a6238f6e11f86d7dcdf834f7e51c6dffc10c/docs/screenshots/2026-11-11-interface/fullscreen-cd-lyrics.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/8428a6238f6e11f86d7dcdf834f7e51c6dffc10c/docs/screenshots/2026-11-11-interface/fullscreen-cd-lyrics.png)

*Tagcast 1.7.0: upright sleeve and printed disc beside LRCLIB lyrics, with the shared player controls. Attribution and the temporary-display label stay visible.*

The CD turns while audio plays, pauses during pause or buffering, and resumes
from the same angle. It remains still when the system requests reduced motion.
The same audio, queue and artwork are used; changing the display does not restart
playback. The layout adapts to smaller windows.

Choose **Lyrics** to keep the CD beside the existing lyrics display. Source choices,
lookup rules and following remain as described in [Now playing lyrics](Lyrics#now-playing-lyrics).

The current CD capture above includes lyrics. Displaying online text does not save it to iBroadcast.

## Eight optional music visualizations

**New in 1.7.0; off by default.** Choose **Visualization** in expanded Now playing,
or **Settings → Playback → Fullscreen visualizations**. This is separate from the
listening page's Off/Spectrum/Stereo VU choice and the existing compact spectrum.
The choice is local to this browser/desktop profile. Lyrics can remain visible
beside an effect.

| Choice | Presentation |
| --- | --- |
| MilkDrop · Aurora | Bundled Butterchurn effect |
| MilkDrop · Orbit | Bundled Butterchurn effect |
| MilkDrop · Ribbons | Bundled Butterchurn effect |
| Retro · LED spectrum | Segmented frequency bars |
| Retro · Oscilloscope | Waveform and grid |
| Spectrum · Neon ring | Circular frequency spectrum |
| Space · Starfield | Stars and bass-reactive trails |
| Spectrum · Waterfall | Rolling frequency history |

[![Cyan light trails and layered waves in Aurora.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/b4b603949633dfc3d276e09f238cbbece3e644cc/docs/screenshots/2026-11-11-visualizations/milkdrop-aurora.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/b4b603949633dfc3d276e09f238cbbece3e644cc/docs/screenshots/2026-11-11-visualizations/milkdrop-aurora.png)

*Maintainer-supplied capture, 11 November 2026: MilkDrop · Aurora, available in 1.7.0.*

[![Aurora beside LRCLIB lyrics, with Follow and the provider attribution visible.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/b4b603949633dfc3d276e09f238cbbece3e644cc/docs/screenshots/2026-11-11-visualizations/milkdrop-aurora-with-lyrics.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/b4b603949633dfc3d276e09f238cbbece3e644cc/docs/screenshots/2026-11-11-visualizations/milkdrop-aurora-with-lyrics.png)

*Aurora with lyrics. Provider attribution stays visible; displaying text does not save it. [See all eight effects and the lyrics combination](Screenshots#visualization-screenshots).*

**Random · changes every 30 seconds** rotates through all eight effects in a
shuffled cycle. Each gets a turn before any repeats, without adjacent repeats
between cycles. Only visible playback advances the 30-second clock: pause,
buffering, seeking and hidden views do not. Selecting a fixed effect stops rotation.
**Off · Cover / CD**, or choosing Cover/CD, returns to artwork.

The effects observe the existing analyser and audio element; they do not create
another audio output or change the queue, speed, output device or Gapless engine.
Butterchurn and its presets are bundled locally; no external visualization
service or preset download is used. MilkDrop needs WebGL2 and supported audio
capture. Reduced motion, unsupported capture or a rendering failure keeps/returns
the artwork while music continues. Pause freezes the effect; hiding it stops its
rendering. Browser support varies, including Safari/WebKit fallback.

## Lyrics and optional spectrum

Since 1.3.0, the expanded view's **Lyrics** button can follow timed text from
Unison and LRCLIB when you opt into online sources. iBroadcast only is the default.
See [Now playing lyrics](Lyrics#now-playing-lyrics) for source order, following,
cover colours and privacy. Displaying text never saves it to iBroadcast.

An optional live spectrum in **Settings → Playback** offers placements next to
the title, over the cover or along the top edge. Where capture is supported,
animated bars can mark the playing row. It observes the existing player, leaves
output selection unchanged and respects reduced motion. Choose Off to disable it.

## Play reporting

**Off by default.** Enable **Settings → Playback → Record played tracks in iBroadcast**, then **Save**, to report Tagcast plays. A track ID and UTC timestamp are sent after **more than ten seconds of actual listening**. Pauses, buffering and seeking do not count. Each playback sends at most one play; replaying a track starts another. Enabling midway counts from that moment, without backfilling earlier plays or skips.

An uncertain reporting request is not automatically retried, so a network error can leave a play unrecorded. Playback continues and the error appears in Settings. Plays are separate from Change history. Tagcast does not send Last.fm scrobbles.

## Recently played

Enable **Settings → Playback → Record played tracks in iBroadcast** to show
**Recently played** in the sidebar. This page reads iBroadcast's native recent
tracks playlist, including plays reported by your other devices. Disabling play
recording hides the page; Tagcast does not maintain a separate local listening list.

Tracks stay in iBroadcast's order, most recent first, with each track appearing
once. The playlist does not provide play timestamps or a complete event history.
Search and pagination run on the server; play a track, open its album, or add it
to the queue using the usual controls.

Opening the page checks for an updated library. **Refresh from iBroadcast** fetches
it again, including when iBroadcast's change timestamp has not advanced. A large
library can take longer to refresh; playback never downloads the library just to
update this page. Older caches are upgraded once on first use. If iBroadcast does
not supply this playlist, the page explains that it is unavailable.


## Optional queue synchronisation and remote control

See [Optional queue synchronisation and remote control](Queue-synchronisation#optional-queue-synchronisation-and-remote-control).


See [Troubleshooting](Troubleshooting#playback-and-lyrics) for sound, stream and lyrics problems.
