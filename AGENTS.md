# LED strip driver calculator

Small Gatsby 5 site that calculates the power supply an LED strip needs.

- Use the pinned Node version: `mise exec -- npm ci`, then
  `mise exec -- npm run develop`.
- `npm test` is a placeholder. Verify with `mise exec -- npm run build`, then
  `npm run serve`: moving a slider must update the result, and reloading the
  `?code=` URL must restore it.
- The calculation and the URL state are in
  `src/components/calculate-watts.js`.
- Stay on React 18 and Node 24; Gatsby 5 blocks newer majors.
- `npm run format` also touches files that were never formatted. Leave
  unrelated formatting out of your change.

Before finishing work, follow the
[apply-guidelines skill](.agents/skills/apply-guidelines/SKILL.md).

Read `.agents/skills/update-dependencies/SKILL.md` before updating dependencies.
