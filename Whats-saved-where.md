# What is saved where

[Home](Home) › [Help and reference](Home#help-and-reference)

Tagcast runs on your computer. **Changes you approve can be saved to your iBroadcast account** and appear in other iBroadcast apps after they refresh. Other data stays in Tagcast or in one browser profile. Tagcast does not edit existing local MP3, FLAC or other music files. Explicit album downloads create separate local audio copies.

## Storage and synchronisation

| Data or action | Where it is stored | What to expect |
| --- | --- | --- |
| Album/track metadata, artist credits and lyrics | iBroadcast, after the applicable review and save. | Read the result: sending a request is not the same as confirming it. Lyrics saves require Premium. |
| Album covers and artist images | iBroadcast, after a separate image comparison and save. | Artist images affect that artist throughout iBroadcast. Artwork Undo needs a previous image. |
| Stars, track hearts and one-star track ratings | iBroadcast ratings. | Track heart = rating 5; one star = 1; clearing = 0. Album/artist stars are independent of their local hearts. |
| Album and album-artist hearts | Account-specific files in the Tagcast settings folder on this computer. | Shared by browsers using that same folder, but not automatically copied to another computer or shown as hearts in other iBroadcast apps. |
| Fix later list and notes, albums left as they are in a Health check, and saved cleanup rules | Account-specific files in the Tagcast settings folder on this computer. | Never sent to iBroadcast. See [Fix later](Overview-and-metadata-health#fix-later) and [saved rules](Metadata-cleanup#saved-rules). |
| Tags and playlists/folders | iBroadcast, after their explicit reviewed actions. | Deleting a label, playlist or folder is different from moving music to trash. Tagcast provides no Undo for these actions. |
| Tracks moved to trash | iBroadcast's trash. | They leave the active library. Restore music in iBroadcast itself; Tagcast cannot restore or permanently delete it. |
| Ordinary play queue | This browser/desktop profile and local address, separately per account; up to 10,000 entries. | Order, selected track, Up next, Repeat and Shuffle can be restored against current library metadata, without autoplay. Elapsed playback time is not restored. **Save as playlist…** creates a native iBroadcast list; optional [queue synchronisation](Queue-synchronisation) is separate. |
| Change history and artwork Undo information | This browser/desktop profile and local address, including its port. | The newest 300 iBroadcast entries are retained. Another profile/port has a different history; clearing site data removes it. It is not a complete audit of iBroadcast. |
| Appearance, sidebar shortcuts, layout, player display preferences and supported listing sort choices | This browser/desktop profile. | Remembered here, independently of iBroadcast and of other browsers. |
| Playback/source/update settings, sign-in tokens and library cache | Tagcast's settings folder, normally `~/.tagcast/` (`.tagcast` in your Windows user folder), or `TAGCAST_HOME`. | Shared by clients of that Tagcast instance. Tokens and source keys stay on the server side of the local app. |
| Desktop automatic-download preference and skipped update version | Local Electron profile; downloaded packages use the operating system's update cache. | Installation always needs confirmation. These preferences are separate from the server's daily release-check setting. See [Updating Tagcast](Updating-Tagcast). |
| Explicitly paused playlist imports, Cleanup/duplicate reports and 1001 Albums links/results | Account-specific local Tagcast files. | Retained across restarts according to each workflow. Resume and any new write still require explicit checks/review. |
| Ordinary unsaved metadata/lyrics drafts and selected lyrics files | Memory in the current page; ordinary playlist-import drafts also use temporary server memory. | Do not rely on a reload/restart to preserve them. Explicit **Pause import** is the playlist-import exception. |
| Downloaded album audio | The chosen folder on the computer running Tagcast; integrity manifests sit beside the music. | Creates separate copies without changing existing files or the iBroadcast library. Options persist in the Tagcast settings folder; the selection and progress remain session-local. See [Downloads](Downloads). |
| Exported metadata or Change history | A downloaded file you choose to keep. | Read-only records, not a restore feature or a backup of audio/image files. Two JSON exports can be [compared](Exporting-library-metadata#compare-two-exports). |

For operating steps, see [favourites and ratings](Ratings-and-favourites), [saving and recovery](Saving-and-history), [playlist import](Importing-playlists) and [metadata export](Exporting-library-metadata).

## Privacy and network requests

What Tagcast sends to iBroadcast, metadata sources, lyrics services and GitHub, and when, is described in [Privacy and security](Privacy-and-security#what-tagcast-sends-and-when).

## Limits to know before editing

- Saves are not transactional. Earlier accepted changes can remain when later requests fail. Use [recovery guidance](Saving-and-history#if-a-save-is-unconfirmed-blocked-or-interrupted), not repeated clicks on Save.
- Metadata changes have no automatic Undo. Artwork Undo restores an available previous image; it cannot remove an image where none existed before. Playlist cover changes have no artwork Undo.
- Album metadata writes require **Combine Multi-Disc Album Sets** to be off in iBroadcast. See [Multi-disc albums](Multi-disc-albums).
- Tagcast restricts lyrics saves, including lyrics-file import saves, to Premium. Free accounts can read lyrics and use MP3 128 kbps; all other offered streaming choices, including 96 kbps and Original, require Premium. iBroadcast's own account/service limits also apply.
- ListenBrainz playlist URLs and cross-device queue control have explicit experimental/interoperability caveats in their guides. A mock test is not proof that your device/provider will work.
- [Music uploads](Music-uploads) are off by default and require a separate reviewed Start uploads action. Tagcast does not restore a metadata-export archive, send Last.fm scrobbles or install updates automatically. Operation-specific size and batch limits stay beside their instructions.

### iBroadcast account and service limits

iBroadcast determines storage, bandwidth, track visibility and streaming
entitlements. Its [announced subscription changes](https://news.ibroadcast.com/pricing-update)
introduce different account limits; plan names alone do not establish a capability.
Tagcast uses the account capabilities returned by iBroadcast and cannot remove
provider limits or reveal unavailable tracks. Missing music is not automatically
evidence that Tagcast removed it. Check iBroadcast's account and Track Dashboard
when availability differs. Tagcast itself remains free and open source.

Read the [playlist append limitation](Playlists#appending-and-duplicate-positions)
before appending to a list with intentional repeated positions. A lost creation
response with no trustworthy new ID stays unknown; a matching name is not proof.
All uncertain outcomes follow [safe read-back and recovery](Saving-and-history#read-back-after-an-uncertain-write).

## Terms used in the guide

| Term | Meaning |
| --- | --- |
| Native | Stored in iBroadcast itself, rather than only in Tagcast. |
| Album artist / additional album artist | Album-level credits used for browsing the album. These are separate from each song's performers. |
| Track artist / credit | A song's primary performer, or an additional named person/band with a role such as Composer. |
| Disc / set | A native album record, or related discs Tagcast displays together. Writes still use each original disc. |
| Genre / tag | A musical classification, or a separate custom iBroadcast label. |
| Edition / copy | A particular upload/release or library track; matching text does not prove identical audio. |
| Draft / review | Unsaved choices, followed by the before/after or ordered list you inspect before confirming a write. |
| Read-back / confirmation | A fresh read used to check whether the requested values actually appear in iBroadcast. |
| Unconfirmed result | A request's intended effect has not been verified. Check the current state before a new review. |
