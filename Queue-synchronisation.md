# Optional queue synchronisation and remote control

[Documentation home](Home)

This opt-in feature is separate from ordinary playback on this computer. Keep it disabled if you only need a local player.

## Optional queue synchronisation and remote control

1. Enable **Settings → Devices & queue synchronisation → Enable queue
   synchronisation and remote control**, then save.
2. Use **Reconnect iBroadcast** and approve `user.queue:read` and
   `user.queue:write`. Ordinary sign-in keeps the existing library/account scopes
   when this option is disabled.
3. Open **Devices** and choose **Connect this app's queue**. Restore the saved
   queue and explicitly play here, or replace it with your current local queue.
4. Choose **Control [device]** to join an available device's queue. Previous/Next,
   Play/Pause, position, volume and repeat control that device. The controller
   pauses its local audio, records no plays and never advances a finished track.
5. **Disconnect queue** stops the bridge without stopping the remote device.
   Disabling the option closes the connection. Only one browser tab owns a bridge;
   another tab can explicitly disconnect it before taking over.

The server obtains a fresh one-use WebSocket token and keeps it and OAuth tokens
out of the frontend. It restores native `tracks`/`play_next`, retains the base
queue for Previous and repeat, and waits five seconds between reconnect attempts.
Library-change notifications offer a manual reload so an edit is not interrupted.
These flows are covered by mock API/WebSocket tests and browser interaction checks;
compatibility with a particular real iBroadcast device still requires its live
session and the additional OAuth consent. Queue synchronisation is independent
of optional play reporting and is off by default.

See [track thumbs-down](Ratings-and-favourites#track-thumbs-down) and
[large playlists](Playlists#large-playlists) for native track
ratings and playback from the current playlist page. The Sound icon is separate
from the native player volume icon; the native panel follows the selected colour
palette where the browser supports it.
