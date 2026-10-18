# Ratings, favourites and playlists

[Documentation home](Home)

> **Upcoming version:** [artist favourites, native artist stars, track thumbs-down,
> the shared Favourites page, large-playlist browsing, playlist covers, folders and CSV import](Upcoming-changes) are available in the development source.
> The 0.60.0 downloads keep the track and album controls described below.

## Album hearts and stars

The album page has native **0–5 star ratings** and a separate **album favourite**
heart. Stars are saved to iBroadcast. The heart is saved locally per account in
`~/.tagcast/album-favourites.json` (or `TAGCAST_HOME`); it survives restarts and is
shared by browsers using that Tagcast settings folder. It does not sync to other
computers or change album/track ratings, tags or playlists. **Album favourites**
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

**Playlists** lists your editable iBroadcast playlists. Open one to play from its
first track or any selected position, rename it or uncheck tracks in an edit.
**Add to playlist…** on an album includes all of its discs in order. **Save as
playlist…** in Now playing saves the entire queue; **Add this track to playlist…**
adds only the currently playing track. A track's **+ ▾ → Add to playlist…** does the
same for a selected track without loading its entire album. Choose a private new playlist
or find an existing playlist by name; **Add current queue…** on a playlist page
appends directly to that playlist after review. Repeated track IDs are retained
once in their first position, as iBroadcast's append operation does. System
playlists and folders cannot be edited. Nothing is sent until **Save to
iBroadcast**, and a stale preview is rejected before writing. A failed/uncertain
creation or append is never retried automatically; inspect Playlists first.

Open a playlist and choose **Delete playlist…** to review its name and track count.
Confirm **Delete playlist** to remove that playlist from iBroadcast. Its music stays
in your library and the current play queue keeps running. System playlists and
folders are protected; a changed name or track list requires a new review. Deletion
is read back, cannot be undone in Tagcast and is never retried automatically.

## Track favourites

Click the **heart** on an album track, a track search result or the player to add or remove a favourite. **Favourites** gives you a searchable, paginated list of your liked tracks; you can play them or add them to the queue.

Favourites use **iBroadcast's native track ratings**: adding sets the rating to **5**, and removing clears it to **0**. Tracks rated 5 or higher are already included. Replacing a lower nonzero rating asks for confirmation first. These changes save directly, check the displayed rating against iBroadcast and read the result back. They are separate from metadata Change history and Undo.
