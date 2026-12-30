# GHL snippet: Samantha Starfighter (samanthastarfighter.com)

GHL: sub-account **Samantha Starfighter** > Sites > Websites > Samantha Starfighter - Website > **Coming Soon** > one Custom HTML/Javascript element holding the contents of `ghl-snippet.html`:

- a `<noscript>` copy of the page text and links, so crawlers that don't run JavaScript can read it
- the loader, which pulls the live page (`embed.html`) from this repo

`embed.html` breaks itself out to full page width: it clears the padding, max-width and clipping on GHL's section, row and column wrappers.

## Making a change
1. In `mlp-repo-factory`, edit `repos/samantha-starfighter/embed.html` and bump `v` in `version.json`.
2. Commit and push to main. Visitors get the change within about 5 minutes.
3. If the text or links changed, update the `<noscript>` copy in `ghl-snippet.html`, re-paste it in GHL and publish.

## Privacy Policy page (/privacy-policy)
Same website > **Privacy Policy** page > one Custom HTML/Javascript element holding the contents of `ghl-snippet-privacy.html`. Edit `privacy.html`, bump `privacy` in `version.json`, and re-paste the snippet if the text changed.

## Launch list form
GHL form **Samantha Starfighter - Launch List** (`jVVke0xf52NxpBEqmBGm`): first name, last name, email, consent box, all required. Its Custom CSS is an `@import` line pointing to `form/SAMANTHA-STARFIGHTER-Launch-List-form.css` in this repo, plus one `#_builder-form { ... }` rule. Keep that rule: without it GHL wraps the CSS in its own block and the import stops working. If you add or remove fields, adjust the iframe heights in `embed.html`.

## To do
The privacy link in `embed.html` points to the GitHub Pages copy (`privacy.html`) until the GHL Privacy Policy page has its snippet. Then switch it back to `https://samanthastarfighter.com/privacy-policy`.
