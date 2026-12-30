# GHL snippet: Samantha Starfighter (samanthastarfighter.com)

GHL: sub-account **Samantha Starfighter** > Sites > Websites > Samantha Starfighter - Website > **Coming Soon** > one Custom HTML/Javascript element holding the contents of `ghl-snippet.html`:

- a `<noscript>` copy of the page text and links, so crawlers that don't run JavaScript can read it
- the loader, which pulls the live page (`embed.html`) from this repo

`embed.html` breaks itself out to full page width: it clears the padding, max-width and clipping on GHL's section, row and column wrappers.

## Making a change
1. In `mlp-repo-factory`, edit `repos/samantha-starfighter/embed.html` and bump `v` in `version.json`.
2. Commit and push to main. Visitors get the change within about 5 minutes.
3. If the text or links changed, update the `<noscript>` copy in `ghl-snippet.html`, re-paste it in GHL and publish.
