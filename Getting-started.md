# Getting started


**New in 1.8.0:** [First setup](First-setup). Earlier screenshots below retain their captured version.

[Documentation home](Home)

## Standalone downloads — no Python required

Open the [latest release](https://github.com/cyberdeliaAI/tagcast/releases/latest) and download the package for your computer under **Assets**. These are the **1.7.0** packages:

| System / requirement | Download | Start |
|---|---|---|
| macOS 13 Ventura or newer, Apple Silicon | [tagcast-1.7.0-macos-arm64.zip](https://github.com/cyberdeliaAI/tagcast/releases/download/v1.7.0/tagcast-1.7.0-macos-arm64.zip) | Extract `Tagcast.app`, move it to Applications and open it. |
| macOS 13 Ventura or newer, Intel | [tagcast-1.7.0-macos-x64.zip](https://github.com/cyberdeliaAI/tagcast/releases/download/v1.7.0/tagcast-1.7.0-macos-x64.zip) | Extract `Tagcast.app`, move it to Applications and open it. |
| Windows, x64 | [tagcast-1.7.0-windows-x64.zip](https://github.com/cyberdeliaAI/tagcast/releases/download/v1.7.0/tagcast-1.7.0-windows-x64.zip) | Extract the whole archive, then open `Tagcast.exe` in the extracted folder. |
| Debian / Ubuntu x64, graphical desktop | [tagcast-1.7.0-linux-amd64.deb](https://github.com/cyberdeliaAI/tagcast/releases/download/v1.7.0/tagcast-1.7.0-linux-amd64.deb) | Install with `sudo apt install ./tagcast-1.7.0-linux-amd64.deb`, then open Tagcast from the applications menu. |
| Linux x64, graphical desktop and glibc 2.35+ | [tagcast-1.7.0-linux-x64.tar.gz](https://github.com/cyberdeliaAI/tagcast/releases/download/v1.7.0/tagcast-1.7.0-linux-x64.tar.gz) | Extract with `tar -xzf tagcast-1.7.0-linux-x64.tar.gz`, then run `./Tagcast` inside the extracted `Tagcast` folder. |

On a Mac, **About This Mac** tells you whether you have an Apple chip or an Intel processor. Linux needs a graphical desktop and glibc 2.35 or newer. Keep the complete extracted Windows/Linux package together; keep the macOS app's Contents intact.

Tagcast opens in its own desktop window; no separate Python, Node.js or browser installation is needed. Quit the older Tagcast before upgrading. When you quit, the app waits for accepted saves and read-back checks before stopping the server it started. If another compatible Tagcast server was already running, the app leaves that server running.

Windows x64 packages are built and extraction-checked on Windows Server 2022. The release does not certify a minimum consumer Windows version or every audio-device combination. See the [build/test platform notes](https://github.com/cyberdeliaAI/tagcast/blob/v1.7.0/docs/native-builds.md) if compatibility is uncertain.

The DEB also installs `tagcast-cli` for browser/terminal use. Package installation, sandboxed startup and removal are checked on Ubuntu 22.04 and 24.04. Removing the package keeps your settings in `~/.tagcast/`.

## Closing and restarting safely

**Since 1.7.0**, closing or quitting the desktop app pauses playback and stops
interruptible work while accepted changes, their read-back checks and required
local storage finish. A **Finishing Tagcast** window stays visible if this takes
time. Starting Tagcast again during shutdown brings that window forward; it does
not start a second backend or resend a save.

If offered, **Keep Tagcast open** returns to the same application, session and
drafts. Accepted changes continue to be checked, but playback, transfers and
Cleanup remain stopped until you explicitly act. Files already sent may still
arrive in iBroadcast. Tagcast does not impose a blanket deadline that kills an
accepted remote write. Leave it open while critical work is checking; if progress
stalls, retain the phase/message and follow [shutdown troubleshooting](Troubleshooting#closing-and-restarting).

Wait for the owned backend to finish before replacing the app. A browser tab is
not the Python server: source/CLI users stop their server with Ctrl+C and wait for
it to finish. Another compatible server that the desktop app merely reused is not
owned by that window and remains running.

## Verify and open the download

1. Download only from the [official Tagcast release](https://github.com/cyberdeliaAI/tagcast/releases/tag/v1.7.0), including the archive's matching `.sha256` companion under **Assets**. GitHub's **Source code** archives are for the source-installation route below.
2. Compare the downloaded archive's SHA-256 with that companion. A checksum detects a different/corrupt file; it does not independently authenticate an arbitrary download or replace a trusted source.
3. Install the DEB with the command above, or extract the complete archive before opening it. Keep all files/symlinks together, and keep the macOS app's Contents intact.
4. The 1.7.0 macOS downloads are **Developer ID signed and notarized by Apple**. Windows downloads are **not yet Authenticode signed**; after checking the official source and checksum, Windows may offer **More info → Run anyway**. Exact screens and organisation policies vary; do not disable system-wide security protections. Earlier releases keep their original signing status. See the [Code signing policy](https://github.com/cyberdeliaAI/tagcast#code-signing-policy).

Checksum commands (compare the displayed value with the companion file):

```sh
# macOS
shasum -a 256 tagcast-1.7.0-macos-arm64.zip
# Linux
sha256sum tagcast-1.7.0-linux-x64.tar.gz
```

```powershell
# Windows PowerShell
Get-FileHash .\tagcast-1.7.0-windows-x64.zip -Algorithm SHA256
```

The [standalone build guide](https://github.com/cyberdeliaAI/tagcast/blob/v1.7.0/docs/native-builds.md) also covers archive layout and the bundled browser CLI.

## Connect your iBroadcast account

The sample library appears before sign-in. Follow [Connecting to iBroadcast](Connecting-to-iBroadcast) to use **Connect iBroadcast → Sign in with iBroadcast** and approve access on the iBroadcast website. No client secret, user-created app or redirect-URL setup is needed for the default flow.

After loading, open an album and play it, or follow [metadata editing](Editing-metadata). Check [Combine Multi-Disc Album Sets](Saving-and-history#combine-multi-disc-album-sets) before album edits.

## Homebrew on macOS

Install the same standalone app through the [Cyberdelia Homebrew tap](https://github.com/cyberdeliaAI/homebrew-apps):

```sh
brew install --cask cyberdeliaAI/apps/tagcast
```

The tap includes **1.7.0**, with both published Mac archive checksums verified.
Homebrew selects the Apple Silicon or Intel download, verifies its checksum and
installs the app in Applications, with `tagcast-cli` available in your terminal.
The first launch follows the same macOS security checks as the direct download.
If you installed Tagcast manually, stop it and move the existing
`/Applications/Tagcast.app` aside first; your separate settings stay in place.

For updates, stop Tagcast, run `brew update`, then
`brew upgrade --cask cyberdeliaAI/apps/tagcast`. New releases become available
after this tap's version and checksums are updated. See the
[tap guide](https://github.com/cyberdeliaAI/homebrew-apps#readme) for removal and maintenance.

## Run from source with Python or uv

Download and extract **Source code (zip)** from the release, or clone this repository:

```bash
git clone https://github.com/cyberdeliaAI/tagcast.git
cd tagcast
```

You need [uv](https://docs.astral.sh/uv/) or **Python 3.11 or newer**. In the extracted/cloned folder, start the script for your system:

| System | Start script |
|---|---|
| macOS | Double-click `start-tagcast.command` (right-click → Open if macOS asks). |
| Windows | Double-click `start-tagcast.bat`. |
| Linux | Run `./start-tagcast.sh`. |

The scripts use uv when available. Otherwise they create a `.venv` beside the script and install Tagcast on the first start. Set `TAGCAST_NO_UV=1` to use the Python fallback explicitly. Keep the terminal window open; Ctrl+C stops the server it started. Starting another copy opens the existing Tagcast.

Or run it directly from a terminal in the source folder:

**With uv:**

```bash
uv run --frozen tagcast --open
```

**With Python on macOS/Linux:**

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -e .
.venv/bin/tagcast --open
```

**With Python on Windows (PowerShell):**

```powershell
py -3 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -e .
.\.venv\Scripts\tagcast.exe --open
```

Use `--port 8913` to choose another local port, for example `uv run --frozen tagcast --port 8913 --open`.

## Updating Tagcast

Tagcast checks GitHub for a newer **stable release** at startup, at most once a day. A notification links to the release page. Use **Settings → Tagcast updates** to check immediately or disable automatic checks. No account credentials or library data are sent to GitHub. Updates are downloaded and installed manually.

1. **Stop the old Tagcast first.** Quit the desktop app/launcher, or stop its terminal server with Ctrl+C. Closing only the browser tab is not enough.
2. Download and extract the new package for your computer, then replace the old application/folder. Source users should update their checkout or use a freshly extracted source archive.
3. Start the new version. Your account settings, tokens and cache remain in `~/.tagcast/`, or your configured `TAGCAST_HOME`. Reload the browser page if it still shows the old interface.

Electron reuses only a matching Tagcast version and host protocol. If an older
server is still running, close it and retry. The small version beside **Settings**
at the bottom of the sidebar tells you which version you are using.

## Desktop and browser use

Both routes use the same Python backend, editor, player and review safeguards.
In 1.7.0 the Python-served interface also sends a **Content Security Policy**;
legitimate early scripts use SHA-256 authorization, without JavaScript
`unsafe-inline` or `unsafe-eval`. Electron retains its existing restrictions.
Browser media capabilities still differ: unsupported visualization or Gapless
features use their documented fallbacks. Physical Wayland testing and exhaustive
hardware audio validation remain incomplete.

| Topic | Desktop app | Python/browser |
| --- | --- | --- |
| Installation | Bundled runtime; download for your OS/CPU. | Python 3.11+ or uv and the source/start script. |
| Window and browser engine | Electron/Chromium window. | Your browser; media formats and outputs depend on it. |
| Settings and local account data | Normal Tagcast settings folder. | Same folder when configured for the same Tagcast instance. |
| Preferences and Change history | Electron's own browser profile. | That browser's profile and local address/port. Not automatically copied from Electron or another browser. |
| Ordinary queue | Remembered locally per account/profile/address; restored paused, without elapsed time. | Remembered locally per account/profile/address; restored paused, without elapsed time. |
| AirPlay on macOS | **System default**, then choose a speaker in macOS Sound controls. | Native AirPlay picker only where that browser supports it; otherwise system output. |
| Help | In-app **?**, plus native Help links to Wiki, Reddit and GitHub. | In-app **?** and the Wiki in your browser. |
| Updates | Notification and manual installation. | Notification and manual source update; restart the server and reload. |

Account settings, tokens, library cache and local album **and artist** favourites normally stay in `~/.tagcast/`, or `TAGCAST_HOME`. See [What is saved where](Whats-saved-where) and [Troubleshooting](Troubleshooting) before clearing data. The [desktop implementation notes](https://github.com/cyberdeliaAI/tagcast/blob/v1.7.0/docs/electron.md) cover profiles, sign-in and local builds.
