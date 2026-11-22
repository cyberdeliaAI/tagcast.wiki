# Getting started

[Home](Home) › [Getting started](Home#getting-started)

Install Tagcast, connect your iBroadcast account and open your first album. The desktop app needs no Python, Node.js or separate browser.

**On this page:** [Download](#download-the-desktop-app) · [First launch](#first-launch) · [Verify the download](#verify-and-open-the-download) · [Connect](#connect-your-ibroadcast-account) · [Homebrew](#homebrew-on-macos) · [Update](#updating-tagcast) · [Close safely](#closing-and-restarting-safely)

<a id="standalone-downloads--no-python-required"></a>

## Download the desktop app

Open the [latest release](https://github.com/cyberdeliaAI/tagcast/releases/latest) and download the file for your computer under **Assets**. Replace `VERSION` below with the release number, for example `1.9.9`.

| System | File | Requirement |
|---|---|---|
| macOS, Apple Silicon | `tagcast-VERSION-macos-arm64.zip` | macOS 13 Ventura or newer |
| macOS, Intel | `tagcast-VERSION-macos-x64.zip` | macOS 13 Ventura or newer |
| Windows, x64 | `tagcast-VERSION-windows-x64-setup.exe` or portable `tagcast-VERSION-windows-x64.zip` | 64-bit Windows |
| Debian / Ubuntu, x64 | `tagcast-VERSION-linux-amd64.deb` | Graphical desktop, glibc 2.35 or newer |
| Other Linux, x64 | `tagcast-VERSION-linux-x64.tar.gz` | Graphical desktop, glibc 2.35 or newer |

On a Mac, **About This Mac** shows whether you have an Apple chip or an Intel processor. Every file has a matching `.sha256` companion.

Tagcast opens in its own window. No separate Python, Node.js or browser installation is needed. If you prefer to use your own browser, see the [Python and browser version](Python-and-browser-version).

## First launch

| System | Steps |
|---|---|
| **macOS** | Extract the ZIP, move `Tagcast.app` to **Applications** and open it. Keep the app's contents intact. |
| **Windows** | Run the per-user installer, or extract the **whole** ZIP and open `Tagcast.exe` in the extracted folder. Windows may show **More info → Run anyway** because the download is not yet signed; see [Verify the download](#verify-and-open-the-download). |
| **Debian / Ubuntu** | Run `sudo apt install ./tagcast-VERSION-linux-amd64.deb`, then open Tagcast from the applications menu. The package also installs `tagcast-cli`. Removing it keeps your settings in `~/.tagcast/`. |
| **Other Linux** | Extract with `tar -xzf tagcast-VERSION-linux-x64.tar.gz` so permissions stay intact, then run `./Tagcast` inside the extracted `Tagcast` folder. |

Keep the complete extracted Windows or Linux package together.

**Platform notes.** Windows x64 packages are built and extraction-checked on Windows Server 2022. A release does not certify a minimum consumer Windows version or every audio-device combination. The DEB is installed, started and removed on Ubuntu 22.04 and 24.04 as part of release checks. See the [native build notes](https://github.com/cyberdeliaAI/tagcast/blob/main/docs/native-builds.md) if compatibility is uncertain.

## Verify and open the download

1. Download only from the [official Tagcast releases](https://github.com/cyberdeliaAI/tagcast/releases), together with the file's `.sha256` companion. GitHub's **Source code** archives are for the [Python and browser version](Python-and-browser-version).
2. Compare your file's SHA-256 with the companion. A checksum detects a corrupt or different file. It does not authenticate a download from an untrusted source.
3. Extract the complete archive, or run the Windows/DEB installer, before opening it.

```sh
# macOS
shasum -a 256 tagcast-VERSION-macos-arm64.zip
# Linux
sha256sum tagcast-VERSION-linux-x64.tar.gz
```

```powershell
# Windows PowerShell
Get-FileHash .\tagcast-VERSION-windows-x64.zip -Algorithm SHA256
```

**Signing.** Current macOS downloads are **Developer ID signed and notarized by Apple**. Windows downloads are **not yet Authenticode signed**. After checking the official source and checksum, Windows may offer **More info → Run anyway**. Exact screens and organisation policies vary; do not disable system-wide security protections. Earlier releases keep their original signing status. See the [code signing policy](https://github.com/cyberdeliaAI/tagcast#code-signing-policy) and [Privacy and security](Privacy-and-security).

## Connect your iBroadcast account

Before you connect, Tagcast shows a **sample library**. Follow [Connecting to iBroadcast](Connecting-to-iBroadcast) to choose **Connect iBroadcast → Sign in with iBroadcast** and approve access on the iBroadcast website. No client secret, user-created app or redirect URL is needed.

A brand-new installation also offers [First setup](First-setup), a short guide to playback quality, lyrics and appearance. After your library loads, open an album and play it, or follow [Editing metadata](Editing-metadata). Before album edits, check [Multi-disc albums](Multi-disc-albums).

## Homebrew on macOS

```sh
brew install --cask cyberdeliaAI/apps/tagcast
```

Homebrew selects the Apple Silicon or Intel download, verifies its checksum and installs the app in Applications, with `tagcast-cli` available in your terminal. The first launch follows the same macOS security checks as a direct download. If you installed Tagcast manually, stop it and move the existing `/Applications/Tagcast.app` aside first; your settings stay in place.

To update, stop Tagcast, then run `brew update` and `brew upgrade --cask cyberdeliaAI/apps/tagcast`. A new release becomes available after the tap's version and checksums are updated. See the [tap guide](https://github.com/cyberdeliaAI/homebrew-apps#readme) for removal and maintenance.

## Run from source with Python or uv

The Python route serves the same editor and player in your own browser. Use the start script for your system from the downloaded source folder: `start-tagcast.command` (macOS), `start-tagcast.bat` (Windows) or `./start-tagcast.sh` (Linux). Keep the terminal open. For the commands, port options and the differences from the desktop app, see [Python and browser version](Python-and-browser-version).

## Updating Tagcast

Tagcast checks GitHub for a newer **stable release** at startup, at most once a day. Use **Settings → About & updates** to check immediately or turn automatic checks off. No iBroadcast credentials or library data are sent.

**From 1.8.0, install 1.9.0 manually once:** quit the old app or terminal server, replace the package and start the new version. Settings, sign-in data and cache stay in `~/.tagcast/` (or `TAGCAST_HOME`). Homebrew copies use `brew update` and `brew upgrade --cask cyberdeliaAI/apps/tagcast`.

From 1.9.0, supported signed macOS and installed Debian/Ubuntu copies can download a later stable update and install after confirmation. Windows, portable and source copies keep manual updates. Ordinary Quit never installs an update. See [Updating Tagcast](Updating-Tagcast) for release notes, platform routes, safe shutdown and recovery.

The desktop app reuses only a matching Tagcast server. Stop an older server before replacing its package. The version appears beside **Settings** at the bottom of the sidebar.

## Closing and restarting safely

When you close or quit the desktop app, Tagcast pauses playback and stops interruptible work, then waits for accepted changes, their read-back checks and local storage to finish. A **Finishing Tagcast** window stays visible while this takes time. Starting Tagcast again during shutdown only brings that window forward. It never starts a second backend or resends a save.

- If **Keep Tagcast open** is offered, it returns you to the same session and drafts. Accepted changes continue to be checked, but playback, transfers and Cleanup stay stopped until you act. Files already sent may still arrive in iBroadcast.
- Wait for the shutdown to finish before replacing the app. Tagcast does not use a deadline that cuts off an accepted write.
- A browser tab is not the Python server. Source and terminal users stop their server with Ctrl+C and wait for it to finish. A compatible server that the desktop app only reused keeps running.

If the window seems stuck, see [Troubleshooting](Troubleshooting#closing-and-restarting).

<a id="desktop-and-browser-use"></a>

## Desktop app or browser?

Both routes use the same backend, editor, player and review safeguards. The comparison is in [Python and browser version](Python-and-browser-version#desktop-app-or-browser).

Account settings, tokens, library cache and local album and artist favourites normally stay in `~/.tagcast/`, or `TAGCAST_HOME`. See [What is saved where](Whats-saved-where) and [Troubleshooting](Troubleshooting) before clearing data. The [desktop implementation notes](https://github.com/cyberdeliaAI/tagcast/blob/main/docs/electron.md) cover profiles, sign-in and local builds.
