# kgretail-arlington: Arlington Development Map

Public page at **kgretail.com/arlington-development/**. Its own static-assets Worker (`kgretail-arlington`) on the route
`kgretail.com/arlington-development*`. A Worker route takes precedence over a Custom Domain on the same hostname, so the
`kgretail-landing` Worker that serves kgretail.com is not changed (same pattern as `kgretail-parking`).

Single self-contained file: Leaflet 1.9.4 and all map data (projects, roads, water, parks, Metro, site plans) are inlined.
Only external calls: Google Fonts (Inter, JetBrains Mono) and the project rendering images in popups.

## Layout

| Path | What |
|---|---|
| `wrangler.jsonc` | Worker name, route, static assets |
| `public/arlington-development/index.html` | the map |

## Deploy

```
npm install
npx wrangler deploy
```

Or: Workers & Pages > Create > Import a repository > this repo (deploys on every push).

## Local

```
npx wrangler dev     # open http://localhost:8787/arlington-development/
```

## Data

Arlington County Open Data DevelopmentProject feed (retail SF > 0), County Board meeting portal staff reports, AED
listings, Arlington County GIS, U.S. Census TIGERweb, OpenStreetMap. County data pulled 09/23/2026; source block is in
the page sidebar.

## Theme

Personal kgretail theme: #0E0F11 chrome, #F7931A accent, Inter for text, JetBrains Mono for figures. Map basemap and
status colors kept from the original build, except "Approved" pins (charcoal #3a3f47) and Metro station areas
(slate #5f6b78), which replaced the prior brand blue.
