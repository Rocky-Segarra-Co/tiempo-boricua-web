# Tiempo Boricua — web

Puerto Rican slang weather, as a single static page (`index.html`).

- Hosted outside Claude, live weather comes from [Open-Meteo](https://open-meteo.com) (free, no key; data CC BY 4.0).
- No build step: deploy the repo root as a static site (e.g. Vercel, framework "Other").
- `?hol=<id>` previews a holiday's slang (e.g. `?hol=sanjuan`).

The native iOS app lives in `tiempo-boricua-ios`.
