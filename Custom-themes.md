# Custom themes


[Home](Home) › [Advanced features](Home#advanced-features)

Open **Settings → Appearance** to create, preview and share your own colour themes. Built-in palettes and the Light, Dark and Auto appearance are described in [Settings and help](Settings-and-help#appearance).

[Amber Midnight](#amber-midnight) · [Apple Music Classic](#apple-music-classic) · [Amber](#amber) · [Download a theme](#download-a-theme) · [Import a theme](#import-the-example) · [Create your own](#create-and-share-your-own-theme)

[![Theme disclosure with independent colour palette and Light, Dark and Auto choices.](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/440199a359fd2df2fd615e3222fb36afbc13427c/docs/screenshots/2026-11-13-1.9.0/theme-menu.png)](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/440199a359fd2df2fd615e3222fb36afbc13427c/docs/screenshots/2026-11-13-1.9.0/theme-menu.png)

*Tagcast 1.9.0, 13 November 2026. Palette selection and Light/Dark/Auto appearance remain independent.*

## Amber Midnight

Amber · Midnight is a portable custom theme, rather than a new built-in palette.
[Download the ZIP](https://raw.githubusercontent.com/wiki/cyberdeliaAI/tagcast/themes/tagcast-amber-midnight.zip)
or [just the JSON](https://raw.githubusercontent.com/wiki/cyberdeliaAI/tagcast/themes/tagcast-amber-midnight.json).
The ZIP contains only `tagcast-amber-midnight.json`; extract it before importing.
Open **Settings → Appearance → Import JSON…**, check the preview
and choose **Save & use**. It has separate Light and Dark variants; choose Dark for near-black
surfaces, the subdued plum sidebar and gold navigation accents. Light/Dark/Auto
remains independent. Importing never changes metadata, playback or account settings.

| Dark | Light |
|---|---|
| [![Amber Midnight in Dark appearance: near-black album shelf, plum sidebar and gold icons in the Tagcast 1.8.0 local demo.](https://raw.githubusercontent.com/wiki/cyberdeliaAI/tagcast/themes/amber-midnight-dark.png)](https://raw.githubusercontent.com/wiki/cyberdeliaAI/tagcast/themes/amber-midnight-dark.png) | [![Amber Midnight in Light appearance: warm pale album shelf with the same plum sidebar and gold icons in the Tagcast 1.8.0 local demo.](https://raw.githubusercontent.com/wiki/cyberdeliaAI/tagcast/themes/amber-midnight-light.png)](https://raw.githubusercontent.com/wiki/cyberdeliaAI/tagcast/themes/amber-midnight-light.png) |

*Tagcast 1.8.0 browser demo, 13 November 2026. Both captures use sample records and
placeholder artwork, without a connected account. Select an image for full size.*

## Apple Music Classic

Choose **Apple Music Classic** under **Settings → Appearance**, beside Forest,
Ocean, Warm and iBroadcast inspired. White/pale-grey Light colours and charcoal
Dark colours use red/pink accents and sidebar icons. No JSON import is required.
This is an independent Tagcast adaptation, not an Apple endorsement; Tagcast's
existing logo, typography and components remain.

The editor also offers an optional **Sidebar icons** colour for each variant.
Leave it inherited to keep the previous behaviour. Existing theme files without
this colour role remain compatible. A theme containing the new `nav-icon` role
or based on `apple` requires 1.3.0 or later; older apps cannot import that newer
format unchanged. Light/Dark/Auto stays separate from palette selection.

## Amber

Choose **Amber** under **Settings → Appearance** without importing a file.
This built-in adaptation of ibfetch's Amber Original uses charcoal surfaces and
amber accents, with separate Light and Dark variants. Existing imported Amber
Original themes remain available under My themes. All six built-in palettes keep
Light/Dark/Auto independent of the palette and preserve custom themes.

## Download a theme

Browse the **[theme collection on tagcast.app](https://tagcast.app/themes.html)** for
**Nord, Solarized, Gruvbox, Catppuccin and Rosé Pine**. Each includes Light and Dark
colours, with screenshots to compare them before downloading. Choose one JSON file
or download all five in a ZIP, then import a file through **Settings → Appearance**
and choose **Save & use**. No app update is needed with Tagcast 1.2.0 or later.

These are independent Tagcast adaptations of the original palettes, with small
readability adjustments and source/licence credits. The
[JSON sources and attribution](https://github.com/cyberdeliaAI/tagcast/tree/main/docs/themes)
are also available on GitHub. The Amber Original example below remains available.

## Amber Original example

A charcoal-grey interface with amber highlights, adapted from **Amber · Original**
in [ibfetch](https://github.com/cyberdeliaAI/ibfetch). The file includes separate
Light and Dark variants. It changes Tagcast's colour roles while keeping its
existing layout and controls.

![Tagcast's Album artists page with charcoal-grey surfaces and amber highlights; the Theme menu shows Amber Original from ibfetch selected under My themes](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/2026-10-30-custom-themes/amber-original.png)

*Amber · Original (ibfetch), shown with Dark colours and Auto appearance in the
local macOS test build, 30 October 2026. The 1.1.0 footer is the test build's version
label. These controls are included in 1.2.0.*

**[Download Amber Original JSON](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/themes/ibfetch-amber-original.json)**

## Import the example

1. Save the linked file as **ibfetch-amber-original.json**. If your browser displays
   JSON text, save that file with its `.json` extension.
2. Open **Settings → Appearance**.
3. Choose **Import JSON…** and select the file.
4. Check the component preview. Switch between **Light** and **Dark** to inspect
   both colour variants; this does not change the app's appearance preference.
5. Choose **Save & use** to save and apply the theme. **Save theme** saves it without
   changing your current theme.

![Tagcast's Appearance settings showing the imported Amber Original theme, Import JSON and Export JSON buttons, editable Dark colour fields and an isolated component preview](https://raw.githubusercontent.com/cyberdeliaAI/tagcast/main/docs/screenshots/2026-10-30-custom-themes/amber-editor-preview.png)

*The imported Amber theme in the local test build's editor. The component preview
uses Amber while the surrounding app still uses the current iBroadcast-inspired
palette; previewing does not apply the draft. Import/export buttons share the
current theme as JSON.*

The theme then appears under **Settings → Appearance → My themes**. **Auto**,
**Light** and **Dark** remain independent choices. Importing creates a new unsaved
preview; it does not overwrite another saved theme or change your library.

## Create and share your own theme

Start from an existing palette or saved theme, give your draft a name, and adjust
colours alongside the component preview. **Duplicate draft** starts a separate
copy. Built-in palettes remain available.

**Export JSON** downloads the current valid draft, including both colour variants,
without saving or applying it. Invalid colour fields must be corrected first. Each
file contains one theme: its name, built-in base palette and colour overrides.
It does not include account details, tokens, library data or other preferences.

Theme files are limited to 16 KB and accept known colour roles with six-digit hex
values. Saving is explicit. Saved themes are local to this browser or desktop
profile; export/import lets you move them to another installation.

Contrast checks highlight representative text, button and focus combinations;
they are guidance rather than a guarantee for every screen. Native audio controls,
output pickers and window borders can retain operating-system styling. Warning and
error colours keep their existing meaning.
