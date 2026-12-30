# Cubio Revamped (OG)

OG is the community-powered Cubio project that combines the classic Cubio identity with the newer Cubioplayhost gameplay platform.

## Project direction

- **Classic identity:** preserve the familiar Cubio title screen, account identity, and visual character of the original CubioBeta experience.
- **Modern gameplay foundation:** build on the newer Cubioplayhost systems for map editing, map playback, worlds, multiplayer, accounts, and community features.
- **Modern map content:** retain support for the newer map element and gameplay model, including enemy and interactive-object types. Actual compatibility depends on the map schema and runtime behavior, so new map formats must be validated with representative maps before release.
- **Codename:** OG.

## Source lineage

- `CubioBeta` is the historical UI and gameplay reference.
- `Cubioplayhost` is the modern engine and feature reference.
- `OGcubio` is the integration target.

## Development

Install dependencies with `npm install`, then run:

- `npm run dev` — start the development server.
- `npm run build` — create a production build.
- `npm run lint` — run TypeScript checks.

The integration is being developed on the `og-revamped-integration` branch. Do not treat compatibility as verified until build checks and gameplay tests pass.
