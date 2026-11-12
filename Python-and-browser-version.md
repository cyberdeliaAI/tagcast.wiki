# Python and browser version

[Home](Home) › [Getting started](Home#getting-started)

Run Tagcast from source in your own browser. It uses the same Python backend, editor, player and review safeguards as the desktop app. Most people should use the [desktop app](Getting-started); choose this route if you prefer your own browser or want to run Tagcast from the source code.

The desktop app uses Electron so that Tagcast has the same window and media behaviour on macOS, Windows and Linux. The browser version shares the same interface.

## Run from source with Python or uv

Download and extract **Source code (zip)** from a release, or clone the repository:

```bash
git clone https://github.com/cyberdeliaAI/tagcast.git
cd tagcast
```

You need [uv](https://docs.astral.sh/uv/) or **Python 3.11 or newer**. No Node.js or Tk is needed for normal browser use. In the extracted or cloned folder, start the script for your system:

| System | Start script |
|---|---|
| macOS | Double-click `start-tagcast.command` (right-click → Open if macOS asks). |
| Windows | Double-click `start-tagcast.bat`. |
| Linux | Run `./start-tagcast.sh`. |

The scripts use uv when it is available. Otherwise they create a `.venv` beside the script and install Tagcast on the first start. Set `TAGCAST_NO_UV=1` to use the Python fallback explicitly. Keep the terminal window open; Ctrl+C stops the server it started. Starting another copy opens the existing Tagcast.

Or run it directly from a terminal in the source folder.

**With uv:**

```bash
uv run --frozen tagcast --open
```

**With Python on macOS or Linux:**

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

The desktop downloads and the Debian package also include `tagcast-cli`, which starts the same browser version from a terminal.

## Desktop app or browser?

| Topic | Desktop app | Python / browser |
| --- | --- | --- |
| Installation | Bundled runtime; download for your OS and CPU. | Python 3.11+ or uv, plus the source and start script. |
| Window and browser engine | Electron / Chromium window. | Your browser. Media formats and outputs depend on it. |
| Settings and local account data | Normal Tagcast settings folder. | The same folder when it is the same Tagcast instance. |
| Preferences and Change history | Electron's own browser profile. | That browser's profile and local address and port. They are not copied automatically from Electron or another browser. |
| Ordinary queue | Remembered per account, profile and address; restored paused, without elapsed time. | The same. |
| AirPlay on macOS | Keep **System default**, then choose a speaker in macOS Sound controls. | Native AirPlay picker only where that browser supports it; otherwise system output. |
| Help | In-app **?** and native Help links to the Wiki, Reddit and GitHub. | In-app **?** and the Wiki in your browser. |
| Updates | Notification and manual installation. | Notification and manual source update; restart the server and reload. |

Browser media capabilities differ. Unsupported visualization or Gapless features use their documented fallbacks. The Python-served interface sends a **Content Security Policy**: early scripts are authorised by SHA-256 hash, without JavaScript `unsafe-inline` or `unsafe-eval`, and Electron keeps its own restrictions. Physical Wayland testing and exhaustive hardware audio validation remain incomplete.

Settings, tokens, library cache and local favourites are described in [What is saved where](Whats-saved-where). Updating is covered in [Getting started](Getting-started#updating-tagcast).
