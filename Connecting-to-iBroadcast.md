# Connecting to iBroadcast

[Home](Home) › [Getting started](Home#getting-started)

Connect Tagcast to your iBroadcast account to browse, play and edit your own library. Without an account, Tagcast opens a **demo library** so you can try browsing and preview metadata edits. Demo edits are never saved to iBroadcast. Playback, the play queue and favourites need a live connection.

[Sign in](#sign-in-from-tagcast) · [After you allow access](#after-you-allow-access) · [Still showing the demo?](#if-tagcast-still-shows-the-demo) · [Older registrations](#existing-custom-app-registrations) · [Local sign-in data](#local-sign-in-data) · [Large libraries](#large-libraries)

## Sign in from Tagcast

Tagcast includes its public iBroadcast client ID. **You do not need to create an app, copy a client ID or supply a client secret.** You approve access on the iBroadcast website, and your password stays on iBroadcast.

1. Open Tagcast. Seeing the demo library before you connect is normal.
2. Click **Connect iBroadcast →** at the bottom of the **left sidebar**. On a small screen, open the navigation menu to reach the sidebar controls.
3. Choose **Sign in with iBroadcast**. In the desktop app, iBroadcast opens in a dedicated sign-in window. In the browser version it opens in your browser.
4. Sign in there, or choose **Continue as** if your account is already signed in.
5. Review and allow the requested permissions. Optional features such as uploads and queue synchronisation ask for their extra permissions only when you enable them.
6. Keep Tagcast open. It checks for approval automatically and returns to the app when authorisation completes. If the sign-in window cannot open, use the displayed code and browser link instead.

[![Tagcast 1.7.0 connection dialog before Sign in with iBroadcast; no active code or credentials are shown.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/9b47dae9ba917da0bcdfc93b8d6fa52c0c23c900/docs/screenshots/2026-11-11-manual/connect-ibroadcast.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/9b47dae9ba917da0bcdfc93b8d6fa52c0c23c900/docs/screenshots/2026-11-11-manual/connect-ibroadcast.png)

*1.7.0 maintainer capture, 11 November 2026. The connection dialog before Sign in with iBroadcast; no active code or credentials are shown.*

[![The external iBroadcast sign-in window with empty email and password fields; this is not Tagcast's connection/code dialog.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/ibroadcast-sign-in.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/ibroadcast-sign-in.png)

*iBroadcast sign-in capture, 11 November 2026. This is iBroadcast's own blank sign-in window. Passwords are entered on iBroadcast, never in Tagcast's settings; the code fallback is a different screen.*

The desktop sign-in window is restricted to the official authorisation flow. It cannot browse the Tagcast interface or access your local files. Closing it cancels that attempt. Authorising access does not upload any music.

## After you allow access

You should not need any further setup. The connection dialog closes, and the status at the bottom of the sidebar shows **Loading library…** while Tagcast reads your collection. When loading finishes:

- Your own artists and albums replace the demo library.
- The status changes to **Live**, with a green dot. Click it to see which account is connected, and for **Reload library**, **Download everything again** and **Disconnect**.
- **Reload library** also has its own button at the bottom of the sidebar, and **Disconnect** is also under **Settings → Account**.

The authorisation success page only confirms that you granted permission. Tagcast still has to retrieve the sign-in result and load your library, and that page does not display your collection. The first download of a large library can take a while; leave Tagcast open while **Loading library…** is visible. Later starts reuse a local cache when iBroadcast reports no changes.

## If Tagcast still shows the demo

1. If the status at the bottom of the sidebar says **Loading library…**, let the current download finish first.
2. If it still says **Demo · Connect**, click it to open the connection dialog and read its message.
3. If the dialog says **Connected**, click **Reload library** to request your collection again.
4. If it says **Waiting for you to approve Tagcast…**, check that you completed the permission step on the iBroadcast website, then return to Tagcast and leave the dialog open. If the code has expired, start again with a new code.
5. If Tagcast shows an error, or offers **Sign in with iBroadcast** again after you approved access, note the exact message. If reloading returns to the demo, look for a **Could not load your library: …** message.

If it stays stuck, [report the problem](https://github.com/cyberdeliaAI/tagcast/issues) with the exact message, your operating system, the version shown beside **Settings** at the bottom of the sidebar, and whether the dialog says **Connected**, is waiting for approval, or offers sign-in again. This helps tell a sign-in problem from a library-loading problem.

**Reload library** checks for changes. **Download everything again** in the connected dialog forces a fresh download instead of using the local cache.

## Existing custom app registrations

**Existing connections are preserved.** A previously saved client ID or `IBROADCAST_CLIENT_ID` environment override still takes precedence, and tokens keep using the registration that issued them. There is no automatic migration or reconnection.

To switch an older saved configuration to Tagcast's default registration, choose **Disconnect**, reopen **Connect iBroadcast**, choose **Use Tagcast sign-in** and sign in with a code. Remove an environment override before restarting.

Browser redirect remains available for an existing custom configuration. Its registered redirect URI must match `http://127.0.0.1:8912/callback`, or the actual port you use. The shared Tagcast registration uses code sign-in, which also works with your configured local port.

## Local sign-in data

Tokens, saved configuration and the cache stay in `~/.tagcast/` (`.tagcast` in your user folder on Windows). Set `TAGCAST_HOME` to use another folder. Settings from the earlier `~/.library-studio/` folder are migrated on first start.

**Disconnect** removes the local sign-in and library cache and attempts to revoke the token. If the remote revocation fails, Tagcast still forgets the local credentials. Changes already saved in iBroadcast remain. The bundled client ID is public; access and refresh tokens are private and stay in the local server. iBroadcast Support confirmed that Tagcast may distribute its public client ID while review is pending. That review determines listing on iBroadcast's Apps page, and Tagcast does not claim that listing or any endorsement. See also [Privacy and security](Privacy-and-security).

## Connection reliability

Tagcast normally renews its sign-in in the background. If renewal fails or iBroadcast rejects the session, follow the displayed reconnect instruction. See [sign-in troubleshooting](Troubleshooting#sign-in-or-library-loading). Not every library-loading error needs another authorisation.

## Library loading feedback

**Loading library…** and an indeterminate progress bar appear during startup and **Reload library**, even when the information banner is hidden. They clear on completion or on an error. A full-library response has no reliable percentage, so leave the app open while the download runs. An ordinary reload keeps audio playing.

## Large libraries

Tagcast caches your library metadata locally and sends compact album summaries to the browser. Track details load when you open an album, and track and favourites searches run on the server. Browse indexes are built lazily, and group selections send album IDs so the browser can reuse the summaries.

Each library load checks iBroadcast's `lastmodified` value. If it matches, Tagcast uses memory or `~/.tagcast/library-cache.json.gz`; otherwise it downloads the library. The cache is tied to your account and to the multi-disc setting, holds library metadata rather than account details, and is deleted on **Disconnect**.

As an example measurement, not a benchmark or a promise: a tested library of roughly **286,000 tracks** needed a full download of about **92 MB**, taking **20–30 seconds**, while a cached restart took about **2 seconds**. The browser received about **5 MB** of summaries for 18,000 albums. Network, computer and library size all affect these numbers. Read-back after a save needs a full download, and the server held roughly **750 MB** in memory for that library.

## Before your first album edit

Check **Overview → iBroadcast settings → Combine Multi-Disc Album Sets**. If it is on, change it on the iBroadcast website and reload Tagcast before you change album metadata. Track changes have different restrictions; see [Multi-disc albums](Multi-disc-albums).

Next: [Browse and discover](Browsing-and-discovery), [play music](Playback-and-queue) or [edit an album](Editing-metadata). For local sign-in and cache locations, see [What is saved where](Whats-saved-where).
