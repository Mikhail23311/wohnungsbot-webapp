# wohnungsbot-webapp

Telegram WebApp with the search filters of the Wohnungsbot (`filters.html`).

- `filters.html` - the page: districts map, radius, custom area, rent, size, websites. Sends JSON to the bot with `Telegram.WebApp.sendData`.
- `berlin_areas.json` - Berlin Ortsteile grouped into 15 districts. Copy of `services/berlin_areas.json` in the bot; keep both the same.

Boundaries: Berlin Ortsteile, Technologiestiftung Berlin (lor_ortsteile.geojson), CC BY 3.0 DE. Map tiles: OpenStreetMap. Place search: Photon by komoot.
