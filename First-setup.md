# First setup

Introduced in Tagcast 1.8.0, this guided view reuses existing preferences.
It does not change music metadata or the iBroadcast write protocol.

## Flow and ownership

A genuinely new server settings folder and browser profile opens Welcome once,
after both startup status and settings have settled. Existing config, tokens,
library cache or update cache excludes automatic onboarding. A later failed
connection, disconnect or application update does not restart it. Existing users
can open it from Settings → Interface → First setup.

Welcome opens the existing device/custom-client OAuth dialog. Successful sign-in
continues to Playback without introducing another login or library fetch. Users
can explore the existing demo without connecting. Playback shows account-appropriate
quality (Free remains 128 kbps), and the existing opt-in experimental gapless switch.
Lyrics explains native-only, native-first and Unison-first, including the existing
consented LRCLIB fallback. Workspace exposes language, appearance, built-in palette,
continuous browsing/pages and the expanded player mode. Optional services exposes
play reporting and device control; existing reconnect/scope rules still apply.
The final summary links to all settings.

Every step applies only on Save and continue, using existing preference helpers and
partial `/api/settings` bodies. Unchanged settings are not posted; source keys and
unrelated preferences are never copied into a wizard form. All choices in a step
are validated before applying it. Failed server persistence leaves the step and
its inputs available, without applying following local choices. A failed language
save restores the previous profile language. Account/session/capability replacement or changed
baseline preferences blocks a stale save. An in-flight save prevents closing/advancing.
Existing editor, Settings and theme drafts block opening the wizard.

Back and Set up later retain unapplied inputs in memory. Skip drops that step's
unapplied choices. The profile stores only progress/version/status, never account
data, credentials or drafts. After restart, paused setup is reopened explicitly
from Settings and uses current saved preferences; unapplied choices from the prior
process are not retained. A mid-step application exit resumes the step on restart.
Saved steps are already normal settings; completion adds no second configuration.
Defaults and optional services are not enabled by opening, skipping or finishing.
Choosing gapless or a lyrics source has the same explicit effect as in Settings.


[Documentation home](Home) · [Tagcast 1.8.0 release notes](https://github.com/cyberdeliaAI/tagcast/releases/tag/v1.8.0)
