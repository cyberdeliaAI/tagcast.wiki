# Development

[Home](Home) › [Help and reference](Home#help-and-reference)

The application uses a Python server and plain JavaScript. Standalone packaging and release checks are described in [native builds](https://github.com/cyberdeliaAI/tagcast/blob/main/docs/native-builds.md).

Tagcast includes [artist profiles](https://github.com/cyberdeliaAI/tagcast/blob/main/docs/artist-profiles.md):
local account-specific favourites, native artist ratings and optional, lazily cached
TheAudioDB biographies. These use the same server and frontend, with Python's
standard-library SQLite and no new runtime dependency. See
[ratings and favourites](Ratings-and-favourites) and
[background texts](Artist-profiles#optional-artist-biographies) for user instructions.
The Electron shell shares those files unchanged; its lifecycle and navigation tests
run with `node --test electron/tests/*.test.cjs`. Node.js is only needed to develop
or build the desktop shell, not to use a packaged download or the Python/browser route.

`src/tagcast/static/dark.css` is generated from `src/tagcast/static/style.css` by `tools/build_dark_css.py`. After a style change, run the generator and its consistency check; do not edit the generated file by hand.

```bash
uv run --frozen pytest -q
uv run --frozen ruff check src tests tools
python3 tools/release_info.py
python3 tools/build_dark_css.py --check
for f in src/tagcast/static/*.js; do node --check "$f"; done
node --test tests/frontend.test.cjs
```

Without uv, Python tests can also run with `PYTHONPATH=src python3 -m unittest discover -s tests -v`. After changing styles, regenerate with `python3 tools/build_dark_css.py`.

To try the connected flow with separate test settings and no real account:

```bash
python3 tests/mock_ibroadcast.py 9555 &
TAGCAST_IBROADCAST_BASE=http://127.0.0.1:9555 TAGCAST_HOME=/tmp/tagcast-test \
  IBROADCAST_CLIENT_ID=test PYTHONPATH=src python3 -m tagcast.app
```

## API notes

Built on [ibroadcast-python](https://github.com/ctrueden/ibroadcast-python) for OAuth device-code and PKCE browser-redirect flows, token refresh and the request format. The requested scopes are `user.library:read`, `user.library:write` and `user.account:read`.

The [public API reference](https://help.ibroadcast.com/en/developer/api) documents library reads, ratings and native tags (`createtag`, `tagtracks`, `updatetag`, `deletetags`); `trash` is supported by ibroadcast-python. Metadata modes (`update_album`, `update_track`, `create_artist`) and artwork modes (`set_artwork`, `set_artist_artwork`, `get_artwork` and artwork upload) partly follow the official [web editor script](https://media.ibroadcast.com/js/iBroadcastLibraryEditor.js), inspected on 2026-10-04. Year and disc are sent as strings and track number as `track_no`, matching the web editor. These write modes are not all publicly documented; server refusals and partial results are reported explicitly.

During Tagcast's app review, iBroadcast Support confirmed that these metadata and
artwork operations are acceptable for third-party apps and that the existing
sidebar logo placement is sufficient. Play and skip reporting are recommended,
but optional; Tagcast's play reporting remains off by default.

Automated write tests use [the mock iBroadcast server](https://github.com/cyberdeliaAI/tagcast/blob/main/tests/mock_ibroadcast.py), which lets the save, read-back, trash, rating and artwork flows run without a real account. Passing mock tests does not establish compatibility with every live-service response. Audio streaming follows iBroadcast's web-player format, with the token kept in the local server.

## External integration validation

Queue synchronisation is covered by mock API/WebSocket tests and browser interaction checks. The bridge keeps one-use queue tokens and OAuth credentials server-side, preserves the regular queue and Up next, and paces reconnects. These checks do not certify every live iBroadcast player.

ListenBrainz playlist parsing follows the JSPF shape and has mock coverage, but the documented live attempt met a browser check. Keep its public status experimental until a successful live fetch is demonstrated. Public Deezer fetching has been exercised with complete public lists; availability can still change.

Concurrent API, artwork and stream requests share the connection's token-refresh gate. Delayed results cannot restore a disconnected session. These are implementation safeguards, not a promise that a rejected/expired sign-in never needs reconnection.

## Documentation maintenance

The Wiki has its own versioned Git repository:

```sh
git clone https://github.com/cyberdeliaAI/tagcast.wiki.git
```

Edit the relevant page, check relative Wiki links and use repository/raw URLs for source documents and existing screenshots. Wiki-owned capture assets may live in the Wiki repository. Keep the repository README concise.

- **Structure.** [Home](Home) is the navigation hub, with six pathways: Getting started, Listening to music, Managing your collection, Cleaning and organising, Advanced features, and Help and reference. `_Sidebar.md` mirrors them in short form. Each guide starts with a breadcrumb back to its pathway. Keep Home, `_Sidebar.md` and the README links aligned when you add or rename a page.
- **Style.** Guides describe current operation in the present tense and put the task first. Keep release history in release notes and in [Release history](Release-history); retain a version label only when it explains a real compatibility difference or an older screenshot. Put implementation detail in a collapsed `<details>` block, not in the instructions.
- **Canonical explanations.** Keep one canonical explanation for save, retry and recovery rules ([Saving and recovery](Saving-and-history)), the multi-disc setting ([Multi-disc albums](Multi-disc-albums)), and data and network behaviour ([What is saved where](Whats-saved-where), [Privacy and security](Privacy-and-security)). Link to them from each affected action, and preserve operation-specific exceptions and limits.
- **Unreleased changes.** Use [Upcoming changes](Upcoming-changes) only for confirmed user-facing changes on `main` that are not in the latest release. It is an archive while empty and stays out of primary navigation. Local experimental branches are not released functionality.
- **Addresses.** Preserve old page URLs and heading anchors when moving or renaming sections. Leave a short section with the old heading, or an `<a id>` alias, that points to the new location. Check all pages, fragments, assets and external links after editing.
- **Screenshots.** Label the interface version and capture context, use useful alt text and preserve licence attribution. Use one stable snapshot for a before and after demonstration; otherwise identify unrelated count changes. Never recapture personal account details just for documentation.
- **At release time.** Update the pinned version links in the README, Home and the footer, and recheck OS and CPU requirements, Premium-dependent controls, Settings labels and the PDF manual note. The download table in [Getting started](Getting-started) uses the latest release, so it does not need a version change.

The [0.80.0 repository maintenance policy](https://github.com/cyberdeliaAI/tagcast/blob/v0.80.0/docs/documentation.md) remains the source/project convention, and [documentation maintenance](https://github.com/cyberdeliaAI/tagcast/blob/main/docs/documentation.md) in the repository covers the README and checks. The full pre-Wiki guide remains in the [0.60.0 README](https://github.com/cyberdeliaAI/tagcast/blob/v0.60.0/README.md).

## Media and press

The [media kit](https://github.com/cyberdeliaAI/tagcast/blob/main/media/README.md) contains the cassette logo, SVG and transparent PNG
exports, wordmarks for light/dark backgrounds, screenshots and the GitHub social
preview. [Download all media as a ZIP](https://github.com/cyberdeliaAI/tagcast/raw/refs/heads/main/media/tagcast-media-kit.zip).

## Development credits

Developed by Cyberdelia, with AI-assisted development using Claude (Anthropic), ChatGPT / Codex (OpenAI) and Mistral (Mistral AI).

## License

[MIT](https://github.com/cyberdeliaAI/tagcast/blob/main/LICENSE) for Tagcast code. The official Powered by iBroadcast logos belong to iBroadcast and are displayed unchanged under its [branding guidelines](https://help.ibroadcast.com/en/developer/branding). Tagcast is an independent project and not affiliated with iBroadcast.

### Existing bookmarks

Older page addresses keep working. The former combined guides remain as short navigation pages: [Editing metadata and artwork](Editing-metadata-and-artwork), [Ratings, favourites and playlists](Ratings-favourites-and-playlists) and [Cleanup and duplicates](Cleanup-and-duplicates). [Upcoming changes](Upcoming-changes) is an archive of historical section links. It does not announce an unreleased feature.
