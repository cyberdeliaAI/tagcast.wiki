# 1001 Albums

[Home](Home) › [Managing your collection](Home#managing-your-collection)

Based on [*1001 Albums You Must Hear Before You Die*](https://en.wikipedia.org/wiki/1001_Albums_You_Must_Hear_Before_You_Die),
edited by **Robert Dimery**, with contributions from music critics.

[Turn it on](#turn-it-on-and-analyse) · [Results](#results-and-display) · [Choose a match yourself](#choose-a-match-yourself) · [Album background text](#album-background-text) · [Coverage](#coverage-and-matching)

## Turn it on and analyse

1. Tick **Enable 1001 Albums** under **Settings → Discovery** and choose **Save changes**. The list then appears as a tab under **Browse**. You can add a sidebar shortcut under **Settings → Interface → Sidebar**.
2. Press **Analyse my library** to compare the list with your loaded albums.

Enabling the feature or opening the page never starts an analysis. No audio is scanned and nothing is written to iBroadcast.

## Results and display

- The page separates **In your library**, **Possible matches** and **Not found**.
- Small decade buttons filter by the reference release year. **Year · oldest first** and **Year · newest first** sort the complete filtered selection before pagination. These choices combine with search and matching status and are restored on Back.
- Open or queue a found album as usual. Multiple discs or editions count once for each reference entry.
- Results are saved locally for your account. Library changes are flagged and need **Analyse again**.
- Uncheck **Show matching details**, next to **Analyse again**, to hide the match labels and the choose, change and undo link buttons on cards. Check it again to manage links. This display choice is saved on this computer, including after a restart or when Tagcast opens on a different local port or in another browser. Matches and links stay saved, and album names, editions, counts, filters and queue actions remain available.

[![1001 Albums results with search, decade filters and local library matches.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/440199a359fd2df2fd615e3222fb36afbc13427c/docs/screenshots/2026-11-13-1.9.0/1001-albums.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/440199a359fd2df2fd615e3222fb36afbc13427c/docs/screenshots/2026-11-13-1.9.0/1001-albums.png)

*Tagcast 1.9.0, 13 November 2026. The reference is compared with loaded library metadata; results and links stay local.*

## Choose a match yourself

Choose **Confirm match…** for a possible match, or **Choose album…** to search your loaded library and select the correct album yourself. Confirm with **Use this album**. It then counts as found and is marked **Linked by you**.

- Manual links stay local to your account and survive **Analyse again**.
- Use **Change link…** or **Undo link** to revise a choice. Undo restores the automatic analysis result.
- If a match looks wrong, use **Change link…** or **Undo link** rather than editing your album to satisfy the reference.

[![Choose album dialog for an explicit local 1001 Albums match.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/440199a359fd2df2fd615e3222fb36afbc13427c/docs/screenshots/2026-11-13-1.9.0/1001-albums-link.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/440199a359fd2df2fd615e3222fb36afbc13427c/docs/screenshots/2026-11-13-1.9.0/1001-albums-link.png)

*Tagcast 1.9.0, 13 November 2026. Choose a local album and confirm the link. This does not edit iBroadcast metadata.*

## Album background text

Open an album to find **About this album** beside its tracks when it uniquely matches the local reference or has an active manual link.

- This text works even when the discovery option is off or no analysis has been run. It takes priority over optional TheAudioDB text.
- Only the visited album's identity is checked, without scanning the library or changing discovery counts.
- Choose **Read full review** for the complete, locally bundled background text, with Wikipedia attribution and license links. All 1,001 reference entries have a background text, and reviewed title and credit variants keep their original reference IDs.
- Reading a text makes no request to Wikipedia or 1001 Albums Generator. See [offline texts and the capture tool](https://github.com/cyberdeliaAI/tagcast/blob/main/docs/1001-albums.md#offline-album-background) for the comparison report and for adding reviewed source links.

[![Logical Progression Level 1 with expanded bundled background and visible Wikipedia license attribution.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/440199a359fd2df2fd615e3222fb36afbc13427c/docs/screenshots/2026-11-13-1.9.0/album-1001-background.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/440199a359fd2df2fd615e3222fb36afbc13427c/docs/screenshots/2026-11-13-1.9.0/album-1001-background.png)

*Tagcast 1.9.0, 13 November 2026. The bundled background text keeps its contributor attribution and license links.*

## Coverage and matching

The bundled selection covers 1,001 reference albums from 1955–2007. Matching allows recognised remaster and deluxe suffixes while keeping live and remix distinctions. A match does not prove that every track is present. **Settings → Interface → Long lists** sets how many items a page shows, up to 96 here. See [reference and matching details](https://github.com/cyberdeliaAI/tagcast/blob/main/docs/1001-albums.md) for provenance and reviewed variants. Local results, links and background-text behaviour are summarised in [What is saved where](Whats-saved-where).

<details>
<summary><b>1001 Albums: results and choosing your edition</b></summary>

**In your library:** browse the matched albums, filter by decade and sort by year.

[![The local 1001 Albums results with decade filters, search and In your library labels; no manual match is shown.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/1001-albums.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/1001-albums.png)

*Tagcast 1.7.0 guide capture, 11 November 2026. The local 1001 Albums results with decade filters, search and In your library labels; no manual match is shown.*

**Not found:** grey, softened placeholders keep missing entries visible in the list.

![Missing reference albums shown with grey placeholder covers](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/1001-albums-missing.png)

**Possible matches:** compare suggested editions before confirming them.

[Earlier-interface example of possible matches](https://github.com/cyberdeliaAI/tagcast/blob/main/docs/screenshots/1001-albums-possible.png).
The current capture set has no unresolved possible matches.

**Confirm a match:** check the album and choose **Use this album** to save a local link.

![Local album chooser finding Lady Soul with bonus selections by Aretha Franklin, with Use this album](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/1001-albums-chooser.png)

**Search the reference list:** find entries by artist or title. To choose a local
edition, use the search field in the chooser shown above.

![1001 Albums reference-list search showing Emmylou Harris and Violent Femmes results](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/1001-albums-reference-search.png)

**Album background:** open a confirmed match to read its locally bundled, attributed text.

[![Ellington at Newport's local album background with Wikipedia attribution and CC BY-SA 4.0 visible.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/1001-album-background.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/1001-album-background.png)

*Tagcast 1.7.0 guide capture, 11 November 2026. Ellington at Newport's local album background with Wikipedia attribution and CC BY-SA 4.0 visible.*

Background text: adapted from [Wikipedia contributors, *Ellington at Newport*](https://en.wikipedia.org/wiki/Ellington_at_Newport),
[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). The source and
license links are visible below the text; [capture attribution](https://github.com/cyberdeliaAI/tagcast/blob/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/1001-background-LICENSE.md) and [text-license notice](https://github.com/cyberdeliaAI/tagcast/blob/main/src/tagcast/static/1001-album-notes-LICENSE.txt).

</details>

## Not found and choosing a local match

A manual match associates the reference entry with an album already in the loaded library. Inspect the artist, edition and track list; it does not modify iBroadcast metadata.

[![1001 Albums filtered to Not found. The header Checking saves indicator belongs to a separate operation.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/9b47dae9ba917da0bcdfc93b8d6fa52c0c23c900/docs/screenshots/2026-11-11-manual/1001-not-found.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/9b47dae9ba917da0bcdfc93b8d6fa52c0c23c900/docs/screenshots/2026-11-11-manual/1001-not-found.png)

*1.7.0 maintainer capture, 11 November 2026. 1001 Albums filtered to Not found. The header Checking saves indicator belongs to a separate operation.*

[![Several candidate editions for The Beatles (White Album), before a local manual match is chosen.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/9b47dae9ba917da0bcdfc93b8d6fa52c0c23c900/docs/screenshots/2026-11-11-manual/1001-manual-match.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/9b47dae9ba917da0bcdfc93b8d6fa52c0c23c900/docs/screenshots/2026-11-11-manual/1001-manual-match.png)

*1.7.0 maintainer capture, 11 November 2026. Several candidate editions for The Beatles (White Album), before a local manual match is chosen.*
