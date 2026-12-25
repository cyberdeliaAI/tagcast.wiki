# Playback and queue

[Home](Home) › [Listening to music](Home#listening-to-music)

Open an album and choose **Play**, or click a track's number to start there and continue through the album. Playback continues while you browse or edit.

[Controls](#player-controls) · [Queue](#keeping-a-queue) · [Change the order](#change-the-queue-order) · [Remove an entry](#remove-individual-play-queue-entries) · [Sleep timer](#sleep-timer) · [Artist radio](#artist-radio) · [Sound and output](#audio-output) · [Equalizer](#equalizer-and-volume-levelling) · [Streaming quality](#streaming-quality-and-track-display) · [Recovery](#playback-error-recovery) · [Now playing views](#now-playing-views) · [Play reporting](#play-reporting) · [Recently played](#recently-played)

## Player controls

| Control | What happens |
|---|---|
| **Play**, or a track's number | Starts that album, from the chosen track, and replaces the existing queue. Clicking the already-current track toggles pause and play. |
| **+** on an album card, or **Queue** on its page | Opens a menu for the entire album, including every disc of a set. Opening the menu does not change playback. |
| **+** beside a track | Opens the same menu for just that track. Use the arrow keys to choose, Escape to close, or click outside. |
| **Add to queue** | Appends the chosen track or album without interrupting the current track. An empty queue starts playing when you add to it. |
| **Play next** | Adds a track or a full album to **Up next** in click order, keeping disc and track order. Up next plays before the rest of the queue. |
| **Add to playlist…** | Reviews adding the track or the complete album to a new private playlist or an existing playlist. |
| **Fix later…** in a track's menu | Puts the track on your [Fix later](Overview-and-metadata-health#fix-later) list. |
| **Shuffle** in the player bar | Mixes the tracks that are still to come. Choose it again to restore their order. Tracks in Up next keep their place. |
| **Repeat** in the player bar | One icon that cycles through off, repeat queue and repeat track. Queue repeat keeps album order; Track repeat applies when a track ends naturally. |
| **Save as playlist…** in Now playing | Prepares a review of the queue before creating a private native playlist or appending to an existing one. |
| **Clear queue & stop** | Stops playback and removes the entire queue, including the current track. You find it under **⋯** beside **Save as playlist…** in Now playing, and at the bottom of the side panel. |
| **Now playing / player cover** | The sidebar shortcut opens the [listening page](Now-playing#listening-page). The cover and the title in the player bar open it too. Click a queue entry to jump to it. |

Use previous, next, seek and volume while browsing. The album artist and album title in the player bar link to their pages. A different track performer can appear beside the album artist and opens albums featuring that performer.

The player bar stays at the bottom of the window:

- **Left:** the cover, title, album artist and album, with the heart, the one-star button and the flag beside them. The flag puts the current track on your [Fix later](Overview-and-metadata-health#fix-later) list.
- **Middle:** Shuffle, Previous, Play, Next and Repeat above the time bar.
- **Right:** the quality label, for example **MP3 → MP3 128**, which opens [Sound](#audio-output). Next to it are the audio output, mute, volume and **Open fullscreen Now playing** buttons. The last one opens the expanded [Now playing](Now-playing#fullscreen-now-playing) view.

In a narrow window these parts are stacked.

[![Tagcast 0.80.0 track search with the compact player and its playback, output and queue controls](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/2026-10-23/tracks-compact-player.jpg)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/2026-10-23/tracks-compact-player.jpg)

*Earlier interface (0.80.0), shown with a sample library: the compact player and its controls. Select a screenshot to open the full-size image.*

## Keeping a queue

Tagcast remembers the local queue in the same browser or desktop profile and local address, separately for each account. It restores the track order, repeated entries, Up next, the selected track, Repeat and Shuffle against your current library metadata. It never starts audio by itself: press Play to start the selected track from the beginning. Elapsed playback time is not restored.

When Tagcast has a usable saved library for your account, press **Play** as soon as the queue appears. The album overview can still be loading. A background check picks up changes from iBroadcast and keeps your current track playing. First-time sign-in and an expired library cache require an online library load.

- Recovery is limited to 10,000 queue entries and depends on available browser storage. Tracks no longer in the library are left out.
- Clearing the queue also clears its saved list.
- A different browser, profile or address has separate storage, and clearing site data removes the queue.
- **Save as playlist…** is the way to keep a native iBroadcast playlist that other devices can use.
- Optional [queue synchronisation](Queue-synchronisation) takes priority while it owns playback. It is separate from local recovery.

**Play next** puts new tracks or whole albums in **Up next**, ahead of the regular queue, in the order you add them. After they play, Tagcast returns to the regular queue.

## Change the queue order

Open **Now playing**, or **Up next** in the [side panel](Workspace-controls#one-playlist--details-side-panel), and drag a queued track to another place. With the keyboard, focus a row and press **Alt+↑** or **Alt+↓**. The current track keeps playing and stays where it is; only the other entries move. This changes the play queue, never a saved playlist.

## Remove individual play queue entries

In **Now playing → Play queue**, open a row's **⋯** menu and choose **Remove from play queue** to remove that one occurrence. The title and artist part of the row stays a separate Play button. Menus support keyboard navigation and Escape.

- Removing a track before or after the current one keeps the current audio and position.
- Removing the current entry selects the next track and stays paused. If no track follows, playback pauses on the previous retained entry so the player and queue stay reachable without starting audio. Removing the only entry stops the player.
- Repeated tracks are separate positions: only the chosen one is removed, including an entry in Up next. The queue keeps its scroll position.
- This changes only the play queue. It never changes a saved playlist, library metadata or music files, and it needs no extra library requests.
- Removing an entry does not move it into Up next. Use **Play next** to insert a new entry there.
- With queue synchronisation, the player publishes the changed queue through its existing bridge. Remote controllers keep their usual device controls.

## Sleep timer

**Sleep timer**, beside the **Play queue** heading in Now playing, pauses playback after **15 min**, **30 min** or **60 min**, or **After this album**. The album choice covers every disc of a set. The queue stays available when the timer ends. Choose **Off** to cancel it.

## Artist radio

Open an artist's **Similar** tab and choose **Start artist radio** for a continuous mix from your own library. The radio alternates between the artist's albums and the suggested albums you can play, and adds more tracks as you listen. It reshuffles after every track in the selection has had a turn. The button appears when there are playable suggestions; see [Similar in your library](Artist-profiles#similar-in-your-library).

**Turn off radio** in Now playing stops adding tracks and keeps your current queue. While the radio runs, the queue keeps the last 100 played tracks.

## Audio output

Choose the quality label at the right of the player bar to open **Sound**. If you switched the label off in Settings, the button reads **Sound**. The window has the equalizer, **Player volume**, **Mute**, **Playback speed**, volume levelling and **Audio output**. Volume and Mute control this player only, separately from system or speaker volume, and they adjust the same audio element without restarting playback or changing the queue. If an output or browser refuses volume changes, Tagcast asks you to use the system or device controls. In a wide window the player bar also has its own mute button, volume slider and **Audio output** button.

**Audio output** offers a browser device picker or a list of permitted outputs when supported. In Safari and compatible wrappers, **AirPlay…** opens the native route picker. Otherwise choose an output in your computer's sound settings; compatible AirPlay speakers, including supported Sonos models, may appear there. Available devices depend on your browser and system. Tagcast does not ask for microphone access to discover speakers. Changing an output keeps the audio element, track position and queue, and the choice is not saved as a Tagcast preference. Tagcast does not add direct Sonos or Chromecast control.

**macOS desktop app.** The Electron app does not expose Safari's native AirPlay picker. Keep **System default** selected in Tagcast, then choose the speaker in **macOS Control Centre → Sound → AirPlay**. This routes system audio, including other apps. Direct native AirPlay playback has not been added. The browser version can use its native picker where supported.

## Equalizer and volume levelling

Both are off by default and stay in this browser or desktop profile. Switch them on in **Sound**, or under **Settings → Playback → Equalizer and volume levelling**.

- **Use the equalizer** turns on ten bands. Choose a built-in preset (**Flat**, **Bass boost**, **Bass reduction**, **Warm**, **Vocal clarity** or **Bright**) or move the sliders yourself. **Reset to flat** undoes your changes.
- **Import an AutoEQ preset** reads a `ParametricEQ.txt` for your headphones, or another Equalizer APO preset with a preamp and PK, LSC or HSC filters. The file is read in this browser only. You can keep up to 12 presets.
- **Use iBroadcast ReplayGain values** plays loud and quiet tracks at a similar level, using the value iBroadcast stored for each track. Tracks without a value play at their own level. **Extra gain** raises or lowers the result.
- A limiter prevents clipping while either is in use. Your music files and iBroadcast metadata never change.

Once playback goes through this processing, AirPlay and some output choices may be unavailable. Turn both off and reload Tagcast to get them back.

## System media controls

On supported browsers and operating systems, media keys and system playback controls can pause, skip tracks and seek. The system receives the current track's artist, album, cover and progress through browser media support. **Stop** clears the queue, like **Clear queue & stop**. Availability varies by browser and platform, and a remote queue controller does not claim local system playback.

## Streaming quality and track display

**Settings → Playback → Streaming quality** chooses MP3 96, 128, 192, 256 or 320 kbps, or **Original**. The choice applies to the next track. [Free accounts use 128 kbps](https://help.ibroadcast.com/playing-music). Every other choice, including 96 kbps and Original, needs Premium; a free account uses 128 kbps for a selected Premium option.

The player bar shows, for example, **FLAC → MP3 128**: the uploaded file format, and the stream you hear. With Original it reads **FLAC · Original**. If Original cannot play in the browser, Tagcast tries MP3 128 kbps once and labels the fallback. It does not infer bit depth, sample rate or audio identity. For stored format labels and row controls, see [album tracklists](Album-details#compact-album-tracklists).

## Playback error recovery

After a temporary network failure, Tagcast makes one automatic attempt to reload the same queue entry at the same streaming quality. It keeps the track position, the queue, the listening-history watch and your latest Pause or seek choice. The Mini Player and system controls use the same player. If recovery fails, playback stops visibly; restoring the connection does not start an endless retry loop. Follow the message and press Play when you are ready.

Sign-in or permission failures, certificate problems, unavailable tracks and decode errors are not treated as temporary network failures. Original falls back to MP3 128 kbps only when the format is unsupported, never as a hidden response to a network or sign-in problem. Gapless keeps its own fallback; the ordinary player does not start a competing recovery. Neither path resends an uncertain play report or counts buffering as listening.

Stopping, changing the selected track, account or library, or starting shutdown cancels a stale recovery. **Keep Tagcast open** does not restart interrupted playback by itself. See [shutdown](Getting-started#closing-and-restarting-safely) and [troubleshooting](Troubleshooting#playback-and-lyrics).

## Gapless album playback

Gapless is **experimental and off by default**. Choose **Settings → Playback → Original file (Premium)**, save, switch on **Enable gapless playback for albums in order**, then start a fresh run with **Play**. Compatible consecutive FLAC tracks then play from a continuous buffer, each with its own time bar. Shuffling, random album playback, playlists and active queue synchronisation use standard playback. Starting and seeking near the end can wait for preparation, and unsupported transitions fall back safely. See [Gapless playback](Gapless-playback) for formats, controls and limitations.

## Now playing views

The expanded views have their own page, [Now playing](Now-playing).

| Topic | What it covers |
|---|---|
| <a id="listening-page"></a>[Listening page](Now-playing#listening-page) | Artwork, lyrics and queue in the app window; the empty-queue **Browse albums** action |
| <a id="fullscreen-now-playing"></a>[Fullscreen Now playing](Now-playing#fullscreen-now-playing) | Fullscreen or in-window view, Cover / CD / Vinyl and Lyrics controls |
| <a id="optional-cd-view"></a><a id="optional-cd-view-unreleased"></a>[Optional CD view](Now-playing#optional-cd-view) | The printed disc beside an upright sleeve |
| [Vinyl view](Now-playing#vinyl-view) | A record and tonearm beside the sleeve |
| <a id="eight-optional-music-visualizations"></a>[Optional music visualizations](Now-playing#optional-music-visualizations) | Effects, random rotation and browser limits |
| <a id="lyrics-and-optional-spectrum"></a>[Lyrics and optional spectrum](Now-playing#lyrics-and-optional-spectrum) | Timed lyrics display and the live spectrum |
| <a id="desktop-mini-player"></a>[Desktop Mini Player](Now-playing#desktop-mini-player) | The compact always-on-top window |

## Play reporting

**Off by default.** Enable **Settings → Playback → Record played tracks in iBroadcast** and save to report Tagcast plays. A track ID and a UTC timestamp are sent after **more than ten seconds of actual listening**. Pauses, buffering and seeking do not count. Each playback sends at most one play, and replaying a track starts another. If you enable it midway, counting starts from that moment, with no backfill of earlier plays or skips.

An uncertain reporting request is not retried automatically, so a network error can leave a play unrecorded. Playback continues and the error appears in Settings. Plays are separate from Change history. Tagcast does not send Last.fm scrobbles.

## Recently played

Enable **Settings → Playback → Record played tracks in iBroadcast** to show **Recently played** in the sidebar. The page reads iBroadcast's native recent-tracks playlist, including plays reported by your other devices. Disabling play recording hides the page. Tagcast keeps no separate local listening list.

Tracks stay in iBroadcast's order, most recent first, each once. The playlist has no play timestamps or complete event history. Search and pagination run on the server. Play a track, open its album or add it to the queue with the usual controls.

Opening the page checks for an updated library. **Refresh from iBroadcast** fetches it again, even if iBroadcast's change timestamp has not advanced. A large library can take longer to refresh. Playback never downloads the library just to update this page. If iBroadcast does not supply the playlist, the page says it is unavailable.

## Optional queue synchronisation and remote control

See [Queue synchronisation](Queue-synchronisation#optional-queue-synchronisation-and-remote-control).

For sound, stream and lyrics problems, see [Troubleshooting](Troubleshooting#playback-and-lyrics).
