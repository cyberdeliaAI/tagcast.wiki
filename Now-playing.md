# Now playing

[Home](Home) › [Listening to music](Home#listening-to-music)

Now playing is where you listen with artwork, lyrics and the queue in front of you. All views share the same audio and queue, so switching between them never restarts playback. For the player controls, queue and sound settings, see [Playback and queue](Playback-and-queue).

| View | Good for | How to open it |
|---|---|---|
| [Listening page](#listening-page) | Artwork, lyrics and the queue in the app window | **Now playing** in the sidebar, or the cover in the player bar |
| [Fullscreen or in-window view](#fullscreen-now-playing) | Cover, CD or Vinyl, with lyrics or a visualization | **Open fullscreen Now playing**, at the far right of the player bar |
| [Mini Player](#desktop-mini-player) | A small window beside other apps (desktop app) | **View → Open Mini Player** |
| [Up next and Details panel](Workspace-controls#one-playlist--details-side-panel) | The queue and track details next to your browsing | The **Playlist and details** button at the top right of the page |

[![Pet Shop Boys in Now playing with album artwork, stereo meters, synchronised LRCLIB lyrics, the queue and compact player.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/8428a6238f6e11f86d7dcdf834f7e51c6dffc10c/docs/screenshots/2026-11-11-interface/now-playing-lyrics-queue.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/8428a6238f6e11f86d7dcdf834f7e51c6dffc10c/docs/screenshots/2026-11-11-interface/now-playing-lyrics-queue.png)

*Tagcast 1.7.0: Now playing with lyrics, queue and compact transport controls. LRCLIB attribution and the temporary-display label remain visible.*

[![Goldfrapp in Now playing with lyrics, spectrum and queue.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/440199a359fd2df2fd615e3222fb36afbc13427c/docs/screenshots/2026-11-13-1.9.0/now-playing-lyrics.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/440199a359fd2df2fd615e3222fb36afbc13427c/docs/screenshots/2026-11-13-1.9.0/now-playing-lyrics.png)

*Tagcast 1.9.0, 13 November 2026. Listening page with lyrics and the existing playback queue.*

## Listening page

Choose **Now playing** under **Listen** in the sidebar. The page shows the title, artwork, linked artists and album, year and format, with **Edit tags…** and **Add to playlist…** below them. The lyrics panel sits beside them and takes less space when there are no lyrics. The play queue is below. In a large enough desktop window only the queue and lyrics scroll; narrow windows adapt the layout. The background follows the artwork and respects Light and Dark appearance.

With an empty queue the page shows one **Browse albums** action. The empty lyrics panel and queue controls stay hidden until there is something to play. Nothing starts playing automatically.

- **Queue rows** show artwork and a **⋯** menu with the track actions and **Remove from play queue**. Drag a row, or press **Alt+↑/↓** on a focused row, to [change the order](Playback-and-queue#change-the-queue-order). The list keeps the current track in view.
- **Sleep timer** and **Save as playlist…** sit beside the queue heading. **⋯** next to them holds **Clear queue & stop**. **Turn off radio** appears while [artist radio](Playback-and-queue#artist-radio) runs.
- **Edit tags…** opens the normal reviewed editor. Online lyrics on this page are for display only.
- **Fix later…** in a queue row's menu, or the flag in the player bar, marks a track to [correct later](Overview-and-metadata-health#fix-later).
- **Settings → Playback → Listening page visualisation** offers Off (default), Spectrum or Stereo VU meters. They observe the existing player where the browser supports it and do not start another audio engine. The meters are uncalibrated digital visualisations, not measurements of speaker loudness.

## Fullscreen Now playing

**Open fullscreen Now playing**, at the far right of the player bar, opens a focused cover view. **Settings → Playback → Now playing view** chooses **Fullscreen** (default) or **In app window**. In app window fills the current window without asking the operating system for fullscreen; the button then reads **Open Now playing in app window**. The choice is remembered in this browser or desktop profile and applies the next time you open the view. The desktop **View → Toggle Full Screen** command is independent.

- **Cover / CD / Vinyl** is one segmented choice. **Lyrics** is a separate toggle, and the menu beside it chooses a [visualization](#optional-music-visualizations).
- Without lyrics, artwork and track details are centred. With lyrics, artwork and details sit on the left and the timed text uses the space on the right.
- The top bar shows the queue position and the next track when available, with a separate Mini Player icon in the desktop app and a Close icon. The player controls stay centred below.
- Press **Escape**, or choose **Close Now playing view** at the top or in the player controls, to return. Playback and the queue continue without restarting. Where native browser fullscreen is unavailable, the view fills the browser window.
- No extra album or track details are downloaded for this view.

[![Expanded cover view with synchronised LRCLIB lyrics and an album-coloured background; provider attribution remains visible.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/8428a6238f6e11f86d7dcdf834f7e51c6dffc10c/docs/screenshots/2026-11-11-interface/fullscreen-cover-lyrics.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/8428a6238f6e11f86d7dcdf834f7e51c6dffc10c/docs/screenshots/2026-11-11-interface/fullscreen-cover-lyrics.png)

*Tagcast 1.7.0 expanded cover view beside LRCLIB lyrics. The shared controls remain below; the source label identifies temporary display.*

<a id="optional-cd-view-unreleased"></a>

## Optional CD view

The album cover is the default. Choose **CD** in the **Cover / CD / Vinyl** control, or use **Settings → Playback → Now playing artwork → Spinning CD** or **Album cover**. Both give the same remembered choice, independent of Fullscreen / In app window.

The sleeve stays upright and readable while a tinted, printed disc rotates partly outside it. Only the printed label rotates; reflections and the centre hub stay still. The CD turns while audio plays, pauses during pause or buffering and resumes from the same angle. It stays still when your system requests reduced motion. The audio, queue and artwork are the same, so changing the display never restarts playback, and the layout adapts to smaller windows.

Choose **Lyrics** to keep the CD beside the lyrics. Source choices and lookup rules are described in [Now playing lyrics](Lyrics#now-playing-lyrics). Displaying online text does not save it to iBroadcast.

[![Expanded CD view with Pet Shop Boys artwork, track information, synchronised LRCLIB lyrics and the shared playback controls.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/8428a6238f6e11f86d7dcdf834f7e51c6dffc10c/docs/screenshots/2026-11-11-interface/fullscreen-cd-lyrics.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/8428a6238f6e11f86d7dcdf834f7e51c6dffc10c/docs/screenshots/2026-11-11-interface/fullscreen-cd-lyrics.png)

*Tagcast 1.7.0: upright sleeve and printed disc beside LRCLIB lyrics, with the shared player controls. Attribution and the temporary-display label stay visible.*

## Vinyl view

Choose **Vinyl** in the expanded player or under **Settings → Playback → Now playing artwork**. A record turns behind the sleeve and the tonearm moves inward as the track progresses, including when you seek. The record stops while paused or buffering. Reduced motion keeps it still and moves the tonearm directly to the current position.

[![Vinyl with the album sleeve, record and tonearm.](https://raw.githubusercontent.com/wiki/cyberdeliaAI/tagcast/images/v1.9.8/vinyl.png)](https://raw.githubusercontent.com/wiki/cyberdeliaAI/tagcast/images/v1.9.8/vinyl.png)

*Vinyl with the album sleeve, record and tonearm.*

Use **Lyrics** to put the timed text next to the record. [See Vinyl with lyrics](Screenshots#tagcast-198--20-november-2026).

## Lyrics and optional spectrum

The **Lyrics** button in the expanded view, and the lyrics panel on the listening page, can follow timed text from Unison and LRCLIB when you choose an online source. **iBroadcast only** is the default. See [Now playing lyrics](Lyrics#now-playing-lyrics) for source order, following, cover colours and privacy. Displaying text never saves it to iBroadcast.

**Settings → Playback → Player spectrum** shows a live spectrum in the player bar: **Next to the title** (default), **Over the cover** or **Along the top edge**. Where audio capture is supported, animated bars also mark the playing row. It observes the existing player, leaves the output selection unchanged and respects reduced motion. Choose **Off** to switch it off.

<a id="eight-optional-music-visualizations"></a>

## Optional music visualizations

Off by default. Use the menu that reads **Visualiser: Off** in the expanded view, or **Settings → Playback → Fullscreen visualizations**. This is separate from the listening page's Off / Spectrum / Stereo VU choice and from the player spectrum. The choice is local to this browser or desktop profile, and lyrics can stay visible beside an effect.

| Choice | Presentation |
| --- | --- |
| MilkDrop · Aurora | Bundled Butterchurn effect |
| MilkDrop · Orbit | Bundled Butterchurn effect |
| MilkDrop · Ribbons | Bundled Butterchurn effect |
| MilkDrop · Ember Tunnel | Orange tunnel that reacts to bass |
| MilkDrop · Kaleido Bloom | Mirrored purple shapes |
| Stereo · Vectorscope | Left and right channel trace |
| Retro · LED spectrum | Segmented frequency bars |
| Retro · Oscilloscope | Waveform and grid |
| Spectrum · Neon ring | Circular frequency spectrum |
| Space · Starfield | Stars and bass-reactive trails |
| Spectrum · Waterfall | Rolling frequency history |

**Random · changes every 30 seconds** rotates through all eleven effects in a shuffled cycle. Each effect gets a turn before any repeats, and no effect repeats directly after a cycle ends. Only visible playback advances the clock: pause, buffering, seeking and hidden views do not. Selecting a fixed effect stops the rotation. **Visualiser: Off**, or choosing Cover, CD or Vinyl, returns to artwork.

The effects observe the existing analyser and audio element. They do not create another audio output or change the queue, speed, output device or Gapless engine. Butterchurn and its presets are bundled locally, so no external visualization service or preset download is used.

**Limits.** MilkDrop needs WebGL2 and supported audio capture. Reduced motion, unsupported capture or a rendering failure keeps or returns the artwork while the music continues. Pause freezes the effect, and hiding it stops its rendering. Browser support varies, including a fallback in Safari/WebKit. If an effect shows artwork instead, see [Troubleshooting](Troubleshooting#playback-and-lyrics).

[![Cyan light trails and layered waves in Aurora.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/b4b603949633dfc3d276e09f238cbbece3e644cc/docs/screenshots/2026-11-11-visualizations/milkdrop-aurora.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/b4b603949633dfc3d276e09f238cbbece3e644cc/docs/screenshots/2026-11-11-visualizations/milkdrop-aurora.png)

*Maintainer-supplied capture, 11 November 2026: MilkDrop · Aurora.*

[![Aurora beside LRCLIB lyrics, with Follow and the provider attribution visible.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/b4b603949633dfc3d276e09f238cbbece3e644cc/docs/screenshots/2026-11-11-visualizations/milkdrop-aurora-with-lyrics.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/b4b603949633dfc3d276e09f238cbbece3e644cc/docs/screenshots/2026-11-11-visualizations/milkdrop-aurora-with-lyrics.png)

*Aurora with lyrics. Provider attribution stays visible; displaying text does not save it. [See the visualization captures](Screenshots#tagcast-198--20-november-2026).*

[![Fullscreen MilkDrop Ribbon visualization with the existing player controls.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/440199a359fd2df2fd615e3222fb36afbc13427c/docs/screenshots/2026-11-13-1.9.0/milkdrop-ribbon.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/440199a359fd2df2fd615e3222fb36afbc13427c/docs/screenshots/2026-11-13-1.9.0/milkdrop-ribbon.png)

*Tagcast 1.9.0, 13 November 2026. MilkDrop · Ribbon in the expanded Now playing view.*

## Desktop Mini Player

Choose **View → Open Mini Player**, press **Cmd/Ctrl+Shift+M**, or choose **Mini Player** in the expanded view. Artwork and track information sit above the transport controls and a track-relative seek bar. **Pin** keeps the window on top where supported; it is unavailable on Linux/Wayland. Window size and Pin are remembered in the desktop profile.

Opening the Mini Player hides the main window. **Open Tagcast**, closing the Mini Player or returning to the main window restores the full interface and closes the compact window. Playback continues through the same audio element and queue, including supported experimental [Gapless playback](Gapless-playback); there is no second player. Normal **Quit** still stops the app, and the usual unsaved-change warnings apply. The Python and browser version keeps its existing player.

[![The compact native Mini Player with artwork, transport, seek, pin and return-to-window controls in Light appearance.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/mini-player.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/mini-player.png)

*Tagcast 1.7.0 guide capture, 11 November 2026. The compact native Mini Player with artwork, transport, seek, pin and return-to-window controls in Light appearance.*
