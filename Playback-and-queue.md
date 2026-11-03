# Playback and queue

[Documentation home](Home)

Open an album and choose **Play album**, or use ▶ beside a track to start there and continue through the album. Playback continues while you browse or edit.

[Controls](#player-controls) · [Temporary queue](#keeping-a-queue) · [Remove a position](#remove-individual-play-queue-entries) · [Sound and output](#audio-output) · [Streaming quality](#streaming-quality-and-track-display) · [Now playing views](#fullscreen-now-playing) · [Play reporting](#play-reporting) · [Recently played](#recently-played)

## Player controls

| Control | What happens |
|---|---|
| **Play album / ▶ on a track** | Starts that album, from the chosen track, and replaces the existing queue. Clicking the already-current track toggles pause/play. |
| **+ ▾** on an album card / **Queue ▾** on its page | Opens a menu for the entire album, including every disc of a set. Opening the menu does not change playback. |
| **+ ▾** beside a track | Opens the same menu for just that track. Use the arrow keys to choose, Escape to close, or click outside. |
| **Add to queue** in the menu | Appends the chosen track or album without interrupting the current track. An empty queue starts playing when you add to it. |
| **Player cover / queue button** | Opens **Now playing** with a large cover, the current track and the full play queue. Click a queue entry to jump to it. |
| **Play next** in the menu | Adds a track or a full album to Up next in click order, preserving disc/track order. Up next is consumed before returning to the original queue. |
| **Add to playlist…** in a track's **+ ▾** menu | Reviews adding only that track to a private new playlist or an existing playlist. Available in album tracks, Tracks, Favourites, Recently played and playlist tracks. |
| **Repeat (↻ / ↻ Queue / ↻ Track)** | Cycles Off → Queue → Track. Queue repeat preserves album order; Track repeat applies when a track ends naturally. |
| **Save as playlist…** | Prepares a review of the queue before creating a private native playlist or appending to an existing playlist. |
| **Clear queue & stop** | Stops playback and removes the entire queue, including the current track. |

Use previous/next, seek and volume controls while browsing. The player's album artist and album title link to their pages. A distinct track performer appears separately and opens albums featuring that performer.

The compact player stays at the bottom of the window. Its cover/queue button opens the **Now playing** panel with the queue and lyrics. The expanded-view icon opens a different cover-focused view, either fullscreen or inside the window, as [described below](#fullscreen-now-playing).

[![Tagcast 0.80.0 track search with the compact player and its playback, output and queue controls](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/2026-10-23/tracks-compact-player.jpg)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/2026-10-23/tracks-compact-player.jpg)

*0.80.0 compact player, shown with a sample library. Select a screenshot to open the full-size image.*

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

[![Compact Tagcast desktop Mini Player with artwork, transport and track-relative seek bar](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/2026-10-26-mini-player/mini-player.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/2026-10-26-mini-player/mini-player.png)

*Mini Player interface, captured on 26 October 2026, with fictional track
information and test artwork.*

## Keeping a queue

**The ordinary queue is temporary.** Reloading the page or restarting Tagcast clears it and its playback position. To keep the track list, choose **Save as playlist…** and complete the separate playlist review. This does not make the current queue or position persistent.

**Play next** puts new tracks or whole albums in **Up next**, ahead of the regular queue, in the order you added them. After these entries play, Tagcast returns to the regular queue. Optional [queue synchronisation](Queue-synchronisation) is a separate, opt-in mode.

[![Now playing panel with the current track, lyrics actions and two separate queue positions](https://raw.githubusercontent.com/wiki/cyberdeliaAI/tagcast/images/v0.80.0/now-playing-queue.png)](https://raw.githubusercontent.com/wiki/cyberdeliaAI/tagcast/images/v0.80.0/now-playing-queue.png)

*0.80.0 sample library; the right-hand panel is scrolled to the queue.*

## Remove individual play queue entries

In **Now playing → Play queue**, hover a row or focus it with the keyboard to
replace its number with **×**. On touch devices the remove button is always
visible. Its tooltip is **Remove from play queue**; Tab to the button and press
Enter or Space to remove that one queue position. The title/artist part of the row
remains a separate Play button.

Removing a track before or after the current one keeps the current audio and
listening position intact. Removing the current entry selects the following
track, preserving a paused state. If no track follows, playback pauses on the
preceding retained entry so the player and queue remain reachable without starting
audio again. Removing the only entry stops the
player. Repeated track IDs are separate positions: only the chosen occurrence is
removed, including an entry in Up next. Focus moves to the next available remove
button and the queue stays at the same scroll position.

This changes only the play queue, never a saved playlist, library metadata or music
files. It uses already-loaded queue metadata; no extra library requests are needed.
An optional queue-sync player publishes the changed queue through its existing
bridge. Remote controllers keep their existing device controls.

Removing an existing queue entry does not move it into Up next. Use the track/album **Play next** action when you want to insert a new entry there.

## Audio output

Open **Sound** using the speaker-cabinet/output button for **Player volume** and **Mute**. These remain available separately from the native audio controls. It adjusts the same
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

## Gapless album playback

**Experimental and off by default, available since 0.85.0.** Select **Settings → Playback → Original file (Premium)** and Save changes, then enable **Gapless playback for albums in order** and start a fresh run with **Play album**. This keeps compatible consecutive FLAC album tracks on a continuous buffer while preserving a separate time bar for each track.

Shuffle, Random Album, playlists and active queue synchronisation use standard playback. Starting and near-end seeking may wait for preparation; unsupported transitions fall back safely. See [Gapless playback](Gapless-playback) for formats, controls and limitations.

## Fullscreen Now playing

Choose **Settings → Playback → Now playing view → Fullscreen** or **In app
window**. Fullscreen remains the default. In app window fills the current window
without requesting operating-system fullscreen. The preference is remembered in
this browser or desktop profile and applies the next time you open the view.
The desktop **View → Toggle Full Screen** command remains independent.

The fullscreen icon in the player opens a focused view of the current album cover,
track title, album artist and album. A different track artist appears underneath.
The same player controls remain available, so playback and the queue continue
without restarting. Press **Escape** or use the close button to return to your
library. Where native browser fullscreen is unavailable, the view fills the browser
window. No extra album or track details are downloaded for this view.


[![Expanded Now playing inside the existing window](https://raw.githubusercontent.com/wiki/cyberdeliaAI/tagcast/images/v0.80.0/now-playing-window.png)](https://raw.githubusercontent.com/wiki/cyberdeliaAI/tagcast/images/v0.80.0/now-playing-window.png)

*0.80.0 sample library with placeholder artwork and In app window selected.*

### Optional CD view (unreleased)

**Local test-build preview — not included in the published 1.3.0 downloads.**
The regular album cover remains the default.

In expanded Now playing, choose **CD view** beside **Lyrics** to show the cover
as a printed CD. Choose it again to return to the normal cover. You can also use
**Settings → Playback → Now playing artwork → Spinning CD** or **Album cover**.
The choice applies immediately and is remembered in this browser or desktop profile,
independently of Fullscreen / In app window.

[![Optional CD view with a circular Simon & Garfunkel album cover, a metallic centre hub, track information and the same playback controls](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/c330013c08d215981ee9b132f62e6be0d7c8da6e/docs/screenshots/2026-11-03-cd-view/cd-view.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/c330013c08d215981ee9b132f62e6be0d7c8da6e/docs/screenshots/2026-11-03-cd-view/cd-view.png)

*Contributor's local Apple Silicon test capture, 3 November 2026. The CD is shown
partway through a turn, beside track information and the existing player controls.*

The CD turns while audio plays, pauses during pause or buffering, and resumes
from the same angle. It remains still when the system requests reduced motion.
The same audio, queue and artwork are used; changing the display does not restart
playback. The layout adapts to smaller windows.

Choose **Lyrics** to keep the CD beside the existing lyrics display. Source choices,
lookup rules and following remain as described in [Now playing lyrics](Lyrics#now-playing-lyrics).

[![CD view beside LRCLIB line-synchronised lyrics, with the current line highlighted and the provider attribution visible](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/c330013c08d215981ee9b132f62e6be0d7c8da6e/docs/screenshots/2026-11-03-cd-view/cd-view-lyrics.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/c330013c08d215981ee9b132f62e6be0d7c8da6e/docs/screenshots/2026-11-03-cd-view/cd-view-lyrics.png)

*The same local test build with LRCLIB line timing and the current line highlighted.
This example does not show word timing. Attribution and the temporary-display label
remain visible; displaying lyrics does not save them to iBroadcast.*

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
