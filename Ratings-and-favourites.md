# Ratings and favourites

[Home](Home) › [Managing your collection](Home#managing-your-collection)

Rate albums, artists and tracks, and keep favourites. Some are saved in iBroadcast and some only in Tagcast on this computer, so check which is which before you rely on them.

| What | Saved where |
|---|---|
| Album and artist **stars** | iBroadcast |
| Track **hearts** (rating 5) and **one-star ratings** (rating 1) | iBroadcast, as the native track rating |
| **Album hearts** and **album-artist hearts** | Only in Tagcast, on this computer, per account |

Local hearts do not appear as favourites in other iBroadcast apps or on another computer. See [what is saved where](Whats-saved-where) or the separate [playlist guide](Playlists).

[Album hearts and stars](#album-hearts-and-stars) · [Track favourites](#track-favourites) · [Artist favourites](#artist-favourites) · [Favourites page](#one-favourites-page) · [Artist stars and sorting](#artist-stars-and-sorting) · [One star](#track-thumbs-down)

[![The Favourites track list in Light appearance with Tracks, Albums and Album artists tabs and per-track controls.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/favourites-light.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/favourites-light.png)

*Tagcast 1.7.0 guide capture, 11 November 2026. The Favourites track list in Light appearance with Tracks, Albums and Album artists tabs and per-track controls.*

## Album hearts and stars

The album page has native **0–5 star ratings** and a separate **album favourite** heart.

- **Stars** are saved to iBroadcast.
- **The heart** is saved locally per account in `~/.tagcast/album-favourites.json` (or `TAGCAST_HOME`). It survives restarts and is shared by browsers that use that Tagcast settings folder. It does not sync to other computers or change album or track ratings, tags or playlists.
- **Favourites → Albums** lists these hearts using existing summaries. A merged set appears once when every disc is a favourite, whatever its stars.
- On first use for each account, existing five-star albums are imported once as local favourites. After that, adding or removing a heart leaves the stars unchanged, and rating an album or clearing its stars leaves its heart unchanged. Existing star values are preserved, but Tagcast cannot recover a rating that an earlier rating-based heart replaced. Native combined views keep the original disc IDs for hearts.

**How a rating is saved.** A merged set is rated disc by disc, and mixed ratings are shown explicitly. Each write checks the current rating and reads it back. Ratings stay separate from metadata Change history. The requested stars appear at once with **Saving rating…**, followed by **Checking iBroadcast…** and then a confirmation or an error. The cached rating changes only after read-back, and the page updates automatically. Large libraries can still take time to verify. Track hearts also show the requested choice while saving and checking.

## Track favourites

Click the **heart** on an album track, a track search result or the player to add or remove a favourite. **Favourites → Tracks** gives you a searchable, paginated list of your liked tracks that you can play or add to the queue.

Favourites use **iBroadcast's native track ratings**: adding sets the rating to **5**, and removing clears it to **0**. Tracks rated 5 or higher are already included. Replacing a lower non-zero rating asks for confirmation first. These changes save directly, check the displayed rating against iBroadcast and read the result back. They are separate from metadata Change history and have no Undo in Tagcast.

## Artist favourites

Open an album artist and click the **heart beside their name**. A filled heart marks that artist as a favourite and also appears on their card. To find them, open **Artists**, choose **Filters → Favourite artists**, or use **Favourites → Album artists**.

- Artist hearts are saved locally per iBroadcast account in `artist-favourites.json`, in the normal Tagcast settings folder (`~/.tagcast/` unless `TAGCAST_HOME` overrides it). They survive restarts, are shared by browsers that connect to the same settings folder, and do not sync to another computer.
- If one displayed artist name represents several native artist IDs, the heart applies to that whole group. Renaming an artist keeps their saved ID.
- Changing the heart never changes artist, album or track stars, tags or playlists. It does not write to iBroadcast or add a Change history entry.

## One Favourites page

The sidebar has one **Favourites** shortcut, with three tabs:

| Tab | What it shows | Where it is stored |
|---|---|---|
| **Tracks** | Tracks marked with a favourite heart. | Native iBroadcast track ratings: adding sets 5, removing clears to 0. |
| **Albums** | Albums whose independent local hearts are filled. | Local account-specific album favourites. |
| **Album artists** | Artists whose local hearts are filled. | Local account-specific artist favourites. |

Each tab keeps its own search and position when you switch tabs or return from an album or artist. Use a mouse or touch, or Left/Right and Home/End on the keyboard to select tabs.

## Artist stars and sorting

Below an album artist's name, **iBroadcast rating** offers 1–5 stars, and **Clear** when the artist is rated. These stars are saved to iBroadcast and checked again after writing. The local favourite heart stays independent. Wait for the saved confirmation; if the result is uncertain, reload before trying again.

One displayed name can represent several native artist IDs. Different ratings are identified explicitly, and choosing a rating applies to the whole named group. The control and the rating sort use the lowest value in a mixed group, not an average of that artist's album ratings.

**Sorting** uses the [sort buttons](Workspace-controls#fixed-sort-buttons):

- **Artists** and the Album artists favourites tab can sort by rating, highest or lowest first.
- **Albums**, including an artist's album collection, can sort by **Rating** and by **Added** (iBroadcast's upload date), newest or oldest first.
- **Added** uses the latest known upload among the active tracks of the displayed album, including all discs of a set. It is not the album's release date. There is no upload-date sort for artists.
- Unrated items and unknown upload dates stay at the end in either direction. Names break ties.

Sorting reuses the loaded album summaries and does not download track details. Stars stay separate from metadata Change history and have no Undo in Tagcast. For uncertain results, use [save recovery](Saving-and-history#if-a-save-is-unconfirmed-blocked-or-interrupted).

<a id="track-thumbs-down"></a>

## Rate a track one star

Choose **Rate 1 star on iBroadcast** to mark a track you do not like. In the player bar this is the thumbs-down button beside the heart; elsewhere it is in the track's **+** or **⋯** menu. It saves the native track rating **1**, while the heart uses **5**. Both use the same rating, so a track cannot have both. Tagcast always asks for confirmation first and mentions the current rating when it would be replaced.

To undo it, choose **Clear 1-star rating on iBroadcast** in the same place, which sets the rating to **0**. Wait for the read-back confirmation before you treat the rating as saved. One star does not skip the track, remove it from a playlist, change the queue or move music to trash. Rating changes stay separate from metadata Change history.
