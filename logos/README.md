# Platform logos

The four phase stops (Decode, Design, Deploy, Distill) show each platform as a name plate: the platform's name in the site's own type, with an orange dot. The plates are complete as they are and need no logo files.

If you later hold official logo files, a logo can take the dot's place on its plate. Place the file in this folder and name it in the `MARK` list in `index.html`.

Use only each company's own file from its brand, press or partner kit, as SVG where it is offered, and follow that company's usage rules. Redrawn or approximated versions of a company's logo should not go here.

| Platform | Suggested file name |
|---|---|
| Meta Ads | `meta.svg` |
| Google Ads | `google-ads.svg` |
| GA4 (Google Analytics) | `ga4.svg` |
| Looker Studio | `looker-studio.svg` |
| GoHighLevel | `gohighlevel.svg` |
| HubSpot | `hubspot.svg` |
| Instantly | `instantly.svg` |
| n8n | `n8n.svg` |

In `index.html`, find `var MARK=` and put the file name in the empty quotes, for example `"n8n":"n8n.svg"`. If a file is missing, the plate keeps its dot.
