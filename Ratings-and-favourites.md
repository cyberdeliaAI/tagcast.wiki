# Ratings and favourites

[Home](Home) › [Managing your collection](Home#managing-your-collection)

**Saved in iBroadcast:** stars, track hearts and track thumbs-down. **Saved only in Tagcast on this computer:** album hearts and album-artist hearts. Local hearts do not appear as favourites in other iBroadcast apps or on another computer. See [what is saved where](Whats-saved-where) or the separate [playlist guide](Playlists).

[![The Favourites track list in Light appearance with Tracks, Albums and Album artists tabs and per-track controls.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/favourites-light.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/favourites-light.png)

*Tagcast 1.7.0 guide capture, 11 November 2026. The Favourites track list in Light appearance with Tracks, Albums and Album artists tabs and per-track controls.*

## Album hearts and stars

The album page has native **0–5 star ratings** and a separate **album favourite**
heart. Stars are saved to iBroadcast. The heart is saved locally per account in
`~/.tagcast/album-favourites.json` (or `TAGCAST_HOME`); it survives restarts and is
shared by browsers using that Tagcast settings folder. It does not sync to other
computers or change album/track ratings, tags or playlists. **Favourites → Albums**
lists these hearts using existing summaries. A merged set appears once when every
disc is a favourite, independently of its stars.

On first use for each account, existing five-star albums are imported as local
favourites once. After that, adding/removing a heart leaves stars unchanged, and
rating an album or clearing its stars leaves its heart unchanged. Existing star
values are preserved; Tagcast cannot recover a rating replaced by an earlier
rating-based heart. Native combined views retain the original disc IDs for hearts.

A merged set is rated disc by disc. Mixed ratings are shown explicitly. Each write checks the current rating
and reads it back; ratings stay separate from metadata Change history. The requested
stars appear immediately with **Saving rating…**, followed by **Checking iBroadcast…**
and a confirmation or error. The cached rating changes only after read-back, and
the page updates automatically. Large libraries can still take time to verify.
Track hearts also show the requested choice while saving/checking.

## Track favourites

Click the **heart** on an album track, a track search result or the player to add or remove a favourite. **Favourites → Tracks** gives you a searchable, paginated list of your liked tracks; you can play them or add them to the queue.

Favourites use **iBroadcast's native track ratings**: adding sets the rating to **5**, and removing clears it to **0**. Tracks rated 5 or higher are already included. Replacing a lower nonzero rating asks for confirmation first. These changes save directly, check the displayed rating against iBroadcast and read the result back. They are separate from metadata Change history and have no Undo in Tagcast.

## Artist favourites

Open an album artist and click the **heart beside their name**. A filled heart
marks that artist as a favourite and also appears on their card. To find them,
choose **Album artists → Favourite artists** in the filter, or use
**Favourites → Album artists**.

Artist hearts are saved locally per iBroadcast account in
`artist-favourites.json`, in the normal Tagcast settings folder (`~/.tagcast/`
unless `TAGCAST_HOME` overrides it). They survive restarts and are shared by
browsers connecting to the same settings folder. They do not sync to another
computer. If one displayed artist name represents several native artist IDs, the
heart applies to that complete group. Renaming an artist retains their saved ID.

Changing the heart never changes artist, album or track stars, tags or playlists.
It does not write to iBroadcast or add a metadata Change history entry.

## One Favourites page

The sidebar has one **Favourites** shortcut, with three tabs:

| Tab | What it shows | Where it is stored |
|---|---|---|
| **Tracks** | Tracks marked with a favourite heart. | Native iBroadcast track ratings: adding sets 5, removing clears to 0. |
| **Albums** | Albums whose independent local hearts are filled. | Local account-specific album favourites. |
| **Album artists** | Artists whose local hearts are filled. | Local account-specific artist favourites. |

Each tab keeps its own search and position when switching or returning from an
album/artist. Use a mouse or touch; keyboard users can select tabs with Left/Right
or Home/End. Each tab keeps the same native/local storage rules shown above.

## Artist stars and sorting

Below an album artist's name, **iBroadcast rating** offers 1–5 stars and **Clear**
when rated. These stars are saved to iBroadcast and checked again after writing.
The local favourite heart remains independent. Wait for the saved confirmation;
if the result is uncertain, reload before trying again.

One displayed name can represent several native artist IDs. Different ratings are
identified explicitly; choosing a rating applies to the complete named group.
The control and rating sort use the lowest value in a mixed group, rather than
averaging ratings from that artist's albums.

- **Album artists** and the **Album artists favourites tab** can sort by rating,
  highest or lowest first.
- **Albums**, including an artist's album collection, can sort by album rating
  and **Date uploaded**, newest or oldest first.
- Date uploaded uses the latest known upload among active tracks in the displayed
  album, including all discs of a set. It is not the album's release date.
- Unrated items and unknown upload dates stay at the end in either direction.
  Names break ties. There is no upload-date sort for artists.

Sorting reuses the loaded album summaries; it does not download track details.
Stars remain separate from metadata Change history and have no Undo in Tagcast. For uncertain results, use [save recovery](Saving-and-history#if-a-save-is-unconfirmed-blocked-or-interrupted).

## Track thumbs-down

The **thumbs-down** button appears beside the track favourite heart, including in
the player. It uses iBroadcast's native track rating **1**. The heart uses **5**;
click the active heart or thumbs-down to clear the rating to **0**. These are choices
for the same native track rating, so a track cannot be both liked and disliked.
Replacing an existing nonzero rating asks for confirmation.

An active or pending thumbs-down remains visible, just like a filled heart. Other
row actions appear on hover/focus and stay visible on touch devices. Wait for the
read-back confirmation before treating the rating as saved. A dislike does not
skip the track, remove it from a playlist, change the queue or move music to trash.
Rating changes remain separate from metadata Change history.
