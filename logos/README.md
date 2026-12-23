# Platform logos

The four phase stops (Decode, Design, Deploy, Distill) show each platform as a tile. A tile shows a two-letter code until that platform's official logo file is placed in this folder and named in the `MARK` list in `index.html`.

Use each company's own file from its brand or press kit, as SVG where it is offered, and follow that company's usage rules.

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

In `index.html`, find `var MARK=` and put the file name in the empty quotes, for example `"Meta Ads":["MA","meta.svg"]`. If a file is missing, the tile falls back to its code.
