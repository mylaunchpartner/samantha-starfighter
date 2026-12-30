# Samantha Starfighter website

Source for samanthastarfighter.com, which runs from a short snippet in GoHighLevel. Made and maintained by My Launch Partner.

| File | What it is |
|---|---|
| `embed.html` | The live page (styles, markup, script). Currently the coming soon page. Forces itself to full page width inside GHL |
| `privacy.html` | The /privacy-policy page |
| `form/` | Styling for the GHL form "Samantha Starfighter - Launch List" (`jVVke0xf52NxpBEqmBGm`), loaded by one `@import` line in the form's Custom CSS |
| `version.json` | Bump `v` (coming soon page) or `privacy` (policy page) after a change so the live page picks it up |
| `loader.js` | Called by the GHL snippet; loads the latest `embed.html` |
| `ghl-snippet.html`, `ghl-snippet-privacy.html` | Exactly what goes in the GHL Custom Code element on each page |
| `GHL-SNIPPET.md` | Where the snippet sits in GHL and when to re-paste it |
| `preview/` | Desktop and phone screenshots |

This repo is published from `mlp-repo-factory/repos/samantha-starfighter/`. Edit it there: changes made directly here are overwritten.
