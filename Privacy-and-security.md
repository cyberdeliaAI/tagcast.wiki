# Privacy and security

[Home](Home) › [Help and reference](Home#help-and-reference)

Tagcast runs on your computer. This page summarises what stays local, what is sent to other services and how downloads are signed. The authoritative text is the [privacy policy](https://github.com/cyberdeliaAI/tagcast/blob/main/PRIVACY.md). For where each kind of data is stored, see [What is saved where](Whats-saved-where).

## The short version

- Tagcast's server listens on `127.0.0.1` only, not on a public network interface.
- Tagcast sends no analytics or crash reports to the maintainer.
- You enter your iBroadcast password on iBroadcast's sign-in page, never in Tagcast. Access and refresh tokens stay in the local server.
- Settings, tokens, source keys, caches and reports are stored on your computer, normally in `~/.tagcast/` or the folder set by `TAGCAST_HOME`. Interface preferences, queues and Change history are stored in the browser or Electron profile.
- Tagcast does not edit your existing local music files. Downloads create separate copies, and uploads send copies to your own iBroadcast library only after a reviewed **Start**.

## What Tagcast sends, and when

| Destination | What Tagcast sends, and when |
|---|---|
| iBroadcast | Approved sign-in requests; library and account reads; audio streaming; explicitly started album downloads; explicit saves. Play reporting is off by default and, if enabled, sends a track ID and timestamp. Queue synchronisation and uploads need extra consent. |
| Selected metadata and image sources | Artist and album search text during automatic editor lookups or an explicit **Search**; image downloads when requested. Some sources need your own key. Disable individual sources, or automatic lookup, in Settings. |
| TheAudioDB biographies and album information | A visited artist name, or the primary album artist and full title, when the matching opt-in switch is on and no current cached result exists. No library-wide scan. |
| Artist discovery | Opening or refreshing Similar in your library sends the selected artist name to MusicBrainz with ListenBrainz selected, then a public artist ID to ListenBrainz. With Last.fm selected, only the artist name is sent to Last.fm. Library matching happens locally. |
| MusicBrainz track-list comparison | Only the artist and title text you enter, or the chosen public release ID, when you explicitly search or open an edition. No iBroadcast credentials, audio or native track IDs. |
| Unison / LRCLIB display | Track title, artist, album and known duration while the expanded lyrics view is open and online lyrics are enabled. Temporary memory only; no automatic save. **iBroadcast only** is the default. |
| LRCLIB editor lookup | Track title, performer, album and known duration when you choose **Find lyrics on LRCLIB**. Ordinary text enters a separate bounded public cache; Use, Review and Save remain explicit. Lyrics-file import does not contact LRCLIB. |
| Public playlist import | Only fetching a Deezer or experimental ListenBrainz URL contacts that provider, with the public playlist identifier. Matching runs locally on your loaded library. |
| iBroadcast service status | Opening Overview requests the public status feed about every five minutes while it is visible. No account credentials or library identifiers. |
| GitHub | Public update checks, at most daily unless you ask manually, plus release notes and package downloads when requested. Optional automatic package downloading starts off. No iBroadcast credentials, library data or persistent staged-rollout identifier are sent. Opening project or help links uses your normal browser connection. |
| 1001 Albums comparison | Runs on your computer. Reading the bundled background text does not contact Wikipedia or 1001 Albums Generator. Attribution links are optional external navigation. |

Every remote service can see ordinary network information such as your IP address and request time. Choosing a provider's feature means that provider's own privacy policy applies; the [privacy policy](https://github.com/cyberdeliaAI/tagcast/blob/main/PRIVACY.md) lists them.

**On by default:** the daily update check, automatic metadata lookup when you open the editor, and the status feed while Overview is open. **Off by default:** play reporting, queue synchronisation, music uploads, artist biographies, album information, online Now playing lyrics, Gapless playback and automatic update downloads. Except for the public status feed, these preferences can be changed under [Settings](Settings-and-help). The feed has no separate Settings switch; leaving Overview or hiding the page stops scheduled refreshes.

Installing a downloaded update always needs confirmation and waits for accepted saves and read-back. Ordinary Quit never installs it. Update preferences and skipped versions stay in the local desktop profile. See [Updating Tagcast](Updating-Tagcast).

**Disconnect** forgets the local sign-in and library cache and attempts to revoke the token. It does not undo saved iBroadcast changes or erase every local report or favourite. Native lyrics text and public provider text have separate bounded local caches.

## Safe changes to your library

Metadata, playlist, tag and trash changes show a review first. Tagcast checks the current values before sending, sends each change once and reads the result back; see [Saving, history and recovery](Saving-and-history). Tagcast never permanently deletes music. Reviewed trash moves send chosen tracks to iBroadcast's trash; a separate [empty-trash review](Trash-and-duplicates#empty-the-ibroadcast-trash) moves them to Unavailable Files in the Track Dashboard. Restoration and permanent deletion remain in iBroadcast. Downloads and uploads begin only when you choose **Start**.

## Download signing and platform security

- **macOS:** the downloads are **Developer ID signed and notarized by Apple**. Notarization is verified after the archive is extracted.
- **Windows:** the downloads are **not Authenticode signed**. Windows may show **More info → Run anyway** after you have checked the source and the checksum. Do not turn off system-wide protections.
- **Linux:** the DEB and the TAR.GZ each have a SHA-256 companion file for checking your download.
- **Checksums:** compare the SHA-256 of your download with its `.sha256` file. This detects a corrupt or different file; it does not make an untrusted source trustworthy. See [Verify and open the download](Getting-started#verify-and-open-the-download).
- **Browser safety:** the desktop sign-in window is limited to the official authorisation flow. The Python-served interface sends a Content Security Policy, and the desktop app keeps its own restrictions.

Signing is part of release preparation. It does not add any account or music-data upload to the running app. The full [code signing policy](https://github.com/cyberdeliaAI/tagcast#code-signing-policy) describes the release signing process and who approves it.

## Reporting a problem safely

Issues on GitHub are public. Do not post tokens, source keys, your settings folder or an unredacted library export. A redacted screenshot, or a small example with fictional metadata, is usually enough. See [Troubleshooting](Troubleshooting#reporting-a-problem).
