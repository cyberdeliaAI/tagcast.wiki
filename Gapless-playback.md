# Gapless album playback

[Home](Home) › [Listening to music](Home#listening-to-music)

Gapless playback keeps consecutive tracks of an album playing without an added pause. It is **experimental and off by default**. Files or transitions it cannot handle fall back safely to ordinary playback. Back to [Playback and queue](Playback-and-queue).

[Turn it on](#enable-for-an-album) · [Supported audio](#supported-audio-and-safe-fallback) · [Controls](#preparation-and-controls) · [Validation](#validation-and-platform-scope)

## Enable for an album

1. Open **Settings → Playback**, choose **Original file (Premium)** under Streaming & listening history, and **Save changes**.
2. Switch on **Enable gapless playback for albums in order**. This is an immediate browser or profile preference that applies on the next track.
3. Start a fresh run with **Play**.

Gapless prepares consecutive tracks in the same ordered album run. The **Shuffle album** icon, **Play random album**, playlists and active queue synchronisation use standard playback. The normal audio element, output selection, volume, playback speed and queue stay shared. The time bar and the system media controls show the current track's position, not a cumulative album timeline.

## Supported audio and safe fallback

**FLAC** is the primary validated path: mono or stereo, 16 or 24 bit, 8–192 kHz within the existing parser, preparation and buffer limits. Consecutive streams need a compatible sample rate, channel count, bit depth and decoder block size. If a later file has a maximum FLAC block larger than the initial decoder configuration, playback uses the standard player at that boundary. Some large or unusual files can exceed the preparation or coded-buffer budget.

Supported FLAC frames are repackaged into a continuous MediaSource buffer without crossfading, silence removal or changes to the audio samples. The deterministic tests establish exact continuity for their measured inputs. They do **not** establish sample accuracy for every file, platform or physical output.

**MP3** is separately experimental. It needs accepted encoder delay and padding metadata and uses the existing browser decode-to-24-bit-FLAC path. Decoded alignment has not been established across real iBroadcast MP3 streams. Missing or unsupported metadata uses standard playback, and there are no MP3-specific optimisations.

Unsupported files and transitions, and preparation or decoder failures, return safely to normal playback, and the interface reports the fallback. That boundary is then not advertised as gapless. A slow network or an unsupported output can still produce a pause, and intentional silence already in a recording remains.

Gapless owns its own preparation and fallback path. The ordinary player's [error recovery](Playback-and-queue#playback-error-recovery) does not compete with it or change its PCM engine. Returning to standard playback keeps the listening-history watch, the latest position and your Pause choice. Waiting time is not counted as listening, and an uncertain play report is not resent.

## Preparation and controls

For Original FLAC, Tagcast can play the first track once it has buffered a group of verified frames. It continues downloading the same file and checks its total sample count before preparing the next track. A short intro may wait for the next track, and a very short sequence can need one more track before playback starts. MP3 still needs full-file preparation. A seek near the end of a track can wait for preparation while the current audio continues. **Next**, **Previous** and queue changes are supported but are not promised to be seamless.

The existing bounded preparation, coded-buffer eviction and fallback timeouts stay in place. Sleep and wake, and physical device changes, depend on the operating system and need separate practical validation; a successful synthetic measurement does not prove those paths. AirPlay through **System default** is still a system output route, not a native AirPlay integration.

Turning Gapless off returns to normal playback. Normal queue synchronisation, play reporting, metadata review and save, artwork, lyrics, tags and library operations work as usual, with their usual permissions and review guards.

## Validation and platform scope

Deterministic synthetic FLAC tests compare sample continuity with independently encoded single-file references. Further tests cover short tracks, seeking, Repeat, queue changes, decoder rejection and normal fallback. Listening on a real Mac also checks reliability, but it does not prove sample accuracy for every album or output.

Releases use the cross-platform Python and frontend tests, the native package checks and Linux Electron PCM measurements. Windows and Intel Mac package checks are not a substitute for listening on those devices, and sleep, wake and physical output changes still need device-specific practical testing. The earlier [candidate validation record](https://github.com/cyberdeliaAI/tagcast/blob/v0.85.0/docs/gapless-rc-validation.md) and [technical follow-up](https://github.com/cyberdeliaAI/tagcast/blob/v0.85.0/docs/gapless-improvements.md) document the measured scope and limitations.

<details>
<summary>Settings storage and earlier private builds</summary>

The desktop app keeps its app identifier, Chromium profile, `~/.tagcast/` backend settings (or `TAGCAST_HOME`) and default port 8912. Saved preferences stay available after a restart on the same profile and local address. Explicitly changing the port changes the browser origin, so browser-only preferences belong to that address.

An earlier private listening build used a separate home and a changing port, so its preferences reset. That is not how the released app behaves, and no settings are migrated from that private profile.

</details>
