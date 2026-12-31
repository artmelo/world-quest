# World Quest 🧭

A family geography game covering **197 countries**, capitals, flags and continents.

**[Play now](https://world-quest-gilt.vercel.app/)**

- **Play Together:** 2–8 players, shared-device turns, shuffled questions and answers. Choose 2, 4 or 6 turns each.
- **Early Learners:** continent guessing, four clues and a map reveal.
- **Clue Explorer:** five visual clues and four choices.
- **Map Explorer:** animated border maps and eight choices.
- **Rewards:** country/continent +100; capital +50; optional flag gamble +100, risking only that turn’s points.
- **Explore & Learn:** search, continent filters, surprise discoveries, country cards, map flights, two practice levels, retries and missed-question reviews. Favorites and passport progress stay in your browser.
- **New look:** compass logo, antique atlas background and pausable flag-card animation.

Instant answer feedback, keyboard support, responsive layouts and reduced-motion support. No login or timer.

React + Vite · Vercel Analytics

[Data credits](DATA-SOURCES.md) · [Product spec](SPEC.md)

## Run locally

With Node.js 20.19+ or 22.12+, run `npm ci`, then `npm run dev`.
Use `npm test` and `npm run build` to verify. The tracked
`scripts/build-map.mjs` generates map data before development, tests and builds.

## Licensing

Code and documentation: [MIT](LICENSE). Country database: ODbL.
Maps, flags and dependencies retain their own terms; see [data credits](DATA-SOURCES.md).
The [AI-generated atlas and compass artwork](public/brand/README.md) has separate reuse terms.
