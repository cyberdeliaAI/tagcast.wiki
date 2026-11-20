# Overview and metadata health

[Home](Home) › [Cleaning and organising](Home#cleaning-and-organising)

**Overview** is the read-only starting point for looking after your library. It shows how big your collection is, where metadata is missing and what iBroadcast's public service-status feed reports. Nothing on this page changes your library.

## Overview and Metadata health

**Overview** shows library totals, collection size, playing time, formats, uploads per year and iBroadcast's existing play counts. Your account and iBroadcast settings, such as **Combine Multi-Disc Album Sets**, also appear here. Those settings are changed in iBroadcast, not in Tagcast.

**Metadata health** counts what is still missing: albums without a year, tracks without a genre or a cover, tracks whose genres are combined in one text such as `Pop;Rock`, and album artists without an image. Open a row to work through the matching albums or album artists one by one. You can then:

- fix a single album in the [metadata editor](Editing-metadata),
- choose **Clean up metadata…** to review and process many albums with [reviewed Cleanup](Metadata-cleanup), or
- compare copies and [move chosen tracks to trash](Trash-and-duplicates).

Choose **Artist cleanup…** to check for possible missing guest credits by album. Open a result in the existing track editor to review it. See [Artist cleanup](Metadata-cleanup#possible-missing-guest-credits).

More filters, such as **Missing composer** or **Duplicate tracks**, are available under **Albums → Filters**; see [Browsing and discovery](Browsing-and-discovery#search-filter-and-sort). Overview does not start a Cleanup or change metadata by itself.

**Totals can differ.** Overview uses iBroadcast's own album totals, while the sidebar and browsing cards count the grouped albums that Tagcast displays. With multi-disc albums these numbers can differ; see [Multi-disc albums](Multi-disc-albums#how-albums-are-counted). For failed loads or confusing results, see [Troubleshooting](Troubleshooting).

[![Overview totals, service status and metadata health; the maintainer's existing redaction of account details is preserved unchanged.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/overview-redacted.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/overview-redacted.png)

*Tagcast 1.7.0 guide capture, 11 November 2026. Overview totals, service status and metadata health; the maintainer's existing redaction of account details is preserved unchanged.*

[![Overview with expanded iBroadcast public service status and metadata health.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/440199a359fd2df2fd615e3222fb36afbc13427c/docs/screenshots/2026-11-13-1.9.0/overview-service-status.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/440199a359fd2df2fd615e3222fb36afbc13427c/docs/screenshots/2026-11-13-1.9.0/overview-service-status.png)

*Tagcast 1.9.0, 13 November 2026. Service values show the public report at capture time, not a guarantee for an account or track.*

## iBroadcast Service Status

Overview includes public status for **Streaming**, **API Server**, **Play Queue**, **Artwork** and **Library Generation**, taken from the [official status feed](https://status.ibroadcast.com/status.json). Operational, Degraded performance, Service disruption and Unknown states have readable labels as well as colours. Open the service details to see each status and any reported issues.

The panel refreshes about every five minutes while Overview is visible. It shows the time of the last successful retrieval, the provider's report time when available, and stale or unavailable information. Missing or stale information is never shown as a confirmed current **Operational** status. A failed status check does not by itself mean iBroadcast is down.

This is global service health, separate from your account connection or any single track. It needs no account credentials and does not start a library reload, queue operation or playback request. Use the **Official status page** link for the provider's own report. If you use an older Tagcast version, [update to the latest stable release](Getting-started#updating-tagcast). Earlier status-feed fixes are recorded in [Release history](Release-history#tagcast-085).
