---
name: update-dependencies
description: Update the tooling and package dependencies of this repository, with its check commands, landing rule and known blocked updates. Use when asked to update, bump or audit dependencies here, or when a dependency update is blocked.
---

# Update dependencies

<!-- workflow: example=update-dependencies version=2026-12-29 -->

Gatsby 5 app managed with npm. `npm test` is a placeholder.

## System tooling updates

1. Node is declared in `.tool-versions` (exact patch), `.node-version` and `engines.node`. Keep these in step, together with `@types/node` where it is installed.
2. Prefer the latest patch of the newest LTS line the project supports, checked against the
   [release schedule](https://github.com/nodejs/Release/blob/main/schedule.json).
3. A new Node major always goes through a pull request.
4. Run npm through `mise exec --`. The exact pin in `.tool-versions` can lag even when `.node-version` is right.

## Package updates

1. Find outdated packages: `npx npm-check-updates`.
2. Keep exact versions, and move the Gatsby packages together.
3. Update patches and minors together. Take majors one at a time, after reading the migration guide.
4. Install with `npm install`, then verify:

   ```bash
   mise exec -- npm ci
   mise exec -- npm run build
   ```

5. After an `antd` or Gatsby change, run `npm run serve` as a background process and check that moving a
   slider updates the result and that reloading the `?code=` URL restores it.
6. Never use `--force` or `--legacy-peer-deps`. When peers block an update, take the newest
   compatible release on the current line and record the blocker below.

## Landing

Pushing to `main` deploys production (the hosted site), so dependency updates always go through a pull request.

Commit as `chore(deps): ...`. Look for an open dependency pull request first and reuse it when it fits.

## Known caveats and blocked updates

Recheck every entry on each run. Remove it once the blocker is gone, and add new ones in the same change as
`- <package> <version>: blocked by <reason> (evidence, date); recheck when <condition>.`

- `react` and `react-dom` 19: blocked by `@gatsbyjs/reach-router` 2.0.1, which requires 18.x, and by
  `react-side-effect` through `react-helmet` (2026-12-28). React 19 can install and build while `npm ls`
  reports invalid peers, so a green build is not proof.
- Node 26: blocked by Gatsby 5, which declares `>=18 <26` (2026-12-28). Stay on Node 24.
- `prettier --check` reports existing issues in five source files. Leave them out of dependency changes.
