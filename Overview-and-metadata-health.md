# Health and Overview

[Home](Home) › [Cleaning and organising](Home#cleaning-and-organising)

**Health** shows what is still missing in your library and helps you work through it. **Overview** shows your collection in numbers. Opening either page changes nothing. You find both under **Manage** in the sidebar.

[Smart checks](#smart-checks) · [Work through a check](#work-through-a-check) · [Fix later](#fix-later) · [Metadata health](#metadata-health) · [Overview](#overview) · [Service status](#ibroadcast-service-status)

<a id="overview-and-metadata-health"></a>
<a id="overview-and-metadata-health-1"></a>

## Smart checks

**Health → Smart checks** counts the albums that miss a genre, year, cover, composer or artist image, still have combined genres such as `Pop;Rock`, have only one or two tracks, may be incomplete, or contain duplicate tracks. A multi-disc set counts as one album. **Show** opens the affected albums, and **Choose checks** decides which checks count towards the number in the sidebar.

## Work through a check

Choose **Work through these** beside a check to open its albums one by one in the [metadata editor](Editing-metadata).

1. Correct the album and review the change as usual. Nothing is saved without your confirmation.
2. Choose **Next album** to continue. Albums that are solved in the meantime are passed over.
3. Choose **Leave as is** for an album that is fine the way it is. The check does not offer it again. **Ask again about … albums left as they are** brings those albums back.

Closing the editor pauses the run. **Continue with album …** picks it up again until you close or reload Tagcast. Albums you left as they are stay remembered on this computer, per account.

## Fix later

Heard a mistake while listening? Choose the flag in the player, or **Fix later…** in a track's menu. Add a note if you like and choose **Add to the list**. Playback and the queue continue.

**Health → Fix later** shows the list. **Edit** opens the normal editor on that track, and **Done** removes the entry. An entry stays until you choose **Done**, also when the track has left your library. The list and its notes stay on this computer and are never sent to iBroadcast.

## Metadata health

**Metadata health** shows how complete your tracks, albums and album artists are. Open a row to see the matching albums or artists. You can then:

- fix a single album in the [metadata editor](Editing-metadata),
- choose **Clean up metadata…** to review and process many albums with [reviewed Cleanup](Metadata-cleanup), or
- compare copies and [move chosen tracks to trash](Trash-and-duplicates).

Choose **Artist cleanup…** to check for possible missing guest credits by album. See [Artist cleanup](Metadata-cleanup#possible-missing-guest-credits).

The same checks are available under **Albums → Filters**; see [Browsing and discovery](Browsing-and-discovery#search-filter-and-sort).

## Overview

**Overview** shows library totals, collection size, playing time, formats, uploads per year and iBroadcast's existing play counts. Your account and iBroadcast settings, such as **Combine Multi-Disc Album Sets**, also appear here. Those settings are changed in iBroadcast, not in Tagcast.

**Totals can differ.** Overview uses iBroadcast's own album totals, while the sidebar and browsing cards count the grouped albums that Tagcast displays. With multi-disc albums these numbers can differ; see [Multi-disc albums](Multi-disc-albums#how-albums-are-counted). For failed loads or confusing results, see [Troubleshooting](Troubleshooting).

[![Overview totals, service status and metadata health; the maintainer's existing redaction of account details is preserved unchanged.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/overview-redacted.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/overview-redacted.png)

*Tagcast 1.7.0 guide capture, 11 November 2026, before Health became a separate page. Overview totals, service status and metadata health; the maintainer's existing redaction of account details is preserved unchanged.*

[![Overview with expanded iBroadcast public service status and metadata health.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/440199a359fd2df2fd615e3222fb36afbc13427c/docs/screenshots/2026-11-13-1.9.0/overview-service-status.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/440199a359fd2df2fd615e3222fb36afbc13427c/docs/screenshots/2026-11-13-1.9.0/overview-service-status.png)

*Tagcast 1.9.0, 13 November 2026, when the service status was still on Overview. Service values show the public report at capture time, not a guarantee for an account or track.*

## iBroadcast Service Status

**Health** includes public status for **Streaming**, **API Server**, **Play Queue**, **Artwork** and **Library Generation**, taken from the [official status feed](https://status.ibroadcast.com/status.json). Operational, Degraded performance, Service disruption and Unknown states have readable labels as well as colours. Open the service details to see each status and any reported issues.

The panel refreshes about every five minutes while Health is visible. It shows the time of the last successful retrieval, the provider's report time when available, and stale or unavailable information. Missing or stale information is never shown as a confirmed current **Operational** status. A failed status check does not by itself mean iBroadcast is down.

This is global service health, separate from your account connection or any single track. It needs no account credentials and does not start a library reload, queue operation or playback request. Use the **Official status page** link for the provider's own report. If you use an older Tagcast version, [update to the latest stable release](Getting-started#updating-tagcast). Earlier status-feed fixes are recorded in [Release history](Release-history#tagcast-085).
