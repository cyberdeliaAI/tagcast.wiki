# Connecting to iBroadcast

[Documentation home](Home)

Without an account, Tagcast opens a **demo library** so you can try browsing and preview metadata edits. Demo edits are never saved to iBroadcast. Playback, the play queue and favourites need a live connection.

## Sign in from Tagcast

Tagcast includes its public iBroadcast client ID. **You do not need to create an
app, copy a client ID or supply a client secret.** You approve access on the
iBroadcast website; your password stays on iBroadcast.

1. Open Tagcast. Seeing the demo library before you connect is normal.
2. Click **Connect iBroadcast** near the bottom of the **left sidebar**. You can
   also click **Demo · Connect** at the **top right**. On a small screen, open the
   navigation menu to reach the sidebar controls.
3. Choose **Sign in with iBroadcast**. In the desktop app, iBroadcast opens in a
   dedicated sign-in window. Browser use opens iBroadcast in your browser.
4. Sign in there, or choose **Continue as** if your account is already signed in.
   Your password stays on iBroadcast.
5. Review and allow the requested permissions. Optional features such as uploads
   and queue synchronization request their extra permissions only when enabled.
6. Keep Tagcast open. It checks for approval automatically and returns to the app
   when authorization completes. If the sign-in window cannot open, use the
   displayed code and browser link instead. For older custom registrations, see
   [Existing custom app registrations](#existing-custom-app-registrations).

[![Tagcast 1.7.0 connection dialog before Sign in with iBroadcast; no active code or credentials are shown.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/9b47dae9ba917da0bcdfc93b8d6fa52c0c23c900/docs/screenshots/2026-11-11-manual/connect-ibroadcast.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/9b47dae9ba917da0bcdfc93b8d6fa52c0c23c900/docs/screenshots/2026-11-11-manual/connect-ibroadcast.png)

*1.7.0 maintainer capture, 11 November 2026. Tagcast 1.7.0 connection dialog before Sign in with iBroadcast; no active code or credentials are shown.*

[![The external iBroadcast sign-in window with empty email and password fields; this is not Tagcast's connection/code dialog.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/ibroadcast-sign-in.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/7ede266defb72a1edba9e76dc882de5a96e06399/docs/screenshots/2026-11-11-guide/ibroadcast-sign-in.png)

*iBroadcast sign-in capture, 11 November 2026. This is iBroadcast's own blank sign-in window. Passwords are entered on iBroadcast, not in Tagcast's settings; the Tagcast code fallback below is a different screen.*

The desktop sign-in window is restricted to the official authorization flow. It
cannot browse the Tagcast interface or access your local files. Closing it cancels
that attempt; no new music is uploaded simply by authorizing access.

![Earlier Tagcast connection dialog with the code sign-in fallback and no client ID setup](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/connect-ibroadcast.png)

*Earlier-interface example: 1.2.0 offers Sign in with iBroadcast first and keeps
the code/browser link as a fallback.*

## After you allow access

You should not need any further setup. Tagcast checks for the sign-in result
automatically. The connection dialog should close, and the indicator at the top
right should show **Loading library…** while Tagcast reads your collection.

When loading finishes:

- Your own artists and albums replace the demo library.
- The top-right indicator changes to **Live**.
- The bottom of the sidebar shows your account name and a green connection dot,
  with **Reload library** and **Disconnect** available.

The first download of a large library can take a little while. Leave Tagcast open
while **Loading library…** is visible. Later starts reuse a local cache when
iBroadcast reports no changes.

The authorization success page confirms that you granted permission. Tagcast still
needs to retrieve the sign-in result and load your library; the success page
itself does not display your collection.

## If Tagcast still shows the demo

1. If the top-right indicator says **Loading library…**, allow the current
   download to finish first.
2. If it still says **Demo · Connect**, click that button to open the connection
   dialog and check its message.
3. If the dialog says **Connected**, click **Reload library** to request your
   collection again. You may also see **Reload library** in the sidebar.
4. If it says **Waiting for you to approve Tagcast…**, check that you completed
   the permission step on the iBroadcast website, then return to Tagcast and
   leave its sign-in dialog open. If the code has expired, start again with a
   new code.
5. If Tagcast shows an error, or still offers **Sign in with iBroadcast** after you
   approved access, note the exact message. If reloading returns to the demo,
   look for a **Could not load your library: …** message.

If it remains stuck, [report the problem](https://github.com/cyberdeliaAI/tagcast/issues)
with the exact message, your operating system, and the version shown beside
**Settings** at the bottom of the sidebar. Include whether the dialog says
**Connected**, is waiting for approval, or offers sign-in again. This helps
distinguish a sign-in problem from a library-loading problem.

**Reload library** checks for changes. **Download everything again** in the
connected dialog forces a fresh download instead of using the local cache.

## Existing custom app registrations

**Existing connections are preserved.** A previously saved client ID or
`IBROADCAST_CLIENT_ID` environment override still takes precedence, and tokens
continue to use the registration that issued them. No automatic migration or
reconnection takes place. If you want to switch an older saved configuration,
choose **Disconnect**, reopen **Connect iBroadcast**, choose **Use Tagcast sign-in**
and sign in with a code. An environment override must be removed before restarting
to switch to Tagcast's default registration.

Browser redirect remains available for an existing custom configuration. Its
registered redirect URI must match `http://127.0.0.1:8912/callback`, or the actual
port you use. The shared Tagcast registration uses code sign-in, which also works
with your configured local port.

## Local sign-in data

Tokens, saved configuration and cache stay in `~/.tagcast/` (`.tagcast` in your user
folder on Windows). Set `TAGCAST_HOME` to use another folder. Settings from the
earlier `~/.library-studio/` folder are migrated on first start. **Disconnect**
removes the local sign-in and library cache and attempts to revoke the token. If that remote revocation fails, Tagcast still forgets the local credentials. Saved changes in iBroadcast remain. The bundled client ID is
public; access and refresh tokens are private and stay in the local server.

iBroadcast Support confirmed that Tagcast may distribute its public client ID
while review is pending. The review determines listing on iBroadcast's Apps page;
Tagcast does not claim that listing or endorsement.

## Connection reliability

Tagcast normally renews its sign-in in the background. If renewal fails or iBroadcast rejects the session, follow the displayed reconnect instruction. See [sign-in troubleshooting](Troubleshooting#sign-in-or-library-loading); do not assume that every library-loading error needs another authorisation.

## Library loading feedback

**Loading library…** and an indeterminate progress bar appear during startup and **Reload library**, even when the information banner is hidden. They clear on completion or error. A full-library response has no reliable intermediate percentage. Leave the app open while the download runs; an ordinary reload keeps audio playing.

## Before your first album edit

Check **Overview → iBroadcast settings → Combine Multi-Disc Album Sets**. If it is on, change it on the iBroadcast website and reload Tagcast before changing album metadata. Track changes have different restrictions; see [multi-disc albums](Saving-and-history#combine-multi-disc-album-sets).

Next: [Browse and discover](Browsing-and-discovery), [play music](Playback-and-queue) or [edit an album](Editing-metadata). For local sign-in/cache locations, see [What is saved where](Whats-saved-where).
