# Import public Deezer and ListenBrainz playlists

[Home](Home) › [Advanced features](Home#advanced-features)

Fetch a public playlist once, then match its records to your existing iBroadcast library. No source account is required and no audio is downloaded. Spotify, Apple Music and TIDAL URLs are not supported.

## Public playlist URLs

| Source | Status / prerequisite |
| --- | --- |
| Deezer | Public full and short playlist URLs. Enable **Settings → Sources & keys → Deezer**, then **Save changes**. |
| ListenBrainz | **Experimental — ListenBrainz (test)** in the chooser. A successful live import has not been confirmed, and a provider browser check can block it. Use a CSV export and import if it is blocked. |

Both need a complete, public, non-empty list, and neither needs a source login or key.

1. Open **Playlists → New → Playlist URL…**. Opening the dialog or Help does not contact either service.
2. Paste a full playlist link (Deezer short links also work) and choose **Fetch playlist**. Only Fetch requests playlist metadata, never audio or artwork.
3. Continue with the matching, copy preferences, manual choices and the final private-playlist review described in [CSV and playlist matching](Importing-playlists).

[![The public playlist URL input and explicit Fetch playlist control; it is not a fetched snapshot or a completed import.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/playlist-url.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/playlist-url.png)

*Tagcast 1.7.0 guide capture, 11 November 2026. The public playlist URL input and explicit Fetch playlist control; it is not a fetched snapshot or a completed import.*

## What happens to the fetched list

- Fetched lists enter the existing column mapping. Title, performing artist and duration are mapped by default. Album stays available but does not make matching stricter unless you select it.
- Artist credits are kept as supplied, so collaborations may need manual choices.
- The playlist name is prefilled and editable. Order and repeated source positions are kept; repeated selected library IDs still collapse to one, at their first position.
- Missing source metadata stays visible for review instead of dropping the track.
- **Pause import** saves the fetched snapshot with the same ten-import and per-account limits. Resuming refreshes iBroadcast for matching without fetching the provider again. Manual choices, skips, the copy preference and the source identity survive a restart. A new final review is still required, and unresolved rows can be exported as CSV.

[![Fetched fifty-track Deezer snapshot with Track title, Artist and Duration mapped while Album title is not used](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/2026-10-22/deezer-import-columns.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/2026-10-22/deezer-import-columns.png)

*Earlier development interface, 22 October (0.70.2): check the suggested column mapping. Leaving Album title unused avoids requiring a copy from that album.*

## Limits

- Only complete, non-empty playlists of up to 10,000 tracks are accepted. Requests have bounded duration, size and pagination. A malformed, private, changed or incomplete list produces an error without preparing a partial import.
- Browser checks and rate limits are reported with a CSV fallback. The experimental ListenBrainz status above describes a live limitation: schema and mock checks alone do not establish provider availability.
- CSV cells that contain links stay plain text and are never fetched.

### Public Deezer import screenshots

These original 22 October development captures show **Cinematic Classical** from URL input through a locally paused checkpoint. Automatic match counts reflect one library, not a provider-wide success rate. Review alternatives before choosing: a similar title may have a different performer, version or duration.

The [earlier development screenshot archive](Screenshot-history#development-captures--22-october-2026) contains the rest of the 0.70.2-badged fetch, matching, manual choice, pause and resume sequence. It shows progress, not final creation or ListenBrainz success.
