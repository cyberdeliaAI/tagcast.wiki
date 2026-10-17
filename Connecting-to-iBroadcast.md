# Connecting to iBroadcast

[Documentation home](Home)

Without an account, Tagcast opens a **demo library** so you can try browsing and preview metadata edits. Demo edits are never saved to iBroadcast. Playback, the play queue and favourites need a live connection.

## Sign in from Tagcast

Tagcast includes its public iBroadcast client ID. **You do not need to create an
app, copy a client ID or supply a client secret.** You approve access on the
iBroadcast website; your password stays on iBroadcast.

1. In Tagcast, click **Connect iBroadcast**.
2. Choose **Sign in with a code**, then **Open iBroadcast sign-in**.
3. Enter the displayed code if asked, and approve Tagcast on the iBroadcast page.
4. Return to Tagcast. Your library loads automatically, and the sidebar shows your account name with a green connection dot.

![Tagcast's connection dialog, with direct code sign-in and no client ID setup](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/connect-ibroadcast.png)

The first download of a large library can take a little while. Later starts reuse a local cache when iBroadcast reports no changes. **Reload library** checks for changes; **Download everything again** in the connection dialog forces a fresh download.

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

Tokens, saved configuration and cache stay in `~/.tagcast/` (`.tagcast` in your user
folder on Windows). Set `TAGCAST_HOME` to use another folder. Settings from the
earlier `~/.library-studio/` folder are migrated on first start. **Disconnect**
revokes the token and removes the local library cache. The bundled client ID is
public; access and refresh tokens are private and stay in the local server.

iBroadcast Support confirmed that Tagcast may distribute its public client ID
while review is pending. The review determines listing on iBroadcast's Apps page;
Tagcast does not claim that listing or endorsement.
