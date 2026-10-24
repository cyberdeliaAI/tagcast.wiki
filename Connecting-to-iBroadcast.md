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
3. Choose **Sign in with a code**. For an older custom registration, see [Existing custom app registrations](#existing-custom-app-registrations).
4. Tagcast displays a short code. Click **Open iBroadcast sign-in** to open the
   iBroadcast website in your browser. Leave Tagcast open while you finish the
   next steps there.
5. On the iBroadcast website, sign in to your account, or choose **Continue as**
   your account if you are already signed in. Enter the code shown in Tagcast if
   the website asks for it; the link may fill it in automatically.
6. **Allow Tagcast access to your iBroadcast account.** The permission page asks
   to read and edit your music library and read your account information. Review
   the requested permissions, then click **Allow** to continue. Your password
   stays on the iBroadcast website.
7. After the success message (for example, **“Tagcast has been successfully authorized. You may now return to your device.”**), switch back to the **Tagcast window you started
   from**. If you use the Python/browser version, return to its Tagcast browser
   tab. Here, “your device” means the computer running Tagcast; no second device
   or phone is required.

![Tagcast's connection dialog, with direct code sign-in and no client ID setup](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/connect-ibroadcast.png)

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
5. If Tagcast shows an error, or still offers **Sign in with a code** after you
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
